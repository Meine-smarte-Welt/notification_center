[🇩🇪 Deutsch](README.md) · [🇬🇧 English](README.en.md) · 🇳🇱 Nederlands · [🇫🇷 Français](README.fr.md) · [🇪🇸 Español](README.es.md)

[![Abonneren op YouTube](https://img.shields.io/badge/YouTube-Abonneren-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@meinesmartewelt?sub_confirmation=1)
[![Facebook](https://img.shields.io/badge/Facebook-Volgen-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/meinesmartewelt)
[![Instagram](https://img.shields.io/badge/Instagram-Volgen-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/meinesmartewelt)
[![TikTok](https://img.shields.io/badge/TikTok-Volgen-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@meinesmartewelt)
[![Blog](https://img.shields.io/badge/Blog-Lezen-3b6642)](https://meinesmartewelt.de)
[![Steunen](https://img.shields.io/badge/Steunen-Linktree-ed8c2a)](https://meinesmartewelt.de/linktree)

# Notification Center

<p align="center">
  <img src="https://raw.githubusercontent.com/Meine-smarte-Welt/notification_center/main/custom_components/notification_center/brand/icon.png" width="96" alt="Notification Center">
</p>

Een Home Assistant-integratie die **meldingen van je integraties**, **notificaties**, **updates** en **reparaties** samenbrengt in één dashboardkaart - met stille modus, pushbezorging via ontvangersprofielen, Android-widget en snel verzenden.

## Functies

- **Meldingen:** integraties (bijv. Fritz!Box, Zigbee2MQTT Manager, Matter Manager) melden gebeurtenissen aan het Notification Center, gesorteerd op urgentie: kritiek, waarschuwing, info, in orde
- **Stille modus:** houdt pushberichten tegen; meldingen blijven zichtbaar in kaart en widget; kritieke meldingen kunnen dit omzeilen
- **Bezorging per urgentie:** push via je ontvangersprofielen (nieuwe telefoon = één wijziging)
- **Bronnenoverzicht:** welke integratie is aangemeld, welke versie ze heeft en welke soorten meldingen ze uitzet
- **Geschiedenis:** opgeloste en bevestigde meldingen (standaard 30 dagen, maximaal 200)
- Vier lijstsensoren plus een profielsensor, Android-templatewidget, snel verzenden, scripts en blueprints
- Kaart met tabs, statistiekchips, zoeken, sorteren, detailpopup, banner, bevestiging met twee klikken en vrij kiesbare kleuren
- Alles in **vijf talen**: Duits, Engels, Nederlands, Frans, Spaans
- **Herkomst:** elke melding toont het logo van de oorspronkelijke integratie (anders het pictogram van de bron). Een klik opent de popup met de kaart van de integratie (indien aanwezig) en „Integratie openen”
- **Niveaus zelf toewijzen:** in het tandwiel bepaal je per meldingstype of het kritiek, waarschuwing, info of in orde is. **Import:** regels en de service `notification_center.report` maken van integraties zonder eigen interface bronnen, bijv. Watchman
- **Invoer (toewijzing):** jij bepaalt welk veld van een andere integratie titel, tekst, sleutel en niveau wordt. Zo koppel je elke integratie die een gebeurtenis activeert of een actie aanroept
- **Groeperen:** naast sorteren kun je lijsten groeperen, bijv. meldingen per integratie, urgentie of meldingstype. Groepen zijn inklapbaar
- **Popupkaart als YAML:** plak gewoon de code uit de kaarteditor, JSON is niet nodig

## Vereisten

- Home Assistant 2025.6 of nieuwer
- HACS (aanbevolen) of handmatige installatie
- Optioneel: de zusterintegraties in versie 1.0.0, zodat meldingen aankomen

## Installatie

**HACS:** voeg de aangepaste repository `https://github.com/Meine-smarte-Welt/notification_center` toe (categorie *Integratie*), installeer „Notification Center” en herstart Home Assistant.

**Handmatig:** kopieer de map `custom_components/notification_center` naar je `config`-map en herstart.

## Instellen

Instellingen → Apparaten en diensten → **Integratie toevoegen** → „Notification Center”. Er zijn geen inloggegevens nodig, er is maar één instantie.

**Ontvangersprofielen:** *Configureren* → *Profiel toevoegen* (naam, soort telefoon/e-mail, `notify`-doel). Wissel je van telefoon, dan verander je alleen het doel van het profiel.

**Stille modus, bezorging, geschiedenis:** ook onder *Configureren* of direct in de kaart (tandwiel → Opties).

## De kaart

De tabs (vaste volgorde, het tandwiel-tabblad is altijd het laatste):

- **Meldingen:** meldingen van integraties, chips met teller (Kritiek/Waarschuwing/Info), geschiedenis, bevestigen
- **Notificaties:** blijvende notificaties van Home Assistant
- **Updates:** beschikbare updates, installeren in de popup
- **Reparaties:** openstaande reparaties
- **Versturen:** snel verzenden naar een profiel
- **Tandwiel:** app-versie, bronnen, opties, onderhoud, gebeurtenissen

```yaml
type: custom:notification-center-card
title: Notification Center
default_tab: messages
entities:
  messages: sensor.notification_center_meldungen
  notifications: sensor.notification_center_benachrichtigungen
  updates: sensor.notification_center_updates
  repairs: sensor.notification_center_reparaturen
  recipients: sensor.notification_center_profile
```

| Sleutel | Betekenis |
|---|---|
| `title / show_title / icon` | Titel, titel tonen/verbergen, kopicoon |
| `default_tab` | Starttab (`messages`, `notifications`, `updates`, `repairs`, `send`, `settings`) |
| `default_sort` | Standaardsortering (`default`, `newest`, `oldest`, `title`) |
| `show_messages … show_settings` | Elke categorie apart aan/uit (minstens één blijft zichtbaar) |
| `show_search / show_filter_bar / show_stats` | Zoekveld, sorteerkeuze, statistiek-/filterchips |
| `show_group_by` / `default_group_by` | Groeperingskeuze tonen; standaardgroepering (`none`, `integration`, `severity`, `type`, afhankelijk van de lijst beschikbaar) |
| `max_rows` | Maximaal aantal rijen (0 = alle) |
| `zoom` | Schaling van de kaart in procenten (50-150) |
| `read_only` | verbergt alle bedieningselementen die iets wijzigen |
| `show_builder` | Gebied „Scripts & Blueprints” |
| `entities.*` | Sensoren (`messages` is nieuw, standaard-ID `sensor.notification_center_meldungen`) |

## Kleuren

Alle kleuren zijn per kaart instelbaar (editorsectie *Kleuren*). Leeg = themastandaard. Toegestaan: hex, `rgb()`, `hsl()` en `var(--…)`.

| Sleutel | Standaard |
|---|---|
| `color_message` | `#03a9f4` |
| `color_notification` | `#0288d1` |
| `color_update` | `#fb8c00` |
| `color_repair` | `#e53935` |
| `color_send` | `#03a9f4` |
| `color_error` | `#db4437` |
| `color_warning` | `#ff9800` |
| `color_info` | `#039be5` |
| `color_success` | `#43a047` |

## Services

`notification_center.send` verstuurt een bericht naar een ontvangersprofiel. „Dringend” omzeilt op telefoons de stille modus (Android: alarmkanaal, iOS: Critical Alert); bij e-mail komt een voorvoegsel in het onderwerp.

`notification_center.report` maakt een melding aan of werkt die bij (zelfde `key` = dezelfde melding); met `state: resolved` wordt ze gesloten. Zo kan elke automatisering, elk script en elke integratie met een „actie” melden.

```yaml
action: notification_center.send
data:
  recipient: Thorsten Handy
  title: Waschmaschine
  message: Die Wäsche ist fertig.
  urgency: normal               # normal | high | critical
```

## Gebeurtenissen (interface voor integraties)

Integraties spreken het Notification Center aan via de Home Assistant-eventbus (geen MQTT). Alle payloads bevatten `schema: 1`. Het Notification Center is voor integraties **optioneel**: is het niet geïnstalleerd, dan gebeurt daar niets.

| Gebeurtenis | Richting | Doel |
|---|---|---|
| `notification_center_register` | Integratie → NC | catalogus van meldingssoorten (urgentie, icoon, teksten in vijf talen, schakelstand) |
| `notification_center_report` | Integratie → NC | één melding: `state` = `active` of `resolved`, stabiele `key`, `subject`, `placeholders`, `initial` |
| `notification_center_sync` | Integratie → NC | welke keys van een oplosbare soort actief zijn; alle andere open meldingen worden stil gesloten |
| `notification_center_ping` | NC → integraties | bij het starten van het NC; elke integratie antwoordt met register en sync |

- Meldingen bevatten alleen sleutels en plaatshouders. De teksten komen uit de catalogus van de bron en verschijnen in de taal van Home Assistant (terugval Engels).
- `initial: true` (beginstatus na start/sync) verschijnt in de kaart, maar veroorzaakt **geen** push.
- Niet-oplosbare soorten (bijv. gemist gesprek) blijven staan tot je ze bevestigt; sync sluit ze nooit.
- Telefoonnummers, namen en teksten worden nooit in het log geschreven.
- De aanmelding kan optioneel `domain` (domein van de integratie voor het logo) en `card` (Lovelace-kaartconfiguratie voor de popup, max. 4 KB) bevatten. Een kaart die je in het tandwiel invult, heeft voorrang.

Voorbeeld van een melding:

```yaml
event: notification_center_report
event_data:
  schema: 1
  source: meine_integration
  entry_id: beispiel
  type: door_open
  key: haustuer
  state: active
  subject: { id: haustuer, name: Haustür, kind: device }
  placeholders: { name: Haustür }
```

## Import: elke integratie koppelen (bijv. Watchman)

Integraties die het Notification Center niet zelf aanspreken, koppel je op drie manieren. Alle manieren maken gewone meldingen met niveau, geschiedenis, bevestigen en push.

1. **Importregel (tandwiel → Imports):** maakt van elke entiteit een melding. Modus *getal groter dan 0* (teller) of *status is een van …*. Titel en bericht zijn optionele sjablonen zoals in Home Assistant (`{{ state }}`, `{{ name }}`, `{{ attrs.xyz }}`). Wordt de voorwaarde weer onwaar, dan sluit de melding zichzelf. Een melding die bij het starten al bestaat, geeft geen push.
2. **Service `notification_center.report`:** voor tekst die een integratie zelf verstuurt. Veel integraties kunnen een willekeurige actie als doel aanroepen; vul daar `notification_center.report` in en de tekst komt als melding in het Notification Center.
3. **Gebeurtenissen (schema 1):** de nette manier voor integraties die het Notification Center willen ondersteunen (zie boven). De aanmelding kan optioneel `domain` (voor het logo) en `card` (Lovelace-kaart voor de popup) meesturen.

**Voorbeeld Watchman:** in het tandwiel onder *Imports* → *Nieuwe regel* → *Watchman-sjabloon*. Die bewaakt `sensor.watchman_missing_entities` (aantal ontbrekende entiteiten) en maakt de melding aan of sluit haar. Maak dezelfde regel nog eens voor `sensor.watchman_missing_actions`. Het uitgebreide tekstrapport krijg je zo:

```yaml
action: watchman.report
data:
  create_file: false
  action: notification_center.report
  data:
    source: Watchman
    title: Watchman
    severity: warning
    key: report
```

Volgens de Watchman-documentatie accepteert `watchman.report` een willekeurige meldingsactie (`action`) met extra gegevens (`data`). Of Watchman `message` en `title` doorgeeft zoals `notification_center.report` verwacht, is **niet getest met een echte Watchman-installatie**. Werkt het niet, dan blijft de importregel voor de teller de veilige weg. Lange rapporten kun je in Watchman met `chunk_size` opsplitsen.

```yaml
action: notification_center.report
data:
  source: My script            # shown as the source; also decides the logo
  title: Backup
  message: The backup failed.
  severity: critical           # critical | warning | info | ok
  key: backup                  # same key = the same message is updated
  # state: resolved            # closes the message again
```

## Invoer: titel, tekst en niveau zelf toewijzen

Weet je niet (zeker) welke velden een integratie stuurt, wijs ze dan zelf toe: tandwiel → **Invoer** → *Nieuwe regel*.

1. **Trigger kiezen:** elke Home Assistant-**gebeurtenis** (naam invullen) of een **service-aanroep** naar `notification_center.inbound` met het veld `rule`.
2. **Laatste inhoud bekijken:** zodra er iets binnenkomt, toont de regel de laatst ontvangen inhoud („Laatste inhoud”). Daar zie je de echte veldnamen.
3. **Velden toewijzen:** titel, tekst en sleutel zijn sjablonen op de ontvangen velden, bijv. `{{ data.message }}`. Zonder invulling verschijnt de regelnaam of de ruwe inhoud.
4. **Niveau toewijzen:** vast, of uit een veld via een waardentabel, bijv. veld `{{ data.level }}` en tabel `error=critical, warning=warning`. Andere waarden krijgen het vaste niveau.
5. **Sluiten:** optioneel een voorwaarde zoals `{{ data.count | int == 0 }}`; is die waar, dan wordt de melding gesloten. Zelfde sleutel = dezelfde melding wordt bijgewerkt.

**Voorbeeld Watchman:** kies in de regel het *Watchman-sjabloon* (trigger service, tekst `{{ data.message }}`), sla op en roep `watchman.report` zo aan:

```yaml
action: watchman.report
data:
  create_file: false
  action: notification_center.inbound
  data:
    rule: watchman        # ID of the inbound rule (shown in the list after saving)
```

De ontvangen inhoud wordt lokaal in `.storage` bewaard (maximaal 1,5 KB per regel) en nooit in het log geschreven. Welke velden Watchman echt doorgeeft, zie je na het eerste rapport onder „Laatste inhoud”. Dit is **niet getest met een echte Watchman-installatie**.

## Sensoren

| Sensor | Status | Attributen |
|---|---|---|
| **Meldingen** | aantal open meldingen | `items`, `summary`, `by_severity`, `history`, `sources`, `settings`, `app`, `log` |
| **Notificaties** | aantal | `items`, `summary` |
| **Updates** | aantal | `items`, `summary` |
| **Reparaties** | aantal | `items`, `summary` |
| **Profielen** | aantal profielen | `items`, `summary` |

De grote attributen worden niet in de langetermijndatabase opgeslagen.

## Stille modus en bezorging

- **Stille modus aan:** geen pushberichten. Meldingen blijven zichtbaar in kaart en widget. Een banner in de kaart wijst hierop.
- **Kritieke toch bezorgen** (standaard aan): `critical` omzeilt de stille modus via de urgentiefunctie van de telefoonnotificatie.
- **Bezorging per urgentie:** zonder eigen keuze krijgen kritieke meldingen en waarschuwingen push op alle telefoonprofielen; info en in orde alleen kaart en widget.
- **Bundelen:** de eerste 5 gelijksoortige meldingen binnen 10 seconden gaan afzonderlijk uit, verdere worden samengevoegd tot **één** push („N meldingen meer”). Alle afzonderlijke meldingen blijven in de lijst.
- **Push na geplande herstart tegenhouden** (standaard aan, wachttijd 180 seconden, instelbaar 30 tot 900): integraties melden bij het opstarten vaak even „offline” (bijv. Zigbee2MQTT niet bereikbaar). Sluit Home Assistant gecontroleerd af (herstart via de interface, Supervisor, host-herstart), dan onthoudt het Notification Center dat en verstuurt het na de start tijdens de wachttijd geen push. Bestaat een probleem na de wachttijd nog, dan wordt de push alsnog bezorgd; wat intussen is opgelost, wordt nooit verstuurd. Na een **crash of stroomstoring** (geen nette afsluiting herkend) komen meldingen direct zoals voorheen. In de kaart blijft alles zichtbaar. Schakelaar: tandwiel → Opties of Configureren; de wachttijd stel je in onder Configureren → Stille modus en geschiedenis

## Versieweergave en updatemelding

De versie staat op drie plaatsen: in het tandwiel (App-versie), bovenaan in de kaarteditor (`Kaart 1.2.4 · Integratie 1.2.4`) en in het optiesdialoog. De integratie vraagt bij het starten en daarna elke 12 uur `api.github.com`. Nieuwe versie → oranje melding, „↑” bij het tandwiel; kaart en integratie met verschillende versie (browsercache) → ook oranje; GitHub onbereikbaar → „Controle niet mogelijk”, de kaart blijft gewoon werken.

## Instellingen (tandwiel)

Vaste volgorde van de accordeons: **App-versie** · **Bronnen** · **Opties** (stille modus, bezorging) · **Onderhoud** (testmelding, alles bevestigen, geschiedenis wissen, telkens met bevestiging met twee klikken) · **Gebeurtenissen** (log sinds de start, zonder inhoud). Alleen beheerders mogen wijzigen. Daarbij komen **Imports** (regels maken, bewerken, verwijderen) en per bron de **niveaukeuze** per meldingstype en de **popupkaart** (Lovelace-kaart als YAML, plak gewoon de code uit de kaarteditor).

Nieuw in 1.2.2: onderaan de instellingen vind je “Feedback geven”, “Wens voorstellen”, de lijst van experimentele functies (momenteel geen) en het gedeelte “Meine smarte Welt” (YouTube, sociale media, blog, tickets, steunen). Instellen en opties tonen een abonneerhint.

## Android-widget

In de kaarteditor (sectie *Widgets*) staat de kant-en-klare brontekst voor een templatewidget van de Companion-app, per sensor of alles samen. De Companion-app toont alleen eenvoudige HTML; scheidingslijnen bestaan uit „─”-tekens (lengte via de variabele `line`). Schakel meldingstoegang voor de Companion-app in, anders ververst het widget maar om de 30 minuten.

## Scripts & Blueprints

Onder de lijst kun je scripts, script-blueprints en automatiserings-blueprints samenklikken (beheerder nodig). Bestaande scripts worden nooit overschreven, blueprints alleen na bevestiging.

## Beveiliging

- Schrijvende acties (bevestigen, schakelaars, onderhoud, testmelding, scripts/blueprints) alleen voor beheerders; invoer wordt in de backend gecontroleerd.
- Alle teksten in de kaart worden geëscaped, kleurwaarden lopen via een toegestane lijst.
- Meldingen bevatten geen inloggegevens; teksten, namen en telefoonnummers komen niet in het log of de diagnose.
- Riskante acties vragen twee klikken in plaats van een browserdialoog.
- De releaselink wordt alleen getoond als hij met `https://github.com/` begint.

## Feedback en privacy

- Feedback gaat naar `https://feedback.meinesmartewelt.de/`. Er wordt **alleen na jouw klik** op "Verzenden" verstuurd.
- Het groene vinkje stuurt project, versie, functiesleutel en de Home Assistant-versie. Het venster toont vooraf precies deze gegevens.
- Het rode kruisje, "Feedback geven" en "Wens voorstellen" openen de pagina in een venster. **De pop-up laadt feedback.meinesmartewelt.de pas na een klik.** Daar kun je tekst en afbeeldingen toevoegen.
- Er worden geen namen, entiteit-ID's, adressen of logboeken automatisch meegestuurd.
- Of je al feedback over een functie hebt gegeven, onthoudt Home Assistant in je gebruikersgegevens (`frontend/user_data`, sleutel `notification_center_feedback`), alleen voor de huidige versie.
- Tickets en hulp: [meinesmartewelt.de/meine-tickets](https://meinesmartewelt.de/meine-tickets).

## Bekende beperkingen

- **Niet getest op een echte Home Assistant-instantie of met echte telefoons.** Gecontroleerd: de hublogica tegen een gesimuleerde eventbus (27 tests), de kaart in een headless browser met testdata (alle tabs, popup, tandwiel, vijf talen, editor) en syntaxis/JSON. Het gedrag in de echte Home Assistant-interface is **niet getest**.
- **Samenspel met de zusterintegraties niet getest:** alleen gesimuleerde gebeurtenissen, geen echte Fritz!Box-, Zigbee2MQTT- of Matter-data.
- Of „Dringend” op jouw toestel echt de stille modus omzeilt, hangt af van Android-/iOS-instellingen (kanaalrechten, Niet storen, kritieke meldingen). Probeer het met de testmelding.
- E-mailprofielen kunnen technisch voor bezorging gekozen worden, maar e-mail hoort niet bij het geteste bereik van 1.0.0.
- Niet inbegrepen: afzonderlijke apparaten dempen, schema voor de stille modus.
- Blijvende notificaties leest de integratie defensief uit een interne opslag van Home Assistant; verandert dat, dan blijft de categorie leeg.
- De Nederlandse, Franse en Spaanse vertalingen zijn machinaal gemaakt en niet door moedertaalsprekers gecontroleerd - correcties welkom.
- Scripts en blueprints worden alleen aangemaakt; bewerken en verwijderen gebeurt in Home Assistant.
- **Herkomstlogo, imports en popupkaart zijn alleen met gesimuleerde gegevens getest** (hub tegen de Home Assistant-kern, kaart in een headless browser). Het logo komt van de brand-proxy van Home Assistant (`/api/brands/integration/<domain>/icon.png`); is er geen, dan verschijnt het pictogram van de bron. Beide zijn niet op een echte instantie gezien.
- De popupkaart wordt via de kaarthelper van Home Assistant gemaakt. Kaarten die een eigen resource nodig hebben, moeten op je dashboard geladen zijn.
- Het importeren van het Watchman-rapport als tekst via `notification_center.report` is niet met een echte Watchman-installatie getest. Imports zijn beperkt tot 30 regels; sjablonen draaien met beheerdersrechten.
- **Invoerregels alleen met gesimuleerde gegevens getest.** Een invoerregel heeft een integratie nodig die een gebeurtenis activeert of een actie aanroept. Integraties die alleen intern werken, koppel je alleen via hun entiteiten (Imports). Beperkt tot 30 regels; sjablonen draaien met beheerdersrechten.
- **Groepering, YAML-invoer van de popupkaart en de scroll-fix (nieuw in 1.2.0) zijn alleen met gesimuleerde gegevens getest.** Of de schuifbalken in jouw browser en dashboard echt blijven staan, is niet getest. De popupkaart heeft een veld `type` nodig en mag hooguit 4 KB groot zijn; YAML-ankers (`&`, `*`) worden niet geaccepteerd. De hubtests tegen de Home Assistant-kern zijn voor 1.2.0 niet opnieuw uitgevoerd; de backend is alleen op syntaxis gecontroleerd, de YAML-parser afzonderlijk getest.
- **Push-tegenhouden na een herstart (nieuw in 1.2.1) is alleen in een gesimuleerde omgeving getest,** niet op een echte Home Assistant-instantie. Of Home Assistant bij jouw manier van herstarten (interface, Supervisor, Docker-stop) het afsluiten netjes meldt, is niet getest; bij twijfel komt de push gewoon zoals voorheen. De testmelding wordt niet tegengehouden.

## Probleemoplossing

| Probleem | Oplossing |
|---|---|
| Kaart toont „Custom element doesn’t exist” | Browsercache wissen (Ctrl+F5); in YAML-modus de resource `/notification_center_files/notification-center-card.js` (type `module`) handmatig toevoegen. |
| Tab „Meldingen” ontbreekt | De sensor `sensor.notification_center_meldungen` bestaat pas na de herstart met 1.0.0. Controleer de invoer `entities.messages`. |
| Geen meldingen van een integratie | Tandwiel → Bronnen: is de bron aangemeld? De integratie moet versie 1.0.0 zijn en „meldingen versturen” aan hebben. |
| Geen push | Staat de stille modus aan? Loopt de wachttijd na een herstart nog (tandwiel → Opties)? Is voor die urgentie een profiel gekozen (tandwiel → Opties)? Controleer met de testmelding. |
| Updatecontrole mislukt | Home Assistant heeft internettoegang tot `api.github.com` nodig; de kaart werkt gewoon door. |

## Bestandsintegriteit

Elke `.py`, `.js` en `.yaml` begint met een SHA256-header (inhoud vanaf regel 2). Controleren met `tail -n +2 bestand.py | sha256sum`. De controlesommen van de JSON-bestanden staan in [docs/datei-integritaet.md](docs/datei-integritaet.md).

## Versiegeschiedenis

### 1.2.4

- Verbeterd: **de pagina laadt sneller bij zeer veel meldingen.** De kaart tekent eerst 100 regels; “Nog 100 tonen” voegt het volgende blok toe. Filters, tellers, zoeken en groeperen gebruiken nog steeds alle meldingen.
- Start Home Assistant na de update opnieuw en leeg de browsercache (Ctrl+F5)

### 1.2.3

- Verbeterd: **Sneller bij veel meldingen.** Komen veel meldingen kort na elkaar binnen (bijvoorbeeld een integratie die bij het starten honderden meldingen stuurt), dan werkt de backend de sensoren nog maar één keer per halve seconde bij in plaats van bij elke melding. Voorheen bouwde elke melding alle sensorattributen (meldingen, bronnen, geschiedenis) volledig opnieuw op en stuurde ze naar elke geopende browser. De eerste wijziging wordt nog steeds direct getoond.
- Verbeterd: de YAML-weergave van popupkaarten wordt in de cache bewaard in plaats van bij elke opbouw opnieuw te worden gemaakt.
- Verbeterd: de kaart tekent bij meerdere wijzigingen in hetzelfde frame maar één keer opnieuw, en klikken op rijen gaan via één gedeelde listener (voorheen per rij een listener die de hele lijst doorzocht).
- Start Home Assistant na de update opnieuw en leeg de browsercache (Ctrl+F5)

### 1.2.2

- Nieuw: **feedback en “Meine smarte Welt”** onderaan de instellingen (tandwiel): “Feedback geven”, “Wens voorstellen”, lijst van experimentele functies (momenteel geen), links naar kanaal, sociale media, blog, tickets en steunen. Er wordt pas na jouw klik iets verstuurd.
- Nieuw: abonneerhint in de dialoog voor instellen en opties, knoppen en sectie “Feedback en privacy” in de README, `EXPERIMENTELL.md` (momenteel geen experimentele functies), release-workflow.
- Na de update Home Assistant herstarten en de browsercache wissen (Ctrl+F5)

### 1.2.1

- Opgelost: het optiesdialoog („Configureren”) veroorzaakte de logfout `Failed to format translation for key 'component.notification_center.options.step.init.title'` (ontbrekende placeholder `version`). De titel is nu alleen „Notification Center”; de versie staat nog in de beschrijving van het dialoog
- Nieuw: **push na geplande herstart tegenhouden** (optie, standaard aan, wachttijd 180 seconden). Na gecontroleerd afsluiten gaan er bij het opstarten geen pushberichten uit zolang integraties even „offline” melden; wat daarna nog bestaat, wordt alsnog bezorgd. Na een crash of stroomstoring komt de push direct. Schakelaar in de kaart (tandwiel → Opties) en onder Configureren, wachttijd onder Configureren
- Herstart Home Assistant na de update en wis de browsercache (Ctrl+F5)

### 1.2.0

- Nieuw: **groeperen** naast sorteren: meldingen per integratie, urgentie of meldingstype, updates per integratie, reparaties per integratie of urgentie; groepen zijn inklapbaar. Kaartsleutels `show_group_by` en `default_group_by`
- Nieuw: **popupkaart als YAML:** plak gewoon de code uit de kaarteditor (JSON werkt nog steeds). Het veld toont de opgeslagen kaart ook als YAML
- Opgelost: de **schuifbalken** van de categoriebalk en de popup en de schuifpositie van de pagina springen niet meer terug. De kaart tekent alleen opnieuw als haar eigen sensoren veranderen
- Nieuw: **herkomst** van elke melding (logo van de integratie), popup met de **kaart van de integratie** en „Integratie openen”
- Nieuw: **niveautoewijzing** per meldingstype in het tandwiel (ook voor push en sortering)
- Nieuw: **import** via regels (tandwiel → Imports, met Watchman-sjabloon) en de service `notification_center.report`
- Nieuw: **invoer** (tandwiel): een gebeurtenis of de service `notification_center.inbound` wordt via sjablonen aan titel, tekst, sleutel en niveau gekoppeld, met waardetabel voor het niveau, sluitvoorwaarde en weergave van de laatst ontvangen inhoud
- Nieuw: optionele velden `domain` en `card` in de aanmelding (schema 1 blijft compatibel); voorbeeld `examples/inbound_watchman.yaml`
- Opgelost: lange teksten werden bij het samenstellen tot 200 tekens ingekort (nu 2000)
- Herstart Home Assistant na de update en wis de browsercache (Ctrl+F5)

### 1.0.0

- Nieuw: **meldingen** van integraties (interface schema 1: register, report, sync, ping), urgentie, geschiedenis, bevestigen, bronnenoverzicht
- Nieuw: **stille modus**, „kritieke toch bezorgen”, **bezorging per urgentie**, bundelen, testmelding
- Nieuw: tandwieltab met app-versie, bronnen, opties, onderhoud, gebeurtenissen; updatemelding via GitHub
- Nieuw: statistiekchips, sorteren, banner, toast, popup met accordeon, `default_tab`, `zoom`, `read_only`, `max_rows`
- Nieuw: **vijf talen** in kaart, opties en services; logo (`logo.png`), diagnose-download, `LICENSE`
- Gewijzigd: het tabblad „Meldingen” is de standaard-starttab (aanpasbaar met `default_tab`)
- Herstart na de update Home Assistant en wis de browsercache (Ctrl+F5)

Alle versies: [docs/versionshistorie.md](docs/versionshistorie.md)

## Licentie

MIT
