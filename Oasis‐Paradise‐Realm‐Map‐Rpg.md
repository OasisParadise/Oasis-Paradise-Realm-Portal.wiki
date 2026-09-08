You’re on the **Create new page** screen for the GitHub Wiki. For the RPG engine, I’d make this a dedicated architecture page so the implementation can evolve independently from the visual `Oasis‐Paradise_Realm‐Player` page.

### Recommended page

**Title:** `OASISPARADISEREALM — Turn-Based RPG Engine`

Paste the following into **Page content**:

# OASISPARADISEREALM — Turn-Based RPG Engine

## Overview

The OASISPARADISEREALM Turn-Based RPG Engine separates the visual interface from the authoritative game state.

The architecture is:

```text
PLAYER INPUT
    ↓
GAME ACTION
    ↓
STATE MACHINE
    ↓
STATE TRANSITION
    ↓
EVENT LOG
    ↓
PERSISTENCE
    ↓
SIMULATION FRAME
    ↓
RP1 CONTROLLER
```

The browser UI renders the current state but does not become the authoritative source of truth.

---

## Core State

```js
const DEFAULT_STATE = {
    version: 1,

    player: {
        id: "PLAYER_1",
        name: "PLAYER 1",
        class: "REALM ARCHITECT",

        hp: 840,
        maxHp: 1000,

        energy: 630,
        maxEnergy: 1000
    },

    turn: 341,

    zoneIndex: 0,
    zone: "JUNGLE",

    binary: {
        A: 0,
        B: 1,
        enabled: true
    },

    quest: {
        id: "ROYAL_LEGACY",
        status: "LOCKED",
        stage: 0
    },

    encounter: {
        active: false,
        discovered: false,
        dialogueStage: 0
    },

    party: {
        harry: {
            discovered: false
        },

        archie: {
            discovered: false
        }
    },

    artifacts: {
        crown: false,
        binary: false,
        royalSeal: false,
        orb: false
    },

    flags: {},

    log: []
};
```

---

## World Route

The current exploration route is:

```text
JUNGLE
   ↓
FOREST
   ↓
DESERT
   ↓
METRO
   ↓
OASIS
```

Each zone is represented by a JPG/PNG visual asset and a corresponding state-machine location.

```js
const ZONES = [
    "JUNGLE",
    "FOREST",
    "DESERT",
    "METRO",
    "OASIS"
];
```

---

## Turn System

Every meaningful player action advances the simulation turn.

Examples:

```text
OBSERVE  → +1 turn
TALK     → +1 turn
EXPLORE  → +1 turn
MOVE     → +1 turn
```

Energy regeneration can occur during the turn transition.

```js
function advanceTurn() {

    gameState.turn++;

    regenerateEnergy();

    checkEvents();

    saveGame();

    render();
}
```

---

## Movement

Movement changes the player's authoritative world location.

```js
function move(direction) {

    if (gameState.encounter.active) {
        return;
    }

    if (direction === "NEXT") {

        if (gameState.zoneIndex < ZONES.length - 1) {

            gameState.zoneIndex++;

            gameState.zone =
                ZONES[gameState.zoneIndex];

            addLog(
                `[WORLD] Entered ${gameState.zone}.`,
                "discovery"
            );

            advanceTurn();
        }
    }

    if (direction === "PREVIOUS") {

        if (gameState.zoneIndex > 0) {

            gameState.zoneIndex--;

            gameState.zone =
                ZONES[gameState.zoneIndex];

            addLog(
                `[WORLD] Returned to ${gameState.zone}.`,
                "system"
            );

            advanceTurn();
        }
    }
}
```

---

## Encounter State Machine

The Royal Legacy encounter is triggered when the player reaches the OASIS zone.

```text
OASIS
  │
  ▼
ENCOUNTER DETECTED
  │
  ▼
ROYAL LEGACY ACTIVE
  │
  ├── Harry discovered
  │
  ├── Archie discovered
  │
  ▼
DIALOGUE STAGE 1
  │
  ▼
DIALOGUE STAGE 2
  │
  ▼
ARTIFACT DISCOVERY
  │
  ▼
QUEST PROGRESSION
```

