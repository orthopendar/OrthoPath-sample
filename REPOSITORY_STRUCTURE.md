# OrthoPath — Repository Structure (Overview)

**System:** OrthoPath  
**Author:** Dr. Ehsan Pendar  
**Note:** Assistive-only clinical decision support; not for autonomous diagnosis or orders.  
**Purpose:** Documentation overview of the full OrthoPath monorepo. No source code is included in this document.

---

## Overview

OrthoPath is a clinical decision support (CDS) platform for orthopaedics. The **full** repository is a monorepo containing:

- **Apps:** Next.js web frontend
- **Packages:** Shared Python libs, protocol verification tooling, and protocol packs (YAML/rules + tests)
- **Services:** FastAPI backend (API, CDS engine, evidence)
- **Infra:** Docker Compose, Alembic migrations, deployment scripts
- **Docs:** Playbooks, safety, audit, hosting

Python workspace is managed with **uv**; the root `pyproject.toml` defines the workspace and members.

---

## High-level tree (documentation only)

```
OrthoPath/
├── pyproject.toml, uv.lock, alembic.ini
├── apps/web/                    # Next.js 15 + React 19
├── packages/
│   ├── shared/                 # Schemas, protocol loader, normalizer
│   ├── protocol_verify/        # CLI and checks (golden, schema, evidence, etc.)
│   └── protocols/              # Protocol packs (YAML + rules + evidence)
├── services/
│   ├── api/                    # FastAPI BFF
│   ├── cds_engine/             # Protocol runner, rule evaluator
│   └── evidence/               # Evidence query (RAG lane)
├── infra/                      # Docker Compose, Dockerfiles, migrations
├── docs/                       # Playbooks, safety, audit, hosting
└── .github/workflows/          # CI (uv, pytest, migrations)
```

---

## Key directories

| Path | Purpose |
|------|--------|
| `apps/web` | Next.js frontend; forms per protocol, API client, result rendering |
| `packages/shared` | Shared schemas (run, protocol_pack, evidence_answer), protocol loader |
| `packages/protocol_verify` | CLI and checks: golden, schema, token coverage, evidence, safety language |
| `packages/protocols` | Protocol packs (YAML + rules + golden tests); registry for discovery |
| `services/api` | BFF: protocols, runs, modules, health; DB for runs/registry |
| `services/cds_engine` | Protocol runner: registry, runtime evaluator, condition parser |
| `services/evidence` | Evidence query endpoint |
| `infra` | Docker Compose (dev + production), Dockerfiles, Alembic migrations |
| `docs` | Playbooks, safety, audit, hosting |

---

## Tech stack

- **Python:** 3.11+ (uv workspace). Ruff, pytest, Black-friendly.
- **Backend:** FastAPI; SQLAlchemy 2; Alembic; PostgreSQL.
- **Frontend:** Next.js 15, React 19, TypeScript.
- **CI:** GitHub Actions (uv, Postgres, pytest, migrations).

---

## Protocol packs

Each module under `packages/protocols/` is a **protocol pack** with:

- `protocol.yaml` — module id, version, inputs, outputs
- `rules.yaml` — rules with `when` (CEL-compatible) and `then` (action_type, action_key, evidence)
- `rationales.md` — human-readable rationales per rule
- `ui_copy.md` — headings and action copy for the UI
- `evidence_manifest.json` — citations linked to rule evidence IDs

The **sample_protocol/** in this repo contains one example (Ottawa Ankle & Knee Imaging). The full system includes additional modules (e.g. regional anesthesia anticoagulation, open fracture management, pathologic fracture risk).
