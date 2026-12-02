# Počasí – předávací dokument

Stručné předání pro další úpravy v jiném nástroji. Podrobný popis architektury, vrstev, pravidel designu
a zdrojů dat je v [CLAUDE.md](CLAUDE.md), tady je jen stav, rozhodnutí a postupy, které tam nejsou.
Stav k verzi **0.3.0** (versionCode 3), prosinec 2026.

## 1. Aktuální stav

Nativní Android aplikace (Kotlin, Jetpack Compose, Material 3), CZ + EN, minSdk 26. Vše níže funguje
a je vydané ve verzi 0.3.0.

**Obrazovky** (spodní lišta + swipe, na Radaru swipe vypnutý)
- **Dnes** – aktuální stav, karta Nejbližší srážky (z radaru), meteogram na 24 h, Vítr / Vlhkost / Tlak.
- **Výhled** – připnutá karta „Přehled na 5 dní“ (teplota + srážky); klepnutí na den v grafu rozbalí
  a odroluje jeho kartu, druhé klepnutí ji zavře. Dny 4–5 označené jako ECMWF.
- **Radar** – mapa MapLibre, kompozity ČHMÚ, animace 13 snímků po 10 min, legenda, nejbližší déšť.
- **Nastavení** – ozubené kolo vpravo nahoře otevře panel přes celou šířku: Vzhled (Světlý / Tmavý /
  Systém + Černé pozadí OLED), Jazyk, souhrn Upozornění („2 zapnutá · Příště …“), O aplikaci
  (verze, novinky ve verzích, zdroje dat a licence).
- Místa: poloha (bez Play Services), vyhledávání (Open-Meteo Geocoding), oblíbená s pořadím.

**Zdroje dat** (vše bez API klíče)
- Předpověď: Open-Meteo, model `chmi_aladin_seamless` (ALADIN ~3 dny, dál ECMWF). Ikona a popis se
  odvozují z oblačnosti a srážek (ALADIN nedává symbol počasí).
- Srážky po 15 min (`minutely_15`): stahují se jen pro upozornění.
- Radar: PNG kompozity ČHMÚ (opendata.chmi.cz), dekódování a hledání nejbližších srážek v aplikaci.
- Mapa: OpenFreeMap (styly positron / dark), popisky v jazyce aplikace.

**Upozornění s radou k deštníku** (`notifications/`, `model/UmbrellaAdvice`)
- Uživatel nastaví místo (Moje poloha / oblíbené) a libovolné časy s dny v týdnu.
- Plánování: vždy jen jeden budík AlarmManageru na nejbližší čas. Přesný jen s oprávněním
  „Budíky a připomenutí“, jinak nepřesný (Android ho může posunout o pár minut). Po restartu, aktualizaci
  aplikace a změně času se budík nastaví znovu (`NotificationRescheduleReceiver`).
- Po spuštění budíku `NotificationAlarmReceiver` (goAsync, limit 45 s) stáhne předpověď a radar (limit 25 s)
  a pošle upozornění v kanálu `scheduled_forecast`, pak naplánuje další budík.
- Rada k deštníku na příští hodinu:
  - **Právě prší** – radar má srážky přímo v místě (0 km),
  - **Do hodiny může pršet** – srážky na radaru do 10 km, nebo předpověď po 15 min dává na příští hodinu
    ≥ 0,2 mm (bez dat po 15 min se bere hodinová předpověď),
  - **Deštník potřeba nebude** – jinak.
- Dál obsahuje: teplotu, stav, nejbližší déšť z radaru, „později dnes srážky kolem HH:00“ (první hodina dnes
  s ≥ 0,3 mm), dnešní max/min a pocitovou teplotu. V nastavení je tlačítko „Poslat ukázku hned“.