Trigger:

```js
function checkEvents() {

    if (
        gameState.zone === "OASIS" &&
        !gameState.encounter.discovered
    ) {

        triggerRoyalLegacy();
    }
}
```

Encounter initialization:

```js
function triggerRoyalLegacy() {

    gameState.encounter.active = true;
    gameState.encounter.discovered = true;

    gameState.quest.status = "ACTIVE";
    gameState.quest.stage = 1;

    gameState.party.harry.discovered = true;
    gameState.party.archie.discovered = true;

    addLog(
        "[DISCOVERY] Royal Legacy encounter detected.",
        "discovery"
    );

    addLog(
        "[EVENT] Father-and-son narrative encounter initialized.",
        "discovery"
    );

    render();
}
```

The Harry/Archie material is treated as a **fictional narrative RPG encounter** within the OASISPARADISEREALM setting.

---

## Dialogue

Dialogue is controlled by the encounter state rather than directly by the UI.

```js
function talk() {

    if (!gameState.encounter.active) {

        addLog(
            "[DIALOGUE] No active encounter.",
            "system"
        );

        return;
    }

    const stage =
        gameState.encounter.dialogueStage;

    if (stage === 0) {

        addLog(
            "[DIALOGUE] The encounter begins.",
            "discovery"
        );

        gameState.encounter.dialogueStage = 1;

    } else if (stage === 1) {

        addLog(
            "[DIALOGUE] The narrative thread advances.",
            "discovery"
        );

        gameState.encounter.dialogueStage = 2;
        gameState.quest.stage = 2;

    } else {

        addLog(
            "[DIALOGUE] Current story checkpoint reached.",
            "discovery"
        );
    }

    advanceTurn();
}
```

---

## Artifact System

Artifacts are represented as boolean state flags.

```js
artifacts: {
    crown: false,
    binary: false,
    royalSeal: false,
    orb: false
}
```

Example discovery:

```js
if (
    gameState.zone === "DESERT" &&
    !gameState.artifacts.binary
) {

    gameState.artifacts.binary = true;

    addLog(
        "[ARTIFACT] Binary artifact discovered.",
        "discovery"
    );
}
```

Current artifact library:

```text
icons/
├── crown.png
├── binary.png
├── royal-seal.png
└── orb.png
```

---

## Binary State

The binary subsystem uses two channels:

```text
A = 0
B = 1
```

The current activation rule is:

```text
0 + 0 = OFF
0 + 1 = ON
1 + 0 = ON
1 + 1 = ON
```

Implementation:

```js
function binaryState() {

    const {
        A,
        B
    } = gameState.binary;

    return A === 0 && B === 0
        ? 0
        : 1;
}
```

This creates a simple binary control layer that can later drive character animation, environmental effects, encounter states, or RP1 Controller signals.

---

## Event Log

Every meaningful state transition generates an event-log entry.

```js
function addLog(message, type = "system") {

    gameState.log.push({
        turn: gameState.turn,
        type,
        message,
        timestamp: Date.now()
    });

    renderLog();
}
```

Example:

```text
[T341] [SYSTEM] OASISPARADISEREALM engine initialized.
[T341] [WORLD] Starting zone: JUNGLE.
[T342] [WORLD] Entered FOREST.
[T343] [WORLD] Entered DESERT.
[T344] [ARTIFACT] Binary artifact discovered.
[T345] [WORLD] Entered METRO.
[T346] [WORLD] Entered OASIS.
[T346] [DISCOVERY] Royal Legacy encounter detected.
```

This event stream provides the foundation for the future Simulation Ledger.

---

## Persistence

The initial implementation uses browser `localStorage`.

```js
function saveGame() {

    localStorage.setItem(
        "OASISPARADISEREALM_STATE",
        JSON.stringify(gameState)
    );
}
```

Loading:

```js
function loadGame() {

    const saved =
        localStorage.getItem(
            "OASISPARADISEREALM_STATE"
        );

    if (!saved) {
        return structuredClone(DEFAULT_STATE);
    }

    return {
        ...structuredClone(DEFAULT_STATE),
        ...JSON.parse(saved)
    };
}
```

This is suitable for local prototyping.

