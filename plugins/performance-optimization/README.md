# performance-optimization

Plugin di Claude Code per trovare, misurare e correggere la lentezza in un progetto qualsiasi: app, web, API, database, lavori programmati. Nasce da un controllo vero delle prestazioni e dalle correzioni che ne sono uscite. I numeri nella skill sono esempi anonimi di quel lavoro, non obiettivi.

## Che cosa contiene

| Sezione | Che cosa stabilisce |
|---|---|
| Regole | misurare prima di correggere, dire che cosa è misurato e che cosa è ipotesi, stessi risultati e stessi permessi di prima |
| 1. Inquadrare | sintomo, percorsi che l'utente sente di più, soglia da rispettare |
| 2. Misura di partenza | conteggi oltre ai tempi, dati abbondanti, condizioni uguali prima e dopo |
| 3. Cause | come riconoscerle, come correggerle e quali errori evitare per database, rete, avvio e bundle, interfaccia, attese decise da un orologio, carico |
| 4. Report | ordine dei punti e modello di ogni punto |
| 5-7. Correzione, verifica, resoconto | test che contano, confronto dei risultati, tabella prima e dopo con ciò che non è migliorato |

## Quando si usa

- **Da sola.** Claude la carica quando si parla di lentezza, di avvio, di elenchi o query lente, di bundle pesanti, di attese lunghe o di carico.
- **A mano.** `/performance-optimization:performance-optimization`.

Se si chiede un'analisi, si ferma al report. Se si chiede di rendere più veloce qualcosa, passa alle correzioni.

## Installazione

Dal marketplace `lorenzo-plugins`; per proporlo nei progetti e per le sessioni cloud vedi il [README del marketplace](../../README.md#installare).

```bash
claude plugin marketplace add <utente>/<repository>
claude plugin install performance-optimization@lorenzo-plugins
```

Poi si apre una sessione nuova. Per controllare che funzioni: `claude plugin list` elenca `performance-optimization@lorenzo-plugins`.

## Modificare il plugin

- Ogni modifica richiede un aumento di `version` sia in `.claude-plugin/plugin.json` sia nella voce `performance-optimization` del `marketplace.json` alla radice: devono coincidere.
- Prima del commit, dalla radice del marketplace: `claude plugin validate --strict .` e `claude plugin validate --strict plugins/performance-optimization`.
- Per provarlo senza pubblicarlo: `claude --plugin-dir plugins/performance-optimization`.
- Il repository è pubblico: negli esempi niente nomi di progetti, percorsi o dati.
