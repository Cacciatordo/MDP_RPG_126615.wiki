# Architettura del software
 
Il progetto Emberfall segue il pattern **MVC (Model-View-Controller)** per separare le responsabilità e facilitare la manutenzione. Il model non dipende da JavaFX, dalle viste né dai controller.
 
## Responsabilità individuate
 
| Responsabilità | Dove | In breve |
|---|---|---|
| Regole e stato del gioco | `model.*` | Eroe, nemici, carte, battaglia, torre, progressione, salvataggio |
| Presentazione | `view.*` | Disegna le schermate e inoltra i gesti dell'utente; non decide nulla sulle regole |
| Coordinamento | `App`, `controller.*` | Collega le viste al model e decide quale schermata mostrare |
 
Dentro il model ogni package ha un solo compito: `model.gioco` (tiene insieme la partita), `model.entita` (combattenti), `model.progressione` (livelli ed esperienza), `model.carta` (carte, mazzo, mano), `model.battaglia` (svolgimento dello scontro e cronaca), `model.torre` (piani e generazione), `model.persistenza` (salvataggio e caricamento).
 
## Struttura MVC
 
```
 utente ──► View ──(azioni: Runnable / Consumer)──► Controller ──► Model
              ▲                                         │             │
              └──────────── legge lo stato ◄────────────┴─────────────┘
```
 
### 1. Model (dominio)
Stato, entità e regole del gioco. `Partita` è la **facciata** del model: tiene eroe, torre e piano corrente e offre a controller e viste un solo punto d'accesso. Le regole stanno qui: quando una carta è giocabile, il livello consigliato, quando la torre è completata, dove riparte l'eroe dopo una sconfitta.
 
### 2. View (visualizzazione)
Gestisce la rappresentazione grafica con JavaFX. Le viste sono **passive**: leggono il model per disegnare e, quando l'utente agisce, chiamano un'azione ricevuta dall'esterno. Le azioni sono raggruppate in **record di `Runnable` / `Consumer`** (`AzioniMenu`, `AzioniBattaglia`, `EventiCorridoio`, `AzioniCorridoio`): una vista non conosce né i controller né il resto dell'applicazione.
 
### 3. Controller (logica di controllo)
Coordina il flusso fra model e view.
- `App`: avvia JavaFX e gestisce la navigazione fra le schermate.
- `ControllerMenu`: valida il numero di piani e avvia la partita o il caricamento.
- `ControllerCorridoio`: decide cosa fare quando l'eroe si muove (combattimento, conferma per cassa o fontana, cambio piano, salvataggio, caricamento).
- `ControllerBattaglia`: traduce i comandi della battaglia in chiamate al model e dice alla vista cosa mostrare.
- `InterazioneConPiano`: stabilisce se l'eroe è abbastanza vicino a un elemento del piano per interagire.
## Design pattern utilizzati
 
- **Template Method**: `CartaAstratta.applica` → `produciEffetto`; `PianoAstratto.entra` → `eseguiEffetto`. Il controllo comune sta nella classe astratta, le sottoclassi scrivono solo l'effetto.
- **Facade**: `Partita` come unico punto d'accesso al model.
- **Factory**: `FabbricaCarte` (implementa `CreatoreMazzo`) crea il mazzo iniziale.
- **Enum con comportamento per costante**: `ContenutoCassa` e `StatisticaBersaglio`.
- **Dependency Inversion tramite interfacce**: `ArchivioSalvataggi`, `ContestoCarta`, `Livellabile`.
- **Utility class**: `MappaturaPiani`, `Componenti`, `Tema`.
Non sono usati Singleton, Observer e Command: il flusso è semplice e i controller chiamano direttamente le viste.
 
## Principi SOLID applicati
 
