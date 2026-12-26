# MRT3D Sim

A browser-based 3D simulation of an MRT Jakarta station with a live operations dashboard.

> **Concept/demo — not an official MRT Jakarta product. All operational data is simulated.**

Built by Dida Patria · [github.com/didapatria](https://github.com/didapatria)

Product decisions, design and review are by the owner; most of the code was written with AI coding agents (Claude Code).

![MRT3D Sim — simulated Bundaran HI station, 3D view; the train's arrival is sped up 3x](https://raw.githubusercontent.com/mrt3d-sim/viewer/main/docs/media/demo-light.gif)

*Simulation recording: a train arrives (sped up 3x), an escalator goes out of service, and the dashboard alert leads to it in 3D (real time, with cuts).*

Live, no account needed:

- About the project: **https://mrt3d.didapatria.com** (Indonesian), https://mrt3d.didapatria.com/en/ (English)
- 3D view: https://3d.mrt3d.didapatria.com
- Dashboard: https://dash.mrt3d.didapatria.com
- API docs: https://docs.mrt3d.didapatria.com/en/

## What it is

MRT3D Sim simulates a day at Bundaran HI station. Trains run on both platforms to the
public timetable, crowds build up at peak hours, and escalators, lifts and incidents are tracked.
The 3D view shows the station from the streets round it and the entrances down to the platforms and inside the
trains, with the light following the simulated time of day. The dashboard is the control room view:
an overview of the North–South line, then headway, platform load, facilities and alerts for the
station. Both read the same simulated world. A signed-in operator can control it; everybody else watches.

- **Floor switch.** Street, ticket hall, platform or everything: the 3D view shows one floor at a time from above.
- **Real time, and a peak hour to choose.** The station keeps Jakarta time, so it is quiet for most of the day and closed at night. The 3D
  view and the dashboard open in real time at every hour. "See the peak hour" plays a recording of a weekday morning, 06:55 to 07:50,
  and "See real time" leads back. A chip beside the clock always says which of the two you see.
- **Car-free Sunday.** Every Sunday from 05:30 to 10:00 the road of the 3D view belongs to walkers, runners and cyclists, as on the
  car-free day in Jakarta, and the buses go on. The clock of the 3D view offers a recording of it on any day.
- **Guided tour.** Six steps on the first visit, in the 3D view and in the dashboard.
- **Indonesian and English, light and dark, desktop and phone.**

| Floor switch | Guided tour, first steps (the way to the platform is sped up 1.5x) |
| --- | --- |
| ![The floor switch at work: a pointer picks the street, the ticket hall, the platform and then the whole station, and the 3D view shows only that floor from above](https://raw.githubusercontent.com/mrt3d-sim/viewer/main/docs/media/floors.gif) | ![The first steps of the guided tour: a card at the street entrance, then the camera goes down to the platform where a train arrives, sped up 1.5x](https://raw.githubusercontent.com/mrt3d-sim/viewer/main/docs/media/tour.gif) |

![Dashboard and 3D view side by side at the same second of the recording: escalator 2 stops, the dashboard raises an alert, and the escalator turns red in 3D](https://raw.githubusercontent.com/mrt3d-sim/viewer/main/docs/media/same-mode.gif)

*The dashboard and the 3D view at the same second of the recording.*

| Dashboard, station view (light) | Dashboard, all-stations view (dark) |
| --- | --- |
| ![Dashboard station view in light theme: 19 of 20 facilities in service, an escalator alert with the Show in 3D link, track occupancy and the platform table](https://raw.githubusercontent.com/mrt3d-sim/dashboard/main/docs/media/station-light-en.png) | ![Dashboard all-stations view in dark theme: North–South line map with Bundaran HI simulated, station summary and the active escalator alert](https://raw.githubusercontent.com/mrt3d-sim/dashboard/main/docs/media/network-dark-en.png) |

| Ticket hall alone (3D view, dark) | An alert, seen in 3D (light) |
| --- | --- |
| ![3D view of the ticket hall alone from above in the dark theme: security checks before the ticket gates, a side exit, stairs and escalators, people](https://raw.githubusercontent.com/mrt3d-sim/viewer/main/docs/media/concourse-dark-en.png) | ![3D view on the platform: Escalator 2 is out of service, it glows red under a marker and the alert says so in words](https://raw.githubusercontent.com/mrt3d-sim/viewer/main/docs/media/incident-light-en.png) |

| The whole station (light) | Entrance A at 17:55 (dark) |
| --- | --- |
| ![3D view of the whole station from above in the light theme: transparent walls, the ticket hall over the platform, trains on both tracks](https://raw.githubusercontent.com/mrt3d-sim/viewer/main/docs/media/overview-light-en.png) | ![Street level at 17:55 in the dark theme: Entrance A with its canopy lights, a bicycle rack and people on the pavement, cars on the road and palms under an orange dusk sky](https://raw.githubusercontent.com/mrt3d-sim/viewer/main/docs/media/entrance-dusk.png) |

Streets in the 3D view: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

## Numbers

| 3D view, first visit | Desktop, 40 Mbit/s | Phone, throttled 4G |
|---|---|---|
| Ready to use after | 1.7 s (was 13.4 s) | 4.7 s (was 22.7 s) |
| Downloaded in all | 10.8 MB (was 19.3 MB) | 7.8 MB (was 19.3 MB) |

"Was" is before the station was loaded in stages. The times were measured side by side on 22 December 2026, with other programs
running; on a quiet computer the version of 27 December is ready after 1.4 s and 3.3 s, with the streets complete in its first picture.
All of it in Chrome on a MacBook Air M1 with a local server; the phone is a phone-sized window with a slower line and processor, not a
real phone.

Every push to `main` is tested on GitHub: about 9 minutes for `viewer`, 10 to 13 for `cms` (about 22 when its dependencies change), 4 to 5
for `auth` and `web`, and about 3 or less for the others (December 2026). In the six repos with browser tests, a push that changes only
documents skips those tests.

## Status

| Phase | Scope | State |
|---|---|---|
| 0 | Research, BRD, PRD, architecture, design system, repo skeletons | ✅ Done |
| 1 | **Bundaran HI** (underground terminus): station, street and entrances, train interiors, time of day, dashboard with line overview | ✅ Done |
| 1 | `auth` and `cms`: one sign-in with roles, an admin for the landing page content and for accounts | ✅ Done |
| 2 | Dukuh Atas (interchange) | Parked |
| 3 | Full North–South line with drill-down into stations | Parked |

## How it fits together

```mermaid
flowchart TB
  %% The order of the lines sets the layout; render after a change. An arrow shows which way data flows.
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
  AUTH <-- "session, public keys,<br/>accounts (gRPC)" --> CMS
  AUTH -- "session" --> VIEW
  CMS <--> DB
  SIM <-- "events, commands" --> MQ
  API <-- "WebSocket + REST" --> VIEW
  ASSETS -. "glTF" .-> VIEW
  CMS -- "latest release,<br/>content bundle" --> WEB
  API <-- "WebSocket + REST" --> DASH
  AUTH -- "public keys (JWKS)" --> API
  AUTH -- "session" --> DASH
  MQ -- "account events" --> CMS
  PLAT -. "OpenAPI / AsyncAPI / proto" .-> DOCS
  MQ <-- "events, commands,<br/>account events" --> API
  DASH -. "3D deep link" .-> VIEW
  AUTH <--> DB
  AUTH -- "account events" --> MQ
  API <--> DB
```

Arrows show which way data flows; dotted lines are files and links. `web` also links to every app.

## Repositories

| Repo | Stack | What it does |
|---|---|---|
| [simulator](https://github.com/mrt3d-sim/simulator) | Go | Tick-based station world: trains, crowds, facilities, incidents, time acceleration |
| [api](https://github.com/mrt3d-sim/api) | Go + Gin, PostgreSQL | REST, WebSocket live stream, control commands, alert history, replay mode |
| [web](https://github.com/mrt3d-sim/web) | Astro | Static landing page (ID/EN): what and why, architecture, station facts with sources; it takes each new release of `cms` without a deploy |
| [cms](https://github.com/mrt3d-sim/cms) | Rust: Axum + Leptos, PostgreSQL | Content service for the landing page: texts, navigation, footer and station facts in Indonesian and English, with drafts, checks, releases and an admin interface; a published release is on the page within about two minutes |
| [auth](https://github.com/mrt3d-sim/auth) | Rust: Axum + tonic, PostgreSQL | Identity service: one sign-in for the dashboard and the admin, roles and permissions, signed tokens; accounts are managed in the admin of `cms`, over gRPC |
| [api-docs](https://github.com/mrt3d-sim/api-docs) | Astro Starlight + Scalar | REST (OpenAPI), event (AsyncAPI) and gRPC reference of `api`, `cms` and `auth`, in Indonesian and English |
| [dashboard](https://github.com/mrt3d-sim/dashboard) | React + Vite | Ops panel: line overview, headway, platform load, facilities with search, alerts; demo controls for a signed-in operator, the peak-hour recording for everybody |
| [viewer](https://github.com/mrt3d-sim/viewer) | React + Vite + React Three Fiber | 3D station: street and entrances, trains with interiors, crowds, time of day, popups, incidents, floor switch, guided tour |
| [assets](https://github.com/mrt3d-sim/assets) | Headless Blender scripts + gltf-transform | Scripted station shell, Tripo3D props, asset manifest |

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
models, clone `assets` next to `viewer` and pull its built files (`dist/`, about 15 MB) before starting
the viewer:

```bash
git lfs install   # once per machine
# in the folder that holds viewer/
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/mrt3d-sim/assets && cd assets && git lfs pull -I "dist/**"
```

The viewer serves `../assets/dist` at `/assets` (set `ASSETS_DIR` to use another folder). Each
repo's README and `SETUP.md` have the full setup notes.

In the full stack, watching needs no account. Only the dashboard's live controls and the content admin require sign-in.
Visitors can play the peak-hour recording in the dashboard and control its playback.

## Principles

- One main framework per repo; Go in `simulator` and `api`, Rust in `cms` and `auth`.
- Public data only; no credentials or internal systems, ever.
- Contract-first: contracts change first, consumers follow.
- Every phase ends in something you can demo in three minutes.

## Feedback

Something looks wrong, or you have an idea? Write in the [discussions](https://github.com/mrt3d-sim/.github/discussions), in
Indonesian or English. A bug with steps fits best as an issue in the repo it is about.

## Licence

Code is MIT (`LICENSE` in each code repo); documentation and generated assets are CC BY 4.0
(`LICENSE-docs`). Third-party parts keep their own licence (for example the fonts Archivo and Sometype Mono, SIL
OFL 1.1); each repo names them. MRT Jakarta names and station names belong to their owners.
