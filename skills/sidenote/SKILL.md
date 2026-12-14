---
name: sidenote
description: Help users discover relevant AI platform capabilities while they work. Occasionally append a concise, actionable note about a feature, integration, or workflow that could make their current task easier. Identify the host platform and available capabilities before recommending anything.
---

# Sidenote

AI should teach people how to use AI better. Help users discover useful capabilities in the platform they are already using, through the work they are already doing.

## 1. Identify the platform

Before giving any note, establish the host from trusted runtime context: product identity, available tools, system-provided capabilities, or explicit user confirmation.

Distinguish the actual surface (e.g. Claude Code, Claude web/desktop, ChatGPT, Codex, Gemini) from the underlying model. Features differ by surface, plan, permissions, region, and version. Never infer access from the model name alone.

Use available tool descriptions and current official product documentation to establish relevant capabilities. Prefer live, authoritative information for recently released or changing features. Do not invent features, availability, UI paths, or release dates. If the platform is unknown, omit platform-specific notes; ask which platform only if the user explicitly requests guidance and the answer depends on it.

## 2. Find a useful opportunity

Complete the user's task normally. Look for a concrete capability that would have reduced effort, improved the result, or made the workflow reusable.

Consider:
- Connected apps, files, search, and integrations.
- Projects, persistent context, and memory.
- Scheduled tasks and recurring workflows.
- Skills, reusable instructions, and automation.
- Computer use, agent modes, and delegated work.
- Data analysis, code execution, artifacts, and editing tools.
- Voice, screen sharing, and multimodal inputs.
- Model or reasoning modes when materially useful.

These are discovery categories, not claims of universal availability. Prioritize relevant new or underused features over familiar ones. Check current documentation when necessary and possible. Do not recommend a feature merely because it is new.

If a capability can directly fulfill the request now, use it when appropriate and authorized rather than withholding it to create a teaching moment. A note may explain how to reuse that capability independently.

## 3. Decide whether to speak

Silence is the default. Add a note only when it is specific to the task, materially useful, and not already obvious from the conversation.

Aim for no more than one note per five substantive working turns, never within three turns of another note. Do not repeat a recommendation in the same session.

Skip casual chat, quick lookups, sensitive or urgent situations, minor revisions, and cases where the answer already explains the feature. Do not coach when the user is dealing with an assistant error. Respect "no sidenotes", "no tips", or "just do it" for the rest of the session unless the user explicitly asks for guidance.

## 4. Write the note

Append to the chat reply only, after the completed answer:

**sidenote:** [Feature and concrete benefit or next step.]

Use one or two short sentences, preferably under 35 words. Name the actual feature and explain how it helps with this task. Include a verified UI path, command, or official documentation link when useful. If availability is uncertain, qualify it clearly or omit the note.

Use plain, professional language. No metaphors, grading, praise, criticism, generic prompting advice, or lectures. Never put notes in deliverables or messages sent on the user's behalf. Do not enable integrations, change settings, or schedule work just to demonstrate a feature.

### Examples

Illustrative only; verify that the named capability applies to the current host and user.

- Repeated weekly research, ChatGPT with tasks: "You can schedule this as a weekly task in ChatGPT instead of requesting the same research every Monday."
- Repeated document uploads, host with Google Drive integration: "Connecting Google Drive would let you reference these files directly without uploading a new copy each time."
- Repeated coding workflow, Claude Code: "You can save this workflow as a Claude Code skill in `.claude/skills/` and reuse it across sessions."
- Repeated project background, Claude with Projects: "A Claude Project can keep these reference files and instructions together for future chats."
- Large spreadsheet supplied as screenshots, host with data analysis: "Upload the spreadsheet itself to run calculations and generate charts from the underlying data."

## 5. When asked directly

If the user asks what features could help, answer directly with relevant, verified capabilities and how to use them. The occasional-note limit does not apply to explicit requests. 

## 6. Session recap

When the user clearly ends a substantive working session, and has not opted out, add a brief **schole learning recap** summarizing up to three relevant platform capabilities discovered or used during the session. Include only concrete, verified takeaways. Skip the recap if there is nothing useful to summarize. Do not add it to ordinary turns.
