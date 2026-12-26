<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/hero-mobile-dark.jpg">
  <source media="(max-width: 600px)" srcset="./assets/hero-mobile-light.jpg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-desktop-dark.jpg">
  <img src="./assets/hero-desktop-light.jpg" width="100%" alt="Eusebiu-Georgian David, C#, .NET and TypeScript. Projects: CVE Radar, NexusBlackBox, PC Health Monitor and Stoppage Strike, each with its main technologies.">
</picture>

# Eusebiu-Georgian David

Software developer working mainly in **C# and .NET**: web APIs, Windows desktop tools and the systems code underneath them. I also work in TypeScript, from React front ends to 3D simulations in the browser.

Târgoviște, Romania · [LinkedIn](https://www.linkedin.com/in/eusebiu-david-b273a9238)

## Stack

| Area | Technologies | Used in |
|---|---|---|
| Backend | C#, ASP.NET Core, EF Core, PostgreSQL, SQLite | CVE Radar, PC Health Monitor |
| Desktop | WPF, MVVM, Win32 interop, PDH counters | NexusBlackBox, PC Health Monitor |
| Frontend | TypeScript, React, TanStack Query, Vite | CVE Radar, Brick Game |
| 3D and simulation | Three.js, Rapier, fixed-step physics | Stoppage Strike, Nexus Drift District |
| Testing and delivery | xUnit, MSTest, Vitest, Playwright, Docker Compose | Across these projects |

## Projects

### CVE Radar

A vulnerability dashboard built on the official CVE List. A background service follows new and changed records, stores them, and serves them through a REST API to a React front end with search, filters, analytics and a watchlist.

```mermaid
flowchart LR
  A[Official CVE List] --> B[Hosted sync service]
  B --> C[Tolerant JSON parser]
  C --> D[(SQLite / PostgreSQL)]
  D --> E[ASP.NET Core API]
  E --> F[React front end]
```

<img src="./assets/cve-radar.jpg" width="100%" alt="CVE Radar feed: filters above a list of vulnerability records with severity scores">

- Synchronization is incremental: a saved cursor, bounded parallel downloads, retries with backoff, and content hashes that skip unchanged records.
- Dependencies point inward. The domain project depends on no framework.
- Rate limiting, a CORS allowlist, security headers and Problem Details errors.

`C#` `ASP.NET Core` `EF Core` `PostgreSQL` `React` `TypeScript` `Docker`

### NexusBlackBox

A flight recorder for Windows programs. It starts or attaches to a process, records child processes, modules, CPU, memory, threads and handles, then replays the session, compares two runs and draws a graph of what started what.

<img src="./assets/blackbox-graph.jpg" width="100%" alt="NexusBlackBox causal graph: a demo process starts cmd.exe, which starts conhost.exe and PING.EXE, with loaded modules listed below">

- Capture, analysis, storage and replay are separate projects that depend only on the core, never on the interface.
- Session archives carry a SHA-256 checksum, which reveals damaged or carelessly edited files.
- Executables are verified with WinVerifyTrust, for embedded and catalog signatures.

`C#` `.NET 10` `WPF` `Win32` `xUnit`

### Nexus PC Health Monitor

A desktop tool that finds out why a PC is slow right now. It samples CPU, memory, disk, network and processes, names the bottleneck, and reports it only when the problem lasts. Incidents are kept in SQLite.

<img src="./assets/pc-health.jpg" width="100%" alt="PC Health Monitor, in Romanian: a health score of 97 out of 100, no sustained problem, and the incident history">

`C#` `.NET 10` `WPF` `PDH` `SQLite` `MSTest`

### Games and simulation

<p>
  <img src="./assets/football.jpg" width="49%" alt="Stoppage Strike: a free kick in added time in front of a full stand">
  <img src="./assets/drift.jpg" width="49%" alt="Nexus Drift District: an orange car drifting through a wet city street at night">
</p>

- **Stoppage Strike: Football.** The match simulation runs at 120 steps a second, is fully seeded, and never imports the renderer. The goalkeeper sees the ball, never the player's input.
- **Nexus Drift District.** A test checks that a run is exactly equal at 30, 60 and 120 frames a second.
- **Mythic Card Foundry.** An idle card shop where arranging the display case is a puzzle, with versioned and migrated saves.
- **Brick Game 9999-in-1.** A handheld console rebuilt in 3D with React and Three.js, with eight playable games.

## Tests

| Project | Passing tests |
|---|---:|
| Stoppage Strike | 566 |
| PC Health Monitor | 170 |
| NexusBlackBox | 113 |
| Nexus Drift District | 57 |
| Mythic Card Foundry | 54 |
| Brick Game | 17 |
| CVE Radar (backend) | 10 |

Full local runs, 26 December 2026.

## Earlier work

A [volcano map with Folium](https://github.com/seby6191/map_vulcanoes), a learning exercise from 2022.
