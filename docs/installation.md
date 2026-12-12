**English** · [Magyar](installation.hu.md)

# Local installation from scratch

> **Quick route (recommended): everything in containers, with one command
> line.** Only Docker (or Podman) is needed, no Java/SQLcl:
>
> ```bash
> ./run.sh up && ./run.sh install && ./run.sh test && ./run.sh demo
> ```
>
> `docker-compose.yml` starts an Oracle 26ai Free + ORDS container; the ORDS
> image contains no APEX, so the compose file downloads `apex_26.2_en.zip`
> from oracle.com and ORDS installs it on first start (15–25 minutes). The
> SQLcl 26.1 in the image cannot import APEXlang 26.2, so SQLcl 26.3 is
> downloaded as well. `docker/install.sh` performs steps 2–7 below (schema,
> grants, ACL, workspace, app import, optional keys from `.env`); the
> language switch item, `kfg-theme.js` and the `keses_adatok` AI tool come
> with the import by themselves. Details: README, "Quick start".
>
> The manual description below is for installing into an existing database
> (e.g. OCI ADB).

Here I describe step by step how to install my repository on a **completely
new machine** – I ran this sequence myself on a clean schema (0 errors, 65/65
tests). The collector and the app run in the same Oracle 26ai + APEX
environment (no separate server).

## 0. Prerequisites

