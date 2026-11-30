# RevExBot System Architecture Guide

*Written for both **executive / management** reviewers (focusing on why each architectural choice exists and what problem it solves) and **technical** reviewers (referencing exact modules, mathematical safeguards, and hardware interfaces in this repository).*

![RevExBot System Architecture](images/revexbot-architecture.png)

---

## 1. The Core Problem & Design Philosophy

Building an autonomous humanoid robot requires solving two bottlenecks simultaneously:
1. **The Data & Skill Bottleneck:** Motion-capture studios are expensive and slow, and hardcoding separate controllers for walking, balancing, striking, dancing, or grasping does not scale.
2. **The Sim-to-Real Hardware Gap:** Policies trained in fast physics simulators often fail on physical hardware because simulation either ignores actuator limits, leaks future sensor frames, lets heavy leg torques corrupt delicate finger control, or cannot run deterministically on embedded compute.

RevExBot addresses both bottlenecks through **four tightly coupled subsystems**:
- **Hardware Digital Twin (`assets/`, `hardware/`)** — Grounded in real CAD tolerances, actuator limits, and a custom embedded PCB.
- **Automated Video-to-Kinematics Data Forge (`revex_ext/pipeline/`)** — Converts raw online video into robot-compatible motion clips.
- **Dual Reinforcement Learning Paradigms (`ase` vs. `main`/`moe` branches)** — Evaluates modular multi-expert routing against a single continuous-latent policy inside NVIDIA Isaac Lab.
- **Sim-to-Real Hardening & Edge Export (`export_onnx.py`)** — Randomizes physics and exports safety-clamped inference graphs for edge deployment.

### Finalized Design Thesis (Design Freeze Decision — June 2026)

To lock in a cohesive blueprint before putting the project on hold, RevExBot's architectural evolution converged as follows:
1. **Standardized Physical Target (`RVX1`):** Lock on a `1.30 m`, `34.25 kg`, `39`-DOF humanoid twin with `12`-DOF tendon-driven `HRI-Hand` assemblies and a Radxa CM5 carrier PCB (`6×` CAN-FD buses) so every AI constraint matches real actuator and compute budgets.
2. **Zero-Mocap Acquisition (`Universal Motion Forge`):** Standardize on the portable 5-stage `yt-dlp` → Farneback optical flow → `YOLOv8n-pose` + MediaPipe → analytical `arctan2` IK → SLERP library pipeline on `ase` (preserving the `Qwen2.5-VL-3B` + `SMPL-X` Tick-Tock factory on `main`/`moe` as an alternative automated tagging backend).
3. **Control Convergence (`MoE` → `ASE`):** While the `main`/`moe` branch proved modular 5-expert isolation (`184`-float parity + Gumbel-Softmax Top-2 routing), carrying five separate networks, normalizers, and multi-stage distillation pipelines increases edge deployment overhead. **Unified ASE (`ase` branch)** is therefore finalized as the primary target architecture: one compact, strictly causal `ASEHistoryPolicy` that shares a locomotion foundation across diverse skills via a 16-D continuous style manifold and exports cleanly as a single safety-clamped ONNX graph.

---

## 2. Physical Humanoid Platform (`assets/` & `hardware/`)

Before training any AI, RevExBot was engineered as a manufacturable physical machine (`RVX1`), compiled cleanly into simulation formats (`xacro` -> `URDF` -> `MJCF` / `USD`).

![RevExBot CAD Digital Twin](images/revexbot-cad-kinematics.png)

### Mechanical & Kinematic Specifications (`assets/urdf/revexbot1.urdf`)
- **Physical Envelope:** `1.30 m` standing height, `34.25 kg` total simulated mass, `106` rigid links, `105` joints (`57` revolute, `12` prismatic, `36` fixed).
- **39 Actuated Degrees of Freedom (DOFs) + 30 Mimic Hand Joints:**
  - **Legs (`14 DOFs`):** Hip Pitch (`120 Nm`), Hip Roll (`100 Nm`), Hip Yaw (`80 Nm`), Knee (`150 Nm`), Ankle Pitch (`80 Nm`), Ankle Roll (`50 Nm`), and Articulated Toes (`30 Nm`).
  - **Torso & Neck (`3 DOFs`):** Waist Yaw (`150 Nm`), Neck Yaw & Pitch (`20 Nm`) supporting an `AdvancedInmoovHead`-derived head shell.
  - **Arms (`10 DOFs`):** Shoulder Pitch/Roll (`80 Nm`), Shoulder Yaw (`60 Nm`), Elbow (`60 Nm`), Wrist Yaw (`30 Nm`).
  - **Dexterous Hands (`12` Prismatic + `30` Mimic):** Derived from `HRI-Hand-ROS` (`assets/xacro/hri_hand.xacro`). Each finger is driven by a single compact linear prismatic actuator (`0–10.3 mm` stroke, `3.0 N` limit) coupled across MCP/PIP/DIP joints via mechanical mimic multipliers (`100x`).
