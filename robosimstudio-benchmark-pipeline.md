# RoboSimStudio Benchmark 构建管线详解

> 基于仓库 `robosimstudio`(commit `c418751`,2026-12 克隆)源码整理。
> 目的:搞清楚 benchmark 从"任务文档"到"可跑、可评分、可批量运行"的完整 pipeline,为在其上构建自定义 benchmark 做准备。
> 所有路径均相对仓库根目录。

## 0. 一图流

```
 .task 文档(目录里的文件或 Python 字符串)
      │  reader.py       s-expression → 带行列号的 token 流
      │  ast.py          → TaskDoc(冻结 dataclass,"文件写得对不对")
      │  typecheck.py    → 对照 catalog 检查"世界里有不存在它要的东西"(注入 Catalog,不 import assetlib)
      ▼
 staging.py    :staging 段 → Staged(profile 合并,记录每个字段来自文档还是 profile)
 arrangements  版本化名字 → ArrangementSpec / 相机 rig(文档永远不写 solver 数值)
 lower.py      文档 → TaskSpec(冻结 IR,与手写 spec 无异;evaluator factory 由 loader 注入)
 episodes.py   episode = f(seed + episode_id),纯函数可复现;内置 sampler: fixed / grid_xy_quat / move_near
 registry.py   suite 注册(import 时急切构建全部 variant,坏任务在 load 时就炸)
      ▼
 goals/bind.py       子句 → measure(resolve → dispatch → read 三步,构建期失败而非第 400 步)
 goals/goal.py       组合子树:all/any/not/worst/once/hold-for/after/peak/integral(+for_each 脱糖)
 goals/reward.py     reward ≠ goal,四种闭合形式:fraction / progress / gated / scored
 goals/evaluate.py   组装成 evaluator,塞进 TaskSpec
      ▼
 envs/env.py    Env(Sim 子类):reset(按 model_key 决定重建还是只重新摆位)/ step / evaluate
      ▼
 solutions/     policy = SolutionBase(get_action + 生命周期钩子);routine(脚本)或 graph(Graph-as-Policy)
      ▼
 run/runner.py  rollout():episode 形状的唯一定义(reset→loop→close)
 run/jobs.py    JobSpec 列表(Python 文件,不是 YAML)
 run/pool.py    进程池(每 env 一进程)vs FleetEnv(一个模型复制 N 个世界)
 run/summary.py RunSummary + wilson_interval
      ▼
 scripts/bench_run.py   无头 CLI 入口
```

## 1. 设计原则(先读这个,其余都是实现细节)

1. **分层单向,分区是承重墙。** `robosimstudio`(核心库)← `robosimstudio_bench`(benchmark 层,与库并排而非其上层)。库只在两处够到 bench:studio 的任务面板、assetlib 的内容加载。核心层内:`core → specs → scene → sim` 一路向上。**文档语言层(taskdoc)连 assetlib 都不 import**——typecheck 的 catalog、lower 的 evaluator factory 都是注入的,因此解析/检查/lowering 全部是纯函数,fast 测试层(无 GPU、无场景)就能穷举测试。
2. **内容即目录,不是包。** 一个任务 = 一个自包含目录(`.task` 文档 + 资产 + staging.py + solutions),root 是存放任务目录的目录。把同事的任务跑起来 = `--task-root ~/their-repo/tasks`,零打包。发现机制给每个 root 一个合成包名(`rstask.<slug>_<hash>`),不用 `sys.path`,任务目录里的相对导入(`from .rod import SpecCable`)照常工作且绝不与已安装的包冲突。
3. **闭合集合。** goal 组合子和 reward 形式是封闭的:表达力靠"铸造原子"(代码、经测试校准)增长,不靠加组合子。加一个要改 golden 测试并说明理由——这是防止任务语言悄悄变成烂编程语言的防火墙。
4. **可复现是法律。** episode 只依赖 `seed + episode_id`(`episode_seed`),单独跑、先跑、跑一千个之后跑,采样完全一致。sampler 读 seed 不读 index。
5. **版本化名字,不是数值。** 文档里 `(:physics mujoco_500hz@v1)` 只能写名字;contact stiffness、视场角这类标定事实由内容侧注册(`staging.py`),记录的结果才有明确含义。
6. **staging 写进文档。** BDDL/LIBERO 把 cell/机器人/频率留给 harness 约定,本栈写进 `:staging` 段,且 `Staged.filled` 账本记录每个字段是文档明说的还是 profile 填的——两种是不同的主张,读者要能区分。

