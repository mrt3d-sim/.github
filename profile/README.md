# MRT3D Sim

> **Concept/demo — not an official MRT Jakarta product. All operational data is simulated.**

A browser-based 3D simulation of an MRT Jakarta station with a live operations dashboard.
Trains run on both platforms to the real public timetable, crowds build up at peak hours, and every
train, platform and facility can be clicked for live stats, crowding and alerts. The 3D view and the
dashboard stay in sync because both read one simulated world.

## Status

| Phase | Scope | State |
|---|---|---|
| 0 | Research, BRD, PRD, architecture, design system, repo skeletons | ✅ Done |
| 1 | **Bundaran HI Bank Jakarta** (underground terminus), M1.1–M1.8 | ✅ Done |
| 2 | Dukuh Atas BNI (interchange) | Parked |
| 3 | Full North–South line with drill-down into stations | Parked |

## How it fits together

```mermaid
flowchart LR
  SIM[simulator<br/>Go] -- events --> MQ[(RabbitMQ)]
  MQ --> API[api<br/>Go + Gin]
  API -- commands --> MQ
  MQ -- commands --> SIM
  API --- DB[(PostgreSQL)]
  API -- WebSocket --> VIEW[viewer<br/>React Three Fiber]
  API -- WebSocket --> DASH[dashboard<br/>React + Vite]
  API -- REST --> WEB[web<br/>Astro]
  DOCS[api-docs<br/>Astro Starlight] -. reads contracts .- PLAT[platform]
  ASSETS[assets<br/>scripted 3D pipeline] -. glTF .-> VIEW
```

## Repositories

| Repo | Stack | What it does |
|---|---|---|
| [simulator](https://github.com/mrt3d-sim/simulator) | Go | Tick-based station world: trains, crowds, facilities, incidents, time acceleration |
| [api](https://github.com/mrt3d-sim/api) | Go + Gin, PostgreSQL | REST, WebSocket live stream, control commands, alert history, replay mode |
| [web](https://github.com/mrt3d-sim/web) | Astro | Landing page (ID/EN), station facts, architecture |
| [api-docs](https://github.com/mrt3d-sim/api-docs) | Astro Starlight + Scalar | API and event reference |
| [dashboard](https://github.com/mrt3d-sim/dashboard) | React + Vite | Ops panel: headway, platform load, facilities, alerts, demo controls |
| [viewer](https://github.com/mrt3d-sim/viewer) | React + Vite + React Three Fiber | 3D station: trains, crowds, popups, incidents, cutaway overview |
| [assets](https://github.com/mrt3d-sim/assets) | Headless Blender scripts + gltf-transform | Scripted station shell, Tripo3D props, Lottie splash, asset manifest |

`platform` is a private companion repo (contracts, docs) that holds the shared API/event contracts
and the one-command local stack.

## Try it

The dashboard and the viewer each run alone in **mock mode**, playing a recorded event fixture — no
backend needed. Run either line from an empty folder:

```bash
gh repo clone mrt3d-sim/viewer && cd viewer && pnpm install && pnpm dev:mock        # http://localhost:5174
gh repo clone mrt3d-sim/dashboard && cd dashboard && pnpm install && pnpm dev:mock  # http://localhost:5173
```

Without the `assets` repo the viewer shows a placeholder scene (simple boxes). For the real station
models, clone `assets` next to `viewer` and pull its LFS files before starting the viewer:

```bash
gh repo clone mrt3d-sim/assets   # in the folder that holds viewer/
git lfs install                  # once per machine
cd assets && git lfs pull
```

The viewer serves `../assets/dist` at `/assets` (set `ASSETS_DIR` to use another folder). Each
repo's README and `SETUP.md` have the full setup notes.

## Principles

- One main framework per repo; Go only in `simulator` and `api`.
- Public data only; no credentials or internal systems, ever.
- Contract-first: contracts change first, consumers follow.
- Every phase ends in something you can demo in three minutes.

## Licence

Code is MIT; documentation and generated assets are CC BY 4.0 — see each repo's `LICENSE` and
`LICENSE-docs`. MRT Jakarta names and station names belong to their owners.
