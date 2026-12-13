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
