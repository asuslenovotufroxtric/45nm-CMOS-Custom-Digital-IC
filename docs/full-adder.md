# Full Adder Design and Optimization

I implemented a hierarchical and a compound-gate 1-bit Full Adder to evaluate how Carry factoring affects delay, supply power, and layout area. Both circuits produce Sum as the parity of `A`, `B`, and `Cin` and assert Carry when at least two inputs are high. I used the same directed transition sequence to compare timing and checked all eight settled input combinations. [Truth table and timing stimulus](../data/full-adder-transitions.csv)

## Original Full Adder

The hierarchical implementation instantiates two EXOR2 cells, two AND2 cells and one OR2 cell. The first XOR generates `P = A XOR B`. It drives both the second XOR and the AND computing `P·Cin`. A separate AND computes `A·B`. The OR combines these two terms. The paths to Carry include a three-gate route through XOR, AND and OR and a two-gate route through AND and OR.

![Virtuoso schematic of the Original Full Adder with two EXOR2, two AND2 and one OR2 cell.](../figures/full-adder/original-full-adder-schematic.png)

```mermaid
flowchart LR
    AB["A, B"] --> P["XOR2 · P"]
    AB --> G["AND2 · G = A·B"]
    C["Cin"] --> H["AND2 · H = P·Cin"]
    P --> H
    P --> S["XOR2 · S"]
    C --> S
    G --> O["OR2 · Cout"]
    H --> O
```

The **FA46T** reference count assumes two 14T XORs and three 6T gates. A 12T EXOR2 cell was available in the earlier coursework library. If both XOR instances use that master with 6T AND/OR gates, the total is 42. The flattened device count of the implemented hierarchy remains unverified.

## Compound Gate Full Adder

The carry network factors the majority expression into `Cout = A·B + (A+B)·Cin`. Its five-device NMOS pull-down network has two parallel branches, one for `A·B` and one for `Cin·(A+B)`. A five-device dual PMOS pull-up network drives the complement `X = Cout′`. An inverter produces `Cout`. Factoring reduces the carry network from six to five devices per polarity compared with the expanded three-product implementation.

