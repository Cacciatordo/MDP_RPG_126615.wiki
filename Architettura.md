# Architettura del Software

Il progetto Emberfall segue il pattern **MVC (Model-View-Controller)** per separare le responsabilità e facilitare la manutenzione. Il model non dipende da JavaFX, dalle viste né dai controller.

Le responsabilità individuate sono tre:

| Responsabilità | Dove | In breve |
|---|---|---|
| Regole e stato del gioco | `model.*` | Eroe, nemici, carte, battaglia, torre, progressione, salvataggio |
| Presentazione | `view.*` | Disegna le schermate e inoltra i gesti dell'utente; non decide nulla sulle regole |
| Coordinamento | `App`, `controller.*` | Collega le viste al model e decide quale schermata mostrare |

## Struttura MVC

### 1. Model (Dominio)
Stato, entità e regole del gioco. `Partita` è il punto d'accesso al model: tiene eroe, torre e piano corrente e offre a controller e viste un solo punto da cui lavorare. Le regole stanno qui: quando una carta è giocabile, il livello consigliato, quando la torre è completata, dove riparte l'eroe dopo una sconfitta.

### 2. View (Visualizzazione)
Gestisce la rappresentazione grafica con JavaFX. Le viste sono **passive**: leggono il model per disegnare e, quando l'utente agisce, chiamano un'azione ricevuta dall'esterno. Le azioni sono raggruppate in **record di `Runnable` / `Consumer`** (`AzioniMenu`, `AzioniBattaglia`, `EventiCorridoio`, `AzioniCorridoio`): una vista non conosce né i controller né il resto dell'applicazione.

### 3. Controller (Logica di Controllo)
Coordina il flusso fra model e view.
- `App`: avvia JavaFX e gestisce la navigazione fra le schermate.
- `ControllerMenu`: valida il numero di piani e avvia la partita o il caricamento.
- `ControllerCorridoio`: decide cosa fare quando l'eroe si muove (combattimento, conferma per cassa o fontana, cambio piano, salvataggio, caricamento).
- `ControllerBattaglia`: traduce i comandi della battaglia in chiamate al model e dice alla vista cosa mostrare.
- `InterazioneConPiano`: stabilisce se l'eroe è abbastanza vicino a un elemento del piano per interagire.