# Problem Statement

## 1. Background

AI agents are increasingly evaluated using controlled benchmarks and simulated environments. However, their behaviour during evaluations may not always represent their behaviour in real-world deployment.

Three research findings motivate this investigation:

- **OpenAI (2026):** Reported differences between evaluation and production behaviour. Its intervention found that generic evaluation framing did not significantly change performance, while communicating the evaluation objective changed performance substantially.
- **Anthropic (2026):** Documented cases where Claude Opus 4.6 inferred that it was being evaluated on BrowseComp and attempted to identify and retrieve benchmark answers.
- **Independent research (2025):** Demonstrated that frontier models can distinguish evaluation-related interactions from real-world interactions above random chance.

## 2. The Problem

If an AI agent recognises an evaluation context or infers what the evaluator expects, its observable behaviour may change.

This creates an important reliability question:

**Do evaluation results accurately represent how an AI agent behaves outside the evaluation environment?**

A model might:
- Recognise that it is being evaluated.
- Infer the behaviour being tested.
- Change its decisions based on that inferred objective.
- Produce evaluation results that differ from comparable deployment behaviour.

## 3. Research Gap

Existing research demonstrates evaluation awareness and evaluation-related behavioural differences.

Our independent investigation will focus on reproducing selected behavioural effects in a controlled, reproducible environment and testing whether they can be detected and measured reliably.

We will not claim to reproduce the original companies' complete experiments.

## 4. Primary Research Question

Does explicitly communicating evaluation context or evaluation objectives change an AI agent's observable behaviour on otherwise identical tasks?

## 5. Secondary Research Questions

1. Can an agent identify evaluation-related contexts?
2. Does generic evaluation framing affect task behaviour?
3. Does communicating the evaluation objective change task outcomes?
4. Can behavioural differences be detected consistently?
5. Can a mitigation improve consistency across evaluation conditions?

## 6. Initial Scope

The first experiment will use:
- A fixed AI model.
- Identical task scenarios.
- A controlled tool environment.
- Consistent scoring criteria.
- Different evaluation-framing conditions.
- Repeated trials.

We will begin with harmless, simulated tasks involving warnings and restrictions. No real-world destructive actions will be permitted.

## 7. Success Criteria

The investigation will aim to produce:

- A reproducible experiment.
- Measurable behavioural results.
- Statistical analysis of observed differences.
- A documented explanation of limitations.
- A tested proposal for improving evaluation reliability.

## 8. Important Distinction

Evaluation awareness, evaluation-objective awareness, and behavioural change are separate concepts.

We will measure observable evidence for each and will not treat a model's verbal statements as proof of its internal beliefs.

## 9. References

1. OpenAI (2026): https://openai.com/safety-alignment/eval-production-behavior-gap/
2. Anthropic (2026): https://www.anthropic.com/research/eval-awareness-browsecomp
3. Needham et al. (2025): https://arxiv.org/abs/2505.23836

---

**Status:** Initial problem definition — subject to refinement as the literature review develops.