# ProjectMelder – werkafspraken

Spraak- en fotogestuurde meldingsapp (iOS, Android, web) op Expo SDK 58 + Supabase. Achtergrond, status en
bekende beperkingen: `../docs/OVERDRACHT.md`. Functioneel ontwerp en installatiehandleiding staan in `../docs/`.

## Commando's (vanuit `projectmelder/`)
- `npm run typecheck && npm run lint && npm test` – altijd vóór een commit.
- `node scripts/sync-shared.js` – na elke wijziging in `src/domain/{types,workdays,deadlines}.ts`; `shared.test.ts` faalt anders.
- `supabase/tests/run.sh` (met `PGHOST`/`PGPORT`/`PGUSER`) – na elke wijziging in `supabase/migrations`; vereist lokale PostgreSQL 15+.
- `deno check supabase/functions/*/index.ts` – met `nodeModulesDir: "none"`, anders pakt Deno de app-`node_modules`.
- Nieuwe pakketten: `npx expo install <pkg>`; werkt dat niet (netwerk), neem de versie uit `node_modules/expo/bundledNativeModules.json`.

## Structuur
- `src/app` schermen (Expo Router), `src/components` UI, `src/domain` pure logica met tests, `src/lib` Supabase/wachtrij/media, `src/report` export.
- `supabase/migrations` schema, RLS en RPC’s; `supabase/functions` Edge Functions (Deno): `suggest`, `notify`, `reminders`; `_shared/{types,workdays,deadlines}.ts` zijn gegenereerd.

## Regels
- Alle UI-tekst en commentaar in het Nederlands; grote tikvlakken (gebruik buiten, met handschoenen).
- Meldingen nooit direct updaten of verwijderen: alleen via RPC’s (`item_set_status`, `item_set_due`, …) die `item_events` vullen. Intrekken i.p.v. verwijderen.
- Statusmodel staat zowel in `src/domain/status.ts` als in `item_statuses`/`item_transitions` (migratie 1): wijzig beide.
- Rechten worden in de database afgedwongen (RLS + RPC’s); de app toont alleen wat mag. Onderaannemers zien nooit kanaal "intern" of meldingen met `visibility = 'intern'`.
- Tijd en locatie van opnames komen van het toestel op het opnamemoment en zijn niet door de gebruiker te wijzigen.
- Nieuwe migraties als nieuw bestand toevoegen; bestaande migraties niet aanpassen zodra ze in een echt project staan.
- Geen sleutels in de app: alleen `EXPO_PUBLIC_SUPABASE_URL` en de anon/publishable key in `.env.local`. `ANTHROPIC_API_KEY` en service-sleutel alleen als Supabase-secret/Vault.
- AI-voorstel: model `claude-opus-5-5`, effort `low`, `fallbacks: 'default'`; de melder bevestigt altijd.
- Spraak, camera en push werken niet in Expo Go; test met een development build.
- `ios/` en `android/` niet aanmaken of bewerken (Continuous Native Generation).
- Tekstdocumenten voor de opdrachtgever altijd als .docx én .pdf leveren.
