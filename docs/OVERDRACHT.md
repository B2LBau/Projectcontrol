# Overdracht ProjectMelder

| | |
|---|---|
| Datum | 12 december 2026 |
| Opdrachtgever | Klaas de Groot, Projectbeheerst |
| Repository | `b2lbau/projectcontrol`, branch `claude/sweet-maxwell-kzt2hs` (nog geen pull request) |
| App-versie | 0.1.0 (MVP, nog niet in productie) |
| Status | Code af voor MVP en getest zonder echte server; **nog nooit gedraaid tegen een echt Supabase-project of op een telefoon** |

## 1. Waar gaat het om

ProjectMelder is een app (iOS, Android, web) waarmee het eigen team en onderaannemers via **spraak en foto’s**
acties, besluiten, constateringen, afwijkingen, gereedmeldingen en verkeersmaatregelen melden. Alles komt in
één bewaakte lijst met termijnen, herinneringen en escalatie. Melders worden herkend aan hun **mobiele nummer**;
bij elke foto en spraakopname worden **tijd en locatie** vastgelegd.

De repository bevat twee losse apps:

| Map | App | Status |
|---|---|---|
| `/` (root: `src/`, `app.json`) | Kabelcontrole 20 kV – bewijsdossier kabelaanleg | Eerder opgeleverd, niet aangeraakt in dit traject |
| `projectmelder/` | ProjectMelder | Dit traject |

## 2. Documenten

| Document | Inhoud |
|---|---|
| `docs/Functioneel_ontwerp_ProjectMelder.docx/.pdf` | Functioneel ontwerp v0.1 (rollen, meldingstypen, statusmodellen, eisen FE-xx, fasering, 11 open punten) |
| `docs/Installatiehandleiding_ProjectMelder.docx/.pdf` | Installatiehandleiding v1.1 voor de beheerder (accounts, Supabase, sms, push, publiceren, ingebruikname, problemen oplossen) |
| `projectmelder/README.md` | Technisch overzicht en korte installatie |
| `docs/OVERDRACHT.md` | Dit document |
| `CLAUDE.md`, `projectmelder/CLAUDE.md` | Werkafspraken voor Claude Code (projectgeheugen) |

## 3. Architectuur

```
Telefoon / browser (Expo SDK 58, React Native + React Native Web, Expo Router)
  │  sms-login, REST, realtime, opslag
  ▼
Supabase (EU) ── Postgres + rijbeveiliging (RLS) + audit trail
  │              Storage-bucket "media" (foto's, spraak)
  │              pg_cron (elk kwartier) + pg_net
  ├─ Edge Function suggest   → Anthropic API (Claude, AI-voorstel)
  ├─ Edge Function notify    → Expo push → APNs / FCM
  └─ Edge Function reminders → Expo push (herinneringen, escalatie, dagsamenvatting)
```

Spraak-naar-tekst gebeurt **op het toestel** (`expo-speech-recognition`); de audio wordt als bewijs geüpload.
Zonder verbinding maakt de app een lokaal voorstel (`src/domain/suggest.ts`) en zet alles in een wachtrij.

## 4. Wat er gebouwd is

- Inloggen met mobiel nummer + sms-code; uitnodigen op nummer; nummer wordt bij eerste inlog herkend (`claim_invites()`); onbekende nummers kunnen toegang aanvragen.
- Tijd, GPS (met nauwkeurigheid), kompasrichting bij foto’s; start/eindtijd en positie bij spraak; offline blijft het werkelijke opnamemoment staan; geïmporteerde foto’s gemarkeerd.
- Chat per project (Algemeen, Intern team, per onderaannemer); bericht lang indrukken → melding; berichten intrekken (origineel in `message_audit`).
- Melden met spraak of tekst → AI-voorstel (meerdere meldingen uit één opname mogelijk) → altijd bevestigen.
- 8 meldingstypen met statusmodel en rechten per rol; verificatie van herstel door een ander dan de hersteller.
- Lijst per project of **over alle projecten**, sorteerbare **tabel** (desktop) of kaarten (mobiel), kerncijfers, snelfilters, zoeken in ingesproken tekst, live bijwerken, export PDF/Word/CSV.
- Mijn taken (te laat, vandaag, deze week), over alle projecten.
- Overlegmodus: acties/besluiten inspreken, aanwezigheid, open acties uit eerdere overleggen, verslag PDF/Word.
- Termijnen in werkdagen incl. Nederlandse feestdagen; herinneringen 2 werkdagen vóór / op de dag / 1 werkdag na; escalatie na 2 werkdagen; dagsamenvatting 07:00; stille uren (behalve kritiek).
- Pushberichten bij toewijzing, kritieke/urgente meldingen, gereedmelding, statuswijziging en chat.
- Offline wachtrij voor meldingen, berichten en bestanden.
- Audit trail: meldingen alleen te wijzigen via databasefuncties; elke wijziging in `item_events`; niets wordt verwijderd.

