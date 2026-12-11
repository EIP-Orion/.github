<div align="center">

# 🌌 Orion

### Holistic Infrastructure Defense

[![License: GPLv3](https://img.shields.io/badge/Bellatrix-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![License](https://img.shields.io/badge/Platform-Proprietary-red.svg)](#-license)

**Bridging Linux Cloud Infrastructure and Windows Identity Management into a unified, autonomous security platform.**

[Getting Started](#-getting-started) · [Architecture](#-the-ecosystem) · [Roadmap](#-roadmap) · [Team](#-the-team)

</div>

---

## 📖 Overview

Modern cybersecurity suffers from critical fragmentation — **Linux-dominated cloud infrastructures** and **Windows-based identity management** are monitored in isolation, leaving dangerous blind spots for attackers to exploit.

**Orion** acts as a central nervous system for the enterprise, deploying an ultra-lightweight hybrid agent that operates at the lowest levels of the operating system to provide **total visibility** and **autonomous remediation**.

### Why Orion?

| Challenge | Orion's Answer |
|---|---|
| Siloed monitoring tools | Unified cross-platform agent covering Linux & Windows |
| Slow incident response | Detect, correlate, and block anomalies in under **30 seconds** |
| Limited kernel visibility | **eBPF** (Linux) and **ETW** (Windows) for deep OS-level telemetry |
| Missed lateral movement | Identity-aware correlation linking auth events to system activity |

---

## 🌠 The Ecosystem

Our architecture is organized into seven modules, each named after a star in the Orion constellation:

| Repository | Star Role | Description | License |
|---|---|---|---|
| ⚔️ **Bellatrix** | Protection & Runtime | The *warrior* — Linux (eBPF) and Windows (ETW) agents built in Go, streaming telemetry over mTLS gRPC | GPLv3 (Open Source) |
| 🔴 **Betelgeuse** | Agent Hub | The *heart* — mTLS gRPC hub that authenticates agents, normalizes and batches their events, and relays them to Mintaka | Proprietary |
| 🧠 **Meissa** | Intelligence & Detection | The *brain* — Sigma rules engine (translated to ClickHouse queries) running in a sandboxed enclave; AI behavioral models planned | Proprietary |
| 🔗 **Mintaka** | API Gateway | The *gateway* — Two Go services: ingestion (Betelgeuse → ClickHouse) and output (gRPC + REST over ClickHouse & PostgreSQL → Rigel) | Proprietary |
| 🖥️ **Rigel** | Interface & Business | The *eye* — Wails desktop app (Go backend, Next.js/React frontend, D3 threat graph) | Proprietary |
| 💎 **Saiph** | Contracts & Schemas | The *foundation* — Add-only source of truth for protobuf contracts and ClickHouse/PostgreSQL migrations | Proprietary |
| 🏗️ **Alnilam** | Infrastructure & Cloud | The *backbone* — Cloud/SaaS infrastructure (Kubernetes, ClickHouse, mTLS) and release pipelines | Proprietary |

> 🧪 **orion-test-factory** builds every service from `main` and runs functional, agent, eBPF and performance suites against the full pipeline, with a results dashboard.

```
    ┌──────────────────────────────────────────────────────────────────────┐
    │   ┌──────────────────┐                                               │
    │   │      Rigel       │  Desktop dashboard                            │
    │   │ (Wails/Next.js)  │                                               │
    │   └────────┬─────────┘                                               │
    │            │ REST / gRPC                                             │
    │   ┌────────┴─────────┐                                               │
    │   │  Mintaka Output  │                                               │
    │   └──┬────────────┬──┘                                               │
    │      │            │                ╔═════════════════════╗           │
    │ ┌────┴──────┐ ┌───┴────────┐ alerts║  Secure Enclave     ║           │
    │ │ ClickHouse│ │ PostgreSQL │◄──────╫─ ┌───────────────┐  ║           │
    │ │  (events) │ │  (alerts)  │       ║  │    Meissa     │  ║           │
    │ └────┬──────┘ └────────────┘   ┌──►╫─ │ (Sigma / Go)  │  ║           │
    │      ├──────── events ─────────┘   ║  └───────────────┘  ║           │
    │      │                             ╚═════════════════════╝           │
    │   ┌──┴───────────────┐                                               │
    │   │Mintaka Ingestion │                                               │
    │   └────────┬─────────┘                                               │
    │            │ gRPC stream                                             │
    │   ┌────────┴─────────┐                                               │
    │   │    Betelgeuse    │  Agent hub: normalize & batch                 │
    │   └────────┬─────────┘                                               │
    │            │ mTLS gRPC                                               │
    │      ┌─────┴──────────────────┐                                      │
    │ ┌────┴─────────┐       ┌──────┴───────┐                              │
    │ │  Bellatrix   │       │  Bellatrix   │  Agents                      │
    │ │ (Linux/eBPF) │       │ (Windows/ETW)│                              │
    │ └──────────────┘       └──────────────┘                              │
    └──────────────────────────────────────────────────────────────────────┘
       Saiph: shared protobuf contracts & DB schemas · Alnilam: infrastructure
```

---

## 🛠️ Technical Stack

| Layer | Technology |
|---|---|
| **Agents & API** | Go |
| **Kernel Probes** | C (eBPF programs), ETW providers |
| **Frontend** | TypeScript, Next.js, React, Tailwind, D3.js, Wails (Go backend) |
| **Data Store** | ClickHouse (events, OLAP) · PostgreSQL (alerts) — versioned in Saiph |
| **Communication** | gRPC / protobuf, mTLS (TLS 1.3) between agents and hub |
| **Detection** | Sigma rules engine in a gVisor sandbox · AI risk scoring (planned) |
| **Infrastructure** | Docker, Kubernetes, GitHub Actions, Renovate |

---

## 🚀 Getting Started

> **Bellatrix** is the only open-source component (GPLv3). The other modules are proprietary and available to authorized contributors only. All repositories are private during development.

```bash
git clone https://github.com/EIP-Orion/Bellatrix.git
cd Bellatrix

# Build the agent (configuration is read from environment variables)
go build -o agent ./src/agent
./agent -check-config   # validate the configuration
./agent                 # run
```

> Refer to the [Bellatrix README](https://github.com/EIP-Orion/Bellatrix) for full setup instructions and contribution guidelines.

---

## 📈 Roadmap

Orion's development follows a decoupled, repository-specific strategy to ensure a high-performance, production-ready release by **July 2027**.

### 🗓️ Global Release Timeline

```text
      M1                     M2                     M3                     M4
      ●──────────────────────●──────────────────────●──────────────────────●
   July 2026              Jan 2027               July 2027              Feb 2028
   MVP Pipeline         AD & Cloud Beta         PRODUCTION           Commercialize
```

| Milestone | Codename | Primary Objective | Key Deliverables | Status |
|---|---|---|---|---|
| **M1** | **The Pulse** | **End-to-End Pipeline** | eBPF/ETW capture, gRPC tunnel, and basic Wails dashboard. | ✅ Done |
| **M2** | **Identity Shield** | **Infrastructure & AD** | K8s orchestration, AD monitoring (Kerberos/NTLM), and Sigma rules. | 🟢 In Progress |
| **M3** | **The Sentinel** | **Production Go-Live** | IA behavioral scoring, cross-platform correlation, and active remediation. | ⬚ Planned |
| **M4** | **Orion Prime** | **Market Readiness** | Zero-Trust local decryption, commercial licensing, and expert validation. | ⬚ Planned |

---

### 📂 Repository-Specific Milestones

To maintain high velocity, each module operates on its own technical track:

#### 🛡️ Core Engine (**Bellatrix** & **Betelgeuse**)

* **M1:** Kernel-level interception via eBPF (Linux) and initial ETW identity streams (Windows).
* **M2:** Deep Active Directory monitoring and local hub encryption logic.
* **M3:** Implementation of autonomous remediation (Process Kill/Network Block).

#### 🏗️ Infrastructure & APIs (**Alnilam** & **Mintaka**)

* **M1:** Production-grade Kubernetes deployment and ClickHouse schema for high-speed ingestion.
* **M2:** Security hardening with mTLS and Output API development for PostgreSQL/ClickHouse.
* **M3:** Global scaling and production monitoring for the SaaS environment.

#### 🧠 Intelligence (**Meissa**)

* **M1:** Integration of the Sigma rule engine for deterministic detection.
* **M2:** Release of the IA behavioral scoring model and risk prioritization.
* **M3:** Cross-platform correlation engine (Linux ↔ Windows) to track lateral movements.

#### 🖥️ Dashboard (**Rigel**)

* **M1:** Initial Wails/React application setup with real-time alert streams.
* **M2:** Advanced data visualization for historical logs and threat hunting.
* **M3:** Final Zero-Trust module for local decryption and interactive D3.js attack graphs.

---

## 👥 The Team

| Name | Role | Email |
|---|---|---|
| **Samuel** | Co-Founder · CEO & CISO | <samuel.tesson@epitech.eu> |
| **Clément** | Co-Founder · CTO & Head of DevOps | <clement.talneau@epitech.eu> |
| **Matthieu** | AI Engineer | <matthieu.guillet-arnaud@epitech.eu> |
| **Jocelyn** | Software Engineer | <jocelyn.jean-elie@epitech.eu> |
| **Ester** | Software Engineer | <ester.ngindu-mubiala@epitech.eu> |

---

## ⚖️ License

Orion uses a **hybrid licensing** strategy to balance open-source contribution with product protection:

| Component | License |
|---|---|
| **Bellatrix** (Agents & eBPF) | [GPLv3](https://www.gnu.org/licenses/gpl-3.0.html) — Open Source |
| **Betelgeuse** (Agent Hub) | Proprietary |
| **Meissa** (Detection Engine) | Proprietary |
| **Mintaka** (API Gateway) | Proprietary |
| **Rigel** (Dashboard) | Proprietary |
| **Saiph** (Contracts & Schemas) | Proprietary |
| **Alnilam** (Infrastructure) | Proprietary |

---

<div align="center">

*Built with purpose at [Epitech](https://www.epitech.eu/).*

</div>
