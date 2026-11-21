<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wiki di Emberfall</h1>
<p>Emberfall è un videogioco di tipo <strong>RPG a turni</strong> in Java. Si scala una torre piano dopo piano, affrontando mostri e boss con un mazzo di carte, aprendo casse e curandosi alle fontane di lava. La torre è generata proceduralmente a partire da un seed e la partita si può salvare e riprendere.</p>
<h2>Obiettivi del progetto</h2>
<p>L'obiettivo principale è fornire un piccolo RPG con interfaccia grafica, realizzato con una struttura modulare <strong>MVC</strong>, facilmente estendibile e rispettosa dei principi <strong>SOLID</strong> e di Clean Code.</p>
<h2>Caratteristiche principali</h2>
<ul>
<li><strong>Torre generata proceduralmente</strong>: da 10 a 999 piani (50 se non si indica un numero), a partire da un seed. Lo stesso seed produce sempre la stessa torre.</li>
<li><strong>Movimento nel corridoio</strong>: l'eroe si muove con la tastiera (<strong>A / D</strong> oppure le frecce) e raggiunge nemici, casse e fontane camminando.</li>
<li><strong>Battaglie a turni con le carte</strong>: punti azione, mazzo da 11 carte, potenziamenti, indebolimenti, cure e pesca.</li>
<li><strong>Progressione</strong>: esperienza, livelli e bonus permanenti ottenuti dalle casse.</li>
<li><strong>Casse e fontane</strong>: premi, ma anche trappole che bloccano le cure per alcuni piani.</li>
<li><strong>Salvataggio e caricamento</strong>: un file JSON per salvataggio, nella cartella <code>salvataggi/</code>.</li>
<li><strong>Grafica pixel art con JavaFX</strong>: sprite animati, risorse caricate dal classpath.</li>
</ul>
<h2>Requisiti</h2>
<ul>
<li>JDK 25</li>
<li>Gradle</li>
</ul>
<pre><code>./gradlew build
./gradlew run
</code></pre>
<h2>Indice del Wiki</h2>

Pagina | Contenuto
-- | --
Architettura | Responsabilità, MVC, design pattern, SOLID, classi e interfacce, estendibilità, limiti
Sistema delle entità | Eroe, nemici, boss, statistiche e progressione
Meccaniche di gioco | Corridoio, battaglia, carte, casse, fontane, sconfitta e generazione della torre
Dati e persistenza | Organizzazione dei dati e salvataggio su file JSON
Uso dell'AI | Dichiarazione dettagliata dell'uso di strumenti di AI

</body></html><!--EndFragment-->
</body>
</html># Wiki di Emberfall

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
| [[Architettura](https://claude.ai/chat/Architettura)](Architettura) | Responsabilità, MVC, design pattern, SOLID, classi e interfacce, estendibilità, limiti |
| [[Sistema delle entità](https://claude.ai/chat/Sistema-delle-Entita)](Sistema-delle-Entita) | Eroe, nemici, boss, statistiche e progressione |
| [[Meccaniche di gioco](https://claude.ai/chat/Meccaniche-di-Gioco)](Meccaniche-di-Gioco) | Corridoio, battaglia, carte, casse, fontane, sconfitta e generazione della torre |
| [[Dati e persistenza](https://claude.ai/chat/Dati-e-Persistenza)](Dati-e-Persistenza) | Organizzazione dei dati e salvataggio su file JSON |
| [[Uso dell'AI](https://claude.ai/chat/Uso-dell-AI)](Uso-dell-AI) | Dichiarazione dettagliata dell'uso di strumenti di AI |