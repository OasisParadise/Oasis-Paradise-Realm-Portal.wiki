This is ready to use as the new Wiki page. One small improvement before publishing: I’d make the page explicitly distinguish the **prototype browser state** from the eventual **authoritative RP1/event-sourced state**, so nobody later mistakes `localStorage` for the production persistence layer.

For the GitHub Wiki **Title**, use:

`OASISPARADISEREALM — Turn-Based RPG Engine`

For **Edit message**, use:

Add the turn-based RPG state engine, zone progression, Royal Legacy encounter state machine, artifact and binary systems, local persistence, event logging, SimulationFrame schema, and RP1 Controller bridge.

And I recommend adding this immediately under **Persistence**:

### Prototype vs. Production Persistence

`localStorage` is the persistence mechanism for the current browser prototype only.

It is **not** the authoritative multiplayer or production simulation ledger.

The intended production architecture is:

```text
CLIENT
  ↓
TRANSPORT VALIDATION
  ↓
ACTION VALIDATION
  ↓
STATE TRANSITION
  ↓
EVENT
  ↓
APPEND-ONLY EVENT LEDGER
  ↓
MATERIALIZED STATE
  ↓
SIMULATION FRAME
  ↓
RP1 CONTROLLER
```

The client may cache a local snapshot for recovery and offline development, but authoritative state must ultimately be maintained by the server-side simulation runtime.

This distinction prevents client-side state manipulation from becoming authoritative when the OASISPARADISEREALM runtime moves from prototype to networked operation.

That gives this Wiki page a clear architectural contract:

**`index.html` = presentation**
**`game-engine.js` = prototype state machine**
**`SimulationFrame` = synchronization boundary**
**`Event Ledger` = future authoritative state**
**`RP1 Controller` = simulation orchestration**

I would publish this page before adding more gameplay features, because it establishes the interface that the later combat, WebSocket, sequential-guard, and state-sync work can plug into.
