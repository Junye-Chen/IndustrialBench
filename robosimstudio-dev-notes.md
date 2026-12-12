# RoboSimStudio 开发提示(团队共享)

> **这份文档是干什么的:** 记录我们团队在 RoboSimStudio 上构建 benchmark 过程中踩过的坑和摸清的关键机制,给后续接手的同事看。
> **维护规则:** 发现新的坑或关键信息,直接往对应章节追加,注明日期和发现人。宁多勿漏。
> **配套文档:** 完整的 pipeline 技术详解见同目录 `robosimstudio-benchmark-pipeline.md`(模块级、带源码路径);本文只讲"人话版"的注意事项。

---

## 一、上手前必须知道的三件事

### 1. 加一个任务很便宜,不用写框架代码

一个"任务"就是一个文件夹,里面放一个 `.task` 文本文件,声明:哪个桌子、哪个机器人、场景里有什么物体、成功条件是什么。

框架里跑环境、发动作、算分、统计成功率都是现成的,一行不用写。唯一要写的 Python 是**给文本里的物体名字一个定义**(比如 "cube_50mm = 5 厘米的方块",`register_asset` 注册一下)。

所以自建 benchmark 的工作量 = 写任务文本 + 定义物体 + 定义成功判据,不是搭框架。

### 2. 想要新的成功判据,写个 Python 函数,不要发明新语法

成功条件分两层:

- **外层(逻辑组合)**:"A 且 B"、"保持 1 秒才算"、"先 A 后 B"……一共九种,**封死了不许加**——上游作者故意防的,别去改。
- **内层(具体量什么)**:"方块在不在区域里"、"电缆绕了几圈"、"胶带撕开了多少"……全是 Python 函数,缺什么写什么:输入仿真状态、输出一个数,注册后任务文本里就能用。

判断"该不该扩展"就看这条线:新判据 → 写函数;新逻辑 → 用现成九种组合。

### 3. 跑 32 个 episode,默认是同一个场景重复 32 次

任务的采样器默认是 `fixed`:32 集里物体每次都在**同一个位置**,初始布局一模一样。这测的是"策略稳不稳",不是"泛化好不好"。

想要每集布局不同(大多数 benchmark 的真实需求),必须在任务文本里换采样器,比如 `grid_xy_quat`(位置抖动网格)。

**血泪预警:** 没注意这点的话,报出来 95% 成功率可能只测过一个摆位,换个摆位立马露馅。

---

## 二、踩坑清单

### 环境

- **GitHub 直连超时**(2026-12 确认):用镜像 `gh-proxy.com` 或 `ghfast.top`,格式 `git clone https://gh-proxy.com/https://github.com/xxx/xxx.git`。仓库已配置 `url.insteadOf` 本地改写:remote 写官方地址,流量自动走 `gh-proxy.com`,push 也走。
- **推送到远程需要 token 授权**:本仓库 origin 是 `https://github.com/Junye-Chen/IndustrialBench.git`,凭据存在 `~/.git-credentials-industrialbench`(权限 600,勿提交勿外传),由仓库本地 `credential.helper` 读取。**fine-grained PAT 必须显式勾选目标仓库 + Contents 读写权限**,否则 403 "denied"(认证成功但无仓库权限)。
- **严禁把 token 写进任何被跟踪的文件**(如 CLAUDE.md、AGENTS.md):`.gitignore` 对**已跟踪文件不生效**,`git add .` 照样会提交上去。个人脚本类文件用 `.git/info/exclude` 做本地排除(当前已排除 `switch-claude-profile.sh`),比改 `.gitignore` 干净。
- **没有 GPU 的机器**:`export UV_NO_GROUP=rtx` 跳过 1.8 GB 的路径追踪渲染器;CPU 跑仿真完全可行(MuJoCo C 库)。
- 包管理只有 uv,首次 `uv run` 自动建环境,不需要手动 pip。

### 上游仓库的规矩(改代码前必看)

仓库自带的 `AGENTS.md` 是给 agent 看的规矩,人也一样适用:

