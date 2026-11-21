# Sistema delle Entità

Le entità sono i personaggi che combattono: l'eroe e i nemici. Tutte condividono lo stesso contratto, quindi la battaglia non distingue fra un mostro e un boss.

## Gerarchia delle Classi

- `Combattente`: interfaccia comune (nome, HP, attacco, difesa, attaccare, subire danno, curarsi).
- `EntitaAstratta`: parte condivisa (HP, statistiche base, modificatori temporanei, calcolo del danno).
- `Giocatore`: l'eroe, con punti azione, mano e mazzo, livello ed esperienza, bonus permanenti, ferita.
- `Nemico`: mostro ordinario dei piani di combattimento.
- `Boss`: nemico più forte dei piani boss.
- `BossFinale`: boss dell'ultimo piano, potenziato rispetto al boss normale.

## Attributi

Ogni combattente ha HP, attacco e difesa (armatura per i nemici). Le carte aggiungono modificatori **temporanei**, le casse bonus **permanenti** all'eroe.

| | Eroe | Nemico (piano *p*) |
|---|---|---|
| HP | 100, +15 per livello | 40 + 12·p |
| Attacco | 10 + 2·livello + bonus | 6 + 2·p |
| Difesa | (livello − 1) + bonus permanente + bonus temporaneo | (p − 1) / 2 |

Danno: l'eroe infligge `max(1, attacco − armatura)`, il nemico `max(0, attacco − difesa)`.

## Rendering e Asset

Il model non sa nulla della grafica: l'aspetto è deciso dalla vista.

- `PixelArt`: carica le immagini e le ingrandisce mantenendo i pixel netti.
- `SpriteAnimato` e `SpritePersonaggio`: animazione dei personaggi e scelta dello sprite.
- `AspettoAvversario`: aspetto di mostro, boss e boss finale.
- `EntitaCorridoio`: cosa mostrare al centro del corridoio in base al tipo di piano.

## Entità del corridoio

Nel corridoio l'eroe interagisce con l'elemento del piano (nemico, cassa o fontana). `InterazioneConPiano` controlla la distanza (45 px) e, se l'eroe è abbastanza vicino, avvia l'azione del piano corrente.