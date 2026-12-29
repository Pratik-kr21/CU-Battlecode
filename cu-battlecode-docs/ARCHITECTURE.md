# Architecture — CU Battlecode Monorepo

## Layout

- `battlecode26/` — Unmodified upstream MIT Battlecode 2026 reference
- `galaxy/` — Unmodified upstream MIT Galaxy reference
- `cu-battlecode-game/` — CU engine fork (Java 21+, FlatBuffers, Python crossplay, React/Webpack visualizer client)
- `cu-battlecode-scaffold/` — Participant bot template (Gradle, depends on `org.battlecode:battlecode26:2026.cu.1` from `mavenLocal()`)
- `cu-battlecode-platform/` — CU Galaxy fork:
  - `backend/` (`Siarnaq`) — Django 4.1.2 + DRF + SimpleJWT + PostgreSQL 14
  - `frontend/` — React 18 + Vite + Tailwind + TanStack Query (port `3001`)
  - `saturn/` — Go worker consuming Pub/Sub compile/execute jobs
  - `titan/` — Go CloudEvents + ClamAV malware scanner
  - `deploy/` — Upstream GCP Terraform modules

## Replay & Match Data Flow

1. `battlecode.server.Main` loads sandboxed bot classes via `TeamClassLoaderFactory` (ASM bytecode instrumentation).
2. `GameWorld` simulates rounds; `GameMaker` serializes events into FlatBuffers (`.bc26`).
3. Visualizer (`cu-battlecode-game/client`) reads `.bc26` via the `battlecode-schema` junction to `cu-battlecode-game/schema` and renders sprites from `client/src/static/img/`.

## Known Gaps

- `cu-battlecode-game/schema/battlecode.fbs` has not been updated to match the regex-renamed generated Java/JS files; do not regenerate with `flatc` until `battlecode.fbs` is reconciled.
- `cu-battlecode-platform/backend` `Local` settings disable GCP actions (`GCLOUD_ENABLE_ACTIONS = False`), so submissions do not yet trigger Saturn locally.
- `titan/` and `deploy/` remain upstream MIT configurations.
