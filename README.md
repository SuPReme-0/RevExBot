<div align="center">

# RevExBot – Full-Stack Humanoid Robotics & Deep RL Platform

[![Apache License 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-On%20Hold%20(Jun%202026)-amber.svg)](docs/ROADMAP_AND_GAPS.md)
[![Python 3.10](https://img.shields.io/badge/python-3.10-blue.svg)]()
[![NVIDIA Isaac Lab](https://img.shields.io/badge/isaac_lab-powered-76B900.svg)]()

An end-to-end infrastructure for designing, simulating, and controlling a **1.30 m, 39-DOF humanoid robot** with dexterous hands—bridging CAD/PCB hardware, automated online video motion harvesting, and NVIDIA Isaac Lab reinforcement learning.

![RevExBot Hero Showcase](docs/images/revexbot-showcase.png)

[Documentation Hub](docs/README.md) • [Architecture Guide](docs/ARCHITECTURE.md) • [Status & Roadmap](docs/ROADMAP_AND_GAPS.md) • [Hardware](hardware/electrical/README.md) • [RL Extension](revex_ext/README.md)

</div>

---

## Project Status: On Hold

Active engineering ran from **May 2026 to June 2026** across mechanical CAD, custom PCB design, video-to-kinematics data ingestion, and two reinforcement learning architectures (`main`/`moe` and `ase`). The repository is currently **on hold** prior to resolving final pre-training integration fixes, executing multi-day GPU training runs, and fabricating hardware.

For a complete readiness audit and resumption checklist, see [**`docs/ROADMAP_AND_GAPS.md`**](docs/ROADMAP_AND_GAPS.md).

---

## Executive & Technical Overview

| Layer | What Was Built | Audience Takeaway |
|---|---|---|
| **1. Video Data Forge** (`revex_ext/pipeline/`) | YouTube harvester (`yt-dlp`, 86 queries), optical-flow scene splitter (`OpenCV`), 3D pose extractor (`YOLOv8n-pose` + `MediaPipe` 75 landmarks), analytical IK retargeter, and SLERP motion library compiler. | Replaces expensive motion-capture studios with automated public-video skill extraction. |
| **2. Dual RL Paradigms** (`ase` vs. `main`/`moe`) | **ASE (`ase` branch):** Unified `ASEHistoryPolicy` (Causal 1D-CNN, Split-Head Body/Hand actor, Zoned Exploration, Asymmetric Critic) + Spectral-Norm AMP Discriminator.<br>**MoE (`main`/`moe` branches):** 5 isolated RL-Games specialist experts orchestrated by an SKRL Gating Router (`RevExMoEPolicy`). | Contrasts modular specialist routing against a single continuous latent policy for edge efficiency. |
| **3. Sim-to-Real & Edge** (`revex_ext/scripts/`) | Mass/CoM/PD-gain randomization, "ice-finger" friction randomization, action delay injection, and actor-only **ONNX Opset 17** export with baked `[-1, 1]` `tanh` bounds. | Hardens policies for real-world sensor noise and prevents servo over-extension on edge hardware. |
| **4. Physical Robot Twin** (`assets/`, `hardware/`) | **39-DOF URDF/Xacro** (`1.30 m`, `34.25 kg`, `106` links, `HRI-Hand` prismatic grippers), **170-part STEP fabrication vault**, and a **KiCad 8 Radxa CM5 PCB** (`mcb-io.dts`, 6× CAN-FD, `LSM6DSV` IMU). | Ensures simulated joint limits, torques, and sensor layouts match manufacturable hardware. |

![RevExBot System Architecture](docs/images/revexbot-architecture.png)

---

## Repository Structure

```text
RevExBot/
├── assets/
│   ├── meshes/                 # STL visual & collision meshes (body + left/right HRI hands)
│   ├── scripts/                # compile_urdf.py, compile_mjcf.py, convert_to usd.bat
│   ├── urdf/                   # Compiled revexbot1.urdf (39 actuated DOFs + 30 mimic joints)
│   └── xacro/                  # master_assembly.xacro & hri_hand.xacro
├── docs/
│   ├── index.html              # Interactive Design & Architectural Overview (GitHub Pages / local preview)
│   ├── README.md               # Documentation Hub & Dual-Audience Overview
│   ├── ARCHITECTURE.md         # Finalized Thesis & Deep-Dive Architecture (MoE -> ASE, Data Forge, Hardware)
│   ├── ROADMAP_AND_GAPS.md     # Exact Pre-Training Audit & Resumption Checklist
│   ├── PORTFOLIO_ENTRY.json    # Verified portfolio metadata JSON (with docs preview & thumbnail URLs)
│   └── images/                 # Showcase render, revexbot.webp thumbnail, architecture & CAD blueprints
├── hardware/
│   ├── electrical/             # KiCad 8 Radxa CM5 carrier PCB, mcb-io.dts, WireViz harness
│   └── mechanical/             # 170 STEP files (ALU_7075, MJF_PA12, SML_316L, OTS) + BOM
├── revex_ext/                  # Isaac Lab Out-of-Tree RL Extension
│   ├── assets/                 # Isaac Lab ArticulationCfg (REVEX_BOT_CFG)
│   ├── cfg/                    # Workstation hardware & Phase 1 / Phase 2 YAML configs
│   ├── envs/                   # RevExAseEnv, RevExAseEnvCfg, custom_mdp gated rewards
│   ├── models/                 # ASEHistoryPolicy, CausalHistoryEncoder, ASEDiscriminator, VIB
│   ├── pipeline/               # 5-stage Data Forge + O(1) MotionLibraryManager + FFmpeg LFS
│   ├── scripts/                # train.py, play.py, play_motion.py, export_onnx.py, validate_library.py
│   └── tests/                  # Pre-train kinematics, motion manager, and env-bounds tests
├── LICENSE                     # Apache License 2.0
├── REFERENCES.md               # Open-source hardware & kinematics acknowledgments
└── README.md                   # Project landing page
```

> **Note on Branches:** `ase` (currently checked out) holds the unified Adversarial Skill Embeddings architecture and 5-stage Motion Forge. `main` and `moe` preserve the modular 5-Expert Mixture of Experts architecture (`RevExMoEPolicy`, `MoEPPOAgent`, and `master_factory.py` Tick-Tock VLM factory).

---

## Physical Digital Twin (`RVX1`)

![RevExBot CAD Digital Twin](docs/images/revexbot-cad-kinematics.png)

- **Mechanical Manufacturing Vault (`hardware/mechanical/`):** `170` STEP components categorized into `OFF_THE_SHELF` (`67`), `MJF_PA12` nylon (`44`), `ALU_7075` CNC aluminum (`39`), and `SML_316L` metal 3D-printed stainless (`20`), indexed in [`FABRICATION_MANIFEST.csv`](hardware/mechanical/FABRICATION_MANIFEST.csv) and [`FABRICATION_MANIFEST.json`](hardware/mechanical/FABRICATION_MANIFEST.json).
- **Motion Control Board (`hardware/electrical/`):** Carrier board for the **Radxa CM5** designed in KiCad 8 with LCSC assembly IDs, onboard `LSM6DSV` IMU, `3` native Rockchip CAN 2.0 buses + `3` SPI-to-CAN `MCP2518FD` bridges (`mcb-io.dts`), and XT30(2+2) wiring definitions (`wiring.yaml`, `wiring.svg`).

---

## Documentation & Next Steps

- **Interactive Showcase Overview:** [`docs/index.html`](docs/index.html)
- **Full Documentation Hub (GitHub Preview):** [`docs/README.md`](docs/README.md)
- **Finalized Design & System Deep Dive:** [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- **Pre-Training Audit & Resumption Guide:** [`docs/ROADMAP_AND_GAPS.md`](docs/ROADMAP_AND_GAPS.md)
- **RL Extension Quick Start:** [`revex_ext/README.md`](revex_ext/README.md)

---

## License & Acknowledgments

Licensed under the **Apache License 2.0** — see [`LICENSE`](LICENSE).  
Builds upon open-source hardware work acknowledged in [`REFERENCES.md`](REFERENCES.md) (`asimovinc/asimov-1`, `hj26-park/HRI-Hand-ROS`, and `Adattilio/AdvancedInmoovHead`).
