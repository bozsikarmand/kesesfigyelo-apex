**English** · [Magyar](METHODOLOGY.hu.md)

# Methodology – Budapest Transit Delays

This document explains **how and why I measure** reliability: the definitions
of the metrics, the reasons for my decisions and the known limits. It is also
my answer to what I built beyond the starting point of "how many minutes of
delay", and why.

## 1. Data source and its nature

- **Static GTFS** (`kfg_st_*`): the timetable. BKK's public ZIP, downloadable
  without a key, is updated daily (the system reloads it every day at 03:40).
- **GTFS-Realtime** (`kfg_rt_*`):
  - `TripUpdates`: trip-level and stop-level **delay estimates** (`delay`
    field, in seconds, relative to the scheduled departure/arrival), with an
    absolute estimated time (`time`) and an uncertainty (`uncertainty`).
  - `VehiclePositions`: vehicle position, current stop, vehicle status
    (`INCOMING_AT / STOPPED_AT / IN_TRANSIT_TO`), on-board timestamp.
  - `Alerts`: service disruptions.

### 1.1 Does the feed give an estimate or the actual time?

Three properties hidden in the data, which had to be spotted in the raw feed
(see: MODSZERTAN data pitfalls):

1. **BKK's TripUpdates do not fill the `delay` field (or hardly ever)** – the
   StopTimeEvent only holds the absolute estimated time (`time`, epoch
   seconds).
2. **The scheduled reference arrives in the realcity extension**
   (`gtfs-realtime-realcity.proto`, field 1006): `scheduled_arrival` /
   `scheduled_departure`. The delay can therefore be calculated directly from
   the feed: `delay = estimated departure − scheduled departure` (both in
   epoch seconds).
3. **The RT `trip_id` is an internal FUTÁR identifier, but it often matches
   the static GTFS `trip_id`** (~64% in the live data; the long composite IDs
   are extra trips). For this reason `kfg_trip_map` pairs them by **direct
   identifier match**, and fills in the scheduled departure from the static
   `stop_times` where the realcity extension does not send it (for 4-6, for
   example, it never does). The missing-trip analysis stays at route+hour
   level regardless.

The `VehiclePositions` timestamp is the time of the **on-board GPS state**: it
is closer to the actual event.

