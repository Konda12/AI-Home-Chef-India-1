# Architecture

```text
Streamlit customer UI
  ├── Ingredient parser + alias normalizer
  ├── Recipe discovery and explainable ranking
  ├── Recipe studio / cooking checklist
  ├── Saved recipes / meal planner / shopping list
  └── Chef support request workflow
           |
           v
       SQLite database
  ├── favorites
  ├── chef_requests
  └── chefs (review status)

recipes.json = curated recipe knowledge base
```

## Production extension points
- Replace the local catalogue with PostgreSQL-backed, expert-reviewed recipe records.
- Add an LLM provider behind a server-side service with structured output validation and safety policy.
- Add speech-to-text and text-to-speech adapters for supported Indian languages.
- Add authenticated chef accounts, credential verification, availability and secure chat.
- Add role-based access, audit logs, rate limiting, backups and monitoring.
