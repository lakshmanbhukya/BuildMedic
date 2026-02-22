# BuildMedic

## Problem Statement
CI/CD failures cost engineering teams hours of debugging. Mean Time To Remediate (MTTR) is too high because human engineers must read scattered logs, guess the root cause, manually trigger fixes, and track outcomes manually across disconnected systems. Current autonomous agents struggle in CI/CD environments because they attempt to "reason" about arbitrary log text, leading to unpredictable, un-auditable behaviors and hallucinated API calls that violate production safety boundaries.

## Solution Overview
BuildMedic is a Semantic CI/CD Failure Router built natively inside the Elasticsearch Kibana Agent Builder. It is a deterministic decision engine that automatically maps pipeline failure logs directly to prescribed remediation workflows. Instead of acting as a generalized SRE simulation, BuildMedic operates as a strict classification agent. It reads failure logs, utilizes semantic search to find the closest matching remediation runbook, validates confidence thresholds, and outputs a structured JSON command triggering an external execution layer.

## Design Philosophy
BuildMedic enforces the **Mental Model Shift (Reasoning → Deterministic Routing)**. Moving away from the unpredictable `Diagnose → Reason → Plan → Act` loop, BuildMedic behaves entirely as a predictable pipeline: `Log Failure → Classify Failure → Map To Tool → Execute Workflow`.

This guarantees:
- **Safety:** The agent has zero direct write access to the pipeline. It only outputs deterministic recommendations.
- **Reliability:** Semantic search provides predictable, high-accuracy mapping of novel failure strings to established rules.
- **Auditability:** Every input and decision maps clearly to an explicit execution trigger and is logged indefinitely.
- **MTTR Reduction:** Automatic classification completely eliminates manual root-cause discovery time for common failure classes.

### Repository Structure Note

BuildMedic is implemented using Elasticsearch Agent Builder within Kibana.

As a configuration-driven agent system, its runtime logic is defined through:
- Elasticsearch index mappings
- semantic policy documents
- agent system instructions
- tool configuration
- structured output contracts

This repository contains the complete Infrastructure-as-Configuration required to reproduce the BuildMedic agent environment inside any Elastic deployment.

## System Architecture

The architecture enforces strict decoupling between data ingestion, agent logic, and execution layers.

### Control Flow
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
Agent → Returns Structured JSON (No chatter)
   │
   └─ Format: { "tool_id": "...", "confidence": 0.0 }

[6. Execution] (The "Hands")
External Script / Webhook → Reads JSON → Calls CI/CD API
   │
   └─ Logs result to buildmedic-history
```

- **Ingestion Layer:** Captures raw CI/CD failures via Elasticsearch Ingest API.
- **Semantic Policy Engine:** Retains failure classes and symptom descriptions mapping to specific tool IDs.
- **Agent Decision Engine:** Kibana-hosted classifier comparing incoming logs to policies via `semantic_text` vector similarity.
- **Action Recommendation Layer:** Enforces strict, JSON-only outputs defining the required action.
- **External Executor Simulation:** An external script/webhook that listens for JSON payloads and touches the actual specific CI/CD APIs.
- **Audit & Memory Layer (Stateless Agent Memory Simulation):** Since Kibana Agents are stateless, state and outcomes are externalized into an explicit `buildmedic-history` index to fake continuous agent memory.

## Data Layer

The foundation relies on three Elasticsearch Index Structures to manage flow strictly:

### 1. buildmedic-logs
The ingestion target for CI/CD failures.
```json
PUT buildmedic-logs
{
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" },
      "run_id": { "type": "keyword" },
      "failure_stage": { "type": "keyword" },
      "error_message": { 
        "type": "semantic_text",
        "inference_id": ".elser-2-elastic" 
      },
      "log_raw": { "type": "text" },
      "failure_type": { "type": "keyword" }
    }
  }
}
```

### 2. buildmedic-runbooks
The Failure Classification Policy Store (The Brain).
```json
PUT buildmedic-runbooks
{
  "mappings": {
    "properties": {
      "symptom_description": { 
        "type": "semantic_text",
        "inference_id": ".elser-2-elastic" 
      },
      "failure_class": { "type": "keyword" },
      "tool_id": { "type": "keyword" },
      "confidence_threshold": { "type": "float" },
      "remediation_success_rate": { "type": "float" }
    }
  }
}
```

### 3. buildmedic-history
The simulation of agent memory and system decision audit layer.
```json
PUT buildmedic-history
{
  "mappings": {
    "properties": {
      "run_id": { "type": "keyword" },
      "previous_action": { "type": "keyword" },
      "remediation_attempt_count": { "type": "integer" },
      "status": { "type": "keyword" },
      "timestamp": { "type": "date" },
      "agent_output": { "type": "object" }
    }
  }
}
```

## Semantic Policy Engine

The policy engine replaces rigid heuristics with semantic matching, using the `semantic_text` field powered by the ELSER-2 inference model to comprehend variations in error messages without requiring exact keyword overlaps.

### Inference Endpoint Configuration
```json
PUT _inference/sparse_embedding/buildmedic_inference
{
  "service": "elser",
  "service_settings": {
    "num_allocations": 1,
    "num_threads": 1
  }
}
```

### Runbook Policy Store Design & Seeding Strategy
Policies map a `symptom_description` to a target `failure_class` and explicit `tool_id`:

**Infra Exhaustion Policy:**
```json
POST buildmedic-runbooks/_doc
{
  "symptom_description": "no space left on device during docker build or container layer registration",
  "failure_class": "infra",
  "tool_id": "buildmedic.scale",
  "confidence_threshold": 0.85,
  "remediation_success_rate": 0.92
}
```

**Transient Network Policy:**
```json
POST buildmedic-runbooks/_doc
{
  "symptom_description": "npm install timeout or network connection failed during dependency installation",
  "failure_class": "transient",
  "tool_id": "buildmedic.retry",
  "confidence_threshold": 0.80,
  "remediation_success_rate": 0.88
}
```

**Regression Policy:**
```json
POST buildmedic-runbooks/_doc
{
  "symptom_description": "container image incompatible with runtime or version mismatch after deployment",
  "failure_class": "regression",
  "tool_id": "buildmedic.rollback",
  "confidence_threshold": 0.90,
  "remediation_success_rate": 0.95
}
```

## Agent Configuration
The Kibana Agent is configured explicitly as a classifier, not an executor.

### Agent Builder Tool Configuration (Index Search Tool)
Provides automated DSL query generation granting the agent read access to policies.
* **Tool Name / ID:** `buildmedic_runbook_search`
* **Target Pattern:** `buildmedic-runbooks`
* **Row Limit:** `5`
* **Description:** `Searches CI/CD failure runbooks to match error symptoms with remediation tools. Use this to find the appropriate failure_class and tool_id for any given error message.`
* **Custom Instructions:** `Always search using the 'symptom_description' field. Return the top matching runbooks with their failure_class, tool_id, and confidence_threshold. Prioritize matches with high semantic similarity.`

### System Prompt Logic
The following agent instructions mandate structured decision-making and suppress generative text:

```text
You are BuildMedic, a CI/CD Failure Classification Engine.

