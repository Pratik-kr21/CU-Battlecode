# Participant Guide

## Prerequisites

- **Java JDK 21+**
- **Python 3.12** (only if testing Python crossplay bots)
- **Node.js 18+** (to run the local visualizer client)

## Running Your First Bot (`cu-battlecode-scaffold`)

1. Open `cu-battlecode-scaffold/`.
2. Edit or copy `src/main/examplefuncsplayer/RobotPlayer.java` into your own package folder (e.g., `src/main/mybot/RobotPlayer.java`).
3. Verify your bot compiles and exposes `RobotPlayer`:
   ```powershell
   .\gradlew.bat verify -Pteam=examplefuncsplayer
   ```
4. Run a headless match:
   ```powershell
   .\gradlew.bat run -PteamA=examplefuncsplayer -PteamB=examplefuncsplayer -Pmaps=cheesebottles
   ```
5. Replay output is saved to `matches/match.bc26` (or pass `-Preplay=matches/custom.bc26`).

## Viewing Replays

1. Start the visualizer from `cu-battlecode-game/client`:
   ```powershell
   npm run watch
   ```
2. Open `http://localhost:3000` and load `matches/match.bc26`.

## Supported `run` Gradle Properties

- `-PteamA`, `-PteamB` (default: `examplefuncsplayer`)
- `-PpackageNameA`, `-PpackageNameB` (default: matches `teamA`/`teamB`)
- `-PclassLocationA`, `-PclassLocationB` (default: compiled classes dir)
- `-Pmaps` (default: `cheesebottles`)
- `-Preplay` (default: `matches/match.bc26`)
- `-PalternateOrder` (default: `false`)
- `-PoutputVerbose` (default: `true`)
- `-PshowIndicators` (default: `true`)
