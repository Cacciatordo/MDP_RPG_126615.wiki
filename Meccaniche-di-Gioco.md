# Meccaniche di Gioco

## Movimento nel corridoio
L'eroe si muove con **A/D** o con le frecce. Ogni piano è un corridoio con un elemento al centro (nemico, cassa o fontana), un'uscita e una scala. Quando l'eroe è a meno di 45 px dall'elemento, compare la richiesta di conferma; se accetta, l'azione parte.

## Battaglia a turni
Ogni turno l'eroe ha **3 punti azione (PA)**:

1. **Attacco base**: costa 1 PA, una sola volta per turno.
2. **Carte**: ognuna costa 1 PA.
3. **Fine turno**: tocca al nemico, che attacca.

Lo scontro finisce quando gli HP di uno dei due arrivano a zero.

## Mazzo e carte
All'inizio dello scontro l'eroe pesca **3 carte**, poi **1 a turno**; la mano contiene al massimo 5 carte. Il mazzo ha 11 carte, rimescolate quando la pila di pesca finisce.

| Carta | Copie | Effetto |
|---|---|---|
| Potenziamento Attacco | 2 | Aumenta l'attacco dell'eroe |
| Barriera Difensiva | 2 | Aumenta la difesa dell'eroe |
| Indebolimento | 2 | Riduce l'attacco del nemico |
| Spacca-Armatura | 2 | Riduce l'armatura del nemico |
| Pesca Rapida | 1 | Pesca una carta (non giocabile a mano piena) |
| Rigenerazione | 2 | Cura l'eroe |

Buff e debuff valgono 10 × livello, la cura 15 + 3 × livello.

## Livelli ed esperienza
Per salire di livello servono `livello × 100` XP; ogni livello dà +15 HP massimi e aumenta attacco e difesa. Si possono salire più livelli insieme. Un nemico dà `30 + 15·p` XP (il boss il triplo).

## Casse e fontane
- **Cassa**: contiene una pergamena (`50 + 10·p` XP), un bonus permanente di +2 attacco o +1 difesa, oppure una **trappola** che infligge `15 + 2·p` danni (mai letali) e causa una **ferita**.
- **Ferita**: per 3 piani blocca le carte di cura e la fontana, e il livello consigliato sale di 4.
- **Fontana**: cura il 30% degli HP massimi.

## Livello consigliato
Ogni piano mostra un livello consigliato, `round(0,55·p + 0,3·√p + 0,2)` (minimo 1), per capire se l'eroe è pronto.

## Sconfitta e vittoria
- **Sconfitta**: l'eroe perde 25 XP, torna a piena salute e riparte dalla fontana più vicina sotto il piano della sconfitta (se non c'è, dal piano 1).
- **Vittoria**: si vince battendo il boss finale all'ultimo piano.

## Salvataggio
Si può salvare solo dal corridoio, non durante una battaglia. Dettagli nella pagina Dati e Persistenza.