- **Single Responsibility**: ogni classe ha un compito (`Ferita` solo lo stato di ferita, `GestoreLivello` solo livelli ed esperienza, `CronacaBattaglia` solo i testi dello scontro, `MappaturaPiani` solo la conversione piani ⇄ dati).
- **Open/Closed**: nuove carte, piani e contenuti di cassa si aggiungono con nuove classi o nuovi valori di enum.
- **Liskov**: `Giocatore`, `Nemico`, `Boss` e `BossFinale` si usano tramite `Combattente`; le carte tramite `Carta`; i piani tramite `PianoTorre`.
- **Interface Segregation**: interfacce piccole e mirate (`Carta`, `ContestoCarta`, `Livellabile`, `StatisticheModificabili`, `CreatoreMazzo`, `ArchivioSalvataggi`).
- **Dependency Inversion**: le carte dipendono da `ContestoCarta` e `Livellabile`, non da `Battaglia`; il salvataggio è dietro `ArchivioSalvataggi`; il mazzo iniziale arriva da un `CreatoreMazzo`.
## Classi e interfacce
 
Tutti i tipi sono in `it.unicam.cs.mpgc.rpg126615`.
 
### Radice e `controller`
| Tipo | Nome | Responsabilità |
|---|---|---|
| classe | `Launcher` | Contiene il `main` che lancia `App`; è la classe principale indicata in `build.gradle` |
| classe | `App` | Avvia l'applicazione e gestisce la navigazione fra le schermate |
| classe | `ControllerMenu` | Valida i dati del menu iniziale; avvia nuova partita o caricamento |
| classe | `ControllerCorridoio` | Gestisce le interazioni nel corridoio: combattimento, cassa, fontana, cambio piano, salvataggio |
| classe | `ControllerBattaglia` | Collega i comandi della battaglia al model e aggiorna la vista |
| classe | `InterazioneConPiano` | Verifica se l'eroe può interagire con un elemento del piano e lo esegue |
 
### `model.gioco` e `model.entita`
| Tipo | Nome | Responsabilità |
|---|---|---|
| classe | `Partita` | Facciata del model: eroe, torre, piano corrente e battaglia; movimento fra i piani; sconfitta e riaffronto; dati di salvataggio |
| interfaccia | `Combattente` | Contratto di chi combatte: nome, HP, attacco, difesa, attaccare, subire danno, curarsi |
| classe astratta | `EntitaAstratta` | Implementazione comune: HP, statistiche base, modificatori temporanei, calcolo del danno |
| classe | `Giocatore` | L'eroe: punti azione, mano e mazzo, livello, bonus permanenti, ferita |
| classe | `Nemico` | Mostro ordinario con statistiche che crescono con il piano |
| classe | `Boss` | Nemico più forte dei piani boss |
| classe | `BossFinale` | Boss dell'ultimo piano, potenziato rispetto al boss normale |
| classe | `Ferita` | Stato di "cure bloccate" per un numero di piani |
| record | `StatoGiocatore` | Dati dell'eroe da salvare, con validazione |
 
### `model.progressione` e `model.carta`
| Tipo | Nome | Responsabilità |
|---|---|---|
| interfaccia | `Livellabile` | Contratto di chi ha livello ed esperienza; le carte lo usano per scalare i valori |
| classe | `GestoreLivello` | Calcola livello ed esperienza, anche quando si salgono più livelli insieme |
| interfaccia | `Carta` | Contratto di una carta: nome, descrizione, costo in PA, tipo, applicazione, giocabilità |
| classe astratta | `CartaAstratta` | Parte comune; `applica` è un Template Method che delega a `produciEffetto` |
| classe astratta | `CartaStatistica` | Carte che agiscono su una statistica (attacco o scudo) |
| classe | `CartaBuff` / `CartaDebuff` | Potenzia una statistica dell'eroe / indebolisce quella del nemico |
| classe | `CartaCura` / `CartaPesca` | Cura l'eroe / fa pescare una carta (non giocabile a mano piena) |
| enum | `TipoCarta` | Categoria della carta |
| enum | `StatisticaBersaglio` | Statistica su cui agisce una carta (`ATTACCO`, `SCUDO`); ogni costante la modifica a modo suo |
| interfaccia | `ContestoCarta` | Cosa una carta può chiedere a chi la gioca: bonus/malus, pescare, curare |
| interfaccia | `StatisticheModificabili` | Metodi per modificare attacco e difesa; implementata dai combattenti |
| interfaccia | `CreatoreMazzo` | Crea il mazzo iniziale per un eroe |
| classe | `FabbricaCarte` | Implementazione di `CreatoreMazzo`: le 11 carte iniziali |
| classe | `Mazzo` / `Mano` | Pila di pesca, scarti e rimescolamento / carte in mano (massimo 5) |
 
