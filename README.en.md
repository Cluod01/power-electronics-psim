<div align="center">

<a href="./README.md">🇹🇷 Türkçe</a> | <b>🇬🇧 English</b>

</div>

# Power Electronics PSIM Simulations

A collection of **28 power electronics circuit simulations** organized by topology and built in Altair PSIM / Powersim PSIM and Proteus (27 Altair/Powersim PSIM schematics + 1 Proteus 8.17 schematic & PCB project). The repository covers fundamental power measurement circuits, diode/thyristor rectifiers, DC-DC converters, single/three-phase SPWM inverters, `dq`/`PQ`-controlled grid-connected inverters, a single-phase PLL simulation, and a 12V DC 555-timer PWM dimmer circuit.

## Folder Structure

```text
power-electronics-psim/
├── 01-fundamentals/                             # Fundamental power measurement and AC sources (2 files)
├── 02-diode-rectifiers/                         # Diode rectifiers and comparisons (4 files)
├── 03-controlled-rectifiers-and-ac-controllers/ # Thyristor/TRIAC rectifiers and AC controllers (9 files)
├── 04-dc-dc-converters/                         # MOSFET-based PWM and PI-controlled converters (3 files)
├── 05-inverters-and-grid-control/               # Single/three-phase inverters, dq/PQ control, and PLL (9 files)
├── 06-proteus-circuits/                         # Proteus schematic and PCB designs (1 file)
├── .gitignore
├── README.md
└── README.en.md
```

## 01 — Fundamentals (`01-fundamentals/`)

| File | Description | PSIM | Key Blocks |
| --- | --- | :---: | --- |
| [`01-dc-rc-power-measurement.psimsch`](01-fundamentals/01-dc-rc-power-measurement.psimsch) | Power analysis in a DC RC circuit using RMS and wattmeter blocks | 26.0 | `VDC`, `Capacitor`, `Resistor`, `RMS`, `Wattmeter` |
| [`02-single-and-three-phase-ac-sources.psimsch`](01-fundamentals/02-single-and-three-phase-ac-sources.psimsch) | Single- and three-phase sinusoidal AC sources and measurement circuits | 26.0 | `VSIN`, `VSIN3`, `VP`, `VP2`, `IP` |

## 02 — Diode Rectifiers (`02-diode-rectifiers/`)

| File | Description | PSIM | Key Blocks |
| --- | --- | :---: | --- |
| [`01-single-phase-full-wave-rectifier.psimsch`](02-diode-rectifiers/01-single-phase-full-wave-rectifier.psimsch) | Single-phase full-wave diode rectifier | 11.1.3 | `VSIN`, `DIODE`, `Resistor` |
| [`02-three-phase-diode-rectifier.psimsch`](02-diode-rectifiers/02-three-phase-diode-rectifier.psimsch) | Three-phase diode rectifier (RL load) | 11.1.3 | `VSIN3`, `DIODE`, `Inductor`, `Resistor` |
| [`03-single-and-three-phase-diode-rectifiers.psimsch`](02-diode-rectifiers/03-single-and-three-phase-diode-rectifiers.psimsch) | Single- and three-phase bridge diode rectifier applications | 26.0 | `VSIN`, `VSIN3`, `DIODE1`, `DIODE`, `Inductor`, `Resistor` |
| [`04-diode-and-thyristor-rectifier-comparison.psimsch`](02-diode-rectifiers/04-diode-and-thyristor-rectifier-comparison.psimsch) | Comparison of diode and thyristor rectifiers | 9.1.4 | `VSIN`, `VSIN3`, `VDC`, `DIODE`, `DIODE1`, `THY`, `COMP`, `VSEN`, `RL` |

## 03 — Controlled Rectifiers and AC Controllers (`03-controlled-rectifiers-and-ac-controllers/`)

