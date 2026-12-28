# Mutual Understanding

A cross-platform Agent Skills package for two-way understanding between users and agents. It installs as standalone skills in any Agent Skills agent, and as a plugin or package in Claude Code, Codex, Antigravity, and Pi.

It keeps two communication problems separate:

- **Understand Me** aligns the agent with the user's problem, scope, and requested outcome before consequential action.
- **Help Me Understand** explains an unclear agent response through plain language and concrete examples.

Both skills share one source of truth under `skills/` and can activate independently.

## Included skills

### Understand Me

Use `understand-me` when the agent should restate the user's problem and confirm material ambiguity before acting.

It distinguishes facts from assumptions, uses safe read-only checks before asking questions, and pauses only when unresolved ambiguity would change intent, scope, acceptance criteria, authority, cost, or risk.

Example:

> My understanding is that the theme changes successfully, but the selection is not retained after reopening the page. Would you like me to diagnose the cause only, or inspect and fix it?

### Help Me Understand

Use `help-me-understand` when an agent response is unclear, too abstract, or needs a concrete example.

It explains what the response claims without silently changing or verifying it, preserves qualifications and uncertainty, and avoids adding unrequested recommendations.

Example:

> Plain language: The system may reuse an older saved result.
>
> Example: A product price changes from $100 to $120, but the page still shows $100 until the cache expires. The old $100 result is the stale data.

## Installation

Choose one route for each agent. Using a plugin or package route and also targeting the same agent with the universal installer loads both skills twice.

### Any agent: universal installer

The Agent Skills installer covers Codex, Claude Code, Antigravity, Pi, and other compatible agents:

```bash
npx skills@latest add chenghsj/mutual-understanding
```

Select `understand-me`, `help-me-understand`, and the agents where they should be installed. To skip the prompts, name the scope and the agents:

```bash
npx skills@latest add chenghsj/mutual-understanding -g -a codex -a claude-code -a antigravity -a pi -y
```

`-g` installs for the user instead of the current project. These are editable standalone skills that can be updated later with `npx skills@latest update`.

### Claude Code plugin

```bash
claude plugin marketplace add chenghsj/mutual-understanding
claude plugin install mutual-understanding@chenghsj
```

### Codex plugin

```bash
codex plugin marketplace add chenghsj/mutual-understanding
codex plugin add mutual-understanding@chenghsj
```

Codex shows the agent skill names without descriptions, so also add the line from [Applying Understand Me without naming it](#applying-understand-me-without-naming-it) to `AGENTS.md`.

### Antigravity plugin

```bash
git clone https://github.com/chenghsj/mutual-understanding
agy plugin install ./mutual-understanding
```

### Pi package

```bash
pi install git:github.com/chenghsj/mutual-understanding
```

The Claude Code and Codex plugins install both skills under the `mutual-understanding` namespace.

## Usage

Both skills allow automatic invocation when the request matches their descriptions. Explicit invocation depends on how they were installed:

| Installation | Understand Me | Help Me Understand |
| --- | --- | --- |
| Codex standalone skill | `$understand-me` | `$help-me-understand` |
| Codex plugin | `$mutual-understanding:understand-me` | `$mutual-understanding:help-me-understand` |
| Claude Code standalone skill | `/understand-me` | `/help-me-understand` |
| Claude Code plugin | `/mutual-understanding:understand-me` | `/mutual-understanding:help-me-understand` |
| Antigravity | Mention `understand-me` | Mention `help-me-understand` |
| Pi | `/skill:understand-me` | `/skill:help-me-understand` |

### Applying Understand Me without naming it

Understand Me is for requests that do not announce themselves, so the agent has to pick it from its skill list. Where that list carries descriptions, as in Claude Code, the description is enough. Codex CLI lists skills by name only (checked on 0.180.0 with `codex debug prompt-input`), so there the description cannot trigger it.

Where the description is not enough, add one line to the instructions the agent always loads (`AGENTS.md`, `CLAUDE.md`, or the equivalent):

```markdown
When a request uses a vague action verb ("handle", "deal with", "take a look", "clean up") or asks for a cleanup or deletion without a stated scope, use the understand-me skill before changing anything.
```

## Plugin structure

The root `plugin.json` is the Agent Plugins manifest: Antigravity loads it natively, and Codex documents it as its portable format. `.claude-plugin/` holds Claude Code's manifest and the marketplace file, which Codex also reads to list the plugin. `.codex-plugin/` holds Codex's interface settings.

```text
.
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── .codex-plugin/
│   └── plugin.json
├── skills/
│   ├── understand-me/
│   │   ├── SKILL.md
│   │   └── agents/
│   │       └── openai.yaml
│   └── help-me-understand/
│       ├── SKILL.md
│       └── agents/
│           └── openai.yaml
├── LICENSE
├── plugin.json
└── README.md
```

## Maintainer development

Test the Claude Code plugin directly from the checkout, and check the manifests after changing them:

```bash
claude --plugin-dir .
claude plugin validate .
agy plugin validate .
```

For standalone-skill development, link each directory under `skills/` into `~/.agents/skills/` for Codex-compatible harnesses or `~/.claude/skills/` for Claude Code. Keep these development links separate from managed plugin installations.

Raise `version` in `plugin.json`, `.claude-plugin/plugin.json`, and `.codex-plugin/plugin.json` together with every skill change. Claude Code keeps an installed plugin on its cached copy until that string changes.

## Design principle

Create shared understanding with the least possible interruption. Align before consequential action; explain after a response causes confusion.
