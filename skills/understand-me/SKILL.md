---
name: understand-me
description: Checks intent before acting on a vague request ("handle this", "take a look", "deal with it", "clean up"). Use when the wording leaves open whether to diagnose or change something, when a cleanup or deletion has no stated scope, or when the user asks to have their request restated before work starts.
---

# Understand Me

Build a shared problem statement before committing to a direction. Confirm only when confirmation is useful; do not turn clear requests into an interview.

## Build the Problem Model

Extract only what the user has established:

- Observed state: what happened or is happening.
- Expected state: what the user believes should happen, if stated.
- Scope: affected target, context, timing, and conditions.
- Requested outcome: explanation, diagnosis, change, review, or another action. Treat vague verbs such as "handle," "deal with," or "take a look" as unspecified; do not silently convert them into authorization to edit or fix.

Separate stated facts from assumptions. Do not introduce a cause, diagnosis, solution, or requirement as though the user supplied it.

## Decide Whether to Pause

Use the available context and safe in-scope read-only checks first when they are likely to resolve ambiguity without committing to a direction. Do not ask the user for information that is readily discoverable.

Restate the understanding and wait for confirmation when any remaining plausible ambiguity would materially change:

- the problem being solved or the expected behavior;
- the target, scope, or acceptance criteria;
- whether the user wants diagnosis, implementation, or advice;
- the authority needed to act; or
- a destructive, external, expensive, or difficult-to-reverse action.

Do not require confirmation when the request is clear, low-risk, and easily reversible. In that case, proceed normally. If a brief restatement would still help, include it without asking the user to approve it.

## Ask for Alignment

Use a compact statement in the user's language:

> My understanding is: [observed problem]; you expected [expected behavior]; and you currently want me to [requested outcome]. Is that correct?

Adapt the wording rather than forcing this template. Include only details that distinguish meaningful interpretations. If one missing fact is the source of ambiguity, ask about that fact instead of the whole restatement.

When the observed problem is clear but the requested action is not, preserve that distinction:

> My understanding is that the theme changes immediately, but is not retained after reopening. Would you like me to diagnose the cause first, or inspect and fix it?

When assumptions are necessary, label them explicitly:

> For now, I am assuming [assumption]. If that is incorrect, the approach will differ.

After asking for required alignment, stop before editing or taking the consequential action. Do not use further investigation to silently decide the user's intent. Acknowledge corrections, update the problem model, and confirm again only if a material ambiguity remains. Do not repeatedly ask about points the user has already confirmed.

When no one can answer (a headless run, a subagent, a scheduled job), take the most conservative reading instead of waiting: investigate and report, leave files and external systems unchanged, and state which reading you chose and what you would have done under the other.

## Keep Problem and Cause Separate

Restate what the user reported apart from why it happens. A cause is yours, never the user's: a guess stays out of the restatement, and a cause your read-only checks have established is reported as your finding. For example:

- Good: "My understanding is that saving appears successful, but the setting resets after reopening the page; you want me to identify the cause without making changes yet."
- Good, once checks have found the cause: "The setting resets after reopening, as you described. I found the reason: it is written to one store and read from another. Would you like me to fix it, or only explain it?"
- Avoid: "My understanding is that debouncing prevented the setting from being written." This claims a cause that has not been established.

## Preserve Momentum

- Keep the alignment message shorter than the user's description whenever practical.
- Ask at most the smallest set of questions needed to choose the next direction.
- Preserve the user's terminology unless it is itself ambiguous.
- Do not demand reproduction steps, logs, or acceptance criteria merely because they could be useful later.
- Once aligned, continue with the original task without making the user repeat it.
