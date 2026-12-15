# CLAUDE.md

Prototipo giocabile di "Cubo Royale": variante di Catapulta ad anello (`Desktop\Chess-royale`) su un cubo cavo che ruota a strati. Stesse dinamiche di Chess-royale (turni simultanei a tempo, mossa o bomba, scontri per grado e morra cinese, promozioni fino al Re, due gruppi che non si vedono mai, online lockstep con PeerJS). Le regole complete sono nel README: sono decisioni dell'utente, non cambiarle senza chiedere.

## Struttura

- `index.html`: tutto il gioco. CSS in `<style>`, logica in un unico `<script>` racchiuso in `{ }`.
- Dipendenze da CDN: three.js r128, `OrbitControls` (`three@0.128.0/examples/js`) e PeerJS 1.5.4. Nessuna build, nessun npm.
- Anteprima locale: `.claude/launch.json` (configurazione `cubo`, porta 8010).

## Modello di gioco (nel codice)

- Costanti: `N=5` caselle per lato, `C=2` lato della casella, `TH` spessore parete, `C0=(N-1)/2` centro.
- Casella = adesivo: `CELLS[c]={p,n,f,u,v}`, `p` posizione del cubetto (0..N-1 su ogni asse), `n` normale esterna. `cellAt(p,n)` dà l'indice. Le caselle sono uguali sui due lati: `b` 0 fuori, 1 dentro.
- `stepT(p,n,t)`: un passo sulla superficie; oltre lo spigolo si resta sullo stesso cubetto, la normale diventa `t` e la direzione `-n`. Le diagonali fanno un passo per ciascuna delle due direzioni (`dstep`).
- `moves(p,occ)` restituisce `Map(casella → percorso)`; il percorso serve per animare lo scorrimento.
- Rotazioni: `nextTw={ax,L,d}` scelto in `startTurn` con `rnd` (uguale su tutti i client). `twistPerm` dà la permutazione delle caselle; `doTwist` anima e poi rimappa adesivi (`tiles[].cell`), pezzi (`p.c`) e bombe.
- `pose(c,b)`: posizione e orientamento di un pezzo; dentro il cubo l'"alto" è verso il centro.
- Camera: fuori orbita attorno al cubo, dentro sta vicino al centro e guarda la parete del giocatore (`camGoal`, `camTo`, `camLimits`).
- Visuale "Solo la tua faccia" (`viewMode='top'`, attiva quando `topOn`): la camera sta sull'asse della faccia del giocatore (`topF`, lato `topB`) e guarda dritta (`topApply`); OrbitControls è spento, trascinamento e rotellina cambiano `topUp` e `topDist`. Dentro, la camera è oltre la parete opposta e `tileClip` ritaglia tutte le caselle tranne la parete del giocatore. `updateTopVis` gira a ogni frame: i pezzi sulle facce vicine tengono solo la testa (`HCUT`) e solo vicino alla faccia (`HROW`), quelli sulla faccia opposta spariscono, le etichette restano solo sulla tua faccia. `topSync` segue il pezzo su un'altra faccia (quarto di giro fuori, dissolvenza negli altri casi).
- `moves()` restituisce `Map(casella → {path, off})`: `off` è la posizione della casella sul piano della faccia di partenza, con il cubo aperto lungo la mossa. `markPose` la usa per disegnare oltre il bordo le caselle su altre facce; il tocco sceglie tramite i dischi invisibili `hits`.
- La visuale cambia solo quello che si vede, non la simulazione: online viaggia nei messaggi `lobby` e `start` (`view`) e la sceglie l'host.
- Scontri "Chi attacca mangia" (`atkMode='atk'`, fissato in `atkG`): `resolve` segna `p.mv` su chi si muove e lo azzera dopo il primo `collisions`; in `fight` chi si è mosso batte sempre chi è fermo, tra pari stato vale il grado. Online viaggia come `atk` in `lobby` e `start`.
- Difficoltà (`diff` 'base' | 'mid' | 'exp', copiata in `DF` da `startGame`, viaggia come `diff`): `DF.cap` limita le bombe vive (`bombFull`), `DF.show` decide se la rotazione in arrivo si vede (strato giallo `twTiles`, `twArrows`, etichetta `#twist`, avviso nel suggerimento).
- Regole extra (`rules` nel menu, copiate in `R` da `startGame`, viaggiano come `rules` in `lobby` e `start`): `back` (`p.trail`, filtrato in `moves()` e rimappato in `doTwist`), `force` (in `legal` una mossa a caso con `rnd`), `swap` (in `placeBomb` cambia `owner`), `path` (in `resolve` il percorso si ferma sulla prima bomba, tranne il Cavallo).
- Tema (`theme` 'night' | 'ink', solo locale, mai in rete): `applyTheme` cambia sfondo, stelle, caselle (texture `INK` disegnate su canvas, colori originali in `t.night`/`t.nightB`), pezzi (`makePiece(rank,color,mine)`: toon bianco/nero con contorno) ed etichette; la classe `body.ink` cambia l'interfaccia.
- Morra: figure SVG in `FIG`; `setVs` mostra le due scelte (classi `win`/`lose`/`tie`), `duelBar` il tempo.
- Versione "Solo fuori" (`gameMode='out'`, fissata per la partita in `outG` da `startGame`): tutti nel gruppo 0, fuori; `resolve` salta `flip` e i controlli che lo seguono. Cambia la simulazione: online viaggia nei messaggi `lobby` e `start` (`game`) e la sceglie l'host.
- Flusso del turno in `resolve(m)`: decisioni → movimenti → bombe → `checkBombs` → `collisions` → `doTwist` → `flip` (scontri nella parete, passaggio dall'altro lato) → `checkBombs` → `collisions` → `startTurn`.

## Online (lockstep)

- Come Chess-royale: tutto ciò che cambia la partita usa `rng()`/`rnd()` seminati, mai `Math.random`. Viaggiano solo le scelte delle persone: faccia, mossa/bomba (indici di casella), morra.
- Id della stanza PeerJS: `cubo-royale-v1-<CODICE>`.

## Convenzioni

- Testi dell'interfaccia in italiano.
- Prova sempre in locale con `py -m http.server 8010` prima di pubblicare.

## Idee aperte

- Far scegliere la rotazione ai giocatori (per esempio al Re) invece che a sorte.
- I bot ignorano la rotazione in arrivo: potrebbero valutarla.
