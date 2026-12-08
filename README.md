# Sorting Line – TIA Portal V21 + Factory I/O + WinCC

PLC portfolio project: a box-sorting line that measures box height and sends tall boxes to the left and short boxes to the right. It runs on a simulated Siemens S7-1500 (PLCSIM) connected to the Factory I/O scene *Sorting by Height (Basic)*. A KTP700 Basic HMI is built in WinCC.

▶ **Video demo:** [watch on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7536056413576519681/) (also in `media/`)

## What it shows

- **Reusable function blocks:** one FB per station (`ENTRY_CONVEYOR`, `SORTER`, `SIDE_CONVEYOR`). The side-conveyor FB is written once and used twice, with one instance for each side.
- **Station state in a global DB** (`STATION`: `Running`, `Purging`) shared by all blocks.
- **Height sorting:** a tall box is latched while the pallet passes the height gate. The transfer is then sent left (tall) or right (short) and cleared when the pallet leaves the transfer.
- **Pallet counting with CTUD:** each side conveyor counts pallets up at the entry and down at the exit, and never goes below 0. A CTU counts delivered boxes.
- **Purge on restart:** if the line was stopped with pallets on the side conveyors, those conveyors run for 8 s (TP) on the next start, so they empty and the counters stay correct.
- **Jam watchdog:** if a pallet does not leave the transfer within 10 s (TON), the line stops and an alarm is raised. The timer is paused during the purge, so the purge does not cause a false alarm.
- **HMI (KTP700 Basic):** Start / Stop / Reset, Running and Purging lamps, pallet and box counters, and a discrete alarm (*"Jam on transfer: check the pallet and press Reset"*) shown in an alarm view.
- **Physical panel and HMI together:** both the panel and the HMI can command the line. The HMI writes memory bits, not inputs, and they are OR-ed with the panel buttons in OB1.
- Counters reset only with the line stopped (`Reset AND NOT Running`).

## Program structure

| Block | Type | Role |
|---|---|---|
| `OB1` | OB | Commands (panel + HMI), calls to all FBs, lamps, total counter |
| `ENTRY_CONVEYOR` | FB | Start/stop latch, infeed conveyor and load rollers |
| `SORTER` | FB | Height measurement, transfer direction, jam watchdog |
| `SIDE_CONVEYOR` | FB (×2) | Pallet counter (CTUD), delivered counter (CTU), purge (TP) |
| `STATION` | Global DB | `Running`, `Purging` |

All networks are in LAD and have English titles.

## Files

- `code/` – all blocks exported to PDF from TIA Portal, and the tag table (Excel)
- `screenshots/` – Factory I/O scene, project tree, OB1, SORTER, SIDE_CONVEYOR, HMI running and HMI with the jam alarm
- `project/` – TIA Portal archive (`.zap21`)
- `media/` – video demo

## Tools

Siemens TIA Portal V21 (STEP 7, WinCC), S7-PLCSIM, Factory I/O (S7-PLCSIM driver, S7-1500).

## Author

José Cerejo – PLC / Automation Engineer · [LinkedIn](https://www.linkedin.com/in/josecerejo/)
