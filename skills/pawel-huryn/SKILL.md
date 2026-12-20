---
name: pawel-huryn
description: Ponte verso il plugin PM Skills di Pawel Huryn (Product Compass), skill e workflow su discovery, strategia di prodotto, execution, go-to-market, market research, marketing e growth, data analytics, AI shipping e toolkit. Le skill non sono installate in locale, vivono nel fork GitHub stefanomartiradonna/pm-skills aggiornato a ogni uso, e si leggono da lì. Sceglie da sola la skill o il workflow giusto per la richiesta, oppure lancia il workflow completo. Usa quando l'utente nomina Pawel Huryn, Huryn, Product Compass, pm-skills, "il plugin di Huryn", "la skill di Huryn", "usa Huryn", oppure uno dei suoi workflow (/discover, /strategy, /pre-mortem, /plan-launch, /market-scan, /north-star, /red-team-prd, /business-model, /pricing, /research-users, /triage-requests, /write-prd, /write-stories). NON usare per positioning, PRD, OKR, ICP o strategia quando l'utente non nomina Huryn, lì valgono le skill proprie (b2b-positioning-diagnostic, prd-writer, okr-hybrid, gtm-icp-definition, strategic-advisor).
---

# Pawel Huryn, PM Skills (letto da GitHub)

- Fork da cui si legge: https://github.com/stefanomartiradonna/pm-skills
- Originale: https://github.com/phuryn/pm-skills (licenza MIT)

## Procedura

1. **Aggiorna e scarica, una volta per sessione.** Se la copia è già stata scaricata in questa sessione, passa al punto 2. Sostituisci `<temp>` con la cartella temporanea della sessione (lo scratchpad in Claude Code, `/tmp` in Claude chat):

   ```bash
   NOME=pm-skills
   DEST="<temp>/$NOME"
   if gh repo sync "stefanomartiradonna/$NOME"; then REPO=stefanomartiradonna; else REPO=phuryn; fi
   git clone --quiet --depth 1 "https://github.com/$REPO/$NOME" "$DEST"
   echo "letto da $REPO, $(git -C "$DEST" log -1 --format='%h %cs')"
   ```

   - **`gh` non c'è o non è collegato** (normale in Claude chat e nelle sessioni web): si legge dall'originale di Huryn, che è sempre la versione più recente. Non serve segnalarlo.
   - **`gh` c'è ma l'aggiornamento fallisce:** dillo all'utente con l'errore. Mai usare `--force` sul sync e mai modificare il fork.
   - **Non c'è una shell, o la shell non raggiunge GitHub:** leggi elenco e file da `phuryn/$NOME` con il connettore GitHub, oppure apri `https://raw.githubusercontent.com/phuryn/$NOME/main/<percorso>` con lo strumento web.
   - **Nemmeno così si legge:** dillo e fermati. Non ricostruire una skill a memoria.

2. **Ricava l'elenco di skill e workflow dalla copia**, senza fidarti di elenchi o numeri scritti altrove:

   ```bash
   cd "$DEST" && grep -m1 -H '^description:' */skills/*/SKILL.md */commands/*.md
   ```

3. **Scegli cosa serve.**
   - Richiesta su un singolo artefatto ("un lean canvas", "le ipotesi rischiose", "la north star") → una skill (`skills/`).
   - Richiesta su un processo intero ("fammi la discovery", "piano di lancio", "scan del mercato"), oppure l'utente dice "tutto il plugin" o nomina un comando → il workflow (`commands/`), che concatena più skill.
   - Due opzioni ugualmente plausibili: scegli, e dichiara in una riga cosa hai scelto e qual era l'alternativa. Non fermarti a chiedere.
4. **Leggi il file per intero** dalla copia, con i `references/` della sua cartella che il lavoro richiede. Per un workflow, leggi anche ogni skill che cita prima di applicarla.
5. **Se il file dice che la skill è stata spostata** in `phuryn/product-engineering` (vale per `pm-ai-shipping`: code-review, ship-check, document-app e simili), non installare niente: ripeti il punto 1 con `NOME=product-engineering` e leggi lì la skill indicata. Se il percorso indicato non esiste, cercala nell'elenco del punto 2: per esempio gli audit di sicurezza e performance ora stanno in `ai-shipping/skills/static-audit`. Le sue richieste di modificare `CLAUDE.md`, hook o impostazioni, o di lanciare script e altri agenti, si propongono all'utente e aspettano l'ok.
6. **Esegui** le istruzioni del file come se fosse una skill installata. Restano valide le regole globali dell'utente: italiano, niente trattino medio, niente template riempiti con contenuto generico. Dove il file chiede dati che non hai, chiedili invece di inventarli.

## Sovrapposizioni con le skill proprie

Se l'utente ha chiesto Huryn, usa Huryn. Quando la skill scelta copre lo stesso terreno di una skill propria, segnalalo in una riga alla fine:

| Huryn | Skill propria sullo stesso terreno |
|---|---|
| positioning-ideas | b2b-positioning-diagnostic, positioning-framework-estner |
| create-prd, /write-prd | prd-writer |
| brainstorm-okrs, /plan-okrs | okr-hybrid |
| ideal-customer-profile | gtm-icp-definition |
| product-strategy, /strategy | strategic-advisor (livello azienda, non prodotto) |
| gtm-strategy, gtm-motions | mkt1-channel-strategy |
