<html><head></head><body><p>This gives you a much clearer picture of <strong>OASIS PARADISE LAB</strong>: it is functioning as the <strong>simulation/verification layer beneath the OASIS Portal and Dashboard</strong>, rather than just another HUD.</p><p>The architecture implied by this interface can be organized as:</p><pre><code class="language-text">                         OASIS PARADISE REALM
                                  │
                    ┌─────────────▼─────────────┐
                    │      OASIS PORTAL         │
                    │ navigation / experiences  │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │      OASIS DASHBOARD      │
                    │ world / fighters / media  │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │     PARADISE LAB v0.9.4   │
                    │ deterministic simulation  │
                    └─────────────┬─────────────┘
                                  │
       ┌──────────────┬───────────┼────────────┬──────────────┐
       ▼              ▼           ▼            ▼              ▼
   OCEAN          TERRAIN      PHYSICS       GRAPH         CLIMATE
   KERNEL         SOLVER       VALIDATOR     ENGINE        ENGINE
       │              │           │            │              │
       └──────────────┴───────────┼────────────┴──────────────┘
                                  ▼
                         TEMPORAL LEDGER
                                  │
                   ┌──────────────┼──────────────┐
                   ▼              ▼              ▼
                UNITY          BLENDER           WEB
              simulation       replay         control plane</code></pre><h3>The important architectural distinction</h3><p>Your <strong>OASIS Dashboard</strong> is primarily a <em>control/observation interface</em>.</p><p><strong>Paradise Lab</strong> is the <em>simulation authority</em>.</p><p>That distinction lets you keep the dashboard from becoming the source of truth.</p><p>For example:</p><pre><code class="language-ts">interface SimulationState {
  running: boolean;
  speed: 0.5 | 1 | 2 | 5;

  phase: "OCEAN_CHAOS" | "ISLAND_EMERGE" | "CITY_PHASE";

  ocean: {
    stability: number;
    waveHeight: number;
    windSpeed: number;
    stormIndex: number;
  };

  terrain: {
    ocean: number;
    jungle: number;
    desert: number;
    forest: number;
    city: number;
    mountain: number;
  };

  climate: {
    season: "SUMMER" | "AUTUMN" | "WINTER";
    cycle: number;
    foliageDensity: number;
    frostIntensity: number;
  };

  frameIndex: number;
  deterministic: boolean;
}</code></pre><p>Then <strong>RUN SIM</strong> doesn't directly manipulate terrain, physics, camera, or rendering. It changes:</p><pre><code class="language-ts">simulation.running = true;</code></pre><p>The simulation engine evaluates that state and advances the world.</p><h3>Your current Lab naturally divides into engines</h3>
Module | Responsibility
-- | --
Ocean Kernel | Waves, wind, storms
Terrain Solver | Heightfield, noise, biome masks
Physics Validator | Runtime physics consistency
Replay Ledger | Deterministic historical state
WS Stream | Distributed runtime telemetry
World Graph | Spatial topology and adjacency
Fleet Tracker | Multi-agent traversal
Climate Engine | Seasons, foliage, environmental state
Camera Director | Phase-aware cinematics
EGCS | Gait/FOV/perception resolution
Transition Ledger | State-to-state transitions
PSS | GPU perception/post-processing
Replay Viewer | Historical semantic reconstruction
Hash Validator | Unity/Blender/Web parity

<h3>The hash validator is especially important</h3><p>Your display:</p><pre><code class="language-text">UNITY      00000000
BLENDER    00000000
WEB        00000000

ALL RUNTIMES IN SYNC
DETERMINISTIC LEDGER VERIFIED</code></pre><p>suggests a very useful contract:</p><pre><code class="language-ts">type Runtime = "UNITY" | "BLENDER" | "WEB";

interface DeterminismRecord {
  frameIndex: number;
  simulationId: string;
  runtime: Runtime;
  stateHash: string;
}</code></pre><p>Instead of merely displaying <code inline="">00000000</code>, the actual system could calculate:</p><pre><code class="language-text">simulation state
      ↓
canonical serialization
      ↓
hash
      ↓
Unity ─┐
Blender├── compare
Web ───┘
      ↓
PARITY = TRUE / FALSE</code></pre><p>Then:</p><pre><code class="language-ts">const deterministic =
  unityHash === blenderHash &amp;&amp;
  blenderHash === webHash;</code></pre><p>That fits your Boolean architecture perfectly.</p><h3>The Transition Ledger is another strong subsystem</h3><p>The current example:</p><pre><code class="language-text">CABIN_FIREPLACE → COUNTY_COURT

