# WatchNest Backlog

Product ideas and deferred work. Not a commitment or schedule.

## Deploy / TLS

- **Kubernetes** — Not on the product line. The demo stays Docker Compose
  (`db` + `app` + `web`) on one VM (2 vCPU / 4 GB RAM / 20 GB disk). That host
  cannot run Compose and a cluster at once; a second cloud machine for k8s is
  out of scope. Gradle modules already ship as two images plus Postgres; a
  cluster would not change the product. Revisit only if operations need it
  (more than one node, independently deployed services, or a real scaling
  problem Compose cannot cover).
- **Custom domain (e.g. `watchnest.ru`)** — Register a `.ru` (or other) domain,
  point DNS at the demo VM or ALB, and use that hostname instead of a raw
  public IP for the public site.
- **HTTPS on the demo host** — After a domain exists: TLS via on-VM certbot or
  (preferred later) Yandex Certificate Manager + ALB.
- **Yandex Certificate Manager + ALB TLS** — Move HTTPS termination from
  on-VM nginx + certbot (Let’s Encrypt) to Yandex Cloud Application Load
  Balancer and Certificate Manager. Keep Compose `app` / `db` / nginx behind
  the balancer; drop on-box Let’s Encrypt from the required path when ALB is
  live.

## Auth (separate module / service)

- **Standalone `auth` module or service** — Not needed while login lives in
  `planner-app` (HTTP session + Spring Security) on top of the `identity`
  domain library. Extract when more than one deployable client/service must
  share the same sign-in (for example cloud API + PC app + Android against one
  account store), or when identity/auth must ship and scale independently of
  planner. Until then keep auth transport in `planner-app` and account rules in
  `identity`.

## Analysis / recommendations

- **Analysis agent / recommendations engine** — Use watch history, reviews,
  ratings, and stated wishes to suggest titles and plans for one person.

## Far / not this MVP

Screen-time quota and dated plans shipped in early cuts (`0.6.0`–`0.8.0`) and
are **out of the current MVP**. The product is an editable watch diary. Do not
rebuild these until the diary cut is stable and the developer explicitly
reopens them. Git history is the design record.

- **Weekday / weekend episode limits** — `ScreenTimePolicy`, dashboard remaining
  / `canAddAnotherEpisode`, `PUT /policy`. Quota counted PlanToday lines, not
  archive rows.
- **PlanToday** — working-day lines, checkboxes, `treatPlanAsWatched`.
- **Dated forward plan** — week/month/year display ranges, MOVE into PlanToday.
- **Day roll / leftover / catch-up** — `ensurePlanToday` on the next library
  request after server `today` changes; unchecked lines discarded; no catch-up
  for skipped days. Revisit only together with a real planning surface.

## Calendar & days

- **Holiday / free-day display** — Show non-working days from the user's country labor calendar (not only Sat/Sun). Prefer a domain `WorkCalendar` / day-kind resolver in `planner`, country on the personal profile, and API-marked days for the UI. Frontend should render flags, not own holiday logic.
- **User special days** — Let the user mark personal special days (birthdays, custom free days) and show them on week/month/year calendar surfaces alongside holidays.

## Late plan

- **Household and collaborative viewing** — Family/household libraries, shared
  sessions, and recommendations that balance several people’s tastes and
  constraints. Not in the near product line; keep history keyed so a later
  profile/`ownerId` split stays possible.