- **Manufacturing Vault (`hardware/mechanical/`):** `170` production STEP files indexed in `FABRICATION_MANIFEST.csv` and `.json` across 7 sub-assemblies (`100` Torso, `200` Waist, `300` Right Arm, `400` Left Arm, `500` Right Leg, `600` Left Leg, `700` Head):
  - `67` Off-the-Shelf (`OFF_THE_SHELF`) hardware parts
  - `44` Multi-Jet Fusion Nylon (`MJF_PA12`) structural shells
  - `39` CNC-machined 7075 Aluminum (`ALU_7075`) load-bearing brackets
  - `20` Selective Laser Melted 316L Stainless Steel (`SML_316L`) high-stress parts

### Electrical & Edge Compute (`hardware/electrical/`)
- **Custom Carrier PCB (`motion_control/board/`):** Full KiCad 8 schematic and PCB layout (with LCSC BOM IDs for turnkey assembly) hosting a **Radxa CM5** System-on-Module, XT30 5V power input, UART TTL debug, and an onboard **LSM6DSV IMU** (plus external I2C support).
- **6× CAN-FD Control Topology (`mcb-io.dts`):** Custom Linux Device Tree Overlay enabling `3` native Rockchip CAN 2.0 interfaces (`can0`–`can2`) plus `3` SPI-to-CAN `MCP2518FD` bridges (`can3`–`can5` over `spi0` at 20 MHz) partitioned cleanly into:
  - `C0`: Left Leg | `C1`: Right Leg | `C2`: Right Arm | `C3`: Left Arm | `C4`: Waist-Neck | `C5`: BMS
- **Wiring Blueprint (`wiring/`):** Complete pin-to-pin WireViz harness specification (`wiring.yaml`, `wiring.svg`) using XT30(2+2) power + CAN-H/L connectors.

---

## 3. Data Forge: Zero-Mocap Video Ingestion (`revex_ext/pipeline/`)

**For Management:** Motion capture studios cost tens of thousands of dollars and limit skill diversity. RevExBot's Data Forge turns free public workout, martial arts, dance, and object-interaction videos into clean, joint-safe robot motion data automatically.

### `ase` Branch Pipeline (5-Stage Automated Forge — `forge.bat`)
1. **Targeted Harvesting (`scrape_youtube.py`):** Runs `yt-dlp` across **86 curated search queries** spanning 12 categories (`locomotion_*`, `agility_*`, `combat_*`, `dance_*`, `precision_*`), filtering live streams and extreme durations, deduplicating titles at **80% similarity** (`difflib`), and saving atomically with bundled Git-LFS `ffmpeg.exe`/`ffprobe.exe`.
2. **Motion-Pause Scene Splitting (`ingest_media.py`):** Downscales video to `256×144` grayscale, applies Gaussian blur, and measures **Farneback dense optical flow** across `os.cpu_count() // 2` threads. Automatically slices long videos into `1.5s–8.0s` atomic skill clips whenever motion pauses, exporting frame-accurate CRF-18 MP4s without audio.
3. **3D Holistic Pose Extraction (`extract_kinematics.py`):** Uses **YOLOv8n-pose** to locate the primary person, applies **aspect-ratio-preserving gray letterbox padding** (`512×512`) so MediaPipe proportions never distort, and extracts **75 3D metric world landmarks** (`33` body + `21` left hand + `21` right hand). Missing/occluded hands fall back cleanly to a wrist-translated neutral fist pose rather than injecting zeroed spikes.
4. **Analytical Kinematic Retargeting (`retarget_urdf.py`):**
   - Aligns MediaPipe coordinates (`+X right, +Y up, +Z fwd`) into Isaac Lab's `Z-up / X-forward` frame.
   - Solves limb orientation analytically using upper/lower limb vector planes and **stable `arctan2` extremity projection** (avoiding iterative IK convergence failures), mirrors left/right joint conventions, and clips strictly inside 39-DOF URDF joint limits (`LOWER_LIMITS` / `UPPER_LIMITS`).
   - Applies padded **Savitzky-Golay (`savgol_filter`) zero-phase smoothing**, computes true local-frame quaternion angular velocities, anchors foot height to the floor plane, and derives binary foot-contact schedules.
