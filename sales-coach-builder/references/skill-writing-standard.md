<purpose>
Make the generated skill follow a predictable process while spending as little context and human memory as the job allows.
</purpose>

<invocation>
- Make the runtime model-invoked because ordinary requests to review calls should find it automatically.
- Front-load the description with `Reviews` and include one trigger per real branch.
- Keep the builder user-invoked because a long methodology interview should never start accidentally.
</invocation>

<information_hierarchy>
- Put ordered actions and rules every branch needs in `SKILL.md`.
- Move branch-specific steps into workflows and domain rules into directly indexed references.
- Every workflow declares required reading and every step ends with a checkable completion criterion.
- Keep each meaning in one canonical file. A profile selects the methodology; a standard defines it; workflows apply it; templates shape output.
</information_hierarchy>

<steering>
- Use strong leading words already understood by the model: grill, evidence, baseline, calibration, and clear future.
- State the target behavior positively. Reserve prohibitions for privacy, authorization, deception, and other hard guardrails.
- Match freedom to fragility: high for coaching judgment, medium for interpretation patterns, low for authorization and validation.
</steering>

<pruning>
Delete any line that is a no-op, duplicate, stale sediment, or branch sprawl. Split only for a real invocation or sequence boundary. Keep `SKILL.md` under 200 lines, workflows under 200, references under 300, and `learnings.md` under 40.
</pruning>

<required_structure>
- Valid YAML frontmatter with matching kebab-case name, invocation mode, and context budget.
- Pure XML top-level body with objective, quick start, routing when needed, learning capture, and observable success criteria.
- Root `learnings.md` in the canonical parseable format.
- One-level-deep references and templates.
</required_structure>

<validation>
Check name/directory match, description triggers, line budgets, XML pairs, required reading, one completion criterion per step, indexed files, achievable success criteria, and absence of duplicated methodology rules. Fix named failures and rerun until clean.
</validation>
