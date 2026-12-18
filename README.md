# SWYNEX VLSI Design Internship - Task 3: Simulate Testbench

A self-checking Verilog testbench for the `digital_controller` module from
Task 2, simulated with Icarus Verilog and compared against expected outputs
for every check.

## Result

**228 checks, 0 errors. Input combination coverage 16 of 16 (100%).**
The output was 1 in 14 checks and 0 in 214 checks, and every observed
output matched the expected output.

## What the testbench simulates

1. **Group 1 - supplied practice cases T01-T16** from `data/practice-data.csv`,
   checked against the expected outputs in that file. Only T08 expects a 1.
2. **Group 2 - twelve directed scenarios (synthetic, labeled S01-S12):**
   idle, enable only, one input only, both inputs on, reset asserted while
   the output is on, reset released, disable, re-enable, dropping each
   input, reset at idle, and returning to on.
3. **Group 3 - 200 pseudo-random cases (synthetic, fixed seed 42),** each
   checked against a golden reference model of the Task 2 specification:

       output_y = (~reset) & enable & input_a & input_b

Functional coverage is counted for all 16 input combinations and for both
output values, and printed in the summary at the end of the log.

## Files

| Path | What it is |
|---|---|
| `tb/digital_controller_tb.v` | Self-checking testbench (the deliverable) |
| `src/digital_controller.v` | Design under test, from Task 2, unchanged |
| `data/practice-data.csv` | Supplied practice input, unchanged |
| `data/data-dictionary.csv` | Supplied field definitions, unchanged |
| `evidence/simulation-log.txt` | Actual simulator output, all 228 checks |
| `evidence/validation.csv` | Expected vs observed per case |
| `evidence/waveform.png` | Waveform of Groups 1 and 2 |
| `evidence/digital_controller_tb.vcd` | Waveform dump for GTKWave |

## How to reproduce

You need Icarus Verilog (`iverilog` and `vvp`). From the repository root:

    iverilog -o evidence/sim src/digital_controller.v tb/digital_controller_tb.v
    vvp evidence/sim

Each case is applied for 10 ns, the observed output is compared with the
expected output, and a PASS or FAIL line is printed per check. The run ends
with the coverage summary and `ALL 228 TESTS PASSED`. The random seed is
fixed, so the same 200 random cases run every time.

## Validation highlights

- T08, normal input: enabled, both inputs high, no reset. Expected 1, observed 1.
- T01, empty input: everything low. Expected 0, observed 0.
- T16, constraint violation: reset high with enable and both inputs high,
  so reset must win. Expected 0, observed 0.
- S05, reset asserted while the output is on. Expected 0, observed 0.
- S06, reset released with inputs still high. Expected 1, observed 1.

## Assumptions and decisions

1. The controller is combinational, as established in Task 2, because the
   supplied data has no clock. Cases are held for 10 ns so the output
   settles before checking; this is a simulation step, not a hardware
   timing claim.
2. The golden reference model is the Task 2 specification itself, so the
   random group checks the RTL against the spec, not against the RTL.
3. Directed and random inputs are clearly labeled synthetic examples, as
   the brief allows. The only supplied input is `practice-data.csv`.
4. Coverage is measured on input combinations and output values, which is
   the meaningful coverage for a 4-input combinational module, and it
   reaches 100%.

## Limitations

- Simulation shows the logic matches the specification; it does not prove
  propagation delay, setup time or behaviour on real silicon. Timing
  documentation is Task 4.
- No glitch testing during simultaneous input transitions, and no
  unknown (X) or power-up state testing.
- The design under test is a simulated practice controller, not a real
  client design.
