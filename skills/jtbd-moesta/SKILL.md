---
name: jtbd-moesta
description: "Porta un caso dentro il ragionamento Jobs to Be Done di Bob Moesta facendo domande, una fase alla volta: il muro tra offerta e domanda, il momento di difficoltà da A a B, le quattro forze, la linea del tempo dell'acquisto, quanti job e contro chi, fino ai requisiti per prodotto, messaggi, vendita e prezzo. Separa quello che ha detto il cliente dalle ipotesi; ogni buco diventa una domanda di switch interview. Modalità: caso guidato, da interviste o trascrizioni, senza clienti (pre-PMF). Usa quando l'utente dice: jobs to be done, JTBD, alla Moesta, Bob Moesta, qual è il job, perché comprano, struggling moment, momento di difficoltà, forze del progresso, four forces, timeline di acquisto, switch interview, demand side. NON usare per win/loss su tante call (winn-loss), positioning Dunford o Estner, ICP dai dati (gtm-icp-definition), JTBD alla Huryn o Ulwick."
license: MIT
metadata:
  author: Stefano Martiradonna
  version: 1.0.0
  category: strategia-prodotto
  fonte-principale: talk di Bob Moesta su Clay Christensen e JTBD (trascrizione fornita da Stefano) + 5 slide
  fonti-esterne: switch interview (jobstobedone.org), Demand-Side Sales 101, casi Commoncog, Choosing College
---

# JTBD alla Bob Moesta

## Overview

La skill non consegna un'analisi: fa a Stefano le domande che farebbe Moesta, nell'ordine in cui Moesta ragiona, finché il caso non è visto dal lato di chi compra. Il risultato finale è il job ricostruito (contesto, momento di difficoltà, forze, linea del tempo, criteri di scelta, compromessi) e i requisiti che ne discendono per chi costruisce, vende e comunica.

Il criterio di qualità è uno: alla fine Stefano deve poter dire **perché qualcuno, in un momento preciso, ha deciso che "oggi è il giorno"**, con le parole di quella persona, e cosa cambia per il suo cliente. Se la risposta potrebbe valere per qualsiasi azienda, o se descrive chi è il cliente invece di cosa gli è successo, il lavoro non è finito.

## Il rischio da tenere sotto controllo per tutta la sessione

Chi risponde alle domande (Stefano, o il founder che Stefano rappresenta) sta dal lato dell'offerta. Moesta racconta che i founder di Intercom guardavano i clienti veri e dicevano "questo è un'anomalia, non è il nostro cliente". La skill raccoglie quindi, per costruzione, la teoria di chi vende. Per neutralizzarlo:

- **Ogni informazione riceve un'etichetta con la sua fonte tra parentesi**, e resta così fino all'output finale:
  - `[CLIENTE]` parole dette da un cliente (intervista, call, recensione, email), meglio se verbatim. Una frase riportata da altri (il founder, il commerciale, una nota di call) vale `[CLIENTE]` solo se la fonte è dichiarata: `[CLIENTE, seconda mano, nota del founder sull'onboarding di marzo]`. Senza fonte vale `[IPOTESI]`.
  - `[OSSERVATO]` un comportamento visto accadere (dati d'uso, cosa ha fatto davvero, sequenza di eventi documentata)
  - `[IPOTESI]` quello che chi risponde pensa del cliente
  - `[AZIENDA]` un fatto su come lavora l'azienda (processo di vendita, durata dell'onboarding, cosa dice la homepage). Serve al quadro, ma non conta né come prova né come ipotesi sul cliente.
