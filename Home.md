# Wiki di Emberfall

Emberfall è un videogioco di tipo **RPG a turni** in Java. Si scala una torre piano dopo piano, affrontando mostri e boss con un mazzo di carte, aprendo casse e curandosi alle fontane di lava. La torre è generata proceduralmente a partire da un seed e la partita si può salvare e riprendere.

## Obiettivi del progetto

L'obiettivo principale è fornire un piccolo RPG con interfaccia grafica, realizzato con una struttura modulare **MVC**, facilmente estendibile e rispettosa dei principi **SOLID** e di Clean Code.

## Caratteristiche principali

- **Torre generata proceduralmente**: da 10 a 999 piani (50 se non si indica un numero), a partire da un seed. Lo stesso seed produce sempre la stessa torre.
- **Movimento nel corridoio**: l'eroe si muove con la tastiera (**A / D** oppure le frecce) e raggiunge nemici, casse e fontane camminando.
- **Battaglie a turni con le carte**: punti azione, mazzo da 11 carte, potenziamenti, indebolimenti, cure e pesca.
- **Progressione**: esperienza, livelli e bonus permanenti ottenuti dalle casse.
- **Casse e fontane**: premi, ma anche trappole che bloccano le cure per alcuni piani.
- **Salvataggio e caricamento**: un file JSON per salvataggio, nella cartella `salvataggi/`.
- **Grafica pixel art con JavaFX**: sprite animati, risorse caricate dal classpath.

## Requisiti

- JDK 25
- Gradle

```
./gradlew build
./gradlew run
```

## Indice del Wiki

| Pagina | Contenuto |
|---|---|
| [Architettura](Architettura) | Responsabilità, MVC, design pattern, SOLID, classi e interfacce, estendibilità, limiti |
| [Sistema delle entità](Sistema-delle-Entita) | Eroe, nemici, boss, statistiche e progressione |
| [Meccaniche di gioco](Meccaniche-di-Gioco) | Corridoio, battaglia, carte, casse, fontane, sconfitta e generazione della torre |
| [Dati e persistenza](Dati-e-Persistenza) | Organizzazione dei dati e salvataggio su file JSON |
| [Uso dell'AI](Uso-dell-AI) | Dichiarazione dettagliata dell'uso di strumenti di AI |