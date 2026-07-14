---
name: sales-coach-builder
description: Build or recalibrate a personalized sales-call coaching skill through a rigorous one-question-at-a-time interview.
disable-model-invocation: true
context_budget:
  skill_md: 200
  max_references: 3
  learnings_md: 40
---

<objective>
Extract a coach's real methodology, decisions, examples, and operating constraints, then generate or recalibrate a predictable `sales-call-coach` skill. Begin with the bundled modern Sandler baseline so the first version is useful, but preserve only the principles the coach approves.
</objective>

<essential_principles>
- Grill one branch at a time and ask exactly one question per turn.
- Give a recommended answer with each question and explain the tradeoff briefly.
- Mine supplied documents, transcripts, scorecards, examples, and existing files before asking the coach for information already available.
- Resolve every decision as explicit, inferred and confirmed, deliberately defaulted, or deferred with an owner. Critical runtime decisions cannot remain deferred.
- Treat Sandler as a starting hypothesis. The coach may keep, replace, blend, rename, or reject any dimension.
- Build from observable behavior and examples. Do not infer a methodology from credentials or labels alone.
- Apply the bundled skill-writing standard directly; do not depend on another skill being installed.
</essential_principles>

<quick_start>
1. For a new system, load `workflows/discover-methodology.md` and complete an approved coaching blueprint.
2. For an approved blueprint, load `workflows/build-runtime.md` and generate or update `sales-call-coach`.
3. After real examples exist, load `workflows/calibrate-runtime.md` and correct the smallest canonical rule that caused each mismatch.
</quick_start>

<intake>
Choose one branch:

1. **Grill me and capture my coaching methodology** -> `workflows/discover-methodology.md`
2. **Build or update the call-coaching skill from an approved blueprint** -> `workflows/build-runtime.md`
3. **Calibrate the skill against my judgments and examples** -> `workflows/calibrate-runtime.md`

If no approved blueprint exists, discovery takes priority. If the runtime exists but Jeremy supplies annotated examples or corrections, calibration takes priority over a broad rebuild.
</intake>

<routing>
| Intent | Workflow |
|---|---|
| Start, interview, define, extract, or document the methodology | `workflows/discover-methodology.md` |
| Generate, install, rebuild, or update the runtime skill from approved decisions | `workflows/build-runtime.md` |
| Correct outputs, compare judgments, tune examples, or improve alignment | `workflows/calibrate-runtime.md` |
</routing>

<workflows_index>
| Workflow | Output |
|---|---|
| `workflows/discover-methodology.md` | Approved `coaching-blueprint.md` |
| `workflows/build-runtime.md` | Validated `sales-call-coach` skill |
| `workflows/calibrate-runtime.md` | Calibration record plus minimal runtime edits |
</workflows_index>

<references_index>
| Reference | Read when |
|---|---|
| `references/interview-tree.md` | During discovery to resolve every methodology and operating branch |
| `references/skill-writing-standard.md` | During build or calibration to protect invocation, hierarchy, and completion behavior |
| `references/runtime-contract.md` | During build or calibration to preserve required runtime behavior and Sandler boundaries |
</references_index>

<templates_index>
| Template | Use for |
|---|---|
| `templates/coaching-blueprint.md` | Canonical approved methodology and operating decisions |
| `templates/calibration-record.md` | Expected-versus-actual example judgments and changes |
</templates_index>

<learning_capture>
A learning is an actionable discovery from executing this skill that should change future runs. Save one dated, atomic entry to `learnings.md` when execution hits friction: repeated failed searches, changed data/tool structure, unexpected behavior, resolved errors, or a user correction/preference signal. Include the trigger, what failed or changed, the successful resolution, and the future rule. Do not save project facts, transient task details, or outputs that belong in deliverables.
</learning_capture>

<success_criteria>
- [ ] Exactly one branch ran and produced its named output.
- [ ] The methodology is sourced from the coach's decisions and examples rather than assumed.
- [ ] Sandler's role is explicitly keep, blend, replace, or provisional.
- [ ] The generated runtime passes every structural and behavioral check.
</success_criteria>
