# Judge Q&A Handling Strategy

### Q: "What if the agent makes a wrong classification?"
**Response:** "BuildMedic never executes directly. It outputs a recommendation. A workflow engine validates confidence thresholds and can route low-confidence matches to human approval. Every decision is logged to `buildmedic-history`, enabling targeted retrains based on actual outcomes."

### Q: "Why not just use a standard LLM call instead of Agent Builder?"
**Response:** "Because Agent Builder provides an Enterprise-grade secure runtime. Standard LLMs hallucinate code changes or execute dangerous terminal commands. By enforcing structured tool configs and semantic matching on internal indices, we restrict the Agent to deterministic routing."

### Q: "How does this scale across thousands of failures?"
**Response:** "By leveraging Elasticsearch's native `semantic_text` mapping and ELSER-2. The nearest neighbor vector search handles the heavy lifting instantly. The Agent solely orchestrates the rule execution layer, meaning scaling is handled by Elasticsearch's search infrastructure, not expensive, blocking LLM generation."
