# System Architecture Diagram — Internal Engineering Support Assistant

## Architecture Overview (4 Pillars + Failure Modes)

```mermaid
flowchart LR
    subgraph User_Boundary ["Client & Gateway Boundary"]
        UI[Web Chat / Slack UI] -->|"HTTPS Query + User Role"| GW[API Gateway & Auth]
    end

    subgraph Core_System ["Your System Boundary (Internal Control)"]
        GW -->|"Validated Request"| AGENT[1. Bounded Support Agent\nStep Limit: Max 4 Steps\nRead-Only Scope]
        
        %% Pillar 1: RAG
        AGENT -->|"Semantic + BM25 Hybrid Query"| RAG[(2. RAG Pipeline\nVector DB + Runbook Index)]
        RAG -->|"Top-5 Cited Chunks"| AGENT
        RAG -.->|"Failure 1: VDB Timeout / Empty\nFallback: BM25 Lexical Search\nor Refuse & Escalate"| FB1[Fallback: Lexical / Human Escalation]

        %% Pillar 2: MCP
        AGENT -->|"Standardized Tool Call"| MCP[3. MCP Server\nJira & Incident Tool Interface]
        MCP -->|"Structured Ticket JSON"| AGENT
        MCP -.->|"Failure 2: MCP / Jira 5xx\nFallback: Circuit Breaker + Cached Status"| FB2[Fallback: Circuit Breaker & Cache]

        %% Response & Pillar 4: Eval
        AGENT -->|"Cited Response + Confidence"| UI
        AGENT -.->|"Async Telemetry & Traces"| EVAL[(4. Eval Pipeline & Live Monitor\nFaithfulness, Relevance, Latency)]
        EVAL -->|"Trigger: Faithfulness < 0.85\nor Tool Error > 5%"| ROLLBACK[Auto-Rollback Kill-Switch\nReverts to Deterministic Search-Only]
    end

    subgraph External_Boundary ["Third-Party / External Services"]
        AGENT -->|"Prompt + Context"| LLM[Primary External LLM API]
        LLM -->|"Reasoning / Final Answer"| AGENT
        LLM -.->|"Failure 3: LLM 429 / Outage\nFallback: Secondary Model Failover\nor Direct Top-3 Runbook Links"| FB3[Fallback: Backup LLM / Raw Docs]

        MCP -->|"Scoped OAuth Read"| JIRA[External Jira / Incident API]
        JIRA -->|"Ticket Payload"| MCP
    end
```

## Pillar Design Notes

* **RAG Note (Why RAG over Long-Context Prompt Stuffing):** Our internal engineering runbooks, post-mortems, and SRE policies exceed 2,500 documents (~4M tokens) and update daily. Injecting the full corpus into a long-context window would violate our `< 4.0s` P95 latency budget, inflate per-query token costs by >20x, and degrade recall ("lost in the middle"). Hybrid RAG (dense vector + BM25) retrieves only the top-5 grounded chunks with exact section citations.
* **MCP Note (Why MCP over Direct Function Calling):** Engineering tools span Jira, PagerDuty, and internal service catalogs with different auth schemas. Exposing them via a standardized **Model Context Protocol (MCP)** server decouples tool schemas and RBAC enforcement from the agent runtime, allowing new read-only tools to be added or audited without redeploying the core agent.
* **Agent Note (Autonomy Level & Trade-off):** The agent operates at **Bounded Multi-Step Autonomy (Read-Only, Max 4 Steps)**—it can dynamically decide whether to query RAG, invoke an MCP ticket lookup, or combine both, then synthesize an answer. Full autonomous write-access (e.g., restarting services or closing Jira tickets) was rejected because an unverified action during a live outage carries high blast-radius risk, whereas a rigid single-step chain cannot handle queries requiring both runbook lookup and live ticket status.
* **Eval Note (Metrics & Strictness Matched to Risk):** Because incorrect runbook steps during an incident can cause downtime, strictness is set to **High** for factual grounding. Pre-launch ship gates require **Faithfulness ≥ 0.88**, **Answer Relevance ≥ 0.85**, **Tool Selection Accuracy ≥ 0.92**, and **P95 Latency ≤ 4.0s**; in production, if rolling Faithfulness drops below **0.85**, an automated kill-switch reverts traffic to search-only document links.
