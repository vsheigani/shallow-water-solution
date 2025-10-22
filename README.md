# Shallow Water Equations - Double Gyre Simulation

## Overview

This project implements a numerical solver for the **shallow water equations** to simulate ocean circulation patterns, specifically the classic **double-gyre problem**. The shallow water equations are a simplified model of fluid dynamics that describe the evolution of a thin layer of fluid under gravity, rotation (Coriolis effect), and external forcing.

## The Shallow Water Equations

The shallow water equations describe the conservation of mass and momentum in a fluid layer where the horizontal scale is much larger than the vertical depth. The system consists of three coupled partial differential equations:

### 1. Zonal (x-direction) Momentum Equation

$$\frac{\partial u}{\partial t} - fv = -g \frac{\partial h}{\partial x} + \frac{\tau^{sx}}{\rho H} + \frac{\tau^{bx}}{H} + A\nabla^2 u$$

### 2. Meridional (y-direction) Momentum Equation

$$\frac{\partial v}{\partial t} + fu = -g \frac{\partial h}{\partial y} + \frac{\tau^{by}}{H} + A\nabla^2 v$$

### 3. Continuity Equation (Mass Conservation)

$$\frac{\partial h}{\partial t} = -H\left(\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y}\right)$$

where:

- $u, v$ = horizontal velocity components (zonal and meridional)
- $h$ = sea surface height anomaly
- $H$ = mean ocean depth (500 m)
- $f$ = Coriolis parameter (varies with latitude: $f = f_0 + \beta y$)
- $g$ = gravitational acceleration (9.81 m/s²)
- $\rho$ = water density (1000 kg/m³)
- $\tau^{sx}$ = wind stress (x-direction)
- $\tau^{bx}, \tau^{by}$ = bottom friction stresses
- $A$ = horizontal eddy viscosity coefficient (400 m²/s)
- $\nabla^2$ = Laplacian operator (for horizontal diffusion)

## The Double-Gyre Problem

The **double-gyre** is a classical test case in ocean modeling that simulates the large-scale wind-driven circulation patterns observed in ocean basins (like the subtropical and subpolar gyres in the Atlantic and Pacific oceans).

### Physical Setup

- **Domain**: 2000 km × 2000 km rectangular basin
- **Grid Resolution**: 10 km × 10 km (201 × 201 grid points)
- **Mean Depth**: 500 meters
- **Boundary Conditions**: No-slip boundaries ($u = v = 0$ at all edges)

### Wind Forcing

The system is driven by a sinusoidal wind stress pattern in the x-direction:

$$\tau^{sx}(y) = \tau_0 \sin\left(\pi \frac{y - y_{min}}{y_{max} - y_{min}}\right)$$

This creates:

- **Positive (eastward) wind stress** in the northern half of the domain
- **Negative (westward) wind stress** in the southern half of the domain

This wind pattern drives two counter-rotating gyres:

1. **Subtropical gyre** (southern, anticyclonic - clockwise in NH)
2. **Subpolar gyre** (northern, cyclonic - counterclockwise in NH)

### Key Physical Processes

1. **Coriolis Effect**: Earth's rotation causes moving fluids to deflect (to the right in the Northern Hemisphere). The beta-plane approximation ($f = f_0 + \beta y$) captures the variation of Coriolis parameter with latitude.

2. **Wind Stress**: Surface wind forcing drives the large-scale circulation. The curl of the wind stress determines the strength of the gyres (Sverdrup balance).

3. **Bottom Friction**: Quadratic drag law represents friction between the moving water and the ocean floor, dissipating energy and preventing unrealistic acceleration.

4. **Horizontal Diffusion**: Eddy viscosity represents the mixing effects of small-scale turbulent eddies not resolved by the grid, smoothing out sharp gradients.

5. **Pressure Gradient**: Variations in sea surface height create pressure gradients that drive horizontal flows (geostrophic balance).

## Numerical Method

The solver uses:

