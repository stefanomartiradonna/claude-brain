# Reference: i 7 funnel B2B e i conti che li scelgono, Simone Dassereto

**Autore:** Simone Dassereto
**Newsletter:** "Performance Playbook" (performanceplaybook.it)
**Data:** 22 dicembre 2026
**Titolo originale:** "I 7 funnel B2B più efficaci nel 2027. Il framework per scegliere il modello di acquisizione giusto partendo LTV e CPL target (e come calcolarli)"
**Testo integrale:** `claude-private-refs/company-teardown/funnel-b2b-dassereto.md` (repo privato, immagini trascritte)

---

## Perché è un buon reference

Non è un teardown, è la **griglia di calcolo** che sta sotto la parte del teardown su come l'azienda trova i clienti e quanto le costa. Albanese (`porte-startup-italiane-2026-albanese.md`) dice da quale porta entra il cliente e quando esce la cassa. Dassereto dice come si calcola quanto ci si può permettere di spendere, e perché il prezzo decide quanto è lungo il percorso.

Da leggere insieme ad Albanese ogni volta che il teardown stima costo di acquisizione, payback o coerenza tra prezzo e modello di vendita.

---

## Il metodo (il pattern da replicare)

### 1. Prima la domanda di controllo: da dove arrivano i clienti se spegni le ads?

Se la risposta è "da nessuna parte", il modello non è sostenibile: dipende da aste, algoritmi e policy fuori controllo. Per Dassereto la difendibilità sta in un canale proprio, idealmente organico (SEO, social, newsletter, community, passaparola). Il paid è un'applicazione della strategia dentro singoli canali, non la strategia.

### 2. Il valore del cliente decide la lunghezza del funnel

Sette fasce, dal valore più basso al più alto: SaaS self-service, SaaS per PMI (trial), SaaS mid-market (contratto annuale dopo demo), formazione B2B, agenzie e consulenza (analisi gratuita, poi contratto, molto referral), sviluppo su commessa, software enterprise.

Soglia empirica: **fino a 100-150 € l'anno il funnel è tutto digitale e self-service**. Più sale il ticket, più servono call, demo e preventivi.

### 3. I sette funnel incrociati con il ticket

| Funnel | Percorso | Ticket (su 5) | Quando funziona | Cosa misurare |
|---|---|---|---|---|
| Product-led growth | SEO o search → trial → attivazione → abbonamento | 1 | SaaS semplice, prezzo basso | activation, trial → pagante |
| Search → demo | ricerca commerciale → landing verticale → demo qualificata | 3 | la domanda esiste già | costo per SQL, win rate |
| Content e demand gen | contenuto → case study o webinar → nurturing → demo | 3 | categoria poco conosciuta | pipeline generata, ricerche sul brand |
| ABM | lista di account → stakeholder → outreach su misura → contratto | 5 | pochi account, contratti alti | pipeline e win rate per account |
| Webinar e workshop | registrazione → evento → follow-up → call | 3 | serve mostrare la soluzione | presenti e acquisti nel follow-up |
| Assessment o audit | audit gratuito → risultato → call → proposta | 4 | consulenza high-ticket | audit → proposta, win rate proposte |
| Partner e referral | partner o cliente → introduzione → discovery → proposta | 4 | mercati basati sulla fiducia | referral qualificati, CAC con gli incentivi |

Casi nel pezzo: Slack (wow moment a 2.000 messaggi, 93% di retention oltre la soglia), Factorial (search → demo), HubSpot e Gong Labs (content), GumGum e T-Mobile (ABM col fumetto di Batman), ClickFunnels (un webinar a settimana, corso da 997 $, 5-10% di acquisto, tre trial per ogni corso venduto), Shopify Partner Program (20% del canone e 0,1% del venduto per quattro anni).

### 4. La cascata dei conti

| Passo | Formula | Esempio nel pezzo |
|---|---|---|
| LTV al margine | valore annuo × margine × anni di vita | 12.000 × 75% × 3 = 27.000 € |
| CAC massimo | LTV ÷ rapporto LTV:CAC (3:1 come punto di partenza) | 9.000 € |
| Costo massimo per SQL | CAC × tasso SQL → cliente | 9.000 × 20% = 1.800 € |
| Costo massimo per lead | costo per SQL × tasso lead → SQL | 1.800 × 30% = 540 € |
| CPL paid indicativo (nel calcolatore) | costo per lead × quota del CAC che va ai media | 540 × 60% = 324 € |