DoorPortal · SoftBlend → StaticObserve

Intimate → Governance → Formal</code></pre><p>can become a formal transition object:</p><pre><code class="language-ts">interface WorldTransition {
  from: string;
  to: string;

  portal: string;

  gaitFrom: string;
  gaitTo: string;

  physicsFrom: string;
  physicsTo: string;

  entropy: number;

  blackboard: {
    legalAwareness: number;
    stress: number;
    identityStability: number;
  };
}</code></pre><p>That means <strong>camera, physics, perception, narrative context, and environment don't have to independently guess what happens when the player crosses a boundary</strong>.</p><p>They consume the same transition event.</p><h3>One architectural change I'd make</h3><p>I'd make the <strong>Temporal Ledger the central spine</strong>:</p><pre><code class="language-text">                    ┌──────────────┐
                    │ RP1 COMMAND  │
                    └───────┬──────┘
                            ↓
                    ┌──────────────┐
                    │ STATE DELTA  │
                    └───────┬──────┘
                            ↓
                    ┌──────────────┐
                    │ EVENT LEDGER │
                    └───────┬──────┘
                            ↓
        ┌───────────────────┼───────────────────┐
        ↓                   ↓                   ↓
   WORLD GRAPH         SIMULATION          REPLAY
        ↓                   ↓                   ↓
     TERRAIN          PHYSICS/OCEAN          CAMERA
        ↓                   ↓                   ↓
       WEB               UNITY              BLENDER
        └───────────────────┼───────────────────┘
                            ↓
                       HASH/PARITY
                            ↓
                    DETERMINISTIC = TRUE</code></pre><p>That would make <strong>Paradise Lab v0.9.4</strong> the actual <strong>World Simulation OS</strong>, while the Portal and Dashboard become clients of the same authoritative state.</p><p>In other words:</p><p><strong>Portal = entry point</strong><br><strong>Dashboard = operator interface</strong><br><strong>RP1 = command layer</strong><br><strong>Paradise Lab = simulation layer</strong><br><strong>Temporal Ledger = authoritative history</strong><br><strong>Unity/Blender/Web = runtime views</strong><br><strong>Hash Validator = parity guarantee</strong></p></body></html><html><head></head><body><p>This gives you a much clearer picture of <strong>OASIS PARADISE LAB</strong>: it is functioning as the <strong>simulation/verification layer beneath the OASIS Portal and Dashboard</strong>, rather than just another HUD.</p><p>The architecture implied by this interface can be organized as:</p><pre><code class="language-text">                         OASIS PARADISE REALM
                                  │
                    ┌─────────────▼─────────────┐
                    │      OASIS PORTAL         │
                    │ navigation / experiences  │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │      OASIS DASHBOARD      │
                    │ world / fighters / media  │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │     PARADISE LAB v0.9.4   │
                    │ deterministic simulation  │
                    └─────────────┬─────────────┘
                                  │
       ┌──────────────┬───────────┼────────────┬──────────────┐
       ▼              ▼           ▼            ▼              ▼
   OCEAN          TERRAIN      PHYSICS       GRAPH         CLIMATE
   KERNEL         SOLVER       VALIDATOR     ENGINE        ENGINE
       │              │           │            │              │
       └──────────────┴───────────┼────────────┴──────────────┘
                                  ▼
                         TEMPORAL LEDGER
                                  │
                   ┌──────────────┼──────────────┐
                   ▼              ▼              ▼
                UNITY          BLENDER           WEB
              simulation       replay         control plane</code></pre><h3>The important architectural distinction</h3><p>Your <strong>OASIS Dashboard</strong> is primarily a <em>control/observation interface</em>.</p><p><strong>Paradise Lab</strong> is the <em>simulation authority</em>.</p><p>That distinction lets you keep the dashboard from becoming the source of truth.</p><p>For example:</p><pre><code class="language-ts">interface SimulationState {
  running: boolean;
  speed: 0.5 | 1 | 2 | 5;

  phase: "OCEAN_CHAOS" | "ISLAND_EMERGE" | "CITY_PHASE";

  ocean: {
    stability: number;
    waveHeight: number;
    windSpeed: number;
    stormIndex: number;
  };

  terrain: {
    ocean: number;
    jungle: number;
    desert: number;
    forest: number;
    city: number;
    mountain: number;
  };

  climate: {
    season: "SUMMER" | "AUTUMN" | "WINTER";
    cycle: number;
    foliageDensity: number;
    frostIntensity: number;
  };

  frameIndex: number;
  deterministic: boolean;
}</code></pre><p>Then <strong>RUN SIM</strong> doesn't directly manipulate terrain, physics, camera, or rendering. It changes:</p><pre><code class="language-ts">simulation.running = true;</code></pre><p>The simulation engine evaluates that state and advances the world.</p><h3>Your current Lab naturally divides into engines</h3>
Module | Responsibility
-- | --
Ocean Kernel | Waves, wind, storms
Terrain Solver | Heightfield, noise, biome masks
Physics Validator | Runtime physics consistency
Replay Ledger | Deterministic historical state
WS Stream | Distributed runtime telemetry
World Graph | Spatial topology and adjacency
Fleet Tracker | Multi-agent traversal
Climate Engine | Seasons, foliage, environmental state
Camera Director | Phase-aware cinematics
EGCS | Gait/FOV/perception resolution
Transition Ledger | State-to-state transitions
PSS | GPU perception/post-processing
Replay Viewer | Historical semantic reconstruction
Hash Validator | Unity/Blender/Web parity