**Decision – "when did a vehicle actually leave a stop?":** two observation
channels are handled separately:
- *Estimate-based* departure delay: the TripUpdates `departure.delay` (from a
  sample every minute, for the trip's whole route).
- *Event-based* departure: by processing the VehiclePositions rows in time
  order – if a vehicle moves from `STOPPED_AT` status (`stop_id` = S) to
  `IN_TRANSIT_TO` status in the next sample, the **on-board timestamp** of
  the first such sample is the departure time from S. This method is more
  accurate later on, but because of the 60-second sampling its resolution is
  about ±1 minute.

### 1.2 Vanishing trips and trips that never appear

- If a trip disappears from the data and then returns: handled by watching
  the stop-level `schedule_relationship` and marking the affected section
  separately (the `NO_DATA`/`SKIPPED` values and the missing samples are
  counted).
- If a trip never appears in the data: by comparing planned (static) and
  observed trips, per day and per route (`kfg_agg_missing`).

## 2. My reliability metrics (definition and tuning based on the data)

Every metric is backed by the **observation count** (`obs_count`).

### 2.1 Route punctuality, per hour (`kfg_agg_route_hour`)

- `medián_dep_delay`: the **median** of the departure delays measured in the
  hour (seconds) – the median resists outliers (stuck vehicles, waiting at
  terminals).
- `p90_dep_delay`: the 90th percentile – the "bad day" metric.
- `pct_dep_gt5`: the share (%) of stop observations with a delay over 5
  minutes.
- `avg_dep_delay`: the mean (sensitive to the length of congestion, so only
  supplementary).

**Reliability score (0–100, v0):**
`100 − min(átlag_késés,600)/600·50 − (>5perc_arány)/100·50`
– that is, at most 50 points can be deducted for the average delay (in full
above 10 minutes), and at most 50 for frequent large delays. *The v0 weights
will be calibrated after the first days of data, and the change documented
here.*

### 2.2 High-frequency route – headway (4–6)

Instead of the scheduled delay, **the metric that matters to the passenger is
the wait**: with regular headways of H minutes the average wait is H/2; with
irregular headways (irregularity coefficient CV = standard deviation/mean):

  E[wait] ≈ (H/2)·(1 + CV²),  **extra wait ≈ (H/2)·CV²**

From the vehicle positions, a headway series is calculated per direction from
the pairwise time differences of arrival events at the same stop, and from
this H and CV (for peak time and for the whole day as well).

### 2.3 Delay build-up along the route

Per stop section (direction + stop_sequence pair), the mean/median of the
departure delay: where the delay **arises**, the jump in the section delay
grows, not only the total delay.

### 2.4 Missing trips (`kfg_agg_missing`)

Because the RT `trip_id` is an internal FUTÁR identifier (1.1), planned and
observed trips can be compared **at route+hour level, as counts**: from the
static timetable, the hour of the first departure of the trips running on
the service day; from RT, the number of distinct trips seen in the hour. The
difference can be a real cancellation or an identification limit – which is
why the observation count always sits next to the table.

## 2.5 My own question – how accurate is the FUTÁR delay estimate?

**Question:** the feed's `departure_time` field is a forecast. Can it simply
be trusted?

**Method:** using the same FUTÁR `trip_id`, we paired the estimated departure
(`kfg_rt_stop_time_update.departure_time`) with the actual stop arrival (the
vehicle's first `STOPPED_AT` minute). Only **genuine forecasts** are
considered: the latest estimate made at least 5 minutes before the event.
Pairs with |error| > 30 minutes are discarded (mismatches). Result:
`kfg_agg_forecast`.

**First result (live data):** the median absolute error of the estimate is
**18–40 s** per route, and **~70–90% of the estimates** are within 1 minute –
the FUTÁR forecast is surprisingly accurate. (Limit: the sample falls in the
evening; peak-time accuracy will be calibrated from the multi-day data.)

## 3. "Passenger language": how I translate the metric into extra waiting

- Less frequent route (H > 5 minutes): the delay measured against the
  scheduled departure ≈ the extra wait directly (if the passenger waits for
  the trip according to the timetable).
- High-frequency route: headway irregularity + specific trip cancellations
  count – see 2.2.
- For every route: "on average this many minutes of extra waiting per hour" =
  a value calculated from `avg_dep_delay` and the headway CV, also shown as
  text on the page.

## 4. My collection decisions

- **Why Oracle 26ai / Autonomous Database (and not PostgreSQL)?** PostgreSQL
  would have been the obvious choice, but Oracle is the technology I know most
  deeply (APEX, PL/SQL, DBMS_SCHEDULER), so I chose it. The only significant
  difference that matters: the metrics and the methodology are
  database-independent; the collector runs inside the database on both
  (DBMS_SCHEDULER vs. pg_cron). The reason for the decision: the APEX web
  interface and the PL/SQL processing sit in one database, with no separate
  server – so unattended running depends on exactly the same condition as the
  database running. (If PostgreSQL were required, the collector would be
  built the same way in a pg_cron + plpython/psql version.)

- **Choice of routes (12+1):** tram 1, 2, 47 · 4–6 shared line as the
  high-frequency route (every 2–3 minutes at peak time – hence the
  more-frequent-than-5-minutes criterion) · bus 7, 8E, 105 · trolleybus 70, 72,
  79. I mixed them on purpose: rail and bus, frequent and infrequent at peak
  time, so the different behaviour of the metrics also becomes visible. The
  "4" and "6" short-turn services remain separate rows, so that the shared
  line (route 3046) and the separation of the short-turn services can also be
  measured.

## 4. My collection decisions

- **Frequency**: 60 s (TU+VP), Alerts every 5 minutes. Reason: the FUTÁR feed
  updates about every 10–20 s; 60 s can be kept reliably with the
  per-minute scheduler, is in line with BKK's guidelines (do not overload),
  and gives ±1 minute accuracy for event detection (departure).
- **Where it runs**: inside the database (DBMS_SCHEDULER), in production on
  Oracle Cloud Always Free Autonomous Database (eu-frankfurt-1). For the
  "where should it run" question I weighed three options: my own machine was
  ruled out because it would make multi-day unattended running riskier
  (sleep, restarts); a GitHub Action is not meant for per-minute scheduling,
  and the database would still have to be kept somewhere else. OCI Always
  Free won because it provides, at no cost, a 24/7 database AND the hosting
  for the APEX web interface that goes with it, in one – there is no separate
  host that can fail, the collector's life cycle is the same as the
  database's, and the 3-day run can be proven entirely independently of my
  laptop.
- **Re-runnability**: raw BLOB + `parse_status` state machine + unique keys;
  the parse can be restarted at will.
- **Retention** (to keep storage needs in check): raw payload 3 hours (the
  parse runs within a minute; this is more than enough for debugging),
  `DUPLICATE` payloads are deleted at once; STU **26 hours** (2026-10-19:
  raised from 4 hours — with the 4-hour window, full-day rebuilds at the end
  of the day lost the early-morning hours; 26 hours covers the whole Budapest
  day at every hourly run), TU/VP 48 hours, alerts 48 hours; the aggregates
  are kept permanently. The raw payload is the largest consumer (~0.5 GB / 3
  hours), so the steady storage need of the whole system stays well below
  2 GB – the 20 GB limit of the OCI Always Free ADB is enough for as long as
  needed.
- **Evidence of continuity**: the `kfg_vw_uptime` view gives the start and
  length of the current uninterrupted recording, to the millisecond. An
  interruption is a gap of more than 5 minutes between successful (HTTP 200)
  requests of the TRIP_UPDATES and VEHICLE_POSITIONS feeds (the collector
  runs every minute). It is shown on the Data quality page and among the home
  page KPIs; the "Gaps" table compares the hourly count of successful requests
  of the same feeds with the expected ~60.

## 5. My known limits (honestly)

- **Scheduled anchor from two sources**: the delay comes from the
  `schedule_relationship` data (realcity extension) of the feed's
  `StopTimeUpdate`s; if it is missing, we calculate it from the static GTFS
  `stop_times` (via `kfg_trip_map`). While the static load is in progress /
  on a new instance, for some routes (e.g. 4-6, whose STUs often come without
  an anchor) the median delay can temporarily be NULL even with an
  observation count - this is a start-up state, not an error; the hourly
  build fills it in on the next round.
- **The "8E 0 minutes" phenomenon**: at weekends FUTÁR can also send
  **D-prefixed (dynamically added) trips** for route_ids that do not run
  according to the timetable - these have no scheduled anchor, so their delay
  is 0/NULL, while their observation count is high. The phenomenon is a
  property of the BKK feed; the system records it faithfully.
- **OCI Always Free ADB (0.2 ECPU) specifics**: the per-minute parse job
  holds `LOCK_PARSE` for a long time - so the static loader got its own lock
  (`LOCK_FETCH_STATIC`); the large load can trigger a deadlock (ORA-12860)
  with the per-minute jobs - handled with retries; loading the 5.3M-row
  stop_times needs FORALL batches (row-by-row inserts would take hours).
- `TripUpdates.delay` is an **estimate**: at the start of the route (high
  `uncertainty`) it is less reliable; hence median + P90, not max.
- 60 s sampling: event times are ±1 minute; the headway CV is accordingly
  slightly biased (the sampling noise is taken into account in the CV
  estimate).
- The cause of vanishing vehicles (GPS error vs. actual cancellation) cannot
  be decided from the feed: we estimate it by examining
  `schedule_relationship` and repetition, and mark the uncertainty.
- Loading the static GTFS (410 MB stop_times, PL/SQL) takes minutes - so it
  runs at night at 3:40.
- Every stored time is UTC (the time zone of the scheduler job sessions and
  the SQLcl session differed - see the history in the repo); display is in
  Europe/Budapest.
