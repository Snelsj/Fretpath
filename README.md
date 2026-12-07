# Fretpath 2.0 — Guitar freedom

Een Nederlandstalige, lokale PWA zonder account, API of betaalde dependencies. 35 lessen en 9 moduletoetsen, elk circa 15 minuten. Bij 1–2 sessies per week duurt het volledige traject 22–44 weken. Herhaal op overige dagen 5 minuten. Praktische beheersing is zelfbeoordeling, geen automatische gitaarherkenning.

## Gratis hosting
1. Maak een gratis GitHub-account en een nieuwe **public** repository, bijvoorbeeld `fretpath`.
2. Pak de ZIP uit en upload alle bestanden uit de map `fretpath` naar de hoofdmap van die repository (Add file > Upload files > Commit changes).
3. Open Settings > Pages, kies Deploy from a branch, branch `main`, map `/ (root)`, Save.
4. Open de URL die GitHub Pages na publicatie toont. De app heeft HTTPS nodig voor service workers. Geen build nodig. Een alternatief is een gratis statische host zoals Cloudflare Pages.
5. Bij updates: verhoog de cacheversie in `sw.js` (bijvoorbeeld fretpath-v2) en upload de gewijzigde bestanden.

## iPhone
Open de gepubliceerde HTTPS-URL in Safari, tik op Delen, kies Zet op beginscherm (eventueel onder Meer), en bevestig. Open Fretpath een eerste keer online. Daarna zijn de interne lessen, audio en oefeningen offline beschikbaar zodra de service worker de bestanden heeft opgeslagen. YouTube vereist internet. Voortgang kan per browser/installatie verschillen. Exporteer een backup voordat je van browser of toestel wisselt. Browseropslag is niet gegarandeerd permanent; verwijderen van websitegegevens of het toestel kan gegevens wissen.

## Lokaal draaien
`python -m http.server 8765` in de projectmap; open http://localhost:8765. Open niet rechtstreeks index.html met file://, want JSON-fetch en service workers vereisen een webserver.

## Leerlogica
Een nieuwe les vereist alle eerdere lessen. Behaal alle toetsvragen correct en bevestig de echte gitaaroefening én zelfstandige uitvoering. Dit is strenger dan een 80%-norm omdat korte toetsen weinig vragen hebben. Een fout plant onmiddellijke herhaling; opeenvolgende goede antwoorden plannen 1, 3, 7, 14 en 30 dagen. Na drie opeenvolgende correcte antwoorden en vóór de volgende vervaldatum telt een vraag als beheerst. Modulebeheersing is een aggregatie van vragen, geen objectieve beoordeling van gitaarspel. Lesafronding blijft staan ook als herhaling later nodig is. XP beloont de eerste drie correcte herhalingen en eenmalige afronding; het is geen anti-cheat systeem. Dagelijkse streaks zijn optioneel, geen verplichting om elke dag nieuwe lesstof te doen. Leertijd is verstreken sessietijd bij afronding, geen meting van actieve speeltijd. BPM-record is handmatig.

## Nieuwe cursussen
Gebruik `course.json` als voorbeeld en importeer een JSON in Profiel. Kies een nieuwe unieke cursus-id. Per cursus moeten module-, les- en vraag-ID's uniek zijn. Verplichte velden: cursus `id,title,modules`; module `id,title,lessons`; les `id,title,goal,theory,practice,questions`. Optioneel: `visual` (C, D, E, F, G, A, B, Am, Cmaj voor halskaart), `exam` (boolean), `video` met `title,url` (YouTube). Vragen: `id,type,prompt,answer,feedback`; type `choice` met `options`, `text`, `flash`, `order` met `options` (antwoord kommagescheiden), `fret` met `string` (0=lage E, 5=hoge e) en fret 0–12 als string. Antwoorden zijn hoofdletter- en spatieongevoelig. Andere cursusinhoud kan de generieke tekst- en quizcomponenten gebruiken; instrumenttools blijven beschikbaar. Import valideert de basisstructuur, niet de inhoudelijke juistheid. Exporteer via Profiel een back-up inclusief geïmporteerde cursussen. Herstel vervangt bestaande data.

## Bronnen
Eigen lessen geïnspireerd op Paul Davids, The Evolving Enthusiast Custom Practice Plan (21 pagina’s), met extra CAGED- en snelheidstraining. Geen kopie van het document. Nieuwe cursus-ID guitar-v2: eerdere antwoorden blijven in lokale opslag maar tellen niet mee voor deze cursus. Exporteer eerst een back-up. Vier relevante, gevonden YouTube-video's zijn opgenomen, met timestamps waar beschikbaar: JustinGuitar (S0FJI6O62PQ), Paul Davids CAGED (_iZ4yITYp6M), Paul Davids improvisatie (XL9TYmwkHWs), Guitar Speed Trainer (I4gKFyN2eSs). Video's zijn facultatief en kunnen langer zijn dan de les. De video's zijn niet gedownload of integraal bekeken.

## Tests en beperkingen
- Uitgevoerd: `node test.mjs` (10 assertions: cursusvalidatie, 44 lessen, vergrendeling, antwoordcontrole, herhaalplanning, statistieken), `node --check app.js`, `node --check engine.js`, `node --check sw.js`.
- Browser-end-to-end script `browser_test.py` meegeleverd. In versie 1 werden beide localhost-navigaties in de uitvoeromgeving door Chromium geblokkeerd (ERR_BLOCKED_BY_ADMINISTRATOR). De interactieve flows, service-worker offline reload, backup-download, import en visuele rendering zijn dus nog niet end-to-end bevestigd.
- Niet getest: echte iPhone/Safari-installatie, audio op iOS, productiehosting. Geen live deployment uitgevoerd.
- Geen automatische pitchdetectie of techniekbeoordeling; geen cross-device synchronisatie. Matching en drag-and-drop zijn niet geïmplementeerd; volgorde wordt met tekstinvoer geoefend. De lessen gebruiken korte toetsen; dit bewijst geen volledige beheersing. Herhalingen zijn per vraag, geen psychometrisch adaptief model.

## Bestanden
`index.html` shell, `style.css` responsive UI, `app.js` schermen en interactie, `engine.js` leerlogica, `course.json` lesmateriaal, `manifest.webmanifest` en `sw.js` PWA, PNG-iconen, `test.mjs` unit tests en `browser_test.py` optionele Playwright test. Voor de browsertest: installeer Python Playwright, zorg voor Chromium, start de lokale webserver en voer `python browser_test.py` uit (pas indien nodig het Chromium-pad en screenshotpad aan).
