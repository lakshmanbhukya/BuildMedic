# Executor Simulation Workflow

Because Agent Builder outputs JSON recommendations by design (as a classifier), external logic is required to "close the loop" and physically interact with the CI/CD pipeline APIs.

## The Webhook / Script Contract

A lightweight external executor acts as the "Hands" of BuildMedic.

1. **Listen:** Receives the Agent's structured JSON output.
2. **Validate:** Ensures `tool_id` is not `null` and `failure_class` is recognized. If `tool_id` is `null`, abort and notify human operators.
3. **Execute:** Maps `tool_id` to an actual API script.
   - `buildmedic.scale` -> Trigger API to launch enlarged runner tags.
   - `buildmedic.retry` -> Trigger GitHub Actions API `POST /repos/{owner}/{repo}/actions/runs/{run_id}/rerun`
   - `buildmedic.rollback` -> Trigger deployment reversion script.
4. **Audit:** Upon successful or failed execution, write the outcome back to the `buildmedic-history` index.

## Local Hackathon Execution

During the hackathon, the external script is simulated by a manual mock demonstrating the handoff:

1. Obtain output from Kibana Agent.
2. Visually verify the JSON contains `"tool_id": "buildmedic.scale"`.
3. Explain that a standard web service / Elastic Workflow would parse this value.
4. Manually `POST` the [demo-audit.json](../elastic/history/demo-audit.json) payload back to Elasticsearch to prove the audit loop closes.
