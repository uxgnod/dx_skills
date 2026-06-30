# dx_skills

Personal Agent Skills maintained by Dongxu.

This repository is a small, public catalog of reusable skills for Codex and
other tools that support the Agent Skills format. Each skill is kept in its own
folder under `skills/` so package managers and indexers can discover individual
`SKILL.md` files.

## Skills

| Skill | Purpose |
|---|---|
| `hermes-tweet` | Hermes Agent X/Twitter exploration, reading, summarization, and gated action drafting through Hermes Tweet. |
| `niz-atom68-keyboard` | NIZ Atom68 / NiZ 68EC(S) Ble keyboard setup, pairing, reset, Fn shortcuts, and settings troubleshooting. |

## Install

Install the NIZ Atom68 keyboard skill globally for Codex with the Skills CLI:

```bash
npx skills add uxgnod/dx_skills --skill niz-atom68-keyboard -g -a codex
```

Install Hermes Tweet:

```bash
npx skills add uxgnod/dx_skills --skill hermes-tweet -g -a codex
```

List available skills in this repository:

```bash
npx skills add uxgnod/dx_skills --list
```

Install with Codex's `$skill-installer`:

```text
$skill-installer install https://github.com/uxgnod/dx_skills/tree/main/skills/niz-atom68-keyboard
```

After installation, restart Codex so it can load the new skill.

## Usage Examples

Ask your agent questions like:

```text
How do I reset my NIZ Atom68 keyboard?
```

```text
Help me configure my NiZ 68EC(S) Ble keyboard for macOS.
```

```text
How do I pair my NIZ Atom68 with a new Bluetooth device?
```

The skill is intentionally narrow. It should only activate for NIZ Atom68 /
NiZ 68EC(S) Ble keyboard configuration, pairing, reset, Fn shortcuts, and
settings troubleshooting.

## Repository Layout

```text
skills/
  hermes-tweet/
    SKILL.md
    LICENSE.txt
  niz-atom68-keyboard/
    SKILL.md
    LICENSE.txt
    agents/
      openai.yaml
    references/
      manual.md
```

## Indexing Notes

`skills.sh` discovers and ranks skills through anonymous telemetry from the
`skills` CLI. Installing this repository with `npx skills add` makes it visible
to that ecosystem over time.

`agentskill.sh` can scan GitHub repositories for `SKILL.md` files. To submit
this catalog, use:

```text
https://github.com/uxgnod/dx_skills
```

## Maintenance

- Keep one installable skill per `skills/<skill-name>/` directory.
- Keep each `SKILL.md` concise and move detailed reference material to
  `references/`.
- Keep the skill directory name and frontmatter `name` identical.
- Keep descriptions specific enough to avoid unrelated activation.
- Add a `LICENSE.txt` inside each skill so single-skill installs preserve the
  license.

## 中文说明

这是我维护的个人 Agent Skills 仓库。当前包含一个 NIZ Atom68 键盘设置
skill，方便在 Codex 中查询蓝牙配对、Mac 键位、恢复出厂、Fn 快捷键等操作。

## License

MIT. See [LICENSE](LICENSE).
