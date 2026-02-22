# BuildMedic System Architecture

BuildMedic enforces strict decoupling between data ingestion, agent logic, and execution layers.

### Overview

1. **Ingestion Layer ([`buildmedic-logs`](../elastic/indices/buildmedic-logs.json)):** Captures raw CI/CD failures via Elasticsearch Ingest API.
2. **Semantic Policy Engine ([`buildmedic-runbooks`](../elastic/indices/buildmedic-runbooks.json)):** Retains failure classes and symptom descriptions mapping to specific tool IDs.
3. **Agent Decision Engine ([`agent/`](../agent/)):** Kibana-hosted classifier comparing incoming logs to policies via `semantic_text` vector similarity.
4. **External Executor Simulation ([`workflows/`](../workflows/)):** An external script/webhook that listens for JSON payloads.
5. **Audit Layer ([`buildmedic-history`](../elastic/indices/buildmedic-history.json)):** Externalized index to fake continuous agent memory.

### Control Flow Diagram

```text
[1. Ingestion]
CI/CD Log → Elasticsearch Ingest API → buildmedic-logs index
   │
   └─ Field: error_message (semantic_text)

[2. Trigger]
User Query ("Analyze run-101") OR Watcher Alert
   │
   └─ Triggers: Elastic Agent

[3. Retrieval] (The "Brain")
Agent → Searches buildmedic-runbooks index
   │
   └─ Query: Semantic match on error_message vs symptom_description
   └─ Filter: keyword match on failure_stage (optional)

[4. Classification] (The "Decision")
Agent → Compares search results against confidence_threshold
   │
   └─ If match > threshold → Select tool_id
   └─ If no match → Return null

[5. Output] (The "Command")
Agent → Returns Structured JSON
   │
   └─ Format: { "failure_class": "...", "tool_id": "...", "confidence": 0.0, "matched_symptom": "..." }

[6. Execution] (The "Hands")
External Script / Webhook → Reads JSON → Calls CI/CD API
   │
   └─ Logs result to buildmedic-history
```
