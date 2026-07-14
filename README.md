# Sales Coaching System

This repository contains two portable agent skills for turning completed sales calls into useful coaching:

| Skill | Job | Invocation |
|---|---|---|
| `sales-call-coach` | Review one completed call or find patterns across several calls | Model-invoked from ordinary call-review requests |
| `sales-coach-builder` | Interview the coach, capture their methodology, rebuild the runtime, and calibrate it against examples | User-invoked with `/sales-coach-builder` |

The call coach works immediately using a modern Sandler baseline. The builder lets the coach keep, modify, supplement, or replace that baseline with their own methodology.

## If You Are An Agent Reading This

1. Read the `SKILL.md` for the skill the user invoked.
2. Load only the workflow and references named for that branch.
3. Use completed calls only. These skills are intentionally post-call and should not distract a seller with live scripting.
4. Confirm that the user is authorized to record, transcribe, store, and analyze the supplied material before reviewing it.
5. Keep observations, interpretations, and later commercial outcomes separate.
6. Use `not assessable` when the source cannot support a judgment.
7. Start the builder only when the user explicitly invokes `/sales-coach-builder`.

Do not treat Sandler as the coach's permanent doctrine. It is the working baseline until the builder records an approved `keep`, `blend`, `replace`, or `provisional` decision.

## Install

Clone or download this repository, then copy both skill folders into one of these locations:

```text
# Personal Claude skills
~/.claude/skills/sales-call-coach/
~/.claude/skills/sales-coach-builder/

# Project-specific Claude skills
.claude/skills/sales-call-coach/
.claude/skills/sales-coach-builder/
```

Keep each folder intact. Its `SKILL.md`, workflows, references, templates, and `learnings.md` work as one unit. Restart or refresh the agent if the skills do not appear immediately.

## Use The Call Coach Immediately

Supply an authorized transcript with speaker labels, the call type, intended outcome, seller name or role, and any later result clearly labeled as later evidence.

Example:

> Review this completed discovery call using the sales call coach. Separate evidence from interpretation, identify one strength and the highest-leverage missed behavior, then draft a short rep-facing debrief.

For several calls:

> Compare these completed calls using the sales call coach. Only call something a pattern when it appears in at least three assessable calls. Show the denominator and counterexamples, then recommend one team drill.

### What A Single-Call Review Produces

- Source fidelity and limitations
- Factual call sequence
- Dimension-by-dimension categorical assessment
- One behavior worth repeating
- One highest-leverage coaching priority
- A natural alternative tied to a real call moment
- A practice drill and observable success signal
- Separate manager analysis and rep-facing feedback
- Later outcome kept separate from call quality

### What A Pattern Review Produces

- Comparable call cohort and date range
- Repeated behaviors with assessable denominators
- Counterexamples and one-off risks
- One strength to preserve
- One focused practice plan with owner and review date

## The Modern Sandler Baseline

The starting standard covers the applicable parts of:

- rapport and active listening;
- mutual up-front contracts;
- pain depth;
- budget and complete resources;
- decision process and stakeholders;
- reversing and clarification;
- fulfillment discipline;
- directness and a safe no;
- matched buyer commitment;
- clear futures;
- post-sell alignment.

The implementation keeps truthful curiosity, mutual consent, direct answers, buyer-owned problems, legitimate governance, and evidence-based coaching. It excludes fake ignorance, manufactured emotion, deceptive bracketing, governance bypass, false withdrawal, pressure closes, personality diagnosis, and psychological lock-in.

## Build A Coach-Specific Methodology

Invoke the builder deliberately:

> /sales-coach-builder Grill me and build my sales coaching methodology. Read the context I provide first. Ask one question at a time, give me your recommended answer, and let me keep, blend, replace, or reject each Sandler principle.

The builder has three branches:

1. **Discover methodology**
   - Reads supplied frameworks, prompts, scorecards, transcripts, and annotated examples first.
   - Asks exactly one question per turn.
   - Gives a recommended answer and the main tradeoff with each question.
   - Produces an approved `coaching-blueprint.md`.

2. **Build runtime**
   - Maps each approved decision to one canonical file.
   - Updates `sales-call-coach` without weakening its evidence and privacy contract.
   - Validates invocation, routing, line budgets, references, completion criteria, and file structure.

3. **Calibrate runtime**
   - Reviews examples without first seeing the coach's expected answer.
   - Compares actual and expected judgments.
   - Resolves one mismatch at a time.
   - Makes the smallest canonical rule change and reruns prior cases for regression.

The builder can use framework notes, authorized course excerpts, prompts, scorecards, transcripts, annotated strong and weak calls, and examples of the desired output. It should mine those materials before asking the coach to repeat what is already present.

## Recommended Pilot

1. Run two or three authorized calls through the Sandler baseline.
2. Have the coach mark what was right, wrong, missing, or unlike their voice.
3. Run `/sales-coach-builder` to capture the coach's methodology.
4. Choose one consenting seller and one repeatable call type.
5. Calibrate on five calls over two weeks.
6. Decide whether the system saves coaching time and changes an observable seller behavior.

Keep a human reviewer in the loop until the output has been calibrated on representative calls and meets the coach's approved agreement threshold.

## Privacy And Consent

Use only calls the organization is authorized to record, transcribe, store, and analyze. Follow participant notice or consent requirements, company policy, client terms, approved-tool rules, and applicable law. Minimize sensitive data and follow the organization's retention and deletion policy.

Local microphone or system-audio capture does not remove the authorization requirement. If authorization is unclear, stop before analysis and escalate to the responsible legal, compliance, or client owner.

This repository provides a workflow guardrail, not legal advice.

## Repository Layout

```text
sales-coaching-system/
├── README.md
├── AGENTS.md
├── sales-call-coach/
│   ├── SKILL.md
│   ├── workflows/
│   ├── references/
│   ├── templates/
│   └── learnings.md
└── sales-coach-builder/
    ├── SKILL.md
    ├── workflows/
    ├── references/
    ├── templates/
    └── learnings.md
```

## Design Principles

- Predictable process, adaptive judgment
- Progressive disclosure by workflow branch
- One source of truth for each rule
- Evidence before interpretation
- One useful coaching priority at a time
- Safe defaults without locking the coach into Sandler

