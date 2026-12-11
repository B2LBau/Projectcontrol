# Overdrachtsdossier Projectcontrol

_Kabelcontrole 20 kV · Supabase-koppeling · ProjectMelder · Kostenbewaking BUKO verkeersmaatregelen_

- **Datum:** 11 december 2026
- **Opgesteld voor:** Klaas de Groot, Projectbeheerst
- **Repository:** github.com/b2lbau/projectcontrol
- **Doel:** Verder werken in een ander project zonder kennis te verliezen

## 1. Doel van dit dossier

Dit dossier bundelt alles wat in het project Projectcontrol is gemaakt: wat het is, waar het staat, wat de stand is en wat nog openstaat. Daarmee kun je in een ander project (een nieuwe repository, een nieuw Claude-project of een andere sessie) direct verder. Hoofdstuk 8 beschrijft hoe je overstapt en bevat een startinstructie die je in de nieuwe sessie kunt plakken.

Het project bestaat uit vier onderdelen. Drie daarvan zijn apps in dezelfde repository, elk op een eigen branch. Het vierde is een online dashboard op claude.ai.

## 2. Overzicht in één oogopslag

| Onderdeel | Wat het is | Waar | Stand (11-12-2026) |
|---|---|---|---|
| Kabelcontrole 20 kV | Mobiele app (iOS/Android) om vóór het aanvullen van de sleuf aan te tonen dat een 20 kV-kabel aan de eisen voldoet; bewijsdossier als PDF en Word | Branch claude/mobile-app-grondwerk-elektro-bw1yr9 (standaardbranch); zit ook in alle andere branches | Gebouwd. 23 tests, typecheck en lint slagen |
| Kabelcontrole: Supabase-koppeling | Inloggen per gebruiker en offline-first synchronisatie tussen toestellen; EAS-project gekoppeld | Branch claude/epic-faraday-uysgcs | Gebouwd op 19-10-2026; bij deze overdracht niet opnieuw getest |
| ProjectMelder | App (iOS, Android, web) om met spraak en foto acties, besluiten, afwijkingen, gereedmeldingen en verkeersmaatregelen te melden, met termijnbewaking | Branch claude/sweet-maxwell-kzt2hs, map projectmelder/ | MVP (fase 1) gebouwd op 19-10-2026; nog niet geïnstalleerd volgens de handleiding |
| Kostenbewaking BUKO verkeersmaatregelen | Online dashboard: budget, raming, opdracht (offertes), gefactureerd en prognose per kostenpost, met aandachtspunten | Live op claude.ai; broncode op branch claude/eloquent-heisenberg-xiilep, map tools/kostenbewaking-buko/ | In gebruik te nemen; bevat alleen voorbeeldgegevens |

> Let op: de drie app-branches zijn los van elkaar gemaakt vanaf hetzelfde punt (commit de47a5c, 17-10-2026) en nog niet samengevoegd. Een proefsamenvoeging op 11-12-2026 liep zonder conflicten. Advies: voeg ze eerst samen tot één hoofdbranch (zie hoofdstuk 7 en 8).

## 3. Vindplaatsen

| Wat | Locatie |
|---|---|
| Repository | github.com/b2lbau/projectcontrol |
| Standaardbranch | claude/mobile-app-grondwerk-elektro-bw1yr9: basis-app Kabelcontrole en functionele specificatie |
| Branch dashboard | claude/eloquent-heisenberg-xiilep: basis-app plus tools/kostenbewaking-buko/ en dit dossier (docs/overdracht/) |
| Branch Supabase | claude/epic-faraday-uysgcs: basis-app plus inloggen en synchronisatie (src/storage/, supabase/migrations/) |
| Branch ProjectMelder | claude/sweet-maxwell-kzt2hs: basis-app plus de aparte app in projectmelder/ |
| Dashboard (live) | https://claude.ai/artifact/3KdYuHxHvqrvh73cJ3Bjhk |
| Lege testpagina | https://claude.ai/artifact/Vk1ohJVjCRdC6tavVyay3y (per ongeluk aangemaakt, mag verwijderd worden) |
| Supabase Kabelcontrole | Project znfrrmrsbylekavbfviq; URL en publishable key staan in .env op branch claude/epic-faraday-uysgcs |
| Supabase ProjectMelder | Nog aan te maken (regio EU Frankfurt), zie Installatiehandleiding ProjectMelder |
| EAS (Expo-builds) | Account b2l-bau, project kabelcontrole-20kv (projectId 1c997c2c-44ec-477b-b9b3-63f09a690b51), op branch claude/epic-faraday-uysgcs |
| App-identificatie | nl.projectbeheerst.kabelcontrole20kv (iOS bundle-id en Android-package) |

