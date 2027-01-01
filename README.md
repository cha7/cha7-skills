# Engineering Compass

One [skill](engineering-compass/SKILL.md), two modes. **Exploratory** gives a brief heads-up when a detour could distort the experiment, then keeps going. **Professional** challenges scope changes and asks what another round would buy. Switch mid-conversation by saying “Switch to Professional.” Without a saved default, name the mode again in a fresh session or let the skill infer it from the task.

## Codex

From the root of this repository on Linux, WSL or macOS, link the skill for your user. If the destination already exists, inspect it first.

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/engineering-compass" "$HOME/.agents/skills/engineering-compass"
```

For one repository instead, copy the folder to `.agents/skills/engineering-compass/` at its root. Choose one location to avoid duplicate entries. Open a fresh Codex session, type `$` to select the skill, or try:

```text
$engineering-compass Exploratory — Try the prototype. Flag anything that would invalidate the comparison, but keep going.
$engineering-compass Professional — Review this release plan. What should we cut, and what evidence would change your mind?
```

[Codex skills](https://developers.openai.com/codex/skills/) · [Codex instructions](https://developers.openai.com/codex/guides/agents-md/)

## Claude Code

From the root of this repository on Linux, WSL or macOS, link the skill once for your user. The link follows edits in this checkout. If the destination already exists, inspect it before replacing anything.

```sh
mkdir -p "$HOME/.claude/skills"
ln -s "$PWD/engineering-compass" "$HOME/.claude/skills/engineering-compass"
```

For one project instead, copy the engineering-compass folder into that project's .claude/skills/ directory. Start a fresh Claude Code session and try either command (use a slash, not the Codex dollar sign):

```text
/engineering-compass Exploratory — Try the prototype. Flag anything that would invalidate the comparison, but keep going.
```

```text
/engineering-compass Professional — Review this release plan. What should we cut, and what evidence would change your mind?
```

If the command is missing, check that Claude Code can read ~/.claude/skills/engineering-compass/SKILL.md in the environment where it runs.

## Claude Desktop or web chat

The Claude Code link does not install the skill in chat. From the repository root, package just the skill:

```sh
zip "$HOME/engineering-compass.zip" engineering-compass/SKILL.md
```

In Claude's Skills settings, choose **Upload a skill**, select the ZIP and enable it. If unavailable, check that code execution and file creation are enabled and your workspace allows custom skills. Upload a new copy after changing the skill.

Start a chat with: “Use Engineering Compass in Exploratory mode. Help me test this idea without turning it into a release plan.”

Without installing, attach the skill file to a chat and ask Claude to follow it in your chosen mode for that conversation.

[Claude Code skill documentation](https://code.claude.com/docs/en/skills) · [Claude chat skill documentation](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## Start with a default mode

Installing makes the skill available. To request it automatically for engineering work, add **one** of the instructions below to the appropriate location. Preserve existing instructions. These are preferences, not enforced settings.

| Tool | Personal default | Project default |
| --- | --- | --- |
| Codex | `~/.codex/AGENTS.md` (or under `$CODEX_HOME` if customized) | `AGENTS.md` at the repository root |
| Claude Code | `~/.claude/CLAUDE.md` | `CLAUDE.md` at the repository root |
| Claude Desktop / web chat | Profile preferences | Project instructions |

**Exploratory by default** — useful for personal experiments:

```text
For engineering work, load and follow the engineering-compass skill in Exploratory mode unless I specify another mode in this conversation or the project specifies a default. Keep going after a brief heads-up.
```

**Professional by default** — useful for a delivery project:

```text
For engineering work, load and follow the engineering-compass skill in Professional mode unless I specify another mode in this conversation. Challenge scope drift and unnecessary investment without adding approval steps.
```

For different defaults across projects, make the personal rule a fallback (“unless the project specifies a default”) and omit that clause from the project rule. Keep the conversation override in both. Only use shared project instructions if collaborators also have the skill.

**Check it:** Start a new session in the target project and ask “Review this engineering plan. Which skill and mode did you load, and which instruction selected it?” If the skill is missing, check installation in that environment. For a temporary switch, say “Use Exploratory for the rest of this conversation.” The next session returns to the saved default.

[Claude Code memory and instructions](https://code.claude.com/docs/en/memory)
