# Agent Decision Flow (Confidence-Based Routing)

The system utilizes a linear Retrieval → Mapping → Recommendation Pipeline instead of a standard ReAct loop.

## Workflow

1. The Kibana Agent is invoked with the failure's `error_message`.
2. The agent executes the [`buildmedic_runbook_search` tool](../agent/index-search-tool-config.json) against the `buildmedic-runbooks` index.
3. The query uses ELSER-2 Semantic Search on the `symptom_description` field.
4. The highest semantic similarity match is evaluated against policy rules dictated by the [System Prompt](../agent/system-prompt.txt).

## Escalation Logic

The system enforces strict Confidence-based Routing Behaviour.

- **Threshold Passed:** The match score meets or exceeds the policy's `confidence_threshold` (e.g., > 0.8). The agent successfully routes to designated executor actions (e.g., `buildmedic.retry`).
- **Threshold Failed / Unknown Escalation:** If semantic match confidence falls below `0.75`, the system sets `tool_id: null` and `failure_class: "unknown"`. This prevents hallucinated infrastructure changes and initiates a fallback human-in-the-loop escalation.

## Continuous Learning

By externalizing the audit to `buildmedic-history`, outcomes can be evaluated later to tune `remediation_success_rate` and adjust confidence thresholds automatically for future runs.
