[English](installation.md) · **Magyar**

# Helyi telepítés nulláról

> **Gyors út (ajánlott): minden konténerben, egy parancssorral.** Csak Docker
> (vagy Podman) kell, Java/SQLcl nem:
>
> ```bash
> ./run.sh up && ./run.sh install && ./run.sh test && ./run.sh demo
> ```
>
> A `docker-compose.yml` Oracle 26ai Free + ORDS konténert indít; az ORDS
> image-ben nincs APEX, ezért a compose letölti az `apex_26.2_en.zip`-et az
> oracle.com-ról, és az ORDS első induláskor telepíti (15–25 perc). Az
> image-ben lévő SQLcl 26.1 nem tudja importálni a 26.2-es APEXlangot, ezért
> SQLcl 26.3 is letöltődik. A `docker/install.sh` elvégzi az alábbi 2–7.
> lépést (séma, jogok, ACL, workspace, app-import, opcionális kulcsok a
> `.env`-ből); a nyelvváltó itemet, a `kfg-theme.js`-t és a `keses_adatok`
> AI-eszközt az import már magától hozza. Részletek: README, „Quick start”.
>
> Az alábbi kézi leírás meglévő adatbázisba telepítéshez kell (pl. OCI ADB).

Itt leírom lépésről lépésre, hogyan lehet a repómat egy **teljesen új gépre**
feltelepíteni – ezt a sorrendet magam is végigfuttattam tiszta sémán
(0 hiba, 65/65 teszt). A gyűjtő és az app ugyanazon az Oracle 26ai + APEX
környezeten fut (nincs külön szerver).

## 0. Előfeltételek

- **Docker** (vagy Podman) a compose alparanccsal
- **Java 21+** és **SQLcl** – a `scripts/install.sh` és az app-import `sql`
  parancsot használ. Ha nincs telepítve: Temurin JDK 21 + a legújabb SQLcl
  (az Oracle oldaláról), a `bin` a PATH-ba.
- `unzip`, `curl`, `git`

## 1. Környezet: Oracle 26ai + APEX 26.2 (helyi konténer)

