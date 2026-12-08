# King's Gambit

App di scacchi in italiano, per uso personale, che gira tutta nel browser (nessun server, nessun account).

## Cosa contiene

- **Gioca col computer**: 8 livelli, dai principianti fino a Stockfish al massimo. L'allenatore giudica ogni mossa e spiega il perché.
- **Partite**: ogni partita si salva nel browser. La **revisione** con Stockfish mostra precisione, grafico della valutazione, classificazione delle mosse (brillante, migliore, ottima, buona, teoria, imprecisione, errore, occasione persa, grave errore), spiegazioni e **momenti chiave** da riprovare.
- **Puzzle**: circa 22.900 puzzle con punteggio personale e filtro per tema, **sfida a tempo** (3 minuti, 3 errori) e **puzzle del giorno**.
- **Analisi**: scacchiera libera con le 3 linee migliori di Stockfish, frecce, import/export PGN e FEN.
- **Home** con le sezioni e i tuoi numeri (punteggio puzzle, partite, precisione, record).
- **Lezioni aperture**: 32 aperture e varianti (14 col Bianco, 18 col Nero), con filtro per colore.
- **Lezioni tattica**: 13 esercizi guidati sui temi tattici.
- **Lezioni finali**: 14 lezioni (matti di base, opposizione, quadrato, Lucena, Philidor, torre e donna contro pedone, casi di patta) con teoria e pratica contro Stockfish.

## Come aprirla

Va servita da un web server (per esempio GitHub Pages), perché il motore e i puzzle si caricano come file separati. In locale:

```
python3 -m http.server 8000
```

poi apri http://localhost:8000.

## Crediti e licenze

- Motore: [Stockfish.js](https://github.com/nmrugg/stockfish.js) 18 (versione lite single-thread), licenza GPLv3, vedi `STOCKFISH-COPYING.txt`.
- Puzzle: dal [database aperto di Lichess](https://database.lichess.org/), licenza CC0.
