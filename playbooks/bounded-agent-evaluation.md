# Bounded Agent Evaluation with Explicit Denominators

## Use Case

Evaluate a structured agent without confusing deterministic regression coverage, real-provider behavior, applicability, and aggregate safety metrics.

## Steps

1. **Define Evaluation Goal.** State whether the suite measures contract regression, safety policy, retrieval quality, task completion, calibration, or comparison between variants.
2. **Define Fixtures.** Create versioned, reviewable fixtures. Separate public synthetic fixtures from any protected production-like data.
3. **Separate Execution Modes.** Use a fake provider for fast deterministic regressions and a real provider for behavior, latency, and variability evaluation. Do not report them as the same evidence.
4. **Define Applicability.** For every metric and fixture, record whether the metric applies before calculating a pass/fail.
5. **Define Numerator / Denominator.** Record `applicable`, `passed`, and `not_applicable` explicitly, with a plain-language definition of each.
6. **Execute.** Persist suite version, fixture hash, configuration hash, model version/identifier, run timestamp, and retry policy.
7. **Validate Metric Invariants.** Check every aggregate before publication.
8. **Analyze Failure Cases.** Keep safe, redacted samples for false positives, false global blocks, hallucinations, authorization failures, and invalid structured output.
9. **Compare Variants.** Hold fixtures and scoring definitions constant; label changes in prompt, tools, retrieval, model, and policy.
10. **Report Limitations.** Describe sample construction, stochastic variation, holdout status, data drift, and what the metric does not prove.

## Metric Invariant

```text
0 <= passed <= applicable
```

When `applicable == 0`, do not add a “vacuous pass” to an aggregate numerator. Preserve all three states:

```text
applicable
passed
not_applicable
```

Use a separate display convention such as `N/A` for an inapplicable metric.

## Required Skills

- Fixture design and versioning
- Deterministic test-double design
- Safe real-provider execution
- Metric definition and invariant checks
- Failure analysis and ablation methodology

## Failure Handling

- Provider outage: record separately from model-quality failure.
- Fixture/scorer defect: invalidate affected aggregate claims until repaired.
- Flaky real-provider outcome: use repeated runs and report variation.
- Inapplicable metric: retain `not_applicable`; do not convert it into a pass.
- Possible regression-dataset overfitting: maintain a holdout set and periodically refresh scenarios.

## Acceptance

- Each report identifies fixture, configuration, and model versions.
- Deterministic and real-provider results are visibly separate.
- Every ratio satisfies its invariant and has a stated denominator.
- The report includes representative failure samples and false-positive/false-global-block analysis where relevant.
- Conclusions state limitations and do not imply production accuracy without production evidence.

## Origin

Derived from an evaluation aggregation bug found during a real Agent project audit. Specific project metrics and fixtures are intentionally omitted.

## Related Skills and Patterns

- [Structured Output Failure Boundary Debugging](../skills/debugging/structured-output-failure-boundary-debugging.md)
- [Validation Over Trust](../principles/validation-over-trust.md)
- [Safe Domain Tracing Abstraction](../patterns/safe-domain-tracing.md)

## Source Evidence

- `evaluation/coach_agent/cases_v1.jsonl`
- `server/agent/evaluation/runner.py`
- `server/agent/competition_ablation/scorer.py`
- `docs/evaluation/competition-ablation-v1/results/full.json`