| File | Description | PSIM | Key Blocks |
| --- | --- | :---: | --- |
| [`01-single-phase-thyristor-circuits.psimsch`](03-controlled-rectifiers-and-ac-controllers/01-single-phase-thyristor-circuits.psimsch) | Basic single-phase thyristor rectification circuits | 9.1.4 | `VSIN`, `VDC`, `THY`, `COMP`, `VSEN`, `RL`, `Inductor`, `Capacitor`, `Resistor` |
| [`02-single-phase-thyristor-rectifier.psimsch`](03-controlled-rectifiers-and-ac-controllers/02-single-phase-thyristor-rectifier.psimsch) | Single-phase thyristor rectifier with firing-angle control | 26.0 | `VSIN`, `VDC`, `THY`, `THY1`, `ACTRL`, `COMP`, `VSEN` |
| [`03-single-phase-thyristor-rectifier-power-analysis.psimsch`](03-controlled-rectifiers-and-ac-controllers/03-single-phase-thyristor-rectifier-power-analysis.psimsch) | RMS and wattmeter power analysis in a thyristor rectifier | 26.0 | `VSIN`, `VDC`, `THY`, `ACTRL`, `COMP`, `VSEN`, `RMS`, `Wattmeter` |
| [`04-triac-thyristor-ac-voltage-controller.psimsch`](03-controlled-rectifiers-and-ac-controllers/04-triac-thyristor-ac-voltage-controller.psimsch) | TRIAC- and thyristor-based AC voltage controller | 26.0 | `VSIN`, `TRIAC`, `THY`, `VTRI`, `Resistor` |
| [`05-three-phase-thyristor-rectifier-basic.psimsch`](03-controlled-rectifiers-and-ac-controllers/05-three-phase-thyristor-rectifier-basic.psimsch) | Three-phase thyristor rectifier (basic topology) | 11.1.3 | `VSIN`, `VSIN3`, `VDC`, `THY`, `ACTRL`, `COMP`, `VSEN`, `Resistor` |
| [`06-three-phase-thyristor-rectifier-full-bridge.psimsch`](03-controlled-rectifiers-and-ac-controllers/06-three-phase-thyristor-rectifier-full-bridge.psimsch) | Three-phase full-bridge thyristor rectifier | 26.0 | `VSIN`, `VSIN3`, `VDC`, `THY`, `ACTRL`, `COMP`, `VSEN`, `Resistor` |
| [`07-three-phase-thyristor-rectifier-thd-analysis.psimsch`](03-controlled-rectifiers-and-ac-controllers/07-three-phase-thyristor-rectifier-thd-analysis.psimsch) | Three-phase thyristor rectifier THD analysis | 26.0 | `VSIN`, `VSIN3`, `VDC`, `THY`, `ACTRL`, `COMP`, `VSEN`, `THD`, `Inductor`, `Resistor` |
| [`08-three-phase-thyristor-rectifier-closed-loop-pi.psimsch`](03-controlled-rectifiers-and-ac-controllers/08-three-phase-thyristor-rectifier-closed-loop-pi.psimsch) | Closed-loop PI-controlled three-phase thyristor rectifier | 9.1.4 | `VSIN`, `VSIN3`, `VDC`, `THY`, `PI`, `SUM2`, `COMP`, `VSEN`, `RL`, `Inductor`, `Capacitor` |
| [`09-three-phase-thyristor-ac-controller-report.psimsch`](03-controlled-rectifiers-and-ac-controllers/09-three-phase-thyristor-ac-controller-report.psimsch) | Three-phase thyristor/TRIAC AC controller circuit | 9.1.4 | `VSIN3`, `VDC`, `THY`, `COMP`, `VSEN`, `RL`, `Resistor` |

## 04 — DC-DC Converters (`04-dc-dc-converters/`)

| File | Description | PSIM | Key Blocks |
| --- | --- | :---: | --- |
| [`01-mosfet-pwm-converter-pi-control.psimsch`](04-dc-dc-converters/01-mosfet-pwm-converter-pi-control.psimsch) | PI-controlled MOSFET PWM DC-DC converter | 9.1.4 | `VSIN`, `VDC`, `MOSFET`, `DIODE`, `VTRI`, `PI`, `SUM2`, `COMP`, `VSEN`, `RL`, `Inductor`, `Capacitor` |
| [`02-mosfet-converter-current-voltage-pi.psimsch`](04-dc-dc-converters/02-mosfet-converter-current-voltage-pi.psimsch) | PI-controlled MOSFET converter with current and voltage sensors | 9.1.4 | `VSIN`, `VDC`, `MOSFET`, `DIODE`, `DIODE1`, `VTRI`, `PI`, `SUM2`, `COMP`, `VSEN`, `ISEN`, `RL` |
| [`03-mosfet-converter-dual-loop-pi.psimsch`](04-dc-dc-converters/03-mosfet-converter-dual-loop-pi.psimsch) | Dual-loop PI-controlled MOSFET converter | 9.1.4 | `VSIN`, `VDC`, `MOSFET`, `DIODE`, `VTRI`, `PI`, `SUM2`, `SUM2P`, `COMP`, `VSEN`, `ISEN`, `RL` |

## 05 — Inverters and Grid Control (`05-inverters-and-grid-control/`)

