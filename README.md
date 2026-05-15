# Scramjet Engine Combustion Model

Numerical simulation of **supersonic combustion** in a scramjet engine configuration using Python/Cantera. Models coupled compressible flow, fuel–air mixing, and finite-rate chemistry to study flame holding and combustion efficiency at high Mach numbers.

> B.Tech. Thesis, Department of Chemistry, IIT Guwahati (2022–2023).  
> Extended and revised at OVGU Magdeburg (2025) toward a manuscript for submission.

---

## Background

A scramjet (supersonic combustion ramjet) sustains combustion at supersonic flow velocities — the central aerothermodynamic challenge of hypersonic propulsion. Unlike conventional ramjets, scramjets do not decelerate the airflow to subsonic conditions, meaning combustion must be initiated and sustained in milliseconds at high dynamic pressure.

This simulation investigates:
- Fuel–air mixing and ignition in a supersonic flow
- Finite-rate chemical kinetics at high-Mach conditions
- Flame-holding mechanisms and extinction limits
- Species evolution, heat release, and temperature profiles along the combustion chamber

---

## Approach

The model uses **Python/Cantera** with the GRI-Mech 3.0 reaction mechanism (325 reactions, 53 species) to simulate reactive flow in a 0D/quasi-1D scramjet combustion chamber configuration.

**Governing physics:**
- Finite-rate chemistry: species production rates from Cantera kinetics
- Stagnation enthalpy conservation along the flow path
- Ideal-gas equation of state
- Cantera `IdealGasReactor` / `FreeFlame` objects for different sub-models

**Parameter space explored:**
- Equivalence ratio: φ = 0.4 – 1.6
- Inlet total temperature: T₀ = 1200 – 2400 K
- Inlet Mach number: Ma = 2.0 – 5.0
- Fuel: H₂ (primary), CH₄ (secondary case)

---

## Repository Structure

```
scramjet-combustion-model/
├── src/
│   ├── combustion_chamber.py     # Main simulation: 0D reactor model
│   ├── quasi1d_flow.py           # Quasi-1D coupled flow-chemistry solver
│   ├── flame_analysis.py         # Flame speed, extinction, heat release
│   ├── sensitivity_analysis.py   # Reaction pathway sensitivity
│   └── utils.py                  # Cantera setup, parameter sweeps
├── mechanisms/
│   └── gri30.yaml                # GRI-Mech 3.0 (standard Cantera mechanism)
├── figures/
│   ├── temperature_profiles.png
│   ├── species_evolution.png
│   ├── equivalence_ratio_sweep.png
│   └── heat_release_map.png
├── data/
│   └── inlet_conditions.csv
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Key Results

*(Full results added upon manuscript submission)*

**Flame holding:** Stable combustion achieved above φ = 0.6 at inlet T₀ > 1400 K. Extinction observed at φ < 0.4 for all Mach conditions tested.

**Heat release distribution:** Peak heat release located 3–5 cm downstream of fuel injection for H₂ fuel at Ma = 3.0, φ = 1.0.

**Species profiles:** OH radical concentration used as flame-front marker; CO₂ and H₂O production rates consistent with GRI-Mech predictions for supersonic H₂ combustion.

---

## Usage

```bash
git clone https://github.com/jaideepbuksagar/scramjet-combustion-model
cd scramjet-combustion-model
pip install -r requirements.txt   # installs cantera, numpy, matplotlib
python src/combustion_chamber.py
```

**Run a parameter sweep:**
```python
from src.combustion_chamber import run_sweep
results = run_sweep(
    phi_range=(0.4, 1.6, 13),      # equivalence ratio
    T0_range=(1200, 2400, 7),      # inlet temperature (K)
    mach=3.0
)
```

---

## Dependencies

```
cantera >= 2.6.0
numpy >= 1.23
scipy >= 1.9
matplotlib >= 3.6
pandas >= 1.5
```

Install via: `pip install -r requirements.txt`

---

## Connection to GTRE-DRDO Work

This simulation extends the combustion-chamber modelling performed during a research internship at GTRE-DRDO (Bengaluru, 2022), where analogous Cantera-based reactive-flow methods were applied to gas-turbine combustion at subsonic conditions. The scramjet configuration introduces compressibility effects, supersonic flame dynamics, and significantly higher inlet temperatures not present in the turbine case — making it a natural extension of the earlier work.

---

## Status

🔄 **Under revision** — improved methodology, validation against published supersonic combustion data, manuscript in preparation.

---

## License

MIT

---

## Author

**Jaideep Buksagarmath**  
B.Tech. Chemistry, IIT Guwahati | MSc CEE, OVGU Magdeburg  
Research Intern, GTRE-DRDO (Combustion Division)  
[GitHub](https://github.com/jaideepbuksagar) · [LinkedIn](https://linkedin.com/in/[handle])
