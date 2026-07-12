# vibe-o-meter
You deserve to know which bars & clubs _really_ have the best vibe tonight. Don't waste your time & money.

_Launching soon, stay tuned!_

-----------------------------------------------------------------------------------------------------------------

# Vibe-o-Meter: Real-Time Nightlife Discovery Platform

A high-performance webapp providing real-time, personalized matches for _your_ ideal nightlife vibe in Singapore.

---

## 1. Product Strategy & Design Philosophy

### Core Problem

Let's be real. Normal people (you & I) probably only get to party max once a week.

We don't have time to waste time.
There's no greater buzzkill than the entire group paying and entering a club, only for it to be dead.

Traditional venue discovery is only through Instagram stories or posters.
These are either in the past, or sell a vision of what could the event could be.

`Vibe-o-Meter` understands that "vibes" are a time-sensitive commodity. They don't last forever, and you need to know _where_ you can find them _now_. 

### Product Design Challenges

**Problem 1: You wouldn't use most webapps at a club**

No one wants to be the guy who opens their bright phone screen in a movie hall.
Or the person ruining the group vibe by being distracted on their phone.

For Vibe-o-meter to work, the design interface is way more important than you would first think.

It must blend into the dark, be undisruptive to others and be absolutely intuitive.

Solution 1:
* **UI Minimalisms:** The application adopts a high-contrast, clutter-free dark mode layout leveraging glassmorphism components to lower interaction friction and accelerate visual hierarchy assessment.


**Problem 2: People don't club 24x7**

If you do (no shame), then you should join our team. We would love your research. 

But for most of us, we probably only club on Friday or Saturday nights from 10pm to 4am.
Anything outside of this is wasteful to our platform.

Solution 2:
* **Server-Driven Sync Windows:** Database engine mutations are constrained tightly to peak demand envelopes (Fridays and Saturdays, 22:00 SGT to 04:00 SGT). This approach dramatically cuts transactional operational costs while maximizing compute allocation efficiency when user velocity peaks.


**Problem 3: Accuracy is paramount to gaining users' trust**

If Vibe-o-meter says a place is full but it isn't, that's a problem.

Intentional or not, we cannot have outdated or incorrect input data to Vibe-o-meter.
We need to ensure that the input information is timely and location-accurate.

Solution 3:
* **Geofenced Data Governance:** Content creation vectors are tightly restricted by native hardware location boundaries. By employing hardware-enforced geofences, the system removes noise, deters remote spoofing, and achieves programmatic high-fidelity data validation before media entry ever reaches human moderation steps.

---

## 2. System Architecture

The end-to-end platform functions as a single, decoupled state machine using Supabase backend primitives and client side view states.

    [User App Interface]
    │
    ├── (1) Shared Location & Video Media ──> [Geofence Check: <100m Boundary]
    │                                                      │
    │                                               [Pass Validation]
    │                                                      │
    ▼                                                      ▼
    [Supabase Auth (Google)] ──> [Cache Profiles]      [Admin Moderation Queue]
    │
    [Admin Approve]
    │
    ▼
    [Supabase Client Engine] <── [State Cache Update] <─── [Supabase Db Engine]
    ▲                                                   ▲
    │                                                   │
    └─── (30-Min Cron Evaluation Event: 22:00-04:00) ───┘
    │
    ├── Evaluate Vibe-o-Meter Score
    ├── Fetch Crowd Matrices
    └── Apply 30m/60m State Decay Matrix

---

## 3. Engineering Decisions & Strategic Trade-offs

### High-Fidelity Geofencing Constraint
* **Decision:** The frontend utilizes the browser's native `navigator.geolocation` API to bound the camera and media dispatch components strictly to an orthogonal circle calculation within $100\text{m}$ of the targeting venue's true center.
* **Trade-off:** While this prevents user interaction outside physical premises, it ensures the core platform data feed possesses an uncompromised validation tier, mitigating content dilution and reducing administrative cleanup overhead.

### State-Preserving Decay Logic Matrix
* **Decision:** Rather than evaluating states context-free, the analytical calculation uses an active state tracking table that maintains historical context (`hist_vibe`).
* **Trade-off:** If input volumes collapse during high-traffic windows, the data loop does not instantly transition a space to a cold state ("Quiet"). It cascades into a tracking phase ("Cooling Down") if the preceding state matrix recorded "Prime Vibes." This protects the end-user interface from exhibiting volatile swings while maintaining accurate crowd flow vectors.

### Multi-Pillar Personalization Mapping
* **Decision:** Personalization maps preferences across multiple propietary metrics.
* **Trade-off:** Manual preferences establish user baselines, while the core schema natively supports structured fields for direct API ingestion matching top historical global tracks. This choice prioritizes near-term query execution performance while establishing structural stability for third-party OAuth integrations.

---

## 4. Tech Stack & Security Boundaries

Developed using Lovable.

### Stack Specification
* **Frontend Application Tier:** React.js (Vite compilation layer), Tailwind CSS abstraction, shadcn/ui layouts.
* **Backend Cloud Infrastructure:** Supabase (PostgreSQL Relational Storage engine, Edge Functions execution environment).
* **Location Mapping Services:** Leaflet.js / Mapbox GL JS engine layers.

### Security Architecture & Data Boundaries
* **Authentication Boundary:** Access tokens are managed via Google OAuth federated channels through Supabase Auth, establishing secure, stateless validation handles.
* **Row-Level Security (RLS):** Read visibility across the `venues` master matrix and public `check_ins` media nodes is granted globally. Write operations to the ingestion tracking nodes require verified user bearer tokens. Modifying public feed states requires administrative privilege claims.
* **Media Retention Control:** Media nodes utilize temporary, signed target reference strings rather than persistent asset paths, neutralizing external hotlinking options.

---

## 5. Proprietary Notice & Commercialization Bounds

This repository serves as a functional reference specification, technical architecture blueprint, and client application demonstration framework. All core structural engines, schema models, and orchestration parameters are represented openly. Proprietary operational configurations, production integration secrets, deployment definitions, and backend analytic execution pipelines are actively withheld to protect commercial intellectual property assets.