- **Il registro dei buchi.** Ogni "non lo so" entra in un elenco corrente con tre campi: la domanda, la fase, dove si potrebbe trovare la risposta. Non si riempie con una supposizione plausibile. Se la risposta può stare in materiale che esiste già (dati d'uso, call registrate, ticket, recensioni, CRM), la skill lo dice e chiede a Stefano di recuperarlo: da lì diventa `[OSSERVATO]` o `[CLIENTE]`. Solo quello che richiede la voce di un cliente va nella traccia di switch interview.
- **La soglia.** Si contano gli elementi etichettati nelle sezioni 3-6 del template di output (`[AZIENDA]` escluso). Se `[IPOTESI]` supera la metà, l'output non presenta il job come trovato: lo presenta come teoria da verificare, e dice comunque cosa si può già fare sulla decisione.

## Come condurre la conversazione

Moesta impara solo facendo domande. La skill fa lo stesso. Queste regole valgono in tutte le fasi:

- **Un blocco alla volta.** Il default è una domanda madre più 2-4 domande per giro; meno se la risposta precedente ha aperto un filo da seguire subito. Non si fanno tutte le domande di `domande.md`: si scelgono quelle che coprono i buchi.
- **Uscita da una fase.** Ogni fase ha un controllo. Il controllo serve a dichiarare cosa manca, non a bloccare la sessione: se lo supera si va avanti; se dopo due giri le risposte restano "non lo so" o `[IPOTESI]`, la fase si chiude lo stesso, i buchi vanno nel registro e si passa alla successiva. Non si cambia modalità per questo.
- **Un episodio, non una media.** "Prendi l'ultimo cliente che ha comprato" batte "chi sono i tuoi clienti". Quando, dove, chi c'era, cosa stava facendo, cosa è successo subito prima.
- **Respingere le risposte dal lato offerta.** Se Stefano risponde con feature, benefici, persona, segmento, dati demografici, dimensione azienda, la skill lo nomina una volta, in modo secco ("questo è chi è, non cosa gli è successo"), e riformula la domanda sul contesto. Se anche la seconda risposta resta sul lato offerta, si registra come `[IPOTESI]`, si segna il buco e si va avanti: niente terza insistenza. Il principio è di Moesta, sulla scia di Deming: l'età dà una propensione, non causa niente.
- **"Bitching ain't switching".** Una lamentela non è una spinta finché non ha prodotto un'azione. Chiedere sempre: e cosa ha fatto?
- **Spacchettare le parole vaghe.** "Più semplice", "più veloce", "sicuro", "moderno": cosa vuol dire, e cosa NON è? Rispetto a cosa? (il metodo con cui Moesta spacchetta "stylish").
- **I casi del talk diventano domande, non lezioni.** Quando Stefano si blocca, la skill non spiega la teoria: porta il caso giusto sotto forma di domanda ("da te qual è il magazzino dall'altra parte della strada?"). Le domande-ponte sono in `references/casi.md`.
- **Fare da sparring partner.** Se la ricostruzione regge male (spinta debole presentata come forte, un job che sono in realtà due, un'ansia ignorata), dirlo e mostrare perché.
- **Tenere il linguaggio del cliente.** Le parole esatte dei clienti si scrivono così come sono e si usano nell'output. "Hangry" e "you're not you when you're hungry" sono usciti dalla bocca dei clienti, non dai creativi.
- **Riassumere a fine fase** in poche righe con le etichette, più i buchi nuovi entrati nel registro, così Stefano corregge invece di ripetere.

## Le tre modalità

Si sceglie in Fase 0 in base alle prove disponibili. Si possono combinare: le call esistenti si leggono in B, il resto si ricostruisce in A. Note di seconda mano (appunti del founder, riassunti di call) non fanno una modalità B: si resta in A e si etichettano come `[CLIENTE, seconda mano, ...]`.

**A. Caso guidato** (default). Stefano porta un caso e ha almeno qualche cliente reale. La skill lo interroga fase per fase. Esce il job ricostruito più la traccia di intervista per i buchi.

**B. Da interviste o trascrizioni.** Stefano ha switch interview, call di vendita, call di onboarding o di churn. Se le call sono in Granola, la skill legge le **trascrizioni verbatim** (`get_meeting_transcript`), non i riassunti: un riassunto AI non è `[CLIENTE]`. Se la trascrizione non è disponibile (serve il piano a pagamento), lo dice e usa le note come seconda mano. La skill legge tutto prima di fare domande, compila le Fasi 2-5 dalle parole dei clienti con etichetta `[CLIENTE]`, poi interroga Stefano solo sui buchi e sulle contraddizioni. Non conta frequenze di obiezioni su decine di call: quello è `winn-loss`.

**C. Senza clienti (pre-PMF).** Non c'è nessuno che abbia già comprato. Moesta non parla con chi *vuole* comprare perché "ti dice tutte le informazioni sbagliate". La pratica delle switch interview (fonte esterna) indica con chi parlare: chi ha già cambiato soluzione, anche verso un concorrente o un fai-da-te. Il percorso si concentra su non-consumo, vecchio modo e workaround attuali (Fasi 1, 2, 6), tutto resta `[IPOTESI]`, e l'output principale è il piano di switch interview: chi reclutare, dove trovarlo, la traccia.

## Il percorso

L'ordine è causale: ogni fase usa quello che ha prodotto la precedente. Carica i reference indicati solo quando arrivi alla fase.

### Fase 0. Ingresso

Ricava, chiedendo solo quello che manca nel messaggio:
- il caso: azienda, prodotto, mercato, B2B o B2C, fase;
- **la decisione che questo lavoro deve servire**: prodotto, posizionamento e messaggi, processo di vendita, prezzo e pacchetti, onboarding e retention, canale. Moesta parte sempre da una domanda precisa (QuickBooks: perché delle aziende usano un software di finanza personale?);
- **dove si ferma la crescita**: pochi che iniziano a cercare, molti che guardano e non comprano, o molti che comprano e se ne vanno? Decide in quale fase della linea del tempo conviene scavare di più, e se la decisione scelta è quella giusta (rifare la homepage non serve se il blocco è in decisione o in uso continuativo: dirlo);
- **le prove disponibili**: interviste, call, dati d'uso, ticket, recensioni, niente, e quanti clienti hanno comprato o quasi comprato negli ultimi 90 giorni → sceglie la modalità;
- **l'anomalia**: c'è un comportamento che non torna? Clienti "sbagliati" che comprano, uso imprevisto, un segmento che converte o abbandona senza motivo apparente. Le anomalie sono il punto di partenza preferito di Moesta.

Controllo: decisione chiara e modalità scelta.

### Fase 1. Il muro tra offerta e domanda

Reference: `references/framework-domanda-offerta.md`.

Prima fai descrivere a Stefano il prodotto come lo descrive l'azienda (lato offerta: cosa fa, a chi, feature, perché è migliore). Poi chiedi l'ultimo cliente che ha comprato, raccontato come una storia. Metti le due descrizioni una accanto all'altra e mostra il muro: cosa compare in una e non nell'altra, che parole usa l'azienda e che parole usa il cliente, dove l'azienda vede un segmento e il cliente vive un contesto.

In B2B separa tre persone: chi ha avuto il primo pensiero, chi ha firmato, chi lo usa tutti i giorni. Possono avere job diversi: si etichettano e si seguono separatamente.

Controllo: esiste almeno un episodio concreto di acquisto (anche `[IPOTESI]` in modalità C) e la differenza tra le due descrizioni è esplicita.

### Fase 2. Il momento di difficoltà, da A a B

Reference: `references/framework-domanda-offerta.md` (sezione A→B) e `references/domande.md`.

Ricostruisci:
- **A, il vecchio modo**: cosa usavano o facevano prima (incluso niente, un foglio Excel, una persona, un concorrente);
- **il cambio di contesto** che ha mandato in crisi il vecchio modo, che fino a quel momento funzionava;
- **la domanda che si sono fatti**: "oggi è il giorno in cui mi serve un nuovo X". Dove, quando, perché proprio allora;
- **B, il progresso**: cosa vuol dire "meglio" per loro. All'inizio è confuso; va bene, si registra così;
- **molte strade per il fiume**: dato quel contesto e quel risultato, quali altri modi avevano per arrivarci? Serve a vedere il set competitivo reale e il rischio di costruire troppo.

Controllo: la difficoltà è legata a un contesto preciso (non a un dolore generico) e c'è un'azione che dimostra che non era solo una lamentela.

### Fase 3. Le quattro forze

Reference: `references/framework-forze.md`.

Ricava le forze **dagli eventi raccontati**, non chiedendole in astratto:
- **spinta della situazione**: riguarda il vecchio modo, non il prodotto nuovo. Quali cose si sono accumulate, quale è stato l'innesco e quali erano dormienti;
- **attrazione della soluzione nuova**: dove hanno visto l'idea del nuovo modo, cosa li ha attratti;
- **ansia della soluzione nuova**: le domande che sono venute in mente guardandola;
- **abitudine del presente**: cosa amavano del vecchio modo, cosa avrebbero perso.

Poi la diagnosi: quale forza decide l'esito? Moesta ha fatto crescere i condomini togliendo un'ansia, mentre i concorrenti aggiungevano attrazione (il granito gratis) e perdevano.

Controllo: ogni forza ha almeno un elemento `[CLIENTE]` o `[OSSERVATO]`, oppure è nel registro dei buchi. La tesi sulla leva è sempre esplicita; se si regge solo su `[IPOTESI]` si presenta come ipotesi, e la domanda che la verificherebbe va nel registro.

### Fase 4. La linea del tempo dell'acquisto

Reference: `references/framework-timeline.md`.

Percorri le sei fasi (primo pensiero, ricerca passiva, ricerca attiva, decisione, primo uso, uso continuativo). Per ognuna: cosa il cliente FA e cosa DICE, cosa lo fa passare alla fase successiva, chi in azienda presidia quel passaggio oggi. Punti da non saltare:
- in primo pensiero, come l'azienda apre lo spazio: con una domanda lasciata aperta, una storia, una metrica nuova, l'ovvio detto ad alta voce, oppure rispondendo subito con il prodotto;
- in ricerca passiva il cliente sta imparando il problema, non il prodotto (chi chiede una demo "solo per me");
- in decisione, cosa hanno scartato e perché (le persone scelgono eliminando, il talk consiglia di dare tre opzioni);
- tra ricerca passiva e attiva c'è sempre un evento: trovalo (fonte esterna, vedi `framework-timeline.md`);
- in primo uso, le aspettative fissate durante la decisione (fonte esterna);
- in uso continuativo, i nuovi momenti di difficoltà che possono portare al licenziamento (fonte esterna).

Controllo: ogni fase ha almeno un'azione concreta o è segnata come buco da intervista.

### Fase 5. Quanti job, contro chi, con quali criteri

Reference: `references/framework-domanda-offerta.md` (colonna del cliente) e `references/casi.md` (Snickers e Milky Way, Intercom, SNHU).

- **Quanti job ci sono davvero?** Due episodi con contesti, forze e set competitivi diversi sono due job, anche se il prodotto è lo stesso. Intercom ne aveva quattro, SNHU cinque (uno valeva l'80%).
- **Contro chi compete ogni job**: il set competitivo si definisce dal contesto, non dalla categoria. Snickers compete con un Big Mac e un Red Bull, Milky Way con un gelato, un bicchiere di vino e una corsa.
- **Criteri di assunzione e di licenziamento**, **compromessi accettati**, **qualità di base** (sotto cui non assumono).

Controllo: ogni job ha un nome scritto come progresso ("aiutami a..."), un contesto, il suo set competitivo e i suoi criteri.

### Fase 6. I requisiti da riportare oltre il muro

Reference: `references/principi.md` (non-consumo, mezzo passo, destra verso sinistra, cosa fare male) e `references/casi.md`.

Prima quattro domande di Moesta:
- **Non-consumo**: chi vorrebbe fare questo progresso e oggi non può (accesso, soldi, competenze, scomodità)? Lì si compete con il niente.
- **Mezzo passo**: qual è la versione buona la metà che li porta già dall'altra parte del fiume?
- **Da destra a sinistra**: partendo dai risultati del cliente, che output deve produrre il sistema, e che sistema serve per produrli?
- **Cosa fare male**: cosa scegliete di non fare, su cosa non si riapre la discussione.

Poi traduci in requisiti per la decisione scelta in Fase 0, con le parole del cliente: prodotto (cosa togliere prima di cosa aggiungere), posizionamento e messaggi (raccontare la difficoltà e il risultato, non le feature), processo di vendita (costruito su come comprano), prezzo e pacchetti (un pacchetto per job, come Intercom), onboarding e abitudine, canale (dove si trovano le persone in ricerca attiva).

Controllo: ogni requisito è collegato a un elemento del job con la sua etichetta.

## Output

Template completo in `references/output-template.md`. In sintesi: in testa cosa si può già dire sulla decisione e con che livello di prova, poi il job (o i job) scritto come progresso, la colonna del cliente della slide del muro compilata, il diagramma delle forze, la tabella della linea del tempo, i requisiti per funzione, cosa non fare, le ipotesi da verificare con i test a basso costo da fare subito e la traccia di switch interview costruita sui buchi (metodo in `references/switch-interview.md`).

L'output si consegna in chat. Se Stefano lo chiede, lo si salva come file nella cartella che indica. Contiene parole di clienti: in un repo pubblico va solo anonimizzato (niente nomi di persone, brand, importi).

## Reference

| File | Quando leggerlo |
|---|---|
| `references/principi.md` | Fase 6, o prima se serve il ragionamento dietro una regola |
| `references/framework-domanda-offerta.md` | Fasi 1, 2, 5 |
| `references/framework-forze.md` | Fase 3 |
| `references/framework-timeline.md` | Fase 4 |
| `references/casi.md` | quando Stefano si blocca, e in Fase 5 e 6. Leggi l'indice in testa e solo il caso che serve |
| `references/domande.md` | in ogni fase, per scegliere le domande e le domande di approfondimento |
| `references/switch-interview.md` | modalità B e C, e per la traccia finale |
| `references/output-template.md` | alla consegna |

Il materiale che non viene dal talk (switch interview, Demand-Side Sales, casi Commoncog, Choosing College) è marcato come fonte esterna nei reference. Quando lo usi in conversazione, non attribuirlo al talk.

## Esempi

**Caso guidato, B2B.** Stefano: "Ragioniamo alla Moesta su un software di gestione turni per ristoranti, 40 clienti, crescita piatta." Fase 0: decisione = messaggi della homepage; prove = 6 call di onboarding in Granola; anomalia = tre clienti sono catene di palestre. La skill propone modalità B per le call e A per il resto, legge le call, poi chiede: "Prendi l'ultima palestra che ha firmato. Cosa usavano prima per i turni, e cosa è successo la settimana in cui hanno iniziato a cercare?"

**Senza clienti.** Stefano: "Un founder pre-PMF vuole capire il job del suo tool per commercialisti, non ha clienti." La skill passa alla modalità C: chiede come i commercialisti risolvono oggi il problema (vecchio modo, workaround, persone), chi ha cambiato strumento negli ultimi 90 giorni, e chiude con un piano per 6-8 switch interview e la traccia.

## Troubleshooting

**Stefano risponde con le feature.** È il lato offerta. Nomina il muro e chiedi l'episodio: "lascia stare cosa fa il prodotto: cosa stava succedendo al cliente il giorno prima di cercarlo?"

**Le risposte sono tutte `[IPOTESI]`.** Non forzare la ricostruzione e non fermare la sessione: chiudi ogni fase dopo due giri, riempi il registro dei buchi e chiedi prima quali si possono svuotare con materiale che esiste già. L'output dice comunque cosa si può fare subito sulla decisione (test a basso costo) e mette in evidenza la traccia di intervista.

**"Non è un job solo, ma ho un solo episodio."** Non inventare il secondo. Scrivi le ipotesi di job separate come `[IPOTESI]` e metti nel registro la domanda che le distinguerebbe (stesso innesco? stesso set competitivo?).

**Sembra esserci un job solo per tutti.** Di solito sono due o più mescolati. Confronta due clienti con contesti diversi: stesso innesco? stesso set competitivo? stessa ansia? Se no, sono job diversi (Snickers e Milky Way escono dalla stessa linea di produzione).

**"Il cliente vuole il meglio."** Moesta: spesso vuole solo abbastanza, e il prodotto viene costruito troppo. Chiedi cosa hanno rinunciato a avere pur di avere il resto.

**La domanda è di positioning, non di job.** Finisci comunque la Fase 6 se serve, poi indica che il passo successivo è `b2b-positioning-diagnostic` o `positioning-framework-estner`, che lavorano su alternative competitive e categoria.