- **可选后端(mujoco、torch、trimesh 等)禁止模块级 import**,必须写在函数内部——ruff 强制,新人最容易踩的 lint 坑。
- `tests/` 下每个测试文件必须声明 `TIER = "fast" | "medium" | "slow" | "cpu"` 常量,缺了测试跑不了(按 AST 读,不 import)。
- 提交信息格式:`小写区域: 一句陈述句`,如 `studio: the room, and lights that match the render`。
- `examples/live/run/` 和 `examples/live/twins/` **不提交**。
- 例子 README 的标记区块是脚本从 docstring 生成的,别手编。
- 跑单个测试:`uv run python -m unittest tests.test_xxx`。

### 任务/文档相关的坑

- **任务文档里不许写物理数值**(刚度、频率、视场角),只能写**版本化名字**(如 `mujoco_500hz@v1`)。名字得先在内容侧注册,否则 lowering 期报错。
- **typecheck 报 `CATALOG_GAP` 不是文件写错了**,是"世界缺个东西"(比如没注册 hook 资产)——这时候去补资产注册,别改文档。
- **suite 加载是急切的**:`list_tasks()` 就会构建全部任务变体,坏任务当场炸并指名目录。第一次列举 = 第一次体检。
- **`:objects` 里的物体类型必须已注册**,否则就是上面的 `CATALOG_GAP`。
- 任务目录必须**自包含**(文档、资产、routine、graph 都在自己文件夹里),没有共享区;两个任务用同一个 cell 各自声明,注册表接受相同声明、拒绝冲突的。
- **换场景/机器人跑已有策略是"实验"**:`--scene`/`--embodiment` 必须是任务声明过的配对;强行跑要 `--allow-undeclared-graph`,且会被记录。

### 仿真相关的坑

- **`info["success"]` 永远以 evaluator 为准**,策略代码只能请求结束 episode,不能自己宣称成功(框架层防作弊设计,写自定义 policy 时注意)。
- reset 不是每次重建场景:同一任务的 episode 只重新摆位,所以改了场景定义后要确认 `model_key` 变了才会重建。
- 默认物理下手能"推"物体但"捏"不住;要抓取得用 `rss.MUJOCO_500HZ` 把手和物体放进同一引擎。

---

## 二点五、动态场景(传送带类)支持情况(2026-12-12 调研)

**结论:机制现成,内容要自己写一个模块。**

- **上游就是这么设计的。** `robosimstudio/core/env.py:296` 注释点名 "the conveyor's belt drive, the gravity ramp" 是"实体装 substep 钩子"的典型例子;只是 conveyor kind 没随本 checkout 发布。
- **自定义 kind 模板:** `examples/04_extending/01_new_kind.py`(spec + 实体 + 每 substep 的 warp kernel + 注册,库零修改)。
- **实现路线:**
  - A. 表面速度带(推荐):几何不动,钩子给接触物体施加切向速度,摩擦带着走;
  - B. kinematic mocap 平台连续移动:`robosimstudio/domains/static/welded.py` 的 mocap 通道每步写(出厂用法是每 episode 一次,通道本身支持更频繁);
  - 物体"送入"也可不走物理:sampler 让每 episode 在不同位置生成物体。
- **评分侧零扩展:** `RegionSpec.frame` 可挂物体/静态件坐标系("放进带末料箱"能判);时序组合子 `once/hold-for/after/peak/integral` 表达"在物体离开前抓住/放上去后被运走"。
- **大坑:substep 钩子实体默认不能进复制世界模式(`--num-worlds` wave)**,编译器 fail-safe 拒绝。出路:实体声明 `world_aware=True` 并用 `stepping_model`/`worlds.spread`(见 `robosimstudio/scene/entity.py` 的 docstring),或者只用 `--workers` 进程池(初期推荐)。

---

## 三、变更记录

| 日期 | 人 | 内容 |
| --- | --- | --- |
| 2026-12-12 | Claude(经 chenjunye 确认) | 初版:三大关键机制 + 环境/仓库规矩/任务/仿真四类坑;详见配套 pipeline 文档 |
| 2026-12-12 | Claude | 新增 §二点五:动态场景/传送带调研结论(机制现成、substep 钩子实体与 wave 模式的冲突) |
| 2026-12-12 | Claude | 环境节更新:远程改为 Junye-Chen/IndustrialBench + 代理改写 + token 凭据方案 + 已跟踪文件不受 .gitignore 保护的坑 |