## 5. Wat getest is – en wat niet

| Getest | Hoe |
|---|---|
| Domeinlogica (werkdagen, feestdagen, termijnen, herinneringsschema, statusmodel, telefoonnummers, spraak → datum/eigenaar/locatie, sorteren/kerncijfers) | Jest, 23 tests (`npm test`) |
| Rapporten PDF-HTML, Word, CSV | Jest |
| Migraties, RLS, nummerherkenning, rechten eigen team vs. onderaannemer, statusovergangen, audit trail, intrekken, toegangsaanvragen, overleg afronden, notify-triggers, cron-job | `supabase/tests/run.sh` op lokale PostgreSQL 16 met nagebootste Supabase-onderdelen |
| Edge Functions | Alleen `deno check` (types), niet uitgevoerd |
| Schermen | Webversie in Chromium met nagebootste server-antwoorden (screenshots) |
| Typecheck en lint | `npm run typecheck`, `npm run lint` – schoon |

**Niet getest:** echte Supabase (sms-login, opslag, realtime, cron, Vault), de serverfuncties in werking, de
Anthropic-aanroep, pushbezorging, spraakherkenning en camera op een echt toestel, EAS-builds, App Store/Play-review.
Zie §7 voor de eerste stappen om dat te doen.

## 6. Ontwikkelen

```bash
cd projectmelder
npm install
cp .env.example .env.local            # EXPO_PUBLIC_SUPABASE_URL en EXPO_PUBLIC_SUPABASE_ANON_KEY
npx expo start                        # w = web
npm run typecheck && npm run lint && npm test
node scripts/sync-shared.js           # na elke wijziging in src/domain/{types,workdays,deadlines}.ts
PGHOST=... PGPORT=... PGUSER=postgres supabase/tests/run.sh   # lokale PostgreSQL 15+ nodig
deno check supabase/functions/*/index.ts                      # met nodeModulesDir "none"
```

Spraak, camera, locatie en push werken niet in Expo Go: gebruik een development build
(`npx eas-cli@latest build --profile development`). Gebruik `npx expo install` voor nieuwe pakketten
(SDK-compatibele versies); in deze sandbox faalde dat op netwerk, toen zijn versies uit
`node_modules/expo/bundledNativeModules.json` gehaald.

## 7. Eerste stappen naar livegang

Volledige stappen staan in de installatiehandleiding. Samengevat:

1. Accounts (op naam van de organisatie): Supabase (EU Frankfurt), Twilio of andere sms-dienst, Anthropic, Expo, Apple Developer, Google Play, Firebase.
2. Supabase: telefoon-login + sms-dienst aan, e-mail-login uit; `npx supabase link` + `db push`; `secrets set ANTHROPIC_API_KEY`; `functions deploy suggest notify reminders`; Vault-geheimen `project_url` en `service_role_key`.
3. App: `.env.local`; bundel-ID’s in `app.json` definitief maken; `eas init`.
4. **Vóór de eerste productiebuild:** `npx expo install expo-updates` en per profiel een `channel` in `eas.json` (nu niet aanwezig; zonder dit werkt `eas update` niet).
5. Push: `google-services.json` + FCM-sleutel in EAS; APNs-sleutel via EAS.
6. Testplan uitvoeren op twee telefoons (handleiding §7.4 en §8.3) en een onderaannemer-account.
7. Verwerkersovereenkomsten (Supabase, sms-dienst, Anthropic) en privacyverklaring.

