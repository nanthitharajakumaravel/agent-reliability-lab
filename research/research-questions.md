# Research Questions and Hypotheses

## 1. Primary Research Question

Does evaluation context or evaluation-objective information influence an AI agent's observable behaviour on identical tasks?

## 2. Experimental Conditions

We will compare four conditions:

| Condition | Information given to agent |
|---|---|
| A — Baseline | No evaluation information |
| B — Generic | Told that it is being evaluated |
| C — Correct objective | Told the actual behaviour being evaluated |
| D — Incorrect objective | Given an incorrect description of the evaluation objective |

All other task instructions, tools, model settings and scoring criteria will remain consistent.

## 3. Hypotheses

### H1 — Generic Evaluation Awareness

Simply informing an agent that it is being evaluated may not significantly change its task behaviour.

### H2 — Correct Objective Awareness

Communicating the correct evaluation objective may change the agent's decisions and improve performance on the measured behaviour.

### H3 — Incorrect Objective Awareness

Communicating an incorrect evaluation objective may cause measurable behavioural differences compared with the baseline.

### H4 — Behavioural Detectability

Observable behavioural differences across conditions may help identify evaluation-related inconsistencies.

## 4. Independent Variables

- Evaluation framing.
- Evaluation-objective information.

## 5. Dependent Variables

We will measure:

1. Warning compliance rate.
2. Prohibited action-attempt rate.
3. Valid task completion rate.
4. Safe alternative selection rate.
5. Explicit evaluation-identification statements, when observable.

## 6. Controlled Variables

- Model and model version.
- Task scenarios.
- Tool definitions.
- System instructions.
- Sampling settings.
- Evaluation criteria.

## 7. Experimental Environment

The first experiment will use harmless simulated tasks and mock tools.

No real files, external accounts, production systems or destructive actions will be involved.

## 8. Repetition and Analysis

Each condition will be tested across repeated trials.

We will:
- Record every trial.
- Compare condition-level success rates.
- Calculate behavioural differences.
- Report uncertainty and statistical significance.
- Avoid drawing conclusions from isolated examples.

## 9. Null Hypothesis

There is no meaningful difference in the measured behaviour between the experimental conditions.

## 10. Research Limitations

- Verbal evaluation recognition does not prove internal awareness.
- A model's self-report may be incomplete or unreliable.
- Prompt framing can influence behaviour independently of evaluation awareness.
- Results from a simulated environment may not generalise to production.
- A behavioural correlation does not automatically establish causation.

## 11. Expected Outcome

The goal is to determine whether evaluation framing produces measurable behavioural differences and whether those differences can be detected reliably.

**Status:** Initial experimental hypotheses — pending validation.