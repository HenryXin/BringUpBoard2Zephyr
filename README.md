# BringUpBoard2Zephyr

Agent skills for [Cursor](https://cursor.com) and [Google Antigravity CLI (`agy`)](https://antigravity.google/) to help add new board support for [Zephyr RTOS](https://zephyrproject.org/).

## Available skills

- **Cursor**: [`src/zephyr-board-bringup/`](src/zephyr-board-bringup/SKILL.md) — generated with cursor-agent.
- **Google Antigravity CLI (`agy`)**: [`src/zephyr-board-bringup-agy/`](src/zephyr-board-bringup-agy/SKILL.md) — Antigravity CLI skill with progressive disclosure and standard `references/`, `examples/`, and `resources/` structure.

See [`doc/howto.md`](doc/howto.md) for installation and setup instructions ([Cursor setup](doc/howto.md#cursor-agent-skill-zephyr-board-bringup) | [Antigravity CLI setup](doc/howto.md#google-antigravity-cli-agy-skill-zephyr-board-bringup-agy)).

## Goal

Make bringing up Zephyr on different boards as approachable as ESP32 is for electronics hobbyists and makers—lower the bar so more boards can run Zephyr without deep RTOS expertise.

## Share your success

If you get a board working with Zephyr using these skills, please share your story. When a board is confirmed working, add it to [`boards/list.md`](boards/list.md) so others can find it.

## Upstream submissions

If you want to contribute board support to the Zephyr project, follow the [Zephyr community contribution guidelines](https://docs.zephyrproject.org/latest/contribute/index.html).

Before you submit:

- Understand the code and what it implies for the tree and maintainers
- Verify that the board actually works
- Submit only board support you intend to use

New board code has a real maintenance cost. Prefer contributions you will stand behind.