## 2. 逐阶段详解

### 阶段 1:`taskdoc/` —— 任务文档语言

- **`reader.py`**:s-expression 读取器,百行零依赖。错误必带行列号(文档是人和模型写的,模型括号错了必须被告知*哪里*错)。`object.feature(NUMBER)`(如 `cable.point(0.63)`)是单个参数化引用原子。
- **`ast.py`**:解析结果 `TaskDoc`,冻结 dataclass,**故意不碰 registry**——"文件格式错"与"世界缺东西"是两种失败,authoring agent 对两者的反应不同。无法识别的段落进 `extras`(带源位置),不静默丢弃。
- **`parse.py` / `bindings.py` / `typecheck.py`**:typecheck 拿注入的 `Catalog` 问:"它命名的东西存在吗?负担得起它要求的吗?" 问题分类里 **`CATALOG_GAP` 特殊**:不是文件的错,是目录缺一个 hook 资产/缺一个 `loop` feature——这是 authoring loop 能收到的最有用信号("任务失败"→"目录需要补个钩子",变成可执行动作)。
- **`sidecar.py`**:sidecar 位姿等旁车数据。

### 阶段 2:`taskbuild/` —— 文档变成 TaskSpec

- **`registry.py` / `discovery.py`**:一个全局 suite 注册表。发现 = 走 `robosimstudio/roots.py` 声明的 roots,对每个任务目录以合成包名执行其 loader。**加载是急切的**:suite 在 import 期间就构建全部 variant——能发出来的任务一定是能构建的,坏任务在 load 时大声失败并指名目录。只有文档没有 loader 的目录也合法(generic loader,零任务专属算术)。variant 名 = `.task` 文件名去后缀;`get_task("suite/variant")`。
- **`staging.py`**:`:staging` 段的类型化形状(scene/embodiment/physics/episodes)。Profile 是**内容不是库**(如 `vab_industrial@v1` 给导入的 LIBERO/VAB 问题补 cell 和机器人),注册表在机制这边。
- **`arrangements.py`**:版本化物理 arrangement 与相机 rig 的名字表。一个 arrangement 就是一个 `ArrangementSpec`(频率、每个物理域的 backend、coupler、碰撞策略),solver 由 composer 从 spec 构建。
- **`lower.py`**:核心一步,让文档"可运行"。一切在这之前是文本和结构,之后是与手写无异的冻结 `TaskSpec`——compiler/runner/policy 层永远不知道任务文档的存在。**工件解析而非内嵌**:`(:routine "cloth_fold.routine:FoldRoutine")` 解析成类,`(:graph LABEL "DIR")` 解析成 graph 文件夹(相对 `home` 解析)。它不做的事:决定场景内容(位姿、网格导入、五阶段生命周期归 compiler)。
- **`episodes.py`**:`make_episode`、`episode_seed = spec.seed + episode_id`。sampler 是任务直接引用的普通函数,内置三个:`fixed`(固定布局)、`grid_xy_quat`(抖动网格)、`move_near`(近放置);特殊需求就在任务目录旁写自己的,不扩展共享词汇。
- **`matrix.py`**:(task, scene, robot, hand) 哪些组合准入、拒绝必带理由。配对是 run 的一等公民(`--scene`/`--embodiment`)。
- **`documents.py`**:注册任务 id → 它的 `.task` 文件路径、profile。
- **`text.py`**:`bench.task(字符串)` —— suite 以文件夹发布,字符串是脚本/测试陈述单个任务的方式;两条路都汇入 `discovery.build_variant`,语义相同。
- **`place.py`**:从文档/导出构建实体、sidecar 位姿。

### 阶段 3:`goals/` —— 评分(assetlib 一侧)

