# CU Battlecode Documentation

Documentation for **Chandigarh University (CU) Battlecode** (C-Square Club), adapted from MIT Battlecode 2026 and Galaxy.

## Documents

- [ARCHITECTURE.md](ARCHITECTURE.md) — Monorepo architecture, data flow, and ports
- [GAME-DESIGN.md](GAME-DESIGN.md) — Units, resources, phases, communication, and win conditions
- [PARTICIPANT-GUIDE.md](PARTICIPANT-GUIDE.md) — Writing, running, and testing bots with `cu-battlecode-scaffold`
- [DEVELOPMENT.md](DEVELOPMENT.md) — Local development commands for engine, visualizer, platform, and Saturn

## Quick Ports Reference

| Service | Port | Directory |
|---|---|---|
| Visualizer Client (Webpack) | `3000` | `cu-battlecode-game/client` |
| Platform Frontend (Vite) | `3001` | `cu-battlecode-platform/frontend` |
| Platform Backend (Django) | `8000` | `cu-battlecode-platform/backend` |
| PostgreSQL (Docker) | `5432` | `cu-battlecode-platform/docker-compose.yml` |
| Saturn Pub/Sub Emulator | `8514` | `cu-battlecode-platform/saturn/development` |
