# 08 - Generalizzazioni nel Modello Entità-Relazione

> Fonte: [[08 - Generalizzazioni in E-R.pdf]]
> Slide tratte in parte da Atzeni, Ceri, Fraternali, Paraboschi, Torlone — *Basi di dati*, McGraw-Hill

**Argomenti**
1. Generalizzazioni: motivazione, definizione, ereditarietà
2. Tipi di generalizzazione e altre proprietà
3. Documentazione associata agli schemi ER e vincoli non esprimibili

> Prosegue [[07 - Progettazione Concettuale e Modello Entità-Relazione|07]]. Come si traducono le generalizzazioni in tabelle è in [[09 - Progettazione Logica#1.2 Eliminazione delle generalizzazioni|09]].

---

# Parte 1 — Generalizzazioni

## 1.1 Entità simili ma diverse

**Scenario**: i clienti di un sito e-commerce, che possono essere **privati** o **aziende**, possono recensirne i prodotti.
- Dei privati si conosce codice fiscale, nome, telefono, indirizzo…
- Delle aziende si conosce partita IVA, ragione sociale, telefono, indirizzo…

### Senza generalizzazione

![[DB08-senza-generalizzazione.png|680]]

Problemi già nello schema ER:
1. `Telefono` e `Indirizzo` sono **ripetuti** in entrambe le entità.
2. **Due associazioni** (`Recensione P`, `Recensione A`) con lo stesso significato e gli stessi attributi (`Voto`, `Data`).
3. Ogni nuova associazione con i clienti (Acquisto, Fattura, Reso…) andrebbe disegnata **due volte**; "tutte le recensioni" sono in due posti.

### …e nelle tabelle

![[DB08-problemi-tabelle.png|680]]

- `Telefono` e `Indirizzo` sono colonne ripetute in `PRIVATO` e `AZIENDA`.
- `RECENSIONE_P` e `RECENSIONE_A` hanno la stessa struttura: le recensioni stanno in due tabelle.
- Aggiungere un dato ai clienti (es. Email) o alle recensioni (es. Titolo) significa modificare **due tabelle** invece di una.

![[DB08-problemi-query.png|680]]

- **Qual è il voto medio della lampada P01?** Bisogna cercare in due tabelle e unire i risultati: (4 + 5 + 3) / 3 = 4. Ogni domanda su "tutte le recensioni" o "tutti i clienti" richiede questo lavoro doppio.
- **Si aggiunge la tabella delle fatture**: servono due colonne per indicare il cliente (`CF_Privato`, `PIVA_Azienda`) e in ogni riga una delle due resta vuota (NULL). Niente impedisce di lasciarle **vuote entrambe** o di **riempirle entrambe**.

### Con la generalizzazione

![[DB08-con-generalizzazione.png|620]]

- Gli attributi comuni (`Telefono`, `Indirizzo`) sono scritti **una volta sola**, in `Cliente`.
- Una sola associazione `Recensione`, valida per privati e aziende.
- `Privato` e `Azienda` **ereditano** attributi e associazioni di `Cliente`.

## 1.2 Definizione

> [!definition] Generalizzazione
> Mette in relazione **sottoentità** $E_1, E_2, \dots, E_n$ con un'entità $E$ che le comprende come **casi particolari**.
> - $E$ è **generalizzazione** (entità *genitore*) di $E_1, \dots, E_n$;
> - $E_1, \dots, E_n$ sono **specializzazioni** (o *sottotipi*, entità *figlie*) di $E$.

![[DB08-rappresentazione.png|620]]

Graficamente: una **freccia** dalle figlie verso il genitore. Ogni `Impiegato`, `Funzionario` o `Dirigente` è anche un `Dipendente`; possono esistere dipendenti che non sono nessuno dei tre.

## 1.3 Proprietà ed ereditarietà

Se $E$ (genitore) è generalizzazione di $E_1, \dots, E_n$ (figlie):
- **ogni proprietà di $E$ è significativa** per $E_1, \dots, E_n$;
- **ogni occorrenza** di $E_1, \dots, E_n$ è occorrenza **anche di $E$**.

**Esempio**

```
                    ○ Codice fiscale (chiave)
┌──────┐ (0,N)      ○ Nome
│ Città│──◇ Nascita ◇──(1,1)──┌─────────┐
└──────┘                     │ Persona │── ○ Età
   ○ Nome                    └────▲────┘
                       ┌──────────┴─────────┐
                 ┌─────┴──────┐       ┌─────┴─────┐
                 │ Lavoratore │       │ Studente  │
                 └────────────┘       └───────────┘
                   ○ Stipendio
```

`Lavoratore` e `Studente` hanno codice fiscale, nome, età e città di nascita (ereditati); solo i lavoratori hanno uno stipendio.

> [!important] Ereditarietà
> - Tutte le proprietà (**attributi, associazioni, altre generalizzazioni**) dell'entità genitore vengono **ereditate** dalle entità figlie e **non** si rappresentano esplicitamente.
> - L'entità genitore **non eredita** dalle figlie!

> [!question]- Esercizio — spiega le differenze
> ![[DB08-differenze.png|560]]
> *(Risposta non presente nelle slide.)*
> - **A sinistra**: `cognome` è attributo **di ciascuna figlia** (`Utente` e `Impiegato`). Le persone che non sono né utenti né impiegati **non hanno** un cognome; inoltre l'attributo è ripetuto.
> - **A destra**: `cognome` è attributo del **genitore** `Persona`: tutte le persone hanno un cognome e le figlie lo **ereditano**. È la forma corretta se il cognome è una proprietà di ogni persona.

^q-differenze

## 1.4 Tipi di generalizzazione

| Proprietà | Definizione | Contrario |
|---|---|---|
| **Totale** | Ogni occorrenza del genitore è occorrenza di **almeno una** figlia | **Parziale** |
| **Esclusiva** | Ogni occorrenza del genitore è occorrenza di **al più una** figlia | **Sovrapposta** |

![[DB08-tipi.png|620]]

Combinandole si ottengono quattro tipi, indicati con una sigla vicino alla freccia: `(t,e)`, `(t,s)`, `(p,e)`, `(p,s)`.

| Tipo | Esempio | Perché |
|---|---|---|
| **Parziale, esclusiva** (p,e) | Persona → Disoccupato, Lavoratore | Una persona può essere né l'uno né l'altro (es. uno studente), ma non entrambi |
| **Totale, esclusiva** (t,e) | Schermo → Touch, Non touch | Ogni schermo è esattamente uno dei due |
| **Totale, sovrapposta** (t,s) | Occhiali → Da sole, Da vista | Ogni paio è almeno di un tipo; esistono occhiali da sole graduati |
| **Parziale, sovrapposta** (p,s) | Bevanda → Gassata, Alcolica | L'acqua naturale non è né l'una né l'altra; lo spumante è entrambe |

> [!tip] Come riconoscere il tipo (sintesi aggiunta, non presente nelle slide)
> - Esiste un'occorrenza del genitore che **non è in nessuna** figlia? → **parziale**, altrimenti totale.
> - Esiste un'occorrenza **in due** figlie insieme? → **sovrapposta**, altrimenti esclusiva.

## 1.5 Altre proprietà

- Possono esistere **gerarchie a più livelli** e **multiple generalizzazioni allo stesso livello**.
- Un'entità può essere inclusa in **più gerarchie**, come genitore e/o come figlia.

![[DB08-gerarchie-multiple.png|620]]

`Persona` ha due generalizzazioni allo stesso livello (Studente/Lavoratore e Maggiorenne/Minorenne); `Lavoratore` è figlia di `Persona` e genitore di `Impiegato` e `Dirigente`.

- Se una generalizzazione ha **una sola entità figlia** si parla di **sottoinsieme**.
- Il genitore di una generalizzazione **totale** può **non avere identificatore**, purché ogni figlia ne abbia uno: ogni occorrenza del genitore è identificata tramite la sua figlia.

![[DB08-sottoinsieme.png|680]]

---

# Parte 2 — Documentazione associata agli schemi ER

## 2.1 Gli schemi ER nei sistemi reali

Nei sistemi reali gli schemi sono grandi. Per il sistema informativo di un ateneo di media grandezza (aree: didattica e carriere, offerta formativa, segreteria e tasse, personale, ricerca, contabilità e patrimonio):

| Entità | Associazioni | Tabelle relazionali | Attributi | Vincoli di integrità referenziale (FK) |
|---|---|---|---|---|
| 60–150 | 80–150 | 100–180 | 500–1.000 | 150–300 |

Un solo schema grafico non basta: serve **documentazione** che lo accompagni.

## 2.2 Cosa contiene la documentazione

- **Dizionario dei dati**: descrizione di entità e associazioni.
- **Vincoli non esprimibili in ER**.
- **Regole di derivazione**: es. "Anzianità = anni trascorsi dalla data di assunzione".
- **Ipotesi e scelte di progetto**: es. "si assume che ogni città abbia una sola sede".

### Esempio: lo schema ER dell'azienda

![[DB08-schema-er-azienda.png|620]]

### Dizionario dei dati — entità

| Entità | Descrizione | Attributi | Identificatore |
|---|---|---|---|
| **Impiegato** | Persona assunta dall'azienda con contratto di lavoro dipendente | Codice (matricola assegnata all'assunzione), Cognome, Stipendio (retribuzione lorda annua, in euro), Anzianità (anni di servizio presso l'azienda) | Codice |
| **Progetto** | Attività con un obiettivo e un budget, svolta da gruppi di impiegati | Nome (univoco in azienda), Budget (fondi stanziati, in euro) | Nome |
| **Dipartimento** | Unità organizzativa (es. Vendite), collocata in una sede | Nome (univoco solo nella sede), Telefono | Telefono, oppure (Nome, Sede) |
| **Sede** | Città in cui l'azienda ha uffici | Città (una sola sede per città), Indirizzo (Via e CAP, composto) | Città |

### Dizionario dei dati — associazioni

| Associazione | Entità coinvolte | Descrizione | Attributi | Vincoli collegati |
|---|---|---|---|---|
| **Direzione** | Impiegato, Dipartimento | Individua il direttore di ogni dipartimento: ogni dipartimento è diretto da un impiegato; un impiegato dirige al più un dipartimento | — | RV1, RV2, RV3 |
| **Afferenza** | Impiegato, Dipartimento | Indica in quale dipartimento lavora un impiegato: un impiegato afferisce al più a un dipartimento; un dipartimento ha più impiegati | Data (inizio dell'afferenza) | RV1, RV2, RV4 |
| **Partecipazione** | Impiegato, Progetto | Indica a quali progetti lavora un impiegato: un impiegato può lavorare a più progetti; un progetto coinvolge più impiegati | — | RV4 |
| **Composizione** | Dipartimento, Sede | Indica in quale sede si trova un dipartimento: ogni dipartimento si trova in una sede; il nome del dipartimento è univoco nella sede | — | RV3 |

## 2.3 Vincoli non esprimibili in ER

Alcune regole della realtà non si possono disegnare con entità, associazioni e cardinalità: si scrivono a parte come **vincoli di integrità sui dati**.

| Codice | Vincolo | Coinvolge |
|---|---|---|
| **RV1** | Il direttore di un dipartimento deve afferire a tale dipartimento | Direzione, Afferenza |
| **RV2** | Un impiegato non deve avere uno stipendio maggiore del direttore del dipartimento al quale afferisce | Impiegato.Stipendio, Afferenza, Direzione |
| **RV3** | Un dipartimento con sede a Roma deve essere diretto da un impiegato con più di dieci anni di anzianità | Sede.Città, Composizione, Direzione, Impiegato.Anzianità |
| **RV4** | Un impiegato che non afferisce a nessun dipartimento non deve partecipare a nessun progetto | Afferenza, Partecipazione |

> [!tip] Collegamento con il Parziale 1
> Nel DBMS vincoli come questi si possono far rispettare con i **trigger** (vedi [[05 - Caratteristiche evolute dei DBMS#2.7 Uso dei trigger per il controllo di coerenza|05]], dove compare proprio "il direttore deve afferire al dipartimento").

---

# Riepilogo: concetti chiave (dalle slide)

- Ciclo di vita dei sistemi informativi, fasi della progettazione, modello ER, entità, associazione.
- Reificazione di un'associazione, associazione ricorsiva (con o senza ruoli), attributi composti, vincoli di cardinalità di associazioni, tipi di associazioni (uno a uno…), vincoli di cardinalità di attributi.
- Generalizzazione di entità, tipi di generalizzazioni (totale…), proprietà delle generalizzazioni, documentazione associata, vincoli non esprimibili in ER.

---

# Tabella riassuntiva per gli esercizi

### Tipo di generalizzazione

| | **Esclusiva** (al più una figlia) | **Sovrapposta** (anche più figlie) |
|---|---|---|
| **Totale** (almeno una figlia) | `(t,e)` — Schermo: Touch / Non touch | `(t,s)` — Occhiali: Da sole / Da vista |
| **Parziale** (anche nessuna figlia) | `(p,e)` — Persona: Disoccupato / Lavoratore | `(p,s)` — Bevanda: Gassata / Alcolica |

### Regole da ricordare
- Le figlie **ereditano** tutto dal genitore (attributi, associazioni, generalizzazioni); il genitore **non** eredita dalle figlie.
- Ogni occorrenza di una figlia è anche occorrenza del genitore.
- Gli attributi comuni vanno **sul genitore**; quelli specifici **sulla figlia**.
- Una sola figlia → **sottoinsieme**.
- Genitore senza identificatore: ammesso solo se la generalizzazione è **totale** e ogni figlia ha una chiave.
- Ciò che non si può disegnare va nella **documentazione** (dizionario dei dati, vincoli, regole di derivazione, ipotesi).

---

# Esercizi della lezione

| # | Esercizio | Dove |
|---|---|---|
| 1 | Spiega le differenze: `cognome` su genitore o figlie | [[#^q-differenze]] |
| 2 | Immobili, appartamenti e negozi: vero o falso | [[#^es-immobili]] |
| 3 | Città, capoluoghi e capitali: vero o falso | [[#^es-citta]] |
| 4 | Veicoli per autonoleggio | [[#^es-veicoli]] |
| 5 | Programmazione di un centro culturale | [[#^es-centro]] |

> [!example]- 2. Immobili
> `Immobili` (metriquadrati, indirizzo) con generalizzazione **(t,e)** in `Appartamenti` (NumVani) e `Negozi`.
>
> *(Soluzioni non presenti nelle slide.)*
> 1. Un appartamento può essere usato come negozio → **Falso**: generalizzazione esclusiva.
> 2. Un negozio non è necessariamente un immobile → **Falso**: ogni occorrenza di una figlia è anche occorrenza del genitore.
> 3. Un immobile è necessariamente un appartamento o un negozio → **Vero**: generalizzazione totale.
> 4. Le istanze dell'entità Negozio non hanno attributi → **Falso**: ereditano metriquadrati e indirizzo.
> 5. Tra le proprietà di Negozio c'è il numero di vani → **Falso**: `NumVani` è solo di `Appartamenti` (il genitore non eredita dalle figlie e le figlie non ereditano fra loro).

^es-immobili

> [!example]- 3. Città, capoluoghi e capitali
> `Città` (nome, abitanti) con generalizzazione **(p,s)** in `Capoluogo` (regione) e `Capitale` (nazione).
>
> *(Soluzioni non presenti nelle slide.)*
> 1. Ogni città è capoluogo o capitale → **Falso**: parziale.
> 2. Una capitale è anche capoluogo → **Falso** come regola generale: la sovrapposizione lo permette, ma non lo impone.
> 3. Un capoluogo può essere anche capitale → **Vero**: sovrapposta.
> 4. Ogni capitale è caratterizzata dalla regione di appartenenza → **Falso**: `regione` è attributo di `Capoluogo`, non di `Capitale`.
> 5. Ogni capitale è caratterizzata dal numero di abitanti → **Vero**: `abitanti` è ereditato da `Città`.

^es-citta

> [!example]- 4. Veicoli per autonoleggio
> I veicoli hanno targa, modello e anno di immatricolazione. Ogni veicolo è un'auto, un furgone o una moto: delle auto si conosce il numero di posti, dei furgoni la portata, delle moto la cilindrata. Le auto possono essere cabrio (tipo di capote) o station wagon (capacità del bagagliaio); le altre carrozzerie non interessano. Alcune auto sono di categoria premium e se ne conosce il supplemento giornaliero. Inoltre ogni veicolo è elettrico, a combustione o entrambi (ibrido): dei veicoli elettrici si conosce l'autonomia, di quelli a combustione il tipo di carburante.
>
> ![[DB08-veicoli.png|680]]
>
> | Generalizzazione | Tipo | Perché |
> |---|---|---|
> | Veicolo → Auto, Furgone, Moto | **(t,e)** | "ogni veicolo è un'auto, un furgone **o** una moto" |
> | Veicolo → Elettrico, A combustione | **(t,s)** | ogni veicolo è almeno uno dei due; gli ibridi sono entrambi |
> | Auto → Cabrio, Station wagon | **(p,e)** | le altre carrozzerie non interessano |
> | Auto → Premium | **sottoinsieme** | "alcune auto": una sola figlia |
>
> Attributi: Veicolo (Targa ●, Modello, Anno immatricolazione) · Auto (Posti) · Furgone (Portata) · Moto (Cilindrata) · Cabrio (Tipo capote) · Station wagon (Capacità bagagliaio) · Premium (Supplemento giornaliero) · Elettrico (Autonomia) · A combustione (Carburante).
> Un veicolo ha **due generalizzazioni allo stesso livello**.

^es-veicoli

> [!example]- 5. Programmazione di un centro culturale
> Ogni evento ha un codice, un titolo, la sala, la data, l'ora di inizio ed eventualmente una descrizione; è identificato dal codice **oppure** da sala, data e ora. Un evento è uno spettacolo (genere), una conferenza (tema) o un laboratorio (numero massimo di partecipanti); alcuni laboratori sono per bambini, con un'età minima. Delle persone si conosce CF, email (univoca), nome, cognome ed eventualmente il telefono. Una persona può essere artista (eventuale nome d'arte), relatore (ente di appartenenza), entrambi o nessuno dei due. Si vuole sapere chi si esibisce in ogni spettacolo e con quale ruolo, chi interviene a ogni conferenza, chi si iscrive a ogni laboratorio e in che data.
>
> ![[DB08-centro-culturale.png|680]]
>
> | Elemento | Scelta |
> |---|---|
> | Evento → Laboratorio, Conferenza, Spettacolo | **(t,e)** |
> | Laboratorio → Per bambini | **sottoinsieme** (Età minima) |
> | Persona → Artista, Relatore | **(p,s)**: entrambi o nessuno |
> | Chiavi di `Evento` | `<Codice>` e `<Sala, Data, Ora inizio>` |
> | Chiavi di `Persona` | `<CF>` e `<Email>` |
> | Attributi opzionali | Descrizione (0,1), Telefono (0,1), Nome d'arte (0,1) |
>
> | Associazione | Cardinalità | Attributi |
> |---|---|---|
> | Spettacolo — **Esibizione** — Artista | Spettacolo (1,N) · Artista (0,N) | Ruolo |
> | Conferenza — **Intervento** — Relatore | Conferenza (1,N) · Relatore (0,N) | — |
> | Laboratorio — **Iscrizione** — Persona | Laboratorio (0,N) · Persona (0,N) | Data iscrizione |
>
> Le associazioni partono dalla figlia giusta (es. `Esibizione` collega `Spettacolo` e `Artista`, non `Evento` e `Persona`): così il vincolo "solo gli artisti si esibiscono negli spettacoli" è già nello schema.

^es-centro
