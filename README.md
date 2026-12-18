# 45 nm CMOS Custom Digital IC Design

My university coursework in transistor-level CMOS design, circuit characterization, and custom physical implementation. I used Cadence Virtuoso with GPDK045, Spectre and ViVA for schematic simulation, and Layout XL and PVS for Full Adder layout and physical verification.

## Full Adder Design and Optimization

I implemented, simulated, laid out, and physically verified two 1-bit Full Adders to compare gate-level composition with a transistor-level compound-gate design. The Original reuses logic cells from earlier coursework. The Compound design factors the Carry and Sum functions into complementary CMOS networks.

![Cadence Virtuoso Layout XL view of the routed Compound Full Adder.](figures/full-adder/compound-full-adder-layout.png)

*Compound Full Adder layout showing separate PMOS and NMOS rows and routing for the internal Carry and Sum nodes.*

| Metric | Original | Compound | Reduction |
| --- | ---: | ---: | ---: |
| Critical delay, schematic-level PWL transient | 76.1594 ps | 67.0201 ps | 12.00% |
| Average supply power, schematic-level VPULSE transient | 3.379 µW | 2.0282 µW | 39.98% |
| Layout bounding-box area | 60.0875 µm² | 49.7760 µm² | 17.16% |
| Initial → final DRC markers | 2 → 0 | 141 → 0 | 100% each |
| Final PVS LVS result | MATCH | MATCH | |

![Original and Compound Full Adder comparison showing lower critical delay, average supply power and bounding-box area for the Compound design.](figures/full-adder-comparison.png)

The critical path moved from **B → Cout** to **B → S**. A PWL run exercised 24 directed input transitions and measured 36 input-to-output delays across eight timing groups per design. Both layouts returned zero markers across 562 PVS rule checks. The Compound DRC viewer separately displayed one error with an unavailable diagnostic. [Architecture, functional verification and timing](docs/full-adder.md) · [Layout, DRC, LVS and SKILL](docs/physical-verification.md)

## Sequential Circuit Design and Characterization

I designed and simulated an active-high transmission-gate latch, a rising-edge master–slave DFF, and a modified True Single-Phase Clock (TSPC) DFF. I characterized the TSPC cell at **13.8 ps setup**, **6.1 ps hold**, **21.63 ps mean clock-to-Q**, and **0.9939 µW** average supply power at 500 MHz. Its closed-loop amplitude check passed at 32 GHz and failed at 33 GHz. At 32 GHz, Q reached a valid low after the next rising clock edge. [Sequential circuits and measurement methods](docs/sequential-storage.md)

![ViVA waveform showing clock, data and Q for the master–slave transmission-gate DFF.](figures/sequential-circuits/master-slave-dff-transient.png)

*Spectre transient response showing Q capture and hold across consecutive rising clock edges.*

## Measurement scope

Timing and power come from nominal **pre-layout** schematic simulation. Area comes from layout bounding boxes. DRC and LVS results come from separate PVS runs. The case studies describe the unresolved Original device count, the slew sampling limits, and the Compound DRC diagnostic. [Characterization datasets](data/README.md)
