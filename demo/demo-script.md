# Hackathon Demo Execution Flow

## 1. The Ingestion
**Action:** View the Kibana Discover interface over the `buildmedic-logs` data view.
**Talking Point:** "Here we see an incoming synthetic error from our CI/CD pipeline: `error: no space left on device`."

## 2. The Request
**Action:** Open the Agent test panel and input the following query:
```text
Analyze this error: failed to register layer: no space left on device
```
**Talking Point:** "Instead of parsing arbitrary strings, the BuildMedic agent reads this and performs a semantic search against our runbooks index."

## 3. The Recommendation
**Action:** Execute the query and display the Agent's structured JSON output.
*Expected Output:*
```json
{
  "failure_class": "infra",
  "tool_id": "buildmedic.scale",
  "confidence": 0.89,
  "matched_symptom": "no space left on device during docker build or container layer registration"
}
```
**Talking Point:** "The Agent guarantees structured JSON Schema Enforcement. It matched the symptom with high confidence, selecting the `buildmedic.scale` tool without hallucinating any commands."

## 4. The Audit
**Action:** Navigate to the `buildmedic-history` data view.
**Talking Point:** "This recommendation is shipped to our external executor, and the final result is strictly audited here, giving us an observable, closed-loop resolution system."
