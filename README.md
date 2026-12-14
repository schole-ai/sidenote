<h1 align="center">✎ Sidenote</h1>

<p align="center">
  <em>A quiet, kind coach that helps people get better at working with AI agents — while they do real work.</em>
</p>

<p align="center">
  <a href="#install"><img alt="Claude Skill" src="https://img.shields.io/badge/Claude-Skill-d97757?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-black?style=flat-square"></a>
  <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-none-6b7280?style=flat-square">
  <br>
  <sub>by <a href="https://schole.ai">Scholé</a></sub>
</p>

---

## What it does

Sidenote changes nothing about the work. The task gets done exactly as it would without it.

Then, occasionally — roughly once every five working turns — Claude adds one short line at the end:

> ✎ **Sidenote:** "A deck" is a shape, not a goal. "Twelve slides to get a CLO to book a pilot" lets me cut instead of pad. I only know the audience you name.

That's it. One idea, from a peer, about the turn that just happened. No lists, no headings, no "pro tip", never more than three lines.

When you wrap up a session that had real work in it, you get a four-line recap: what worked, the one thing worth trying next.

## Why

The point is not better prompts.

It is a better picture of what an agent *is*: a brilliant new colleague with no memory of your context and no access to your tools, who does what you asked rather than what you meant. People who hold that picture give context, check the right things, and push back on their own.

Every note strengthens that picture. None of them teach a rule.

## Install

**Claude Code** — drop the skill into your skills directory:

```bash
git clone https://github.com/schole-ai/sidenote.git
cp -r sidenote/skills/sidenote ~/.claude/skills/
```

Per-project instead of global: copy it to `.claude/skills/` in the repo.

**Claude.ai / Claude Desktop** — upload `skills/sidenote/SKILL.md` as a custom skill.

No dependencies, no config, no network calls. It's one markdown file.

## When it stays quiet

Silence is the default, and it is load-bearing. Sidenote says nothing when:

| Situation | Why |
|---|---|
| You're upset, rushed, venting, or in a crisis | Help, don't coach |
| You said "no sidenotes" / "just do it" | Holds for the whole session, no reminders |
| Casual chat or a quick factual lookup | Nothing to coach |
| It left a note in the last three turns | One note per ~5 working turns, max |
| The answer already made the point | An echo is worse than silence |
| The shortfall was Claude's, not yours | Own it in the answer, no note |

It also never writes a note into a doc, deck, file, artifact or email draft — notes live in the chat reply only, never in anything sent on your behalf.

## What a note looks for

One gap per turn, the one that cost the most:

- **Goal** — what done looks like, who it's for, the hard limits
- **Context** — the file, the thread, the decision already made, what you already tried
- **Scope** — for agentic work: what to decide alone, what to show first, how big a bite
- **Check** — only when Claude generated the numbers, citations or terms about to be shipped
- **Push back** — say what's wrong, don't reword the same request
- **Build on it** — "keep the structure, redo section 2" beats starting over

A few real ones:

> *third rewording, still off* → "Three rewordings usually mean the phrasing isn't the bottleneck — naming what's off is. 'The table is missing Q3' fixes it in one turn."

> *"looks good, ship it", unread* → "Sixty seconds before anything ships: 'what did you assume, and where are you least sure?' That is where my mistakes live, and I will tell you if asked."

> *new chat: "continue the deck from before"* → "Each chat starts with amnesia. Stay in the thread, or paste the last version in. I remember nothing across chats unless you bring it."

> *tight coding brief, nothing to fix* → "Saying 'don't touch the public API, stop if the schema changes' is why this ran clean. Boundaries are what let me move fast safely."

## Design principles

1. **The task comes first, untouched.** Safety caveats live in the answer, where they always would. The note never carries safety.
2. **Ask or note, never both.** If the brief needed a question, Claude asks it and leaves no note. Nudging someone for a question you owed them is unfair.
3. **Calibrate to the person.** One-line requests have big gaps — mention the biggest. Tight briefs have subtle ones, and that's exactly why they're worth naming.
4. **Praise only when earned.** "What worked" gets named once, specifically, because people repeat what gets noticed. Never flattery, never "great prompt".
5. **No nagging.** Slip on the same move twice? Silence mid-session. It goes in the wrap-up, once, or nowhere.

## Contributing

The whole skill is [`skills/sidenote/SKILL.md`](skills/sidenote/SKILL.md). Open an issue or a PR if a note fires where it shouldn't, stays quiet where it should speak, or reads like a teacher instead of a peer — that calibration is the entire product.

## License

MIT — see [LICENSE](LICENSE).
