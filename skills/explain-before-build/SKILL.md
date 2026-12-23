---
name: explain-before-build
description: "Use when presenting a feature specification, design or implementation plan for approval, especially when technical details obscure user-visible consequences."
---

# Explain before building

Replace the usual approval preamble with a single screen the user can decide from. Use the existing approval point. Never add a gate to an already authorized task.

1. **Outcome**. Start with the action the user will be able to take. Name one important thing that stays the same.
2. **Preview**. Trace the same realistic input through today's behavior and proposed behavior. For a visible change, sketch the relevant controls or output. Label predictions and invented data as illustrative.
3. **How it works**. Explain the steps in everyday language and give a check the user could recognize as success.
4. **Decision**. Surface the biggest trade-off, consequential assumption or irreversible effect. Recommend a choice with a reason. Ask only for the decision that actually requires approval.

Keep implementation details in the linked plan. When revisiting an approved design, highlight changes since approval. If another skill requires a review, use this summary there.

## Example

**Proposed**. The daily report would open on this week. Next week stays available in a second tab.

**Illustration**. Running the usual command on Thursday currently shows Monday's plan. The preview would show [This week, Thu-Sun] [Next week].

**Check**. Run the command once and verify that both tabs show the correct dates. Collecting both schedules may take longer.

**Decision**. I recommend both tabs by default so you can check today's moves without a second command. Approve that default?
