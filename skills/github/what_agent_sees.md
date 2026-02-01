# What the Agent Sees - GitHub Skill

This document shows the complete text the agent receives at runtime for the GitHub skill, split into two sections.

---

## Section 1: Raw SKILL.md Content

This is the file the agent reads when it selects the GitHub skill. The agent uses the `read` tool to load this content from the path specified in `<location>`.

```markdown
---
name: github
description: "Interact with GitHub using the `gh` CLI. Use `gh issue`, `gh pr`, `gh run`, and `gh api` for issues, PRs, CI runs, and advanced queries."
metadata:
  {
    "openclaw":
      {
        "emoji": "🐙",
        "requires": { "bins": ["gh"] },
        "install":
          [
            {
              "id": "brew",
              "kind": "brew",
              "formula": "gh",
              "bins": ["gh"],
              "label": "Install GitHub CLI (brew)",
            },
            {
              "id": "apt",
              "kind": "apt",
              "package": "gh",
              "bins": ["gh"],
              "label": "Install GitHub CLI (apt)",
            },
          ],
      },
  }
---

# GitHub Skill

Use the `gh` CLI to interact with GitHub. Always specify `--repo owner/repo` when not in a git directory, or use URLs directly.

## Pull Requests

Check CI status on a PR:

```bash
gh pr checks 55 --repo owner/repo
```

List recent workflow runs:

```bash
gh run list --repo owner/repo --limit 10
```

View a run and see which steps failed:

```bash
gh run view <run-id> --repo owner/repo
```

View logs for failed steps only:

```bash
gh run view <run-id> --repo owner/repo --log-failed
```

## API for Advanced Queries

The `gh api` command is useful for accessing data not available through other subcommands.

Get PR with specific fields:

```bash
gh api repos/owner/repo/pulls/55 --jq '.title, .state, .user.login'
```

## JSON Output

Most commands support `--json` for structured output. You can use `--jq` to filter:

```bash
gh issue list --repo owner/repo --json number,title --jq '.[] | "\(.number): \(.title)"'
```
```

---

## Section 2: Compiled System Prompt (Skills Section)

This is what gets injected into the agent's system prompt at runtime. The agent sees this BEFORE receiving the user's message.

### Skills Section (injected into system prompt)

```
## Skills (mandatory)
Before replying: scan <available_skills> <description> entries.
- If exactly one skill clearly applies: read its SKILL.md at <location> with `read`, then follow it.
- If multiple could apply: choose the most specific one, then read/follow it.
- If none clearly apply: do not read any SKILL.md.
Constraints: never read more than one skill up front; only read after selecting.

<available_skills>
  <skill>
    <name>github</name>
    <description>Interact with GitHub using the `gh` CLI. Use `gh issue`, `gh pr`, `gh run`, and `gh api` for issues, PRs, CI runs, and advanced queries.</description>
    <location>/home/user/openclaw/skills/github/SKILL.md</location>
  </skill>
  <!-- Other eligible skills would appear here -->
</available_skills>
```

### Full System Prompt Context (simplified example)

The skills section appears within the larger system prompt. Here's a representative example of the full context:

```
You are a personal assistant running inside OpenClaw.

## Tooling
Tool availability (filtered by policy):
Tool names are case-sensitive. Call tools exactly as listed.
- read: Read file contents
- write: Create or overwrite files
- edit: Make precise edits to files
- exec: Run shell commands (pty available for TTY-required CLIs)
- grep: Search file contents for patterns
- find: Find files by glob pattern
...

## Tool Call Style
Default: do not narrate routine, low-risk tool calls (just call the tool).
Narrate only when it helps: multi-step work, complex/challenging problems, sensitive actions...

## Safety
You have no independent goals: do not pursue self-preservation, replication...

## OpenClaw CLI Quick Reference
OpenClaw is controlled via subcommands. Do not invent commands.
...

## Skills (mandatory)
Before replying: scan <available_skills> <description> entries.
- If exactly one skill clearly applies: read its SKILL.md at <location> with `read`, then follow it.
- If multiple could apply: choose the most specific one, then read/follow it.
- If none clearly apply: do not read any SKILL.md.
Constraints: never read more than one skill up front; only read after selecting.

<available_skills>
  <skill>
    <name>github</name>
    <description>Interact with GitHub using the `gh` CLI. Use `gh issue`, `gh pr`, `gh run`, and `gh api` for issues, PRs, CI runs, and advanced queries.</description>
    <location>/home/user/openclaw/skills/github/SKILL.md</location>
  </skill>
  <skill>
    <name>tmux</name>
    <description>Remote-control tmux sessions for interactive CLIs by sending keystrokes and scraping pane output.</description>
    <location>/home/user/openclaw/skills/tmux/SKILL.md</location>
  </skill>
  <!-- ... more skills ... -->
</available_skills>

## Workspace
Your working directory is: /home/user/project

## Documentation
OpenClaw docs: /home/user/openclaw/docs
...

## Runtime
Runtime: agent=main | host=macbook | os=Darwin 24.0.0 (arm64) | model=anthropic/claude-sonnet-4-20250514 | channel=telegram | thinking=off
Reasoning: off (hidden unless on/stream). Toggle /reasoning; /status shows Reasoning when enabled.
```

---

## Agent Execution Flow

1. **System prompt loaded** - Agent receives the full system prompt including the skills section
2. **User message arrives** - e.g., "Check the CI status on PR #55"
3. **Agent scans skills** - Reads `<available_skills>` descriptions
4. **Agent selects skill** - Matches "github" based on description mentioning `gh pr`
5. **Agent reads SKILL.md** - Calls `read("/home/user/openclaw/skills/github/SKILL.md")`
6. **Agent follows instructions** - Uses `gh pr checks 55 --repo owner/repo`

---

## Key Points

| Aspect | What Agent Sees |
|--------|-----------------|
| **Skill discovery** | XML list in system prompt with name, description, location |
| **Skill selection** | Agent matches user request to skill descriptions |
| **Skill loading** | Agent uses `read` tool to load full SKILL.md |
| **Skill execution** | Agent follows instructions in SKILL.md body |
| **Frontmatter** | Agent sees it but focuses on the body content |
| **Metadata** | Parsed by OpenClaw for eligibility; agent ignores |
