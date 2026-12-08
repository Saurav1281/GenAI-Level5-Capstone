# Evaluation Plan — Internal Engineering Support Assistant

## 1. Offline Evaluation (Pre-Release Golden Dataset)
* **Golden Dataset Composition (200 Curated Test Cases):**
  * **80 Single-Hop RAG Queries:** Direct runbook and architecture policy questions with annotated ground-truth document chunks.
  * **60 Multi-Hop RAG + MCP Tool Queries:** Incident scenarios requiring both a live Jira/incident lookup via MCP and remediation steps from runbooks.
  * **35 Adversarial & Edge-Case Prompts:** Stale/conflicting runbooks, indirect prompt injections embedded inside mock Jira tickets, and ambiguous service names.
  * **25 Out-of-Domain / Unanswerable Queries:** Questions with no supporting documentation to verify strict abstention and `#eng-help` escalation.
* **Offline Metrics & Ship Gates (Must Pass 100% of Gates to Deploy):**
  * **Faithfulness (Groundedness):** **≥ 0.88** (LLM-as-a-Judge NLI verification against retrieved chunks/tool JSON; zero unsupported remediation commands).
  * **Answer Relevance:** **≥ 0.85** (semantic alignment between user query and final response).
  * **Retrieval Recall@5:** **≥ 0.90** (expected canonical runbook chunk appears in top-5 hybrid results).
  * **MCP Tool Selection & Argument Accuracy:** **≥ 0.92** (exact match on tool name and OAuth-scoped parameters).
  * **Abstention Accuracy on Unanswerable Set:** **≥ 0.95** (refuses to hallucinate when evidence is absent).
  * **P95 End-to-End Latency:** **≤ 4.0s** and **Average Cost ≤ $0.015/query**.

## 2. Online Evaluation (Production Monitoring & Rollback Triggers)
* **Live Production Signals Tracked:**
  * **Async Trace Sampling (20% of traffic, 100% of incident-tagged queries):** Automated judge scores Faithfulness and Citation Validity asynchronously within 60 seconds of response delivery.
  * **Deterministic Guardrail Telemetry (100% of traffic):** Tracks MCP 5xx error rates, agent step-count distribution (alerting if >10% hit the 4-step cap), P50/P95 latency, and per-query token cost.
  * **Explicit & Implicit User Feedback:** Thumbs-up/down ratings on Slack/Web UI plus 15-minute post-query `#eng-help` escalation rate.
* **Automated Alert & Kill-Switch Triggers:**
  * **Critical Rollback Trigger:** Rolling 10-minute **Faithfulness < 0.85** OR **MCP/Tool Error Rate > 5%** automatically trips the feature-flag kill-switch, reverting traffic to deterministic search-only runbook links and paging the on-call AI engineer.
  * **Warning Drift Alert:** Rolling 24-hour **P95 Latency > 4.0s**, **Abstention Rate spike > +15%**, or **Cost > $0.015/query** triggers a Slack engineering alert for index/prompt inspection.

## 3. CI/CD Regression Plan (Gating Prompt, Model & Index Updates)
* **Trigger Events:** Any pull request modifying system prompts, LLM model versions, MCP tool schemas, chunking/embedding pipelines, or agent step limits.
* **Automated CI Pipeline Stages:**
  1. **Unit & Schema Validation:** Verifies MCP tool JSON schemas, RBAC scope checks, and XML prompt-injection delimiters (`<tool_output>`).
  2. **Golden Set Shadow Run:** Executes all 200 golden test cases against the candidate build and compares scores against the current production baseline.
  3. **Hard Release Gate:** Blocks merge/deployment if any ship threshold drops below target (**Faithfulness < 0.88**, **Tool Accuracy < 0.92**, **P95 Latency > 4.0s**) or if any single safety/injection test case fails.
  4. **Canary Rollout:** Approved changes deploy to **10% canary traffic for 2 hours** under live online eval monitoring before promoting to 100%.
