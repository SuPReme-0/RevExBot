# Repository Status, Verification Audit & Resumption Checklist

> **Current State:** **ON HOLD** (Last commits: `main`/`moe` on `2026-06-11`, `ase` on `2026-06-13`)

This file captures an honest engineering audit of the repository as of June 2026 so that resuming work later takes minutes instead of days of reverse-engineering.

---

## 1. What Is Complete & Verified in the Repo

- **Physical Robot Digital Twin (`assets/`):**
  - Complete Xacro macros (`master_assembly.xacro`, `hri_hand.xacro`) and compiled `assets/urdf/revexbot1.urdf` (`106` links, `105` joints, `39` actuated DOFs + `30` mimic hand joints, `34.25 kg`, `1.30 m` height).
  - Visual & collision `.STL` meshes for all body segments and both dexterous hands (`assets/meshes/`).
  - URDF/MJCF/USD conversion utilities (`assets/scripts/compile_urdf.py`, `compile_mjcf.py`, `convert_to usd.bat`).
- **Fabrication & PCB Hardware (`hardware/`):**
  - `170`-entry mechanical fabrication vault (`RVX1/100`–`700`) with automated manifest generator (`hardware/mechanical/scripts/generate_fabrication.py`) and `FABRICATION_MANIFEST.csv`/`.json`.
  - Complete KiCad 8 carrier PCB (`hardware/electrical/motion_control/board/`) for Radxa CM5 + Linux Device Tree Overlay (`mcb-io.dts`) + WireViz harness (`wiring.yaml`, `wiring.svg`).
- **MoE Branch (`main` / `moe`):**
  - Complete environment configurations (`revex_loco_cfg.py`, `revex_agile_cfg.py`, `revex_combat_cfg.py`, `revex_dance_cfg.py`, `revex_precision_cfg.py`, unified `revex_scene_cfg.py`).
  - `RevExMoEPolicy`, `MoEPPOAgent`, RL-Games/SKRL trainers, `export_moe_onnx.py`, and the Tick-Tock `master_factory.py` + `video_ingestion_daemon.py` orchestration scripts.
- **ASE Branch (`ase`):**
  - Complete 5-stage Data Forge (`scrape_youtube.py`, `ingest_media.py`, `extract_kinematics.py`, `retarget_urdf.py`, `build_library.py`) + `MotionLibraryManager` + `validate_library.py` + `play_motion.py`.
  - Complete `RevExAseEnv` / `RevExAseEnvCfg` / `custom_mdp.py` / `ASEHistoryPolicy` / `ASEDiscriminator` / `VariationalMotionEncoder` / `train.py` / `play.py` / `export_onnx.py`.
  - Pre-train test suite (`revex_ext/tests/test_kinematics.py`, `test_motion_manager.py`, `test_env_bounds.py`).

---

## 2. Known Pre-Training Integration Gaps (Fix Before Launching GPU Runs)

Before running `forge.bat` or `run.bat` on an Isaac Lab workstation, resolve these exact items discovered during static analysis of the `ase` branch:

| # | Severity | Location | Issue | Fix Needed When Resuming |
|---|---|---|---|---|
| 1 | **Blocker** | `train.py`, `play.py`, `export_onnx.py`, `build_library.py` | Imports `from revex_ext.agents.ase_policy import ...`, whereas the file is located at `revex_ext/models/ase_policy.py` (no `agents/` directory exists on `ase`). | Update imports to `revex_ext.models.ase_policy` (or re-export from `agents/`). |
| 2 | **Blocker** | `train.py:62`, `play.py:47`, `export_onnx.py:77` | Calls `ASEHistoryPolicy(..., act_dim=act_dim, ...)`, but `ASEHistoryPolicy.__init__` signature only accepts `(obs_dim, critic_obs_dim, latent_dim=16)` (39 DOFs hardcoded in split heads). | Remove `act_dim` kwarg or add `act_dim` validation in `ASEHistoryPolicy.__init__`. |
| 3 | **Blocker** | `motion_library_manager.py:107,136` | Sets `data["is_loco_mode"]`, which is missing from `_ensure_ase_data()` in `revex_ext/envs/custom_mdp.py`. | Add `"is_loco_mode": torch.ones(num, dtype=torch.bool, device=dev)` in `_ensure_ase_data`. |
| 4 | **Blocker** | `revex_ext/assets/robot.py:10` vs `assets/scripts/convert_to usd.bat:19` | `robot.py` expects `assets/usd/revexbot.usd`, while `convert_to usd.bat` outputs `assets/usd/revexbot1.usd` (and `assets/usd/` has not been generated/committed yet). | Align filename (`revexbot.usd` vs `revexbot1.usd`) and run `convert_to usd.bat` in Isaac Lab env. |
| 5 | **Blocker** | `revex_ext/setup.py:85` | `setup.py` sits inside `revex_ext/` and calls `find_packages(include=["revex_ext", "revex_ext.*"])`, which misses subpackages unless invoked from root or mapped via `package_dir={"revex_ext": "."}`. | Fix `package_dir` mapping so `pip install -e revex_ext` registers `revex_ext.*` cleanly. |
| 6 | **Warning** | `revex_ext/tests/conftest.py:2` | Unconditionally imports `omni.isaac.lab.app.AppLauncher` at module import time, preventing CPU-only unit tests (`test_kinematics.py`, `test_motion_manager.py`) from running outside an Isaac Lab environment. | Move `AppLauncher` import inside the `isaac_sim` fixture body. |
| 7 | **Artifact Gap** | `data/` & `checkpoints/` | No `unified_motion_library.json` dataset or trained `.pt` / `.pth` / `.onnx` artifacts exist yet (`data/` is gitignored). | Run `forge.bat` -> `validate_library.py` -> `play_motion.py` -> `run.bat 1` -> `run.bat 2`. |

---

## 3. Clean Resumption Workflow

1. **Fix the 6 integration mismatches** listed above on the `ase` branch.
2. **Generate USD Asset:** Run `assets/scripts/convert_to usd.bat` inside the `isaaclab` Python 3.10 environment.
3. **Run Unit & Isaac Lab Pre-Train Checks:** Execute `pytest revex_ext/tests/` to verify kinematics, motion manager, and extreme-action NaN safety.
4. **Build & Validate Motion Library:** Run `revex_ext/pipeline/forge.bat`, then `validate_library.py` and `play_motion.py` to visually confirm analytical IK quality in PhysX.
5. **Execute Phase 1 -> Phase 2 Training & Export:** Run `run.bat 1`, transfer checkpoint into `run.bat 2`, export `ase_policy.onnx`, and benchmark against the `moe` branch if pursuing Sim-to-Real hardware fabrication.
