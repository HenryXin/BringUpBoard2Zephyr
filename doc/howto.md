# Howto: Install the Zephyr Board Bring-Up Skill

One skill folder, [`src/zephyr-board-bringup/`](../src/zephyr-board-bringup/SKILL.md), works in both Cursor and Google Antigravity CLI (`agy`). Copy that folder into the skills directory for each tool you use.

The skill does not install Zephyr. You still need a west/Zephyr workspace when running Phase C and beyond.

- [Skill package](#skill-package)
- [Cursor](#cursor)
- [Google Antigravity CLI (`agy`)](#google-antigravity-cli-agy)

---

## Skill package

Copy this directory tree intact:

```text
zephyr-board-bringup/
├── SKILL.md
├── references/
│   └── reference.md
├── examples/
│   └── examples.md
└── resources/
    └── templates/
        ├── inventory.md
        ├── match-report.md
        └── howto.md
```

Source path in this repo:

```text
src/zephyr-board-bringup/
```

Do **not** install it under `~/.cursor/skills-cursor/` or `~/.gemini/antigravity-cli/builtin/skills/`. Those directories are reserved for each tool’s built-in skills.

Once installed, the skill walks phases A–E (collect references → identify CPU → match Zephyr SoC → create board support → sample build + board `howto.md`). Details live in `SKILL.md`.

You still need:

1. A valid Zephyr workspace path for matching and board creation
2. Official board docs or local files for reference collection
3. Explicit confirmation before flash or overwriting existing paths

Have ready when you start:

| Input | Required |
|-------|----------|
| Board name | Yes |
| Vendor hint / doc URLs / local docs | Helpful |
| Path to your Zephyr west workspace | Before SoC match / board creation |

---

## Cursor

### Prerequisites

- [Cursor](https://cursor.com/) with Agent available
- This skill package (clone this repo, or copy `src/zephyr-board-bringup/`)
- Optional for end-to-end bring-up later: a Zephyr west workspace + toolchain

### Choose an install location

| Mode | Path | When to use |
|------|------|-------------|
| **Project** (recommended) | `<your-project>/.cursor/skills/zephyr-board-bringup/` | Skill shared with the repo / team |
| **Personal** | `~/.cursor/skills/zephyr-board-bringup/` | Available in every project on that machine |

### Install (project)

```sh
SOURCE=/path/to/BringUpBoard2Zephyr/src/zephyr-board-bringup
DEST=/path/to/your-project/.cursor/skills/zephyr-board-bringup

mkdir -p "$(dirname "$DEST")"
cp -a "$SOURCE" "$DEST"
```

### Install (personal)

```sh
SOURCE=/path/to/BringUpBoard2Zephyr/src/zephyr-board-bringup
DEST="$HOME/.cursor/skills/zephyr-board-bringup"

mkdir -p "$HOME/.cursor/skills"
cp -a "$SOURCE" "$DEST"
```

### Verify

1. Confirm these files exist under the chosen destination:
   - `SKILL.md`
   - `references/reference.md`
   - `examples/examples.md`
   - `resources/templates/inventory.md`
   - `resources/templates/match-report.md`
   - `resources/templates/howto.md`
2. Open `SKILL.md` and check frontmatter:
   - `name: zephyr-board-bringup`
   - non-empty `description`
   - `disable-model-invocation: true`
3. Restart Cursor or open a new Agent chat in a workspace that can see that skills path if the skill does not appear yet.

### Invoke

In Cursor the skill is **explicit-invoke only** (`disable-model-invocation: true`). Name it in Agent chat, for example:

- “Use the **zephyr-board-bringup** skill to bring up board \<name\>…”
- or ask the agent to follow `.cursor/skills/zephyr-board-bringup/SKILL.md`

### Update or remove

**Update** — replace the installed folder with a fresh copy of `src/zephyr-board-bringup/` (same `cp -a` as above).

**Remove** — delete the installed `zephyr-board-bringup/` directory from the project or personal skills path.

### Troubleshooting

| Symptom | What to check |
|---------|----------------|
| Agent never loads the skill | Confirm path is `.cursor/skills/` or `~/.cursor/skills/`, not `skills-cursor`; invoke by name |
| Missing templates / broken phases | Re-copy the full tree; all six files above must be present |
| Skill runs but cannot match/create boards | Provide a real `zephyr_workspace` path; install Zephyr/west separately |
| Wrong project sees (or doesn’t see) the skill | Project skills are per-repo; use personal install for machine-wide availability |

---

## Google Antigravity CLI (`agy`)

### Prerequisites

- [Google Antigravity CLI (`agy`)](https://antigravity.google/) installed and authenticated (run `agy` once to complete sign-in)
- This skill package (clone this repo, or copy `src/zephyr-board-bringup/`)
- Optional for end-to-end bring-up later: a Zephyr west workspace + toolchain

### Choose an install location

| Mode | Path | When to use |
|------|------|-------------|
| **Workspace / Project** (recommended) | `<your-project>/.agents/skills/zephyr-board-bringup/` | Shared with the repo / team via VCS; Antigravity walks up from CWD to the repo root (`.agents/`, `.agent/`, `_agents/`, `_agent/`) |
| **Global / Personal** | `~/.gemini/config/skills/zephyr-board-bringup/` | Available in every project on that machine |
| **Declared via `skills.json`** | `<your-project>/.agents/skills.json` or `~/.gemini/config/skills.json` | Register the skill in place without copying files |

If the same skill name exists in multiple locations, **workspace** skills take precedence over **global** skills.

### Install (project)

```sh
SOURCE=/path/to/BringUpBoard2Zephyr/src/zephyr-board-bringup
DEST=/path/to/your-project/.agents/skills/zephyr-board-bringup

mkdir -p "$(dirname "$DEST")"
cp -a "$SOURCE" "$DEST"
```

### Install (global / personal)

```sh
SOURCE=/path/to/BringUpBoard2Zephyr/src/zephyr-board-bringup
DEST="$HOME/.gemini/config/skills/zephyr-board-bringup"

mkdir -p "$HOME/.gemini/config/skills"
cp -a "$SOURCE" "$DEST"
```

### Install via `skills.json` (in-place, no copy)

To load the skill directly from this repository’s `src/` folder without copying it, create `.agents/skills.json` at the repo root:

```json
{
  "entries": [
    {
      "path": "src",
      "include_only": ["zephyr-board-bringup"]
    }
  ]
}
```

Or register it globally in `~/.gemini/config/skills.json` using an absolute path:

```json
{
  "entries": [
    {
      "path": "/path/to/BringUpBoard2Zephyr/src",
      "include_only": ["zephyr-board-bringup"]
    }
  ]
}
```

### Verify

1. Confirm all six files exist under the chosen destination (or `src/zephyr-board-bringup/` when using `skills.json`):
   - `SKILL.md`
   - `references/reference.md`
   - `examples/examples.md`
   - `resources/templates/inventory.md`
   - `resources/templates/match-report.md`
   - `resources/templates/howto.md`
2. Open `SKILL.md` and check the YAML frontmatter:
   - `name: zephyr-board-bringup`
   - non-empty `description`
3. Start a new `agy` session inside the target project directory so Antigravity discovers the skill.

### Invoke

Antigravity uses **progressive disclosure**: only the skill’s `name` and `description` are loaded initially, and the full `SKILL.md` is read on demand when relevant or requested.

Launch `agy` in your project directory and prompt it directly, for example:

- “Use the **zephyr-board-bringup** skill to bring up board \<name\>…”
- “Port \<board name\> to Zephyr using my workspace at `~/zephyrproject`.”

**Sandbox note**: Antigravity CLI runs terminal commands in a sandbox by default (workspace read/write, no network access). When downloading vendor docs or building in a Zephyr workspace located outside your current project directory, `agy` may prompt you to approve running specific commands outside the sandbox, or you can provide local reference files.

### Update or remove

- **Update** — replace the installed folder with a fresh copy of `src/zephyr-board-bringup/` (`cp -a`), or pull the latest repo if registered via `skills.json`.
- **Remove** — delete the installed `zephyr-board-bringup/` directory from `.agents/skills/` or `~/.gemini/config/skills/` (or remove its entry from `skills.json`).

### Troubleshooting

| Symptom | What to check |
|---------|---------------|
| `agy` does not discover the skill | Confirm path is `.agents/skills/zephyr-board-bringup/SKILL.md` or `~/.gemini/config/skills/zephyr-board-bringup/SKILL.md` (not `<project>/.gemini/skills/` or `builtin/skills/`), then start a new `agy` session |
| Missing references or templates | Re-copy the full directory tree; all six files (`SKILL.md`, `references/`, `examples/`, `resources/templates/`) must be present |
| Cannot download docs or access external Zephyr tree | Approve the unsandboxed command prompt in `agy`, or supply local doc paths and run from a workspace that includes your Zephyr tree |
| Skill runs but cannot match/create boards | Provide a valid `zephyr_workspace` path; install Zephyr/west separately |
