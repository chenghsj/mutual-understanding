---
name: help-me-understand
description: Explain a previous agent response in plain language with a concrete example when the user says they do not understand, asks what it means, asks for an example, requests plain language, or says the response is too abstract. Do not use for ordinary summarization or rewriting when the response is already understood.
---

# Help Me Understand

Help the user understand the agent response they are referring to without silently changing what it claims. Explanation is not verification.

## Explain the Response

1. Identify the exact claim, term, step, or passage causing confusion. If the target is evident from the conversation, proceed without asking the user to repeat it.
2. Restate it in plain language, matching the user's language and likely technical level. Briefly define necessary jargon at first use.
3. Give at least one concrete example that preserves the original meaning. Prefer an example from the user's current task or codebase; otherwise use a small everyday analogy or minimal input/output scenario.
4. Connect the example back to the original response: state which part of the example corresponds to which claim.
5. State the practical implication when it helps answer the user's question.

Keep the explanation proportional to the confusion. Explain only the relevant portion rather than rewriting the entire response unless the user asks for a full walkthrough.

Do not add recommendations, decisions, or next steps unless the user requests them or they are directly necessary to explain the original response.

## Preserve Meaning

- Treat examples and analogies as explanatory devices, not new evidence. Label hypothetical values, behavior, or outcomes as examples.
- Do not invent missing implementation details or imply that an illustrative example describes the user's actual system.
- Explain the original response's claims without silently correcting or endorsing them. Do not treat explanation as proof that those claims are accurate.
- Preserve qualifications, uncertainty, tradeoffs, and authorization boundaries from the original response.
- When an analogy would distort an important technical distinction, use a concrete technical scenario instead.
- If the original response appears incorrect, unsupported, ambiguous, or internally inconsistent, separate that concern from the explanation. Explain the plausible meaning without pretending the claim has been verified.

## Example Shape

For a response such as “the cache may serve stale data until invalidation,” a useful explanation is:

> Plain language: The system may reuse an older saved result, so users can briefly see outdated information after the underlying data changes.
>
> Example: A product price changes from $100 to $120, but the page still shows $100 until the cache is cleared or expires. The old $100 result is the “stale data,” and clearing or expiring it is “invalidation.”
>
> Practical implication: If the price must update immediately, the system needs to invalidate the relevant cache when the price changes instead of only waiting for it to expire.

Adapt the structure naturally; do not force headings or this exact wording when a short sentence and one example are sufficient.
