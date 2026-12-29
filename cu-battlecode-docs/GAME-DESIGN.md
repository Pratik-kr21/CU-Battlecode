# Game Design — CU Battlecode (2026 Variant)

CU Battlecode re-themes Battlecode 2026 from *Rats vs. Cats & Cheese* to **Programmers vs. Bugs & Coffee**.

## Units (`battlecode.common.UnitType`)

| Unit | HP | Size | Vision $r^2$ / Angle | Action / Move CD | Bytecode Limit |
|---|---|---|---|---|---|
| `PROGRAMMER` | 100 | 1x1 | 20 / 90° | 10 / 10 | 17,500 |
| `LEAD_PROGRAMMER` | 600 | 3x3 | 25 / 360° | 10 / 40 | 20,000 |
| `BUG` | 4000 | 2x2 | 17 / 180° | 30 / 20 | 17,500 |

## Core Constants (`battlecode.common.GameConstants`)

- **Map size**: `20..60` × `20..60`
- **Max rounds**: `2000`
- **Starting coffee**: `5000` (`INITIAL_TEAM_CHEESE`)
- **Lead Programmers**: start with `1`, max `5` before round `1200`, max `2` after (`RAT_KING_CUTOFF_ROUND`)
- **Upkeep**: each `LEAD_PROGRAMMER` consumes `2` coffee/round (`RAT_KING_CHEESE_CONSUMPTION`) or loses `10` HP
- **Spawn cost**: `10` base coffee (`BUILD_ROBOT_BASE_COST`), `+10` per `4` allied programmers
- **Upgrade cost**: `50` coffee to upgrade to `LEAD_PROGRAMMER`
- **Dig / Place dirt**: `5` / `0` coffee
- **Communication**:
  - `ping()` (squeak): radius $r^2 = 16$, 1 message/turn, lasts 5 rounds
  - `sharedArray`: 64 slots, values `0..1023`
- **Execution cap**: `1200s` per team per match (`MAX_TEAM_EXECUTION_TIME`)

## Traps (`battlecode.common.TrapType`)

| Trap | Cost | Damage | Stun | Action CD | Max Active | Trigger $r^2$ |
|---|---|---|---|---|---|---|
| `RAT_TRAP` | 20 | 50 | 30 | 15 | 25 | 2 |
| `CAT_TRAP` | 10 | 100 | 20 | 10 | 10 | 2 |

## Phases & Win Conditions

1. **Cooperation Mode** → transitions to **Backstab Mode** if a team betrays (`isCooperation()` / `getBackstabbingTeam()`).
2. **Instant Win**: Destroy all enemy `LEAD_PROGRAMMER` units (or all `BUG`s in cooperation mode).
3. **Round 2000 Points**:
   - Cooperation: `0.5 * bugDamage + 0.3 * leadProgrammers + 0.2 * coffeeTransferred`
   - Backstab: `0.3 * bugDamage + 0.5 * leadProgrammers + 0.2 * coffeeTransferred`
4. **Tiebreakers**: more coffee → more alive units → coin flip.

> **Note on current API naming:** Several public identifiers retain upstream names alongside CU names (e.g., `buildRat()`, `getRawCheese()`, `readSqueaks()`, `TrapType.RAT_TRAP`, `TrapType.CAT_TRAP` alongside `pickUpCoffee()`, `ping()`, `UnitType.PROGRAMMER`, `UnitType.LEAD_PROGRAMMER`, `UnitType.BUG`).
