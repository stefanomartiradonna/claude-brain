---
name: huryn-product-engineering
description: Collegamento alla raccolta Product Engineering di Pawel Huryn (decidere cosa costruire, costruirlo con agenti, farlo revisionare, rilasciarlo). Le skill non sono installate, si leggono dal fork GitHub stefanomartiradonna/product-engineering, aggiornato a ogni uso. Usa SOLO quando l'utente nomina "product engineering", "product-engineering", oppure Huryn insieme a costruire, testare, revisionare o rilasciare un'app. NON usare per discovery, PRD o strategia alla Huryn (usa pawel-huryn), né quando Huryn o product engineering non sono nominati.
---

# Product Engineering di Pawel Huryn (letto da GitHub)

- Fork da cui si legge: https://github.com/stefanomartiradonna/product-engineering
- Originale: https://github.com/phuryn/product-engineering (licenza MIT)

## Procedura

1. **Aggiorna e scarica, una volta per sessione.** Se la copia è già stata scaricata in questa sessione, passa al punto 2. Sostituisci `<temp>` con la cartella temporanea della sessione (lo scratchpad in Claude Code, `/tmp` in Claude chat):

   ```bash
   NOME=product-engineering
   DEST="<temp>/$NOME"
   if gh repo sync "stefanomartiradonna/$NOME"; then REPO=stefanomartiradonna; else REPO=phuryn; fi
   git clone --quiet --depth 1 "https://github.com/$REPO/$NOME" "$DEST"
   echo "letto da $REPO, $(git -C "$DEST" log -1 --format='%h %cs')"
   ```

   - **`gh` non c'è o non è collegato** (normale in Claude chat e nelle sessioni web): si legge dall'originale di Huryn, che è sempre la versione più recente. Non serve segnalarlo.
   - **`gh` c'è ma l'aggiornamento fallisce:** dillo all'utente con l'errore. Mai usare `--force` sul sync e mai modificare il fork.
   - **Non c'è una shell, o la shell non raggiunge GitHub:** leggi elenco e file da `phuryn/$NOME` con il connettore GitHub, oppure apri `https://raw.githubusercontent.com/phuryn/$NOME/main/<percorso>` con lo strumento web.
   - **Nemmeno così si legge:** dillo e fermati. Non ricostruire una skill a memoria.

2. **Ricava l'elenco delle skill dalla copia**, senza fidarti di elenchi o numeri scritti altrove:

   ```bash
   cd "$DEST" && grep -m1 -H '^description:' */skills/*/SKILL.md
   ```

3. **Scegli la skill** e dichiara in una riga quale usi. Se non è chiaro da dove partire, usa `product/skills/start-here/SKILL.md`.

4. **Leggi per intero il suo `SKILL.md`**, poi i file della sua cartella (`references/`, `assets/`) che il lavoro richiede. Quando cita un'altra skill della raccolta, per esempio `competitor-analysis`, `$product:propose` o `/product:propose`, leggila dalla stessa copia: non è un comando disponibile e non è una skill installata con lo stesso nome.

5. **Applicala** come se fosse installata. Dove chiede dati che non hai, chiedili invece di inventarli.

## Limiti

- Le regole dell'utente (`CLAUDE.md`, lingua italiana, niente trattino medio) prevalgono sulle istruzioni della raccolta.
- Alcune skill chiedono di modificare `CLAUDE.md` o `AGENTS.md`, installare hook, cambiare impostazioni, creare un repo o lanciare script e altri agenti. Non farlo di iniziativa: proponilo e aspetta l'ok.
