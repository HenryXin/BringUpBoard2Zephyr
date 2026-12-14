# Reference: Zephyr Board Bringup

Supporting detail for [SKILL.md](../SKILL.md). Load when executing SoC matching,
SoC or CPU creation, HWMv2 board-file creation, or path normalization.

## Evidence and no-fabrication rules

- Every CPU/SoC claim MUST cite ≥1 reference item (path + short excerpt).
- Hardware values (pinmux, clocks, memory map, flash layout, console UART,
  LEDs, buttons, ISA, exception model, interrupt map) MUST come from reference
  docs **or** explicit user input. Otherwise record a TODO and ask — never guess.
- Prefer official vendor documentation and the porting guides in the user's
  Zephyr tree over forum snippets or unverified mirrors.
- When copying a Zephyr board, SoC, or architecture, treat it as a
  **structural pattern** only; replace device-specific values with evidenced
  values or TODOs.

## Path normalization

- Default reference root: `<current_workspace>/reference/<normalized_board>/`.
- `normalized_board`: lowercase; replace spaces/underscores runs with `-`;
  keep `[a-z0-9-]`; collapse duplicate `-`; trim leading/trailing `-`.
- `vendor`: prefer Zephyr `dts/bindings/vendor-prefixes.txt` prefix when the
  vendor is listed; otherwise ask the user. Use `others` only if the vendor is
  unknown and the user agrees.
- Confirm final `vendor` / `board` directory names with the user before create.
- Never write or modify skills under `~/.cursor/skills-cursor/` or
  `~/.gemini/antigravity-cli/builtin/skills/`.

## SoC similarity rubric

Search the user’s Zephyr tree (`soc/`, `boards/**/board.yml` socs lists,
existing board directories) in this order:

1. **Exact** — Same SoC name/id as detected (best).
2. **Similar** — Same series/family and compatible core; document residual
   risks (package, pinmux, memory, peripherals). Recommend user ACK before
   Phase D.
3. **Architecture-only** — Same ISA/core class only. Treat as **not sufficient**
   unless the user **explicitly accepts** high residual risk; otherwise outcome
   is `none`.
4. **None** — No acceptable SoC to reuse. Continue to
   [Create SoC or CPU from references](#create-soc-or-cpu-from-references).

Record example boards that use the chosen SoC. The HWMv2 checklist says which
board to copy.

## Create SoC or CPU from references

Run only when the rubric outcome is `none`. Add the part to the user's Zephyr
tree from the reference bundle, then continue to Phase D. If this checklist
disagrees with the porting guide in that tree, the tree wins
(`doc/hardware/porting/soc_porting.rst`, and `doc/hardware/porting/arch.rst`
when the ISA is new). Published copies:
[SoC Porting Guide](https://docs.zephyrproject.org/latest/hardware/porting/soc_porting.html),
[Architecture Porting Guide](https://docs.zephyrproject.org/latest/hardware/porting/arch.html).

1. Confirm `vendor` and the SoC directory name before writing. If
   `soc/<vendor>/<soc>/` or the SoC `.dtsi` already exists, ask before
   overwriting. If the vendor is missing from
   `dts/bindings/vendor-prefixes.txt`, add a prefix and confirm the string.
   Reuse an existing SoC of the same name (`scripts/list_hardware.py --soc-root=. --socs`)
   instead of creating a second one.
2. Check whether the detected ISA already exists under `arch/`.
   - **ISA present** — create the SoC on that architecture. Copy the file
     layout of the closest same-architecture SoC; replace every hardware value.
   - **ISA absent** — create a minimal architecture port, then the SoC. Copy
     an existing `arch/<arch>/` tree only as structure. Implement the parts
     the Architecture Porting Guide marks required: early boot into C,
     interrupt and exception entry, thread context switch, the initial thread
     stack frame, the architecture utility functions the kernel links, and
     linker/toolchain hookup. Cite every opcode, saved register, vector, and
     ABI choice from the ISA manual or TRM in the reference folder. Idle and
     fault-diagnostics code may stay TODO.
     If the Zephyr SDK has no toolchain for the ISA, ask the user for one and
     record it.
3. These facts must be cited, or supplied by the user, before any SoC file is
   written:
   - Official SoC name
   - CPU core and architecture
   - At least one RAM region (base and size)
   - Flash or ROM base and size when the core executes in place from on-chip flash
   - Interrupt controller and IRQ count, when the architecture `.dtsi` does not
     already provide them
   - For a new ISA: ISA and ABI, register width, registers saved on a context
     switch, reset and early-boot requirements, exception and interrupt model

   If one is missing, list it, ask, and stay blocked. Do not start Phase D.
4. Write the SoC package. Match the pattern SoC's file set in this tree. The
   current SoC Porting Guide expects:

```text
soc/<vendor>/<soc>/
├── soc.yml
├── soc.h
├── CMakeLists.txt
├── Kconfig.soc          # SOC_<NAME> and the SOC default string; matches soc.yml
├── Kconfig              # select the architecture here, not from Kconfig.soc
└── Kconfig.defconfig    # datasheet defaults (NUM_IRQS and similar)
dts/<vendor>/<soc>.dtsi  # cpu, memory, interrupt controller; include the arch dtsi
```

   `Kconfig.soc` must not select symbols outside the SoC Kconfig tree.
   Point `CMakeLists.txt` at the linker script the pattern SoC uses, unless
   the datasheet's memory layout needs a different one; region base and size
   still come from the datasheet. Match `soc.yml` keys (`family`, `series`,
   `cpuclusters`) to the pattern SoC.
5. Leave peripherals beyond the CPU, memory, interrupt controller, and an
   evidenced console UART as TODOs.

## HWMv2 board file checklist

Target layout (Zephyr Hardware Model v2):

```text
boards/<vendor>/<board>/
├── board.yml                 # REQUIRED — name, vendor, socs, variants
├── <board>[_qualifiers].dts  # REQUIRED — board hardware description
├── <board>-pinctrl.dtsi      # as needed
├── Kconfig.<board>           # REQUIRED — SoC/board Kconfig select
├── Kconfig.defconfig         # as needed
├── <board>_defconfig         # as needed
├── board.cmake               # runner / flash hooks as needed
└── <board>.yaml              # Twister metadata as needed
```

Mandatory before leaving Phase D:

| File | Required |
|------|----------|
| `board.yml` | Yes |
| ≥1 board `.dts` | Yes |
| `Kconfig.<board>` | Yes |

Copy structure from an existing board that uses the matched SoC. If this
session created the SoC, copy a same-architecture board instead and set
`socs:` to the new SoC name. Replace board-specific content using evidence.
See Zephyr *Board Porting Guide*
(`docs.zephyrproject.org` → Hardware → Board Porting Guide) for `board.yml`
schema and board target naming (`board[@revision][/soc[/cpu][/variant]]`).

## Phase artifact locations (suggested)

| Artifact | Suggested path |
|----------|----------------|
| Inventory | `reference/<board>/inventory.md` |
| Match report | `reference/<board>/match-report.md` |
| Howto | `reference/<board>/howto.md` or beside the sample build dir |
| Board package | `<zephyr_workspace>/boards/<vendor>/<board>/` |
| Created SoC | `<zephyr_workspace>/soc/<vendor>/<soc>/` and `dts/<vendor>/<soc>.dtsi` |
| Created CPU arch | `<zephyr_workspace>/arch/<arch>/` (only when that ISA is absent) |
