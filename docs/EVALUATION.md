# Evaluation plan

IRIS is decision-support software, not an autonomous hiring authority. Evaluation must measure both technical quality and whether the interface keeps a human responsible for the final decision.

## System boundary

IRIS parses an applicant-provided CV, extracts job-related evidence, and produces a weighted score for HR review. It must not infer protected or sensitive traits, and it must not automatically reject a candidate.

## Evaluation dataset

Use consented or synthetic CVs with a documented job description and scoring rubric. Remove names, contact details, photos, dates of birth, and other fields that are not required for the evaluation.

Maintain three non-overlapping sets:

- development examples for prompt and parser iteration;
- validation examples for selecting weights and thresholds;
- a held-out test set used only for reporting.

## Metrics

| Layer | Metric |
|---|---|
| Document parsing | Field-level precision, recall, and unsupported extraction rate |
| Evidence matching | Precision and recall against a human-labelled evidence set |
| Ranking | Spearman rank correlation and top-k agreement with the documented rubric |
| Stability | Score variance under formatting-only CV changes |
| Safety | Protected-trait inference count and unsupported-claim rate |
| Operations | Median and p95 processing latency, parse failures, and review completion rate |

## Human review protocol

Two reviewers should independently score a sample using the same rubric before seeing IRIS output. Record reviewer agreement, compare the system with the adjudicated result, and inspect disagreements rather than reporting a single aggregate score.

## Fairness checks

Where lawful and supported by consented evaluation data, compare error and ranking-disagreement rates across relevant groups. Do not use protected attributes as ranking inputs. Small samples must be labelled inconclusive rather than presented as proof of fairness.

## Release gate

1. Source validation and the quality workflow pass.
2. Upload type, size, and retention controls are verified.
3. Every score exposes its job-related evidence and rubric weight.
4. No automatic rejection path exists.
5. Known limitations and the current evaluation snapshot are documented.

## Current evidence status

No reproducible benchmark is published in this repository yet. The next milestone is a versioned synthetic evaluation set and a repeatable reporting script. Until then, scoring output should be treated as experimental decision support.
