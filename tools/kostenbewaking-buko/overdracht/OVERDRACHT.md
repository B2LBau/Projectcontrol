# Overdrachtsdossier Kostenbewaking BUKO

_Online dashboard voor de kostenbewaking van verkeersmaatregelen van BUKO_

- **Datum:** 11 december 2026
- **Opgesteld voor:** Klaas de Groot, Projectbeheerst
- **Dashboard:** https://claude.ai/artifact/3KdYuHxHvqrvh73cJ3Bjhk
- **Broncode:** github.com/b2lbau/projectcontrol, branch claude/eloquent-heisenberg-xiilep, map tools/kostenbewaking-buko/
- **Doel:** In een nieuw project verder werken aan alleen de kostenbewaking BUKO

## 1. Doel van dit dossier

Dit dossier draagt de kostenbewaking van de verkeersmaatregelen van BUKO over naar een nieuw project. Het beschrijft wat het dashboard doet, hoe het werkt, waar alles staat, wat de stand is en wat de volgende stappen zijn. Met dit dossier en de map tools/kostenbewaking-buko/ kan iemand anders, of Claude in een nieuwe sessie, zonder voorkennis verder.

Alleen de kostenbewaking gaat mee. De andere onderdelen van de repository Projectcontrol (de apps Kabelcontrole 20 kV en ProjectMelder) horen er niet bij en zijn voor dit project niet nodig.

## 2. Samenvatting

| Onderwerp | Stand (11-12-2026) |
|---|---|
| Wat | Online dashboard dat per kostenpost budget, raming, opdracht, gefactureerd, prognose en ruimte toont, met aandachtspunten bij afwijkingen |
| Bronnen | Offerteoverzicht, facturenoverzicht, kostenraming (Excel) en kostenbudget, in te lezen als .xlsx, .xls, .xlsm of .csv |
| Waar | https://claude.ai/artifact/3KdYuHxHvqrvh73cJ3Bjhk (claude.ai-artifact, privé tot het gedeeld wordt) |
| Gegevens | Alleen fictieve voorbeeldgegevens, duidelijk gemarkeerd. Nog geen echte BUKO-bestanden geïmporteerd; projectinstellingen leeg |
| Getest | Script zonder fouten; inlezen van bedragen getest; opslaan en teruglezen van gegevens gecontroleerd. Niet getest met de echte BUKO-overzichten |
| Eerstvolgende stap | Echte bestanden importeren, kolomkoppeling en totalen controleren, instellingen invullen, delen met het team |

## 3. Vindplaatsen

| Wat | Locatie |
|---|---|
| Dashboard (live) | https://claude.ai/artifact/3KdYuHxHvqrvh73cJ3Bjhk |
| Lege testpagina | https://claude.ai/artifact/Vk1ohJVjCRdC6tavVyay3y (per ongeluk aangemaakt; mag verwijderd worden) |
| Broncode pagina | tools/kostenbewaking-buko/index.html (één bestand, ongeveer 1.200 regels HTML, CSS en JavaScript) |
| Korte uitleg | tools/kostenbewaking-buko/README.md |
| Dit dossier | tools/kostenbewaking-buko/overdracht/ (Word, PDF en OVERDRACHT.md voor Claude) |
| Repository | github.com/b2lbau/projectcontrol, branch claude/eloquent-heisenberg-xiilep |
| Gegevens | In de database van het artifact op claude.ai, niet in de repository (zie 6.3) |

## 4. Werking voor de gebruiker

### 4.1 Schermen

| Tabblad | Inhoud |
|---|---|
| Overzicht | Kerncijfers (budget, prognose, ruimte of tekort, raming, opdracht, gefactureerd), budgetbalk, tabel per kostenpost met status, aandachtspunten en het kostenverloop in de tijd |
| Offertes | Alle offertes met status, gefactureerd en restant per offerte; zoeken, filteren op status, kostenpost kiezen bij regels zonder post |
| Facturen | Alle facturen met gekoppelde offerte en betaalstatus; filters openstaand, betaald, zonder offerte; kostenpost kiezen |
| Raming & budget | Het ingelezen kostenbudget en de kostenraming regel voor regel |
| Importeren | Stand per onderdeel, bestanden inslepen met kolomkoppeling, projectinstellingen |

