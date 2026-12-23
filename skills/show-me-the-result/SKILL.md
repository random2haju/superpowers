---
name: show-me-the-result
description: "Use after a user-visible change to a report, interface, calculation, command or automation, or when the user asks what was built or how it works."
---

# Show me the result

Demonstrate the outcome using the acceptance criteria. Reuse evidence from verification. Keep the demonstration in the completion message.

| Change | Best evidence |
| --- | --- |
| Screen or report | Cropped screenshot or a short excerpt from the rendered result |
| Command or automation | Exact invocation, key output and resulting file or state |
| Decision or calculation | Same input before and after, with the reason for the difference |

1. Choose one ordinary user task. Use a safe fixture, local preview or existing output. Avoid external actions just to get a demo. Remove personal data and secrets.
2. Label evidence as observed, simulated or illustrative. Identify the input and environment. If the baseline is unavailable, show the current result against the expected result and say so.
3. State what changed for the user, how to try it, and any unverified behavior. Report failures first. Test counts alone cannot demonstrate a workflow.

## Example format

**Observed in a test fixture**. Thursday's report shows two playable games for A and three for B. B ranks first because two of A's four games fall on full days.

**Try it**. Open the report and expand the daily lineup. Live schedule refresh remains unverified.
