---
name: using-superpowers
description: Use at session start and on each new request, follow-up, approval, scope change or handover to choose intent, tier and skills.
---

# Route the current request

For a delegated subtask follow its assigned scope. Otherwise classify before work. Announce the initial choice briefly, for example "T0 | Evaluate" or "T2 | Build". Repeat only for a new task, changed intent or tier. If the first action is a skill call, put the tier in the first visible reply. Respect exact output constraints.

## Intent comes first

Read the conversation, including the latest correction. "Go ahead", "yes" and "continue" inherit the pending scope, tier and stage. Resume after an approved step without asking again. If no action is clear, ask what to continue. A side question pauses the task without replacing it. An independent request starts fresh.

A standalone request to preview or explain a proposal before approval is T0 | Preview, even when building it would be T2 or T3. An actual approval within ongoing work retains the build tier. A brief approach for a small fix alone does not require a preview.

Choose the lightest tier supported by evidence. File count is a clue. A one-line incompatible API change can be T3. Honor an explicit tier for process depth without expanding permissions. Announce a necessary upgrade with its concrete reason when hidden dependencies emerge. Never turn a question into permission to edit.

| Tier | Scope | Workflow |
| --- | --- | --- |
| T0 | Explain, compare, investigate, review, demonstrate or hand over, even on a complex system. Also an explicit trivial text edit. | Answer or review directly. Give findings first for reviews. Only perform requested edits. |
| T1 | Clear bounded fix, small behavior change or standalone single-file tool with obvious defaults and no wider impact | State approach briefly, test and implement inline. Skip design and plan files. |
| T2 | New feature or component within an existing project | Use brainstorming for a short in-chat design, then writing-plans after approval. Implement inline. |
| T3 | New system, cross-cutting redesign, incompatible shared interface or full process requested | Use brainstorming for a written design, then writing-plans, authorized subagent-driven-development or inline execution, and finishing-a-development-branch. |

## Invoke skills at the relevant stage

These triggers apply even at T0. Actually load each matched skill before its step. Use Claude's Skill tool or read the installed SKILL.md in Codex. Reuse an already loaded skill in context. Announce briefly, combine overlapping steps and use the user's preferred format.

- **Evaluate** a proposed idea, "should we", alternatives or uncertain value: invoke challenge-my-idea. Also do this for T3 design and significant T2 trade-offs. Skip for settled decisions and factual lookups.
- **Preview** a proposed change, explain a spec or seek approval for a design or plan: invoke explain-before-build. Integrate the preview into the existing review. No extra gate.
- **Demonstrate** an existing result or finish a user-visible change: invoke show-me-the-result. Distinguish observed output from illustrations.
- **Checkpoint** on pause, handover, repeated corrections or scope drift: invoke session-health-check. Brevity alone is never a trigger.
- **Remember** a durable project rule, decision or lesson: invoke project-memory. Combine with a handover when lasting decisions exist. Respect review-only scope. Temporary preferences stay local to the task.

For failures use systematic-debugging before fixes. Use test-driven-development for implementation code. Review T2/T3 changes and risky fixes using requesting-code-review within available permissions. Do the review inline if delegation is unavailable or unauthorized. Use verification-before-completion before success claims. Follow named skills and higher-priority instructions. If a skill is missing, disclose the gap and use the closest safe workflow.