### 4.2 Bestanden importeren

1. Ga naar het tabblad Importeren en sleep één of meer bestanden in het vak, of kies ze met de knop.
2. Per bestand verschijnt een kaart. Het dashboard raadt het soort bestand aan de bestandsnaam en de kolomkoppen, zoekt de kopregel in de eerste 30 rijen en koppelt de kolommen.
3. Controleer en pas waar nodig aan: soort bestand, tabblad, kopregel en per veld de kolom. Een rood sterretje is verplicht.
4. Controleer het voorbeeld (eerste 6 regels) en het aantal regels met het totaal.
5. Kies Importeren. Het nieuwe bestand vervangt het vorige bestand van hetzelfde onderdeel.

| Onderdeel | Velden (vet = verplicht) |
|---|---|
| Offerteoverzicht | offertenummer, datum, leverancier, omschrijving, kostenpost, **bedrag excl. btw**, status |
| Facturenoverzicht | factuurnummer, factuurdatum, offertenummer, leverancier, omschrijving, kostenpost, **bedrag excl. btw**, betaalstatus |
| Kostenraming | code, kostenpost, omschrijving, hoeveelheid, eenheid, eenheidsprijs, bedrag. Nodig: kostenpost of omschrijving, en bedrag of hoeveelheid plus eenheidsprijs |
| Kostenbudget | **kostenpost**, **budget** |

Bij het importeren:

- Regels zonder bedrag worden overgeslagen. Totaal-, subtotaal- en btw-regels worden overgeslagen (uit te zetten).
- Bedragen in Nederlandse en Engelse notatie worden herkend, ook ‘€ 3.500,-’ en negatieve bedragen tussen haakjes.
- Datums worden herkend als Excel-datum, als dd-mm-jjjj en als jjjj-mm-dd.
- Een kolom met ‘incl. btw’ wordt niet automatisch als bedrag gekozen.
- Heeft het offerteoverzicht geen statuskolom, dan kies je of die offertes als Opdracht of als In behandeling tellen.

### 4.3 Projectinstellingen

- Projectnaam: verschijnt als titel van het dashboard en in de bestandsnaam van de export.
- Totaalbudget: geldt alleen als er geen budget per kostenpost is ingelezen.
- Signaalpercentage: vanaf welk percentage van het budget een post of het project oranje wordt (standaard 90 %, instelbaar 50–100 %).

### 4.4 Kostenpost toewijzen en exporteren

Heeft een offerte of factuur geen kostenpost, dan kies je die in de tabel. De keuze wordt bewaard en blijft gelden na een nieuwe import, omdat hij gekoppeld is aan het offerte- of factuurnummer. Met Exporteer naar Excel krijg je een werkmap met de tabbladen Per kostenpost, Aandachtspunten, Offertes en Facturen.

## 5. Rekenregels

### 5.1 Per kostenpost

| Grootheid | Berekening |
|---|---|
| Budget | Som van het kostenbudget voor de post |
| Raming | Som van de ramingsregels voor de post (kostenpost, of anders de omschrijving) |
| Opdracht | Som van offertes met status Opdracht |
| In behandeling | Som van offertes met status In behandeling (telt niet mee in de prognose) |
| Gefactureerd | Som van de facturen |
| Prognose eindkosten | Hoogste van raming, opdracht en gefactureerd |
| Ruimte | Budget − prognose (negatief = tekort) |
| Status | Binnen budget; oranje vanaf het signaalpercentage; rood (Overschreden) boven 100 %; Geen budget als de post niet in het budget staat |

