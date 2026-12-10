# WatchNest

**Frozen** at product `0.12.0`. This repository is not in active development.
There is no public site. The project builds and runs locally.

WatchNest is a personal watch diary: log what you watched, on any date —
personal library first, smarter planning as it grows.

## Snapshot

Early personal product, now frozen: one person, one library, and an editable
diary of watches. Not a family planner and not a production SaaS.

| | |
| --- | --- |
| Status | **Frozen** at `0.12.0`. No further work in this repository. |
| Run | Local build only. No public demo and no deploy from GitHub Actions. |

### Цель

Репозиторий заморожен на продукте `0.12.0`. Публичного адреса нет:
проект собирается и запускается локально.

Проект служил инженерной практикой полного цикла: доменная модель, API,
данные, CI и рабочий деплой. Фронтенд целиком собран вайбкодингом.

WatchNest — органайзер просмотра видео. В текущем контуре живут история
просмотров и собственный каталог. Планы, оценки и ограничения по времени —
направление роста, не этот срез.
Данные этого контура — потенциальный материал для агента при построении
рекомендаций.

Следующий этап — исследование персональных рекомендаций и сигналов,
которые делают их полезнее. Одна из гипотез — неопубликованные черновики
рецензий как сигнал предпочтений.

### Product line

| Version | What landed |
| --- | --- |
| `0.1.0` | Runnable personal library across modules |
| `0.2.0` | Browser register/login and per-user isolation |
| `0.3.0` | Durable accounts and library on PostgreSQL |
| `0.4.0` | Public demo on a Yandex Cloud VM |
| `0.5.0` | Watch-history archive (browse by day) |
| `0.6.0` | PlanToday and a dated forward plan |
| `0.7.0` | Correct past watch-history days |
| `0.8.0` | Opt-in: treat planned titles as watched |
| `0.9.0` | Owned title catalog and closed `/cms/` editor |
| `0.10.0` | Demonstration CMS accounts; public CMS demo login |
| `0.11.0` | PostgreSQL-only API runtime; Docker required for JVM tests |
| `0.12.0` | Viewer is an editable watch diary; quota and dated plans out of MVP |

Patch cuts (`0.4.1`, `0.5.1`, `0.5.2`, `0.8.1`) are in `RELEASES.md`.

### Stack

Java 25, Spring Boot 3.5, React + Vite (Node 24), PostgreSQL 18, Gradle.
GitHub Actions does not run tests or deploy.

## Current state

The repository is frozen at `0.12.0`. The viewer is an editable watch diary.
PlanToday, dated forward plans, `treatPlanAsWatched`, and weekday/weekend
episode limits are out of this MVP (`BACKLOG.md`). Run it on this machine:
`bootRun` and `./gradlew dev` need native PostgreSQL. GitHub Actions does not
run the test suite or publish a demo.
The owned title catalog and closed `/cms/` editor remain in the source tree.
CMS sign-in stays separate from the viewer; accounts are provisioned out of
band (no CMS registration).
Diary titles are free text — they are not linked to catalog ids. After login
the home is a monthly diary; today is a normal editable day; any `watchedOn`
date can be added, renamed, or deleted. Login handles are canonical lowercase.
The last cut is browser auth, per-user libraries, and durable PostgreSQL on a
local machine.

What the local build contains:

- Register / login (username + password) with HTTP session and CSRF
- Isolated personal library per authenticated user
- Username menu: Log out
- Monthly watch diary: browse any month; edit any day (add, rename, delete)
- Closed catalog editor at `/cms/`: sign-in, search/list/create/edit/delete
  titles (`FILM`, `TV_SERIES`, `MINI_SERIES`, `TV_SHOW`). Demonstration
  accounts see the same controls; blocked writes show an alert and do not
  change the catalog
- Accounts, library, and catalog rows stay in local PostgreSQL (CMS login does
  not survive a process restart)
- Local stack: `identity` + `planner` + `catalog` + Spring Boot API + viewer
  SPA + CMS SPA

Some deferred ideas are in `BACKLOG.md`; that list is not a full plan.

## Plan

Not in progress. This repository is frozen. The last written direction was a
planner that combines:

- **Planning and screen-time control** — quotas, remaining time, and schedules
  that respect limits instead of endless browse-and-play.
- **An analysis agent** — use watch history, reviews, ratings, and stated
  wishes to suggest titles and plans for a person or household.
- **Family and collaborative viewing** — shared sessions and plans that balance
  several people’s tastes, constraints, and preferences.

This repository is a Gradle multi-module monorepo. `frontend` is included in
Gradle as a thin orchestration module that still builds with npm/Vite.

## Modules

| Module | Docs | Role |
| --- | --- | --- |
| `root` | [`ROOT_README.md`](ROOT_README.md) | Project infrastructure (Gradle, scripts, rules, release files) |
| `identity` | [`identity/README.md`](identity/README.md) | Accounts / credentials domain |
| `planner` | [`planner/README.md`](planner/README.md) | Domain: profile, plans, watch events, quotas |
| `catalog` | [`catalog/README.md`](catalog/README.md) | Title catalog domain |
| `planner-app` | [`planner-app/README.md`](planner-app/README.md) | Spring Boot REST API + session auth + CMS API |
| `frontend` | [`frontend/README.md`](frontend/README.md) | Viewer React + Vite UI (Gradle orchestrates npm) |
| `cms` | [`cms/README.md`](cms/README.md) | Catalog editor SPA (Gradle orchestrates npm) |

Product releases use SemVer in `RELEASES.md`. Each module keeps its own SemVer
and changelog. The non-detachable root module uses `rootVersion`.
`productVersion=0.12.0` (see `RELEASES.md`).

## Development

Conventions: [`CONTRIBUTING.md`](CONTRIBUTING.md).

Quick start from root (Windows):

```powershell
.\scripts\dev.ps1
```

Or via Gradle wrapper / Unix script — see `ROOT_README.md`.

`dev` starts `planner-app` on port `8080` with profile `persistent` (loads
ignored `.env.planner-app` via `scripts/dev.*`), waits for `GET /actuator/health`,
then starts Vite on `5173`. Requires local native PostgreSQL — see
`ROOT_README.md`.

- UI: http://localhost:5173
- CMS (second terminal `:cms:npmDev`): http://localhost:5174/cms/
- API: http://localhost:8080
- Readiness: http://localhost:8080/actuator/health
- Swagger: http://localhost:8080/swagger-ui.html

Useful Gradle tasks: `projects`, `build`, `:planner-app:bootRun`,
`:frontend:npmDev` / `npmTest` / `npmBuild`, `:cms:npmDev` / `npmTest` /
`npmBuild`.

Safe API env example (owned by `planner-app`):
`config/examples/planner-app.env.example`.
Local secrets: `secrets/` (gitignored except `secrets/README.md`).

## License

Apache License 2.0.