Stress test: un anno di retention in meno (2 invece di 3) toglie un terzo del budget, il lead scende da 540 a 360 €. Per questo la retention delle coorti viene prima del costo per lead. Il CPL da solo non dice niente: un lead da 30 € può costare più di uno da 500 €.

### 5. Il payback

Mesi per rientrare del CAC, calcolato sul margine. Soglie empiriche: PMI sotto 12 mesi, mid-market fino a 18, enterprise fino a 24. Ideale 3-6 mesi. Il CAC sostenibile è il più basso tra il limite LTV/CAC e quello del payback: con la cassa stretta conviene un CAC più basso anche quando il rapporto sembra buono.

### 6. Le sei metriche per trovare dove si rompe il funnel

Pipeline velocity (opportunità × valore medio × win rate ÷ giorni di ciclo), win rate, durata del ciclo, costo per opportunità (il ponte tra CPL e CAC, su cui confrontare i canali), drop-off MQL → SQL → opportunità (se marketing e vendite usano la stessa definizione di lead buono), net revenue retention. Valgono per i funnel con più passaggi, non per il product-led.

---

## Come usarlo nel teardown di una sola azienda

- **Coerenza tra prezzo e funnel:** dal prezzo pubblico stima la fascia di valore e controlla se il funnel che l'azienda usa è quello della sua fascia. Un ticket basso con un funnel a demo, o un ticket alto tutto self-service, è un punto di tensione che vale un atto.
- **Il tetto di spesa da fuori:** con prezzo, margine plausibile per la categoria e vita media stimata, ricostruisci il CAC massimo e il costo massimo per lead. Ogni ingrediente etichettato come stima. Il confronto utile è con quello che l'azienda sembra spendere (team commerciale dagli annunci di lavoro, ads attive dalla Ads Library via Apify).
- **Il CAC non è la spesa in ads:** nel calcolatore solo il 60% del CAC va ai media. Stimare il CAC di un'azienda dalla sola spesa pubblicitaria lo sottovaluta: persone di vendita e marketing ci stanno dentro.
- **La domanda delle ads spente:** cerca i segnali di un canale proprio (volume di ricerche sul brand, newsletter, community, referral visibili). Se tutto passa dal paid, è una fragilità da nominare.
- **Le sei metriche** si usano solo con i dati del founder: da fuori non si vedono. Quando ci sono (come nella revisione di un teardown con i numeri dell'azienda), il drop-off tra MQL, SQL e opportunità dice se il problema è il marketing o le vendite.

## Limiti da tenere presenti

- **Il payback dell'esempio è automatico.** Con il CAC ricavato come LTV ÷ 3, il payback in mesi è sempre 12 × anni di vita ÷ 3: con 3 anni di vita viene 12 mesi per costruzione, non per verifica. Il controllo del payback morde solo quando la vita del cliente è lunga: con 3:1, la soglia PMI dei 12 mesi diventa il limite vero oltre i 3 anni di vita, quella mid-market dei 18 oltre i 4 anni e mezzo.
- **LTV semplificato:** ricavi e margine costanti, niente curva di churn, niente espansione, niente attualizzazione. Lo dice anche il calcolatore: per le commesse una tantum non si usa.
- **Il 3:1 e le soglie di payback sono empirici**, presi dal cloud (riferimenti Bessemer) e dai progetti dell'autore. Vanno dichiarati come tali, non usati come norma.
- **I sette funnel mescolano piani diversi:** partner e referral sono porte (chi porta il cliente e chi paga), webinar e assessment sono formati dentro una porta. Nel teardown tieni separati la porta (Albanese) e la sequenza di passi che c'è dentro (Dassereto).
- **La tesi "il moat sta nell'organico" è affermata, non dimostrata nel pezzo.** Usala come domanda da porre all'azienda, non come conclusione.
