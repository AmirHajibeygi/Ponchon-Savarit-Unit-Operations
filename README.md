# Ponchon–Savarit Distillation Design

**SEPARATION PROCESSES · DISTILLATION**  
[Research portfolio](https://github.com/AmirHajibeygi) · [All projects](https://github.com/AmirHajibeygi?tab=repositories)

---

<div align="center">

<img src="images1/Res.PNG" alt="Example enthalpy–composition stage construction." width="680">

<sub>Example enthalpy–composition stage construction.</sub>

</div>

## Project at a glance

| | |
| --- | --- |
| **Problem** | How can energy effects be incorporated into a graphical binary-distillation design? |
| **Method** | Use equilibrium and enthalpy data to construct operating lines and stage steps on an enthalpy–composition diagram. |
| **Result and scope** | MATLAB examples and graphical outputs are provided; input units, data and assumptions require review. |

**Contents:** [How it works](#how-it-works) · [Run](#run) · [Limitations](#limitations)

**Related projects:** [McCabe–Thiele distillation exercises](https://github.com/AmirHajibeygi/McCabe-Thiele-Unit-Operations)

---

A MATLAB exercise implementing a graphical enthalpy–composition approach for binary distillation. The scripts use phase-equilibrium and enthalpy information to construct operating lines and stage steps on an H–x–y diagram.

## How it works

The Ponchon–Savarit method combines component and energy balances. Liquid and vapor enthalpy curves, equilibrium tie lines, feed conditions, and product specifications determine the graphical stage construction. Unlike a constant-molar-overflow approximation, the method explicitly uses enthalpy data.

The generic script requests Antoine coefficients, heat capacities, latent heats, equilibrium and excess-enthalpy data, feed and product compositions, and pressure. It fits curves and constructs the stage lines. `methanol_panch.m` supplies a methanol example.

![Example enthalpy-composition construction](images1/Res.PNG)

![Additional stage-construction view](images1/Res1.PNG)

## Run

Open the desired `.m` script in MATLAB and follow its input prompts. Check that Antoine coefficients, pressure, temperature reference, enthalpy units, equilibrium data, and compositions are mutually consistent.

## Limitations

This is an educational graphical implementation. Curve fits, root brackets, and thermodynamic assumptions affect the result. In the generic script, the final stage-count print references `i` and `j`, but those counters are not initialized in that script; check or correct the count before relying on its printed result. The scripts have not been independently run or validated in this repository update.