- **Leapfrog time-stepping scheme**: Second-order accurate in time, computationally efficient
- **Centered finite differences**: Second-order accurate in space
- **Arakawa C-grid staggering**: Velocity components and height are defined at different grid locations (implicit in averaging operations)

### Time Integration

The leapfrog scheme uses three time levels:

- $u^{n-1}, v^{n-1}, h^{n-1}$ (or `ub, vb, hb` in code) = past time step
- $u^n, v^n, h^n$ (or `u, v, h` in code) = current time step
- $u^{n+1}, v^{n+1}, h^{n+1}$ (or `uf, vf, hf` in code) = future time step

The scheme advances from time step $n-1$ to $n+1$ using centered differences in time.

## Simulation Results

The notebook includes two simulation runs:

### Short Run (8000 seconds ≈ 2.2 hours)

- Time step: 10 seconds
- 800 time steps
- Shows the initial spin-up phase of the circulation

### Long Run (80000 seconds ≈ 22 hours)

- Time step: 100 seconds
- 800 time steps
- Approaches a quasi-steady state with well-developed gyres

### Expected Features

The double-gyre solution typically exhibits:

- **Two counter-rotating circulation cells** (gyres)
- **Western boundary current intensification** (similar to Gulf Stream/Kuroshio) due to $\beta$-effect
- **Sea surface height anomalies**: elevated in anticyclonic gyre, depressed in cyclonic gyre
- **Mesoscale eddies** and **jet meandering** in longer/higher resolution runs

## Installation and Setup

This project uses [uv](https://github.com/astral-sh/uv) for fast and reliable Python package management.

### Prerequisites

- Python 3.x
- [uv](https://github.com/astral-sh/uv) package manager

### Installing uv

If you don't have `uv` installed, you can install it using:

**macOS/Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows:**
```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Or using pip:
```bash
pip install uv
```

### Setting Up the Project

1. **Clone the repository** (if applicable):
```bash
git clone <repository-url>
cd shallow-water-equations
```

2. **Install dependencies using uv**:
```bash
uv sync
```

This will create a virtual environment and install all required dependencies (NumPy, Matplotlib, Jupyter) as specified in `pyproject.toml`.

3. **Activate the virtual environment** (optional, uv can run commands directly):
```bash
source .venv/bin/activate  # macOS/Linux
# or
.venv\Scripts\activate  # Windows
```

## Usage

### Running with uv

Run the Jupyter notebook using `uv`:

```bash
uv run jupyter notebook Numerical_Modeling_As4.ipynb
```

Or start Jupyter Lab:

```bash
uv run jupyter lab
```

### Running with activated virtual environment

If you've activated the virtual environment:

```bash
jupyter notebook Numerical_Modeling_As4.ipynb
```

### Notebook Structure

The notebook is organized as:

1. **Import libraries** (numpy, matplotlib)
2. **Define functions** (forcing, Coriolis, Laplacian, main solver)
3. **Short run simulation** (8000s)
4. **Visualization** (contour plots of sea surface height)
5. **Long run simulation** (80000s)
6. **Visualization** (showing developed gyre structure)

## Dependencies

- Python 3.x
- NumPy (numerical computations)
- Matplotlib (visualization)
- Jupyter Notebook/Lab (interactive computing)

## Physical Interpretation

The sea surface height anomaly $(h - H)$ visualizations show:

- **Positive anomalies** (red): Sea surface is elevated, associated with anticyclonic (clockwise) rotation
- **Negative anomalies** (blue): Sea surface is depressed, associated with cyclonic (counterclockwise) rotation

The circulation is in **geostrophic balance**: the Coriolis force balances the pressure gradient force, causing flow to move along height contours rather than down the pressure gradient.

## References

This problem is a standard benchmark in ocean modeling, based on:

- Bryan, K. (1963). "A numerical investigation of a nonlinear model of a wind-driven ocean"
- Stommel, H. (1948). "The westward intensification of wind-driven ocean currents"
- Munk, W. (1950). "On the wind-driven ocean circulation"

## Author

Numerical modeling assignment for ocean dynamics / geophysical fluid dynamics course.
