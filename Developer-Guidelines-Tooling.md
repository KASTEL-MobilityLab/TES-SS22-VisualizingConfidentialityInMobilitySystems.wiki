# Verwendete Werkzeuge und Bibliotheken

Die wichtigsten verwendeten **Werkzeuge** sind:

- [Volar](https://marketplace.visualstudio.com/items?itemName=johnsoncodehk.volar) ist ein essentielles VSCode Plugin für die Vue-Entwicklung mit Typescript.
- [Husky](https://typicode.github.io/husky/#/) ist zuständig für das Ausführen der [Pre-Commit Hooks](De#pre-commit-hooks) und ist daher unerlässlich für die lokale Entwicklung. Es wird automatisch initialisiert, wenn die Projektumgebung aufgesetzt wird.
- [ESLint](https://eslint.org/) wird für das Linten vom Code verwendet.
- [Prettier](https://prettier.io/) wird für die automatische Formatierung des Codes verwendet.
- [commit-lint](https://commitlint.js.org/#/) wird für die automatische Überprüfung der Commit Messages verwendet.

Die wichtigsten verwendeten **Bibliotheken** sind:

- [Vue 3](https://v3.vuejs.org/) ist das Framework, welches für die Entwicklung der Anwendung verwendet wird.
- [Leaflet](https://leafletjs.com/) ist für die Kartenfunktionalität zuständig und stellt viel Funktionalität für die Interaktion mit Markern bereit.
- [Mapbox](https://www.mapbox.com/) stellt die Directions und Geocoding API bereit. Die [Directions API](https://docs.mapbox.com/api/navigation/directions/) wird dazu verwendet, indiviuelle Routen (z.B. eines E-Scooters) zur Laufzeit anzufragen und zu cachen. Die [Geocoding API](https://docs.mapbox.com/api/search/geocoding/) wird benutzt, um den Start- und Zielort von Trips von LatLngs in eine Straße umzuwandeln (_Reverse Geocoding_).
- [Bootstrap 5](https://getbootstrap.com/) wird für die erleichterte Gestaltung der Anwendung verwendet.