分工:`bind`(子句→measure)→ `goal`(组合子树)→ `reward`(独立于 goal 打分)→ `evaluate`(组装,最短模块)。

- **`bind.py`** 三步:(1) **resolve** 每个引用为 `Operand`(命名什么、哪个 substrate、落在哪种 feature 上;纯 catalog 工作);(2) **dispatch** 选 handler,**构建期一次**而非每步——不能测量的 goal 应在任务编译时失败,不该死在 episode 3 的第 400 步;(3) **read** 运行时从 snapshot 读数组交给 handler。缺 handler 是正常结果不是崩溃:"该物体不负担目标所求"(对 authoring agent 最有用)。
- **`combinators.py`** 闭合组合子:`all`/`any`(AllOf/AnyOf)、`not`、`worst`(WorstOf,集合上最坏者)、时序五式 `once`(Once,首次满足即闩锁)、`hold-for`(HoldFor)、`after`(After)、`peak`(Peak)、`integral`(Integral);`for_each` 是编译期脱糖(对类的量词展开)。**measures 不可组合**(缠绕角、SoftGym 折叠误差、剥离峰值张力是 irreducibly 代码),**goals over measures 可组合且浅**——这是拆分点。
- **`reward.py`**:reward ≠ goal 的份额。四种闭合形式:`Fraction`(满足的 goal 谓词份额,排序/折叠类)、`Progress`(`min(1, broken/gate)`,判定闩锁后继续动)、`Gated`(进度乘 0/1 mask,如"仅当薄膜仍在容差内才计")、`Scored`(按读数)。文档单独声明 reward。
- **`evaluate.py`**:`evaluator_factory`/`make_evaluator`,把三者接好交回 lowering 要的那一个函数。
- **`catalog.py`**:同一个目录服务两个受众——typechecker 的窄问题(协议)和 authoring agent 的宽问题("有什么、我能说什么")。只查表不计算,因此不会与仿真器实际构建的漂移。
- 其余:`initial.py`(初始态检查)、`simcheck.py`、`gauntlet.py`(验收)、`mint.py`(铸造)、`query.py`、`context.py`。

### 阶段 4:`envs/` —— Env

- `Env` 是 **`Sim` 的子类**:policy/runner/teleop 实际持有的东西 = 编译好的场景 + 控制模式 + 相机 rig + 循环,再加上必须有 benchmark 才存在的东西(哪个任务、哪个 episode、evaluator 说什么、初始态是否成立、指令文本)。`rss.view(env)` 直接打开 studio,目标显示在场景旁。
- **reset 只在模型变了时重建**:同一 variant 的 episode 通常只是初始位姿不同,逐 episode 重建会把百集评估从几分钟变成一小时。reset 比较新 episode 的 `model_key`,匹配则只重新摆位。什么算模型变化由任务声明(`EpisodeSpec.model_key_fields`),不是这里猜。
- **`info["success"]` 永远是 evaluator 的**:policy 可以 `request_termination(reason)` 结束 episode,但**不能**宣称成功——这个分离是 SolutionBase 存在的理由。
- `reset(episode_id) -> (obs, info)`;`step(action, mode)`;`evaluate() -> (success, truncated, details)`;`export_repro(out_dir)`(可在本 checkout 之外重放的 replay bundle)。

### 阶段 5:`solutions/` —— policy

- `SolutionBase`:`get_action(obs) -> action` + 可选生命周期钩子(`reset`/`on_step`/`close`)。policy 在 job 文件里以**点路径**命名(`my_module:MyPolicy`),不搞注册——suite/embodiment 随包发布适合 registry,.policy 常是别人自己模块里的类。
- `declared.py`:任务自带哪些 policy(studio 面板、record 工具、certifier 共用一处的答案)。脚本 `routine` 只在任务原生配对上提供(routine 按它所写的手臂规划);graph 按 label 提供。
- `fleet.py`:多世界版。

### 阶段 6:`run/` —— 运行与汇总

