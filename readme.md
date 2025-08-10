Client app (UI or API call) submits a task to the Supervisor Node.
Supervisor authenticates and validates via policy engine, logs to checkpoint store.
Supervisor decides which nodes to invoke (Researcher -> Tool -> Quality -> Writer pattern).
Researcher may call external APIs or MCP server connectors to fetch facts or run crawlers.
Data fetched may be embedded and stored in vector DB; LLM embedding service used for vectorization.
Chat completions invoked via LLM Platform for synthesis.
Quality Node validates and either accepts or routes to human review.
Writer Node formats final output and Supervisor saves result to Checkpoint Store.
Audit logs and query history stored for observability.
