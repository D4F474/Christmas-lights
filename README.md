# Christmas Lights Controller (PLC Ladder Logic)

A PLC-based multi-mode Christmas lighting control system designed and implemented as a course project for **Specialized Computer Systems** at the **Technical University of Varna**.

> **Course:** Specialized Computer Systems  
> **University:** Technical University of Varna — Department of Computer Systems and Technologies (KST)  
> **Author:** Dimitar Veselinov (Year IV, Group 2a, Faculty No. `22621429`)  
> **Supervisor:** Asst. Prof. I. Boychev  
> **PLC Environment:** Schneider Electric EcoStruxure Machine Expert – Basic (Ladder Diagram)

---

## Table of Contents

- [Project Requirements](#project-requirements)
- [Hardware & I/O Resource Allocation](#hardware--io-resource-allocation)
- [Algorithm Flowchart](#algorithm-flowchart)
- [Multivibrator Timing & Timer Calculations](#multivibrator-timing--timer-calculations)
- [Lighting Modes & Subroutines Overview](#lighting-modes--subroutines-overview)
- [PLC Program (Ladder Logic)](#plc-program-ladder-logic)
  - [Master Task](#master-task)
  - [Mode Selection (`ModePick - SR3`)](#mode-selection-modepick---sr3)
  - [Dynamic Speed Control (`ChangeSpeed - SR8`)](#dynamic-speed-control-changespeed---sr8)
  - [Lamp Output Mapping (`Lampi - SR1`)](#lamp-output-mapping-lampi---sr1)
  - [Mode 1 — Forward Shift Register (`First - SR0`)](#mode-1--forward-shift-register-first---sr0)
  - [Modes 2, 3 & 4 — Drum Sequencers (`SR2`, `SR4`, `SR6`)](#modes-2-3--4--drum-sequencers-sr2-sr4-sr6)
  - [Mode 5 — Reverse Shift Register (`six - SR7`)](#mode-5--reverse-shift-register-six---sr7)
  - [Mode 6 — Combined Shift Registers (`SR0` + `SR7` + `SR1`)](#mode-6--combined-shift-registers-sr0--sr7--sr1)
  - [Mode 7 — RTC Time-Scheduled Mode (`Four - SR5`)](#mode-7--rtc-time-scheduled-mode-four---sr5)
- [Repository Structure](#repository-structure)

---

## Project Requirements

The controller must implement automated and interactive Christmas lighting satisfying all six grading criteria:

1. **Minimum 6 Lighting Modes:** Implementation of at least 6 distinct lighting patterns (7 active modes implemented via counter `%C0`).
2. **Duty Cycle / Timing Adjustment:** Ability to change lamp on/off durations relative to the repetition period.
3. **Manual / Automatic Mode Switching:** Switching between lighting modes via control input (`%I0.0` / `%M0` cycling `%C0`).
4. **Combined Mode:** Execution of a composite pattern combining multiple lighting routines simultaneously.
5. **Time-of-Day Scheduling:** Automatic parameter/speed adjustment within a defined time interval using the Real-Time Clock (`%RTC0`).
6. **Auxiliary PLC Blocks:** Use of supporting PLC functions including `TON`/`TOF` timers, Shift Bit Registers (`%SBR`), Drum Controllers (`%DR`), Up/Down Counter (`%C0`), and Real-Time Clock (`%RTC0`).

---

## Hardware & I/O Resource Allocation

The controller drives **8 output lamps** (4 color pairs: Blue, Yellow, Green, Red) and reads digital control inputs:

| Address | Symbol | Type | Description |
| :--- | :--- | :--- | :--- |
| `%I0.0` | `STARTIRAI` | Digital Input | Master Start/Stop switch (sets/resets `%M0` and increments mode counter `%C0`) |
| `%I0.1` | — | Digital Input | Speed toggle button (`ChangeSpeed - SR8`, switches `%TM0`/`%TM1` preset between `500 ms` and `1000 ms`) |
| `%Q0.2` | `BLUEL1` | Digital Output | Blue Lamp 1 |
| `%Q0.3` | `YELLOWL1` | Digital Output | Yellow Lamp 1 |
| `%Q0.4` | `GREENL1` | Digital Output | Green Lamp 1 |
| `%Q0.5` | `REDL1` | Digital Output | Red Lamp 1 |
| `%Q0.6` | `BLUEL2` | Digital Output | Blue Lamp 2 |
| `%Q0.7` | `YELLOWL2` | Digital Output | Yellow Lamp 2 |
| `%Q0.8` | `GREENL2` | Digital Output | Green Lamp 2 |
| `%Q0.9` | `REDL2` | Digital Output | Red Lamp 2 |

> *Note: In the original written report text, the two inputs were informally noted as `I0.1`/`I0.2` and `Q0.9` had a label typo as `Q0.8`; the exact implemented addresses in the PLC symbol table and ladder logic are shown above.*

### PLC Symbol Table

![PLC Symbols Table](images/24_symbols_table.png)

---

## Algorithm Flowchart

When `%M0` transitions to `1`, the mode counter `%C0` increments (up to `Preset = 8`, automatically resetting to `0` when `%C0.D` triggers). Each counter value `%C0.V` from `1` to `7` activates a different lighting mode, while `%C0.V = 0` represents the inactive state.

![Algorithm Flowchart](images/01_flowchart.png)

---

## Multivibrator Timing & Timer Calculations

The system relies on software multivibrators built from paired `TON` (On-Delay) timers (e.g., `%TM0` + `%TM1` driving `%M1`) and `TOF` (Off-Delay) timers for clean 500 ms reset delays when disabling shift registers.

![Multivibrator Timing Diagram](images/02_timing_diagram.jpeg)

### Timer Variable Calculations

Using $T = TB \times P$ (Time Base $\times$ Preset):

| Timer | Type | Time Base (`TB`) | Preset (`P`) | Duration | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `%TM0` (`TON0`) | `TON` | `1 ms` | `1000` (or `500`) | `1.0 s` (`0.5 s` fast) | Main multivibrator ON-delay (sets `%M1`) |
| `%TM1` (`TON1`) | `TON` | `1 ms` | `1000` (or `500`) | `1.0 s` (`0.5 s` fast) | Main multivibrator OFF-delay (resets `%M1`) |
| `%TM2` (`TON2`) | `TON` | `1 ms` | `3000` | `3.0 s` | `SR0` slower multivibrator ON-delay (sets `%M2`) |
| `%TM3` (`TON3`) | `TON` | `1 ms` | `1500` | `1.5 s` | `SR0` slower multivibrator OFF-delay (resets `%M2`) |
| `%TM4` (`TOF4`) | `TOF` | `1 ms` | `500` | `0.5 s` | Off-delay keeping `SR0`/`SR1`/`SR7` active briefly on mode exit for reset |
| `%TM5` (`TOF5`) | `TOF` | `1 ms` | `500` | `0.5 s` | Off-delay keeping `SR0`/`SR1` active briefly on mode exit for reset |
| `%TM6` (`TON6`) | `TON` | `10 ms` | `300` | `3.0 s` | `SR7` multivibrator ON-delay (sets `%M7`) |
| `%TM7` (`TON7`) | `TON` | `10 ms` | `150` | `1.5 s` | `SR7` multivibrator OFF-delay (resets `%M7`) |
| `%TM8` (`TOF8`) | `TOF` | `10 ms` | `50` | `0.5 s` | Off-delay keeping `SR7`/`SR1` active briefly on mode exit for reset |
| `%TM9` (`TOF9` / `TOF0`) | `TOF` | `10 ms` | `50` | `0.5 s` | Off-delay keeping `SR5`/`SR1` active briefly on mode exit for reset |

---

## Lighting Modes & Subroutines Overview

| Counter (`%C0.V`) | Mode | Subroutines Called | Core Mechanism & Behavior |
| :---: | :--- | :--- | :--- |
| `0` | Inactive | — | All patterns idle |
| `1` | **Mode 1** | `SR0`, `SR1` | Forward shift register (`%SBR0`, `CU`) driven by slower multivibrator (`%TM2`/`%TM3`); `%M2` injects bit 0 and shifts forward |
| `2` | **Mode 2** | `SR2` | 8-step Drum Controller (`%DR0`, **Drum 0**) stepped on rising edge of `%M0 & %M1` |
| `3` | **Mode 3** | `SR4` | 8-step Drum Controller (`%DR1`, **Drum 1**) stepped on rising edge of `%M0 & %M1` |
| `4` | **Mode 4** | `SR6` | 8-step Drum Controller (`%DR2`, **Drum 2**) stepped on rising edge of `%M0 & %M1` |
| `5` | **Mode 5** | `SR7`, `SR1` | Reverse shift register (`%SBR1`, `CD`) with `%M7` injecting bit 7 (`%SBR1.7`), shifting downward; resets at `%SBR1.3` |
| `6` | **Mode 6** | `SR0`, `SR7`, `SR1` | **Combined mode:** runs forward (`SR0`) and reverse (`SR7`) shift registers simultaneously (`%SBR0.3` / `%SBR1.3` reset) |
| `7` | **Mode 7** | `SR5`, `SR1` | **RTC-scheduled mode:** uses `%RTC0.HOURS` (`07:00–14:00` sets main multivibrator preset to `500 ms`; outside window resets to `1000 ms` when `%M0` is off) |

---

## PLC Program (Ladder Logic)

### Master Task

The `Master Task` handles:
- **Rungs 0–1:** Latching `%M0` from `%I0.0` (`STARTIRAI`).
- **Rung 2:** Reading the Real-Time Clock (`%RTC0`).
- **Rungs 3–4:** Main multivibrator (`%TM0`, `%TM1`) toggling `%M1`.
- **Rung 5:** Unconditional calls to `SR3` (`ModePick`) and `SR8` (`ChangeSpeed`).
- **Rungs 6–12:** Dispatching modes `%C0.V = 1..7` to their respective subroutines (`SR0`–`SR7`), using `TOF` timers (`%TM4`, `%TM5`, `%TM8`, `%TM9`) where shift-register cleanup is needed on deactivation.

![Master Task Rungs 0 to 3](images/06_master_task_rungs_0_3.png)
![Master Task Rungs 4 to 7](images/07_master_task_rungs_4_7.png)
![Master Task Rungs 8 to 11](images/08_master_task_rungs_8_11.png)
![Master Task Rung 12](images/09_master_task_rung_12.png)

---

### Mode Selection (`ModePick - SR3`)

`SR3` uses up-counter `%C0` (`Preset = 8`). Each activation of `%M0` pulses the `CU` (Count Up) input. When `%C0` reaches `8`, `%C0.D` (Done) becomes `1` and triggers `R` (Reset), looping back to the beginning.

![ModePick SR3](images/17_sr3_mode_pick.png)

---

### Dynamic Speed Control (`ChangeSpeed - SR8`)

`SR8` monitors `%I0.1` to dynamically adjust the main multivibrator period:
- When `%I0.1 = 1`: sets `%TM0.P := 500` and `%TM1.P := 500` (faster blink rate).
- When `%I0.1 = 0`: restores `%TM0.P := 1000` and `%TM1.P := 1000` (default period).

![ChangeSpeed SR8](images/23_sr8_change_speed.png)

---

### Lamp Output Mapping (`Lampi - SR1`)

`SR1` maps the shift register bits (`%SBR0.0–%SBR0.3` and `%SBR1.4–%SBR1.7`) as well as mode-specific auxiliary flags (`%M3`, `%M5`, `%M7` gated by `%C0.V = 3, 4, 7`) directly to physical outputs `%Q0.2` through `%Q0.9`.

![Lampi SR1 Rungs 0 and 1](images/12_sr1_lamps_rungs_0_1.png)
![Lampi SR1 Rungs 2 and 3](images/13_sr1_lamps_rungs_2_3.png)
![Lampi SR1 Rungs 4 and 5](images/14_sr1_lamps_rungs_4_5.png)
![Lampi SR1 Rungs 6 and 7](images/15_sr1_lamps_rungs_6_7.png)

---

### Mode 1 — Forward Shift Register (`First - SR0`)

Activated when `%C0.V = 1` (and combined in Mode 6):
- Uses a slower multivibrator (`%TM2` = `3000 ms`, `%TM3` = `1500 ms`) toggling `%M2`.
- When `%M2 = 1`, bit 0 (`%SBR0.0`) is set to `1`.
- When `%M2 = 0` and `%M1 = 1`, `%SBR0` shifts forward (`CU`).
- Resets automatically when `%SBR0.3` is reached or on the falling edge of `%M0` (aided by the 500 ms `TOF` delay).

![First SR0 Rungs 0 to 2](images/10_sr0_first_rungs_0_2.png)
![First SR0 Rung 3](images/11_sr0_first_rung_3.png)

---

### Modes 2, 3 & 4 — Drum Sequencers (`SR2`, `SR4`, `SR6`)

Three 8-step Drum Controllers (`%DR0`, `%DR1`, `%DR2`) generate multi-lamp choreographed sequences, advancing one step on every rising pulse of `%M0 & %M1` and resetting at the end of the sequence (`%DRx.F`) or when `%M0` falls:

#### Mode 2 (`%C0.V = 2`) — `Second (SR2)` / Drum 0 (`%DR0`)
Alternating symmetric lamp groups across 8 steps.

![Drum 0 Assistant](images/03_drum0_assistant.png)
![Second SR2](images/16_sr2_second_drum0.png)

#### Mode 3 (`%C0.V = 3`) — `Third (SR4)` / Drum 1 (`%DR1`)
Running diagonal wave across `%Q0.2`–`%Q0.9`, culminating with all lamps illuminated on Step 7.

![Drum 1 Assistant](images/04_drum1_assistant.png)
![Third SR4](images/18_sr4_third_drum1.png)

#### Mode 4 (`%C0.V = 4`) — `Five (SR6)` / Drum 2 (`%DR2`)
Paired alternating color blocks (`BLUEL1`/`YELLOWL1` + `BLUEL2`/`YELLOWL2` alternating with `GREENL1`/`REDL1` + `GREENL2`/`REDL2`).

![Drum 2 Assistant](images/05_drum2_assistant.png)
![Five SR6](images/20_sr6_five_drum2.png)

---

### Mode 5 — Reverse Shift Register (`six - SR7`)

Activated when `%C0.V = 5`:
- Runs a multivibrator (`%TM6` = `10 ms × 300`, `%TM7` = `10 ms × 150`) driving `%M7`.
- `%M7` sets the 7th bit (`%SBR1.7`) to `1`, and `%M1 & !%M7` pulses `CD` (Count Down) to shift in the reverse direction.
- Resets when `%SBR1.3` is reached or on the falling edge of `%M0`.

![Six SR7 Rungs 0 to 2](images/21_sr7_six_rungs_0_2.png)
![Six SR7 Rung 3](images/22_sr7_six_rung_3.png)

---

### Mode 6 — Combined Shift Registers (`SR0` + `SR7` + `SR1`)

Activated when `%C0.V = 6` (see [Master Task Rung 11](images/08_master_task_rungs_8_11.png)):
- Simultaneously executes **`SR0`**, **`SR7`**, and **`SR1`**, combining both the forward (`%SBR0`) and reverse (`%SBR1`) shift registers until reaching the 3rd bit reset condition (`%SBR0.3` / `%SBR1.3`), then restarting from the beginning.

---

### Mode 7 — RTC Time-Scheduled Mode (`Four - SR5`)

Activated when `%C0.V = 7`:
- Reads `%RTC0.HOURS` to enforce a time-window schedule:
  - **07:00 – 14:00 (`%RTC0.HOURS > 7` and `< 14`):** sets `%TM0.P := 500` and `%TM1.P := 500`.
  - **Outside window / when `%M0` turns off (`Rung 3`):** restores `%TM0.P := 1000` and `%TM1.P := 1000`.
- Mirrors `%M1` onto `%M7` to synchronize lamp output toggling in `SR1`.

![Four SR5](images/19_sr5_four_rtc.png)

---

## Repository Structure

```text
christmas-lights-plc/
├── README.md
└── images/
    ├── 01_flowchart.png
    ├── 02_timing_diagram.jpeg
    ├── 03_drum0_assistant.png
    ├── 04_drum1_assistant.png
    ├── 05_drum2_assistant.png
    ├── 06_master_task_rungs_0_3.png
    ├── 07_master_task_rungs_4_7.png
    ├── 08_master_task_rungs_8_11.png
    ├── 09_master_task_rung_12.png
    ├── 10_sr0_first_rungs_0_2.png
    ├── 11_sr0_first_rung_3.png
    ├── 12_sr1_lamps_rungs_0_1.png
    ├── 13_sr1_lamps_rungs_2_3.png
    ├── 14_sr1_lamps_rungs_4_5.png
    ├── 15_sr1_lamps_rungs_6_7.png
    ├── 16_sr2_second_drum0.png
    ├── 17_sr3_mode_pick.png
    ├── 18_sr4_third_drum1.png
    ├── 19_sr5_four_rtc.png
    ├── 20_sr6_five_drum2.png
    ├── 21_sr7_six_rungs_0_2.png
    ├── 22_sr7_six_rung_3.png
    ├── 23_sr8_change_speed.png
    └── 24_symbols_table.png
```
