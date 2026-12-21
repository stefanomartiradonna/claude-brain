# Watchlist del cockpit: autori e temi

Configurazione della parte autori del cockpit (Fase 5 di `../SKILL.md`). Per cambiare chi si legge o
quali temi si cercano si modifica questo file, non la skill.

Ultima revisione: 2026-12-21. Su richiesta di Stefano tolti Connor MacDonald, Rand Fishkin, Category Pirates, Michelle Wiles, Matt Bertulli e Will Poskett; aggiunti gli 8 più attivi e leggibili gratis tra 12 candidati (tabella in "Candidati misurati il 2026-12-21"): Zeihan, Thompson, Karten, Hagens, Scanlon, Estreitinho, Filby, Edwards. GOOD THINKING (Danton e Ludwig) resta come nona, solo newsletter, per scelta di Stefano anche se fuori dagli 8. Prima, 2026-11-16. Newsletter di Dunford, Wiles e Segal tenute [tenuto] su richiesta di Stefano. Esclusi su richiesta di Stefano i canali X di April Dunford, Jamie Smith ed Emma Stratton (inattivi). Stato di verifica aggiornato per gli URL aperti nel run del 16/11 (Wiles LinkedIn, X di Dunford, Smith e Stratton, LinkedIn di Smith, Stratton e Fishkin); note su feed YouTube e Short aggiornate dopo le modifiche a `scan_esterno.py`. Nessun autore aggiunto o tolto. Prima, 2026-11-14. Aggiunto il canale YouTube Category Pirates su richiesta di Stefano (fonte
per novità tech e angoli sulle notizie). Prima, 2026-11-13: unite due revisioni fatte in parallelo. Del 11/11: Rand Fishkin e Sjeel
Koster aggiunti, Michelle Wiles solo con la newsletter Brand Futures, URL di tutti i canali forniti da
Stefano. Del 13/11: colonna YouTube e sezione parole chiave YouTube; Jared Waxman rimosso su richiesta di
Stefano; aggiunti Brooke Yoakam, Will Poskett, Ana Andjelic, Jasmine Bina su richiesta diretta di Stefano;
April Dunford e Pierre Herubel esclusi da YouTube (la prima non pubblica più lì, il secondo è fermo e
tratta LinkedIn); canale di Maja Voje corretto in @gtmstrategist; agganciate al feed le newsletter di
Maja Voje, April Dunford, Alex Estner e Fletch PMM; Matt Bertulli senza YouTube. Prima, 2026-11-09:
Douwe Wester rimosso su richiesta di Stefano, nessun post nella finestra in 6 cicli su 8. Prima ancora,
2026-11-08: 8 nuovi autori multi-canale aggiunti su richiesta diretta di Stefano, poi Emily Segal/Nemesis
con Instagram come quarto canale.

---

## Autori: fino a cinque canali quando esistono

LinkedIn, newsletter/Substack propria, X, YouTube, Instagram (quest'ultimo solo per chi lo usa come
canale primario). Non tutti hanno tutti i canali. Instagram è il canale più difficile da leggere senza
login (più ancora di X): aspettati dato parziale di default, non solo in caso di guasto.

Livelli di verifica usati nelle celle:

- **verificato**: pagina aperta e letta il 2026-11-13.
- **indicato da Stefano**: handle fornito da lui; l'esistenza del canale è stata verificata aprendo la pagina. Cosa pubblica e con che frequenza non è stato verificato.
- **non verificato**: URL trovato tramite una fonte terza, non caricato o letto direttamente. Va ri-controllato quando il cockpit ha accesso a un browser.
- **non trovato**: ricerca senza esito. È un risultato inconclusivo, non prova che il canale non esista.
- **non cercato**: la ricerca non è stata fatta.
- Cella con "—": nessun dato, nessuna decisione presa.

**Convenzioni lette dallo script `scan_esterno.py`** (se le rompi, lo script si ferma e lo dice, non salta righe in silenzio):

