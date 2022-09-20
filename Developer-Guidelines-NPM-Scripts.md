# NPM Scripts

Die folgenden NPM Scripts sind verfügbar:
Installiere die Dependencies vorab mittels `npm install` bzw. `npm i`.

## Compile and Hot-Reload for Development

Dieser Modus aktualisiert Änderungen automatisch, sodass dieser Befehl nicht nach jeder Änderung neu ausgeführt werden muss.

```shell
npm run dev
```

## Building for Production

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

## Code Quality

### Lint

```shell
npm run check-lint
npm run lint
```

Letztes behebt die (behebaren) Fehler direkt in der Datei.

### Format

```shell
npm run check-format
npm run format
```

### Typecheck

```shell
npm run typecheck
```

## Testing

```shell
npm run test:unit
# or
npm run coverage
```