### `model.battaglia` e `model.torre`
| Tipo | Nome | Responsabilità |
|---|---|---|
| classe | `Battaglia` | Svolgimento di uno scontro: PA, attacco, carte, turno del nemico, vittoria o sconfitta |
| classe | `ContestoBattaglia` | Implementa `ContestoCarta` per una battaglia |
| classe (package-private) | `CronacaBattaglia` | Costruisce le frasi che raccontano ogni azione |
| record | `EsitoAttacco`, `StatisticheInGioco` | Dati di un attacco e confronto delle statistiche, per la cronaca |
| interfaccia | `PianoTorre` | Contratto di un piano: numero, tipo, nemico, completamento, entrata |
| classe astratta | `PianoAstratto` | Parte comune dei piani; `entra` è un Template Method che esegue l'effetto una sola volta |
| classe | `PianoCombattimento`, `PianoBoss`, `PianoBossFinale` | Piani con un mostro, un boss, il boss finale |
| classe | `PianoCassa`, `PianoRiposo` | Piano con una cassa / con una fontana che cura il 30% degli HP massimi |
| enum | `TipoPiano` | `COMBATTIMENTO`, `BOSS`, `BOSS_FINALE`, `CASSA`, `RIPOSO` |
| enum | `ContenutoCassa` | Contenuti possibili di una cassa, ognuno con il proprio effetto |
| classe | `Torre` | Sequenza dei piani; calcola il livello consigliato |
| classe | `GeneratorePiani` | Genera la sequenza dei piani da un `Random` (cioè da un seme) |
 
### `model.persistenza`
| Tipo | Nome | Responsabilità |
|---|---|---|
| interfaccia | `ArchivioSalvataggi` | Contratto di un archivio: elenca, controlla, salva, carica, elimina |
| classe | `ArchivioSalvataggiFile` | Archivio su file JSON (Gson) in una cartella |
| record | `DatiSalvataggio`, `DatiPiano` | Dati completi di una partita e di un piano, con validazione |
| classe (utility) | `MappaturaPiani` | Converte la torre in `DatiPiano`, verifica la compatibilità e ripristina i piani |
| eccezione | `ErrorePersistenzaException` | Errori di lettura, scrittura o formato |
 
### `view`
| Package | Classi principali | Responsabilità |
|---|---|---|
| `view` | `DimensioniFinestra`, `AspettoAvversario`, `DialoghiApplicazione` | Dimensioni della finestra; aspetto di mostro/boss/boss finale; avvisi e conferme generali |
| `view.stile` | `Tema`, `Componenti` | Colori, font e helper per etichette e pulsanti |
| `view.pixelart` | `PixelArt`, `SpriteAnimato`, `SpritePersonaggio`, `ScenarioCorridoio` | Caricamento e ingrandimento delle immagini, sprite animati, sfondo del corridoio |
| `view.menu` | `VistaIniziale`, `AzioniMenu` | Menu iniziale e azioni che inoltra |
| `view.finale` | `VistaFineGioco`, `RiepilogoFinale` | Schermata di vittoria e i suoi dati |
| `view.battaglia` | `VistaBattaglia`, `AzioniBattaglia`, `PalcoBattaglia`, `EffettoColpo`, `EsitoColpo`, `SchedaCombattente`, `EtichetteStatistiche`, `BarraComandiBattaglia`, `FilaCarte`, `VistaCarta`, `VistaPila`, `StileCarta`, `RegistroBattaglia`, `ScenarioBattaglia` | Schermata della battaglia, composta da combattenti, animazioni, barre, carte in mano, pile e registro |
| `view.corridoio` | `VistaCorridoio`, `EventiCorridoio`, `AzioniCorridoio`, `IngressoNelCorridoio`, `ArrivoNelCorridoio`, `EroeNelCorridoio`, `CorsaEroe`, `EntitaCorridoio`, `ArredoCorridoio`, `UscitaCorridoio`, `ScalaDiscesaCorridoio`, `BarraSuperioreCorridoio`, `PannelloConferma`, `RichiestaConferma`, `DialoghiSalvataggio` | Schermata del corridoio: eroe, elemento centrale, uscita e scala, barra in alto, conferme e finestre di salvataggio |
 
