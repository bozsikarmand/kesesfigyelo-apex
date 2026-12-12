**English** · [Magyar](README.hu.md)

# Budapest Transit Delays (Oracle APEX)

Budapest Transit Delays collects real-time data from Budapest public
transport (BKK) every minute and shows which lines run late, when and where, and how much extra waiting that causes for passengers.

**Everything runs inside the Oracle database:** collection (DBMS_SCHEDULER +
UTL_HTTP), processing (a PL/SQL protobuf decoder written for this project),
storage (Oracle AI Database 26ai) and the web interface (Oracle APEX).
Reason: there is no separate application server that could fail. Running unattended for days is covered by the database running continuously, and the app shows the uninterrupted run time to the millisecond.

This is the first of three versions. The same system was later ported to
Laravel ([budapest-transit-delays-laravel](https://github.com/bozsikarmand/budapest-transit-delays-laravel))
and to Cloudflare ([budapest-transit-delays-v3](https://github.com/bozsikarmand/budapest-transit-delays-v3)).

## Status

Active, 2026. Version 1.0 was released on 2026-10-26; the extensions made
since then are listed [below](#changes-since-10-2026-10-26).

## Quick start (local containers)

The whole system runs locally in containers: Oracle AI Database 26ai Free,
ORDS and APEX 26.2.

**Requirements:** Docker with Compose v2 (or Podman with `podman compose`),
bash, about 20 GB free disk, 4 GB RAM and internet access for the first
start. No Oracle account, SQLcl or Java is needed on the host.

```bash
git clone https://github.com/bozsikarmand/budapest-transit-delays-apex.git
cd budapest-transit-delays-apex
./run.sh up        # first run: pulls images, downloads APEX 26.2 and installs it (about 15-25 min)
./run.sh install   # KFG schema, APEX workspace, app 103 (about 1 min)
./run.sh test      # PL/SQL test suite (65 tests, synthetic data, no network)
./run.sh demo      # synthetic demo data for the last 14 days (no BKK key needed)
```

`make up install test demo` does the same. Then open
http://localhost:8191/ords/r/kfg/kesfig/ (the app is public, no login).
Other commands: `./run.sh status`, `./run.sh sql` (SQLcl session as KFG),
`./run.sh logs`, `./run.sh down` (stops the containers, keeps data),
`./run.sh clean` (also deletes the volumes).

- **Demo data** is synthetic and marked as such (`docker/demo_data.sql`). The
  scheduler jobs stay disabled, so nothing calls external APIs. Run `test`
  before `demo`: the tests rebuild today's aggregates and remove today's demo
  rows (`./run.sh demo` again restores them).
- **App Builder:** http://localhost:8191/ords/apex, workspace `KFG`, user
  `KFG_ADMIN`, password `APEX_ADMIN_PASSWORD` from `.env`.
- **Live collection** needs a BKK key; start the jobs with
  `@scripts/enable_jobs.sql` in `./run.sh sql`.
- **Versions:** the APEXlang export needs APEX 26.2. The ORDS image does not
  contain APEX, so the compose file downloads `apex_26.2_en.zip` from
  oracle.com and the ORDS container installs it on its first start. The
  SQLcl in the ORDS image (26.1) cannot import 26.2 APEXlang, so SQLcl 26.3 is
  downloaded as well.

Manual installation into an existing database (Java 21 + SQLcl):
[docs/installation.md](docs/installation.md).

## Configuration

`./run.sh` creates `.env` from [.env.example](.env.example) on the first run
and generates the empty passwords. `.env` is git-ignored.

| Variable | Purpose |
|---|---|
| `ORACLE_PWD`, `KFG_PASSWORD`, `APEX_ADMIN_PASSWORD` | Container SYS password, KFG schema password, App Builder password (generated) |
| `DB_PORT`, `ORDS_PORT` | Host ports, bound to 127.0.0.1 only (defaults 1531 and 8191) |
| `BKK_API_KEY` | BKK FUTÁR key; required for live collection |
| `GROQ_API_KEY` | Enables the AI assistant; the rest of the app works without it |
| `NTFY_TOPIC` | ntfy.sh topic for push notifications; empty by default, which hides the bell link |
| `REPLICATE_API_TOKEN` | Optional; only for generating the promo video |
| `APEX_ZIP_URL`, `DB_IMAGE`, `ORDS_IMAGE`, `SQLCL_ZIP_URL` | Optional overrides for the container build |

`./run.sh install` writes the keys into the database. Outside the container
stack, `scripts/set_api_key.sh`, `scripts/set_groq_key.sh` and
`scripts/set_groq_credential.sh` do the same. Keys are stored in the database,
never in code.

## Architecture

```
                +------------------ ORACLE 26ai / ADB ------------------+
 BKK GTFS-RT    |  KFG_FETCH_RT      -> kfg_rt_raw (raw BLOB)            |
 feeds  ------> |  KFG_PARSE_RT      -> kfg_rt_* (parsed)                |
 (TripUpdates,  |  KFG_FETCH_STATIC  -> kfg_st_* (static GTFS)           |
  VehiclePos,   |  KFG_BUILD_METRICS -> kfg_agg_* (metrics)              |
  Alerts)       |  KFG_PROBE_APIS    -> kfg_api_status (API health)      |
                |  KFG_DIGEST        -> kfg_daily_digest + ntfy push     |
 BKK GTFS zip ->|                                                       |
                |  APEX app 103: 9 pages + AI assistant                 |
                +-------------------------------------------------------+
```

Scheduler jobs ([db/scheduler/jobs.sql](db/scheduler/jobs.sql)); they are
created disabled and switched on with `scripts/enable_jobs.sql`:

| Job | Schedule | Task |
|---|---|---|
| `KFG_FETCH_RT` | every minute | Downloads the GTFS-RT feeds into `kfg_rt_raw` |
| `KFG_PARSE_RT` | every minute (at :30 s) | Decodes the protobuf payloads into `kfg_rt_*` |
| `KFG_FETCH_STATIC` | daily 03:40 | Loads the static GTFS zip |
| `KFG_BUILD_METRICS` | hourly | Incremental rebuild of the last 2 hours of aggregates |
| `KFG_BUILD_FULL` | daily 03:30 | Full daily rebuild as a safeguard |
| `KFG_WATCHDOG` | every 3 minutes | Restarts collection if it has stopped |
| `KFG_FETCH_WEATHER` | every 6 hours | Weather from open-meteo (no key) |
| `KFG_PROBE_APIS` | every 15 minutes | Health check of the external APIs |
| `KFG_DIGEST` | daily 04:45 | Morning summary and push notification |

Key decisions:

- **Raw and parsed data are kept strictly apart** (`kfg_rt_raw` vs
  `kfg_rt_*`). If processing fails, everything can be rebuilt from the raw
  data.
- **Deduplication** at feed level (unique key and a check before fetching)
  and at parse level. Loading the same data twice is not possible; this is
  tested.
- **Fault tolerance:** a failed request never stops the collector. Every call
  is logged, so gaps can be shown. The watchdog restarts collection when
  needed.
- **Retention** keeps storage within the 20 GB Always Free limit: raw payload
  3 hours, stop time updates 26 hours (raised from 4 hours on 2026-10-19,
  because the 4-hour window lost the early-morning hours in the daily
  rebuild), trip updates and vehicle positions 48 hours. Aggregates are kept
  permanently.
- **Delay is derived, not read:** BKK does not fill the `delay` fields, so
  delay is calculated from the scheduled times.

Database packages are in [db/packages](db/packages): `kfg_fetch` (collection),
`kfg_gtfs_rt` (protobuf decoder), `kfg_parse`, `kfg_gtfs_static`, `kfg_zip`,
`kfg_metrics`, `kfg_notify` (ntfy), `kfg_conf` and the test helpers
`kfg_test`, `kfg_test_enc`. Schema description:
[docs/database-schema.md](docs/database-schema.md).

## Selected routes (12+1)

| Route | Type | Note |
|---|---|---|
| 1, 2, 47 | tram | several sections with different traffic |
| 4, 6 | tram (short-turn services) | short-turn services on the shared track; their separation is measurable |
| 4-6 | tram | the frequent line on the shared track (every 2–3 minutes at peak), used for the headway analysis |
| 7, 8E, 105 | bus | 7: busiest; 8E: frequent at peak; 105: local feeder |
| 70, 72, 79 | trolleybus | a third mode with lighter traffic |

The sample is mixed on purpose: frequent and infrequent, rail and bus routes
together, so the different behaviour of the metrics is visible. 4-6 is the
frequent line, which is why it meets the "more often than every 5 minutes"
criterion.

## Features

The APEX app (application 103) has 9 pages and an AI assistant:

1. **Overview** – KPI cards (average median delay, best and worst route,
   uninterrupted recording time to the millisecond), alerts, network score,
   daily trend, per-route summary and the automatic morning summary.
2. **Route detail** – hourly delay, delay build-up by stop, headway CV, and a
   multi-day view (daily trend, today vs yesterday).
3. **Map** – live vehicles (last 3 minutes) and per-stop delay in layers.
4. **Analysis** – top 3 / bottom 3, full ranking, missing trips, accuracy of
   the FUTÁR arrival predictions, rain vs delay, disruptions vs delay,
   forecast.
5. **Comparison** – any two routes side by side (chart and metrics).
6. **Calendar** – daily score per route, colour-coded.
7. **Data quality** – proof of continuity, hourly success rate, gaps and the
   status of the external APIs.
8. **3 days at once** – every report for the whole collection period, with
   observation counts.
9. **Features** – the state of the core features and extras in one place.

Also: **AI assistant** (Select AI with Groq), **alerts via ntfy push**,
**PWA** (installable), **light and dark theme**, **CSV export** for every
table, and a Hungarian/English interface (see below).

## Evidence and tests

- **Continuity:** the Data quality page shows a millisecond counter of the
  uninterrupted run, and the gap table stays empty. Definition and
  measurement: [METHODOLOGY.md](METHODOLOGY.md).
- **Data volume:** every figure has an observation count.
  `scripts/export_samples.sql` exports the aggregated data to CSV; the
  [samples/](samples/README.md) package was taken from the live system on
  2026-10-18.
- **Error handling:** errors that occurred during development (storage
  filling up, lock contention on the free tier CPU) were logged and fixed; the
  fixes are in the commit history.
- **Tests:** 65 automated assertions in [tests/](tests) cover protobuf
  decoding, delay calculation, deduplication and aggregation. One test checks
  that the inline reliability formula and `kfg_metrics.reliability_score`
  give the same result. Run with `./run.sh test` or
  `scripts/run_tests.sh [connection]`.
- **Promo video:** made with AI-generated background footage and Hungarian
  narration; the scripts are `scripts/build_promo_v3.py` and
  `scripts/narration.py`. A presentation is in
  [presentation/](presentation/kesesfigyelo.hu.html) (Hungarian).

## Methodology

The metric is a **reliability score** (median + P90 + share of delays over
5 minutes) instead of "minutes of delay", because one stuck vehicle should not
distort the picture of a whole route. On frequent routes the app measures
**headway irregularity** (CV converted into extra waiting minutes) instead of
timetable delay, because passengers take the first vehicle anyway. The full
reasoning, the traps in the feed (prediction vs actual time, vanishing trips,
short-turn services) and the known limits are in
[METHODOLOGY.md](METHODOLOGY.md).

## Deployment

The app is public and runs in two independent instances, each with its own
database and uptime counter, so one stays up if the other is slow or under
maintenance:

- **Primary:** OCI Always Free Autonomous Database (Transaction Processing,
  eu-frankfurt-1), APEX 26.1 –
  https://g2a70dee9aecf2c-kesfigyel.adb.eu-frankfurt-1.oraclecloudapps.com/ords/r/kfg/kesfig/
- **Secondary:** MaxAPEX, Oracle AI Database 26ai Free, APEX 26.2 –
  https://kesesfigyelo-apex.armands.dev/ords/r/kfg/kesfig/

No login is needed: the data is public (BKK OpenData, CC BY 4.0) and the app
only reads it. Deployment tooling:

- `scripts/build_app_variant.sh` and `scripts/build_oci_variant.sh` generate
  the APEX variants into `build/apex-local` and `build/apex-oci` (the OCI
  instance runs APEX 26.1).
- `scripts/deploy_maxapex.sh` deploys to the MaxAPEX instance in one run: it
  detects the APEX version, takes a backup before import, then imports the
  app and sets the credentials.
- [deploy/root-redirect](deploy/root-redirect) is a Cloudflare Worker that
  redirects the bare domain to the app (`npx wrangler deploy --config
  deploy/root-redirect/wrangler.toml`).
- The static file `kfg-theme.js` must be uploaded by hand after import,
  because the APEXlang import does not handle JS static files (see
  [docs/installation.md](docs/installation.md)).

## Repository layout

| Path | Content |
|---|---|
| `apex/` | APEX app 103 as a split-file APEXlang export, plus a SQL snapshot |
| `db/` | DDL, PL/SQL packages, scheduler jobs, seed data, maintenance scripts; `db/install.sql` |
| `docker/`, `docker-compose.yml`, `run.sh`, `Makefile` | Local container stack |
| `scripts/` | Install, test, build, deploy, key-setting and export scripts |
| `tests/` | PL/SQL test packages and `run_tests.sql` |
| `samples/` | CSV export from the live system |
| `deploy/` | Cloudflare Worker for the domain redirect |
| `docs/` | Installation and schema (English and Hungarian); roadmap and plans (Hungarian) |
| `presentation/` | HTML presentation (Hungarian) |

## Changes since 1.0 (2026-10-26)

New features added during continuous operation after 1.0 (maintenance and
bug fixes are in separate commits):

**Bilingual interface**
- Full app translation (HU/EN): every displayed text (270+ messages) is an
  APEX text message in Hungarian and English; the language follows the
  visitor's browser.
- Language switch in the header: flag drop-down (HU/EN) that marks the active
  language and keeps the choice.
- Brand name on the English UI: "Budapest Transit Delays".
- Texts can be edited without code: App Builder → Text Messages.

**AI assistant**
- Available on every page (the bubble comes from the global page).
- Answers in the language of the question.
- Same answer structure in every language: answer → key figures with
  observation counts → short interpretation.
- Works only from tool data; it does not invent dates or numbers and says
  when data is missing.
- Ranks by the app's score definition, so "most punctual route" answers match
  the home page cards.
- Extended data tools: daily breakdown, reliability score, observation count,
  P90.

**Display and measurement**
- "Total collection" card: next to the continuity counter, the total
  collection time from the start date, including interruptions.
- One score definition: the best/worst route cards, the AI assistant and the
  score chart use the same reliability metric; a test guards that the inline
  formula and the package function match.

## Deliberately left out

Native Web Push (VAPID) and OCI e-mail are not implemented; ntfy push without
keys replaces both. These and further ideas are tracked in
[docs/roadmap.hu.md](docs/roadmap.hu.md) (Hungarian).

## Licence

The repository has no licence file. The transit data comes from BKK OpenData
under CC BY 4.0.

## Author

Armand Viktor Bozsik
