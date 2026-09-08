[Skip to content](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis%E2%80%90Paradise%E2%80%90Realm%E2%80%90Found#start-of-content)
[OasisParadise](https://github.com/OasisParadise)
[Oasis-Paradise-Realm-Portal](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal)
Repository navigation
[Code](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal)
[Issues](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/issues)
[Pull requests](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/pulls)
[Agents](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/agents?author=OasisParadise)
[Actions](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/actions)
[Projects](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/projects)
[Wiki](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki)
[Security and quality](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/security)
[Insights](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/pulse)
[Settings](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/settings)
Oasis‐Paradise‐Realm‐Found
 
Kael Game Master edited this page now · [1 revision](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis%E2%80%90Paradise%E2%80%90Realm%E2%80%90Found/_history)
This page establishes a strong architectural contract for the RPG engine. I’d keep the prototype-vs-production persistence distinction exactly as written.

The resulting dependency chain is clear:

index.html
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
   └── Materialized State
Recommended next implementation boundary
With this Wiki contract in place, the next layer should be the SimulationFrame + event contract, rather than adding more UI gameplay logic.

A clean division would be:

Layer | Responsibility -- | -- index.html | Presentation / player interaction game-engine.js | Prototype RPG rules and transitions SimulationFrame | Canonical synchronization representation Event Ledger | Append-only authoritative history RP1 Controller | Runtime orchestration WebSocket transport | Delivery of validated state/events Sequential guards | Reject stale/duplicate frames Combat engine | Domain-specific state transitions
That also gives your recently developed event-sourcing, WebSocket, idempotency, and sequential-guard work a natural place to attach without rewriting the browser prototype.

One important rule
I would explicitly enforce:

Clients submit actions; the authoritative runtime produces state.

Not:

Client modifies state → server synchronizes it.

That distinction becomes especially important once combat, inventory, artifacts, binary character state, and multiplayer synchronization are introduced.

So the Wiki page is effectively the architecture contract, while the next page/code milestone should define the exact SimulationFrame, GameEvent, Action, sequence number, and transition-result schemas.

[ Add a custom footer](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/_new?wiki%5Bname%5D=_Footer)
Pages 30
Find a page or section…
[Home](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki)
[3D Dashboard Viewport.](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/3D-Dashboard-Viewport.)
[Caddy](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Caddy)
[Fictional Island Map Generation](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Fictional-Island-Map-Generation)
[frontend login form](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/frontend-login-form)
[Game Master: Realms Oasis](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Game-Master:-Realms-Oasis)
[OASIS Gateway](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/OASIS-Gateway)
[Oasis Paradise Realm Orgins](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis-Paradise-Realm-Orgins)
[Oasis_map](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis_map)
[Oasis_Paradise_Realm_Gateway](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis_Paradise_Realm_Gateway)
[Oasis_Paradise_Realm‐Home_page](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis_Paradise_Realm%E2%80%90Home_page)
[OasisParadiseRealm Wiki](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/OasisParadiseRealm-Wiki)
[OasisParadiseRealm‐Wiki.md](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/OasisParadiseRealm%E2%80%90Wiki.md)
[Oasis‐Map_Paradise_Realm](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis%E2%80%90Map_Paradise_Realm)
[Oasis‐Paradise_realm_world_building](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis%E2%80%90Paradise_realm_world_building)
[ Add a custom sidebar](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/_new?wiki%5Bname%5D=_Sidebar)
Clone this wiki locally
https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal.wiki.git
Footer
© 2026 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Community](https://github.community/)
[Docs](https://docs.github.com/)
[Contact](https://support.github.com/?tags=dotcom-footer)
Manage cookies
Do not share my personal information