- **`runner.py`**:`rollout(env, policy, *, episode_id, recorder, max_steps)` 是 episode 形状的**唯一定义**(reset→loop→close)——脚本 run、graph run、VLA run 同一代码路径,结果天然可比。外部终止路径在这里转发,policy 白拿且无法谎报成功。`RunnerEval` 串行跑一个 job;`run_jobs` 跑 job 文件的整串。
- **`jobs.py`**:job 文件 = 声明 `JOBS: list[JobSpec]` 的 Python 模块(Python-first,评估 sweep 就是列表推导,校验由 dataclass 承担而非旁置 schema)。Fleet 运行时强制 `clock="fleet-barrier"`、`obs_render="on-demand"`。
- **`pool.py`**:**进程,不是世界,两者可组合**。多文档 sweep(每文档一个模型)扇出进程——每 env 一进程 = 每个图自己的时钟和崩溃域,代价一个 CUDA context;一个文档的许多 episode 用 wave(`FleetEnv`,`num_worlds>1`,复制世界共享一次 step 调用;某世界图在思考时它停住烧预算)。pool 加的只是调度不是测量,每个 rollout 仍走同一 `rollout()`,报告同一报告。
- **`summary.py`**:`RunSummary`(从 episode 行推导:耗时、进程数、各自构建了什么)+ `wilson_interval`(成功率的 Wilson 置信区间)。

### CLI:`scripts/bench_run.py`

```bash
# 自己的任务目录 + 它的 graph,16 集分散 4 进程
python scripts/bench_run.py --task-root my_tasks --task push/cube --solve graph --graph pick \
    --episodes 0:16 --workers 4
# 同样 16 集,但为 1 个模型里的 16 个复制世界(wave)
python scripts/bench_run.py ... --episodes 0:16 --num-worlds 16
# 关掉仿真器自己的答案(不注册任何 sim.* 工具)
python scripts/bench_run.py ... --no-privileged
# 一个 job 文件的整串 sweep
python scripts/bench_run.py --jobs my_jobs.py --workers 4
```

- `--scene`/`--embodiment` 换配对:必须是任务**声明过**的配对,否则 `Env` 报错并列出准入清单;换了地方的 shipped policy 需 `--allow-undeclared-graph`,且被记录为实验。
- 串行 vs 池只是调度选择,不是不同测量;`--workers 1` 里 traceback 就是 traceback,debugger 可用。
- `--clock free`(默认,运行时线程时序不钉死,rollout 真的不同)vs `lockstep`(钉死)。

## 3. 任务文档语法速查

```scheme
(define (problem cube_anywhere)                      ; 名字 = variant
  (:language put the cube in the square)             ; 指令文本(env 的 instruction)
  (:staging (:scene bench_075)                       ; 哪个 cell
            (:embodiment panda)                      ; 哪个机器人
            (:physics mujoco_500hz@v1)               ; 版本化物理名(不写数值!)
            (:episodes (:count 8) (:sampler cube_anywhere)))  ; 集数与 sampler
  (:objects cube - cube_50mm)                        ; 对象 - 资产类型(类型需已注册)
  (:regions (square (:ranges ((0.05 -0.20 0.15 -0.10)))))     ; 命名区域(x1 y1 x2 y2)
  (:goal (>= (containment cube square) 1.0)))        ; goal 树:组合子 + measure 原子
```

- `(:routine "cloth_fold.routine:FoldRoutine")`、`(:graph pick "pick_place")`(相对任务目录解析)声明任务的解答。
- `(:profile ...)` 段:文档可声明读哪个 profile,字段合并规则 = 文档 > suite > profile,`Staged.filled` 记账。
- goal 组合子(闭合集):`all any not worst once hold-for after peak integral`,`for_each` 脱糖。
- reward 单独声明,四种形式:`fraction / progress / gated / scored`。
- measure 原子形如 `(containment obj region)`、`(winding-turns cable peg0.axis)`、`(>= (cable.point(0.63) ...) ...)`:对象.特征(参数) 是参数化引用。

## 4. 构建自己的 benchmark:操作路径

1. **建任务目录树**:`my_tasks/<suite_name>/<variant>.task`。root 即 `my_tasks/`,挂载方式三选一(可叠加):
   - `bench_run.py --task-root my_tasks`(内部会写回 `os.environ`,子进程 worker 继承);
   - 环境变量 `ROBOSIMSTUDIO_TASK_ROOTS`(os.pathsep 分隔多个);
   - 代码 `bench.add_task_root(path)`。
   默认 root:`<checkout>/tasks` 和 `<checkout>/<collection>/tasks`(本 checkout 未随附内容)。