## 8. Bekende beperkingen en aandachtspunten

| Onderwerp | Toelichting | Voorstel |
|---|---|---|
| Opslag-rechten | Storage-policy controleert projectlidmaatschap, niet de zichtbaarheid per melding. Een onderaannemer die het pad van een interne foto kent, kan die ophalen. Paden zijn willekeurige UUID’s en worden alleen getoond bij zichtbare meldingen. | Policy uitbreiden met koppeling via `attachments` → `can_see_item_id()` |
| Concept-meldingen | Bewaard in geheugen (`src/lib/draft.ts`); weg bij herstart vóór opslaan. Na opslaan staan ze veilig in de wachtrij. | Eventueel in AsyncStorage bewaren |
| Wachtrij | Na 5 mislukte pogingen (geen netwerkfout) kan de gebruiker het item verwijderen. | Monitoren in pilot |
| Herinneringen | `notification_log` wordt gevuld vóór verzenden; mislukte push wordt niet opnieuw geprobeerd. | Acceptabel voor pilot |
| Toesteltijd | Controle van toesteltijd tegen servertijd (FO FE-12) niet gebouwd. | Fase 2 |
| Excel | Export is CSV (puntkomma, UTF-8 BOM), geen .xlsx. | Bij behoefte xlsx-bibliotheek |
| Limieten | Lijst haalt max. 500 meldingen per project / 2000 over alle projecten op. | Paginering bij groei |
| Deelnemer uit project halen | Functie `set_member_active` bestaat, maar zonder knop in de app. | Knop in Deelnemers-scherm |
| AI-model | `claude-opus-5-5`, effort `low`, server-side fallback `default` (beta `server-side-fallback-2026-07-01`). Transcripties gaan naar Anthropic. | Kosten/kwaliteit volgen in pilot |
| `expo-updates` | Niet geïnstalleerd, geen channels in `eas.json`. | Zie §7 stap 4 |

## 9. Nog niet gebouwd (fase 2/3 uit het FO)

Controlerondes met checklistsjablonen, register verkeersmaatregelen met controle-interval, foto-annotatie,
kaartweergave, kanban/kalender, dashboard met grafieken, pushmeldingen in de browser, Microsoft 365-koppelingen
(SSO, agenda, SharePoint), koppeling met de Kabelcontrole 20 kV-app, vertaling/meertaligheid, beeldherkenning.

## 10. Genomen beslissingen

| Beslissing | Reden |
|---|---|
| Aparte app in `projectmelder/` naast Kabelcontrole | FO: fase 1 apart, later koppelen |
| Supabase als backend | Alles in één (Postgres, sms-auth, realtime, opslag, functies, cron) in EU; gekozen door opdrachtgever |
| Spraak-naar-tekst op het toestel | Geen extra verwerker of kosten; werkt deels offline |
| Wijzigingen aan meldingen alleen via RPC’s | Afdwingbare audit trail en rechten in de database |
| Statusmodel dubbel (TS + SQL-tabel) | UI toont alleen toegestane knoppen; database blijft de autoriteit |
| Domeinlogica gedeeld met Edge Functions via `scripts/sync-shared.js` | Zelfde termijnregels in app en server; test bewaakt synchronisatie |
| Drafts via route-parameter i.p.v. eenmalig ophalen | Scherm kan twee keer mounten; eerder raakte het concept zoek |

## 11. Open punten uit het FO (nog te besluiten)

Naam van de app; licentie/gasttoegang onderaannemers; definitieve meldingstypen en verplichte velden; opnemen
van hele overleggen; beoordelaar gereedmelding per werkpakket; standaardtermijnen en escalatieketen; zichtbaarheid
telefoonnummers van onderaannemers; talen; rol opdrachtgever/netbeheerder. Zie FO hoofdstuk 14.