Documenten in de repository (alle als .docx en .pdf in docs/):

| Document | Branch |
|---|---|
| Functionele specificatie Kabelcontrole 20 kV | alle branches |
| Handleiding Supabase-koppeling (Kabelcontrole) | claude/epic-faraday-uysgcs |
| Functioneel ontwerp ProjectMelder (versie 0.1, concept) | claude/sweet-maxwell-kzt2hs |
| Installatiehandleiding ProjectMelder | claude/sweet-maxwell-kzt2hs |
| Overdrachtsdossier Projectcontrol (dit document) en OVERDRACHT.md | claude/eloquent-heisenberg-xiilep, map docs/overdracht/ |

## 4. Kabelcontrole 20 kV

### 4.1 Doel

Met de app toont de uitvoering aan dat een 20 kV-kabel volgens de technische eisen in de grond ligt, vóórdat de sleuf wordt aangevuld. Wat daarna niet meer zichtbaar is, wordt op het moment van uitvoeren vastgelegd: meetwaarde, foto, plaats, tijd en wie het vastlegde. De volledige eisen staan in de Functionele specificatie Kabelcontrole 20 kV.

### 4.2 Wat werkt

- Projecten en tracédelen aanmaken; per tracédeel kiezen welke eisen aangetoond moeten worden.
- 17 technische eisen (8 grondwerk, 9 elektrotechniek) met directe toetsing aan de normwaarde: Voldoet, Voldoet niet of Onvolledig. Normset Liander als standaard, per project aan te passen.
- Per registratie foto's, GPS-positie, naam, rol en tijdstip; de gebruikte normwaarden worden mee opgeslagen.
- Registraties worden nooit verwijderd, alleen ingetrokken met reden. De laatste registratie per eis telt.
- Alleen de rol Werkverantwoordelijke kan een tracédeel vrijgeven voor aanvullen, en alleen als alle eisen vóór aanvullen voldoen.
- Bewijsdossier per project als PDF en Word, met foto's en volledige historie; delen via mail, Teams, WhatsApp.
- Werkt volledig offline; gegevens staan op het toestel.

### 4.3 Techniek

- Expo SDK 58, React Native 0.88, React 19.3, TypeScript 6, Expo Router (schermen in src/app/).
- Mappen: src/domain (eisen, toetsing, status; met tests), src/report (PDF en .docx), src/services (camera, GPS), src/storage (lokale opslag), src/components (UI).
- Een eis toevoegen is één object in src/domain/requirements.ts.
- AGENTS.md in de repository bevat de werkafspraken voor Expo (altijd de versie-documentatie lezen, npx expo install gebruiken, ios/ en android/ niet met de hand aanpassen).

```
npm ci                 # afhankelijkheden
npx expo start         # ontwikkelserver (Expo Go of development build)
npm test               # unit tests
npm run typecheck
npm run lint
npx eas-cli@latest build --profile preview --platform android    # testversie (.apk)
npx eas-cli@latest build --profile production --platform all     # App Store en Google Play
```

### 4.4 Supabase-koppeling (branch claude/epic-faraday-uysgcs)

Zonder koppeling werkt de app alleen lokaal. Met koppeling logt iedere gebruiker in met e-mail en wachtwoord, wordt alles eerst op het toestel opgeslagen en daarna verstuurd (na een wijziging, bij openen en elke 2 minuten), en zien alle ingelogde gebruikers dezelfde projecten en foto's. De database bewaakt de bewijsregels: registraties kunnen niet gewijzigd of verwijderd worden.