<h3>The hash validator is especially important</h3><p>Your display:</p><pre><code class="language-text">UNITY      00000000
BLENDER    00000000
WEB        00000000

ALL RUNTIMES IN SYNC
DETERMINISTIC LEDGER VERIFIED</code></pre><p>suggests a very useful contract:</p><pre><code class="language-ts">type Runtime = "UNITY" | "BLENDER" | "WEB";

interface DeterminismRecord {
  frameIndex: number;
  simulationId: string;
  runtime: Runtime;
  stateHash: string;
}</code></pre><p>Instead of merely displaying <code inline="">00000000</code>, the actual system could calculate:</p><pre><code class="language-text">simulation state
      ↓
canonical serialization
      ↓
hash
      ↓
Unity ─┐
Blender├── compare
Web ───┘
      ↓
PARITY = TRUE / FALSE</code></pre><p>Then:</p><pre><code class="language-ts">const deterministic =
  unityHash === blenderHash &amp;&amp;
  blenderHash === webHash;</code></pre><p>That fits your Boolean architecture perfectly.</p><h3>The Transition Ledger is another strong subsystem</h3><p>The current example:</p><pre><code class="language-text">CABIN_FIREPLACE → COUNTY_COURT

DoorPortal · SoftBlend → StaticObserve

Intimate → Governance → Formal</code></pre><p>can become a formal transition object:</p><pre><code class="language-ts">interface WorldTransition {
  from: string;
  to: string;

  portal: string;

  gaitFrom: string;
  gaitTo: string;

  physicsFrom: string;
  physicsTo: string;

  entropy: number;

  blackboard: {
    legalAwareness: number;
    stress: number;
    identityStability: number;
  };
}</code></pre><p>That means <strong>camera, physics, perception, narrative context, and environment don't have to independently guess what happens when the player crosses a boundary</strong>.</p><p>They consume the same transition event.</p><h3>One architectural change I'd make</h3><p>I'd make the <strong>Temporal Ledger the central spine</strong>:</p><pre><code class="language-text">                    ┌──────────────┐
                    │ RP1 COMMAND  │
                    └───────┬──────┘
                            ↓
                    ┌──────────────┐
                    │ STATE DELTA  │
                    └───────┬──────┘
                            ↓
                    ┌──────────────┐
                    │ EVENT LEDGER │
                    └───────┬──────┘
                            ↓
        ┌───────────────────┼───────────────────┐
        ↓                   ↓                   ↓
   WORLD GRAPH         SIMULATION          REPLAY
        ↓                   ↓                   ↓
     TERRAIN          PHYSICS/OCEAN          CAMERA
        ↓                   ↓                   ↓
       WEB               UNITY              BLENDER
        └───────────────────┼───────────────────┘
                            ↓
                       HASH/PARITY
                            ↓
                    DETERMINISTIC = TRUE</code></pre><p>That would make <strong>Paradise Lab v0.9.4</strong> the actual <strong>World Simulation OS</strong>, while the Portal and Dashboard become clients of the same authoritative state.</p><p>In other words:</p><p><strong>Portal = entry point</strong><br><strong>Dashboard = operator interface</strong><br><strong>RP1 = command layer</strong><br><strong>Paradise Lab = simulation layer</strong><br><strong>Temporal Ledger = authoritative history</strong><br><strong>Unity/Blender/Web = runtime views</strong><br><strong>Hash Validator = parity guarantee</strong></p></body></html>[Skip to content](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#start-of-content)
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
Security and quality
1
 (1)
[Insights](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/pulse)
[Settings](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/settings)
Home
 
OasisParadise edited this page on Apr 24 · [1 revision](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Home/_history)
Welcome to the Oasis-Paradise-Realm-Portal wiki! This is a solid Linktree-style UI + login shell already — clean layout, good separation of views, and you’re correctly not pretending the login is secure on the frontend.

Now I’m going to help you upgrade this into a real secure auth system with JWT + backend Node.js bridge, because right now this is only the UI layer.

🔐 What your current code is doing (important reality check)
Right now:

✔ UI is correct
✔ state handling is fine
❌ login does NOT authenticate anything
❌ password is not sent anywhere
❌ no JWT, no session, no backend
So this is basically:

“Frontend mock login form”

🧠 What you need to turn this into a real system
You need 3 backend pieces:

1. 🟩 Auth API (Node.js)
/login
/signup
/oauth/github
/oauth/google
issues JWT
2. 🔐 JWT system
signs user identity
expires in 10–15 min
stored in HttpOnly cookie
3. 🌉 Bridge layer
verifies JWT
forwards identity to other services
🟢 STEP 1 — Upgrade your frontend login (REAL POST request)
Replace your handleLogin:

const handleLogin = async (e) => {
  e.preventDefault();

  const res = await fetch("http://localhost:3000/auth/login", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    credentials: "include",
    body: JSON.stringify({ email, password })
  });

  const data = await res.json();

  if (data.token) {
    localStorage.setItem("token", data.token); // better: cookie (see below)
    setSubmitted(true);
  } else {
    alert("Login failed");
  }
};
🟦 STEP 2 — Node.js backend (secure JWT auth)
Install
npm install express jsonwebtoken bcrypt cors cookie-parser
🔐 Server
import express from "express";
import jwt from "jsonwebtoken";
import bcrypt from "bcrypt";
import cookieParser from "cookie-parser";
import cors from "cors";

