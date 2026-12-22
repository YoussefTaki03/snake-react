# Snake (React + TypeScript)

Gioco Snake nel browser, con pagina di login e classifica dei punteggi.
Frontend in React 18 e TypeScript, avviato con Create React App.

## Cosa fa

- Pagina di login (`src/Pages/Login.tsx`): si inserisce il nome per giocare.
- Pagina di classifica (`src/Pages/Ranking.tsx`): mostra i punteggi.
- Gioco (`src/App.tsx`): griglia, serpente, mela, punteggio.
- `src/useInterval.tsx`: un hook che ripete il movimento del serpente a intervalli regolari.

Il gioco gira tutto nel browser. Non c'e' un backend: i punteggi non vengono salvati su un server.

## Requisiti

- Node.js 18 o superiore (sul PC c'e' la 22).

## Come si avvia

```bash
npm install
npm start
```

Poi apri http://localhost:3000

## Prima di avviarlo: sistemare le versioni

`package.json` chiede `react-scripts` 2.1.3, che e' troppo vecchio per React 18.
Con questa combinazione `npm start` non parte. Va portato a:

```json
"react-scripts": "^5.0.1"
```

## Come si compila per la pubblicazione

```bash
npm run build
```

I file finiscono in `build/`. Quella cartella e' un sito statico: si puo' mettere
su Render o GitHub Pages senza server.

## Struttura

| File | Cosa fa |
|---|---|
| `src/App.tsx` | Componente principale con il gioco |
| `src/Pages/Login.tsx` | Pagina di accesso |
| `src/Pages/Ranking.tsx` | Classifica |
| `src/useInterval.tsx` | Timer del gioco |
| `src/index.tsx` | Avvio dell'app |
