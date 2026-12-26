# Nguyen Duc Hoang

**Unity Developer | Gameplay, Systems & Full-Stack Game Programmer**  
Ho Chi Minh City, Vietnam · 3.5+ Years Production Experience · Unity 6 / C# / URP / Mobile & WebGL

[![Email](https://img.shields.io/badge/Email-hoangndgcs18383%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hoangndgcs18383@gmail.com)
[![itch.io](https://img.shields.io/badge/Play_Demos-itch.io-FA5C5C?style=flat-square&logo=itch.io&logoColor=white)](https://hoang2607.itch.io)
[![GitHub](https://img.shields.io/badge/GitHub-hoangndgcs18383-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/hoangndgcs18383)
[![Resume PDF](https://img.shields.io/badge/Resume-Download_PDF-1D4ED8?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://github.com/hoangndgcs18383/hoangndgcs18383/blob/main/NguyenDucHoang_UnityDeveloper_CV.pdf)

---

Unity & C# Developer with **3.5+ years of professional experience** shipping commercial 2D/3D mobile, WebGL, and PC games across **Hyper-Casual, Puzzle, Racing, Casual Survival, Slots, Turn-Based, and Online 3D / MMORPG**. Strong focus on **Unity 6 (URP) architecture**, modular gameplay systems, physics & AI mechanics, memory/rendering optimization, automated EditMode/PlayMode testing, custom **Cloudflare Workers + D1** game backends, real-time WebSocket interactive apps, and end-to-end iOS/Android deployment.

---

## Work Experience

### Optimizer — Unity Developer
**04/2026 – Present**

- Diagnose, investigate, and resolve software bugs to improve application stability and runtime reliability.
- Research technical solutions and design API structures for room creation and meeting-related features.
- Explore and propose new software architecture approaches and modular system structures.

### PlayAds — Unity Developer
**09/2024 – 11/2025** · *Hyper-Casual, Puzzle & Slot Mobile Games*

- Developed and maintained core gameplay systems and reusable gameplay components across shipped iOS/Android titles (`Swingo!`, `Zoo Clash.IO`, `Goods Store: Sort Master`, `Block Jam: Bunny Dash`, `Collect Pills`, `Jackpot Riches`).
- Built a unified **custom SDK integration wrapper** covering Firebase Analytics, AdMob, IronSource, IAP, and third-party monetization/tracking SDKs for iOS and Android.
- Optimized mobile performance through **object pooling**, **Unity Addressables**, and client-side memory management.
- Led **iOS build & release pipelines** (native plugins, Xcode signing, TestFlight, App Store) and collaborated with Game Designers and QA to deliver soft-launch builds.

### SoFun — Unity Developer
**04/2024 – 09/2024** · *Online 2D Turn-Based Games*

- Developed gameplay features and interactive UI components for online 2D turn-based mobile games.
- Integrated `RESTful APIs` for player data synchronization and backend communication.
- Implemented **error handling and offline caching** to improve client reliability; partnered with Designers and QA to deliver stable builds.

### Topebox — Unity Developer
**08/2022 – 03/2024** · *Online 3D / MMORPG (`Mimiland`)*

- Implemented social gameplay systems including **in-game Chat**, **dynamic Story features**, **avatar customization**, and event-driven in-game activities.
- Optimized **3D rendering**, memory usage, and runtime performance across large-scale 3D map environments.
- Applied **object pooling** and resource management to reduce frame drops and loading stalls.

---

## Live & Shipped Games (Google Play · App Store · WebGL)

### 1. Neon Shift – Lane & Color — Multi-Platform Puzzle Racer (Unity 6)
**Indie Release (`v3.2.0`)** · `2026` · [Google Play](https://play.google.com/store/apps/details?id=games.hz.neonshiftpuzzlleracer) · [Play Live WebGL](https://nspr-api-prod.shelvoria-leaderboard.workers.dev/)

<!-- ![Neon Shift Gameplay](./assets/neon-shift.gif) -->

- Built and shipped a **100-level Story Race + Arcade + Daily Challenge** puzzle racer across **Android (AAB), WebGL, and Windows x64** in Unity 6 URP (`485+` C# scripts).
- Engineered a custom **Cloudflare Workers + D1** backend with Firebase RS256 JWKS auth, 4 leaderboard periods, versioned Cloud Save (`409` conflict merge), rate limiting, and chunked-gzip WebGL asset streaming.
- Applied `androidUseSwappy` frame pacing, `LineRenderer`/`CommandBuffer` reuse, and verified `45/45` pure-C# `ApiCore` unit tests alongside Windows smoke benchmarks (`58.6 FPS`, `p95 16.68 ms`).
- **Tech:** `Unity 6` `URP` `C#` `Addressables` `Cinemachine` `UniTask` `Cloudflare Workers` `D1` `Firebase` `AdMob`

### 2. Shelvoria: Triple Goods Sort — 3D/2D Sorting Puzzle (Unity 6)
**Indie Release (`v2.6.0`)** · `2026` · [Google Play](https://play.google.com/store/apps/details?id=com.hzeff.shelvoria) · [Android APK Releases](https://github.com/hoangndgcs18383/shelvoria-releases)

<!-- ![Shelvoria Gameplay](./assets/shelvoria.gif) -->

- Shipped a live triple-goods sorting puzzle with meta progression (*Kitty Town*, *Kitty Friends*, *Kitty Adventure*) in Unity 6 URP (`520+` C# scripts) with automated Android AAB/Fastlane and WebGL pipelines.
- Built a custom **Cloudflare Workers + D1** online service powering Global/Weekly/Daily Leaderboards, Firebase Auth + Google Sign-In, versioned Cloud Save (`409` conflict resolution), Friends system, and IP/UID rate limiting.
- Cut album-page memory allocations from **184 KB down to ~1.5 KB** and maintained **262/262 passing Unity EditMode tests**.
- **Tech:** `Unity 6` `URP` `C#` `Addressables` `UniTask` `Cloudflare Workers` `D1` `Firebase Auth/Remote Config` `AdMob` `IAP`

### 3. Swingo! — Physics-Based Grappling Game
**PlayAds (Team of 3)** · `04/2025 – 11/2025` · [App Store](https://apps.apple.com/us/app/swingo/id6752890137) · [Sensor Tower](https://app.sensortower.com/overview/game.swg.swingo?country=US)

<!-- ![Swingo Gameplay](./assets/swingo-gameplay.gif) -->

- Engineered a `Rigidbody2D` grappling and swinging system with custom rope constraints, velocity control, gravity/drag tuning, and high-speed collision handling for responsive 2D mobile feel.
- **Tech:** `Unity` `C#` `Rigidbody2D` `2D Physics`

### 4. Zoo Clash.IO / Animal Gothic Realm — Casual Survival Arena
**PlayAds → Indie Unity 6 Evolution** · `03/2025 – 2026` · [App Store](https://apps.apple.com/vn/app/zoo-clash/id6749734079?l=vi) · [Google Play](https://play.google.com/store/apps/details?id=game.zcl.zoo.clash) · [Play on itch.io](https://hoang2607.itch.io/zooclashio)

<!-- ![Zoo Clash Gameplay](./assets/zoo-clash-gameplay.gif) -->

- Built the arena survival loop with tier-based evolution, food collection, live leaderboard updates, and tuned multi-entity bot AI target selection.
- Evolved the codebase into **Animal Gothic Realm** (Unity 6 URP + `ZeffStudioFrameWork`, `404+` C# scripts) adding Castle Survival, Toy Combat/Wardrobe systems, and Toy Plastic UI (`v0.0.2` Android AAB).
- **Tech:** `Unity 6` `C#` `ZeffStudioFrameWork` `AI Behavior` `Addressables` `UniTask` `Firebase` `AdMob`

### 5. Goods Store: Sort Master & Block Jam: Bunny Dash / Mochi Hop
**PlayAds → Indie Unity 6 Evolution** · `05/2025 – 2026` · [Sort Master (itch.io)](https://hoang2607.itch.io/goods-store-sort-master) · [Bunny Dash (itch.io)](https://hoang2607.itch.io/block-jam-bunny-dash)

- **Goods Store: Sort Master:** Architected slot-based triple-shelf matching, combo chains, dynamic slot-shifting, and Addressables memory optimization.
- **Block Jam: Bunny Dash / Mochi Hop (`v1.0.0` AAB):** Built grid-based block sliding, responsive touch input, timed challenges, locks/keys/boosters, and Unity 6 `BlockJam.*` ScriptableObject level architecture (`572+` C# scripts).

### Other Commercial Titles

| Game | Period | Highlights |
|---|---|---|
| **Collect Pills** *(Arcade)* | `04/2025 – 11/2025` | Color-matching gameplay loop, combo scoring, mobile runtime stability & performance optimization |
| **Jackpot Riches – Casino Slots** | `10/2024 – 03/2025` | `WebSocket` event handling for synchronized slot gameplay, asset loading & runtime resource optimization |
| **Freaky Ball** *(Hyper-Casual)* | `12/2023 – 03/2024` | Core hyper-casual gameplay loop, monetization flows, `Firebase` & `AdMob` integration |
| **Mimiland** *(3D MMORPG — Topebox)* | `08/2022 – 03/2024` | Social interactions, avatar customization, in-game Chat, dynamic Story system & large-scale 3D optimization |

---

## Flagship Indie Unity 6 & Interactive Live Projects (2026)

| Project | Stack & Scale | Engineering Highlights |
|---|---|---|
| **Outbreak: Zone 13** *(3D Zombie Survival)* | `Unity 6.3 LTS` `URP 3D` `NavMesh` `Input System` (`777` C# scripts) | Mobile-first 3D zombie survival featuring NavMesh zombie/auto-play AI, modular ScriptableObject Combat/Inventory/Building/World systems, **122 EditMode + 100 PlayMode test scripts**, and 195 Editor tools |
| **Chibi Cozy Farm** *(3D Farming Sim)* | `Unity 6.3 LTS` `URP 3D` `Addressables` `Node.js` (WebGL · Windows · Android) | 64-plot 3D cozy farming sim with bulk planting, animals, crafting, Save v4, custom `Chibi Farm/Flower` shader; profiled at **107 batches / 22 SetPass calls**, **343/343 Unity EditMode** + **228/228 Server tests** passing |
| **WarLive** *(3D TikTok LIVE Battle)* | `Three.js 0.170` `Node.js` `WebSocket` (Live-Deployed) | Real-time interactive 3D faction war driven by TikTok LIVE comments/likes/gifts: 70×172m 3-lane battlefield, 7 unit archetypes (incl. flying dragons), 6-mode cinematic AI camera, adaptive FPS quality scaling (`<40 FPS`), crash-resilient state snapshots, Web Admin & automated analytics reports |
| **OrderNhacLive** *(Live Stream Suite)* | `Node.js` `WebSocket` `CoreWebView2` (Live-Deployed Desktop App) | Single-process multi-window `CoreWebView2` desktop app for TikTok LIVE streamers: priority YouTube music queue, 3D mascot overlay, 8-theme Subathon timer, 6-theme Top-Likes leaderboard, VIP entrance movies, and AI TTS comment reader with Windows SpeechSynthesis failover |

---

## Open-Source Unity UPM Packages

| Repository | Description | Key Highlights |
|---|---|---|
| **[ZeffStudioFrameWork](https://github.com/hoangndgcs18383/ZeffStudioFrameWork)** | Modular UPM Unity Framework (`v0.7.0`) | Explicit-ownership Addressables, Pooling, Encrypted Multi-slot Save, Async StateMachine, Layered UI, RedDot Tree, Localization, Procedural Tweening, UI Toolkit Editor tools, optional UniTask & Unit Tests |
| **[SAGE Addressables UI](https://github.com/hoangndgcs18383/sage-addressables-ui-0.1.0)** | Reusable UPM UI & Asset Loader (`v0.2.0`) | Decoupled Addressables screen loader & UI navigation stack with sample scene and validation workflow |
| **[Recycleable Scroll Rect](https://github.com/hoangndgcs18383/Recycleable-Scroll-Rect)** | High-Performance Unity UI Package | Dynamically recycles scroll list items to minimize instantiation spikes and GC allocations on large lists |

---

## Rapid Gameplay Prototypes (08–09/2026)

| Prototype | Core Mechanics Implemented |
|---|---|
| **Smash Arena** | Physics-driven movement, collision/bounce mechanics, slow-motion, health/shield systems, wave spawning, pooled VFX |
| **Gravity Slash** | Gravity-driven movement with adjustable acceleration/drag, orbital motion, high-speed slash attacks, gravity zones |
| **Aegis Storm** | Multi-shield loadout system, bash-based projectile parries, enemy archetypes, wave stat scaling, pooled combat VFX |
| **Spectrum Slayer** | Red/blue polarity combat states, color-reactive hazards & zones, bombs, black-hole forces, pooled world chunks |
| **Drift Slash: Neon Takedown** | Mobile drift driving controls, acceleration & nitro boost, enemy pursuit/collision combat, survival scoring |
| **Spirit Jack** | Twin-stick shooter prototype featuring time-freeze mechanics, physics-based combat, and responsive mobile touch controls |

---

## Technical Stack

| Category | Skills & Tools |
|---|---|
| **Engine & Programming** | Unity 6 (`6000.x`) / Unity 2D & 3D, URP, C#, OOP, Design Patterns, Async / UniTask, JavaScript / TypeScript, Three.js |
| **Gameplay Systems** | Modular Gameplay Architecture, Physics (`Rigidbody2D`/3D), Combat & Projectiles, NavMesh & Enemy AI / FSM, Procedural Spawning, Event-Driven Systems, uGUI & UI Toolkit, Cinemachine, Mobile Touch Controls |
| **Optimization & QA** | Object Pooling, Memory & Allocation Profiling, Unity Profiler, Addressables, 3D Batching / Render Optimization, Android Swappy, EditMode & PlayMode Automated Testing |
| **Backend & Services** | Cloudflare Workers & D1, Node.js, RESTful APIs, WebSockets, Offline Caching, Firebase (Auth / Analytics / Remote Config), AdMob & UMP, IronSource, IAP, Custom Native SDK Wrappers |
| **Tooling & Release** | Git, Unity Editor Tooling, UPM Package Authoring, CoreWebView2, Fastlane, Android (APK/AAB), iOS (Xcode, TestFlight, App Store), WebGL, Windows x64 |

---

## Education & Certification

- **FPT Greenwich** · B.Sc. in Website & Mobile Programming (`10/2018 – 08/2022`) · *Graduated with Good Standing*
- **The Game Developer Fresh Program** · Certificate of Achievement (`01/2023 – 03/2023`) · *Completed with Good Standing*

---

## Contact

Open to **Unity Developer / Gameplay & Systems Programmer** opportunities.

- **Email:** [hoangndgcs18383@gmail.com](mailto:hoangndgcs18383@gmail.com)
- **itch.io:** [hoang2607.itch.io](https://hoang2607.itch.io)
- **GitHub:** [github.com/hoangndgcs18383](https://github.com/hoangndgcs18383)
- **Location:** Ho Chi Minh City, Vietnam *(Phone number available in HR PDF CV / upon request)*
