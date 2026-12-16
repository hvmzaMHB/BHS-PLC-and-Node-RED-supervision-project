# Baggage Handling System (BHS) — TIA Portal & Node-RED Simulation

Simulation and supervision project for an industrial **Baggage Handling System (BHS)** built with **Siemens TIA Portal (S7-1200 / PLCSIM)** and **Node-RED**, without Factory I/O.

## Architecture Overview

* **PLC Logic (`TIA Portal / S7-1200 / PLCSIM`):**
  * `FC1_CheckIn`: handles bag entry (`Cap_CheckIn` / `SIM-Cap_CheckIn`), check-in conveyor (`KM_Conv_CheckIn`), total bag count (`Total_Bagages`), and transfer to the collector zone (`Cap_Zone_Collecteur`).
  * `FC2_XRay`: controls X-Ray conveyor (`KM_Conv_XRay`), checks bag status (`SIM-XRay_Bagage_OK`), and triggers rejection (`EV_Rejet_XRay`), security alarm (`Voyant_Alarme_Secu`), and suspect counter (`Total_Suspects`) when needed.
  * `FC3_Merge_Tri`: manages line convergence (`KM_Ligne_A`, `KM_Ligne_B` to `KM_Conv_Principal` via `Cap_Merge_A`) and routing (`Dest_Choisie` -> `Dest_Valise`) using pushers (`EV_Pusher_1`, `EV_Pusher_2`) on `Cap_Pusher_1` / `Cap_Pusher_2` toward carousels (`KM_Carrousels`), updating `Total_Sortie_1` and `Total_Sortie_2`.
  * `FC4_Defauts_Bourrage`: detects jams/blockages (such as prolonged sensor occupancy on `Cap_Merge_A`), raises `Alarme_Bourrage`, stops the affected line (`KM_Ligne_B`), and resets after clearing the fault and pulsing `ACQ`.
* **Data Exchange (`s7 in` / `s7 out`):**
  * Connected via a non-optimized shared data block (`DB7` / `DB9` or `DB_NodeRED`).
  * `s7 out` sends commands (`start`, `STOP`, `ACQ`), target route (`Dest_Choisie`), and simulated sensor triggers (`SIM-Cap_...`, `SIM-XRay_Bagage_OK`).
  * `s7 in` reads cycle state (`Cycle_Actif`), alarms (`Alarme_Bourrage`, `Voyant_Alarme_Secu`), active destination (`Dest_Valise`), actuator states (`KM_...`, `EV_...`), and counters (`Total_Bagages`, `Total_Suspects`, `Total_Sortie_1`, `Total_Sortie_2`).
* **Supervision (`Node-RED`):**
  * Provides operator controls, live status indicators, counters, and visual/SVG supervision.

## Repository Structure

```text
bhs-tia-nodered/
├── README.md
├── tia-portal/
│   └── project-or-exports/
├── node-red/
│   └── flows.json
└── docs/
    ├── supervision-ui.png
    └── test-scenarios.md
