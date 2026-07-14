<required_reading>
- `references/skill-writing-standard.md`
- `references/runtime-contract.md`
- `templates/calibration-record.md`
</required_reading>

<objective>
Align the generated runtime with Jeremy's demonstrated judgments using concrete examples and minimal canonical edits.
</objective>

<when_to_use>
- Jeremy corrects a category, priority, explanation, tone, or drill.
- Annotated strong and weak calls are available.
- A pilot reveals repeated mismatch between AI feedback and coach judgment.
</when_to_use>

<process>
1. **Build the calibration set** [MEDIUM freedom]
   Gather representative calls across in-scope call types with Jeremy's expected evidence, categories, coaching priority, rep language, and reasons. Separate critical methodology disagreements from stylistic preferences.
   Done when each case has an input, expected output, source limit, and reason for the expected judgment.

2. **Run blind comparisons** [MEDIUM freedom]
   Review each case with the current runtime before loading Jeremy's expected judgment. Record actual versus expected results in `templates/calibration-record.md`.
   Done when every case has a comparable result and mismatches are classified by canonical source.

3. **Grill one mismatch at a time** [HIGH freedom]
   Ask Jeremy one question about the highest-impact unresolved mismatch, give a recommended rule change, and confirm whether it is a general principle, call-type exception, example anchor, or style preference.
   Done when the mismatch has one approved interpretation and one canonical edit target.

4. **Make the smallest edit** [MEDIUM freedom]
   Change only the canonical profile, standard, workflow, or template responsible. Preserve the prior result, correction, and rationale in the calibration record.
   Done when the approved rule exists once and no unrelated branch changed.

5. **Rerun and check regression** [LOW freedom]
   Rerun the corrected case and the existing calibration set. Apply the structural validation in `references/skill-writing-standard.md` after file edits.
   Done when the corrected case matches, no prior critical case regresses, and structural checks pass.

6. **Decide readiness** [MEDIUM freedom]
   Compare results with the blueprint's agreement threshold and human-review rule. Report ready, provisional, or blocked with the next evidence needed.
   Done when readiness has an evidence-backed status and owner.
</process>

<success_criteria>
- [ ] Calibration uses Jeremy's explicit judgments and representative examples.
- [ ] Each mismatch produces at most one canonical rule edit.
- [ ] Corrected cases pass without critical regression.
- [ ] Readiness and remaining provisional areas are explicit.
</success_criteria>