Kostenposten uit de verschillende bestanden worden samengevoegd op naam, zonder verschil tussen hoofd- en kleine letters of extra spaties. ‘Bebording’ en ‘bebording ’ zijn dus dezelfde post, maar ‘Bebording’ en ‘Bebakening’ niet. Gebruik daarom in alle bestanden dezelfde postnamen.

### 5.2 Statussen en koppelingen

| Onderwerp | Regel |
|---|---|
| Offerte: Vervallen | Status bevat onder meer niet akkoord, afgewezen, vervallen, geannuleerd, afgekeurd, verlopen, ingetrokken of nee |
| Offerte: Opdracht | Status bevat onder meer akkoord, opdracht, gegund, geaccepteerd, goedgekeurd, ja, getekend, besteld, verstrekt of definitief |
| Offerte: In behandeling | Elke andere ingevulde status |
| Factuur betaald | Status bevat betaald, voldaan of ja, en niet onbetaald, niet, open of nee |
| Factuur ↔ offerte | Op offertenummer, zonder verschil in spaties, streepjes en hoofdletters |
| Kostenpost factuur | Eigen kolom; anders handmatige keuze; anders de post van de gekoppelde offerte |

### 5.3 Aandachtspunten

Het dashboard toont de volgende punten, met Actie (rood) bovenaan en Let op (oranje) daaronder:

| Soort | Punt |
|---|---|
| Actie | Prognose van het project boven het budget |
| Actie | Kostenpost boven budget |
| Actie | Meer gefactureerd dan het offertebedrag |
| Actie | Factuurnummer komt meer dan eens voor |
| Let op | Project of post boven het signaalpercentage |
| Let op | Kosten op een post die niet in het budget staat |
| Let op | Opdracht hoger dan de raming van de post |
| Let op | Gefactureerd op een offerte die niet op Opdracht staat |
| Let op | Factuur verwijst naar een offerte die niet in het overzicht staat |
| Let op | Facturen zonder offertenummer (samen) |
| Let op | Offertes of facturen zonder kostenpost (samen) |
| Let op | Geen budget ingesteld |

## 6. Techniek

### 6.1 Opbouw

- Eén HTML-pagina zonder bouwstap: tools/kostenbewaking-buko/index.html. Geen frameworks; alleen de Excel-lezer SheetJS 0.18.5 van cdnjs.cloudflare.com en de lettertypen Overpass en Overpass Mono van Google Fonts.
- Gepubliceerd als artifact op claude.ai. De pagina vraagt drie mogelijkheden aan: db (gedeelde database), user met scope profile (wie importeerde) en downloads (Excel-export).
- Zonder database (bijvoorbeeld lokaal geopend) werkt de pagina ook, maar blijven gegevens niet bewaard; de pagina meldt dat.
- Licht en donker thema; bruikbaar vanaf telefoonbreedte.

### 6.2 Indeling van de code

| Deel in index.html | Wat het doet |
|---|---|
| SETS | Definitie van de vier onderdelen: velden, verplichte velden en herkende kolomnamen |
| parseNum, parseDate | Bedragen en datums uit Excel-cellen lezen |
| offerteStatus, factuurBetaald | Statussen herkennen (zie 5.2) |
| compute | Alle rekenregels per kostenpost en de totalen |
| signalsOf | Aandachtspunten |
| render… | Kerncijfers, budgetbalk, tabellen en grafiek tekenen |
| guessSet, autoMap, detectHeaderRow, addMapCard, mapRows | Importeren: soort bestand, kopregel en kolommen herkennen, koppelscherm, regels omzetten |
| saveSet, clearSet, assignPost | Opslaan in de database, wissen, kostenpost toewijzen |
| connect | Verbinding met database, gebruiker en downloads; live bijwerken bij wijzigingen van anderen |

### 6.3 Database

