# Characterization data

| File | Contents |
| --- | --- |
| [Full Adder comparison](full-adder-comparison.csv) | Headline metrics and supporting power, area, and reference count data |
| [Timing group maxima](full-adder-timing-groups.csv) | Worst 50%–50% delay in each of the eight groups |
| [PWL transitions](full-adder-transitions.csv) | Ordered stimulus, expected output levels, and per-transition delay values |
| [Timing samples](full-adder-timing-samples.csv) | Selected rise, fall, and propagation-delay measurements with their conditions |
| [DRC debugging](full-adder-drc.csv) | Initial and final marker counts by category |
| [Physical verification](full-adder-physical-verification.csv) | Top-level PVS results and warning counts |
| [Sequential characterization](sequential-characterization.csv) | Latch hold, master–slave DFF capture, and modified TSPC timing, power, and sampled voltage extrema |

The reduction column in the comparison CSV uses `100 × (Original − Compound) / Original`. The timing group change column uses `100 × (Compound − Original) / Original`. The device counts in the comparison CSV describe the reference topologies. [Implemented device-count discussion](../docs/full-adder.md#original-full-adder)

Input vector strings use bit order A, B, Cin and retain leading zeros. A blank Carry group or Compound Carry delay marks a transition on which Carry holds its state. Blank Original per-transition cells indicate unavailable individual delay values. All eight Original group maxima are available. The 36 Compound per-transition values reproduce all eight Compound group maxima.

Sequential rows identify the circuit, measurement condition, and observation type. Closed-loop Q extrema are approximate waveform readings. The master–slave entries are discrete logic observations at approximate clock times.