For multiplayer or authoritative server operation, persistence should eventually move to the RP1 backend/Event Ledger.

---

## SimulationFrame

The game engine exposes a normalized simulation frame.

```js
function getSimulationFrame() {

    return {

        schema: "OASIS.SimulationFrame",
        version: 1,

        tick: gameState.turn,

        player: {
            id: gameState.player.id,
            zone: gameState.zone,
            hp: gameState.player.hp,
            energy: gameState.player.energy
        },

        binary: {
            ...gameState.binary,
            state: binaryState()
        },

        quest: {
            ...gameState.quest
        },

        encounter: {
            ...gameState.encounter
        },

        artifacts: {
            ...gameState.artifacts
        }
    };
}
```

Example:

```json
{
    "schema": "OASIS.SimulationFrame",
    "version": 1,
    "tick": 346,

    "player": {
        "id": "PLAYER_1",
        "zone": "OASIS",
        "hp": 840,
        "energy": 630
    },

    "binary": {
        "A": 0,
        "B": 1,
        "enabled": true,
        "state": 1
    },

    "quest": {
        "id": "ROYAL_LEGACY",
        "status": "ACTIVE",
        "stage": 1
    },

    "encounter": {
        "active": true,
        "discovered": true,
        "dialogueStage": 0
    }
}
```

---

## RP1 Controller Bridge

The browser engine exposes a small public API:

```js
window.OASIS = {

    state: () =>
        structuredClone(gameState),

    frame: () =>
        structuredClone(
            getSimulationFrame()
        ),

    action: gameAction,

    move,

    toggleBinary,

    reset: resetGame,

    save: saveGame
};
```

The RP1 Controller can therefore request:

```js
const frame = OASIS.frame();
```

without directly manipulating internal game state.

---

## Asset Structure

```text
oasisparadiserealm/
│
├── index.html
│
├── js/
│   └── game-engine.js
│
├── css/
│   └── realm.css
│
├── icons/
│   ├── player.png
│   ├── harry.png
│   ├── archie.png
│   ├── jungle.png
│   ├── forest.png
│   ├── desert.png
│   ├── metro.png
│   ├── oasis.png
│   ├── crown.png
│   ├── binary.png
│   ├── royal-seal.png
│   └── orb.png
│
└── artwork/
    ├── royal-legacy.jpg
    ├── oasis-map.jpg
    └── binary-heritage.jpg
```

---

## Architecture Roadmap

### Phase 1 — Browser RPG

```text
HTML
 ↓
JavaScript State Machine
 ↓
localStorage
```

### Phase 2 — Event-Sourced Runtime

```text
Player Action
 ↓
State Transition
 ↓
Validated Event
 ↓
Append-Only Event Ledger
 ↓
Materialized Current State
```

### Phase 3 — RP1 Controller

```text
Browser RPG
      ↓
SimulationFrame
      ↓
RP1 Controller
      ↓
Simulation Ledger
      ↓
World State
```

### Phase 4 — Network Synchronization

```text
Client
 ↓
Transport Guard
 ↓
Sequence Validation
 ↓
Event Queue
 ↓
Event Ledger
 ↓
Materialized State
 ↓
State Sync Listener
 ↓
RP1 Controller
```

The transport layer should enforce monotonically increasing sequence numbers and reject duplicate or stale frames before they reach the combat/simulation systems.

---

## Design Principle

The fundamental rule of the OASISPARADISEREALM runtime is:

> **The UI displays state. The state machine owns state. Events explain state transitions. The RP1 Controller observes and coordinates state.**

This separation allows the current single-player browser prototype to evolve into the larger OASISPARADISEREALM simulation without replacing the original interface.

### Suggested GitHub commit message

Add turn-based RPG state engine and RP1 simulation bridge

For the **Edit message** field, use:

Add the authoritative turn-based RPG state model, zone progression, Royal Legacy encounter state machine, artifact/binary systems, persistence, event logging, and SimulationFrame bridge for future RP1 Controller integration.

This gives the Wiki a clean separation between **player-facing presentation** and the **simulation architecture**, which will make the later event-sourced/RP1 work substantially easier to document and implement.
