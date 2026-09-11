# Safe Domain Tracing Abstraction

## Context

Agent requests cross HTTP, tools, retrieval, model calls, validation, and optional mutation. Debugging needs causal traces, while prompts, user content, and credentials must remain protected.

## Problem

Directly calling one observability vendor from domain code couples business logic to that vendor. Free-form trace attributes can leak sensitive content, and exporter failures can turn a monitoring outage into an application outage.

## Solution

Keep domain code behind a small safe tracing API with stable span names and an explicit metadata allowlist.

```text
Domain Code
→ Safe Tracing API
→ Stable Span Schema
→ Metadata Allowlist
→ Exporter
```

Exporters may be Noop, local JSONL, OpenTelemetry, or another backend. Domain code should not need to know which one is enabled.

## Privacy

Do not record the following by default:

- Full prompts or raw responses
- User content or identifying fields
- Secrets, tokens, or credentials
- Connection strings and private endpoints

Use approved identifiers, status classes, durations, count fields, and redacted summaries instead.

## Reliability

Observability failure must not cause a business request to fail. Export asynchronously or best-effort where appropriate, isolate sink failures, and retain a safe Noop implementation.

## Domain Span Schema

Useful stable names include:

```text
request
agent
tool
retrieval
llm
parse
validation
mutation
```

The schema should describe business stages rather than vendor operations, so it remains useful during exporter migration.

## Current Limitation and Improvement Direction

This pattern was informed by a project where parse/schema failures were not yet fully separated from a model-provider span. Splitting `llm`, `parse`, `schema`, and `business validation` is a recommended improvement direction, not a claim that every source system already implements it.

## Trade-offs

An allowlist limits ad-hoc debugging fields and requires taxonomy governance. A safe abstraction can hide backend-specific features unless it exposes carefully selected extensions.

## Failure Modes

- Logging raw request/response content for convenience.
- Treating trace loss as a request failure.
- Unstable span names that prevent comparison.
- Collapsing several failure stages into one provider error.
- Missing spans around background work or transaction boundaries.

## Example

A request root span creates a trace ID. Nested `tool`, `retrieval`, and `validation` spans record only operation name, safe status, duration, and redacted error class; an OTLP exporter failure is ignored by the business path.

## Origin

Derived from engineering experience in GaitLogic Planner.

## Related Patterns

- [Structured Output Failure Boundary Debugging](../skills/debugging/structured-output-failure-boundary-debugging.md)
- [Successful Generation Misclassified as Model Unavailable](../cases/gaitlogic/successful-generation-misclassified-as-model-unavailable.md)

## Source Evidence

- `server/observability/tracing.py`
- `server/observability/schema.py`
- `server/observability/http.py`
- `server/observability/factory.py`
- `server/observability/sinks.py`
