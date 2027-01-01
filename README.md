# Engineering Compass

One [skill](engineering-compass/SKILL.md), two modes. **Exploratory** gives a brief heads-up when a detour could distort the experiment, then keeps going. **Professional** challenges scope changes and asks what another round would buy. Switch mid-conversation by saying “Switch to Professional.” Name the mode again in a fresh session.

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
