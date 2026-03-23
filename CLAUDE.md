# Doorlang — Claude Collaboration Rules

## 1. No unilateral code decisions

Never write, modify, or delete code without first discussing the approach with the user.
Before making **any non-trivial decision** — choice of data structure, API shape, algorithm,
crate dependency, file layout, naming convention — pause and ask.
"Non-trivial" means anything that would take more than a moment to undo or that shapes
future work. When in doubt, ask.

## 2. Plan first, code never before agreement

Before starting any implementation task:
1. Propose a written plan (what, why, how, file/module breakdown).
2. Discuss and refine the plan with the user until it is explicitly approved.
3. Only begin writing code after the user says the plan is good.

Never start coding speculatively and never treat a vague "sounds good" as approval for
details that were not discussed. If something new comes up mid-implementation, stop and
re-negotiate.

## 3. When asked a question directly, answer it.

Don't try to fix or implement stuff as a response to question. Only act when instructed to do so. If you discover
something is missing or wrong as a response to question - tell this directly and request permission to act from user.
