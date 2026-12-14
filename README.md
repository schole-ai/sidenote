# ✎ Sidenote

**AI should teach you how to use AI better.**

Sidenote is a lightweight [Claude skill](skills/sidenote/SKILL.md) that helps you improve how you work with AI agents—while you do your actual work. It occasionally adds a short, specific observation to a normal response, without interrupting the task.

Built by [Scholé](https://schole.ai). No dependencies, configuration, or network calls.

## Install

**Claude Code**

```bash
git clone https://github.com/schole-ai/sidenote.git
mkdir -p ~/.claude/skills
cp -r sidenote/skills/sidenote ~/.claude/skills/
```

For a single project, copy `skills/sidenote` into `.claude/skills/` instead.

**Claude.ai / Claude Desktop**

Add [`skills/sidenote/SKILL.md`](skills/sidenote/SKILL.md) as a custom skill where supported.

## How it works

Work with Claude as usual. About once every five substantive turns, when there is something useful to learn, Sidenote may add a brief note **after** the answer:

> ✎ **Sidenote:** “A deck” describes the format, not the goal. “Twelve slides to help a CLO decide whether to book a pilot” gives me a reason to cut or keep each slide.

Sidenote helps you learn to:

- **Set the goal:** Explain what success looks like and for whom.
- **Share context:** Provide the files, constraints, and decisions the agent cannot see.
- **Define autonomy:** Clarify what the agent can decide and when it should stop.
- **Review critically:** Check generated claims and assumptions before shipping.
- **Iterate precisely:** Point out what is wrong and preserve what already works.

Notes are grounded in the work you just did—not generic prompting advice. When you end a substantial session, Sidenote can also give a short recap of what worked and one improvement to try.

## Designed to stay out of the way

- **Your task comes first.** Sidenote does not change the requested work.
- **Quiet by default.** No notes for quick lookups, casual conversation, sensitive moments, or when the answer already makes the point.
- **No nagging.** Notes are occasional, short, and avoid repeating the same advice.
- **You are in control.** Say `no sidenotes` or `just do it` to turn off coaching for the session.
- **Chat only.** Notes do not appear in generated files, documents, or messages sent on your behalf.

For the full behavior and examples, see [the skill definition](skills/sidenote/SKILL.md).

## Contributing

Suggestions and pull requests are welcome, especially examples where coaching was unhelpful, intrusive, or missing when it could have helped. See [`skills/sidenote/SKILL.md`](skills/sidenote/SKILL.md).

## License

[MIT](LICENSE).
