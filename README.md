# visual-pde-physics-math-physics-visualized-interactive-pde-simulations
🌊🔥 Visualizing Equations of Mathematical Physics (PDEs) from scratch: bridging analytical LaTeX derivations with Python numerical simulations (NumPy, SciPy, SymPy, Matplotlib).

# Visual PDE Physics 🌊🔥

![Python](https://shields.io)
![Jupyter](https://shields.io)
![License](https://shields.io)

**Visualizing Equations of Mathematical Physics (PDEs) from scratch.**  
This repository bridges the gap between pen-and-paper analytical derivations and interactive Python simulations.

> **Core Philosophy:** Equations shouldn't just be memorized — they should be *seen*. Every problem here pairs exact mathematical solutions with dynamic visualizations of heat diffusion, wave propagation, and field stabilization.

<!-- Замените путь на свою гифку, когда сгенерируете первую анимацию -->
<p align="center">
  <img src="assets/heat_equation_demo.gif" alt="1D Heat Equation Simulation" width="650"/>
</p>

## 🔍 How Each Notebook Works

Every topic follows a consistent **3-step pipeline**:

1. **Analytical Solution (\(\LaTeX\)):** Clear physical setup, initial/boundary conditions, and step-by-step derivation (Separation of Variables, Fourier Series, D'Alembert's formula, etc.).
2. **Symbolic Verification (`SymPy`):** Automated checks of partial derivatives, boundary conditions, and series coefficients to catch algebra errors early.
3. **Numerical Simulation & Visuals (`NumPy` + `Matplotlib`):** Solving the exact same PDE via Finite Difference Methods (FDM) and animating the comparison against the analytical curve.

## 🗺️ Roadmap & Topics

### 1. Parabolic Equations (Diffusion & Heat)
- [ ] **1D Heat Equation:** Cooling of a thin rod (Dirichlet & Neumann conditions)
- [ ] **2D Heat Equation:** Thermal diffusion across a rectangular metal plate

### 2. Hyperbolic Equations (Waves & Oscillations)
- [ ] **1D Wave Equation:** Plucked & struck string dynamics
- [ ] **2D Wave Equation:** Vibrating rectangular membrane (drumhead modes)

### 3. Elliptic Equations (Steady-State Fields)
- [ ] **Laplace's Equation:** Electrostatic potential in a 2D domain
- [ ] **Poisson's Equation:** Potential fields with internal sources

## 📂 Repository Structure

```text
visual-pde-physics/
├── 01-heat-equation/       # Parabolic PDE notebooks & scripts
├── 02-wave-equation/       # Hyperbolic PDE notebooks & scripts
├── 03-laplace-equation/    # Elliptic PDE notebooks & scripts
├── assets/                 # Rendered GIFs and plots for README
├── requirements.txt        # Python dependencies
└── README.md
```

## ⚡ Quick Start

Clone the repo, install the scientific Python stack, and launch Jupyter:

```bash
git clone https://github.com
cd visual-pde-physics
pip install -r requirements.txt
jupyter notebook
```

## 🛠️ Tech Stack

* **Numerics:** `NumPy`, `SciPy`
* **Symbolic Math:** `SymPy`
* **Visualization:** `Matplotlib`, `Pillow` (for GIF rendering)

---
*Built while learning in public. Spotting a math typo or have a cleaner numerical scheme? Feel free to open an issue or PR!*
