# MRT3D Sim

A browser-based 3D simulation of an MRT Jakarta station with a live operations dashboard.

> **Concept/demo — not an official MRT Jakarta product. All operational data is simulated.**

Built by Dida Patria · [github.com/didapatria](https://github.com/didapatria)

Product decisions, design and review are by the owner; most of the code was written with AI coding agents (Claude Code).

![MRT3D Sim — simulated Bundaran HI station, 3D view](https://raw.githubusercontent.com/mrt3d-sim/viewer/main/docs/media/demo-light.gif)

*Simulation recording: a train arrives, an escalator goes out of service, and the dashboard alert leads to it in 3D.*

## What it is

MRT3D Sim simulates a day at Bundaran HI station. Trains run on both platforms to the
public timetable, crowds build up at peak hours, and escalators, lifts and incidents are tracked.
The 3D viewer shows the station from the street and entrances down to the platforms and inside the
trains, with the light following the simulated time of day. The dashboard is the control room view:
an overview of the North–South line, then headway, platform load, facilities and alerts for the
station, with demo controls. Both read one simulated world, so they always agree.

| Dashboard, station view (light) | Dashboard, all-stations view (dark) |
| --- | --- |
| ![Dashboard station view in light theme: 19 of 20 facilities in service, an escalator alert with the Show in 3D link, track occupancy, platform table and simulation controls](https://raw.githubusercontent.com/mrt3d-sim/dashboard/main/docs/media/station-light-en.png) | ![Dashboard all-stations view in dark theme: North–South line map with Bundaran HI simulated, station summary and the active escalator alert](https://raw.githubusercontent.com/mrt3d-sim/dashboard/main/docs/media/network-dark-en.png) |

## Status

| Phase | Scope | State |
|---|---|---|
| 0 | Research, BRD, PRD, architecture, design system, repo skeletons | ✅ Done |
| 1 | **Bundaran HI** (underground terminus): station, street and entrances, train interiors, time of day, dashboard with line overview | ✅ Done |
| 2 | Dukuh Atas (interchange) | Parked |
| 3 | Full North–South line with drill-down into stations | Parked |

## How it fits together

```mermaid
flowchart TB
  %% The order of the lines sets the layout; render after a change.
  AUTH["auth<br/>Rust: Axum + tonic"]
  PLAT["platform (private)<br/>contracts"]
  WEB["web<br/>Astro, static"]
  DB[("PostgreSQL")]
  API["api<br/>Go + Gin"]
  DASH["dashboard<br/>React + Vite"]
  SIM["simulator<br/>Go"]
  VIEW["viewer<br/>React Three Fiber"]
  DOCS["api-docs<br/>Astro Starlight + Scalar"]
  MQ[("RabbitMQ")]
  ASSETS["assets<br/>scripted 3D pipeline"]
  CMS["cms<br/>Rust: Axum + Leptos"]
  CMS -- "accounts (gRPC),<br/>public keys" --> AUTH
  VIEW -- "reads the session" --> AUTH
  WEB -. "links" .-> DOCS
  CMS --- DB
  SIM <-- "events, commands" --> MQ
  API <-- "WebSocket + REST" --> VIEW
  ASSETS -. "glTF" .-> VIEW
  CMS -- "publish: content bundle,<br/>commit via GitHub" --> WEB
  WEB -. "links" .-> DASH
  API <-- "WebSocket + REST" --> DASH
  API -- "public keys" --> AUTH
  DASH -- "sign in" --> AUTH
  MQ -- "account events" --> CMS
  PLAT -. "OpenAPI / AsyncAPI" .-> DOCS
  WEB -. "links" .-> VIEW
  WEB -. "links" .-> CMS
  MQ <-- "events, commands" --> API
  DASH -. "3D deep link" .-> VIEW
  AUTH --- DB
  AUTH -- "account events" --> MQ
  API --- DB
```

## Repositories

| Repo | Stack | What it does |
|---|---|---|
| [simulator](https://github.com/mrt3d-sim/simulator) | Go | Tick-based station world: trains, crowds, facilities, incidents, time acceleration |
| [api](https://github.com/mrt3d-sim/api) | Go + Gin, PostgreSQL | REST, WebSocket live stream, control commands, alert history, replay mode |
| [web](https://github.com/mrt3d-sim/web) | Astro | Static landing page (ID/EN): what and why, architecture, station facts with sources; its content is a file that `cms` commits |
| [cms](https://github.com/mrt3d-sim/cms) | Rust: Axum + Leptos, PostgreSQL | Content service for the landing page: texts, navigation, footer and station facts in Indonesian and English, with drafts, checks, releases and an admin interface; publishing commits them to `web` |
| [auth](https://github.com/mrt3d-sim/auth) | Rust: Axum + tonic, PostgreSQL | Identity service: one sign-in for the dashboard and the admin, roles and permissions, signed tokens; accounts are managed in the admin of `cms`, over gRPC |
| [api-docs](https://github.com/mrt3d-sim/api-docs) | Astro Starlight + Scalar | REST (OpenAPI), event (AsyncAPI) and gRPC reference of `api`, `cms` and `auth`, in Indonesian and English |
| [dashboard](https://github.com/mrt3d-sim/dashboard) | React + Vite | Ops panel: line overview, headway, platform load, facilities, alerts, demo controls |
| [viewer](https://github.com/mrt3d-sim/viewer) | React + Vite + React Three Fiber | 3D station: street and entrances, trains with interiors, crowds, time of day, popups, incidents, cutaway overview |
| [assets](https://github.com/mrt3d-sim/assets) | Headless Blender scripts + gltf-transform | Scripted station shell, Tripo3D props, Lottie splash, asset manifest |

`platform` is a private companion repo (members only) that holds the shared API/event contracts
and the one-command local stack (`make up`).

## Try it

The dashboard and the viewer each run alone in **mock mode**, playing a recording of the
morning peak — no backend needed. You need Git, pnpm and Node 24 or newer; `.nvmrc` pins 26. Run
either line from an empty folder:

```bash
git clone https://github.com/mrt3d-sim/viewer && cd viewer && pnpm install && pnpm dev:mock        # http://localhost:5174
git clone https://github.com/mrt3d-sim/dashboard && cd dashboard && pnpm install && pnpm dev:mock  # http://localhost:5173
```

Without the `assets` repo the viewer shows a placeholder scene (simple boxes). For the real station
models, clone `assets` next to `viewer` and pull its built files (`dist/`, about 25 MB) before starting
the viewer:

```bash
git lfs install   # once per machine
# in the folder that holds viewer/
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/mrt3d-sim/assets && cd assets && git lfs pull -I "dist/**"
```

The viewer serves `../assets/dist` at `/assets` (set `ASSETS_DIR` to use another folder). Each
repo's README and `SETUP.md` have the full setup notes.

In the full stack everybody can watch. Only the apps where you can change something, the dashboard and the admin, have a
sign-in. A visitor can play a recording in the dashboard instead, with controls of its own.

## Principles

- One main framework per repo; Go in `simulator` and `api`, Rust in `cms` and `auth`.
- Public data only; no credentials or internal systems, ever.
- Contract-first: contracts change first, consumers follow.
- Every phase ends in something you can demo in three minutes.

## Licence

Code is MIT (`LICENSE` in each repo); documentation and generated assets are CC BY 4.0
(`LICENSE-docs`). Third-party parts keep their own licence (for example the Archivo font, SIL OFL
1.1); each repo names them. MRT Jakarta names and station names belong to their owners.