| Document | Inhoud |
|---|---|
| imports/&lt;onderdeel&gt; | Per onderdeel (offertes, facturen, raming, budget): bestandsnaam, tabblad, tijdstip, wie, aantal regels, aantal blokken, statuskeuze, voorbeeld ja/nee |
| chunks/&lt;onderdeel&gt;-&lt;n&gt; | De regels zelf, in blokken van maximaal 400 |
| toewijzing/offertes, toewijzing/facturen | Gekozen kostenposten per offerte- of factuurnummer |
| bewaking/instellingen | Projectnaam, totaalbudget, signaalpercentage |

Rechten: iedereen met wie het dashboard gedeeld is kan meelezen; wie het mag gebruiken of bewerken kan ook importeren en posten toewijzen. Wie alleen mag lezen, kan niets importeren of wijzigen. Het dashboard is nu privé.

### 6.4 Wijzigen en opnieuw publiceren

- Wijzig index.html en publiceer opnieuw naar dezelfde link. De database blijft daarbij behouden.
- Vanuit een nieuwe Claude-sessie: geef de link van het dashboard. Claude leest de gepubliceerde pagina eerst en werkt dezelfde link bij. Vraag Claude daarna de map in de repository gelijk te trekken.
- Vergeet bij een nieuwe kopie de mogelijkheden niet: db, user (scope profile) en downloads.

## 7. Stand, beperkingen en open punten

### 7.1 Beperkingen

- De import is nog niet getest met de echte BUKO-overzichten. Afwijkende kolomnamen zijn met de hand te koppelen.
- Bedragen gelden als exclusief btw.
- De prognose is eenvoudig: het hoogste van raming, opdracht en gefactureerd. Meer- en minderwerk, stelposten en onvoorzien worden niet apart behandeld.
- Een import vervangt het vorige bestand; er is geen historie of vergelijking tussen standen.
- Kostenposten moeten in alle bestanden dezelfde naam hebben; er is geen vertaaltabel voor afwijkende namen.
- Toewijzingen bij regels zonder offerte- of factuurnummer hangen aan de volgorde en kunnen verspringen na een nieuwe import.
- Eén project per dashboard. Voor een tweede project maak je een kopie.

### 7.2 Open punten

| Nr | Vraag | Voorstel |
|---|---|---|
| OP-01 | Hoe zien de echte BUKO-overzichten eruit (kolommen, tabbladen, statussen)? | Eerste import samen doornemen en zo nodig de herkenning uitbreiden |
| OP-02 | Zijn de kostenposten in budget, raming, offertes en facturen gelijk benoemd? | Eén lijst kostenposten vastleggen; anders een vertaaltabel toevoegen |
| OP-03 | Is de prognoseregel goed genoeg? | Eventueel uitbreiden met meer-/minderwerk, onvoorzien en verwachte nog te ontvangen offertes |
| OP-04 | Moet de historie van standen bewaard worden (maandrapportage)? | Momentopname per import bewaren en verschil tonen |
| OP-05 | Wie krijgt toegang en met welke rechten? | Team als gebruiker; opdrachtgever alleen lezen |
| OP-06 | Moeten de bestanden automatisch uit SharePoint/OneDrive komen? | Mogelijk via de Microsoft 365-koppeling van claude.ai; die is nu niet geautoriseerd |
| OP-07 | Meer projecten of leveranciers dan BUKO? | Kopie per project, of uitbreiden met een projectkeuze |

## 8. Volgende stappen

1. De echte bestanden importeren: offerteoverzicht, facturenoverzicht, kostenraming en budget. Elk bestand vervangt het voorbeeld van dat onderdeel; kies daarna eventueel Voorbeeld wissen.
2. Per import de kolomkoppeling, het aantal regels en het totaal vergelijken met Excel.
3. Projectnaam en signaalpercentage invullen; totaalbudget alleen als er geen budget per post is.
4. Kostenposten toewijzen bij offertes en facturen zonder post.
5. De aandachtspunten nalopen en de eerste export naar Excel controleren.
6. Het dashboard delen met het team via het Share-menu.
7. De lege testpagina verwijderen.
8. De open punten uit 7.2 beslissen en de gewenste uitbreidingen laten bouwen.

