# cold_plate_portfolio
# 150 W Liquid Cold Plate: CAD, Analytical Sizing & 1D Transient Thermal Simulation

An end-to-end thermal management design and verification workflow for a compact **Aluminum 6061-T6 liquid cold plate** engineered to cool a **150 W** power/processor heat load below a **75 °C** junction temperature limit.

The project bridges **3D Parametric CAD (Onshape)**, **1D Analytical Thermal Resistance Modeling (MATLAB)**, and **1D Transient & Dynamic Thermal-Fluid Simulation (Simscape)**.

---

## 1. Design Specifications & Geometry

| Parameter | Value | Source / Basis |
| :--- | :--- | :--- |
| **Heat Load ($Q_{\text{load}}$)** | `150 W` (Dynamic: `40 W` idle / `150 W` burst) | Target thermal envelope |
| **Max Junction Temp ($T_{\text{max}}$)** | `75 °C` | Reliability ceiling |
| **Chip Contact Area ($A_{\text{chip}}$)** | `40 mm × 40 mm` (`0.0016 m²`) | Heat source footprint |
| **Cold Plate Material** | Aluminum 6061-T6 ($k = 167\text{ W/m}\cdot\text{K}$, $c_p = 900\text{ J/kg}\cdot\text{K}$) | Onshape material library |
| **Internal Fin Geometry** | 14 parallel fins (`6 mm` height, `1.5 mm` thickness, `3 mm` base) | Parametric Onshape CAD |
| **Wetted Surface Area ($A_{\text{wet}}$)** | `0.0252 m²` | Extracted from Onshape |
| **Total Assembly Mass** | `206.74 g` (`0.2067 kg`) | Onshape Mass Properties |
| **Coolant** | 50/50 Water-Glycol ($\rho = 1070\text{ kg/m}^3$, $c_p = 3300\text{ J/kg}\cdot\text{K}$) | Inlet at `25 °C` |

### CAD Views (Onshape)
<!-- Replace with your exported Onshape screenshots -->
| Exposed 14-Fin Array | Cross-Section Cutaway | Closed Assembly & Mass Properties |
| :---: | :---: | :---: |
| ![Exposed Fins](images/coldplate_transparent.jpeg) | ![Section View](images/section_view.jpeg) | ![Mass Properties](images/properties.jpeg) |

---

## 2. Analytical Sizing & Parametric Sweep (`cold_plate_sizing.mlx`)

A 1D steady-state thermal resistance network was modeled in MATLAB to size the minimum required coolant flow rate and identify the optimal operating point:

$$T_{\text{chip}} = T_{\text{in}} + Q_{\text{load}} \left( R_{\text{cond}} + R_{\text{conv}} + \frac{1}{\dot{m} c_p} \right)$$

* **Thermal Resistance Breakdown:**
  * Total Allowable Resistance ($R_{\text{total}}$): `0.3333 K/W`
  * Baseplate Conduction ($R_{\text{cond}}$): `0.0112 K/W`
  * Fin-to-Fluid Convection ($R_{\text{conv}}$, at $h = 1200\text{ W/m}^2\cdot\text{K}$): `0.0331 K/W`
* **Key Takeaway:**
  * Theoretical minimum flow rate to stay under `75 °C` is `0.0588 L/min`.
  * Sweeping flow from `0.1` to `2.5 L/min` reveals a sharp thermal knee between `0.1` and `0.5 L/min`, with diminishing returns above `1.0 L/min` where solid conduction and convection resistances dominate.
  * **Selected Operating Point:** **`0.5 L/min` (`0.0089 kg/s`)**, yielding an analytical steady-state $T_{\text{chip}} \approx \mathbf{36.7\ ^\circ\text{C}}$ (`>38 °C` safety margin) while keeping pump power low.

![MATLAB Design Curve](images/Tchip_vs_flow rate.jpeg)

---

## 3. 1D Transient & Dynamic Simulation (Simscape)

To capture thermal capacitance and real-world operating transients, the cold plate was modeled in **Simscape Thermal & Thermal Liquid** using a single-port `Thermal Mass` (`0.2067 kg`) coupled to `Conductive Heat Transfer`, `Convective Heat Transfer`, and a `Pipe (TL)` coolant channel.

### A. Steady-State Transient Warm-Up (`cold_plate_transient.slx`)
* Simulated over **600 seconds** at constant `150 W` and `0.5 L/min`.
* Reaches steady state in **~80–100 seconds** at **$T_{\text{chip}} \approx 39.5\ ^\circ\text{C}$** (`35.5 °C` margin below `75 °C`).
* *Model Delta Note:* The `~2.8 °C` increase over the MATLAB analytical baseline (`36.7 °C`) is due to Simscape's `Pipe (TL)` block computing additional internal fluid-wall heat transfer resistance in series with the fin convection block.

### B. Dynamic Workload & Pump Flow-Drop Stress Test (`cold_plate_dynamic.slx`)
* **Workload Profile:** `40 W` idle baseline pulsed with `+110 W` bursts (`150 W` peak, `300 s` period, 50% duty cycle).
* **Fault Injection:** At `t = 200 s`, coolant flow is stepped down by **80%** (from `0.5 L/min` to `0.1 L/min`) to simulate pump degradation.
* **Results:**
  * Nominal `0.5 L/min` burst peaks at **`~41.5 °C`** (idle floor at `~29.0 °C`).
  * Degraded `0.1 L/min` idle floor shifts upward to **`~32.8 °C`**, and the `150 W` burst peaks at **`~52.6 °C`**—maintaining a **`22.4 °C` safety margin** below the `75 °C` limit with a visibly longer thermal time constant ($\tau = R \cdot C$).

![Simscape Dynamic Flow Drop](images/simscape_flow_drop.png)

---

## 4. Repository Structure

```text
cold_plate_portfolio/
├── cad/                         # Onshape STEP/Parasolid exports
├── matlab/
│   └── cold_plate_sizing.mlx    # Analytical thermal resistance & flow sweep script
├── simscape/
│   ├── cold_plate_transient.slx # 600 s constant-load transient model
│   └── cold_plate_dynamic.slx   # Pulsed workload + 80% pump flow-drop stress test
├── images/
│   ├── cad_fins.png
│   ├── cad_section.png
│   ├── cad_mass.png
│   ├── cold_plate_design_curve.png
│   └── simscape_flow_drop.png
└── README.md