- **Docker** (or Podman) with the compose subcommand
- **Java 21+** and **SQLcl** – `scripts/install.sh` and the app import use the
  `sql` command. If not installed: Temurin JDK 21 + the latest SQLcl (from
  Oracle's site), with `bin` on the PATH.
- `unzip`, `curl`, `git`

## 1. Environment: Oracle 26ai + APEX 26.2 (local container)

The simplest option is the [UC Local APEX Dev](https://github.com/United-Codes/uc-local-apex-dev)
project (docker/podman-compose, free; `./install.sh` in its repository, 20–40
minutes): it brings up Oracle 26ai Free (1521) and ORDS (8181), with APEX
26.2.

If you start your own container (our example):

```bash
docker volume create oradata-26ai
docker network create kfg-test   # tetszőleges név
docker run -d --name local-26ai --network kfg-test \
  -p 127.0.0.1:1522:1521 -v oradata-26ai:/opt/oracle/oradata:Z \
  -e ORACLE_PWD='<erős jelszó>' -e DBSERVICENAME=FREEPDB1 \
  -e DBHOST=local-26ai-test container-registry.oracle.com/database/free:23.26.3.0
# első boot: percek (DB + APEX települ)
docker exec -it local-26ai bash -lc 'sqlplus / as sysdba'   # SYS belépés
```

> Inside the container `bash -lc` is needed because of oraenv (a plain
> `podman exec ... sqlplus` does NOT find ORACLE_SID).

## 2. KFG schema + APEX workspace

As SYS (in FREEPDB1):

```sql
create user kfg identified by "<jelszó>" default tablespace users
  quota unlimited on users;
grant connect, resource, create view, create job, create procedure,
      create sequence, create table, create type, create synonym,
      create public synonym, create trigger to kfg;
grant execute on dbms_scheduler to kfg;
grant execute on utl_http to kfg;
grant execute on dbms_crypto to kfg;
-- APEX workspace (az apex_instance_admin SYS-ből is megy):
exec apex_instance_admin.add_workspace(p_workspace => 'KFG', p_primary_schema => 'KFG');
```

## 3. Schema installation

```bash
git clone https://github.com/bozsikarmand/budapest-transit-delays-apex.git
cd kesesfigyelo-apex
cp .env.example .env        # BKK_API_KEY (+ GROQ_API_KEY, REPLICATE opcionális)
./scripts/install.sh <sqlcl-kapcsolat>     # DDL + csomagok + seed + jobok (tiltva)
```

## 4. Network ACL (as SYS, once)

```bash
docker exec <db-konténer> sqlplus -s / as sysdba @scripts/grant_network.sql KFG
```

## 5. Keys

```bash
./scripts/set_api_key.sh        # BKK kulcs -> kfg_config (titkos)
```

## 6. APEX app import

```bash
scripts/build_app_variant.sh oci  build/apex-oci    # ha APEX 26.1 a cél (OCI)
scripts/build_app_variant.sh local build/apex-local # ha APEX 26.2 (helyi dev)
sql -name <kapcsolat> <<'EOF'
begin apex_application_install.set_application_id(103); end;
/
apex import -input "build/apex-local"        # vagy build/apex-oci
exit
EOF
./scripts/set_groq_credential.sh <kapcsolat>  # KÖTELEZŐ az import után!
```

**AI tool:** with SQLcl 26.3 + APEX 26.2 the `keses_adatok` tool comes with
the app import (`kfg-asszisztens.apx` contains it); no manual step is needed.
With older combinations (e.g. APEX 26.1) apexlang did not support it – after
the app import it has to be added once, by hand, in APEX Builder, following
the step-by-step guide at the top of
`apex/shared-components/ai-agents/keses-adatok-tool.sql` (AI Agents → KFG
asszisztens → Tools → Create). Without it the assistant fails with "An
unexpected error". The other tools (headway, missing trips, weather) come with
the app import.

> **Important:** the app import brings back the Groq credential shell and
> **deletes the stored key** – so `set_groq_credential.sh` is needed after
> every import (it can also be done in the APEX UI: Credentials → "KFG Groq
> API kulcs" → value: `Bearer gsk_...`).

## 7. Jobs + first tests

```sql
@scripts/enable_jobs.sql
```

```bash
./scripts/run_tests.sh         # 65 teszt
```

## 8. Verification

- App: `http://localhost:8181/ords/r/kfg/kesfig/`
- Data quality page: after the first fetch the continuity counter starts, and
  the "Gaps" table should stay empty.
- For an OCI (APEX 26.1.x) target, always import the `build/apex-oci` variant.

**First static GTFS:** the `kfg_st_*` tables are empty after installation; the
daily job (03:40) fills them. If you do not want to wait: `begin
kfg_fetch.run_static_fetch; end;` – the fixed loader (BYTE-safe chunk + O(n)
scan) finishes within a minute. The earlier "hours of stalling / ORA-06502 at
16%" errors are fixed at the root cause: `db/packages/kfg_gtfs_static.pkb`
(chunk of 7000 characters, because UTF-8 multibyte characters can exceed the
byte limit of varchar2(32767)) and `scripts/adb_stop_times_load.sql`. Details:
[METHODOLOGY.md](../METHODOLOGY.md).

Known environment specific (OCI Always Free, 0.2 ECPU): during the daily
static load the per-minute collector may be throttled (the ~460 MB processing
takes minutes on the small CPU) – best left for the night.

## 9. Language switch application item

> Since December 2026 the language is kept per APEX session
> (`languageDerivedFrom: session`, the `set-language` application process and
> page 10 call `apex_util.set_session_lang`). The app has no login, so a stored
> user preference would be shared by every visitor through
> `APEX_PUBLIC_ROUTER`. The item below is no longer read for the language; it
> stays only so that the deploy check passes.

On APEX 26.2 the item is created by the import from the
`shared-components/app-items.apx` file (the importer ignored the earlier
`app-items/FSP_LANGUAGE_PREFERENCE.apx` location). The manual step below is
only needed if the item is still missing after the import
(`apex_application_items`), e.g. on APEX 26.1.

The language switch (header: Nyelv → Magyar/English) uses APEX's built-in
`FSP_LANGUAGE_PREFERENCE` application item. The apexlang import (and, WITH
SOME VERSIONS, even APEX's own export) does not include application items,
and the import **replaces the whole app definition** – so an item created by
hand is deleted at every import.

**So after every `apex import` run:**

```bash
sql sys/<jelszo>@<connect> as sysdba @scripts/create_lang_item.sql
```

The script is idempotent (it deletes and recreates the item in the APEX
schema's `WWV_FLOW_ITEMS` table) and takes effect immediately – no ORDS
restart is needed. (Precedent: the AI tool (`keses_adatok`) does not go
through apexlang either, see
`apex/shared-components/ai-agents/keses-adatok-tool.sql`.)

## 10. Theme JS

Under SQLcl 26.3 + APEX 26.2 (after removing the reference to the
non-existent `test.js` from `static-files.apx`) `kfg-theme.js` is uploaded by
the import. If it is still missing in an environment (Static Application
Files), it can be added by hand like this:

1. App Builder → the app → **Shared Components → Static Application Files**
2. **Upload File** → choose from the repository:
   `apex/shared-components/static-files/js/kfg-theme.js`
3. After the upload the file is reachable at `#APP_FILES#js/kfg-theme.js`
   (the app already refers to this) – when the app version changes (after an
   import) the browser reloads it because of `?v=#APP_VERSION#`. If the old
   JS still comes: hard browser refresh (Ctrl+F5) or reinstall the PWA.
