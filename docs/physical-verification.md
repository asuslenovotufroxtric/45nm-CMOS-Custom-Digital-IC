# Full Adder layout and physical verification

Companion to [Full Adder Design and Optimization](full-adder.md)

I built both layouts in Virtuoso Layout XL and used SKILL for layout automation and batch geometry corrections. I verified geometry and connectivity in Cadence PVS and compared the layout bounding boxes using the same measurement method. [DRC repair data](../data/full-adder-drc.csv)

## Placement and routing

![Cadence Virtuoso view of the routed Original Full Adder layout, showing two upper XOR cells and three lower AND and OR cells.](../figures/full-adder/original-full-adder-layout.png)

*Original layout routes the reused gate instances as a two-row hierarchy.*

![Cadence Virtuoso view of the routed Compound Full Adder layout with PMOS and NMOS rows and two inverter instances.](../figures/full-adder/compound-full-adder-layout.png)

*Compound layout groups NMOS and PMOS devices into rows with shared source regions.*

![Schematic placement comparison showing two Original logic-cell rows and the Compound PMOS and NMOS rows with two output inverters.](../figures/full-adder-layout-organization.png)

| Property | Original Full Adder | Compound Gate Full Adder |
| --- | --- | --- |
| Placement | Two EXOR2s above two AND2s and one OR2 | PMOS and NMOS rows, shared source regions, two reused inverters |
| Main layers | Metal2 and Metal4 signals, Metal3 supply | Metal2 local connections and pins, Metal3 vertical branches, Metal4 horizontal tracks and supply, Metal5 bridges |
| Top-level via count | 22 | 199 |
| Bounding box | 10.450 × 5.750 µm | 12.200 × 4.080 µm |
| Area | 60.0875 µm² | 49.7760 µm² |

The via counts cover top-level routing. They exclude via shapes inside Original child cells and inside Compound PCells or inverters. The Compound layout uses two-finger devices in a source–gate–drain–gate–source arrangement. Six abutments join devices on a shared supply source and remove redundant source contacts. Metal5 bridges carry `X = Cout′` and `net3 = S′`. The repair geometries fit within the measured Compound bounds. A separate bounding-box measurement after the final DRC rerun is unavailable.

## Original DRC closure

The initial DRC run found **two Metal3 spacing markers** in a narrow gap between the top-level VDD rail and the OR2 VDD rail. The gap measured 0.065 µm. Both sides belonged to VDD. The first Metal3 patch joined the rails across most of the affected length, leaving a spacing marker near the left end. A second overlapping patch closed that endpoint. The final PVS run returned zero markers. The patches fit within the existing bounding box.

## Compound DRC closure

The initial PVS run found **141 markers** in five categories. I used SKILL to apply repeated geometry edits across the affected shapes.

| Marker category | Initial | Source of marker and correction | Final |
| --- | ---: | --- | ---: |
| Metal1 minimum area | 48 | Small gate and drain landings. Added 48 Metal1 pads. | 0 |
| Metal2 minimum area | 42 | Small drain and source landings. Added 42 Metal2 pads. | 0 |
| Metal4 minimum area | 1 | Small bridge at the internal Carry node `X`. Added one Metal4 pad. | 0 |
| N-well minimum width | 2 | Common N-well had insufficient width. Expanded it from 0.240 to 0.340 µm. | 0 |
| Poly interconnect spacing | 48 | Narrow gaps at same-net finger connections. Extended 24 poly straps in the Y direction to close those gaps. | 0 |

The metal pads measure 0.180 × 0.120 µm, giving 0.0216 µm² per pad. The poly straps extend to 0.140 µm in Y. The edits retained the device topology and placement.

## Final PVS results

| Architecture | Final DRC excerpt | Final LVS excerpt |
| --- | --- | --- |
| Original | ![Original PVS DRC summary showing 562 checks and zero results.](../figures/full-adder/original-drc-summary.png) | ![Original PVS LVS result showing MATCH, ERC Empty and Extraction Clean.](../figures/full-adder/original-lvs-summary.png) |
| Compound | ![Compound PVS DRC summary showing 562 checks and zero results.](../figures/full-adder/compound-drc-summary.png) | ![Compound PVS LVS result showing MATCH, ERC Empty and Extraction Clean.](../figures/full-adder/compound-lvs-summary.png) |

![DRC markers fall from two to zero for the Original Full Adder and from 141 to zero for the Compound Full Adder. Both layouts achieve LVS MATCH.](../figures/full-adder-drc-reduction.png)

| Check | Original | Compound |
| --- | --- | --- |
| DRC rule checks | 562 | 562 |
| Final DRC markers | 0 | 0 |
| DRC viewer warnings | 10 | 9 |
| DRC viewer errors | 0 | 1 |
| LVS comparison | MATCH | MATCH |
| LVS ERC / extraction | Empty / Clean | Empty / Clean |
| LVS viewer warnings | 12 | 13 |

The Compound DRC run completed with zero rule markers. Its viewer separately displayed one error, whose underlying diagnostic remains unresolved. LVS extraction supports connectivity comparison. Timing and power were evaluated at the schematic level. [PVS results](../data/full-adder-physical-verification.csv)

## Layout automation

I used SKILL in the Original hierarchical layout flow and to apply the Compound metal-pad, poly-strap, and well-width repairs. I reran PVS DRC to verify the geometry and LVS to compare the physical connectivity with the schematic. The original SKILL scripts are unavailable.