**Widgety** (Jetpack Glance, `widget/`)
- **Počasí** – podle velikosti: kompaktní 2×2, úzký s meteogramem, široký, široký s meteogramem.
- **Výhled** – 5 dní (výchozí 4×2).
- Místo se volí při přidání (`WidgetConfigActivity`), jde přenastavit. Ikony a meteogram se kreslí stejným
  kódem jako v aplikaci do bitmapy.
- Obnova `updatePeriodMillis` 30 min, data se stahují jen když jsou starší než 25 min. Klepnutí otevře aplikaci.

## 2. Nedodělky, známá omezení a nápady

**Známá omezení**
- **Žádné testy** (unit ani UI). Dobrý první kandidát: `UmbrellaAdvice`, `NotificationSettings.nextAfter`,
  `NearbyPrecipitation.find`, mapování DTO ve `WeatherRepository`.
- **Předpověď se necachuje** – každé spuštění a každý widget/upozornění = nový dotaz na API; radarové snímky
  jen v paměti. Offline start tak skončí chybovou obrazovkou.
- **„Moje poloha“ ve widgetech a upozorněních** = poslední poloha zjištěná v aplikaci (bez oprávnění
  „Povolit vždy“). Když se aplikace dlouho neotevře, poloha může být stará.
- Widget převezme světlý/tmavý vzhled až při další obnově po přepnutí systému.
- Bez oprávnění k přesným budíkům může upozornění přijít o pár minut později.
- Při systémovém jazyce jiném než čeština/angličtina je aplikace česky.
- Černé pozadí (OLED) se netýká mapy na Radaru ani widgetů.
- `CLAUDE.md` místy ještě píše „menu ⋮“, ve skutečnosti je to už ozubené kolo.

**Známé bugy:** žádné otevřené nahlášené.

**Nápady na další verze (z dosavadních diskusí)**
- **Skiny vzhledu** – navržené 3 varianty, každá světlá i tmavá (náhledy existují mimo repo):
  - A „Jasná obloha“ – sytější modrá z ikony, karta stavu v barvě oblohy, teplotní křivka barevná podle
    hodnoty, dny v přehledu střídavě podbarvené,
  - B „Den a noc“ – noci v grafech ztmavené, výrazná čára o půlnoci, štítky dnů, karta stavu podle počasí,
  - C „Výrazný kontrast“ – tučná čísla, karty s obrysem, dlaždice dnů s max/min, tyrkysová + korálová
    (vyžadovala by úpravu ikony).
  Odhad +20–50 kB; odloženo kvůli údržbě (každá změna by se musela ověřit v 8 kombinacích). Případně jako
  volba „Barvy: Podle tapety / Klasická / A / B / C“ ve Vzhledu.
- Cache poslední předpovědi (DataStore/soubor) pro rychlý start a offline.
- Testy (viz výše).
- Volitelně GitHub CLI na vývojovém PC, aby šel GitHub Release vytvářet automaticky.

## 3. Klíčová rozhodnutí a slepé uličky (nad rámec CLAUDE.md)

- **Pracovní postup:** jeden krok → release build → instalace do telefonu → autor potvrdí → teprve commit.
  Push na GitHub jen na výslovný pokyn.
- **Upozornění přes AlarmManager, ne WorkManager** – WorkManager neumí spustit úlohu v přesný čas.
- **Rada k deštníku kombinuje radar a předpověď po 15 min** – cílem je krátká cesta pěšky (~10 min),
  na kterou je hodinová předpověď hrubá; radar zachytí i přeháňky, které model nemá. Hranice 10 km
  vychází z toho, že se přeháňky běžně posouvají 20–40 km/h.
- **Přehled na 5 dní:** první verze byla sbalitelná karta → zavrženo, přehled je napevno nahoře. Vítr
  v přehledu záměrně není. Podnadpis s místem, jednotkami a modely odstraněn (místo je pod ikonou,
  info o ECMWF u dnů 4–5). Zvýraznění vybraného dne má ostré rohy (zaoblené se nelíbily).
