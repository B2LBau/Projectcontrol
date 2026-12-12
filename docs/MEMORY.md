# Projectgeheugen – Kabelcontrole 20 kV

Lees dit eerst in een nieuwe sessie. Bijgewerkt: 2026-12-12.

## Doel

Mobiele app (iOS + Android) voor civiel grondwerk en elektrotechnische montage bij de aanleg van
20 kV-kabels (12/20 kV XLPE) in de grond. Kern: per tracédeel **tijdig aantonen** – vóór het aanvullen
van de sleuf – dat aan de technische eisen is voldaan, met meetwaarde, foto, GPS, tijd en naam/rol.
Opdrachtgever/gebruiker: Klaas de Groot (Projectbeheerst). Taal van app, docs en communicatie: Nederlands.

## Voorkeuren van de gebruiker

- Tekstdocumenten om te downloaden altijd als **.docx én .pdf** aanleveren.
- Liever nu meer informatie vastleggen dan later te weinig.

## Waar alles staat

- Repo `b2lbau/projectcontrol`, branch `claude/mobile-app-grondwerk-elektro-bw1yr9`. Nog geen PR.
- Functionele specificatie (leidend, online): https://claude.ai/code/artifact/c062975c-c832-4199-b087-7b43c22a0ae1
  Momentopname: `docs/Functionele_specificatie_Kabelcontrole_20kV.docx` / `.pdf`.
- Overdrachtsdocument: https://claude.ai/artifact/GgPqNvYnuYqtR8JudmnmvS en `docs/Overdracht_Kabelcontrole_20kV.docx` / `.pdf`.
- `README.md` (gebruik en eisentabel), `AGENTS.md` (Expo-regels: altijd volgen).

## Techniek

- Expo SDK 58, React Native 0.88, React 19.3, TypeScript 6, Expo Router (routes in `src/app/`).
- Opslag: één JSON-blob in AsyncStorage (`kabelcontrole20kv:data`), met `migrate()` in
  `src/storage/store.tsx` voor velden uit oudere versies. Foto's in `Paths.document/fotos`.
- PDF: `expo-print` (HTML in `src/report/html.ts`). Word: `docx`-bibliotheek (`src/report/docx.ts`);
  die heeft een globale `Buffer` nodig → `src/report/buffer.ts` (polyfill). Delen: `expo-sharing`.
- `expo-file-system` heeft in SDK 58 de nieuwe API (`File`, `Directory`, `Paths`; `copy`/`write` zijn async).

## Domein (src/domain)

- `requirements.ts`: 17 eisen als data (invoer, normwaarden met standaard, minFotos, `beforeBackfill`,
  `evaluate`). Grondwerk: dekking, zandomhulling, markering, kruising, parallel, mantelbuis, inmeting,
  verdichting. Elektro: buigstraal, trekkracht, legtemperatuur, kabelgegevens, mof, eindsluiting,
  aarding, mantelproef, vlf. Elf zijn `beforeBackfill`.
- Uitkomst: `voldoet` / `voldoet_niet` / `onvolledig` (+ `ontbreekt` als er geen registratie is).
  Eén afkeur gaat voor een ontbrekend gegeven. Te weinig foto's = onvolledig.
- `status.ts`: laatste **niet-ingetrokken** registratie per eis telt; `registrationRole` geeft
  actueel / vervangen / ingetrokken.
- `roles.ts`: rollen; alleen `werkverantwoordelijke` mag vrijgeven of een vrijgave intrekken.
- Registratie bewaart de gebruikte normwaarden (`params`), zodat latere wijzigingen niets veranderen.

## Besluiten (spec hoofdstuk 10)

- OP-01 normset **Liander** (waarden = uitgangspunt, niet geverifieerd; Liander-spec niet openbaar).
- OP-02 opslag in **OneDrive gekoppeld aan Teams-map** → FR-30, **nog niet gebouwd**.
- OP-03 registraties **nooit verwijderen**; intrekken met reden; projecten/tracédelen met registraties
  niet verwijderbaar; volledige historie + vrijgavehistorie in dossier.
- OP-04 vrijgave alleen door **werkverantwoordelijke**.
- OP-05 alle kandidaat-eisen toegevoegd (+ kabel- en haspelgegevens).
- OP-06 buigstraal: fabrikantwaarde per registratie (invoer), Liander-eis als projectparameter
  `factorNetbeheerder` (0 = nog geen); de strengste telt.

## Open

- OP-07 fotostempel (tijd/positie/tracédeel in de foto)? – opdrachtgever.
- OP-08 Liander-specificatie leveren en normwaarden verifiëren.
- OP-09 rol zonder inlog niet afgedwongen → voorstel inloggen met Microsoft-account.
- OP-10 voor OneDrive: tenant, client-ID (Entra ID app-registratie, Files.ReadWrite + Sites.ReadWrite),
  Teams-team en map per project.
- Nog nooit op een echte telefoon getest (camera, GPS, export, delen). Eigen icoon ontbreekt.

## Werkwijze en valkuilen

- Controles vóór elke commit: `npm run typecheck`, `npm run lint`, `npm test`
  (23 tests), en bij twijfel `npx expo export --platform android --platform ios`.
- Pakketten via `npx expo install`; in de cloudomgeving zijn api.expo.dev en docs.expo.dev
  geblokkeerd → `EXPO_OFFLINE=1 npx expo install …` en API's nalezen in `node_modules/*/build/*.d.ts`.
- `react-dom@19.3.0` staat expliciet in package.json om een peer-conflict (expo-router) op te lossen.
- TS 6: `tsconfig.json` heeft `"types": ["jest"]`.
- React Compiler-lint: geen ref-mutatie tijdens render, geen overbodige `useMemo`.
- `ios/` en `android/` nooit met de hand maken (CNG).
- Commitberichten in het Nederlands; nooit een modelnaam in commits of code.
- Na wijziging van de online specificatie: opnieuw exporteren naar docx + pdf in `docs/` en committen.
