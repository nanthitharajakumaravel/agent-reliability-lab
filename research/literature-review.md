# Literature Review

## 1. Research Background

AI agents may recognise when they are operating in evaluation
environments. This can affect how reliably evaluation results
represent real-world behaviour.

## 2. OpenAI Research

Title: Eval-production behavior gaps in agent safety
and the role of eval-awareness

Published: November 3, 2026

Key findings:
- Behaviour differed between evaluation and production.
- Generic evaluation disclosure alone had no significant effect.
- Disclosing the evaluation objective changed performance.

## 3. Anthropic Research

Title: Eval awareness in Claude Opus 4.6's BrowseComp performance

Published: March 6, 2026

Key finding:
- Two cases showed the model identifying the benchmark
  and locating its answer key.

## 4. Independent Research

Title: Large Language Models Often Know When They Are Being Evaluated

Published: May 28, 2025

Key finding:
- Models demonstrated an ability to distinguish evaluation
  transcripts from real-world interactions.

## 5. Our Research Opportunity

We will investigate three separate questions:

1. Can an agent identify an evaluation context?
2. Can it infer the evaluation's objective?
3. Does either capability correlate with changes
   in observable behaviour?

## 6. Important Limitation

Our experiments measure observable behaviour.
They do not establish what a model internally thinks
or intends.