- **OLED:** Material Design doporučuje tmavě šedou, proto čistě černá jen jako volitelný přepínač
  v tmavém režimu. První pokus (černé pozadí, šedé karty) zavržen → karty, horní i spodní lišta čistě
  černé s tenkým šedým obrysem. Dialogy a menu zůstávají šedé, aby nesplynuly s pozadím.
- **Menu nastavení:** malé rozbalovací ⋮ → panel přes celou šířku s obrysem a rychlými volbami; samostatné
  dialogy Vzhled a Jazyk zrušeny; ikona ⋮ nahrazena ozubeným kolem.
- **Angličtina:** název aplikace zůstává „Počasí“ (značka). Na Androidu 13+ se volba jazyka propisuje
  do systémového nastavení jazyka aplikace. `localeFilters = cs, en` odřízne překlady knihoven (~200 kB).
- **Velikost APK (~7 MB):** z toho MapLibre ~4,5 MB, kód ~1,9 MB. Jen arm64 + komprimované nativní
  knihovny (menší soubor, v telefonu po instalaci zabere víc). Dál už se snadno ubrat nedá.
- **Ikona:** z 5 návrhů vybráno slunce za bílým mrakem na primární modré (funguje i jako monochrom).
- **Zveřejnění repa:** MIT licence; lokální cesty v CLAUDE.md zobecněny; historie se nepřepisovala
  (nebyly v ní klíče ani hesla). Autorský kontakt v O aplikaci je záměrně veřejný.
- **R8:** bez `-keep` pravidel pro Room a WorkManager (`app/proguard-rules.pro`) release padá při startu
  nebo se nenačtou widgety – nemazat.

## 4. Build a distribuce

**Prostředí:** Android Studio na Windows, JDK 17, Gradle wrapper v repu (Gradle 9.8, AGP 9, Kotlin 2.4).
Testovací zařízení přes USB ladění.

**Soubory mimo git** (v `.gitignore`, nikdy necommitovat):
- `local.properties` – cesta k Android SDK (`sdk.dir=…`), vytvoří Android Studio.
- `keystore.properties` v kořeni projektu – klíče `storeFile` (cesta k `.jks`), `storePassword`,
  `keyAlias` (`pocasi`), `keyPassword`.
- Release keystore `.jks` – uložený mimo repozitář (`<cesta ke klíči>`). **Musí být zálohovaný i s hesly:**
  bez stejného klíče nejde nová verze nainstalovat přes stávající aplikaci.

**Sestavení**
- Debug: `gradlew.bat assembleDebug` / `gradlew.bat installDebug` (debug klíč).
- Release: `gradlew.bat assembleRelease` → `app/build/outputs/apk/release/app-release.apk` (R8, podepsané)
  + kopie `app/build/outputs/share/app-pocasi_release.apk`. Bez `keystore.properties` vznikne nepodepsané APK.
- Instalace: `adb install -r app/build/outputs/apk/release/app-release.apk`. Debug a release mají jiný
  podpis – nejdou nainstalovat přes sebe, nejdřív odinstalovat.

**Vydání nové verze**
1. V `app/build.gradle.kts` zvýšit `versionCode` o 1 a `versionName` (MAJOR.MINOR.PATCH).
2. Doplnit novinky do O aplikaci: `RELEASES` v `AboutScreen` + `changelog_…` v obou `strings.xml`.
3. `assembleRelease`, ověřit v telefonu, commit + push.
4. APK nahrát do soukromé složky Android_release na Google Drive jako `Pocasi-v<verze>.apk` a doplnit
   tamní `pocasi-changelog.md` (nejnovější verze nahoře).
5. Na GitHubu vytvořit tag `v<verze>` a Release přes webové rozhraní (Releases → New release), přiložit
   `Pocasi-v<verze>.apk` a stručné novinky. Protože je APK podepsané stejným klíčem, uživatelé ho
   nainstalují jako aktualizaci bez odinstalace.
