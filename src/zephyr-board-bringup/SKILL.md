---
name: zephyr-board-bringup
description: >-
  Guides Zephyr RTOS board bring-up end-to-end: collects vendor board docs into
  a reference folder, identifies the board CPU/SoC with evidence, matches the
  closest Zephyr-supported SoC, and when none is similar creates that SoC or
  CPU in Zephyr from the reference documents. Then creates HWMv2
  boards/<vendor>/<board> support, builds a minimal sample, and writes a
  runnable howto.md. Use when doing Zephyr board bring-up, custom board
  porting, new board support, or when a vendor board is not yet in Zephyr.
disable-model-invocation: true
---

# Zephyr Board Bringup

Guide an agent through bringing up a custom or vendor development board on
Zephyr RTOS.

Supporting files (load on demand):
- Deep checklists, path rules, and SoC similarity rubric: [references/reference.md](references/reference.md)
- Example walkthroughs (happy path and create-SoC path): [examples/examples.md](examples/examples.md)
- Artifact templates:
  - [resources/templates/inventory.md](resources/templates/inventory.md)
  - [resources/templates/match-report.md](resources/templates/match-report.md)
  - [resources/templates/howto.md](resources/templates/howto.md)

## Inputs (BoardRequest)

Collect before starting. Ask the user for anything missing that a later phase
needs.

| Field | Required | Notes |
|-------|----------|-------|
| `board_name` | **Yes** | User-facing product name |
| `vendor_hint` | No | Helps disambiguation and `vendor/` directory |
| `doc_urls` | No | Preferred when the user already has official links |
| `local_paths` | No | Local docs/SDK/BSP copies |
| `zephyr_workspace` | Before Phase C | West/Zephyr tree; **ask if unknown — never invent** |
| `board_target_hint` | No | Known Zephyr board target string if any |
| `reference_root` | No | Default: `<workspace>/reference/<normalized_board>/` |

**Disambiguation**: If the board name matches multiple products or hardware
revisions, stop and ask the user which exact board/revision before downloading
or creating files.

## Global safety rules

- Confirm before overwriting an existing reference folder or board support path.
- Confirm before flash, mass-erase, or other destructive hardware operations
  (default: **skip flash**).
- **Never invent** pinmux, clocks, memory map, flash layout, ISA, exception
  model, or interrupt map. Ask the user or record a TODO.
- Cite evidence from reference docs for CPU identity and hardware claims.
- Never author or modify skills under `~/.cursor/skills-cursor/` or
  `~/.gemini/antigravity-cli/builtin/skills/`.
- Normalize `vendor` / `board` directory names to filesystem-safe forms and
  confirm with the user (see [references/reference.md](references/reference.md)).
- If the host sandbox blocks downloads or access outside the workspace, ask
  the user to approve that access or supply local copies. Do not guess paths.

## Workflow states

```text
init → collecting_references → references_ready → identifying_cpu
  → matching_zephyr_soc → [creating_soc_or_cpu]
  → creating_board_support → building_sample → writing_howto → complete END
```

`creating_soc_or_cpu` runs only when the match outcome is `none`.
Any phase may enter `blocked_awaiting_user`. Resume only after the user answers.
Do **not** start a later phase until the prior gate passes.
Track phase progress with a live checklist when running multi-phase bring-up.

---

## Phase A — Collect references

**Goal**: Populate a reference folder and inventory for the board.

1. Resolve `reference_root` (default `reference/<normalized_board>/` under the
   current workspace). Follow the path rules in
   [references/reference.md](references/reference.md).
2. If the folder already exists with content, ask: **refresh / reuse / abort**.
   Never silently overwrite. Set inventory status to `reuse` if reusing.
3. Prefer user-supplied `doc_urls` and `local_paths`. Copy local files or
   download confirmed URLs into the reference folder.
4. If the user did not supply sources, search for **official** vendor/dev-kit
   documentation and SDK/BSP packages. Present candidates and download **only
   after user confirmation**.
5. If materials are behind login, paywall, anti-bot gates, or local-only
   installers, stop and ask the user for accessible files or paths. Do not loop.
6. On mid-download failure or sandbox network restrictions, leave a **partial**
   inventory with recovery notes and ask the user how to proceed. Do **not**
   advance to Phase B on incomplete critical docs.
7. Write `inventory.md` inside the reference folder using
   [resources/templates/inventory.md](resources/templates/inventory.md).

### Phase A gate

- **Pass**: `inventory.md` exists in `reference_root` with status `complete` or `reuse`.
- **Fail**: status `partial`/`empty` — list missing items, ask for sources, stay blocked.

---

## Phase B — Identify CPU

**Goal**: Determine CPU/SoC identity from the reference bundle with evidence.

1. Read datasheets, manuals, SDK readmes, schematics, and board docs in the
   reference folder.
2. Record `soc_name`, optional architecture, and **≥1 evidence citation**
   (document path + short excerpt).