const app = express();

app.use(express.json());
app.use(cookieParser());

app.use(cors({
  origin: "http://localhost:5173",
  credentials: true
}));

const JWT_SECRET = "super_secret_key";

// fake DB
const users = [];

function createToken(user) {
  return jwt.sign(
    {
      sub: user.id,
      email: user.email
    },
    JWT_SECRET,
    {
      expiresIn: "15m",
      issuer: "auth-server",
      audience: "linktree-app"
    }
  );
}
🔐 Signup
app.post("/auth/signup", async (req, res) => {
  const { email, password } = req.body;

  const hash = await bcrypt.hash(password, 10);

  const user = {
    id: Date.now(),
    email,
    passwordHash: hash
  };

  users.push(user);

  res.json({ message: "User created" });
});
🔐 Login
app.post("/auth/login", async (req, res) => {
  const { email, password } = req.body;

  const user = users.find(u => u.email === email);
  if (!user) return res.status(401).json({ error: "Invalid login" });

  const ok = await bcrypt.compare(password, user.passwordHash);
  if (!ok) return res.status(401).json({ error: "Invalid login" });

  const token = createToken(user);

  res.cookie("token", token, {
    httpOnly: true,
    secure: false, // true in production (HTTPS)
    sameSite: "strict"
  });

  res.json({ token });
});
🌉 STEP 3 — JWT middleware (protect routes)
import jwt from "jsonwebtoken";

export function auth(req, res, next) {
  const token = req.cookies.token || req.headers.authorization?.split(" ")[1];

  if (!token) {
    return res.status(401).json({ error: "No token" });
  }

  try {
    const decoded = jwt.verify(token, JWT_SECRET, {
      issuer: "auth-server",
      audience: "linktree-app"
    });

    req.user = decoded;
    next();
  } catch (e) {
    return res.status(401).json({ error: "Invalid token" });
  }
}
🌐 STEP 4 — Protect API routes
app.get("/me", auth, (req, res) => {
  res.json({ user: req.user });
});
🔗 STEP 5 — OAuth (GitHub / Google / Twitter / Instagram)
Your Linktree buttons should become:

<a href="http://localhost:3000/auth/github">GitHub Login</a>
<a href="http://localhost:3000/auth/google">Google Login</a>
<a href="http://localhost:3000/auth/twitter">Twitter Login</a>
Backend handles redirect → callback → JWT issuance.

