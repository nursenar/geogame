# 🌍 Geo-Animal — Wildlife Geography Challenge

**GMT 458 – Web GIS | Assignment 2: GeoGame**

[Play the game](https://nursenar.github.io/geogame/) · [GitHub repository](https://github.com/nursenar/geogame)

## 1. Game description and objectives
Geo-Animal is an interactive browser-based educational game in which players match animals to representative natural habitats on a world map. Its objective is to develop geographical knowledge and spatial awareness through interactive mapping, timed challenges and feedback. Players select geographic polygons directly on the map or use the corresponding answer buttons.

## 2. Functional requirements
- Display an interactive world map and selectable habitat polygons with hover highlighting.
- Provide a welcome screen, instructions dialog, player name field and game mode selection.
- Present animal names, emojis and educational facts from a pool of 60 animals.
- Manage time, lives, scores, hints, difficulty and answer feedback dynamically.
- Show approximate geographical distance after incorrect answers.
- Store local high scores and display performance charts.
- Support responsive browser layouts and an embedded SVG map fallback.

## 3. Frontend layout and design sketches
The following schematic wireframes document the current design. The interface uses a nature-inspired green theme and English labels.

### Welcome screen
```text
+-----------------------------------------------------------+
| GEO-ANIMAL                              GMT458 · WEB GIS  |
| Welcome to Geo-Animal!                                    |
| Explorer name: [ Guest              ]   +---------------+ |
| Choose mode:                            |   World map   | |
| [Classic] [Survival] [Practice]          | Animal emojis | |
| [Play game] [How to play] [Leaderboard]  +---------------+ |
| 60 animals · 3 difficulty levels · 3 game modes           |
+-----------------------------------------------------------+
```
An instructions dialog opens automatically on page load and explains the rules before play.

### Gameplay screen
```text
+-----------------------------------------------------------+
| Geo-Animal     Player     Start / Restart / Finish / Menu |
| Time       Score       Lives       Streak       Level     |
+-------------------------------------+---------------------+
| Interactive world map               | Question / Animal   |
| Selectable habitat polygons         | Emoji and name      |
| Hover / zoom / pan / world view     | Region buttons      |
| Wrong guess ---- target boundary    | Hint / Animal fact  |
+-------------------------------------+---------------------+
| Feedback · Recent answers · Local leaderboard             |
| Performance: accuracy / difficulty / score trend          |
+-----------------------------------------------------------+
```

## 4. Game progression and rules
| Mode | Time limit | Lives | Progression | Ranked scores |
|---|---|---|---|---|
| Classic | 60 seconds | 3 | Every 20 seconds | Yes |
| Survival | None | 3 | Every 5 answers | Yes |
| Practice | None | Unlimited | Every 5 answers | No |

The question pool contains 60 animals, with 20 per difficulty level. There is no fixed number of questions per session. Easy questions use broad continental regions, Medium questions use regional habitats, and Hard questions use smaller geographical areas. The game uses 22 representative habitat zones. Questions are randomly selected within the current level without repetition until its pool is exhausted. Difficulty changes take effect on the next question. Classic ends when time or lives run out; Survival ends when lives run out; Practice can be ended manually.

### Scoring and hints
| Action | Effect |
|---|---|
| Correct answer | +100 points |
| Correct answer within 3 seconds | +50 additional points |
| Every third consecutive correct answer | +100 additional points |
| Incorrect answer | −30 points, reset streak, lose one life except in Practice |
| Hint | −25 points; fades approximately half of the incorrect regions |

Two hints are available per session, at most one per question. Scores cannot fall below zero. Correct-answer feedback lasts approximately 1.1 seconds and incorrect-answer feedback approximately 3.5 seconds; the Classic timer continues during feedback.

### High scores and temporal component
Classic and Survival have separate top-ten local leaderboards, stored using `localStorage` under `geoAnimalBoard2`. Automatically completed ranked sessions are recorded; manually finished sessions and Practice sessions are not ranked. The default player name is Guest. Scores are browser-specific, not shared across devices.

Classic uses a 60-second deadline and a timer updated every 100 milliseconds. Survival and Practice display elapsed time. Response time also affects the fast-answer bonus.

## 5. Technologies and open data
- HTML5: page structure, buttons, dialogs and canvas elements.
- CSS: responsive layout, theme and hover styles.
- JavaScript: game logic, spatial calculations, events and DOM updates.
- [Leaflet 1.9.4](https://leafletjs.com/): interactive map, GeoJSON, polygons, tooltips and distance overlays; geographic CRS EPSG:4326.
- [Chart.js 4.4.8](https://www.chartjs.org/): correct/wrong doughnut chart, difficulty-level bar chart and score trend line chart.
- [Natural Earth](https://www.naturalearthdata.com/): public-domain world geography embedded as GeoJSON, credited in the application.
- SVG: embedded map fallback when Leaflet is unavailable.
- Git and GitHub Pages: version control and static web hosting.

The animal records and habitat polygons are manually curated educational representations, not scientifically validated species distribution maps. The exact Natural Earth release is not recorded in the source. Leaflet and Chart.js are loaded from CDNs; charts require the library to load successfully.

## 6. Implementation
### Event handlers
1. **Start / play click:** `playWelcome.onclick` reads the selected mode and player name, switches screens, refreshes the map size and calls `game.start()`.
2. **Map polygon click:** `el.on('click', e => answer(id, [e.latlng.lng, e.latlng.lat]))` submits the selected region ID and actual geographic click coordinates. Answer buttons submit the region ID instead.
3. **Mouseover and mouseout:** `el.on('mouseover', enter)` and `el.on('mouseout', leave)` increase polygon opacity and border width, highlight the associated button, and restore its original style on exit.
4. **Hint click:** `$('hint').onclick = game.hint` checks remaining hints, deducts points and fades incorrect regions.

### Closures
`createGame()` defines private session variables such as `running`, `score`, `lives`, `current`, `timer` and `used`. It returns functions including `start`, `hint`, `answer`, `finish` and `leave`. These functions retain access to the same lexical state after `createGame()` returns. This keeps session state encapsulated and allows event handlers and timer callbacks to update it consistently. In `renderZones()`, the `enter` and `leave` callbacks also retain each region's button and styling state.

### DOM interaction
The helper `$` uses `document.getElementById()` to access elements. `textContent` updates the timer, score, lives, animal name and feedback. `document.createElement()` creates answer buttons and leaderboard entries; `replaceChildren()` clears previous content. `classList` controls hover highlighting, `disabled` prevents repeated answers, and `hidden` switches between the menu and gameplay. SVG elements are created with `createElementNS()` for the fallback map.

### Spatial distance analysis
For an incorrect answer, the selected map coordinate is compared with sampled points along the correct habitat polygon boundary. Button selections use the mean coordinates of the first ring's vertices as a representative point. The `nearestHabitat()` function samples boundary segments at intervals of approximately 0.15 degrees and selects the point with the smallest Haversine distance.

The Haversine formula uses a mean Earth radius of 6371 km to calculate spherical distance from longitude and latitude. The result is rounded to kilometres. The incorrect region is highlighted red, the correct region green, and a dashed line connects the selected point to the estimated nearest boundary point. The displayed distance is approximate; the line is a visual connector, not a computed geodesic route.

## 7. Development stages
1. Defined the educational animal-habitat matching concept and initial gameplay rules.
2. Built the HTML/CSS/JavaScript prototype with an interactive world map, animal questions, scoring and timer.
3. Expanded the question pool to 30 animals and introduced hints, difficulty progression, local scores and charts.
4. Added the welcome screen, player name, instructions dialog and navigation.
5. Replaced rectangular selection areas with manually shaped geographic polygons and hover feedback.
6. Added Classic, Survival and Practice modes with separate rules and ranked score handling.
7. Implemented Haversine-based distance feedback for incorrect selections.
8. Expanded the pool to 60 animals, with 20 questions per difficulty level.
9. Updated `index.html` in the existing repository and deployed the new version through GitHub Pages. The public URL remained unchanged. A browser cache refresh was needed to view the updated version.
10. Prepared the README to document the design, implementation and limitations.

## 8. AI-assisted learning
ChatGPT was used during iterative design and implementation to explore game mechanics, generate and revise HTML/CSS/JavaScript, understand event handlers and closures, implement geographic polygons and Haversine distance calculations, and troubleshoot GitHub Pages deployment and browser caching. The project illustrates how these techniques can be combined into a browser-based Web GIS game.

**AI interaction URL:** [INSERT YOUR CHATGPT SHARED CONVERSATION URL HERE]

## 9. Version control and deployment
The project is hosted in the `nursenar/geogame` repository on the `main` branch. GitHub Pages publishes the root directory. The repository history includes the initial README, initial game upload and a subsequent game update. Several intermediate development iterations were performed locally rather than committed individually. The public game can be opened without installation; an internet connection is recommended for CDN libraries.

## 10. Testing and limitations
The updated GitHub Pages deployment and opening the new version were confirmed during development. Full gameplay regression testing across browsers and devices has not been documented. Habitat boundaries are approximate, animal facts are not individually source-verified, and leaderboards are local. Future improvements could include validated species range data and shared online leaderboards.