![Virtuoso transistor schematic showing the Compound Full Adder's Carry network and internal X node.](../figures/full-adder/compound-carry-network-schematic.png)

*The complementary pull networks drive X. A separate inverter in the full cell hierarchy generates Cout.*

The Sum network evaluates `S = A·B·Cin + X·(A+B+Cin)`. The first term selects the all-ones case. The second selects cases with exactly one input high. Seven NMOS and seven PMOS form the compound network, followed by an output inverter. This gives **28 MOS devices**, counting 24 directly instantiated devices and two 2T inverters.

```mermaid
flowchart LR
    I["A, B, Cin"] --> X["Carry compound gate · X = Cout′"]
    I --> Y["Sum compound gate · Y = S′"]
    X --> Y
    X --> IC["Inverter · Cout"]
    Y --> IS["Inverter · S"]
```

`X` drives the Carry inverter and both polarities of the Sum network. Fanout, diffusion capacitance, and wiring can increase delay on paths through `X`. The Sum pull-down stack can reach three devices and its pull-up stack four. Quantifying the contribution of each mechanism would require internal-node measurements and extracted parasitics.

## Functional and timing testbenches

Spectre transient runs used GPDK045 at 1 V with 1 fF on each output. The Compound timing run used 27 °C, conservative simulator settings, and LVT devices with L = 45 nm, two 120 nm fingers, and multiplier one for a total W of 240 nm. Original sizing depends on the reused cells.

The functional VPULSE pattern used `A/B/Cin` periods of 8/4/2 ns to cover all eight input combinations. Both circuits produced correct settled outputs. Transient excursions appeared on the Compound outputs and on the Original Sum near 2 and 6 ns. Glitch widths and amplitudes remain uncharacterized.

![Virtuoso Original Full Adder testbench with three VPULSE inputs, a 1 V supply, and a 1 fF load on each output.](../figures/full-adder/original-full-adder-vpulse-testbench.png)

*Original VPULSE testbench for functional and supply-power measurements. The timing sweep used a separate PWL stimulus.*

![Expected input and output logic levels for the eight consecutive VPULSE input combinations.](../figures/full-adder-functional-pattern.png)

The functional pattern shows expected settled logic levels at the nominal stimulus times.

The 25 ns PWL run changed one input at a time with nominal 1 ps edges at 1 ns intervals. The sequence covers all 24 directed one-bit changes. Sum toggles on every change, and Carry toggles on 12 transitions when the two fixed inputs differ, giving **36 measurements** per circuit. I measured propagation delay between input and output 0.5 V crossings within a window around the intended edge. Critical delay is the maximum across these measurements. The eight timing groups use the same labels for both architectures, including the Original Carry propagate (P) and generate-term (G) paths.

![Eight timing-group maxima showing faster Compound carry-propagate paths and slower Compound Sum paths.](../figures/full-adder-timing-groups.png)

| Architecture | Critical edge | Input vector change (A, B, Cin) | Delay | Opposite output edge, same fixed inputs |
| --- | --- | --- | ---: | ---: |
| Original | B↑ → Cout↑ at T10 | 001 → 011 | 76.1594 ps | 70.7125 ps |
| Compound | B↓ → S↑ at T23 | 011 → 001 | 67.0201 ps | 49.8797 ps |

![ViVA capture showing the Original B rising edge followed by Cout rising near 10 ns.](../figures/full-adder/original-critical-carry-edge.png)

*Original critical Carry transition. The ViVA markers span approximately 76.21 ps. The ADE result at the 0.5 V crossings is 76.1594 ps.*

![ViVA capture showing the Compound B falling edge followed by Sum rising near 23 ns.](../figures/full-adder/compound-critical-sum-edge.png)

*Compound critical Sum transition. The ViVA markers span approximately 67.13 ps. The ADE result at the 0.5 V crossings is 67.0201 ps.*

The Original and Compound inverse-delay indices are 13.1304 and 14.9209 GHz, respectively. These are nominal combinational indices. Clock frequency in a registered path would also depend on sequential cell delays, interconnect, and clock uncertainty.

The Compound result improves the two carry-propagate maxima by about 37%. Its Cin → S maximum rises from 27.9512 to 53.5274 ps. Carry factoring reduces gate depth on some paths. Sum now depends on the internal Carry complement, so its worst path sees the combined effect of `X` loading, stack resistance and the output inverter. A detailed delay breakdown would require probing internal nodes and extracted interconnect. See the [group maxima](../data/full-adder-timing-groups.csv), [transition-level data](../data/full-adder-transitions.csv), and [selected timing samples](../data/full-adder-timing-samples.csv).

## Power and area

I calculated average supply power from the current delivered to the DUT over 8–16 ns in the VPULSE run. The Original consumed 3.379 µW and the Compound 2.0282 µW. Integrated energy over that window was 27.03 fJ and 16.2256 fJ, respectively, or about 3.379 and 2.0282 fJ per vector. The Compound power run used a legacy test label. Its standalone VPULSE netlist is unavailable, while the PWL timing netlist identifies the Compound DUT directly.

Fewer gates and switching nodes can lower switched capacitance. Effective capacitance, internal glitching, and transitions at `X` also affect energy. The single stimulus average does not resolve those contributions. Layout area decreased by 10.3115 µm², while the bounding box became wider and shorter. Routing tracks, taps, spacing and via access consume area independently of transistor count. See [layout and physical verification](physical-verification.md) for the implementation and DRC closure.

Delay and power values are pre-layout results. Layout bounding boxes, DRC, and LVS were evaluated separately. The timing-sample dataset retains 10–90% slew measurements from selected VPULSE edges. An architecture-level slew comparison would require matching those edges between circuits.
