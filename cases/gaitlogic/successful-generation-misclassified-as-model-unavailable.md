# Successful Generation Misclassified as Model Unavailable

> Status: Identified / Not Yet Fully Remediated

## Context

This anonymized case concerns an OpenAI-compatible provider used by a structured agent. The application asks for a structured response and can return a safe fallback when it cannot produce one.

## Symptom

The provider returns HTTP 200 and generated content, but the UI reports that the model is unavailable.

## Expected

The system should preserve the first failed boundary: malformed JSON should be a `ParseError`; a contract mismatch should be a `SchemaValidationError`; a policy or fact violation should be a `BusinessValidationError`.

## Actual

The response parser identifies invalid structured output. Internal handling distinguishes some validation states, but outer provider tracing and public status mapping collapse non-successful final results into a provider-failed presentation. The user may receive a safe fallback accompanied by misleading availability language.

## Root Cause

Transport, generation, parsing, schema validation, and business validation did not have fully independent error carriers and public mappings. A final fallback status overwrote the causal meaning of an earlier parse or validation error.

## Wrong Assumption

“If the final structured result is unavailable, the provider must be unavailable.” Provider availability and structured-output validity are separate facts.

## Fix Direction

Introduce stage-specific errors and spans for transport, provider HTTP, generation, parse, schema validation, and business validation. Preserve the first failed stage through service and UI mapping. Keep retry limited to documented transient categories; allow all three validation cases to share a safe fallback without sharing a root-cause taxonomy.

## Verification Plan

### Case A: HTTP 200 + Invalid JSON

Expected result: `ParseError`.

### Case B: HTTP 200 + Valid JSON + Schema Mismatch

Expected result: `SchemaValidationError`.

### Case C: HTTP 200 + Valid Schema + Business Rule Violation

Expected result: `BusinessValidationError`.

For all cases, assert a safe fallback when configured, distinct trace stage/error class, correct UI wording, no raw model content in observability data, and no inappropriate provider retry.

## General Lesson

The first real failure boundary determines root-cause classification. A common fallback response is a user-experience decision; it must not erase diagnostic truth.

## Reusable Skill

[Structured Output Failure Boundary Debugging](../../skills/debugging/structured-output-failure-boundary-debugging.md)

## Origin

Derived from engineering experience in GaitLogic Planner; project-specific configuration and content have been removed.

## Source Evidence

- `server/agent/providers/openai_compatible.py`
- `server/agent/orchestrator.py`
- `server/services/coach_agent_query_service.py`
- `web/src/utils/coachAgentDisplay.ts`
