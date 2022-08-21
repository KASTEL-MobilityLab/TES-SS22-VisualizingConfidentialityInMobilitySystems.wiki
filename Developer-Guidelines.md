## Empfohlene Projektumgebung

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=johnsoncodehk.volar) + [TypeScript Vue Plugin (Volar)](https://marketplace.visualstudio.com/items?itemName=johnsoncodehk.vscode-typescript-vue-plugin).

Empfohlene VSCode Plugins sollten automatisch installiert werden, da diese in `.vscode/settings.json` geteilt werden.

### Setzen des Mapbox API Keys

**Wichtig**: Führe folgende Schritte durch:

1. Erstelle einen neuen [Mapbox Token](https://docs.mapbox.com/help/getting-started/access-tokens/) für dieses Projekt. Es ist besser nicht den Default Token deines Accounts zu benutzen.
2. Im Project **Root** (d.h. auf oberster Ebene, wo auch die ganzen anderen Konfigurationsdateien liegen), erstelle eine neue Datei `.env.local`
3. Platziere `VITE_MAPBOX_API_KEY=YOUR_API_KEY` in dieser Datei, wobei `YOUR_API_KEY` dein in Schritt 1 erstellter Mapbox API Key ist.

`.env.local` wird von Git ignoriert, sodass dein API Key nicht öffentlich auf das GitHub Repository hochgeladen wird.

## NPM Scripts

Die folgenden NPM Scripts sind verfügbar:
Installiere die Dependencies vorab mittels `npm install` bzw. `npm i`.

### Compile and Hot-Reload for Development

Dieser Modus aktualisiert Änderungen automatisch, sodass dieser Befehl nicht nach jeder Änderung neu ausgeführt werden muss.

```shell
npm run dev
```

### Building for Production

```shell
npm run build
```

Man kann den Produktions-Build per

```shell
npm run preview
```

lokal testen.

Hinweis: Im Gegensatz zu `npm run dev` muss nach jeder Änderung wieder

```shell
npm run build && npm run preview
```

ausgeführt werden, um diese im Browser zu sehen.

### Code Quality

#### Lint

```shell
npm run check-lint
npm run lint
```

Letztes behebt die (behebaren) Fehler direkt in der Datei.

#### Format

```shell
npm run check-format
npm run format
```

#### Typecheck

```shell
npm run typecheck
```

### Testing

```shell
npm run test:unit
# or
npm run coverage
```

### Pre-Commit Hooks

Die Pre-Commit Hooks werden direkt mit `npm i` installiert. Manuell können diese mittels `npm run prepare` aktualisiert werden.

Die Pre-Commits Hooks sind:

- `lint` (staged-only)
- `format` (staged-only)
- `typecheck` (auf allen Files)
  [commit-lint](https://commitlint.js.org/#/): Überprüft die Commit-Messages auf die [commit Konventionen](https://www.conventionalcommits.org/en/v1.0.0/#summary).

## Github Workflows

### Push eines Commits auf den Main Branch

Es werden alle Workflows gestartet, wenn ein Push auf den Main Branch erfolgt.

- Linting und Check auf Formatierung
- Build und Tests durchführen
- Deployment auf Github Pages

### Push eines Commits auf einen Feature-Branch

Wenn der Push nicht auf den Main Branch erfolgt, sondern ein auf Feature-Branch, werden nicht immer alle Workflows gestartet.

1. Hat der Branch keine offene Pull-Request, wird nur der Code nur gelintet und auf Formatierung überprüft.

2. Wenn der Branch bereits eine Pull Request geöffnet hat, dann wird zusätzlich bei jedem Push der Build und die Tests durchgeführt.
