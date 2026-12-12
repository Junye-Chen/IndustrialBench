# For the agent working in this repository

RoboSimStudio is a Newton-native simulation toolkit. Packages:

- `robosimstudio/`: the core API; builds and steps scenes.
- `robosimstudio_materials/`: the shipped kinds of deformable thing -- cloth,
  soft bodies, the rope, paper, bags, the brush, tape, cutting, the granular, liquid and
  dough materials on the implicit MPM, and water on Genesis's SPH -- one module or
  package each; it imports only `robosimstudio`.
- `robosimstudio_studio/`: a browser page over any scene.
- `robosimstudio_bench/`: tasks and their scoring.
- `robosimstudio_policy_agent/`: policies as graphs of robot tools.
- `robosimstudio_real2sim_agent/`: the live page that rebuilds a `scene.py`
  on every save, and the `./ctl` command line onto it.

## Setup

[uv](https://docs.astral.sh/uv/) is the only requirement; the first `uv run`
builds the environment. A GPU is needed only by the `medium` and `slow` tiers;
without one `export UV_NO_GROUP=rtx` leaves out the 1.8 GB path tracer.
`uvx pre-commit install` puts ruff on every commit.

## How the library is put together

Imports go one way, and the partition is load-bearing (the full story is the
docstring of `robosimstudio/__init__.py`):

- `robosimstudio/` is the core tier, in layers: `core` (one Newton scene made
  steppable, controllable, observable) under `specs` (the frozen IR the layers
  above it speak) under `scene` (the compiler) under `sim` (the front door:
  `Scene`, `Sim`, `Ref`). `engines/` couples foreign engines -- SuperDex,
  Genesis -- beside Newton through the duck-typed `CosimBridge` protocol;
  `solvers/` holds the IK, motion and render solvers.
- The flat `rss.` namespace is core-tier only and resolved lazily (PEP 562):
  `import robosimstudio` names nothing. Benchmark names (`Env`, `get_task`)
  are imports from `robosimstudio_bench`, never `rss.`.
- Content is not in the packages: a shipped kind is one module in
  `robosimstudio_materials/` found by a registry scan, and a task is a
  directory found by scanning the roots `robosimstudio/roots.py` declares.
- Where a scene runs is one rule (`robosimstudio/machine.py`):
  `device="auto"|"cpu"|"cuda"`, or `ROBOSIMSTUDIO_DEVICE` for a whole shell.
  Physics follows the device -- a CPU build swaps in the CPU backends by
  itself -- and the renderer runs where the physics does
  (`ROBOSIMSTUDIO_RENDERER`). `python -m robosimstudio.machine` answers for a
  shell.

## Read first

1. [`README.md`](README.md): what is here and how to run it.
2. [`examples/00_getting_started/README.md`](examples/00_getting_started/README.md)
   (`Scene`, `Sim`, `Ref`, the constructors) and each example folder's README. Poses
   are in the cell's work-surface frame: `at=(0, 0, 0.2)` is 200 mm over the
   middle of the bench, whatever bench (frames and units:
   [`examples/live/REFERENCE.md`](examples/live/REFERENCE.md#frames-and-units)).
3. `examples/`: numbered scripts, shortest first. `robosimstudio_materials/cloth.py`,
   `robosimstudio_materials/soft.py`, `robosimstudio_materials/rod/`,
   `robosimstudio_materials/paper.py`, `robosimstudio_materials/bag.py`,
   `robosimstudio_materials/brush.py`, `robosimstudio_materials/tape.py`,
   `robosimstudio_materials/cutting/` (over a vendored walk-on-spheres cage cutter),
   `robosimstudio_materials/{granular,liquid,dough}.py` (over the shared
   `robosimstudio_materials/mpm/`) and `robosimstudio_materials/water.py` are the
   shipped cloth, soft-body, rope, paper, bag, brush, tape, cutting, particle-material and
   water implementations; read them to see how each works.

## Checks

These gate a change to the library. A twin built in `examples/live/` is not one:
do not run the tiers for it, and do not add its tests to `tests/`.

- `uv run python scripts/testrun.py --tier fast`: no GPU, gates every commit.
- `uv run --extra cpu --no-group rtx python scripts/testrun.py --tier cpu`: no
  GPU; builds and steps scenes on a CPU (MuJoCo's C library, SuperDex).
- `uv run --extra gap python scripts/testrun.py --tier medium`: needs the GPU;
  builds and steps scenes.
- `uvx ruff@0.16.1 check . && uvx ruff@0.16.1 format . --check`.
- One test module: `uv run python -m unittest tests.test_cosim_contract` --
  the runner is stdlib unittest, and `scripts/testrun.py --list` names every
  module and its tier. Every `tests/test_*.py` declares
  `TIER = "fast" | "medium" | "slow" | "cpu"`, read by AST, never by import;
  the runner refuses a module without one.
- An optional backend (mujoco, torch, trimesh, viser, scipy, superdex,
  genesis, ...) is imported inside the function that needs it, never at module
  scope: ruff's banned-module-level-imports rule enforces it, and a base
  install never pays for a backend it does not use.
- An example folder's README sections are written by
  `scripts/example_readmes.py` from its scripts' docstrings; run it (or
  `--check`) rather than editing the marked block.
- `examples/live/run/` and `examples/live/twins/` are not committed. A commit message is a lowercase
  `area:` prefix and one declarative sentence
  (`studio: the room, and lights that match the render`).

## Real to sim: a real bench, scene or clip, rebuilt on the live page

When asked to rebuild a real scene from a photo or video, match a reference,
twin a real cell, or build a scene interactively, work on the live page in
[`examples/live/`](examples/live/README.md), in a folder of the twin's own that
`./ctl new` makes there: edit its `scene.py`, and the open page rebuilds it on
every save. **Read
[`examples/live/AGENTS.md`](examples/live/AGENTS.md) whole before the first
edit**: it is the method -- how to work the page, what a finished twin is
(the robot moves things only through its fingers' contact), and what the report
says. Every command, output file and reading is in
[`examples/live/REFERENCE.md`](examples/live/REFERENCE.md), and
`./ctl <command> --help` gives a command's flags.
