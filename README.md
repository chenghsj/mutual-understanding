# Mutual Understanding

A skills-only plugin for two-way understanding between users and agents.

It keeps two distinct communication problems separate:

- **Understand Me** helps an agent align with the user's problem, scope, and requested outcome before consequential action.
- **Help Me Understand** helps a user understand an agent's previous response through plain language and concrete examples.

Each skill stays focused and can activate independently. The plugin packages them together for installation, maintenance, and distribution.

## Included skills

### Understand Me

Use `$mutual-understanding:understand-me` when the agent should restate the user's problem and confirm material ambiguity before acting.

It distinguishes facts from assumptions, uses safe read-only checks before asking questions, and pauses only when unresolved ambiguity would change intent, scope, acceptance criteria, authority, cost, or risk.

Example:

> My understanding is that the theme changes successfully, but the selection is not retained after reopening the page. Would you like me to diagnose the cause only, or inspect and fix it?

### Help Me Understand

Use `$mutual-understanding:help-me-understand` when an agent response is unclear, too abstract, or needs a concrete example.

It explains what the response claims without silently changing or verifying it, preserves qualifications and uncertainty, and avoids adding unrequested recommendations.

Example:

> Plain language: The system may reuse an older saved result.
>
> Example: A product price changes from $100 to $120, but the page still shows $100 until the cache expires. The old $100 result is the stale data.

## Plugin structure

```text
.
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
└── README.md
```

## Usage

Invoke either skill explicitly:

```text
Use $mutual-understanding:understand-me to restate my problem and verify that your understanding matches mine.
```

```text
Use $mutual-understanding:help-me-understand to explain the previous agent response in plain language with a concrete example.
```

Both skills also allow implicit invocation when the user's request matches their individual descriptions.

## Local installation

Clone the repository once, then link both skills into your Codex skills directory:

```bash
git clone https://github.com/chenghsj/you-know-what-i-mean.git \
  ~/mutual-understanding

mkdir -p ~/.codex/skills
ln -s ~/mutual-understanding/skills/understand-me \
  ~/.codex/skills/understand-me
ln -s ~/mutual-understanding/skills/help-me-understand \
  ~/.codex/skills/help-me-understand
```

Start a new Codex task after installation so both skills are discovered. For plugin distribution, add this repository to a Codex marketplace; the repository intentionally contains the plugin package but not a marketplace catalog.

## Design principle

Create shared understanding with the least possible interruption. Align before consequential action; explain after a response causes confusion.