5. **Library Compilation & Pre-Flight Verification (`build_library.py`, `validate_library.py`, `play_motion.py`):**
   - Computes 16-D `latent_z` embeddings via `VariationalMotionEncoder` and kinematic signatures (`mean_base_vel_mag`, `mean_vertical_com_disp`, `mean_contact_duty`).
   - Synthesizes smooth **within-category** transitions using **SLERP quaternion interpolation** (never blending incompatible skill categories at compile time) into `unified_motion_library.json`.
   - Before spending GPU hours, `play_motion.py` replays clips through native PhysX PD actuators with **time-dilation clock syncing** (`steps_per_frame = (1/fps)/sim_dt`) to visually confirm physical feasibility.

### `main` / `moe` Branch Alternative (`video_ingestion_daemon.py` + `kinematic_retargeter.py`)
The earlier MoE branch explored a **Tick-Tock Single-Node VLM Factory** (`master_factory.py`):
- **Tick (Vision):** `Qwen/Qwen2.5-VL-3B-Instruct` semantic tagging + **Numba JIT-accelerated Sakoe-Chiba DTW** clustering + **SMPL-X** body prior + `DampedIKSolver` with leg-length ratio scaling (`0.595 m / 0.485 m`).
- **Tock (Simulation):** Automatically launches RL-Games domain expert training and SKRL router distillation whenever new video batches finish ingesting.

---

## 4. Deep RL Paradigms: MoE vs. ASE

A signature contribution of RevExBot is implementing and contrasting **two distinct multi-skill humanoid control philosophies**:

| Dimension | Paradigm A: Mixture of Experts (`main` / `moe`) | Paradigm B: Adversarial Skill Embeddings (`ase`) |
|---|---|---|
| **Core Idea** | Train **5 separate specialist policies**, freeze them, and train a fast Gating Router to blend the top-2 experts per timestep. | Train **1 unified policy** conditioned on a continuous 16-D latent style vector `z` learned via an adversarial motion prior. |
| **Environments** | Separate configs (`RevEx-Loco`, `Agile`, `Combat`, `Dance`, `Precision`) unified around a **184-float observation vector** (`scale=0.0` / zero-pad sinks for parity). | Single phase-aware `RevExAseEnv` dynamically gating rewards (`tracking_*_gated`, `tactical_engagement_gated`, `rhythm_*_gated`, `palm_alignment_gated`). |
| **Scale & Frameworks** | **RL-Games** experts (`16,384` envs) + **SKRL** router (`RevExMoEPolicy` + `MoEPPOAgent`). | Custom **PyTorch PPO + AMP** loop (`8,192` envs Phase 1 rough terrain / `4,096` envs Phase 2 flat style). |
| **Skill Blending** | Gumbel-Softmax noisy gating + Soft Top-2 weighted averaging + Load-Balancing & Virtual-Opponent auxiliary losses. | Continuous latent space `z` with **KNN-bounded mixup** (`k=5`, `alpha in [0.2, 0.8]`) blending nearby kinematically compatible clips. |
| **Strengths** | Modularity: updating one expert doesn't break others; easier per-domain reward debugging. | Simplicity & generalization: one compact network on the edge, temporal momentum awareness, smoother cross-skill transitions. |
| **Why Evolved to ASE** | Maintaining 5 separate checkpoints, observation normalizers, and multi-stage distillation pipelines added operational overhead. | Unified training pipeline, asymmetric privileged critic, split-head hand protection, and tighter adversarial stabilization. |

---

## 5. Inside the Universal Motion Model (`ase_policy.py`) & Training Stability (`train.py`)

Several deliberate mathematical and systems safeguards prevent common failure modes in humanoid RL:

1. **Strictly Causal CNN History (`CausalHistoryEncoder`):**
   - *Why:* A single frame cannot tell whether a robot is accelerating forward or falling backward. However, naive convolutions pad both sides and accidentally leak future timesteps during training.
   - *How:* Concatenates each of the `10` past frames with the 16-D style code `z` and applies **left-only zero padding (`F.pad(x, (2, 0))`)** across two 1D convolutional layers (`128 -> 256 -> 256`), guaranteeing zero future leakage at runtime.