## Estendibilità
 
| Voglio aggiungere… | Cosa si tocca |
|---|---|
| Una carta con effetto già esistente | Una riga in `FabbricaCarte` |
| Una carta con effetto nuovo | Una classe che estende `CartaAstratta` (o `CartaStatistica`) e, se serve, un metodo in `ContestoCarta` e `ContestoBattaglia`; se ha una categoria nuova anche `TipoCarta` e `StileCarta` |
| Un contenuto di cassa | Una costante in `ContenutoCassa` con il suo `applica`; `GeneratorePiani` la usa da sola |
| Un tipo di nemico | Una sottoclasse di `Nemico` o `Boss`, usata in `GeneratorePiani`; eventualmente uno sprite in `SpritePersonaggio` |
| Un tipo di piano | Una classe che estende `PianoAstratto`, un valore in `TipoPiano`, `GeneratorePiani`, `EntitaCorridoio` e le liste di tipi in `ControllerCorridoio`; il salvataggio funziona senza modifiche |
| Un altro modo di salvare | Una nuova implementazione di `ArchivioSalvataggi`, creata in `App` al posto di `ArchivioSalvataggiFile` |
| Un mazzo iniziale diverso | Un'implementazione di `CreatoreMazzo`, passata a `Partita.nuova` |
 
## Limiti e scelte dichiarate
 
- **Nessun Observer**: i controller aggiornano le viste con chiamate dirette; semplice, ma ogni aggiornamento è esplicito.
- **`GeneratorePiani` non sostituibile dall'esterno**: `Partita.nuova` lo crea direttamente e anche il caricamento lo usa per rigenerare la torre. È un limite di Open/Closed e Dependency Inversion, accettato per semplicità.
- **Due `switch` sul tipo di piano in `GeneratorePiani`**: tenuti separati per non cambiare l'ordine di estrazione dei numeri casuali, e quindi le torri di un dato seme.
- **Logica di flusso nel `ControllerCorridoio`**: due flag (`interazioneAvviata`, `richiestaMostrata`) e liste di tipi di piano; funziona, ma non è in un oggetto dedicato.
- **Le viste ricevono `Mano` e `Mazzo` modificabili** tramite i getter di `Giocatore`: per convenzione li usano solo in lettura.
- **`StileCarta` ed `EntitaCorridoio` hanno uno `switch`** sul tipo: aggiungere un tipo richiede di aggiornarli (il compilatore lo segnala).
- **La cronaca testuale è prodotta dal model** (`CronacaBattaglia`), il che mescola un po' regole e testo.
- **Stile dei controlli non uniforme**: `if` + `IllegalArgumentException` nel model, `Objects.requireNonNull` in alcuni record della vista.
- **Nessun test automatico**: JUnit è dichiarato in `build.gradle` ma non usato; il gioco è stato provato giocando.
- **Provato solo con JDK 25** e Gradle wrapper 9.6.0; finestra a dimensione fissa (820 × 620), senza audio.
 