1. Database aanmaken: supabase/migrations/20261019000000_kabelcontrole.sql uitvoeren in de SQL Editor.
2. Openbare aanmelding uitzetten (Authentication, Sign In / Providers).
3. Gebruikers aanmaken door de beheerder (Authentication, Users).
4. Sleutels: de Project URL en de publishable key staan al in .env. Nooit de secret/service_role key in de app zetten.
5. App opnieuw starten en inloggen; bestaande gegevens worden bij de eerste synchronisatie geüpload.

Verder op deze branch: app.json is gekoppeld aan EAS-account b2l-bau. De app-naam is op 19-10 kort gewijzigd in ProjectMelder en daarna teruggedraaid naar Kabelcontrole 20 kV. Bij gelijktijdige wijziging van hetzelfde project op twee toestellen wint de laatst verstuurde versie; registraties zelf veranderen nooit.

### 4.5 Besluiten en open punten

| Nr | Onderwerp | Status |
|---|---|---|
| OP-01 | Normset | Besloten: Liander. Waarden nog verifiëren (OP-08). |
| OP-02 | Centrale opslag | Besloten: OneDrive/Teams (FR-30), niet gebouwd. Op branch claude/epic-faraday-uysgcs is centrale opslag via Supabase gebouwd. Besluit nodig: Supabase, OneDrive of beide. |
| OP-03 | Registraties verwijderen | Gebouwd: intrekken met reden, volledige historie. |
| OP-04 | Vrijgave aanvullen | Gebouwd: alleen Werkverantwoordelijke. |
| OP-05 | Extra eisen | Gebouwd: mantelbuis, inmeting, verdichting, eindsluiting, aarding, kabelgegevens. |
| OP-06 | Buigstraal | Gebouwd: fabrikantwaarde; Liander-eis nog leeg. |
| OP-07 | Stempel in foto's | Open. Voorstel: tijd, positie en tracédeel in de foto zelf. |
| OP-08 | Liander-specificatie | Open. Specificatie opvragen en normset markeren als geverifieerd. |
| OP-09 | Rol zonder inlog | Deels: op branch claude/epic-faraday-uysgcs is inloggen gebouwd; rollen komen nog uit Instellingen. |
| OP-10 | Tenant en Teams-map | Open. Alleen nodig als OneDrive gekozen wordt (app-registratie in Entra ID). |

## 5. ProjectMelder

### 5.1 Doel

Met ProjectMelder melden het eigen team en onderaannemers via spraak en foto's acties, besluiten, constateringen, afwijkingen, gereedmeldingen en verkeersmaatregelen. Alles komt in één bewaakte lijst met termijnen, herinneringen en escalatie. ProjectMelder is een aparte app in de map projectmelder/, gebouwd volgens het Functioneel ontwerp ProjectMelder (versie 0.1, concept van 19-10-2026). De naam is een werktitel.

### 5.2 Wat zit erin (MVP)

- Inloggen met mobiel nummer en sms-code; deelnemers uitnodigen op telefoonnummer.
- Foto's met tijd, GPS en kompasrichting; spraakopnamen met start- en eindtijd en positie.
- Chat per project (algemeen, intern, per onderaannemer); een bericht omzetten naar een melding.
- Melden met spraak, met AI-voorstel voor type, eigenaar en termijn (Claude via de serverfunctie suggest); altijd door de gebruiker bevestigd.
- Overlegmodus met acties en besluiten en verslag als PDF/Word.
- 8 meldingstypen met statusmodel en rechten per rol; verificatie door een ander dan de hersteller.
- Centrale lijst per project of over alle projecten (tabel op desktop, kaarten op mobiel), export PDF/Word/CSV; Mijn taken.
- Termijnen in werkdagen, herinneringen, escalatie en dagelijkse samenvatting; pushberichten; offline wachtrij; audit trail.

Nog niet gebouwd (fase 2 en 3): controlerondes met sjablonen, verkeersmaatregelenregister met controle-interval, foto-annotatie, kaart, kanban, dashboard, Microsoft 365-koppelingen, vertaling.

### 5.3 Techniek

