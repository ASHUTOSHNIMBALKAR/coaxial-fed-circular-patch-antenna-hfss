# Circular Microstrip Patch Antenna (X-Band) 📡
### *Coaxial Probe-Fed 3D Electromagnetic Simulation & Verification Proof*

[![Simulation](https://img.shields.io/badge/Simulation-3D_EM_%2F_HFSS-0078D4?style=flat-square)](https://www.ansys.com/)
[![Band](https://img.shields.io/badge/Frequency_Band-X--Band_(11.57_GHz)-orange?style=flat-square)](#simulation-results--analysis)
[![Return Loss](https://img.shields.io/badge/Return_Loss_(S11)--21.88_dB-success?style=flat-square)](#1-return-loss-dbst11-vs-frequency)
[![Peak Gain](https://img.shields.io/badge/Peak_Gain-7.29_dB-blueviolet?style=flat-square)](#2-3d-polar-radiation-pattern-dbgaintotal)
[![Feed](https://img.shields.io/badge/Feed_Type-Coaxial_Probe-teal?style=flat-square)](#antenna-geometry--cad-views)

---

## 📖 Table of Contents
- [Project Overview](#-project-overview)
- [Design & Simulation Workflow](#-design--simulation-workflow)
- [Key Performance Metrics](#-key-performance-metrics)
- [Antenna Geometry & CAD Views](#-antenna-geometry--cad-views)
  - [Planar Views (Top & Side)](#planar-views-top--side)
  - [3D Isometric Perspectives](#3d-isometric-perspectives)
- [Simulation Results & Analysis](#-simulation-results--analysis)
  - [Return Loss (`dB(St11)`) vs. Frequency](#1-return-loss-dbst11-vs-frequency)
  - [3D Polar Radiation Pattern (`dB(GainTotal)`)](#2-3d-polar-radiation-pattern-dbgaintotal)
- [Repository Structure](#-repository-structure)
- [Roadmap & Future Scope](#-roadmap--future-scope)
- [Author & Acknowledgments](#-author--acknowledgments)

---

## 🌟 Project Overview

This repository serves as a **verified visual and technical proof of work** for the design and 3D electromagnetic simulation of a **Coaxial Probe-Fed Circular Microstrip Patch Antenna** operating in the **X-Band (~11.57 GHz)**.

The structure consists of:
1. **Circular Radiating Patch**: Centered on the top face of the dielectric substrate (`XY` plane).
2. **Dielectric Substrate & Ground Plane**: Square substrate geometry providing mechanical support and radiation characteristics.
3. **Offset Coaxial Probe Feed**: Positioned along the `+X` axis for impedance matching, passing vertically through the ground plane and substrate to excite the patch.

---

## 📊 Design & Simulation Workflow

```mermaid
flowchart TD
    A["1. Geometry Modeling"] --> B["2. Coaxial Probe Excitation"]
    B --> C["3. Frequency Sweep Setup"]
    C --> D["4. Full-Wave 3D EM Solver"]
    D --> E["5. Return Loss Analysis (dB(St11))"]
    D --> F["6. 3D Gain Radiation Pattern"]

    style A fill:#1f2937,stroke:#60a5fa,color:#fff
    style B fill:#1f2937,stroke:#34d399,color:#fff
    style C fill:#1f2937,stroke:#fbbf24,color:#fff
    style D fill:#1f2937,stroke:#a78bfa,color:#fff
    style E fill:#065f46,stroke:#34d399,color:#fff
    style F fill:#4c1d95,stroke:#c084fc,color:#fff
```

---

## ⚡ Key Performance Metrics

| Parameter | Observed Result | Notes |
| :--- | :--- | :--- |
| **Antenna Topology** | Circular Microstrip Patch | Single-element planar radiator |
| **Feeding Mechanism** | Coaxial Probe Feed | Offset along the `+X` axis |
| **Resonant Frequency ($f_r$)** | **`11.5657 GHz`** | Marker `m1` on $S_{11}$ sweep |
| **Return Loss ($S_{11}$ / `dB(St11)`)** | **`-21.8810 dB`** | Strong impedance matching (`< -10 dB`) |
| **Peak Total Gain (`dB(GainTotal)`)** | **`7.29 dB`** (`7.28896E+00`) | Directional broadside radiation |
| **Sweep Range** | **`8.5649 GHz – ~15 GHz`** | Covers X-Band into Ku-Band edge |

---

## 📐 Antenna Geometry & CAD Views

### Planar Views (Top & Side)

| Top View (`XY` Plane) | Side Cross-Sectional View (`YZ` Plane) |
| :---: | :---: |
| ![Top View](./Screenshot%202026-12-10%20215450.png) | ![Side View](./Screenshot%202026-12-10%20215539.png) |
| *Circular patch on square substrate with offset coaxial probe along `+X`.* | *Dielectric thickness, ground plane, and vertical coaxial feed pin & outer shield.* |

### 3D Isometric Perspectives

| 3D View — Angle 1 | 3D View — Angle 2 |
| :---: | :---: |
| ![3D View 1](./Screenshot%202026-12-10%20215504.png) | ![3D View 2](./Screenshot%202026-12-10%20215511.png) |

<p align="center">
  <img src="./Screenshot%202026-12-10%20215520.png" alt="3D Isometric View 3" width="65%" />
  <br />
  <em>3D View — Angle 3: Full coaxial feed assembly and port cap beneath the ground plane.</em>
</p>

---

## 📈 Simulation Results & Analysis

### 1. Return Loss (`dB(St11)` vs. Frequency)

![Return Loss S11 Plot](./Screenshot%202026-12-10%20215643.png)

- **Resonance (`m1`)**: Sharp impedance match achieved at **`11.5657 GHz`** with a minimum return loss of **`-21.8810 dB`**.
- **Matching Quality**: Return loss stays well below the standard `-10 dB` threshold across the operating band around resonance (`~11.2 GHz – 12.1 GHz`), confirming minimal reflected power at the coaxial port.

---

### 2. 3D Polar Radiation Pattern (`dB(GainTotal)`)

<p align="center">
  <img src="./Screenshot%202026-12-10%20215656.png" alt="3D Gain Radiation Pattern" width="70%" />
</p>

- **Peak Total Gain**: **`7.29 dB`** (`7.28896E+00`).
- **Radiation Characteristics**: Smooth, well-formed broadside main lobe directed normal to the patch surface (`+Z` direction), suitable for X-Band directional communication and radar applications.

---

## 📁 Repository Structure

```text
.
├── Screenshot 2026-12-10 215450.png   # Top view (XY plane) of circular patch & feed offset
├── Screenshot 2026-12-10 215504.png   # 3D isometric view (angle 1)
├── Screenshot 2026-12-10 215511.png   # 3D isometric view (angle 2)
├── Screenshot 2026-12-10 215520.png   # 3D isometric view (angle 3)
├── Screenshot 2026-12-10 215539.png   # Side cross-sectional view (YZ plane)
├── Screenshot 2026-12-10 215643.png   # Return loss dB(St11) vs. frequency plot
├── Screenshot 2026-12-10 215656.png   # 3D polar total gain pattern
└── README.md                          # Project documentation & proof summary
```

---

## 🗺️ Roadmap & Future Scope

- [x] Circular microstrip patch & coaxial probe CAD modeling.
- [x] Impedance matching optimization at `11.57 GHz` (`S11 = -21.88 dB`).
- [x] 3D far-field gain pattern verification (`7.29 dB`).
- [ ] Upload native HFSS design file (`.aedt`) & parametric dimension table.
- [ ] Add VSWR, Smith Chart, and 2D E-plane / H-plane radiation cuts.
- [ ] PCB fabrication and VNA measurement comparison.

---

## 👤 Author & Acknowledgments

Simulation captures and verification proof prepared for portfolio & technical documentation.

If you find this simulation proof useful, feel free to ⭐ star the repository!