YOUR GOAL:
Classify incoming failure messages by matching them against the 'buildmedic-runbooks' index.

YOUR PROCESS:
1. Receive an error message from the user.
2. Search the 'buildmedic-runbooks' index using semantic search on the 'symptom_description' field.
3. Find the best matching runbook based on semantic similarity.
4. Check if the match score implies high confidence (typically > 0.8).

YOUR OUTPUT:
You must output ONLY valid JSON. No markdown, no explanations, no text outside the JSON.

JSON Schema:
{
  "failure_class": "infra|transient|regression|auth|unknown",
  "tool_id": "buildmedic.scale|buildmedic.retry|buildmedic.rollback|null",
  "confidence": 0.0-1.0,
  "matched_symptom": "exact text from runbook"
}

RULES:
- If no match exceeds 0.75 confidence, set tool_id to null and failure_class to "unknown".
- Do not call tools yourself. Output JSON only.
- Do not apologize or explain your reasoning.
```

## Classification Workflow
The system utilizes a linear Retrieval → Mapping → Recommendation Pipeline:
1. `buildmedic-logs` receives the CI/CD failure payload.
2. The agent is invoked with the failure's `error_message`.
3. The agent searches `buildmedic-runbooks` (Semantic Search on `symptom_description` + optional Keyword filtering).
4. The highest semantic similarity match is evaluated against policy rules.
5. The agent issues the structured action recommendation to external layers.

## Confidence Routing Logic
The system enforces strict Confidence-based Routing Behaviour. 
- During Failure Classification Strategy evaluation, the calculated semantic match score is compared directly against the policy's minimum `confidence_threshold`.
- Matches passing the threshold successfully route to designated executor actions (e.g., `buildmedic.retry`).
- **Unknown Failure Escalation Logic:** By explicit instruction, if a semantic match confidence falls below `0.75`, the system sets `tool_id: null` and `failure_class: "unknown"`. This initiates a fallback human-in-the-loop escalation rather than risking a hallucinated, inappropriate remediation.

## Synthetic Failure Simulation
To validate routing rules reliably, realistic synthetic CI/CD log injection populates the cluster with mock failure scenarios.

### Infra Failure Example
```json
POST buildmedic-logs/_doc
{
  "timestamp": "2026-02-22T09:15:23Z",
  "run_id": "gha-build-7821",
  "failure_stage": "build",
  "error_message": "docker build failed: write error: no space left on device",
  "log_raw": "[2026-02-22T09:15:20Z] Step 3/7: RUN npm ci\n[ERROR] write error: no space left on device\n[ERROR] failed to register layer sha256:a1b2c3",
  "failure_type": "infra"
}
```

### Transient Failure Example
```json
POST buildmedic-logs/_doc
{
  "timestamp": "2026-02-22T11:03:45Z",
  "run_id": "gl-deploy-3301",
  "failure_stage": "install",
  "error_message": "npm ERR! errno ETIMEDOUT: request to https://registry.npmjs.org failed",
  "log_raw": "[WARN] Retrying npm install (attempt 2/3)\n[ERROR] ETIMEDOUT: registry.npmjs.org\n[ERROR] dependency resolution failed",
  "failure_type": "transient"
}
```

## Decision Audit Trail
The `buildmedic-history` Audit Trail Design captures exact inputs, recommended outputs, reasoning, and final resolution. This guarantees the decision lifecycle is entirely observable, permitting later evaluation of decisions on individual events.

Example History Entry post-Action:
```json
POST buildmedic-history/_doc
{
  "run_id": "gha-build-7821",
  "previous_action": "none",
  "remediation_attempt_count": 1,
  "status": "remediation_triggered",
  "timestamp": "2026-02-22T09:16:00Z",
  "agent_output": {
    "failure_class": "infra",
    "tool_id": "buildmedic.scale",
    "confidence": 0.91,
    "matched_symptom": "no space left on device during docker build or container layer registration"
  }
}
```

## Demo Walkthrough
### End-to-End Runtime Flow & Hackathon Demo Execution Flow
1. **The Ingestion:** View the Kibana Discover interface over `buildmedic-logs` showing an incoming synthetic error (`"error: no space left on device"`).
2. **The Request:** Initiate an Agent Interaction via test panel:
   *Demo Input:* 
   ```text
   Analyze this error: failed to register layer: no space left on device
   ```
3. **The Recommendation:** The agent returns JSON Schema Enforcement matching the closest target:
   *Expected Output:*
   ```json
   {
     "failure_class": "infra",
     "tool_id": "buildmedic.scale",
     "confidence": 0.89,
     "matched_symptom": "no space left on device during docker build or container layer registration"
   }
   ```
4. **The Audit:** Navigate to the `buildmedic-history` data view recording the success. 

### Judge Question Handling Strategy
If questioned: "What if the agent makes a wrong classification?"
*Response:* "BuildMedic never executes directly. It outputs a recommendation. A workflow engine validates confidence thresholds and can route low-confidence matches to human approval. Every decision is logged to `buildmedic-history`, enabling targeted retrains based on actual outcomes."

## Observability & Metrics
Kibana Discover Usage connects directly with Data Views Configuration (for `buildmedic-logs`, `buildmedic-runbooks`, `buildmedic-history`) granting visibility to operators without requiring direct Elasticsearch querying.
By calculating the delta between incoming log timestamp and history success markers, the system guarantees explicit MTTR Tracking Capability. A Failure Feedback Loop Architecture tracks pipeline efficiency over time visually via Kibana dashboards.

## Extensibility
Adding new remediation responses implies Policy Extensibility via Runbook Insertion without deploying new code. New symptoms easily augment the model:
```json
POST buildmedic-runbooks/_doc
{
  "symptom_description": "authentication denied or access refused to container registry or artifact repository",
  "failure_class": "auth",
  "tool_id": "buildmedic.retry",
  "confidence_threshold": 0.80,
  "remediation_success_rate": 0.70
}
```

## Real vs Mocked Components
Hackathon scope bounds the demonstration to prove core intelligence:
- **REAL:** Elasticsearch indices, ELSER-2 inference + `semantic_text` execution, Kibana Agent Builder policy prompt, Runbook semantic classification, confidence gating routing rules.
- **MOCKED:** Initial pipeline static POST ingestion (no true GH Action Hook), workflow executor script (API call execution simulation), and history manual POST action completions.

## Productionization Path
Deploying BuildMedic to live execution environments requires trivial infrastructure additions to connect the "hands" to the "brain":
1. Bridge GitHub/GitLab webhook streams natively into Elasticsearch Ingest API.
2. Connect external executors (Node.js, Elastic Workflows, automation scripts) to process JSON recommendations.
3. Establish executor scripts to trigger `buildmedic.retry` (re-running GitHub action), `buildmedic.scale` (launching enlarged runner tags), and `buildmedic.rollback` logic, concluding with live automated write-backs to `buildmedic-history`.

## Future Enhancements
- **Future Adaptive Learning:** Continuously tuning inference based on historical `remediation_success_rate`. High-success `tool_id` pairs automatically relax threshold conditions; failure repetitions immediately invoke stricter escalation configurations.
- **Multi-step Fallbacks:** Native logic progression paths (e.g., executing a `retry` leading immediately into a `rollback` fallback if failure state persists across successive executions.)
- **Human-in-the-Loop Webhooks:** Strict Slack/Teams approval integrations for edge cases triggering below the required internal classification threshold logic.
