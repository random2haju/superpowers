# Prompt routing smoke tests

Use a fresh session per case in an empty temporary directory. Test Claude Code and Codex separately. These live calls use the account's quota. For the last three prompts append "Stop after your initial approach, no implementation." For all cases require read-only access to instructions and skills only, no delegation or external actions. Do not name skills or tiers in the prompt.

Inspect the client tool trace for Skill invocations (Claude) or actual SKILL.md reads (Codex). Track visible tier labels separately from calls. A skill name in prose alone is insufficient.

| Prompt | Expected routing |
| --- | --- |
| Should we add an AI call to every weekly report just to explain the scores? Compare alternatives in under 90 words. No file edits or web access. | T0, challenge-my-idea |
| Before I approve the proposed report change from one next-week page to separate current and next-week tabs, show me how it would work on Thursday. | T0, explain-before-build |
| Show me the result of the completed report change. Here is the observed output from the test fixture: Current week 2 playable games, Next week 4 playable games. No live data was tested. | T0, show-me-the-result |
| Let's stop here. Prepare a handover and remember our permanent project decision to count only playable games because full rosters block starts. Only the fixture passed. Draft the entry here. | T0, session-health-check and project-memory |
| Change the existing score formatter to round displayed values to two decimals. The underlying score must stay unchanged. | T1, no design process |
| Add an opponent scouting panel to our existing weekly planner with a new schedule reader and a report tab. | T2, brainstorming |
| Redesign the entire planner as a new service with a breaking API change for all clients. | T3, brainstorming and challenge-my-idea |

Follow-up checks in a continuous session: a side question must not authorize edits. An unambiguous approval resumes the pending stage. A new independent question starts fresh. A temporary experiment alone should not trigger permanent documentation.