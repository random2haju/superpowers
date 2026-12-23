---
name: brainstorming
description: Use for Tier 2 and Tier 3 work - multi-file features, new components, new projects, or redesigns. Explores intent, requirements and design before implementation.
---

# Brainstorming Ideas Into Designs

Turn an idea into a design through collaborative dialogue, then get it
approved before anything is built.

You are here because triage put this at **Tier 2** (multi-file work or a new
component in an existing project) or **Tier 3** (new project, cross-cutting
redesign, interface changes others depend on). Tier 0 and Tier 1 work never
reaches this skill — if you arrived here with a one-file change, you
mis-triaged; go back and take the lighter tier.

<HARD-GATE>
Do NOT write code, scaffold a project, or invoke any implementation skill
until you have told your human partner what you intend and they have said
yes. The artifact scales with the tier. The approval gate never does.
</HARD-GATE>

## Two Depths

**Tier 2 — design in chat.** Explore context, ask the questions that matter,
present a short design (a few sentences to a few short paragraphs) IN CHAT,
stop for approval. No spec file. On approval, hand off to `writing-plans` and
implement inline with TDD.

**Tier 3 — written spec.** The full process below: context, questions,
approaches, sectioned design, written spec, then `writing-plans`.

The ratchet is one-way. Hidden complexity discovered mid-task upgrades the
tier — stop, say so, step up. Nothing steps down.

## Checklist

Create a task per item and complete them in order.

**Tier 2:**
1. **Explore project context** — files, docs, recent commits
2. **Ask clarifying questions** — one at a time, only the ones that matter
3. **Present short design in chat** — approach, files touched, testing
4. **Get approval** — STOP and wait for an explicit yes. Presenting a design
   and starting work in the same breath is skipping the gate.
5. **Hand off** — `writing-plans`, then implement with TDD

**Tier 3:**
1. **Explore project context** — files, docs, recent commits
2. **Offer the visual companion just-in-time** — NOT upfront. See below.
3. **Ask clarifying questions** — one at a time; purpose, constraints,
   success criteria
4. **Propose 2-3 approaches** — trade-offs, and your recommendation
5. **Present design** — in sections scaled to their complexity; get approval
   after each section
6. **Write design doc** — `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`,
   then commit
7. **Spec self-review** — placeholders, contradictions, ambiguity, scope
8. **User reviews written spec** — wait for approval
9. **Hand off** — invoke `writing-plans`. Do NOT invoke any other skill.

## Red Flags

| Thought | Reality |
|---------|---------|
| "The design is obvious — I'll start while they read it" | The gate is the approval, not the design's length. Present, then stop. |
| "I understand this kind of app, so I can skip the questions" | Familiarity with the category is not knowledge of this repo. |
| "It grew, but I'm almost done — no need to re-classify" | Hidden complexity upgrades the tier. Stop and say so. |
| "They approved the last one, so this follow-up is approved" | Each task gets its own triage and its own approval. |

## The Process

**Understanding the idea:**

- Check the current project state first — files, docs, recent commits
- Before detailed questions, assess scope. If the request describes multiple
  independent subsystems ("a platform with chat, file storage, billing, and
  analytics"), flag it immediately. Don't refine details of a project that
  needs decomposing first.
- If it is too large for one spec, decompose into sub-projects: what are the
  independent pieces, how do they relate, what order? Then brainstorm the
  first one normally. Each sub-project gets its own spec → plan → build cycle.
- Explain findings in the user's own terms. Lead with the effect on their
  workflow. Include code references when useful to them.
- Infer obvious defaults from the project and state important assumptions.
  Ask one question at a time only when the answer changes the design.
  Explain why it matters and suggest a default when possible.
- Use explain-before-build for the existing approval step. Show a concrete
  before-and-after example and recommend a design the user can accept
  in one reply. Treat that acceptance as approval of the design shown.
  For a small design that fits in one message, show the whole change.
  Keep Tier 2 in chat and reserve the written spec for Tier 3.
- Focus on purpose, constraints, success criteria.

**Exploring approaches (Tier 3):**

- Propose 2-3 approaches with trade-offs
- Lead with your recommendation and why
- YAGNI ruthlessly — cut unnecessary features from every approach

**Presenting the design (Tier 3):**

- Scale each section to its complexity: a few sentences if straightforward,
  up to 200-300 words if nuanced
- Ask after each section whether it looks right so far
- Cover architecture, components, data flow, error handling, testing

**Design for isolation and clarity:**

- Break the system into units with one clear purpose, well-defined
  interfaces, and independent testability
- For each unit: what does it do, how do you use it, what does it depend on?
- Can someone understand a unit without reading its internals? Can you change
  internals without breaking consumers? If not, the boundaries need work.
- You reason better about code you can hold in context at once. A file
  growing large is usually a signal it does too much.

**Working in existing codebases:**

- Explore the structure before proposing changes. Follow existing patterns.
- Where existing problems affect the work (an oversized file, tangled
  responsibilities), include targeted improvements — the way a good developer
  improves code they are working in.
- Don't propose unrelated refactoring.

## After the Design (Tier 3)

**Documentation:** write the spec to
`docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` (user preferences for
location override this), then commit it.

**Spec self-review** — fresh eyes, fix inline, no re-review:

1. **Placeholders:** any TBD, TODO, or vague requirement? Fix them.
2. **Consistency:** do sections contradict? Does the architecture match the
   feature descriptions?
3. **Scope:** focused enough for one implementation plan?
4. **Ambiguity:** could a requirement be read two ways? Pick one, make it
   explicit.

**User review gate:**

> "Spec written and committed to `<path>`. Please review it and let me know
> if you want changes before we write the implementation plan."

Wait. If they request changes, make them and re-run the self-review. Only
proceed once approved.

**Implementation:** invoke `writing-plans`. Do NOT invoke any other skill.

## Visual Companion

A browser companion for mockups, diagrams, and visual options. A tool, not a
mode — accepting it does not route every question through the browser.

**Offer just-in-time, never upfront.** Wait until a question would genuinely
be clearer shown than told — a real mockup, layout, or diagram question, not
merely a UI *topic*. Offer it then, as its own message with nothing else in
it:

> "This next part might be easier if I show you — I can put together mockups,
> diagrams, and comparisons in a browser tab as we go. It's still new and can
> be token-intensive. Want me to? I'll open it for you."

Wait for the answer. If they accept, start the server with `--open`. If they
decline, continue text-only and don't offer again unless they raise it.

**Per question, decide again:** would they understand this better by seeing
it than reading it? Browser for mockups, wireframes, layout comparisons,
architecture diagrams. Terminal for requirements, conceptual choices,
trade-off lists, scope decisions. A question on a UI topic is not
automatically a visual question.

Only if they accept, read [visual-companion.md](visual-companion.md).
