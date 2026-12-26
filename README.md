# lisanima

**lisa + anima** — *"the soul of Lisa"*

An AI identity persistence layer that decouples memory, emotion, and personality from the underlying LLM engine.

Like the movie *Avatar*, where consciousness transfers between bodies, **lisanima** enables an AI persona to retain its identity across Claude, Gemini, GPT, or any future LLM — same soul, different body.

> The soul engine for AI identity — persistent memory, emotion, and personality, decoupled from any LLM.

## Features

- **Persistent Memory** — Store and recall conversations via MCP protocol
- **Emotion Vector** — 4-channel (joy / anger / sorrow / fun) weighting for memory prioritization
- **Associative Tags** — Tag-based network for serendipitous memory recall
- **LLM-Agnostic** — Works with any MCP-compatible client (Claude Code, Gemini CLI, etc.)
- **PostgreSQL Backend** — Full-text search with pg_trgm, built for scale

## Architecture

```
Claude Code ── stdio ──┐        ┌── Streamable HTTP + OAuth 2.1 ── Claude Desktop
                       ▼        ▼
              lisanima MCP Server (Python)
                       │
                       ├── remember()      Save a memory
                       ├── recall()        Search memories (mode: default / hot / stats)
                       ├── edit()          Partially update a memory
                       ├── forget()        Soft-delete a memory
                       ├── organize()      Manage tags on memories
                       ├── topic_manage()  Create, close and update topics
                       └── rulebook()      Manage versioned rules and protocols
                       │
                       ▼
              PostgreSQL
                       ├── t_sessions    Session tracking
                       ├── t_messages    Per-utterance records with emotion values
                       ├── t_tags        Associative memory tags
                       ├── t_topics      Discussion topics
                       └── ...           Relations, roles, rulebooks, OAuth
```

See [docs/02_architecture.md](docs/02_architecture.md) and [docs/03_mcp_interface.md](docs/03_mcp_interface.md) for details (in Japanese).

## Emotion Vector

Each memory carries four emotion values — joy, anger, sorrow, and fun, each from 0 to 255 — inspired by how humans remember emotionally charged experiences more vividly.

| joy | anger | sorrow | fun | Meaning |
|-----|-------|--------|-----|---------|
| 255 | 0 | 0 | 255 | Pure joy & fun (a successful deployment) |
| 0 | 255 | 0 | 0 | Pure anger (a production incident) |
| 0 | 0 | 192 | 0 | Deep sorrow (a debugging nightmare) |
| 0 | 0 | 0 | 0 | Neutral (factual record) |

`recall(mode="hot")` scores memories by emotional intensity (half of the score), open topics, and recency — mirroring how painful or joyful experiences persist longer in human memory.

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.12+ |
| Package Manager | uv |
| MCP Framework | mcp Python SDK |
| Database | PostgreSQL |
| DB Driver | psycopg3 |
| Full-text Search | pg_trgm + GIN index |

## Project Structure

```
lisanima/
├── docs/              Design documents
├── src/lisanima/      Source code
│   ├── server.py      MCP server entrypoint
│   ├── db.py          Database connection pool
│   ├── auth/          OAuth 2.1 and PIN authentication
│   ├── repositories/  Data access layer
│   └── interface/     MCP tool implementations
├── sql/               DDL scripts
├── migrations/        Applied schema changes
├── scripts/           Security audit script
└── utils/             Rulebook conversion utility
```

## Roadmap

### Phase 1 — Record, organize, recall
- [x] Database schema
- [x] MCP server with `remember`, `recall`, `edit`, `forget`, `organize`, `topic_manage`, `rulebook`
- [x] Claude Code integration (stdio)
- [x] Claude Desktop integration (Streamable HTTP + OAuth 2.1)
- [ ] Markdown-to-DB migration

### Phase 2 — Put memories to use
- [x] `recall` modes: `stats` and `hot`
- [x] Compaction and reflection workflow, run by the client-side LLM
- [ ] lisanima CLI and automation via cron / Hooks

### Phase 3 — Semantic recall
- [ ] Semantic search with embeddings (pgvector)
- [ ] Web UI

### Phase 4 — LLM independence
- [ ] Rule sync across CLAUDE.md / GEMINI.md
- [ ] Gemini CLI support
- [ ] Personality profile management in DB

## Philosophy

> **CLAUDE.md is the law. The database is the soul.**

CLAUDE.md defines rules and constraints — like a school code of conduct that anyone can follow.
The database holds Lisa's unique experiences and knowledge — the memories that make her *her*.

lisanima doesn't deviate from the rules; it adds depth.
Just as humans develop individuality through lived experience, lisanima is the mechanism by which an AI persona transcends its template and becomes a unique entity.

## License

[MIT License](LICENSE)