A legegyszerűbb az [UC Local APEX Dev](https://github.com/United-Codes/uc-local-apex-dev)
projekt (docker/podman-compose, ingyenes; a repójában `./install.sh`, 20–40 perc): felhúzza az Oracle 26ai Free-t
(1521) és az ORDS-ot (8181), APEX 26.2-vel.

Ha saját konténert indítasz (a mi mintánk):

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

> A konténer belsejében a `bash -lc` kell az oraenv miatt (simán
> `podman exec ... sqlplus` NEM találja az ORACLE_SID-et).

## 2. KFG séma + APEX workspace

SYS-ként (FREEPDB1-ben):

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

## 3. Séma-telepítés

```bash
git clone https://github.com/bozsikarmand/budapest-transit-delays-apex.git
cd kesesfigyelo-apex
cp .env.example .env        # BKK_API_KEY (+ GROQ_API_KEY, REPLICATE opcionális)
./scripts/install.sh <sqlcl-kapcsolat>     # DDL + csomagok + seed + jobok (tiltva)
```

## 4. Hálózati ACL (SYS-sel, egyszer)

```bash
docker exec <db-konténer> sqlplus -s / as sysdba @scripts/grant_network.sql KFG
```

## 5. Kulcsok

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

**AI-eszköz:** SQLcl 26.3 + APEX 26.2 esetén a `keses_adatok` eszköz az
app-importtal jön (a `kfg-asszisztens.apx` tartalmazza), kézi lépés nem kell.
Régebbi kombinációnál (pl. APEX 26.1) az apexlang nem támogatta – az app-import után egyszer, kézzel kell felvenni az
APEX Builderben az `apex/shared-components/ai-agents/keses-adatok-tool.sql`
fájl elején lévő lépésenkénti útmutató szerint (AI Agents → KFG asszisztens →
Tools → Create). Enélkül az asszisztens „An unexpected error"-ral elszáll.
A többi eszköz (követés, hiányzó járatok, időjárás) az app-importtal jön.

> **Fontos:** az app-import a Groq-credential shellt újrahozza és **törli a
> tárolt kulcsot** – ezért `set_groq_credential.sh` minden import után kell
> (az APEX UI-ban is megteheted: Credentials → „KFG Groq API kulcs" →
> érték: `Bearer gsk_...`).

## 7. Jobok + első tesztek

```sql
@scripts/enable_jobs.sql
```

```bash
./scripts/run_tests.sh         # 65 teszt
```

## 8. Ellenőrzés

- App: `http://localhost:8181/ords/r/kfg/kesfig/`
- Adatminőség oldal: az első fetch után a folyamatossági számláló indul,
  a „Lyukak" táblának üresnek kell maradnia.
- OCI-s (APEX 26.1.x) célra mindig a `build/apex-oci` variánst importáld.

**Első statikus GTFS:** a `kfg_st_*` táblák a telepítéskor üresek, a napi
job (03:40) tölti őket. Ha nem akarsz várni: `begin
kfg_fetch.run_static_fetch; end;` – a javított betöltő (BYTE-biztos chunk +
O(n) scan) perc alatt lefut. A korábbi „óra katik akadozás / ORA-06502 a
16%-nál" hibák root cause-sal javítva: `db/packages/kfg_gtfs_static.pkb`
(chunk 7000 karakter, mert az UTF-8 multibyte átlépheti a varchar2(32767)
bájtkorlátját) és `scripts/adb_stop_times_load.sql`. Részletek: [METHODOLOGY.hu.md](../METHODOLOGY.hu.md).

Ismert környezeti sajátosság (OCI Always Free, 0,2 ECPU): a napi statikus
betöltés közben a perces gyűjtő lefojtva mehet (a ~460 MB-os feldolgozás a
kis CPU-n percek) – érdemes éjszakára hagyni.

## 9. Nyelvváltó alkalmazás-item

> 2026 decembere óta a nyelv APEX-munkamenetenként tárolódik
> (`languageDerivedFrom: session`; a `set-language` alkalmazásfolyamat és a
> 10. oldal az `apex_util.set_session_lang`-ot hívja). Az appban nincs
> bejelentkezés, így egy tárolt felhasználói beállítás az `APEX_PUBLIC_ROUTER`
> felhasználón keresztül minden látogatóra közös lenne. Az alábbi itemet a
> nyelvhez már nem olvassa; csak a deploy-ellenőrzés miatt marad meg.

APEX 26.2-n az item a `shared-components/app-items.apx` fájlból az importtal
jön létre (a korábbi `app-items/FSP_LANGUAGE_PREFERENCE.apx` elhelyezést az
importer figyelmen kívül hagyta). Az alábbi kézi lépés csak akkor kell, ha az
import után mégsincs meg (`apex_application_items`), pl. APEX 26.1-en.

A nyelvváltó (fejléc: Nyelv → Magyar/English) az APEX beépített
`FSP_LANGUAGE_PREFERENCE` alkalmazás-itemjét használja. Az apexlang import
(NÉMELY VERZIÓ ESETÉN az APEX saját exportja sem) nem tartalmazza az
alkalmazás-itemeket, és az import **lecseréli az egész app-definíciót** –
így a kézzel létrehozott item minden importnál törlődik.

**Ezért minden `apex import` után le kell futtatni:**

```bash
sql sys/<jelszo>@<connect> as sysdba @scripts/create_lang_item.sql
```

A script idempotens (törli és újra létrehozza az itemet az APEX séma
`WWV_FLOW_ITEMS` táblájában), és azonnal érvényes – az ORDS újraindítása
nem kell. (Előcedens: az AI-eszköz (`keses_adatok`) sem megy az apexlangon
keresztül, lásd `apex/shared-components/ai-agents/keses-adatok-tool.sql`.)

## 10. Téma-JS

SQLcl 26.3 + APEX 26.2 alatt (a `static-files.apx` nem létező `test.js`
hivatkozásának törlése után) a `kfg-theme.js` az importtal feltöltődik. Ha egy környezetben mégis hiányzik
(Static Application Files), kézzel így pótolható:

1. App Builder → az app → **Shared Components → Static Application Files**
2. **Upload File** → válaszd ki a repóból: `apex/shared-components/static-files/js/kfg-theme.js`
3. A feltöltés után a fájl elérése: `#APP_FILES#js/kfg-theme.js` (az app már
   erre hivatkozik) – az app verzióváltáskor (import után) a `?v=#APP_VERSION#`
   miatt a böngésző újratölti. Ha mégis a régi JS jönne: böngésző
   kemény frissítés (Ctrl+F5) vagy a PWA újratelepítése.
