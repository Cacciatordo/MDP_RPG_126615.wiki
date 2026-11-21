# Generazione della Torre

La torre ha un numero di piani scelto dal giocatore (da 10 a 999, di default 50). Viene generata una sola volta all'inizio della partita da `GeneratorePiani`.

## Tipi di piano
- `COMBATTIMENTO`: un mostro ordinario.
- `BOSS`: un boss, più forte del mostro.
- `BOSS_FINALE`: il boss dell'ultimo piano.
- `CASSA`: una cassa con un contenuto.
- `RIPOSO`: una fontana che cura.

## Come vengono scelti i piani
1. **Boss**: i piani boss sono distanziati con intervalli crescenti (numeri triangolari), tranne il penultimo piano; l'ultimo è sempre il boss finale.
2. **Piani garantiti**: una fontana, quattro casse (una per ogni contenuto possibile) e un combattimento vengono assegnati a piani liberi scelti a caso.
3. **Piani rimanenti**: 20% fontana, 20% cassa, 60% combattimento.

## Seed e casualità
Tutta la generazione dipende da un **seed**.

- Lo stesso seed produce sempre la stessa torre; ogni nuova partita usa un seed diverso.
- Il seed (`semeTorre`) viene scritto nel salvataggio: al caricamento la torre viene rigenerata da lì e `MappaturaPiani` controlla che coincida con i piani salvati.

## Statistiche dei nemici
Crescono con il numero del piano *p*:

| | Nemico | Boss | Boss finale |
|---|---|---|---|
| HP | 40 + 12·p | round((45 + 12·p) · 1,957) | HP del boss × 1,35 |
| Attacco | 6 + 2·p | round(8 + 2,8·p) | attacco del boss × 1,08 |
| Armatura | (p − 1) / 2 | max(1, round(0,93·p)) | armatura del boss × 1,06 |
| XP | 30 + 15·p | 3 × (30 + 15·p) | come il boss |