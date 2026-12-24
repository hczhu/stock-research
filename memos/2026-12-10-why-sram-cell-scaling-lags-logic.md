tags:: [[$TSM]], [[$IBM]], [[semiconductor]], [[foundry]], [[SRAM]], [[SemiAnalysis]]
file-created-at:: 2026-12-10
file-updated-at:: 2026-12-10

- ## Why SRAM scaling lags logic
	- **Source**: Afzal Ahmad et al., [SemiAnalysis, VLSI 2026 Roundup](https://newsletter.semianalysis.com/p/vlsi2026), December 10, 2026, SRAM section. The supplied excerpt discusses IBM’s cell-height comparison.
	- **Thesis**: From N5 to N2, logic cell height fell ~38% while SRAM bitcell height rose ~5%. A six-transistor (6T) SRAM cell uses the same pair of transistors to read and write. They must be strong enough to overwrite a bit and weak enough to leave it undisturbed during a read.
	- For a cache-heavy processor, applying the foundry’s logic shrink to the whole die overstates the area savings if SRAM density improves more slowly. The relevant cache metric is usable bits per mm² at the required speed and voltage.

- ## Where the two diverged
	- | Process generation | Logic cell height | SRAM bitcell height | SRAM / logic height |
	  |---|---:|---:|---:|
	  | N7 | 240 nm | 240 nm | 1.00× |
	  | N5 | ~210 nm | ~210 nm | 1.00× |
	  | 3 nm chart estimate | ~149 nm | ~215 nm | 1.44× |
	  | N2 | 130 nm | ~220 nm | 1.69× |
	- SemiAnalysis says the chart broadly tracks TSMC’s nodes but flags the 3 nm point as inconsistent with N3E. The ratios use the chart’s rounded dimensions. Height is one dimension of the layout. Cell area also depends on width, and a complete SRAM block includes peripheral circuits.
	- Tighter metal pitches let designers fit wiring tracks into less space. At 3 nm, using fewer fins per transistor also shortened logic cells. At N2, gate-all-around nanosheets and tighter wiring enabled another reduction.

- ## One access transistor must pass two opposing tests
	- Four transistors form two cross-coupled inverters that hold a bit. Two access transistors connect the storage nodes to a pair of data wires called bitlines when the wordline selects the cell.
	- | Operation | What must happen on one side of the cell | Failure mode |
	  |---|---|---|
	  | Write a 0 over a 1 | The access transistor must pull the high node low against the pull-up transistor until the latch flips. | A weak access transistor leaves the old value intact. |
	  | Read a stored 0 | The pull-down transistor must hold the low node below the switching threshold while the access transistor connects it to a precharged bitline. | An overly strong access transistor can lift the node voltage enough to flip the bit. |
	- Adding a fin to strengthen a device takes space. Removing a fin changes its drive current in a discrete step, which can upset the balance between the three devices. Lower supply voltage leaves less room for voltage disturbances. Device-to-device variation changes the relative strengths, so a design that works for a typical cell can still fail in the weakest cells of a large array. [6T SRAM sizing and process variation](https://mpedram.com/Papers/7nm-SRAM-cell-ProcessVar-aspdac15.pdf)

- ## How much density reaches the chip?
	- SemiAnalysis reports **35.5 Mbit/mm² for N3E** and **37.4–38.1 Mbit/mm² for N2** across measured SRAM blocks, a gain of roughly **5–7%**. These are separate macro designs. Circuit and layout improvements can increase density even with flat bitcell height.
	- | Approach | How it helps | Cost or evidence |
	  |---|---|---|
	  | Write assist and read tracking | Briefly drive a write bitline below ground. End a read once the sense amplifier can distinguish the bit. | Extra circuitry can consume area and energy and complicate timing. TSMC varies the assist and timing by row to avoid wasting power on nearby cells. |
	  | Larger custom bitcells | Give designers more freedom to size devices for speed or low-voltage operation. | Fewer raw bits fit in the same area. |
	  | IBM staggered NanoStack | Offset vertically stacked transistor channels to make room for the shared gate connection. | IBM projects over 40% less cell height versus unstacked designs. It demonstrated the gate connection in silicon and simulated bitcell performance. |
	- TSMC measured **2.28 pJ per access** on its 539-kbit N2 dual-rail design at 0.40 V for the periphery and 0.65 V for the cells at 85 °C. The [VLSI 2026 program, papers C29.1 and TFS2.5](https://archive.vlsisymposium.org/26web/wp-content/uploads/2026/05/VLSI26_Program_Finalv2.pdf) details the TSMC and IBM results.
	- Related research on [SRAM density and AI accelerator memory architectures](2026-07-03-sram-renewed-life-ai-memory-architecture.md).
