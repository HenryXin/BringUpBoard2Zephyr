# Examples: Zephyr Board Bringup

## Happy path

**User**: “Use the zephyr-board-bringup skill to bring up my Acme
ProtoBoard X1 on Zephyr. Docs: https://acme.example/protoboard-x1/docs
(confirmed). Zephyr is at `~/zephyrproject`.”

**Agent**:

1. **Phase A** — Creates `reference/protoboard-x1/`, downloads confirmed docs,
   writes `inventory.md` with status `complete`.
2. **Phase B** — From the datasheet: SoC `ACM32F405`, Cortex-M4, confidence
   `high`, cites datasheet excerpt.
3. **Phase C** — Finds Zephyr SoC `acm32f405` (exact) used by
   `boards/acme/acm32f405_dk`. Writes `match-report.md` outcome `exact`.
4. **Phase D** — Confirms vendor `acme`, board `protoboard_x1`. Creates
   `~/zephyrproject/zephyr/boards/acme/protoboard_x1/` with `board.yml`, DTS,
   `Kconfig.protoboard_x1`. Console UART from schematic; LED pins TODO until
   user confirms.
5. **Phase E** — `west build -b protoboard_x1 samples/hello_world` → success.
   Flash skipped (no confirm). Writes `howto.md` with build/console steps.

**Artifacts**: reference inventory, match report, board package, howto.

## No similar SoC — create it from the references

**User**: “Use the zephyr-board-bringup skill to port ExoticChip Eval Kit.
Zephyr is at `~/zephyrproject`.” Local datasheet provided. It cites SoC
`EXC32F103`, Cortex-M3, flash `0x08000000` / 128 KiB, SRAM `0x20000000` /
20 KiB.

**Agent**:

1. **Phase A** — Copies the datasheet into `reference/exoticchip-eval-kit/`,
   inventory `complete`.
2. **Phase B** — SoC `EXC32F103`, Cortex-M3, confidence `high`, with a
   datasheet citation.
3. **Phase C** — No exact or series match. Other Cortex-M3 SoCs exist;
   architecture-only reuse is not accepted. Outcome `none`.
4. **Phase C2** — Confirms vendor prefix `exc` and directory
   `soc/exc/exc32f103/`. Copies the file layout of an in-tree Cortex-M3 SoC,
   fills flash and SRAM from the datasheet, and writes
   `dts/exc/exc32f103.dtsi`. Match report action `created`.
5. **Phase D** — Board package; structural pattern is a Cortex-M3 board with
   `socs:` set to `exc32f103`. Console UART only if the schematic shows it.
6. **Phase E** — `west build -b exoticchip_eval_kit samples/hello_world`.
   Flash skipped. Writes `howto.md`.

If the datasheet has no SRAM base or size, Phase C2 lists that gap and waits.
It does not guess the region and does not start Phase D.

**Artifacts**: inventory, match report, new SoC package, board package, howto.