## 9. Verder in een nieuw project

### 9.1 Wat je meeneemt

Neem alleen de map tools/kostenbewaking-buko/ mee. Daarin staan de pagina, de README en dit dossier. De rest van de repository Projectcontrol is niet nodig.

```
git clone https://github.com/b2lbau/projectcontrol.git
cd projectcontrol && git checkout claude/eloquent-heisenberg-xiilep
mkdir -p ../kostenbewaking-buko && cp -r tools/kostenbewaking-buko/. ../kostenbewaking-buko/
cd ../kostenbewaking-buko && git init && git add . && git commit -m "Kostenbewaking BUKO" && git branch -M main
git remote add origin https://github.com/<organisatie>/<nieuwe-repo>.git
git push -u origin main
```

### 9.2 De gegevens

| Keuze | Gevolg |
|---|---|
| Bestaande link blijven gebruiken (aanbevolen) | Gegevens en link blijven zoals ze zijn. Vanuit het nieuwe project wijzig je dezelfde link |
| Nieuwe kopie publiceren | Nieuwe link met lege database: de bestanden opnieuw importeren en het nieuwe dashboard opnieuw delen |

### 9.3 Startinstructie voor Claude

Koppel de nieuwe repository aan de sessie of het Claude-project, en plak deze tekst als eerste bericht:

```
Dit is het vervolg van de kostenbewaking van de verkeersmaatregelen van BUKO.
Lees eerst overdracht/OVERDRACHT.md en README.md in deze repository.
Het dashboard staat live op https://claude.ai/artifact/3KdYuHxHvqrvh73cJ3Bjhk;
de broncode is index.html. Lees bij wijzigingen eerst de gepubliceerde versie en
werk dezelfde link bij (mogelijkheden: db, user met scope profile, downloads).
Werk in het Nederlands. Maak tekstdocumenten altijd als .docx en .pdf.
Taak: <beschrijf hier wat je wilt doen>
```

## Bijlage: herkende kolomnamen

De import herkent een kolom als de kop gelijk is aan, of het woord bevat van, een van deze namen (hoofdletters en leestekens tellen niet mee). Ontbreekt een naam, dan koppel je de kolom met de hand of laat je de lijst in SETS uitbreiden.

| Onderdeel en veld | Herkende namen |
|---|---|
| Offertes: offertenummer | offertenummer, offertenr, offerte nr, nummer, nr, referentie, kenmerk, offerte |
| Offertes: datum | offertedatum, datum, date, datum offerte |
| Offertes: kostenpost | kostenpost, post, budgetpost, onderdeel, categorie, kostensoort, fase |
| Offertes: bedrag | bedrag excl btw, excl btw, excl, offertebedrag, bedrag, totaal, prijs, waarde, netto |
| Offertes: status | status, akkoord, opdracht, goedgekeurd, gegund |
| Facturen: factuurnummer | factuurnummer, factuurnr, factuur nr, factuur, nummer, nr |
| Facturen: offertenummer | offertenummer, offertenr, offerte nr, offerte, uw referentie, referentie, kenmerk, opdrachtnummer, bestelnummer, inkoopordernummer |
| Facturen: bedrag | bedrag excl btw, excl btw, excl, factuurbedrag, bedrag, netto, totaal |
| Facturen: betaalstatus | status, betaald, betaalstatus, voldaan |
| Raming: kostenpost | kostenpost, post, hoofdstuk, onderdeel, categorie, groep, budgetpost |
| Raming: hoeveelheid / eenheid / prijs | hoeveelheid, aantal, hvh, qty / eenheid, eh / eenheidsprijs, prijs per eenheid, prijs, tarief |
| Raming: bedrag | totaal, bedrag, totaalprijs, kosten, raming, totaal excl btw |
| Budget: kostenpost / budget | kostenpost, post, budgetpost, onderdeel, omschrijving, categorie, code / budget, budgetbedrag, bedrag, totaal, waarde |
