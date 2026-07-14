# Agent Instructions

This repository packages two interoperable agent skills. Preserve their separation:

- `sales-call-coach` is the model-invoked runtime for completed-call and pattern reviews.
- `sales-coach-builder` is the user-invoked design and calibration tool.

Before changing either skill:

1. Read its `SKILL.md` completely.
2. Follow the selected workflow's `<required_reading>` pointers.
3. Keep methodology rules in `references/coaching-standard.md`, selection and preferences in `references/coaching-profile.md`, execution in workflows, and output shape in templates.
4. Make the smallest canonical change that solves the problem.
5. Keep `SKILL.md` under 200 lines, workflows under 200 lines, references under 300 lines, and `learnings.md` under 40 lines.
6. Ensure every workflow step has a `Done when` completion criterion and every top-level XML tag closes.

Hard boundaries:

- Post-call only.
- Analyze authorized material only.
- Preserve source limitations and `not assessable` judgments.
- Keep observations, interpretations, and later outcomes separate.
- Keep the builder user-invoked so a long interview never starts accidentally.
- Keep deceptive or coercive legacy sales tactics outside the runtime.
- Do not commit call transcripts, client data, credentials, or calibration cases containing sensitive information.

Before publishing changes, verify indexed files exist, line budgets pass, the archive or clone installs cleanly, and both review branches still route correctly.