2. **Split-Head Output + Zoned Exploration (`ASEHistoryPolicy`):**
   - *Why:* Leg and torso actuators generate up to `150 Nm` torque, whereas delicate finger servos operate at `3.0 N` over `10.3 mm`. Sharing a single final linear head causes massive locomotion gradients to drown out fine manipulation learning.
   - *How:* Splits the `512`-dim trunk into `mean_head_body` (`27` DOFs) and `mean_head_hand` (`12` DOFs), and assigns **zoned learnable exploration scales** (`log_std_loco ≈ -0.847` -> std ~0.6; `log_std_arms = 0.0` -> std ~1.0; `log_std_hands = -2.19` -> std ~0.1).
3. **Asymmetric Actor-Critic:**
   - *How:* The **Actor** uses noisy, delayed onboard-like observations (`10`-frame history, raycasts, IMU, joint state, target relative vectors). The **Critic** receives noiseless, zero-history privileged physics state (true base linear/angular velocity and body friction coefficients) to estimate value accurately without forcing the edge robot to have impossible sensors.
4. **Reset Teleportation Mask (`train.py`):**
   - *Why:* When an environment resets in Isaac Lab, the robot "teleports" from a fallen pose back to an upright stance in a single step. Feeding `(s_fallen, s_reset)` into an adversarial style discriminator teaches it physically impossible teleportation transitions.
   - *How:* Masks resets in both Generalized Advantage Estimation (`mask = 1 - done`) and discriminator batches (`valid_mask = (1 - flat_dones).bool()`).
5. **Adversarial Stabilization (TTUR + Spectral Norm + Accuracy Gating + AMP):**
   - **Spectral Normalization** (`nn.utils.spectral_norm`) on all discriminator layers enforces 1-Lipschitz gradient bounds.
   - **TTUR + SGD Momentum:** Policy updates at `lr=1e-3`, Discriminator at `lr=1e-4` (`SGD`, `momentum=0.9`, `weight_decay=1e-5`) to favor flat, generalizable optima over sharp Adam spikes.
   - **Accuracy Gating:** Skips discriminator backpropagation whenever discriminator accuracy exceeds `85%` (`disc_acc > 0.85`), ensuring the policy always receives useful gradient signal.
   - **Dual `GradScaler` Mixed Precision:** Keeps policy and discriminator FP16 scaling decoupled.
   - **Safe Squashed Sampling:** Clamps `TanhTransform` actions to `[-0.999, 0.999]` before `log_prob` evaluation to prevent `atanh(±1) -> NaN` crashes.
6. **O(1) Step-Time Motion Manager (`MotionLibraryManager`):**
   - Builds padded NumPy arrays on CPU and performs **one-shot GPU transfers** at startup to eliminate VRAM fragmentation, advancing clip phases across thousands of parallel environments in constant time (`O(1)`).

---

## 6. Sim-to-Real Hardening & Edge Deployment

- **Physics Rate & Decimation:** `200 Hz` PhysX simulation (`dt = 0.005`, `4` substeps) with `4x` decimation yielding a **`50 Hz` policy control loop** (`20 ms` step).
- **Domain Randomization (`RevExAseEventsCfg`):**
  - Body mass scale `(0.8, 1.2)`, pelvis/torso/head CoM offset `±2 cm`, friction scale `(0.4, 1.5)`.
  - **"Ice-Finger" Randomization:** Overrides finger contact friction down to `(0.1, 0.4)` so grasping policies don't rely on unrealistically sticky simulator rubber.
  - **Actuator & Perturbation Injection:** Randomizes PD stiffness/damping `(0.7, 1.0)` every `2–6 s`, applies lateral velocity pushes (`±2.0 m/s` Phase 1; `±0.5 m/s` Phase 2), injects `1–2` step stochastic action delays, and applies `5%` dropout on interaction/auxiliary sensor arrays.
- **Hardware-Safe ONNX Export (`export_onnx.py`):** Extracts only the Actor (`CausalHistoryEncoder` -> trunk -> split heads), bakes `torch.tanh` directly into the **ONNX Opset 17** computation graph, and exports `(actor_obs_seq, style_code) -> action ∈ [-1, 1]` with dynamic batch axes for TensorRT / ONNX Runtime execution on the Radxa CM5.
