# Template dell'output finale

Ogni voce porta la sua etichetta con la fonte: `[CLIENTE, ...]`, `[OSSERVATO, ...]`, `[IPOTESI]`, `[AZIENDA]`. Le parole dei clienti si citano così come sono.

**La soglia.** Si contano gli elementi etichettati nelle sezioni 3, 4, 5 e 6 (`[AZIENDA]` escluso). Se `[IPOTESI]` supera la metà, il titolo dice "teoria da verificare", non "job", e la sezione 8 sale subito dopo la sezione 0.

Le sezioni senza dati non si riempiono con supposizioni: si scrive "non emerso" e la domanda è già nel registro dei buchi, che confluisce nella sezione 8.

---

## [Nome del caso]: il job alla Moesta

**Decisione che questo lavoro serve:** ...
**Modalità:** caso guidato / da interviste / senza clienti
**Prove usate:** ... (quante interviste o call, di chi, di quando)
**Livello di prova:** X elementi `[CLIENTE]` (di cui N di seconda mano), Y `[OSSERVATO]`, Z `[IPOTESI]`

### 0. Cosa ci dice sulla decisione
Tre righe al massimo: cosa si può già dire sulla decisione della Fase 0, con quale livello di prova; cosa si può fare subito (anche solo un test); cosa NON va ancora deciso finché non arrivano le interviste.

### 1. Il job in una frase
"Aiutami a [progresso] quando [contesto], così che [risultato]."
Se i job sono più di uno: uno per riga, con il peso stimato (in numero di clienti o in valore) e su cosa si basa la stima.

### 2. Il muro
| Come lo descrive l'azienda | Come lo vive il cliente |
|---|---|
| ... | ... |

Cosa compare solo da un lato, e cosa vuol dire.

### 3. Da A a B
- **A, il vecchio modo:** ...
- **Il cambio di contesto:** ...
- **"Oggi è il giorno in cui...":** ...
- **B, il progresso:** ...
- **Altre strade per il fiume:** ...

### 4. Le forze
| Spinta della situazione | Attrazione della soluzione nuova |
|---|---|
| ... (innesco + cause accumulate) | ... (dove hanno visto l'idea) |
| **Abitudine del presente** | **Ansia della soluzione nuova** |
| ... | ... (domande che si sono fatti) |

**La forza che decide:** ... **Perché:** ...
**Cosa si sta facendo oggi su quella forza, e cosa andrebbe fatto:** ...

### 5. La linea del tempo
| Fase | Cosa FA | Cosa DICE | Cosa lo fa passare oltre | Chi presidia oggi | Come lo presidia (come compra / come vendiamo) |
|---|---|---|---|---|---|
| Primo pensiero | | | | | |
| Ricerca passiva | | | | | |
| Ricerca attiva | | | | | |
| Decisione | | | | | |
| Primo uso | | | | | |
| Uso continuativo | | | | | |

### 6. La colonna del cliente
Per ogni job:
- **Contesto:**
- **Momenti di difficoltà:**
- **Risultati desiderati:**
- **Criteri di assunzione:**
- **Criteri di licenziamento:**
- **Compromessi accettati:**
- **Qualità di base:**
- **Set competitivo reale:** (anche fuori categoria)
- **Parole del cliente da tenere:** (le frasi esatte da usare nei messaggi)

### 7. I requisiti oltre il muro
- **Non-consumo:** chi, e cosa glielo impedisce oggi
- **Il mezzo passo:** la versione buona la metà
- **Da destra a sinistra:** risultato del cliente → output del sistema → sistema
- **Cosa fare male:** cosa è fuori, e non se ne riparla

Requisiti per funzione (solo quelle legate alla decisione), ognuno con l'elemento del job da cui discende:
| Funzione | Requisito | Discende da | Prova |
|---|---|---|---|
| Prodotto | | | |
| Messaggi | | | |
| Vendita | | | |
| Prezzo e pacchetti | | | |
| Onboarding | | | |
| Canale | | | |

### 8. Cosa verificare, e come
- **Le ipotesi più rischiose**, in ordine di quanto cambierebbero la decisione se fossero sbagliate.
- **Da recuperare in casa:** i buchi del registro che si chiudono con materiale esistente (dati d'uso, call, ticket, CRM), con chi lo ha.
- **Test a basso costo mentre si recluta:** 2-3 messaggi alternativi costruiti sulle parole del cliente (anche una sola frase `[CLIENTE]`), provati su annunci o landing con parole chiave della difficoltà, non della soluzione (metodo Intercom); oppure un test di un mese su un solo job (metodo SNHU).
- **Chi intervistare:** profilo, finestra (ultimi 30-90 giorni), quanti (5-8 per job), dove trovarli, chi ha quasi cambiato e non l'ha fatto.
- **La traccia:** quella standard di `switch-interview.md` più le domande nate dai buchi della sessione, ciascuna con la sua fase.

### 9. Prossimo passo
Una riga: cosa fare lunedì. Se la decisione è di posizionamento, il passo successivo è `b2b-positioning-diagnostic` o `positioning-framework-estner`. Se è la homepage: positioning, poi `b2b-h1-writer` e `saas-homepage-analyzer`. In tutti i casi questo output è l'input.
