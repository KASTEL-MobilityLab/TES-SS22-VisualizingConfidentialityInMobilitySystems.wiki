# Aufsetzen der Projektumgebung

Hier wird beschrieben wie eine Projektumgebung aufgesetzt werden kann. Das Setzen des Mapbox API-Tokens ist erforderlich für das Starten der Anwendung, da ansonsten die Karte nicht angezeigt und die Mapbox APIs nicht gefetched werden können.

## Empfohlene Projektumgebung

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=johnsoncodehk.volar) + [TypeScript Vue Plugin (Volar)](https://marketplace.visualstudio.com/items?itemName=johnsoncodehk.vscode-typescript-vue-plugin).

Empfohlene VSCode Plugins sollten automatisch installiert werden, da diese in `.vscode/settings.json` geteilt werden.

## Setzen des Mapbox API Keys

**Wichtig**: Führe folgende Schritte durch:

1. Erstelle einen neuen [Mapbox Token](https://docs.mapbox.com/help/getting-started/access-tokens/) für dieses Projekt. Dabei fallen **keine** Kosten an, da das kostenlose Kontingent von Mapbox sehr großzügig ist. Es ist besser nicht den Default Token deines Accounts zu benutzen, um den Überblick zu behalten.
2. Im Project **Root** (d.h. auf oberster Ebene, wo auch die ganzen anderen Konfigurationsdateien liegen), erstelle eine neue Datei `.env.local`
3. Platziere `VITE_MAPBOX_API_KEY=YOUR_API_KEY` in dieser Datei, wobei `YOUR_API_KEY` dein in Schritt 1 erstellter Mapbox API Key ist.

`.env.local` wird von Git ignoriert, sodass dein API Key nicht öffentlich auf das GitHub Repository hochgeladen wird.

## Debugging
