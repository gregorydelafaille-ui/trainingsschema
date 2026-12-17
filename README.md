# Mijn trainingsschema

Een fitnessapp voor de gsm met een beginnersschema voor **buik, benen en billen**
in de sportschool. Het schema stuurt zichzelf na elke training bij op basis van
wat je echt gehaald hebt.

- 2, 3 of 4 trainingen per week (A, B, C, D), elk met de nadruk op billen en
  benen, afgewisseld met buik en een beetje bovenlichaam.
- Alleen toestellen, kabels, dumbbells en oefeningen die geschikt zijn voor beginners,
  met stap-voor-stap uitleg. Toestel bezet? Kies een andere oefening voor dezelfde spieren.
- Bij elke oefening een foto van het toestel. Neem die zelf in je club via
  *Foto nemen*; de foto blijft op je gsm.
- Vooruitgang: "sterker sinds je begon" per oefening, records, mijlpalen,
  grafieken en lichaamsmetingen (taille, heupen, bovenbeen, gewicht).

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
| `img/<oefening>.jpg` | Standaardfoto per oefening; voeg je er een toe, zet hem dan ook met maker en licentie in `IMGS` in `index.html` |

Pas je `index.html` aan? Verhoog dan ook `C='schema-v1'` in `sw.js`
(bv. naar `schema-v3`), zodat je gsm de nieuwe versie ophaalt.

## Hoe het schema zich aanpast

- Haal je bij alle sets de bovenkant van je bereik en was het niet zwaar? Dan gaat het gewicht omhoog.
- Haal je binnen het bereik? Zelfde gewicht, één herhaling meer als doel.
- Twee keer de onderkant niet gehaald, of duidelijk te zwaar: 10 % lichter.
- Drie trainingen geen vooruitgang op een oefening: 10 % terug en opnieuw opbouwen.
- Vaak slecht gevoel na trainingen: een set minder per oefening. Drie keer op rij: rustige week.
- Goed gevoel en vooruitgang: een set extra op de basisoefeningen.
- Elke 5 weken een rustige week. Meer dan 2 weken niet getraind: 10 % lichter herstarten.
- Bij afvallen: cardio na de oefeningen, die geleidelijk langer wordt.

Dit is algemene trainingsinformatie, geen medisch advies.

## Foto's

Standaardfoto's komen van Wikimedia Commons, met vrije licentie, verkleind:

- `img/legpress.jpg`: [Nenad Stojkovic](https://commons.wikimedia.org/wiki/File:Girl_playing_weights_with_legs_on_the_exercise_machine.jpg), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0)
- `img/chestpress.jpg`: [Tyler Read](https://commons.wikimedia.org/wiki/File:Girl_doing_chest_press_machine_exercise.jpg), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0)
- `img/latpull.jpg`: [Meidosensei](https://commons.wikimedia.org/wiki/File:Weight_training_in_School.png), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)

Voor de andere oefeningen vond Commons geen bruikbare foto. Daar neem je in de
app zelf een foto van het toestel in je club.
