1. [Aufsetzen der Projektumgebung](https://github.com/KASTEL-MobilityLab/TES-SS22-VisualizingConfidentialityInMobilitySystems/wiki/Developer-Guidelines-Projektumgebung)
2. [Definition of Done](#definition-of-done)
3. [Verwendete Werkzeuge und Bibliotheken](#verwendete-werkzeuge)
4. [Code Konventionen](#code-konventionen)
5. [Struktur des Repos](#struktur-des-repositories)
6. [NPM Scripts](#npm-scripts)
7. [Github Workflows](#github-workflows)

## Allgemeines

## Definition of Done

1. Die angegebenen Anforderungen an die Funktionalität sind erreicht.
2. Der Code ist ausreichend dokumentiert.
3. Clean Code Kriterien sind eingehalten.
4. Falls eine kritische Funktion für die Anwendung implementiert wird, muss diese ebenfalls ausreichend durch Unit Tests abgedeckt sein.

## Verwendete Werkzeuge und Bibliotheken

Die wichtigsten verwendeten _Werkzeuge_ sind:

- [Volar](https://marketplace.visualstudio.com/items?itemName=johnsoncodehk.volar)
- [Husky](<[https](https://typicode.github.io/husky/#/)>) ist zuständig für das Ausführen der [Pre-Commit Hooks](#pre-commit-hooks) und ist daher unerlässlich für die lokale Entwicklung. Es wird automatisch initialisiert, wenn die Projektumgebung aufgesetzt wird.
- [ESLint](https://eslint.org/) wird für das Linten vom Code verwendet.
- [Prettier](https://prettier.io/) wird für die automatische Formatierung des Codes verwendet.
- [commit-lint](https://commitlint.js.org/#/) wird für die automatische Überprüfung der Commit Messages verwendet.

Die wichtigsten verwendeten _Bibliotheken_ sind:

- [Vue 3](https://v3.vuejs.org/) ist das Framework, welches für die Entwicklung der Anwendung verwendet wird.
- [Leaflet](https://leafletjs.com/) ist für die Kartenfunktionalität zuständig und stellt viel Funktionalität für die Interaktion mit Markern bereit.
- [Mapbox](https://www.mapbox.com/) stellt die Directions und Geocoding API bereit. Die [Directions API](https://docs.mapbox.com/api/navigation/directions/) wird dazu verwendet, indiviuelle Routen (z.B. eines E-Scooters) zur Laufzeit anzufragen und zu cachen. Die [Geocoding API](https://docs.mapbox.com/api/search/geocoding/) wird benutzt, um den Start- und Zielort von Trips von LatLngs in eine Straße umzuwandeln (_Reverse Geocoding_).
-
