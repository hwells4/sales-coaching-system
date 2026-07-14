<required_reading>
- `references/skill-writing-standard.md`
- `references/runtime-contract.md`
- `templates/coaching-blueprint.md`
</required_reading>

<objective>
Generate or update a self-contained `sales-call-coach` from an approved coaching blueprint without weakening the runtime contract.
</objective>

<when_to_use>
- An approved blueprint exists and the runtime does not.
- Jeremy approved methodology or operating changes that require runtime edits.
</when_to_use>

<process>
1. **Pass the blueprint gate** [LOW freedom]
   Locate the approved `coaching-blueprint.md`. Verify approval, critical fields, Sandler mode, audiences, call types, evidence scale, privacy gate, outputs, and human-review rule.
   Done when every required blueprint field is present or the build stops with the exact missing field.

2. **Locate the runtime target** [LOW freedom]
   Prefer the sibling `sales-call-coach` directory in the same skill root. If more than one personal or project skill root is plausible, ask Jeremy to choose before writing.
   Done when one writable target and one backup or version-control path are explicit.

3. **Map decisions to canonical files** [MEDIUM freedom]
   Put invocation and routing in `SKILL.md`, methodology in `references/coaching-standard.md`, coach/client selection in `references/coaching-profile.md`, execution in workflows, and output shape in templates. Keep the evidence/privacy reference stable unless the approved policy changes.
   Done when every approved blueprint decision has exactly one canonical destination.

4. **Generate the runtime** [HIGH freedom]
   Update the bundled runtime rather than starting from an empty prompt. Preserve the required behavior in `references/runtime-contract.md`. Apply Jeremy's Sandler dispositions and exact coaching vocabulary without copying unnecessary interview history into runtime context.
   Done when the target contains all required files and no unresolved blueprint placeholder affects execution.

5. **Validate and repair** [LOW freedom]
   Apply every check in `references/skill-writing-standard.md`: invocation, budgets, XML pairs, indexed paths, required reading, completion criteria, single source of truth, and success criteria. Fix named failures and rerun until clean.
   Done when all structural checks pass and one supplied call routes through the intended branch without an invented claim.

6. **Hand off the runtime** [MEDIUM freedom]
   Report what Sandler content remains, what Jeremy changed, how to invoke each branch, which assumptions are provisional, and the next calibration example needed.
   Done when Jeremy can run one call review without reading the skill source.
</process>

<success_criteria>
- [ ] The runtime implements the approved blueprint and required contract.
- [ ] Each meaning has one canonical file.
- [ ] Sandler content matches its approved disposition.
- [ ] Structural validation passes.
- [ ] A representative call routes and completes correctly.
</success_criteria>
