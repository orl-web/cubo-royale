# Cubo Royale

Battle royale a turni in 3D con le mosse degli scacchi sulla superficie di un cubo cavo 5×5 che ruota a strati come un cubo magico. Stesse dinamiche di Catapulta ad anello (Chess-royale): un gruppo gioca fuori dal cubo, l'altro dentro, e a ogni turno si scambiano. Si gioca nel browser, senza installare nulla.

**Gioca:** https://orl-web.github.io/cubo-royale/

## Online

- **Crea stanza online:** ricevi un codice di 4 lettere e un link da mandare agli amici. Chi crea la stanza fa da host: tieni aperta la scheda finché la partita non finisce.
- **Entra:** scrivi il codice (o apri il link) e aspetta che l'host inizi.
- Fino a 15 persone; i posti vuoti li prendono i bot. Le persone partono tutte da fuori (dalla nona in poi, da dentro), così si incontrano.
- Chi esce o perde la connessione per 15 secondi viene sostituito da un bot. Chi entra a partita iniziata gioca dalla successiva.
- Collegamento diretto tra browser (WebRTC con PeerJS, server pubblico gratuito di PeerJS per il primo contatto): nessun account, nessun server nostro.

## Regole

- **Il cubo:** 6 facce da 5×5 caselle, cave. Ogni casella ha due lati: quello esterno e quello interno.
- **Lancio:** scegli una delle 6 facce; atterri su una casella a caso della faccia, mai occupata. Chi parte fuori cade dallo spazio, chi parte dentro viene sparato dal centro.
- **Due gruppi:** 8 pezzi partono fuori e 7 dentro (da solo: tu e 7 bot fuori, 7 bot dentro). A ogni turno tutti attraversano la parete, quindi i due gruppi non si vedono mai.
- **Turno:** tutti agiscono insieme, a tempo. O muovi con le mosse degli scacchi, o piazzi una bomba in una casella che potresti raggiungere.
- **Mosse in tutte le direzioni:** su ogni faccia valgono le mosse degli scacchi; arrivati allo spigolo si prosegue sulla faccia vicina. Torre, Alfiere e Regina possono fare il giro completo del cubo e si fermano sul primo pezzo che incontrano.
- **Pedone:** una casella dritta in qualsiasi direzione; al primo turno anche due, se la casella in mezzo è libera.
- **Rotazione:** a inizio turno uno strato del cubo si illumina di giallo, con una freccia che indica il verso. A fine turno lo strato ruota di 90°: pezzi e bombe sopra girano con lui, su entrambi i lati.
- **Scontri:** due pezzi sulla stessa casella, vince il grado più alto; a pari grado, morra cinese.
- **Scontro nella parete:** se nel passaggio due pezzi dei gruppi opposti stanno sulla stessa casella (uno fuori, uno dentro), si scontrano dentro la parete.
- **Bombe:** invisibili agli altri, esplodono una volta su chi arriva sulla casella, anche tornando dall'altro lato. Valgono come eliminazione.
- **Promozione:** ogni eliminazione fa salire di grado: Pedone, Cavallo, Alfiere, Torre, Regina, Re. Il Re resiste alle bombe e può muovere e piazzare una bomba nello stesso turno.
- **Timer:** 8 secondi a turno, +2 ogni 3 turni, fino a 20.
- Vince l'ultimo in vita.

## Partita

Nel menu si sceglie la versione. Online decide l'host.

- **Fuori e dentro:** le regole sopra, con due gruppi che si scambiano attraverso la parete e non si vedono mai.
- **Solo fuori:** tutti i 15 pezzi giocano sulla superficie esterna, quindi vi vedete tutti. Non si attraversa la parete e non ci sono scontri nella parete. Lo strato che ruota sposta pezzi e bombe ma non provoca scontri.

## Scontri

- **Vince il grado:** la regola sopra.
- **Chi attacca mangia:** se arrivi su un pezzo rimasto fermo lo mangi, qualunque sia il suo grado: un Pedone può mangiare un Cavallo che non si è mosso, anche se il Cavallo ha piazzato una bomba. Se due o più pezzi arrivano insieme sulla stessa casella, tra loro vale il grado (e la morra a pari grado), e chi vince mangia anche quelli fermi. Online decide l'host.

## Regole extra

Nel menu, sotto "Regole extra", si accendono una per una. Online decide l'host.

- **Massimo 3 bombe a testa:** quando una esplode ne puoi piazzare un'altra.
- **Niente passi indietro:** non puoi arrivare sulle caselle della tua ultima mossa (quella da cui sei partito e quelle attraversate).
- **Obbligo di agire:** devi muoverti o piazzare una bomba; se non scegli, ti muovi a caso.
- **Bomba su bomba:** se piazzi una bomba dove ce n'è già una, diventa tua.
- **Bombe sul percorso:** una bomba su una casella che attraversi esplode e ti ferma lì. Il Cavallo salta, quindi solo la casella d'arrivo conta.

Le bombe esplodono anche su chi le ha piazzate: questa è già la regola base.

## Visuale

Nel menu si sceglie come guardare il cubo. Online decide l'host e vale per tutta la stanza.

- **Cubo intero:** vedi tutto il cubo e lo giri come vuoi.
- **Solo la tua faccia:** guardi dall'alto solo la faccia dove sta il tuo pezzo. Dei pezzi sulle facce vicine non vedi la base, solo le teste che spuntano in prospettiva oltre i bordi, e solo dalle due file più vicine. Le caselle raggiungibili su altre facce compaiono oltre il bordo, come se il cubo fosse aperto sul piano lungo la mossa. Da dentro vedi la tua parete come una scatola senza coperchio, con le teste che sporgono dalle pareti vicine. Trascina per ruotare la vista attorno alla faccia, usa la rotellina per lo zoom. Quando passi su un'altra faccia o dall'altro lato, la camera ti segue. Se vieni eliminato, torni alla visuale libera.

## Sviluppo

Tutto il gioco è in `index.html` (HTML, CSS e JavaScript in un solo file). Usa three.js r128, OrbitControls e PeerJS 1.5.4 da CDN, nessuna build.

```bash
py -m http.server 8010
# poi apri http://localhost:8010
```

Per provare l'online in locale apri due schede: una crea la stanza, l'altra entra col codice.