| File | Description | PSIM | Key Blocks |
| --- | --- | :---: | --- |
| [`01-single-phase-spwm-inverter.psimsch`](05-inverters-and-grid-control/01-single-phase-spwm-inverter.psimsch) | Single-phase MOSFET SPWM inverter (see `Simulation Control` note) | 26.0 | `VDC`, `VSIN`, `VTRI`, `MOSFET`, `COMP`, `NOTGATE`, `Inductor`, `Resistor` |
| [`02-single-phase-inverter-dual-loop-pi.psimsch`](05-inverters-and-grid-control/02-single-phase-inverter-dual-loop-pi.psimsch) | Single-phase DC-AC inverter with dual-loop PI control | 26.0 | `VDC`, `VSIN`, `VTRI`, `SUM2`, `SUM2P`, `PI`, `COMP`, `NOTGATE`, `VSEN`, `ISEN`, `PWM` |
| [`03-three-phase-spwm-inverter-basic.psimsch`](05-inverters-and-grid-control/03-three-phase-spwm-inverter-basic.psimsch) | Three-phase carrier-comparison SPWM inverter (basic) | 26.0 | `VDC`, `VTRI`, `COMP3`, `COMP4`, `COMP5` |
| [`04-three-phase-spwm-inverter-filtered.psimsch`](05-inverters-and-grid-control/04-three-phase-spwm-inverter-filtered.psimsch) | Three-phase SPWM inverter with LC filter | 26.0 | `VDC`, `VTRI`, `COMP6`, `COMP7`, `COMP8`, `Capacitor`, `Resistor` |
| [`05-three-phase-igbt-inverter-dq-pi.psimsch`](05-inverters-and-grid-control/05-three-phase-igbt-inverter-dq-pi.psimsch) | Three-phase IGBT inverter (`dq` and PI control) | 9.1.4 | `VSIN3`, `VDC_GND`, `IGBT`, `VTRI`, `dqo`, `PI`, `SUM2`, `COMP`, `VSEN`, `ISEN`, `RL` |
| [`06-three-phase-inverter-dq-control.psimsch`](05-inverters-and-grid-control/06-three-phase-inverter-dq-control.psimsch) | Three-phase inverter with `dqo-abc` transformation control | 26.0 | `VDC`, `VSIN3`, `VTRI`, `dqo-abc`, `PI`, `SUM2`, `COMP`, `NOTGATE`, `VSEN`, `ISEN` |
| [`07-three-phase-inverter-pq-control-v1.psimsch`](05-inverters-and-grid-control/07-three-phase-inverter-pq-control-v1.psimsch) | Three-phase grid-connected inverter with active/reactive power (`PQ`) control v1 | 26.0 | `VDC`, `VSIN3`, `RL3`, `VTRI`, `ABC2DQO`, `DQO2ABC`, `PI`, `SUM2`, `MULT`, `DIVD`, `FILTER_LP1` |
| [`08-three-phase-inverter-pq-control-v2.psimsch`](05-inverters-and-grid-control/08-three-phase-inverter-pq-control-v2.psimsch) | Three-phase grid-connected inverter with active/reactive power (`PQ`) control v2 | 26.0 | `VDC`, `VSIN3`, `RL3`, `VTRI`, `ABC2DQO`, `DQO2ABC`, `PI`, `SUM2`, `MULT`, `DIVD`, `FILTER_LP1` |
| [`09-single-phase-pll.psimsch`](05-inverters-and-grid-control/09-single-phase-pll.psimsch) | Single-phase PLL circuit (see `ms_user0.dll` note) | 11.1.3 | `VSIN`, `VSEN`, `MOSFET`, `DIODE`, `DLL_EXT12`, `Inductor`, `Capacitor`, `Resistor`, `RMS` |

## 06 — Proteus Circuits (`06-proteus-circuits/`)

| File | Description | Version | Key Components |
| --- | --- | :---: | --- |
| [`01-dc-12v-555-timer-dimmer.pdsprj`](06-proteus-circuits/01-dc-12v-555-timer-dimmer.pdsprj) | 555-timer-based 12V DC PWM dimmer circuit (ISIS schematic + ARES PCB layout) | Proteus 8.17 | `555`, `POT-HG`, `1N4148`, `12V (BATTERY)`, `LAMP`, `LED`, `TBLOCK` |

## Notes and Compatibility

- **PSIM version compatibility:** **Altair PSIM 26.0** and newer can open all `.psimsch` files. Older versions (`9.1.4` / `11.1.3`) can only open files saved in the same or an earlier version.
- **Proteus files:** `.pdsprj` project files open in **Proteus 8.17** or newer and contain both the schematic (ISIS) and PCB layout (ARES). `*.user.workspace`, `*.pdsbak`, and `*.DBK` files are excluded via `.gitignore`.
- **`05-inverters-and-grid-control/01-single-phase-spwm-inverter.psimsch`:** Binary structure inspection did not detect a `Simulation Control` (`TIME`) block; you may need to add one in the PSIM GUI before running the simulation.
- **`05-inverters-and-grid-control/09-single-phase-pll.psimsch`:** References an external **`ms_user0.dll`** block; since this DLL is not included in the repository, running it directly on another machine may produce a missing DLL error.
- Simulation output files (`*.smv`), netlist files (`*.cct`), and auto-backups (`.bak`, `*$*$.psimsch`, `*(backup)*.psimsch`) are excluded via `.gitignore`.