- Una cella di canale viene letta solo se **inizia con un URL** (o, per X, con un @handle). Qualunque altra cosa ("—", "non trovato", "escluso", "nessun canale") vuol dire che quel canale non si legge. Per escludere un canale basta far iniziare la cella con "escluso".
- La cella YouTube deve contenere `ID UC...` (l'ID del canale, 24 caratteri): da lì lo script costruisce il feed.
- Il marcatore `[tenuto]` in una cella dice che hai deciso di tenere un canale fermo: lo script lo segnala ma smette di proporne l'uscita.
- Una tabella con prima colonna "Autore" e una con prima colonna "Tema". Niente caratteri `|` dentro le celle.

| Autore | LinkedIn | Newsletter/Substack | X | YouTube | Instagram | Focus | Perché è in lista |
|---|---|---|---|---|---|---|---|
| Maja Voje | https://www.linkedin.com/in/majavoje/ | https://gtmstrategist.substack.com ("GTM Strategist"; il feed risponde, verificato il 2026-11-13; la newsletter è citata nella descrizione del suo canale YouTube) | — | https://www.youtube.com/@gtmstrategist (canale "Maja Voje", ID UCIdvWmX_Lcmhuj22e2jy5Lg; indicato da Stefano, esistenza verificata). Il canale `@MajaVoje` (ID UCan262LlbeETYgrWi5VLUzg) esiste ma il suo feed non contiene video: non va monitorato | — | GTM strategy, early stage | Segmento vicino; pattern hook + framework |
| April Dunford | https://www.linkedin.com/in/aprildunford/ | https://aprildunford.substack.com (il feed risponde, verificato il 2026-11-13; ultimo post 2026-09-03). [tenuto] Tenuta su richiesta di Stefano (2026-11-16) anche se ferma da oltre 8 settimane. | escluso su richiesta di Stefano (2026-11-16): https://twitter.com/aprildunford, account suo ma la bio dice che non è attiva su X e rimanda a LinkedIn | escluso su richiesta di Stefano (non pubblica più lì). Il canale del podcast esiste: https://www.youtube.com/@positioningshow (verificato, non monitorato) | — | Positioning B2B, architetture multi-product | Fonte primaria del metodo (Obviously Awesome); il pillar architetture deriva da lei |
| Alex Estner | https://www.linkedin.com/in/alexander-estner/ | https://www.mrrunlocked.com (pubblicazione "MRR Unlocked"; il feed risponde, verificato il 2026-11-13; profilo Substack: https://substack.com/@mrrunlocked) | — | non trovato | — | GTM execution, anchor framework | Fonte del framework anchor; reframe diagnostico |
| Rob Kaminski | https://www.linkedin.com/in/heyrobk/ | — (la newsletter di Fletch PMM si legge una volta sola, nella riga di Anthony Pierri) | — | non trovato | — | Positioning & messaging B2B (Fletch) | Fonte del framework H1/homepage; contenuti visual |
| Anthony Pierri | https://www.linkedin.com/in/anthonypierri/ | https://fletchpmm.substack.com ("The Fletch Newsletter", di Fletch PMM; il feed risponde, verificato il 2026-11-13; profilo Substack personale: https://substack.com/@fletchpmm, non verificato) | — | non trovato | — | Homepage messaging B2B (Fletch) | Fonte H1; registro sarcastico su AI hype |
| Pierre Herubel | https://www.linkedin.com/in/pierre-herubel-540b3949/ | https://pierreherubel.substack.com (verificato; la pagina indica oltre 35.000 iscritti) | — | escluso su richiesta di Stefano (2026-11-13): ultimo video 3 settembre 2026, titoli recenti su crescita LinkedIn. Il canale esiste: https://www.youtube.com/@pierreherubel9492 (ID UCSM7lBFL2PVPHaKbO40NKmQ), non monitorato | — | Content strategy B2B | Pattern di struttura post + caroselli; engagement alto |
| Jamie Smith (Customer Futures) | https://www.linkedin.com/in/jamiedsmith/ (verificato il 2026-11-16, pubblica ogni settimana) | https://www.customerfutures.com | escluso su richiesta di Stefano (2026-11-16): @jamiedsmith, account suo ma fermo al luglio 2023 | non trovato | — | Customer experience nell'era degli agenti AI | Conferma diretta di B2 (il POV resta l'unica cosa scarsa quando l'esecuzione si azzera) applicata agli agenti AI, dominio ancora scoperto nel B2B SaaS italiano |
| Kira Klaas | https://www.linkedin.com/in/kirstenklaas/ | https://kiraklaas.substack.com (profilo: https://substack.com/@kiraklaas; il feed risponde, verificato il 2026-11-13) | — (nessuna presenza rilevata) | non trovato | — | Brand strategy (ex Notion, Brex, Gusto) | Attacca "demand gen = performance" mancando la causa a monte: stesso bersaglio della critica A1 al GTM engineering |
| Emma Stratton (Punchy) | https://www.linkedin.com/in/emma-stratton-punchy/ (verificato il 2026-11-16) | escluso su indicazione di Stefano (2026-11-13): il feed di punchy.co/blog è fermo a marzo 2023 e il canale vero è YouTube. Blog: https://punchy.co/blog, non monitorato | escluso su richiesta di Stefano (2026-11-16): https://twitter.com/EmmaStratton_1, account suo ma fermo al novembre 2022 | https://www.youtube.com/@PunchyMessaging (canale "Punchy, Messaging for B2B Tech", ID UCqnBHzXrKlXrgI7tuD6l24w; indicato da Stefano, che lo dà attivo con circa 2 uscite al mese; feed verificato il 2026-11-13: video brevi quasi ogni giorno dal 12 al 23 ottobre, l'ultimo il 2026-10-23) | — | Messaging/positioning B2B tech | "Tech Talk" come sintomo di tesi di prodotto mai presa; aggancia pillar C e la regola anti "AI-powered" |
| Karo (Karolina Zieminski) | https://www.linkedin.com/in/zieminski/ | https://karozieminski.substack.com (profilo: https://substack.com/@karozieminski; il feed risponde, verificato il 2026-11-13) | — (non trovato) | non trovato | — | AI product/builder, alfabetizzazione AI | Tema distribuzione/AI search trasferibile al proprio funnel hub&spoke; pubblico individual builder, non team B2B |
| Emily Segal (Nemesis) | https://www.linkedin.com/in/emily-segal-0b272925/ | https://nemesisglobal.substack.com/ (ultimo post 2026-07-06). [tenuto] Tenuta su richiesta di Stefano (2026-11-16) anche se ferma da oltre 8 settimane. | https://x.com/khole_emily | non trovato | https://www.instagram.com/nemesis.global/ (collettivo) e https://www.instagram.com/nemesis_emily/ (personale, trovato il 11/11) | Trend forecasting e brand strategy (co-fondatrice K-HOLE, coniò "normcore"; oggi Nemesis, consulenza/think tank Berlino-Helsinki-NY) | Instagram è il suo canale primario per esplicita indicazione di Stefano; Nemesis legge cultura e segnali di mercato prima che diventino mainstream, materiale di cross-pollination per Brand Culture B2C/How Small Brands Grow più che per il B2B SaaS diretto |
| Sjeel Koster | https://www.linkedin.com/in/sjeel-koster | https://fractionalsjeel.substack.com (Fractional Sjeel; profilo: https://substack.com/@fractionalsjeel; il feed risponde, verificato il 2026-11-13) | — | — (non cercato) | — | Fractional CMO B2B (Series A-C), ex Lightspeed, EVBox; scrive di fractional, rapporto marketing-sales, agenzie | Aggiunta da Stefano il 2026-11-11. Peer diretto: stesso mestiere (fractional), stesso pubblico di founder B2B; materiale per Personal Brand e Offer (come ci si posiziona, si prezza e si riempie la pipeline da fractional) |
| Brooke Yoakam (The Brand Blueprint) | — (non cercato) | https://thebrandblueprint.substack.com (verificato; la pagina indica oltre 4.000 iscritti) | non trovato | non trovato | — | Brand & Marketing Strategy Breakdowns (dalla descrizione della newsletter) | Aggiunta su richiesta diretta di Stefano il 2026-11-13. Motivazione editoriale da compilare. Il suo canale forte sembra TikTok (`@thebrandblueprint`, circa 60K secondo CreatorDB, non verificato): non monitorato, canale escluso dallo scope |
| Ana Andjelic | — (non cercato) | https://andjelicaaa.substack.com ("The Sociology of Business", in gran parte a pagamento con anteprima; visto nei risultati di ricerca, non caricato direttamente) | profilo citato in un suo post del 2024 (insieme a Instagram e Threads), handle non recuperato | https://www.youtube.com/@andjelic (canale "Ana Andjelic", ID UCz-F96DS7h6EDjG8yvdYnZQ; indicato da Stefano, esistenza verificata). Ultimo video 20 agosto 2026, fermo da 12 settimane al 2026-11-13. [tenuto] Tenuta su YouTube su richiesta di Stefano: dovrebbe ripartire con una nuova serie di Hitmakers (da confermare) | — | Sociologia del business, brand e cultura | Aggiunta su richiesta diretta di Stefano il 2026-11-13. Podcast Hitmakers (con Lee Maschmeyer) non monitorato; le descrizioni degli episodi rimandano a YouTube ma l'URL non è stato recuperato |
| Jasmine Bina | — (non cercato) | https://conceptbureau.substack.com ("Concept Bureau", verificato; la pagina indica oltre 29.000 iscritti). Handle Substack `@jasminebina`, non verificato | non trovato | https://www.youtube.com/@jasmine_bina (canale "Jasmine Bina", ID UCSYRrZ5wbufE8vOmsHuBVUA; indicato da Stefano, esistenza verificata) | — | Cultural futurist; CEO di Concept Bureau e cofondatrice di Exposure Therapy (dalla bio del canale) | Aggiunta su richiesta diretta di Stefano il 2026-11-13. Motivazione editoriale da compilare |
| Peter Zeihan | https://www.linkedin.com/in/peterzeihan/ (misurato il 2026-12-21, ultimi 20 giorni: almeno 20 post) | https://zeihan.com (newsletter quasi quotidiana, il feed risponde; testo intero gratis con una settimana di ritardo rispetto a Patreon) | https://x.com/PeterZeihan (misurato il 2026-12-21, ultimi 20 giorni: 24 post) | non monitorato: https://www.youtube.com/@ZeihanonGeopolitics, stessi video della newsletter | https://www.instagram.com/zeihanongeopolitics/ (misurato il 2026-12-21, ultimi 20 giorni: 19 post) | Geopolitica, energia, demografia, commercio globale | Scelto da Stefano il 2026-12-21 tra 12 candidati per attività leggibile gratis. I social ripropongono in gran parte i pezzi della newsletter: leggere prima quella, sui social cercare solo ciò che manca. Fuori dal positioning: serve come contesto di mercato per la Lista A |
| Derek Thompson | escluso: https://www.linkedin.com/in/derek-thompson-b2253549, solo ripubblicazioni negli ultimi 20 giorni (misurato il 2026-12-21, ultimi 20 giorni: 0 post suoi) | https://www.derekthompson.org (il feed risponde; circa un pezzo a settimana, in parte a pagamento con anteprima) | https://x.com/DKThomp (misurato il 2026-12-21, ultimi 20 giorni: 59 post; molto sport e cronaca, tenere solo economia, AI e lavoro) | — (non cercato) | escluso: https://www.instagram.com/dkthomp/, quasi fermo (misurato il 2026-12-21, ultimi 20 giorni: 1 post, di altri) | Economia, AI, lavoro, cultura (coautore di Abundance, podcast Plain English) | Scelto da Stefano il 2026-12-21 tra 12 candidati per attività leggibile gratis. Utile per la Lista A su AI e mercato |
| Rachel Karten (Link in Bio) | https://www.linkedin.com/in/rachelkarten/ (misurato il 2026-12-21, ultimi 20 giorni: 8 post) | https://www.linkinbio.news (il feed risponde; circa due numeri a settimana, uno libero e uno a pagamento con anteprima; milkkarten.net rimanda qui) | https://x.com/milkkarten (misurato il 2026-12-21, ultimi 20 giorni: 27 post) | — (non cercato) | escluso: https://www.instagram.com/milkkarten/, quasi fermo (misurato il 2026-12-21, ultimi 20 giorni: 1 post) | Social media per i brand: formati, algoritmi, dati sul mestiere | Scelto da Stefano il 2026-12-21 tra 12 candidati per attività leggibile gratis. Utile per la distribuzione: dati e casi su come lavorano i social dei brand |
| Nate Hagens (The Great Simplification) | https://www.linkedin.com/in/nate-hagens-004810b/ (misurato il 2026-12-21, ultimi 20 giorni: 8 post) | https://natehagens.substack.com (il feed risponde; circa tre uscite a settimana, tutte libere: saggi lunghi e note agli episodi) | https://x.com/NJHagens (misurato il 2026-12-21, ultimi 20 giorni: 8 post) | non monitorato: https://www.youtube.com/@thegreatsimplification, le puntate sono già nella newsletter | https://www.instagram.com/natehagens/ (misurato il 2026-12-21, ultimi 20 giorni: 14 post) | Energia, ecologia, sistemi, limiti della crescita | Scelto da Stefano il 2026-12-21 tra 12 candidati per attività leggibile gratis. Lontano dal B2B: possibile parallelo con crescita per accumulo e scelta di togliere, da provare |
| Kyla Scanlon | https://www.linkedin.com/in/kylascanlon/ (misurato il 2026-12-21, ultimi 20 giorni: 11 post) | https://kyla.substack.com (il feed risponde, pezzi liberi; ultimo 2026-11-19) | https://x.com/kylascan (misurato il 2026-12-21, ultimi 20 giorni: 8 post) | non monitorato: https://www.youtube.com/@KylaScanlon | https://www.instagram.com/kylascan/ (misurato il 2026-12-21, ultimi 20 giorni: 15 post, riepiloghi quotidiani di economia) | Economia spiegata, mercati, lavoro dei giovani | Scelto da Stefano il 2026-12-21 tra 12 candidati per attività leggibile gratis. Utile per la Lista A e per come rende semplice un tema tecnico |
| Rob Estreitinho (Salmon Labs) | https://www.linkedin.com/in/robistyping/ (misurato il 2026-12-21, ultimi 20 giorni: almeno 19 post) | https://www.salmonlabs.co/articles?format=rss (articoli del sito, liberi, feed letto il 2026-12-21; la newsletter via email non ha un feed pubblico e il suo Substack robistyping è vuoto) | escluso: https://x.com/robistyping, fermo a ottobre 2024 | non monitorato: https://www.youtube.com/@robistyping | — (nessun account trovato) | Comms strategy e brand strategy, anche B2B; mestiere dello strategist indipendente | Scelto da Stefano il 2026-12-21 tra 12 candidati per attività leggibile gratis. Il più vicino al lavoro di Stefano tra gli otto: strategia, differenziazione, vita da indipendente |
| Eliza Filby (It's All Relative) | https://www.linkedin.com/in/dr-eliza-filby/ (misurato il 2026-12-21, ultimi 20 giorni: 9 post) | https://drelizafilby.substack.com (il feed risponde; un pezzo a settimana, libero) | escluso: https://x.com/ElizaFilby, fermo a febbraio 2025 | non monitorato: canale "Dr Eliza Filby", ID UCS82Ka2wcPerdEGx6Z1d1eA | https://www.instagram.com/dr_eliza_filby/ (misurato il 2026-12-21, ultimi 20 giorni: 15 post) | Generazioni, lavoro, ricchezza e famiglia; effetti dell'AI sul lavoro | Scelto da Stefano il 2026-12-21 tra 12 candidati per attività leggibile gratis. Utile per leggere comportamenti e generazioni, vicino a Bina e Segal |
| Kathryn Anne Edwards (Kedits) | https://www.linkedin.com/in/kathryn-anne-edwards/ (misurato il 2026-12-21, ultimi 20 giorni: 4 post suoi, il resto ripubblicazioni) | https://www.kedits.com (il feed risponde, libera, bassa frequenza; ultimo pezzo 2026-12-08) | https://x.com/keds_economist (misurato il 2026-12-21, ultimi 20 giorni: 2 post) | non monitorato: https://www.youtube.com/@keds_economist | https://www.instagram.com/keds_economist/ (misurato il 2026-12-21, ultimi 20 giorni: 17 post; è il suo canale principale) | Economia del lavoro e politiche pubbliche USA | Scelto da Stefano il 2026-12-21 tra 12 candidati per attività leggibile gratis. Ottava su otto per attività. Il podcast Optimist Economy riparte a gennaio 2027 |
| Chris Danton e Kirsten Ludwig (GOOD THINKING) | — (non monitorato: https://www.linkedin.com/in/chris-danton/ (verificato il 2026-12-21; il press kit indica /in/chrisdanton/, che è un omonimo) e https://www.linkedin.com/in/kirstenludwig/, quest'ultimo dal press kit, non aperto) | https://ingoodco.substack.com (newsletter "GOOD THINKING"; il feed risponde, verificato il 2026-12-21; la pagina indica oltre 18.000 iscritti; in parte a pagamento con anteprima) | — (non cercato) | non monitorato: https://www.youtube.com/@goodthinkingweekly esiste, le note delle puntate sono già nella newsletter | — (non monitorato: @itschrisdanton, @kirstenludwig, dal press kit) | Brand, marketing e cultura, soprattutto consumer; previsioni annuali per categoria (cofondatrici di IN GOOD CO) | Aggiunte su richiesta di Stefano il 2026-12-21, solo la newsletter. Tesi utili: una feature non è un fossato, "contare" come strategia di posizionamento (pillar A3), visione contro gusto (pillar B1). Fuori dagli 8 per attività leggibile, tenuta come nona su decisione di Stefano. Stesso gruppo brand/cultura di Yoakam, Andjelic e Bina |

**Post recenti LinkedIn:** `[URL profilo]recent-activity/all/`

**Feed YouTube:** `https://www.youtube.com/feeds/videos.xml?channel_id=[ID canale]`, con gli ID nella colonna YouTube.

Chi entra o esce lo decide Stefano. Il cockpit propone un'uscita quando un autore resta senza
segnale utile o senza voci scelte per otto settimane (Fase 9, loop C). Stesso criterio per i canali
Substack/X/YouTube: se per 8 settimane un canale non produce segnale, il cockpit può proporre di
smettere di leggerlo (senza toglierlo dalla watchlist, solo quel canale). Per YouTube il segnale
minimo è la presenza di almeno un video nel feed nelle ultime 8 settimane: l'esistenza del canale non
basta (April Dunford è il caso che l'ha reso necessario).

## Note per il collector (proposte, da confermare)

- **Voci non indipendenti.** Rob Kaminski e Anthony Pierri sono co-fondatori di Fletch PMM: ai fini della convergenza contano come una voce. Alex Estner raccomanda Maja Voje nella sua lista di Substack consigliate (visto in un risultato di ricerca, non verificato).
- **Tre gruppi.** Yoakam, Andjelic, Bina e Danton/Ludwig (con Segal) leggono brand e cultura B2C; Zeihan, Thompson, Scanlon, Edwards, Hagens e Filby leggono economia, geopolitica e società (dal 2026-12-21); gli altri sono GTM, positioning e strategia. Da decidere se la convergenza si conta dentro il gruppo o tra gruppi (il segnale tra gruppi è più raro e più informativo).
- **Filtro per il gruppo economia e società.** Pubblicano molto e quasi mai di prodotto o posizionamento: vale il filtro della Fase 6, se un pezzo non aggancia un pillar si scarta anche se è interessante.
- **Copertura YouTube.** I canali YouTube monitorati sono quattro (Voje, Stratton, Andjelic, Bina), e al 2026-11-13 Andjelic è ferma da 12 settimane: non bastano a calcolare un trend "views/giorno rispetto alla mediana del canale". La scoperta per keyword e i canali che Stefano guarda restano necessari.
- **Post bloccati.** `scan_esterno.py` segna `[BLOCCATO: ...]` nei contenuti e `BLOCCATI (n, ...)` nella nota della riga quando un post Substack arriva nel feed troncato (il testo finisce con "Read more"). Euristica verificata a mano solo su Category Pirates, Sjeel Koster e Pierre Herubel: su altre newsletter può sbagliare in entrambi i sensi. Il cockpit non deve leggere quei pezzi come se fossero completi: lo dice a Stefano con titolo e link e aspetta che li incolli.
- **Paywall.** Andjelic pubblica in gran parte a pagamento, GOOD THINKING quasi tutto a dicembre 2026, Karten circa un numero su due, Thompson in parte: via RSS arrivano titolo e anteprima, non il contenuto. Peso del segnale ridotto di conseguenza.
- **Baseline dei canali.** Usare la mediana delle visualizzazioni del canale, non la media: il canale di Maja Voje ha un video da oltre 266.000 visualizzazioni contro valori tipici tra 39 e 1.136, e con la media renderebbe invisibili tutti gli altri per mesi.
- **Feed RSS.** Per i canali della watchlist il feed (`videos.xml?channel_id=`) dà gratis ultimi 15 video, Short compresi, date e visualizzazioni, senza chiave e senza quota. L'API serve solo per la ricerca per parole chiave. Il feed risponde 404 a intermittenza (16/11/2026: tutti e cinque i canali giù al mattino, di nuovo attivi due ore dopo): in quel caso lo script legge la pagina pubblica del canale, schede Video e Short. A mano da Chrome, la scheda Video da sola non basta: gli Short stanno in un'altra scheda.

## Candidati misurati il 2026-12-21

Contenuti propri degli ultimi 20 giorni, senza ripubblicazioni. LinkedIn, X e Instagram letti da Chrome,
newsletter dal feed. "Libere" sono le uscite con testo intero, "bloccate" quelle con sola anteprima.
Con "almeno" la pagina ha smesso di caricare prima di arrivare a 20 giorni.

| Candidato | Libere | Bloccate | LinkedIn | X | Instagram | Totale leggibile | Esito |
|---|---|---|---|---|---|---|---|
| Peter Zeihan | almeno 10 | 0 | almeno 20 | 24 | 19 | almeno 73 | dentro |
| Derek Thompson | 2 | 1 | 0 | 59 | 1 | 62 | dentro |
| Rachel Karten | 3 | 3 | 8 | 27 | 1 | 39 | dentro |
| Nate Hagens | 9 | 0 | 8 | 8 | 14 | 39 | dentro |
| Kyla Scanlon | 0 | 0 | 11 | 8 | 15 | 34 | dentro |
| Rob Estreitinho | 14 | 0 | almeno 19 | 0 | non trovato | almeno 33 | dentro |
| Eliza Filby | 3 | 0 | 9 | 0 | 15 | 27 | dentro |
| Kathryn Anne Edwards | 2 | 0 | 4 | 2 | 17 | 25 | dentro |
| Kaley Mullin (Cool Shiny Culture) | 5 | 0 | 7 | 0 | 0 | 12 | fuori, prima riserva: https://coolshinyculture.substack.com |
| Chris Danton (GOOD THINKING) | 4 | 11 | 2 | non trovato | 0 | 6 | fuori dagli 8 (quasi tutto a pagamento), tenuta come nona per scelta di Stefano. LinkedIn giusto: https://www.linkedin.com/in/chris-danton/ (quello del press kit porta a un omonimo) |
| Anne Helen Petersen (Culture Study) | 0 | 0 | 0 | 0 | 4 | 4 | fuori: da ottobre 2025 la newsletter è su Patreon |
| Byron Stewart (Tapped In) | 0 | 1 | 0 | non trovato | 0 | 0 | fuori |

## Parole chiave YouTube (scoperta per keyword)

Oltre ai canali degli autori, il collector YouTube cerca per parole chiave, per trovare voci e video
fuori dalla watchlist. Indicate da Stefano il 2026-11-13, in revisione:

- positioning b2b tech
- brand architecture
- gtm
- startup tech b2b

Stato: non ancora testate. Prima di fissarle serve un test di rumore: aprire i primi 20 risultati di
ogni parola e contare quanti sono davvero pertinenti. Chi le esegue in automatico deve usare l'API
ufficiale di YouTube, perché la pagina dei risultati non è leggibile da strumenti automatici
(robots.txt).

## Temi core (ricerca web)

| Tema | Query base (adattare all'attualità) |
|------|--------------------------------------|
| Posizionamento B2B | "B2B positioning" debate OR framework OR repositioning [periodo corrente] · "positioning mistakes" B2B SaaS |
| Startup early stage | early stage startup GTM OR traction OR first customers [mese corrente] · pre-PMF founder mistakes |
| Startup growth | startup growth stage scaling GTM OR product marketing [mese corrente] · post-PMF growth plateau |
| Product marketing | product marketing trends OR PMM role OR product marketing AI [mese corrente] |
| Go-to-market | go-to-market strategy B2B SaaS [mese corrente] · GTM motion PLG SLG founder-led |

**Lente sempre attiva:** privilegiare segnali collegabili al concept "Accumulo" (feature bloat, prodotti
confusi, tesi di prodotto, architettura di brand, homepage che non converte, founder bottleneck).