- Expo SDK 58 met React Native Web (één codebasis voor iOS, Android en web), Expo Router.
- Supabase in de EU: Postgres met rijbeveiliging, sms-login, realtime, opslag, Edge Functions (suggest, notify, reminders) en pg_cron.
- Spraak naar tekst op het toestel (expo-speech-recognition); daarvoor is een development build nodig, geen Expo Go.
- Controle: npm run typecheck, lint en test; supabase/tests/run.sh voor migraties en rechten; deno check voor de serverfuncties.

### 5.4 Ingebruikname

De Installatiehandleiding ProjectMelder beschrijft alle stappen. Nodig zijn: een Supabase-project (EU Frankfurt), een sms-dienst (bijvoorbeeld Twilio), een Anthropic API-sleutel als geheim in Supabase, een Expo/EAS-account en voor publicatie Apple- en Google-ontwikkelaarsaccounts. Sluit voor het AI-voorstel een verwerkersovereenkomst af, omdat transcripties naar de Anthropic API gaan.

### 5.5 Open punten uit het functioneel ontwerp

| Nr | Vraag | Voorstel |
|---|---|---|
| OP-01 | Definitieve naam van de app | Werktitel ProjectMelder |
| OP-02 | Licentie voor onderaannemers | Gratis gasttoegang per project |
| OP-03 | Meldingstypen, categorieën en verplichte velden | Workshop met uitvoerders en WV |
| OP-04 | Overleggen opnemen | Alleen met toestemming; audio 90 dagen |
| OP-05 | Wie accordeert gereedmeldingen | Instelbaar per werkpakket |
| OP-06 | Termijnen en escalatieketen | Zie FE-79, FE-96, FE-97 |
| OP-07 | Telefoonnummer als identificatie; Microsoft 365 voor eigen team | Ja |
| OP-08 | Kabelcontrole integreren of apart houden | Fase 1 apart, fase 2 koppeling, later module |
| OP-09 | Lezersrol voor opdrachtgever/netbeheerder | Export; lezersrol in fase 2 |
| OP-10 | Talen | NL en EN in MVP |
| OP-11 | Zichtbaarheid telefoonnummers onderaannemers | Alleen eigen team, tenzij toegestaan |

### 5.6 Samenhang met de andere onderdelen

- Kabelcontrole: volgens OP-08 eerst apart, in fase 2 koppelen en later samenvoegen als module.
- Kostenbewaking BUKO: ProjectMelder kent het meldingstype verkeersmaatregel en plant een verkeersmaatregelenregister in fase 2. Daar past de kostenbewaking van verkeersmaatregelen later in.

## 6. Kostenbewaking BUKO verkeersmaatregelen

### 6.1 Doel

Het dashboard bewaakt de kosten van de verkeersmaatregelen van BUKO op basis van vier bronnen: het offerteoverzicht, het facturenoverzicht, de kostenraming in Excel en het kostenbudget. Het staat live op https://claude.ai/artifact/3KdYuHxHvqrvh73cJ3Bjhk.

### 6.2 Werking

Op het tabblad Importeren sleep je Excel- of CSV-bestanden in de pagina. Het dashboard herkent het soort bestand, de kopregel en de kolommen, toont een voorbeeld en vervangt bij importeren het vorige bestand van dat onderdeel. Totaal- en subtotaalregels worden overgeslagen.

| Onderdeel | Herkende kolommen (vet = verplicht) |
|---|---|
| Offerteoverzicht | offertenummer, datum, leverancier, omschrijving, kostenpost, **bedrag excl. btw**, status |
| Facturenoverzicht | factuurnummer, datum, offertenummer, omschrijving, kostenpost, **bedrag excl. btw**, betaalstatus |
| Kostenraming | code, kostenpost, omschrijving, hoeveelheid, eenheid, eenheidsprijs, bedrag (bedrag of hoeveelheid × prijs; kostenpost of omschrijving) |
| Kostenbudget | **kostenpost**, **budget** |

### 6.3 Berekening per kostenpost

