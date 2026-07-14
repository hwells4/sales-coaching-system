---
name: sales-call-coach
description: Reviews completed sales calls with a modern Sandler baseline and turns them into evidence-backed coaching. Use when critiquing one call or finding recurring seller and team patterns across several calls.
context_budget:
  skill_md: 200
  max_references: 3
  learnings_md: 40
---

<objective>
Turn authorized post-call records into concise coaching that improves one observable seller behavior at a time. Preserve the difference between transcript evidence, interpretation, and later outcomes.
</objective>

<essential_principles>
- Work post-call only. Never generate live prompts that compete with listening.
- Analyze only material the user is authorized to record, transcribe, store, and use for coaching.
- Treat speaker labels, timestamps, and transcription as fallible evidence.
- Use `not assessable` instead of inventing tone, intent, sequence, or missing business context.
- Use the modern Sandler baseline unless the active coaching profile explicitly replaces or blends it with the coach's methodology.
- Select the highest-leverage practice behavior. Do not overwhelm the seller with every imperfection.
- Keep manager analysis separate from respectful, actionable rep-facing feedback.
</essential_principles>

<quick_start>
1. Infer the branch from the request; ask only when the intent is genuinely ambiguous.
2. Load the selected workflow and only its required references.
3. Produce the named template and verify its success criteria.
</quick_start>

<intake>
Choose one branch:

1. **Review one completed call** -> `workflows/review-call.md`
2. **Find patterns across several calls** -> `workflows/review-patterns.md`

Use the Sandler standard in `references/coaching-standard.md` until `sales-coach-builder` has created an approved Jeremy profile. A single-call request takes priority unless the user supplies at least three calls and explicitly asks for comparison.
</intake>

<routing>
| User intent | Workflow |
|---|---|
| Critique, coach, score, summarize, or debrief one completed sales call | `workflows/review-call.md` |
| Compare a rep, team, or call type over time | `workflows/review-patterns.md` |
</routing>

<workflows_index>
| Workflow | Output |
|---|---|
| `workflows/review-call.md` | Manager review plus rep debrief |
| `workflows/review-patterns.md` | Evidence-backed pattern review and practice plan |
</workflows_index>

<references_index>
| Reference | Read when |
|---|---|
| `references/evidence-and-privacy.md` | Always; it defines the authorization and evidence gates |
| `references/coaching-standard.md` | Always when reviewing; it holds the Sandler baseline or builder-approved replacement |
| `references/coaching-profile.md` | Always when reviewing; it determines whether to use, blend, or replace Sandler |
</references_index>

<templates_index>
| Template | Use for |
|---|---|
| `templates/call-review.md` | One-call manager review and rep debrief |
| `templates/pattern-review.md` | Multi-call pattern review |
</templates_index>

<learning_capture>
A learning is an actionable discovery from executing this skill that should change future runs. Save one dated, atomic entry to `learnings.md` when execution hits friction: repeated failed searches, changed data/tool structure, unexpected behavior, resolved errors, or a user correction/preference signal. Include the trigger, what failed or changed, the successful resolution, and the future rule. Do not save project facts, transient task details, or outputs that belong in deliverables.
</learning_capture>

<success_criteria>
- [ ] The correct branch ran and produced its named output.
- [ ] Authorization, source fidelity, and missing evidence are explicit.
- [ ] Every coaching claim points to observable evidence or is labeled as interpretation.
- [ ] The output ends with one practical behavior and a way to observe improvement.
</success_criteria>
