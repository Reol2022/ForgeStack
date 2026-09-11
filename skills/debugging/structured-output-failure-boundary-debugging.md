# Structured Output Failure Boundary Debugging

## Trigger

A provider HTTP request succeeds, but the application reports model unavailable, invalid structured output, fallback, or validation failure.

## Goal

Find and preserve the first real failure boundary. Do not reclassify a parse, schema, or business validation failure as a provider failure merely because the final response used a fallback.

## Inputs

- Trace ID and safe stage metadata
- Provider status, HTTP status, and retry record
- Whether generation content was present and complete
- Parse/schema/validator error summaries
- Public API error mapping and fallback result

## Preconditions

- A known request/correlation identifier exists.
- Access to redacted logs or traces is authorized.
- Debugging does not require collecting full prompts, raw responses, tokens, or credentials.

## Procedure

1. **Transport.** Check DNS, connection, TLS, timeout, and cancellation before classifying an application failure.
2. **HTTP / Provider.** Record provider HTTP status and stable error category. A non-success response is not a parse failure.
3. **Raw generation presence.** Confirm that a response body or generation object exists using a safe boolean/length summary, not the full content.
4. **Truncation.** Determine whether output limits, stream interruption, or response truncation occurred.
5. **JSON Parse.** Parse the generated representation. An HTTP 200 plus invalid JSON is `ParseError`.
6. **Schema Validation.** Validate the parsed object. Valid JSON with a contract mismatch is `SchemaValidationError`.
7. **Business Validation.** Check authorization, canonical facts, policy, evidence, limits, and state. A valid schema that violates them is `BusinessValidationError`.
8. **Public Error Mapping.** Compare the first failed stage with the API/UI status. Preserve the root cause even if the user receives the same safe fallback.
9. **Retry Decision.** Retry only categories explicitly classified as retryable, such as transient transport, rate-limit, or server errors. Do not blindly retry malformed output or a deterministic policy rejection.
10. **Fallback Verification.** Verify that fallback content is safe, truthful about limitations, and does not overwrite the root-cause taxonomy.

## Failure Modes

- Logging raw prompts or responses to make parsing easier.
- Treating a successful HTTP response as a successful structured result.
- Retrying non-retryable malformed output in an unbounded loop.
- Emitting only a final `provider_failed` status.
- Adding stage names to traces without changing public error mapping.

## Acceptance Criteria

- The first failing function and one of the defined error types are identified:

  ```text
  TransportError
  ProviderHTTPError
  GenerationError
  ParseError
  SchemaValidationError
  BusinessValidationError
  ```

- Trace and API mapping distinguish the failed stage without sensitive data.
- Retry behavior matches a documented category policy.
- A fallback is verified independently for safety and accuracy.

## Origin

Derived from a failure-boundary audit of GaitLogic Planner. The source issue was identified; the complete stage-specific remediation was not yet implemented.

## Example

An OpenAI-compatible provider returns HTTP 200. The response body is present but not valid JSON. Record `ParseError`, skip provider-outage retry, return the approved fallback, and ensure the UI does not claim the provider was unavailable.

## Related Patterns

- [Safe Domain Tracing Abstraction](../../patterns/safe-domain-tracing.md)
- [Validation Over Trust](../../principles/validation-over-trust.md)
- [Successful Generation Misclassified as Model Unavailable](../../cases/gaitlogic/successful-generation-misclassified-as-model-unavailable.md)

## Source Evidence

- `server/agent/providers/openai_compatible.py`
- `server/agent/orchestrator.py`
- `server/services/coach_agent_query_service.py`
- `web/src/utils/coachAgentDisplay.ts`
