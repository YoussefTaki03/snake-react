# Snake (React + TypeScript)

Gioco Snake nel browser: griglia, serpente, mela, punteggio e record.
Frontend in React 18 e TypeScript, avviato con Create React App.

## Cosa fa

- Gioco (`src/App.tsx`): il serpente si muove con le frecce della tastiera, mangia la mela,
  il punteggio sale. Quando tocca il bordo o se stesso, esce "Game Over".
- Il record resta nel browser (`localStorage`), quindi si ritrova alla visita successiva.
- `src/useInterval.tsx`: un hook che ripete il movimento del serpente a intervalli regolari.

Il gioco gira tutto nel browser. Non c'e' un backend: i punteggi non vengono salvati su un server.

## Pagine non finite

`src/Pages/Login.tsx` e `src/Pages/Ranking.tsx` sono segnaposto: non sono collegate a nessuna
rotta e non servono al gioco. Il gioco parte direttamente dalla pagina principale.

## Requisiti

- Node.js 18 o superiore (sul PC c'e' la 22).

## Come si avvia

```bash
npm install
npm start
```

Poi apri http://localhost:3000

## Come si compila per la pubblicazione

```bash
npm run build
```

I file finiscono in `build/`. Quella cartella e' un sito statico.

## Struttura

| File | Cosa fa |
|---|---|
| `src/App.tsx` | Componente principale con il gioco |
| `src/App.css` | Posizione del monitor, del canvas, del punteggio |
| `src/useInterval.tsx` | Timer del gioco |
| `src/index.tsx` | Avvio dell'app |
| `src/Pages/Login.tsx` | Segnaposto, non usato |
| `src/Pages/Ranking.tsx` | Segnaposto, non usato |