2. **注册文档引用的资产**:`register_asset(Body.from_spec(rss.box(...), name="cube_50mm"))`。可变形状用 `robosimstudio_materials` 的 spec(sheet/sponge/rod/...)。资产注册放在任务目录的 `loader.py` 或 `assets.py` 里(发现时随 suite import 执行);没有 loader 也行(generic loader,但没有任务专属算术)。
3. **需要自定义初始分布时**:在任务目录旁写 sampler 函数并 `bench.register_sampler` 注册,或用内置 `fixed / grid_xy_quat / move_near`。
4. **需要自定义物理/相机时**:任务目录的 `staging.py` 里 `bench.register_arrangement` / `register_camera_rig`,文档里写版本化名字。
5. **写 policy**:routine(一个模块,`Routine` 类)或 graph 文件夹(`workflow.json` + 脚本,Graph-as-Policy 运行时,`--extra gap`),job/文档里点路径或 label 引用。
6. **跑**:`bench_run.py`(见上)或纯库三行:
   ```python
   import robosimstudio_bench as bench
   task = bench.task(DOCUMENT); env = bench.Env(task); result = bench.rollout(env, policy)
   ```
7. **多任务 sweep**:写 `my_jobs.py` 声明 `JOBS: list[JobSpec]`,`--jobs my_jobs.py --workers N`。
8. **交互看**:`rss.view(env)`,目标面板在场景旁,拖方块进区域 goal 变真。

## 5. 关键文件索引

| 关注点 | 文件 |
| --- | --- |
| 包总览/扁平 API | `robosimstudio_bench/__init__.py`(`bench.task/Env/rollout/...` 惰性导入表) |
| 管线总览 | `robosimstudio_bench/taskbuild/__init__.py` docstring |
| 文档语言 | `robosimstudio_bench/taskdoc/{reader,ast,parse,typecheck}.py` |
| 发现/注册 | `robosimstudio/roots.py`、`taskbuild/{discovery,registry}.py` |
| lowering | `taskbuild/lower.py`;staging:`taskbuild/staging.py`;episodes:`taskbuild/episodes.py` |
| 评分 | `robosimstudio_bench/goals/{bind,goal,combinators,reward,evaluate}.py` |
| 环境 | `envs/env.py`;fleet:`envs/fleet.py` |
| policy | `solutions/{base,declared}.py` |
| 运行 | `run/{runner,jobs,pool,summary}.py`;CLI:`scripts/bench_run.py` |
| 示例 | `examples/06_tasks/`(文档任务入门到各材料计分)、`examples/08_demos/`(整装 demo)、`examples/07_policies/`(graph) |
| 配对矩阵 | `taskbuild/matrix.py` |

## 6. 陷阱与注意

- **episode id ≠ 不同布局**。内置 suite 多为 `count=1, sampler=fixed`,`--episodes 0:32` 是*同一布局的 32 次试验*(free clock 下图策略确有差异,但测的是 run-to-run 方差不是泛化)。要布局多样性,给 variant 换会变的 sampler。
- **文档不写 solver 数值**,只写版本化名字;没注册的名字在 lowering 期失败。
- **组合子/reward 形式是闭合集**,扩展靠铸造 measure 原子(代码),加了组合子要改 golden 测试。
- **goal 的 handler 缺失在编译期报**,报错即"目录缺 X"——authoring 循环里优先修 catalog 而不是改文档。
- **`:objects` 的类型必须已注册**,否则 typecheck 报 `CATALOG_GAP`。
- **任务目录自包含**:它引用的资产、routine、graph 都在自己文件夹里(`(:graph ...)` 相对路径按 `home` 解析);没有共享区,两个任务在同一 cell 各自声明,注册表接受相同声明、拒绝冲突声明。
- **suite 加载是急切的**:`list_tasks()` 就会读全部文档,坏任务当场炸并指名目录——写新任务时第一次列举就是第一次体检。