- Opdracht = som van offertes met status akkoord, opdracht of gegund. Offertes zonder status tellen naar keuze bij het importeren als opdracht of in behandeling.
- Gefactureerd = som van facturen. Een factuur zonder eigen kostenpost krijgt de post van de offerte waar hij naar verwijst.
- Prognose eindkosten = hoogste van raming, opdracht en gefactureerd.
- Ruimte = budget − prognose. Signaal vanaf een instelbaar percentage van het budget (standaard 90 %).
- Zonder budget per post geldt het totaalbudget uit de projectinstellingen.

Aandachtspunten die het dashboard toont: project of post boven budget of boven het signaalpercentage, post zonder budget, opdracht boven raming, meer gefactureerd dan het offertebedrag, factuur op een offerte zonder opdracht, onbekend of ontbrekend offertenummer, dubbel factuurnummer, offertes of facturen zonder kostenpost.

Verder: kostenpost toewijzen in de tabellen (blijft bewaard bij een nieuwe import, gekoppeld aan het offerte- of factuurnummer), grafiek van het cumulatieve verloop tegen het budget, en export naar Excel.

### 6.4 Opslag en toegang

Het dashboard is een claude.ai-artifact met een eigen gedeelde database. De pagina vraagt drie mogelijkheden aan: db (gedeelde opslag), user met profile (naam van wie importeerde) en downloads (Excel-export). Iedereen die het dashboard mag bewerken of gebruiken, ziet dezelfde stand. Het dashboard is nu privé: deel het via het Share-menu om je team toegang te geven.

| Database | Inhoud |
|---|---|
| imports/&lt;onderdeel&gt; | Per onderdeel (offertes, facturen, raming, budget): bestandsnaam, tabblad, tijdstip, wie, aantal regels en blokken, voorbeeld ja/nee |
| chunks/&lt;onderdeel&gt;-&lt;n&gt; | De regels zelf, in blokken van maximaal 400 |
| toewijzing/offertes, toewijzing/facturen | Handmatig gekozen kostenposten per offerte- of factuurnummer |
| bewaking/instellingen | Projectnaam, totaalbudget en signaalpercentage |

### 6.5 Stand en beperkingen

- Het dashboard bevat alleen fictieve voorbeeldgegevens (duidelijk gemarkeerd). Er zijn nog geen eigen bestanden geïmporteerd en de projectinstellingen zijn niet ingevuld.
- De import is nog niet getest met de echte BUKO-overzichten. Controleer na de eerste import de kolomkoppeling en de totalen.
- Bedragen worden als exclusief btw behandeld; een kolom ‘incl. btw’ wordt niet automatisch gekozen.
- De offertestatus wordt herkend aan trefwoorden (akkoord, opdracht, gegund, afgewezen, vervallen enzovoort).
- Een nieuwe import vervangt het vorige bestand; er wordt geen historie van eerdere imports bewaard.
- De Excel-lezer (SheetJS 0.18.5) wordt geladen van cdnjs.cloudflare.com.

### 6.6 Verder in een ander project

- Blijven gebruiken: de link blijft werken, los van de repository of sessie. Wil je hem vanuit een nieuwe Claude-sessie aanpassen, geef dan de link; Claude leest de pagina eerst en werkt dezelfde link bij.
- Nieuwe kopie: publiceer tools/kostenbewaking-buko/index.html als nieuw artifact met de mogelijkheden db, user (scope profile) en downloads. De nieuwe kopie begint met een lege database; importeer de bestanden opnieuw.
- Integreren: later onderbrengen in het verkeersmaatregelenregister van ProjectMelder (fase 2).

## 7. Aanbevolen volgende stappen

1. Branches samenvoegen tot één hoofdbranch (bijvoorbeeld main) en die als standaardbranch instellen. De proefsamenvoeging gaf geen conflicten; draai daarna de tests van beide apps.
2. Kabelcontrole: besluiten over centrale opslag (Supabase, OneDrive of beide) en de rol-afhandeling (OP-02, OP-09, OP-10).
3. Kabelcontrole: de Liander-specificatie opvragen en de normset verifiëren (OP-08); besluit over het fotostempel (OP-07).
4. Kabelcontrole: testversie bouwen met EAS (preview, Android .apk) en een pilot in het veld draaien.
5. ProjectMelder: open punten uit hoofdstuk 14 van het functioneel ontwerp beslissen, installeren volgens de handleiding, verwerkersovereenkomst met Anthropic afsluiten en een pilot met 1–2 projecten starten.
6. Kostenbewaking BUKO: de echte offerte- en facturenoverzichten, raming en budget importeren, totalen controleren, projectinstellingen invullen en het dashboard met het team delen. De lege testpagina verwijderen.
7. Onderhoud: npm meldt verouderde pakketten (onder andere eslint 9). Meenemen bij de volgende Expo SDK-upgrade, met npx expo install --fix.

