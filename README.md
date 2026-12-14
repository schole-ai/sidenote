# ✎ Sidenote

**AI should teach you how to use AI better.**

Sidenote is a lightweight agent skill that helps you discover useful AI features while you work. It identifies your platform and occasionally suggests a capability that could save you time or improve your workflow.

Built by [Scholé](https://schole.ai).

## Install

**Claude Code**

```bash
git clone https://github.com/schole-ai/sidenote.git
mkdir -p ~/.claude/skills
cp -r sidenote/skills/sidenote ~/.claude/skills/
```

For project-only installation, copy `skills/sidenote` into `.claude/skills/`.

**Other platforms**

Use [SKILL.md](skills/sidenote/SKILL.md) as a custom skill or instruction file where supported. Installation and available features vary by platform.

## How it works

Work with your AI as usual. When a relevant feature could make your workflow easier, Sidenote adds a short note after the answer, formatted as **sidenote:** followed by the suggestion. When a substantial task is complete, a compact **schole learning recap** highlights useful capabilities discovered or used, even if the conversation continues.

| You're doing… | Sidenote might suggest… |
| --- | --- |
| Uploading the same documents repeatedly | Connect Google Drive to access the files directly. |
| Requesting the same research every week | Schedule it as a recurring task. |
| Repeating a coding workflow | Save it as a reusable skill. |
| Re-explaining project background | Keep reference files and instructions in a project. |

Suggestions depend on your actual platform and available features.

For example:

> **sidenote:** I'm doing accounting by looking at a photograph. Upload the spreadsheet itself and I can calculate from the actual cells.

### When a task is complete

---

**schole learning recap** · 02 unlocked

- **↳ Projects** — Keep the files and the lore in one place.
- **↳ Tasks** — Give Monday's research its own alarm clock.

*Next unlock:* Turn the repeatable workflow into a skill.

---

## Design

- **Platform-aware.** Recommendations reflect the host, available tools, and current product capabilities.
- **Relevant.** Discover features through real work, not generic prompting tips.
- **Quiet.** Roughly one short note every five working turns, only when useful.
- **Entertaining.** Discover advanced workflows through short, natural suggestions; no forced jokes.
- **Actionable.** A concrete feature and how it helps, with a verified link or command when useful.
- **Optional.** Say `no sidenotes` to disable notes for the session.

No additional software dependencies. The skill may consult current official documentation using the host's available tools.

## Contributing

The entire skill lives in [`skills/sidenote/SKILL.md`](skills/sidenote/SKILL.md). Contributions with useful feature-discovery examples are welcome.

## License

[MIT](LICENSE).