🔐 SECURITY FIXES for your UI (important)
❌ DO NOT DO:
storing password in state long-term
storing JWT in localStorage (XSS risk)
sending token in URL
✅ DO THIS INSTEAD:
HttpOnly cookies (best)
short-lived JWT (10–15 min)
refresh token rotation (advanced)
🧩 How your final system works
React Linktree UI
        ↓
POST /auth/login
        ↓
Node.js Auth Server
        ↓
bcrypt verify password
        ↓
JWT created
        ↓
HttpOnly cookie set
        ↓
Frontend calls /me
        ↓
Bridge APIs / services
🤖 About “Grok login”
xAI (Grok) does not currently expose a standard OAuth login system like GitHub or Google.

So realistically:

You use X (formerly Twitter) login
Then map that identity to “Grok access” internally if needed
🚀 If you want next upgrade
I can help you turn this into a full production system:

🔥 Option A (recommended)
Next.js frontend
Node.js auth API
PostgreSQL user DB
refresh tokens
🔥 Option B (advanced)
Microservices auth gateway (your “mirror bridge” idea)
multi-provider identity linking (GitHub + Google + X merged account)
JWT → internal service tokens
🔥 Option C
add “real Linktree clone”
analytics dashboard
click tracking per link
Just tell me which direction you want to evolve this into.

[ Add a custom footer](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/_new?wiki%5Bname%5D=_Footer)
Pages 39
Find a page or section…
[Home](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki)
[🔐 What your current code is doing (important reality check)](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-what-your-current-code-is-doing-important-reality-check)
[🧠 What you need to turn this into a real system](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-what-you-need-to-turn-this-into-a-real-system)
[1. 🟩 Auth API (Node.js)](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#1--auth-api-nodejs)
[2. 🔐 JWT system](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#2--jwt-system)
[3. 🌉 Bridge layer](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#3--bridge-layer)
[🟢 STEP 1 — Upgrade your frontend login (REAL POST request)](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-step-1--upgrade-your-frontend-login-real-post-request)
[🟦 STEP 2 — Node.js backend (secure JWT auth)](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-step-2--nodejs-backend-secure-jwt-auth)
[Install](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#install)
[🔐 Server](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-server)
[🔐 Signup](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-signup)
[🔐 Login](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-login)
[🌉 STEP 3 — JWT middleware (protect routes)](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-step-3--jwt-middleware-protect-routes)
[🌐 STEP 4 — Protect API routes](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-step-4--protect-api-routes)
[🔗 STEP 5 — OAuth (GitHub / Google / Twitter / Instagram)](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-step-5--oauth-github--google--twitter--instagram)
[🔐 SECURITY FIXES for your UI (important)](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-security-fixes-for-your-ui-important)
[❌ DO NOT DO:](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-do-not-do)
[✅ DO THIS INSTEAD:](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-do-this-instead)
[🧩 How your final system works](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-how-your-final-system-works)
[🤖 About “Grok login”](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-about-grok-login)
[🚀 If you want next upgrade](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-if-you-want-next-upgrade)
[🔥 Option A (recommended)](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-option-a-recommended)
[🔥 Option B (advanced)](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-option-b-advanced)
[🔥 Option C](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki#-option-c)
[3D Dashboard Viewport.](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/3D-Dashboard-Viewport.)
[Caddy](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Caddy)
[Fictional Island Map Generation](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Fictional-Island-Map-Generation)
[frontend login form](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/frontend-login-form)
[Game Master: Realms Oasis](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Game-Master:-Realms-Oasis)
[Gateway](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Gateway)
[Gate‐Way_Paradise](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Gate%E2%80%90Way_Paradise)
[OASIS Gateway](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/OASIS-Gateway)
[Oasis Paradise Realm Orgins](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis-Paradise-Realm-Orgins)
[Oasis_map](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis_map)
[Oasis_Paradise_Realm_Gateway](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis_Paradise_Realm_Gateway)
[Oasis_Paradise_Realm‐Home_page](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/Oasis_Paradise_Realm%E2%80%90Home_page)
[OasisParadiseRealm Wiki](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/OasisParadiseRealm-Wiki)
[OasisParadiseRealm‐Wiki.md](https://github.com/OasisParadise/Oasis-Paradise-Realm-Portal/wiki/OasisParadiseRealm%E2%80%90Wiki.md)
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
Home · OasisParadise/Oasis-Paradise-Realm-Portal Wiki