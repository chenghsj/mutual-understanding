# You Know What I Mean?

A Codex skill for aligning on what a user means before taking consequential action.

It helps the agent separate the reported problem from assumptions, identify the requested outcome, and ask for confirmation only when different interpretations would materially change the work. Clear, low-risk requests continue without unnecessary back-and-forth.

## What it does

- Restates the observed and expected behavior in the user's language.
- Distinguishes facts from assumptions and symptoms from possible causes.
- Clarifies whether the user wants an explanation, diagnosis, review, or implementation.
- Uses safe, read-only checks to resolve discoverable context before asking questions.
- Pauses for confirmation when ambiguity affects scope, authority, cost, risk, or acceptance criteria.
- Keeps alignment prompts short and avoids turning every request into an interview.

## Example

User:

> The theme changes correctly, but after I reopen the page it resets. Take a look.

With this skill, Codex preserves the unresolved intent instead of silently assuming permission to edit:

> My understanding is that the theme changes successfully, but the selection is not retained after reopening the page. Would you like me to diagnose the cause only, or inspect and fix it?

## Installation

Clone this repository into your Codex skills directory:

```bash
git clone https://github.com/chenghsj/you-know-what-i-mean.git \
  ~/.codex/skills/you-know-what-i-mean
```

Restart Codex after installation so the skill is discovered.

## Usage

Invoke the skill explicitly when you want Codex to confirm its understanding:

```text
Use $you-know-what-i-mean to restate my problem and verify that your understanding matches mine.
```

Codex may also use it automatically when a request is materially ambiguous and cannot be resolved through safe, in-scope inspection.

## Repository structure

```text
.
├── README.md          # Overview, installation, and usage
├── SKILL.md           # Skill behavior and decision rules
└── agents/
    └── openai.yaml    # Display metadata and default prompt
```

## Design principle

Confirm only when confirmation is useful. The goal is a shared problem statement with the least possible interruption—not confirmation for its own sake.
