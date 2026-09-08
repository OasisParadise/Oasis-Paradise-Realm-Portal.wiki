<html><head></head><body><p>This page establishes a strong architectural contract for the RPG engine. I’d keep the <strong>prototype-vs-production persistence distinction exactly as written</strong>.</p><p>The resulting dependency chain is clear:</p><pre><code class="language-text">index.html
   │
   ▼
game-engine.js
   │
   ├── Zones / progression
   ├── Encounters
   ├── Royal Legacy state
   ├── Artifacts
   └── Binary systems
   │
   ▼
SimulationFrame
   │
   ▼
RP1 Controller
   │
   ▼
Future authoritative runtime
   │
   ├── Transport validation
   ├── Action validation
   ├── State transition
   ├── Event Ledger
   └── Materialized State</code></pre><h3>Recommended next implementation boundary</h3><p>With this Wiki contract in place, the next layer should be the <strong>SimulationFrame + event contract</strong>, rather than adding more UI gameplay logic.</p><p>A clean division would be:</p>
Layer | Responsibility
-- | --
index.html | Presentation / player interaction
game-engine.js | Prototype RPG rules and transitions
SimulationFrame | Canonical synchronization representation
Event Ledger | Append-only authoritative history
RP1 Controller | Runtime orchestration
WebSocket transport | Delivery of validated state/events
Sequential guards | Reject stale/duplicate frames
Combat engine | Domain-specific state transitions

<p>That also gives your recently developed <strong>event-sourcing, WebSocket, idempotency, and sequential-guard work</strong> a natural place to attach without rewriting the browser prototype.</p><h3>One important rule</h3><p>I would explicitly enforce:</p><blockquote><p><strong>Clients submit actions; the authoritative runtime produces state.</strong></p></blockquote><p>Not:</p><blockquote><p>Client modifies state → server synchronizes it.</p></blockquote><p>That distinction becomes especially important once combat, inventory, artifacts, binary character state, and multiplayer synchronization are introduced.</p><p>So the Wiki page is effectively the <strong>architecture contract</strong>, while the next page/code milestone should define the exact <code inline="">SimulationFrame</code>, <code inline="">GameEvent</code>, <code inline="">Action</code>, sequence number, and transition-result schemas.</p></body></html>