## 8. Verder werken in een nieuw project

### 8.1 Code overzetten

Alle code en documenten staan in github.com/b2lbau/projectcontrol. Samenvoegen en, als je een nieuwe repository wilt, alles daarheen kopiëren:

```
git clone https://github.com/b2lbau/projectcontrol.git
cd projectcontrol
git checkout -b main origin/claude/eloquent-heisenberg-xiilep
git merge origin/claude/epic-faraday-uysgcs
git merge origin/claude/sweet-maxwell-kzt2hs
npm ci && npm test && npm run typecheck && npm run lint
(cd projectmelder && npm ci && npm test)

# optioneel: naar een nieuwe repository
git remote add nieuw https://github.com/<organisatie>/<nieuwe-repo>.git
git push nieuw main
```

### 8.2 Nieuwe Claude-sessie of Claude-project

- Koppel de (nieuwe) repository aan de sessie of het project.
- Neem AGENTS.md mee: die bevat de werkafspraken voor Expo.
- docs/overdracht/OVERDRACHT.md is de leesbare versie van dit dossier voor Claude. Laat die als eerste lezen, of zet hem in de projectkennis.
- Plak de startinstructie hieronder als eerste bericht en vul de taak in.

```
Dit is het vervolg van het project Projectcontrol (repository b2lbau/projectcontrol).
Lees eerst docs/overdracht/OVERDRACHT.md en AGENTS.md.
Onderdelen: Kabelcontrole 20 kV (Expo-app, hoofdmap), de Supabase-koppeling daarvan,
ProjectMelder (map projectmelder/) en het dashboard Kostenbewaking BUKO verkeersmaatregelen
(tools/kostenbewaking-buko/, live op https://claude.ai/artifact/3KdYuHxHvqrvh73cJ3Bjhk).
Werk in het Nederlands. Maak tekstdocumenten altijd als .docx en .pdf.
Taak: <beschrijf hier wat je wilt doen>
```

### 8.3 Wat niet in de repository zit

De volgende zaken verhuizen niet mee met de code. Regel de toegang in het nieuwe project apart:

| Wat | Waar het staat | Actie |
|---|---|---|
| Gegevens van het BUKO-dashboard | Database van het artifact op claude.ai | Link blijft werken; bij een nieuwe kopie opnieuw importeren |
| Gegevens en gebruikers Kabelcontrole | Supabase-project znfrrmrsbylekavbfviq | Toegang tot het Supabase-account regelen |
| Supabase ProjectMelder | Nog niet aangemaakt | Aanmaken volgens de installatiehandleiding |
| Builds en pushberichten | EAS-account b2l-bau | Toegang tot het Expo-account regelen |
| Geheimen | Anthropic API-sleutel, sms-dienst, service_role key | Nooit in de repository; per omgeving opnieuw instellen |

## Bijlage: controle bij overdracht (11-12-2026)

| Controle | Uitkomst |
|---|---|
| npm ci op branch claude/eloquent-heisenberg-xiilep | Geslaagd (1329 pakketten) |
| Unit tests Kabelcontrole (npm test) | 3 testsuites, 23 tests geslaagd |
| Typecheck (tsc --noEmit) | Geen fouten |
| Lint (expo lint) | Geen fouten |
| Proefsamenvoeging van de drie app-branches | Zonder conflicten |
| Database BUKO-dashboard | 4 onderdelen met voorbeeldgegevens; geen instellingen |
| Branches claude/epic-faraday-uysgcs en claude/sweet-maxwell-kzt2hs | Niet opnieuw getest bij deze overdracht |
