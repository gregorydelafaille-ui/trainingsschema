# Mijn trainingsschema

Een fitnessapp voor de gsm die een krachttrainingsschema voor de sportschool
opstelt en het na elke training bijstuurt op basis van wat je echt gehaald hebt.

Alles zit in `index.html`. Er is geen server en geen account: je trainingen
worden alleen in de browser van je gsm bewaard (localStorage).

## Op je gsm zetten

1. Open de GitHub Pages-link van deze repo op je gsm.
2. **iPhone (Safari):** deelknop → *Zet op beginscherm*.
   **Android (Chrome):** menu ⋮ → *App installeren* of *Toevoegen aan startscherm*.
3. Open de app voortaan via het icoon. Na het eerste bezoek werkt hij ook zonder internet.

Maak af en toe een back-up via **Profiel → Back-up kopiëren**. Wis je de
browsergegevens of verander je van gsm, dan zet je hem terug via
**Back-up terugzetten**.

## Bestanden

| Bestand | Waarvoor |
| --- | --- |
| `index.html` | De volledige app: schema, logica, opslag en schermen |
| `manifest.webmanifest` | Naam en icoon voor op het beginscherm |
| `sw.js` | Bewaart de app zodat hij offline werkt |
| `icon-192.png`, `icon-512.png` | App-icoon |

Pas je `index.html` aan? Verhoog dan ook `C='schema-v1'` in `sw.js`
(bv. naar `schema-v2`), zodat je gsm de nieuwe versie ophaalt.

## Hoe het schema zich aanpast

- Haal je bij alle sets de bovenkant van je bereik en was het niet zwaar? Dan gaat het gewicht omhoog.
- Haal je binnen het bereik? Zelfde gewicht, één herhaling meer als doel.
- Twee keer de onderkant niet gehaald, of duidelijk te zwaar: 10 % lichter.
- Drie trainingen geen vooruitgang op een oefening: 10 % terug en opnieuw opbouwen.
- Vaak slecht gevoel na trainingen: een set minder per oefening. Drie keer op rij: herstelweek.
- Goed gevoel en vooruitgang: een set extra op de basisoefeningen.
- Elke 5 weken een herstelweek. Meer dan 2 weken niet getraind: 10 % lichter herstarten.
- Bij vetverlies en conditie: cardio na de krachttraining, die geleidelijk langer wordt.

Dit is algemene trainingsinformatie, geen medisch advies.
