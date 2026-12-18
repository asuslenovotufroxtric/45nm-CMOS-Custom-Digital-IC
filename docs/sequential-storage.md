# Sequential Circuit Design and Characterization

I designed three CMOS sequential cells to verify level-sensitive storage, rising-edge capture, and single-phase dynamic operation. I characterized the modified TSPC flip-flop for edge timing, supply power, and closed-loop toggling. The Spectre schematic simulations used 1 V VDD and 1 fF output loading. The LVT devices used a 45 nm channel length, two 120 nm fingers, and multiplier one for a total device width of 240 nm. [Measurement data](../data/sequential-characterization.csv)

## Circuit implementation and functional verification

| Circuit | Architecture | Functional evidence |
| --- | --- | --- |
| Active-high D latch | Complementary transmission gates select input or inverter feedback. | Q holds when CLK is low. The test stimulus places D transitions in the closed phase, leaving high-phase transparency under changing D untested. |
| Rising-edge master–slave DFF | Low-active master and high-active slave. The hierarchical count is 22 MOSFETs across two latch instances and one clock inverter. | At rising clock edges near 1, 3, 5, 7 and 9 ns, Q captures 0, 1, 0, 1 and 0. |
| Rising-edge modified TSPC DFF | Single clock phase, three dynamic stages, output inverter, six PMOS and six NMOS, no preset. | Q captures at rising clock edges and holds through the data transitions exercised in the functional testbench. |

The latch input transmission gate conducts when CLK is high. During the low phase, the feedback gate closes the loop around two inverters. The master–slave circuit uses a clock inverter so the two latches are transparent on opposite phases.

![Virtuoso schematic of the master–slave transmission-gate DFF, with two latch instances and a clock inverter.](../figures/sequential-circuits/master-slave-dff-schematic.png)

![ViVA transient capture of the master–slave DFF showing CLK, D and Q over 20 ns.](../figures/sequential-circuits/master-slave-dff-transient.png)

*Spectre transient response showing the first five rising-edge captures: 0, 1, 0, 1, 0.*

```mermaid
flowchart LR
    D["D"] --> M["TG latch · Master"]
    M --> S["TG latch · Slave"]
    S --> Q["Q"]
    CK["CLK"] --> I["Inverter"]
    I --> M
    CK --> S
```

The TSPC schematic uses nodes `A`, `B`, and `QB` across its three stages. A data-controlled PMOS in the precharge network limits unnecessary switching, and an inverter generates `Q` from `QB`.

![Virtuoso transistor schematic showing the modified TSPC input stages and internal nodes.](../figures/sequential-circuits/modified-tspc-input-stages.png)

```mermaid
flowchart LR
    D["D"] --> A["Stage 1 · A"]
    A --> B["Stage 2 · B"]
    B --> QB["Stage 3 · QB"]
    QB --> Q["Output inverter · Q"]
    CLK["Single-phase CLK"] --> A
    CLK --> B
    CLK --> QB
```

## Modified TSPC characterization

![Virtuoso Modified TSPC testbench with independent clock and data sources, a 1 V supply and a 1 fF output load.](../figures/sequential-circuits/modified-tspc-testbench.png)

| Quantity | Measured result | Method |
| --- | ---: | --- |
| Setup, D rising / falling | 13.8 / 10.8 ps | Sweep D before CLK↑. Select a passing sample under functional voltage criteria. |
| Hold, D rising / falling | 6.1 / −8.0 ps | Sweep the signed D offset around CLK↑. Verify retention until the next rising edge. |
| Clock-to-Q, Q rising / falling | 18.43 / 24.83 ps | CLK↑ to Q at 0.5 V crossings. Mean 21.63 ps. |
| Average supply power | 0.9939 µW | Over 3–7 ns at a 500 MHz clock, using DUT supply current. |

Setup and hold use 0.5 V edge crossings and require a valid captured Q level of at least 0.9 V or at most 0.1 V. The worst measured setup and hold samples are 13.8 ps and 6.1 ps, respectively. The rising-data setup run ended before the next clock edge. A delay-degradation criterion and simulation convergence across settings remain open.

![ViVA setup sweep showing Modified TSPC DFF output trajectories around the 13.7 to 13.8 ps rising-data boundary.](../figures/sequential-circuits/modified-tspc-setup-sweep.png)

*Rising-data setup sweep. The 13.7 ps trace fails the voltage criterion and the 13.8 ps trace passes during the observed window.*

![ViVA hold sweep showing Modified TSPC DFF output trajectories for falling-data hold offsets from −9.0 ps to −8.0 ps.](../figures/sequential-circuits/modified-tspc-hold-sweep.png)

*Falling-data hold sweep. The −8.0 ps sample passes. The 6.1 ps worst measured hold requirement comes from the rising-data sweep.*

## Clock-frequency characterization

The independent-data open-loop sweep passed at 25 GHz in the observed window. The first high capture missed 0.9 V at 28–30 GHz. To study steady-state toggling, the closed-loop testbench fed `QB` into D and retained the 1 fF load on Q. Q should toggle once per clock cycle, so its period is twice the clock period.

| Closed-loop clock | Approximate Q minimum | Amplitude result |
| --- | ---: | --- |
| 31 GHz | 0.005 V | Pass |
| 32 GHz | 0.06 V | Pass |
| 33 GHz | 0.32 V | Fail |

![Observed Q samples after rising clocks in the master–slave DFF and measured minimum-Q estimates from the TSPC frequency sweep.](../figures/sequential-storage-characterization.png)

At 32 GHz the output reaches a valid low after the next rising clock edge. The 32 GHz result is the highest sampled point that meets the amplitude criterion with QB feedback and a 1 GHz sweep step. For two DFFs connected via Q, the schematic-level estimate is about 25.89 GHz from `1 / (24.83 ps + 13.8 ps)`, excluding interconnect and clock skew.
