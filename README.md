# Tessent ATPG kit for scan-inserted ISCAS89

One set of dofiles, driven by environment variables, that runs four flows on every circuit:

| Flow | Dofile | Fault model | Base patterns |
|---|---|---|---|
| `sa` | `atpg_sa.do` | stuck-at | none |
| `tdf` | `atpg_tdf.do` | transition, launch-off-capture | none |
| `ca_static` | `atpg_ca_static.do` | UDFM `-static_fault` | `sa.ascii` (top-off) |
| `ca_delay` | `atpg_ca_delay.do` | UDFM `-delay_fault`, LOC | `tdf.ascii` (top-off) |

`common.tcl` holds the shared steps; `run_all.sh` loops over `designs.list`; `summarize.py` builds `runs/summary.csv`.

## What it assumes

- Scan insertion wrote, for each circuit, a netlist `<design>_scan.v` plus the `write_atpg_setup` pair `<design>_scan.dofile` / `<design>_scan.testproc`. Change `NETLIST_FMT` / `SETUP_FMT` in `run_all.sh` if yours are named differently.
- If you only kept the `.testproc`, you can rewrite the dofile by hand. It usually needs only `add_scan_groups grp1 <file>.testproc`, an `add_scan_chains` line per chain, and `add_clocks 0 <clk>`.
- Every Tessent run starts in the folder that holds the setup dofile, so a relative testproc path inside it still works. Use absolute paths for everything you set in `run_all.sh`.
- The cell names in your UDFM files must match the cell module names in the netlist.

## Order to do it in

1. **Learn on s27 by hand first.** Start `tessent -shell` and type the steps from `common.tcl` and `atpg_sa.do` one at a time. After `set_system_mode analysis`, read the DRC summary and run `report_scan_chains`, `report_clocks`, `report_statistics -detailed_analysis` and `report_faults -class AU`.
2. **Batch one flow, one circuit:** `FLOWS=sa ./run_all.sh s27`. Get it clean (no DRC violations, no `// Error` lines) before scaling up.
3. **Check the patterns in simulation:** `WRITE_SERIAL=1 FLOWS=sa ./run_all.sh s27`. Simulate `sa_serial_tb.v` (this proves the chain and testproc work) and `sa_parallel_tb.v` with your library's Verilog models. Expect zero mismatches.
4. **Run everything:** `./run_all.sh`, then read `runs/summary.csv`.

## What to look for

- **Stuck-at.** After full scan, test coverage should be close to 100%. Leftover faults should be UD (redundant or tied logic). AU faults or DRC violations point to a setup problem, not a hard circuit.
- **Transition.** Expect lower coverage than stuck-at. PIs are held, POs are masked, and the launch vector is the circuit's own response, so some transitions can't be launched. Comment out lines in `setup_loc_delay_test` one at a time and rerun to see what each constraint costs.
- **Cell-aware.** The `tc_from_base_%` column shows how much cell-aware coverage the stuck-at or transition patterns already gave you. The final columns show what top-off added and how many extra patterns it took. `CA_MODE=standalone` runs cell-aware ATPG from scratch so you can compare pattern counts. Also check the transcript for cells that have no UDFM model.

## Things you may need to adjust

- `add_input_constraints -all -hold` can replace a C0/C1 constraint on a test-mode pin. If your setup dofile has one, add it again after that line in `common.tcl`.
- Transition patterns use the testproc's timeplate, so in simulation they run at shift speed. For true at-speed timing (for example in an SDF simulation), add a named capture procedure with a fast timeplate.
- Some command options could not be run when this kit was written. If one is rejected, check it with `help <command>` in your Tessent version. The likeliest ones are `-static_fault` / `-delay_fault` on `set_fault_type udfm`, and `-ascii` on `write_patterns`.
- If scan insertion wrote a TSDB instead of a dofile, swap the `read_verilog` and `dofile` lines for `read_design` and `import_scan_mode`.
