# Cost-Optimized EMS for a Grid-Tied PV Microgrid

This MATLAB project compares four energy management system (EMS) controllers for a grid-connected solar PV and battery system. Each controller runs on the same synthetic 24-hour load and solar profiles. The comparison reports grid cost, modeled battery wear, and equivalent full cycles (EFC).

## Implemented controllers

| Phase | Controller | Dispatch |
| --- | --- | --- |
| 0 | No-battery baseline | Uses PV to serve demand, imports deficits, and exports or curtails surplus within grid limits. |
| 1 | Greedy battery dispatch | Charges from surplus PV and discharges to meet local demand within battery limits. |
| 2 | Grid-cost linear program | Schedules import, export, charge, discharge, and PV curtailment using time-of-day prices. Battery wear is calculated after dispatch. Final state of charge (SOC) is unconstrained beyond its operating bounds. |
| 3 | Degradation-aware linear program | Adds a throughput wear penalty to the grid cost objective and requires final SOC to be at least the initial SOC. The default wear weight is `alpha = 1`. |

[The shared simulation pipeline](Matlab/simulate_day.m) runs the controllers and calculates grid and degradation costs. The LPs use linearized time-of-day prices for dispatch. [The billing calculation](Matlab/calculate_costs.m) applies the tariff slabs, time-of-day multipliers, export credit, and daily share of the fixed charge.

## Run in MATLAB

The project was verified on MATLAB R2024b. Phases 2 and 3 require Optimization Toolbox for `linprog`. From the repository root in MATLAB:

```matlab
cd Matlab
startup
results = run_all_phases();
verify_phase3
```

`run_all_phases` prints daily costs and EFC for all four controllers and saves the [comparison figure](General%20Notes/assets/all-phase-cost-comparison.png). `verify_phase3` checks Phase 2 regression, alpha-zero equivalence, SOC and power bounds, terminal SOC, the cloudy case, and sweep monotonicity.

| Command | Output |
| --- | --- |
| `main_phase0`, `main_phase1`, `main_phase2`, `main_phase3` | Individual dispatch plots, energy summaries, and validation reports |
| `run_comparison` | Sunny versus cloudy plots for Phases 0–2 |
| `run_alpha_sweep` | Phase 3 grid cost and battery wear across degradation weights |

## Default scenario

[System parameters](Matlab/system_params.m) define a 3 kW PV array, a 10 kWh battery, and 96 steps of 15 minutes. Battery charge and discharge are each limited to 5 kW with 95% efficiency in each direction. SOC starts at 10% and operates between 10% and 90%. Grid import and export are each capped at 5 kW.

[Tariff parameters](Matlab/tariff_params.m) model APDCL FY 2026–27 LT-III Domestic-B with solar-hour and peak multipliers of 0.8 and 1.2. The project assumes an export credit of Rs 4/kWh. Reported 30-day equivalents multiply the representative day by 30.

## Recorded sunny-day results

Costs are in Rs/day. Phase 3 uses `alpha = 1`. Totals are rounded from the unrounded simulation output.

| Dispatch | Grid | Wear | Total | EFC | Wear model |
| --- | ---: | ---: | ---: | ---: | --- |
| Phase 0 | 50.54 | 0.00 | 50.54 | 0.000 | No battery |
| Phase 1 | 28.97 | 20.83 | 49.80 | 0.801 | Legacy, 100% DoD |
| Phase 2 | 24.69 | 20.83 | 45.51 | 0.801 | Legacy, 100% DoD |
| Phase 2 repriced | 24.69 | 26.03 | 50.72 | 0.801 | Phase 3, 80% DoD |
| Phase 3 | 26.88 | 22.10 | 48.97 | 0.680 | Phase 3, 80% DoD |

Both wear models price charge-plus-discharge throughput linearly using a 5,000-cycle rating. The legacy model uses 100% depth of discharge (DoD), giving Rs 1.30/kWh of throughput. The Phase 3 model uses 80% rated DoD, giving Rs 1.625/kWh. With the same wear model applied to both schedules, Phase 3 reduces cycling from 0.801 to 0.680 EFC and lowers total daily cost relative to Phase 2.

## Results and project material

- [Phase 3 results and alpha sweep](General%20Notes/Phase%203%20Results.md)
- [Phase 0–2 simulation report](General%20Notes/Simulation%20Results%20Report.md)
- [Sunny versus cloudy comparison](General%20Notes/Cloudy%20vs%20Sunny%20Comparison.md)
- [System parameters and tariff assumptions](General%20Notes/System%20Parameters%20%26%20Tariff.md)
- [Revised project poster](Poster/PV_Battery_EMS_Poster_A0_Revised.pdf)

The simulation covers a single representative day using deterministic synthetic profiles. Rolling-horizon control, validation with measured data, and an App Designer dashboard are future work.
