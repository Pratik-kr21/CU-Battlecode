# Development Guide

## 1. Game Engine (`cu-battlecode-game`)

```powershell
cd cu-battlecode-game
.\gradlew.bat :engine:build
.\gradlew.bat :engine:test
.\gradlew.bat headless -Pmaps=DefaultSmall -PteamA=examplefuncsplayer -PteamB=examplefuncsplayer
```

Publishing the engine artifact (`org.battlecode:battlecode26:2026.cu.1`) to `mavenLocal()` lets `cu-battlecode-scaffold` resolve it locally.

## 2. Visualizer Client (`cu-battlecode-game/client`)

```powershell
cd cu-battlecode-game\client
npm install
npm run watch   # http://localhost:3000
npm run build   # production bundle in dist/
```

Type-check source files:
```powershell
npx tsc --noEmit --skipLibCheck
```

## 3. Platform Backend (`cu-battlecode-platform`)

```powershell
cd cu-battlecode-platform
docker-compose up --build
```
- Django API: `http://localhost:8000` (Swagger UI at `/api/specs/swagger-ui/`)
- PostgreSQL 14: `localhost:5432` (`db: battlecode`, `user: siarnaq`)
- Uses `DJANGO_CONFIGURATION=Local` where `GCLOUD_ENABLE_ACTIONS = False` and `FRONTEND_ORIGIN = "http://localhost:3001"`.

## 4. Platform Frontend (`cu-battlecode-platform/frontend`)

```powershell
cd cu-battlecode-platform\frontend
npm install
npm run start   # http://localhost:3001
npx tsc --noEmit
```

## 5. Saturn Local Worker (`cu-battlecode-platform/saturn`)

Saturn compiles bots and executes matches using the Gradle tasks `update`, `verify`, and `run` on the episode scaffold repository.

- Start the Pub/Sub emulator and Saturn dev container from `saturn/development/docker-compose.yml` (or `make dev-build` / `make dev-docker-up` on Unix/WSL).
- Populate `saturn/development/secrets/secret.json` with `{"git-token": "<token>"}` if cloning a private scaffold repository.
- To wire Siarnaq submissions to Saturn locally, replace `NullPublisher` / GCS calls in `Local` mode with a Pub/Sub emulator client (`PUBSUB_EMULATOR_HOST`) and shared local storage.
