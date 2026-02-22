# Reproducibility Guide: Deploying the Agent DNA

This guide transitions the BuildMedic project from a "Cool demo" to a "Reconstructible system" deployed on any Kibana instance.

## 5-Step Setup

### Step 1: Create Indices
Execute the index mappings inside Kibana Dev Tools to establish the schema.
- [`elastic/indices/buildmedic-logs.json`](elastic/indices/buildmedic-logs.json)
- [`elastic/indices/buildmedic-runbooks.json`](elastic/indices/buildmedic-runbooks.json)
- [`elastic/indices/buildmedic-history.json`](elastic/indices/buildmedic-history.json)

### Step 2: Seed Runbooks
Populate the policy store with the initial execution rules.
- Load [`elastic/runbooks/seed-runbooks.json`](elastic/runbooks/seed-runbooks.json) into `buildmedic-runbooks`.

### Step 3: Configure Agent
Reconstruct the Agent Builder inside Kibana.
- Configure the agent using [`agent/system-prompt.txt`](agent/system-prompt.txt).
- Attach the `buildmedic_runbook_search` tool mimicking [`agent/index-search-tool-config.json`](agent/index-search-tool-config.json).
- Enforce the JSON Schema from [`agent/output-schema.json`](agent/output-schema.json).

### Step 4: Inject Logs
Simulate CI/CD failures arriving.
- Post the synthetic logs from [`elastic/synthetic-logs/failure-simulation.json`](elastic/synthetic-logs/failure-simulation.json) into `buildmedic-logs`.

### Step 5: Test Classification
Open the Kibana Agent testing interface and trigger the pipeline.
- Input the errors injected from Step 4.
- Verify the Agent returns the correct JSON payload matching the configured `buildmedic-runbooks` policy.
