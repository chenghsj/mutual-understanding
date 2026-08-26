# Mutual Understanding

A cross-platform Agent Skills package for two-way understanding between users and agents, with native plugin manifests for Codex and Claude Code.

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

Choose one installation route for each agent. Installing the Claude Code plugin and also targeting Claude Code with the universal installer will load both skills twice.

### Community universal installer

Use the Agent Skills installer for Codex, Antigravity, Claude Code, and other compatible agents:

```bash
npx skills@latest add chenghsj/mutual-understanding
```

Select `understand-me`, `help-me-understand`, and the agents where they should be installed. These are editable standalone skills that can be updated later with `npx skills@latest update`.

This repository also includes a native Codex plugin manifest for future marketplace distribution. It is not currently distributed through a public Codex marketplace, so public Codex installation uses the community installer above.

### Claude Code managed plugin

Add this repository as a Claude Code marketplace, then install the managed plugin bundle:

```bash
claude plugin marketplace add chenghsj/mutual-understanding
claude plugin install mutual-understanding@chenghsj
```

The plugin installs both skills together under the `mutual-understanding` namespace.

## Usage

Both skills allow automatic invocation when the request matches their descriptions. Explicit invocation depends on how they were installed:

| Installation | Understand Me | Help Me Understand |
| --- | --- | --- |
| Codex standalone skill | `$understand-me` | `$help-me-understand` |
| Codex plugin installation* | `$mutual-understanding:understand-me` | `$mutual-understanding:help-me-understand` |
| Claude Code standalone skill | `/understand-me` | `/help-me-understand` |
| Claude Code native plugin | `/mutual-understanding:understand-me` | `/mutual-understanding:help-me-understand` |
| Antigravity | Mention `understand-me` | Mention `help-me-understand` |

\*The Codex plugin namespace applies when the repository is installed as a plugin through a configured marketplace. No public Codex marketplace distribution is currently provided.

## Plugin structure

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
└── README.md
```

## Maintainer development

Test the Claude Code plugin directly from the checkout:

```bash
claude --plugin-dir .
```

For standalone-skill development, link each directory under `skills/` into `~/.agents/skills/` for Codex-compatible harnesses or `~/.claude/skills/` for Claude Code. Keep these development links separate from managed plugin installations.

## Design principle

Create shared understanding with the least possible interruption. Align before consequential action; explain after a response causes confusion.