3. Set confidence `high` | `medium` | `low`. If confidence is not `high`, or
   documents conflict, mark `needs_user_confirm` and **block until the user
   confirms** or supplies the SoC identity.
4. Retain the evidenced identity for Phase C.

### Phase B gate

- **Pass**: confirmed `CpuIdentity` with at least one citation.
- **Fail**: ambiguous with no user confirmation — do not match yet.

---

## Phase C — Match Zephyr SoC

**Goal**: Find the closest already-supported SoC in the user's Zephyr tree.
If none is similar, create it in the next phase.

1. Require a valid `zephyr_workspace`. If missing or invalid, ask for the path;
   do not invent one.
2. Read [references/reference.md](references/reference.md) and apply the SoC
   similarity rubric: exact SoC → series/family → architecture-only only with
   explicit user acceptance.
3. Search Zephyr `soc/`, board `board.yml` `socs:` lists, and existing boards
   using candidate SoCs (to reuse as structural patterns).
4. Write the match report using
   [resources/templates/match-report.md](resources/templates/match-report.md)
   (suggested path: `reference/<normalized_board>/match-report.md`).

### Outcomes

| Outcome | Action |
|---------|--------|
| `exact` or `similar` | Continue to Phase D. For `similar`, list residual risks and recommend user acknowledgement. |
| `none` | Continue to Phase C2. Create the SoC or CPU from the reference documents. |

### Phase C gate

- **Pass**: `match-report.md` written; outcome `exact` or `similar` (with user
  acknowledgement if `similar` requires it). Skip Phase C2.
- Outcome `none`: enter Phase C2.

---

## Phase C2 — Create SoC or CPU

**Goal**: Add the board's MCU/SoC to the user's Zephyr tree from the reference
documents. If that CPU's ISA is not in the tree, add the architecture first,
then the SoC.

1. Follow **Create SoC or CPU from references** in
   [references/reference.md](references/reference.md).
2. Update the match report: action `created` or `blocked`, with paths and
   citations.

### Phase C2 gate

- **Pass**: the new SoC is in the tree (and the architecture too, if it was
  missing), the memory map is cited, and the match report action is `created`.
- **Blocked**: a required fact has no citation and the user has not supplied
  it. Stay blocked. Do not start Phase D.

---

## Phase D — Create board support

**Goal**: Create an HWMv2 board package at `boards/<vendor>/<board>/`.

1. Confirm normalized `vendor` and `board` directory names with the user.
2. Target path: `<zephyr_workspace>/boards/<vendor>/<board>/` (or the user's
   `BOARD_ROOT` equivalent). If the path already exists, require explicit
   overwrite confirmation or abort.
3. Copy structural patterns as described in the HWMv2 checklist in
   [references/reference.md](references/reference.md).
4. Create mandatory files (see the HWMv2 checklist in
   [references/reference.md](references/reference.md)):
   - `board.yml`
   - board DTS (`<board>*.dts`, pinctrl `.dtsi` as needed)
   - `Kconfig.<board>`
   - Plus defconfig / `board.cmake` / `<board>.yaml` as required by the pattern board
5. Map **only evidenced** hardware (or explicit user-supplied values). For
   missing pins, clocks, flash layout, or console UART, ask the user or record
   explicit TODOs. **Never invent.**
6. Verify the required files exist on disk and list all open TODOs / known gaps
   before leaving the phase.

### Phase D gate

- **Pass**: `board.yml`, ≥1 board `.dts`, and `Kconfig.<board>` exist; no
  fabricated hardware values; open TODOs listed.
- **Fail**: incomplete structure or fabricated values — fix or ask before continuing.

---

## Phase E — Sample build and howto

**Goal**: Verify the board target builds (when toolchain/workspace allows) and
leave runnable documentation.

1. Prefer Zephyr `samples/hello_world`. Use a blinky sample only if LED nodes
   are evidenced in the board DTS and reference docs.
2. Resolve the full `board_target` string (`board[@revision][/soc[/cpu][/variant]]`).
3. Run `west build -b <board_target> <sample>` in the Zephyr workspace and
   inspect the exit status and build output.
4. Record `build_status`: `success` | `failed` | `skipped` along with a concise
   summary of the result or failure diagnostics.
5. **Flash**: default **skip**. Attempt `west flash` only after explicit user
   confirmation. Never mass-erase without confirmation.
6. Always write `howto.md` from
   [resources/templates/howto.md](resources/templates/howto.md) (suggested path:
   beside the sample workdir or `reference/<normalized_board>/howto.md`). On
   build failure, still write `howto.md` documenting gaps and manual fixes.

### Phase E gate

- **Pass**: `build_status` recorded and `howto.md` written (flash optional).

---

## Done

The session is complete when Phases A–E are finished (flash may be skipped).
Phase C2 is part of that path when the match outcome was `none`.

If Phase C2 is blocked on a missing fact, the session is not complete. Report
the missing citations and wait.

Summarize all created artifacts (with file links) and any open TODOs for the user.
