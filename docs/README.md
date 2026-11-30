# RevExBot Documentation Hub

> **Project Status: ON HOLD** (Active Engineering: May – June 2026)  
> **Repository:** [`priyanshu-ogdev/RevExBot`](https://github.com/priyanshu-ogdev/RevExBot)  
> **Branches:** `ase` (Unified ASE Motion Brain — current workspace) • `main` / `moe` (Modular 5-Expert MoE + VLM Factory)

![RevExBot Hero Showcase](images/revexbot-showcase.png)

---

## Executive Summary (For Management & Stakeholders)

**RevExBot** is an end-to-end humanoid robotics engineering blueprint that connects **physical robot design**, **low-cost AI skill acquisition from public video**, and **edge-ready control policies** in one repository.

- **Business Problem Solved:** Traditional humanoid robots require expensive motion-capture studios ($50k–$250k+) and brittle hand-coded controllers for every new behavior. RevExBot replaces mocap studios with an automated video-to-kinematics pipeline that harvests human motion from ordinary online video and transfers it to a custom-engineered physical humanoid twin.
- **Dual AI Strategy Evaluated:** Rather than betting blindly on a single AI architecture, this project built and contrasted **two state-of-the-art reinforcement learning paradigms**:
  1. **Mixture of Experts (MoE)** (`main` / `moe` branches) — Five specialized "expert" neural networks coordinated by a fast gating router (high modularity and task isolation).
  2. **Adversarial Skill Embeddings (ASE)** (`ase` branch) — A single unified "Universal Motion Model" capable of blending multiple behaviors in one continuous latent space (simpler deployment and smoother skill transitions).
- **Hardware-Software Co-Design:** Alongside the AI pipelines, the repository contains a fabrication-ready **1.30 m, 34.25 kg, 39-DOF humanoid mechanical assembly** (170 STEP parts across CNC aluminum, nylon 3D printing, stainless metal printing, and off-the-shelf components) and a **custom KiCad 8 Radxa CM5 Motion Control Board** with 6 CAN-FD buses.
- **Why On Hold:** Core mechanical CAD, electrical PCB layout, data-ingestion pipelines, simulation environments, and policy architectures were built between May and June 2026. The project is intentionally paused prior to running multi-day GPU training cycles, resolving final pre-training integration fixes, and ordering physical hardware fabrication.

---

## Visual Overview

| End-to-End System Architecture | Actual 3D CAD / URDF Digital Twin |
|---|---|
| [![System Architecture](images/revexbot-architecture.png)](images/revexbot-architecture.png) | [![CAD Digital Twin](images/revexbot-cad-kinematics.png)](images/revexbot-cad-kinematics.png) |
| *Pipeline flow across Data Forge, Isaac Lab (MoE vs. ASE), Sim-to-Real, and Edge Hardware.* | *Shaded render directly from `assets/urdf/revexbot1.urdf` and STL meshes (1.30 m, 39 DOFs).* |

---

## Documentation Directory

| Document | Audience | What You Will Find |
|---|---|---|
| [**`index.html`**](index.html) | Management & Technical Leads | Interactive Design & Architectural Overview page (dual Management/Technical lens toggle, zoomed diagrams, and finalized MoE -> ASE thesis; works locally or via GitHub Pages). |
| [**`ARCHITECTURE.md`**](ARCHITECTURE.md) | Management & Technical Leads | Plain-English + deep technical walkthrough of the finalized thesis, Data Forge, ASE vs. MoE architectures, Universal Motion Model, optimization tricks, Sim-to-Real hardening, and physical CAD/PCB hardware. |
| [**`ROADMAP_AND_GAPS.md`**](ROADMAP_AND_GAPS.md) | Engineering / Resume Reference | Exact snapshot of repository readiness as of June 2026, known pre-training integration bugs to fix first, and step-by-step resumption checklist. |
| [**`PORTFOLIO_ENTRY.json`**](PORTFOLIO_ENTRY.json) | Portfolio / Showcase | Structured, verified JSON metadata with repository-hosted `docs/` preview & thumbnail URLs, ideas, metrics, and tech stack. |
| **`images/`** | Showcase & Docs | `revexbot-showcase.png`, `revexbot.webp` (portfolio thumbnail), `revexbot-architecture.png`, and `revexbot-cad-kinematics.png`. |

---

## Branch Map at a Glance

| Branch | Latest Commit | Focus | Key Modules |
|---|---|---|---|
| **`ase`** *(HEAD)* | `cfc7325` (2026-06-13) | Unified ASE policy, Causal CNN + Split-Head UMM, automated YouTube -> MediaPipe -> analytical IK pipeline, pre-train tests | `revex_ext/models/ase_policy.py`, `revex_ext/envs/revex_ase_env*.py`, `revex_ext/pipeline/*` |
| **`main` / `moe`** | `4561f62` (2026-06-11) | 5-Expert MoE architecture (RL-Games specialists + SKRL gating router), Qwen2.5-VL + SMPL-X Tick-Tock factory | `revex_ext/models/moe_policy.py`, `revex_ext/agents/custom_moe_ppo.py`, `revex_ext/pipeline/master_factory.py` |
| **`master`** | `d9de920` (2026-05-15) | Early structural baseline | Initial robot body framework |
