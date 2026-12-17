# Guida all'esercizio di progettazione

> Come affrontare l'esercizio **testo → schema ER → schema ristrutturato → schema relazionale**.
> Niente teoria: solo il metodo, le regole di decisione e gli errori da evitare. Per gli esercizi da svolgere vedi [[Esercizi_progettazione]].
> Riferimenti alle lezioni: [[07 - Progettazione Concettuale e Modello Entità-Relazione|07]] · [[08 - Generalizzazioni in E-R|08]] · [[09 - Progettazione Logica|09]]

---

## 0. Com'è fatto l'esercizio d'esame

Esempio reale: [[Esami_passati_DB#Esercizio (11 punti) — Database "Lezioni"|esame del 22/06/2023, Database "Lezioni" (11 punti)]]. Le richieste sono sempre tre:

| # | Richiesta | Cosa consegnare |
|---|---|---|
| 1 | **Schema ER** | Entità, associazioni, attributi, identificatori, cardinalità, generalizzazioni (con tipo t/p, e/s), **vincoli non esprimibili**, interpretazioni del testo |
| 2 | **Schema ER ristrutturato** | **Solo le modifiche** rispetto al precedente |
| 3 | **Schema relazionale** | Chiavi **sottolineate**, attributi che ammettono NULL con **asterisco**, **vincoli di integrità referenziale**, altri vincoli utili (UNIQUE, CHECK) |

> [!important] "Il testo è soggetto a interpretazione"
> Quando una frase è ambigua, **scegli un'interpretazione e scrivila** ("Interpreto X come…, quindi…"). Una scelta motivata vale; una scelta implicita che contraddice il testo no.

### Il flusso di lavoro

```
TESTO ──► 1. Lettura e annotazione
              │
              ▼
          2. Schema ER  (6 passi)  ──► + vincoli non esprimibili + interpretazioni
              │
              ▼
          3. Ristrutturazione (4 passi)
              │
              ▼
          4. Traduzione in tabelle  ──► + FK, NULL, UNIQUE, CHECK
              │
              ▼
          5. Controllo finale (checklist)
```

---

## 1. Lettura del testo

Leggi tutto una volta, poi rileggi **frase per frase** e annota a margine il costrutto che ogni frase introduce.

### Dizionario "frase → costrutto"

| Nel testo trovi… | Costrutto ER | Esempio |
|---|---|---|
| Un **sostantivo** con proprietà proprie ("di ogni X si conosce…") | **Entità** | "Dei docenti si conosce nome, cognome, matricola" |
| Una **proprietà semplice** di un concetto | **Attributo** | "…il nome, la capienza" |
| "…univoco", "identificato da", "codice" | **Chiave** (cerchietto nero) | "la sigla univoca" |
| "…univoco **all'interno di**…", "numerato progressivamente **nel**…", "possono esistere X con lo stesso nome purché in Y diversi" | **Identificazione esterna** + partecipazione (1,1) | "aule con lo stesso nome purché in sedi diverse" |
| Un **verbo** o un legame fra concetti ("X appartiene a Y", "X erogato da Y") | **Associazione** | "Ogni lezione è erogata da un docente" |
| "**più volte**", "in date diverse", "si vuole lo **storico**", "lo stesso X può … lo stesso Y" | **Reificazione** (l'associazione diventa entità) | "lo stesso cliente può prenotare più volte la stessa camera" |
| Un fatto che lega **tre** concetti insieme ("chi suona **quale** strumento in **quale** brano") | Associazione **ternaria** | |
| Un legame fra elementi **dello stesso tipo** | Associazione **ricorsiva** (con ruoli se asimmetrica) | "propedeuticità fra insegnamenti", "sottogeneri" |
| "**ogni** X ha **un solo** Y" | Cardinalità **(1,1)** dal lato di X | |
| "**al più** uno", "eventualmente", "se presente" | Minimo **0** (attributo o partecipazione opzionale) | "eventualmente l'email" → Email (0,1) |
| "**uno o più**", "almeno uno" | **(1,N)** | |
| "**può** avere più…", "nessuno o più" | **(0,N)** | |
| "X **può essere** A o B", "alcuni X sono…", "esistono due tipi di X" | **Generalizzazione** / sottoinsieme | "Le aule possono essere computerizzate o meno" |
| "i **numeri di telefono**", "una o più email" | Attributo **multivalore** (1,N) | |
| "indirizzo (via, CAP, città)" | Attributo **composto** | |
| "**deve**", "non può", "solo se", "al massimo 3", "data fine dopo data inizio" | Probabile **vincolo non esprimibile** | "il docente della lezione deve erogare l'insegnamento" |

---

## 2. Schema ER in sei passi

1. Individua **entità** e **associazioni**.
2. Disegna rettangoli (entità) e rombi (associazioni) e collegali.
3. Scrivi le **cardinalità** (0,1) (0,N) (1,1) (1,N) su ogni ramo.
4. Aggiungi gli **attributi** (cerchietti bianchi), su entità **o** associazioni.
5. Segna le **chiavi** (cerchietti neri; linea che unisce gli attributi per le chiavi composte; linea che attraversa l'associazione per quelle esterne).
6. **Ricontrolla** con il testo: niente informazioni mancanti, niente informazioni inventate.

Ai passi 1–5 si prendono le decisioni sotto.

### 2.1 Entità o attributo?

> [!tip] Test
> Il concetto ha **proprietà proprie** (oltre al nome) **o** è collegato ad **altri concetti**? → **Entità**. Altrimenti → **attributo**.

| Testo | Scelta |
|---|---|
| "di ogni impiegato si conosce la città di residenza" | `Città` è un **attributo** di Impiegato |
| "…la città di residenza, di cui si conoscono provincia e abitanti" | `Città` è un'**entità** |
| "ogni corso insegna uno strumento" (solo il nome) | `Strumento` è un **attributo** |
| "gli autori dei libri (codice, nome, cognome)" | `Autore` è un'**entità** |

### 2.2 Associazione o entità? (reificazione)

> [!tip] Test della ripetizione
> Un'associazione **non può contenere due volte la stessa coppia** (o terna). Chiediti: *la stessa coppia di occorrenze può comparire più volte?*
> - **No** → associazione (eventuali attributi sul rombo).
> - **Sì** (più volte, date diverse, storico) → **reifica**: l'associazione diventa un'**entità** collegata alle due entità con due associazioni (1,1)–(0,N); la sua chiave è di solito esterna (le due entità) + un attributo che distingue le ripetizioni (data, ora, numero).

```
Prima:  Cliente ──(0,N)── ◇ Noleggio ◇ ──(0,N)── Film      ✗ un solo noleggio per coppia

Dopo:   Cliente ──(0,N)── ◇ N-C ◇ ──(1,1)── Noleggio ──(1,1)── ◇ F-N ◇ ──(0,N)── Film
                                          chiave: ⟨Cliente, Film, DataNoleggio⟩
```

### 2.3 Due binarie o una ternaria?

> [!tip] Test
> L'informazione ha senso solo **con i tre elementi insieme**? ("il musicista M ha suonato lo strumento S nel brano B") → **ternaria**.
> Se invece uno dei tre è **determinato** dagli altri o è indipendente ("ogni corso si tiene sempre nella stessa aula ed è tenuto da un solo docente") → **due binarie**.

> [!warning] Le cardinalità di una ternaria non bastano a dire "per ogni coppia (X, Y) c'è un solo Z"
> Per esempio "in un torneo un giocatore gioca per una sola squadra" non si esprime con le cardinalità della ternaria Giocatore–Squadra–Torneo: va scritto fra i **vincoli non esprimibili** (e nel relazionale diventa una **chiave**, vedi [[Esercizi_progettazione#^es-torneo|esercizio Torneo]]).

### 2.4 Cardinalità: due domande per ogni ramo

Per l'entità E sul ramo dell'associazione R:

| Domanda | Risposta → valore |
|---|---|
| Può esistere un'occorrenza di E che **non** partecipa a R? | sì → **min 0** · no → **min 1** |
| Un'occorrenza di E può partecipare a R **più di una volta**? | sì → **max N** · no → **max 1** |

> [!warning] La cardinalità si scrive **vicino all'entità a cui si riferisce**
> `Docente (1,N) — Insegnamento — (1,1) Corso` si legge: *ogni docente* insegna da 1 a N corsi; *ogni corso* è insegnato da esattamente 1 docente.

Se il testo non dice nulla sul minimo, scegli e **scrivi l'interpretazione** (tipicamente (0,…) per entità "di catalogo" che possono esistere da sole: un corso appena creato, un'aula non ancora usata).

### 2.5 Dove va un attributo?

| L'attributo dipende da… | Va su | Esempio |
|---|---|---|
| un solo concetto | l'**entità** | data di nascita dello studente |
| la **coppia/terna** | l'**associazione** | voto dell'esame (studente + corso); anno in cui il musicista ha imparato lo strumento |

### 2.6 Chiavi

- **Ogni entità** ha almeno un identificatore; le **associazioni no**.
- Se più attributi sono univoci (es. CF ed email), segnali **tutti**: la primaria si sceglie nella ristrutturazione.
- **Identificazione esterna**: solo attraverso un'associazione a cui l'entità partecipa con **(1,1)**.
- Attributi **opzionali o multivalore non possono** far parte di una chiave.
- Un'entità **reificata** ha quasi sempre chiave esterna + un attributo (data, numero, ora…).

### 2.7 Generalizzazioni

> [!tip] Quando usarla
> Usa una generalizzazione quando i sottotipi hanno **attributi o associazioni propri**. Se i "tipi" differiscono solo per il nome, basta un **attributo** (es. `Livello ∈ {base, intermedio, avanzato}`).

| Domanda | Risposta |
|---|---|
| Esiste un'occorrenza del padre che **non è in nessuna** figlia? | sì → **parziale (p)** · no → **totale (t)** |
| Un'occorrenza può stare in **due figlie** insieme? | sì → **sovrapposta (s)** · no → **esclusiva (e)** |
| C'è **una sola** figlia ("alcuni X sono…")? | **sottoinsieme** |

- Attributi **comuni** sul padre, **specifici** sulle figlie; le associazioni che riguardano solo un sottotipo partono **dalla figlia**.
- Si possono avere più generalizzazioni sullo stesso padre (es. Veicolo per carrozzeria **e** per alimentazione).

### 2.8 Vincoli non esprimibili in ER

Elencali sotto lo schema, numerati (RV1, RV2…). Schemi ricorrenti:

| Tipo | Esempio |
|---|---|
| **Coerenza fra due percorsi** dello schema | Il docente che tiene una lezione deve essere tra quelli che erogano l'insegnamento |
| **Unicità su una combinazione** che le cardinalità non catturano | In un torneo un giocatore gioca per una sola squadra |
| **Ordine temporale** | Data fine ≥ data inizio; data restituzione ≥ data prestito |
| **Non sovrapposizione** | Un'aula non ospita due lezioni nello stesso orario |
| **Ricorsive** | Un insegnamento non è propedeutico a se stesso (né in ciclo) |
| **Limiti numerici** diversi da 1/N | Al massimo 3 prestiti contemporanei per utente |
| **Valori ammessi** | Livello ∈ {base, intermedio, avanzato}; voto fra 18 e 30 |
| **Attributi dipendenti** | Razza presente solo se l'animale è un cane |
| **Regole di derivazione** | Risultato della partita = conteggio dei gol |

### 2.9 Come rappresentare lo schema (convenzioni)

| Elemento | Simbolo |
|---|---|
| Entità | rettangolo |
| Associazione | rombo, con le cardinalità sui rami |
| Attributo | ○ (cerchietto bianco); `(0,1)`, `(1,N)` accanto se non è (1,1) |
| Chiave | ● (cerchietto nero); chiave composta = linea che unisce gli attributi e finisce in ● |
| Chiave esterna | la linea della chiave **attraversa il ramo** dell'associazione identificante |
| Attributo composto | ovale con i sotto-attributi |
| Ruoli | etichette sui rami delle ricorsive |
| Generalizzazione | freccia dalle figlie al padre, con `(t,e)`, `(p,s)`… |

---

## 3. Ristrutturazione in quattro passi

Riporta **solo le modifiche** rispetto allo schema ER.

### 3.1 Ridondanze
Cerca: attributi calcolabili (totali, conteggi, età, risultati), associazioni che chiudono un **ciclo**.
- **Elimina** se gli aggiornamenti sono frequenti e la lettura senza ridondanza è comunque economica.
- **Mantieni** se serve a letture **molto frequenti** e costose da ricalcolare, e **scrivi la motivazione**.
- Se non ce ne sono, scrivi "nessuna ridondanza".

### 3.2 Generalizzazioni — come scegliere

```
La generalizzazione è totale?
├── NO (parziale) ──► figlie hanno poche cose proprie? ──► 1. ACCORPA LE FIGLIE NEL PADRE
│                     figlie molto diverse fra loro? ───► 3. SOSTITUISCI CON ASSOCIAZIONI
└── SÌ (totale) ───► padre "povero", figlie molto diverse dal padre? ──► 2. ACCORPA IL PADRE NELLE FIGLIE
                     poche differenze? ───────────────────────────────► 1. ACCORPA LE FIGLIE NEL PADRE
                     figlie molto diverse fra loro ma con molte
                     associazioni del padre? ──────────────────────────► 3. SOSTITUISCI CON ASSOCIAZIONI
```

| Scelta | Come si fa | Da non dimenticare |
|---|---|---|
| **1. Figlie nel padre** (la più usata) | Attributi delle figlie → padre con **(0,1)**; associazioni delle figlie → padre con minimo **0**; attributo **Tipo** | Valori di Tipo secondo t/p, e/s (es. p,e → {A, B, NULL}; t,s → {A, B, Entrambi}). Tipo è superfluo se il tipo si ricava già da un altro attributo |
| **2. Padre nelle figlie** | Attributi del padre copiati in ogni figlia; ogni associazione del padre **sdoppiata** (una per figlia, binaria) | **Solo con generalizzazione totale**. Non trasformare l'associazione del padre in una ternaria |
| **3. Sostituzione con associazioni** | Padre (0,1) — R — (1,1) figlia, per ogni figlia; figlie identificate dal padre | Vincolo esterno: con (t,e) "ogni padre partecipa a **esattamente una** associazione". Se il padre non ha chiave, aggiungine una artificiale |

### 3.3 Attributi multivalore e composti
- **Multivalore** → nuova **entità** + associazione: lato entità originale con la cardinalità dell'attributo (es. (1,N)); lato nuova entità (1,1) se il valore non è condiviso, (1,N)/(0,N) se può esserlo.
- **Composto** → si "appiattisce" nei suoi sotto-attributi (Indirizzo → Via, Città, CAP).

### 3.4 Identificatori primari
Per ogni entità con più chiavi scegli la primaria:
1. **niente opzionalità** (nessun attributo che può essere NULL);
2. **semplicità** (pochi attributi);
3. usata nelle **operazioni frequenti**.

Le altre restano come vincoli **UNIQUE**. Se nessuna va bene (chiave lunga che si propagherebbe in molte tabelle, o tutte opzionali) → **chiave artificiale** (`IdX`), e la chiave naturale resta UNIQUE.

---

## 4. Traduzione in tabelle

### 4.1 Regole

| Costrutto | Diventa | Template |
|---|---|---|
| **Entità** | Tabella | E(<u>Chiave</u>, Attr1, Attr2\*, …) |
| Associazione **molti a molti** (anche ricorsiva, n-aria) | Tabella propria; chiave = chiavi delle entità | R(<u>KeyE1</u>, <u>KeyE2</u>, AttrR) |
| Associazione **uno a molti** E1 (x,1) — E2 (x,N) | Colonne in **E1** (lato "1"): chiave di E2 + attributi di R | E1(<u>K1</u>, …, **K2**, AttrR); se E1 partecipa con (0,1) → K2\*, AttrR\* |
| Associazione **uno a uno** | Colonne nella tabella con partecipazione **obbligatoria**; FK **UNIQUE** | E2(<u>K2</u>, …, **K1** UNIQUE); se entrambe opzionali, anche tabella separata con una FK UNIQUE |
| **Identificazione esterna** | La chiave dell'entità identificante **entra nella chiave** | Camera(<u>Numero</u>, <u>Hotel</u>, Piano) |
| **Ricorsiva** | Due colonne verso la stessa tabella, con i **nomi dei ruoli** | Propedeuticità(<u>Insegnamento</u>, <u>Propedeutico</u>) |

### 4.2 Come scrivere la risposta

```
SEDE(Nome, Indirizzo, Telefono)                 ← chiave sottolineata
AULA(Nome, Sede, Piano, Capienza, SO*, Versione*)  ← * = ammette NULL
    FK: Sede → SEDE(Nome)
LEZIONE(Insegnamento, Data, OraInizio, OraFine, Docente, NomeAula, SedeAula)
    FK: Insegnamento → INSEGNAMENTO(Sigla)
    FK: (NomeAula, SedeAula) → AULA(Nome, Sede)
    UNIQUE (NomeAula, SedeAula, Data, OraInizio)
Altri vincoli: OraFine > OraInizio; …
```

- **Ogni FK** va dichiarata, anche quelle composte (le colonne nello stesso ordine della chiave referenziata).
- Una FK che deriva da una partecipazione **(0,1)** ha l'asterisco.
- Le chiavi alternative scartate diventano **UNIQUE**.
- Riporta fra gli "altri vincoli" quelli non esprimibili in ER che restano tali, e quelli nuovi della ristrutturazione (es. "Razza non nulla se e solo se Tipo = cane").

> [!tip] Un vincolo non esprimibile in ER può diventare esprimibile nel relazionale
> Esempio: "il docente della lezione deve erogare l'insegnamento" → FK `(Insegnamento, Docente) → EROGAZIONE`. "In un torneo un giocatore gioca per una sola squadra" → chiave di ROSA = (Giocatore, Torneo) **senza** Squadra.

---

## 5. Checklist finale ed errori tipici

**Schema ER**
- [ ] Ogni informazione del testo è nello schema; niente informazioni inventate.
- [ ] Ogni entità ha **almeno una chiave**; nessuna associazione ha una chiave.
- [ ] Ogni chiave esterna passa per un ramo **(1,1)**.
- [ ] Nessun attributo opzionale o multivalore dentro una chiave.
- [ ] Cardinalità su **tutti** i rami, scritte vicino all'entità giusta.
- [ ] Nessuna coppia che "si ripete" modellata come associazione (altrimenti → reifica).
- [ ] Attributi della coppia sull'associazione, non su un'entità.
- [ ] Ogni generalizzazione ha il tipo (t/p, e/s); le figlie non ripetono gli attributi del padre.
- [ ] Vincoli non esprimibili e interpretazioni scritti.

**Ristrutturazione**
- [ ] Nessuna generalizzazione, nessun attributo multivalore o composto residuo.
- [ ] Accorpamento del padre nelle figlie **solo** se la generalizzazione è totale.
- [ ] Ridondanze discusse (eliminate o mantenute con motivazione).
- [ ] Una chiave primaria per entità.

**Schema relazionale**
- [ ] Le associazioni molti a molti hanno una tabella; le uno a molti **no**.
- [ ] La FK di una uno a molti sta nella tabella del lato **"1"** (chi partecipa con max 1).
- [ ] Asterisco sugli attributi opzionali e sulle FK da partecipazioni (0,1).
- [ ] Tutte le FK dichiarate; UNIQUE sulle chiavi alternative e sulle FK delle uno a uno.

> [!warning] Gli errori più frequenti
> 1. Mettere la FK dal lato sbagliato in una uno a molti (Squadra con colonna Giocatore).
> 2. Dimenticare la reificazione quando il testo dice "più volte".
> 3. Chiave esterna con cardinalità (0,N) o (1,N).
> 4. Tabella per ogni associazione, anche uno a molti.
> 5. Attributi copiati sia nel padre sia nelle figlie.
> 6. Generalizzazione per tipi che non hanno nulla di proprio (basta un attributo).
> 7. Dimenticare i vincoli non esprimibili (sono punti facili).

---

## 6. Esempio svolto completo — Scuola di musica

> [!note] Testo
> Una scuola di musica vuole gestire i propri corsi. Di ogni corso si conosce un codice univoco, il nome, lo strumento insegnato e il livello (base, intermedio, avanzato). Ogni corso è tenuto da un solo insegnante; un insegnante può tenere più corsi. Degli insegnanti si conoscono CF, nome, cognome, uno o più numeri di telefono e la data di assunzione. Gli allievi sono identificati da un numero di tessera; se ne conoscono nome, cognome, data di nascita ed eventualmente l'email. Degli allievi minorenni si registrano anche nome e telefono di un genitore di riferimento. Un allievo si iscrive a uno o più corsi; per ogni iscrizione si registra la data. Un allievo può iscriversi di nuovo allo stesso corso in anni diversi e si vuole conservare lo storico. Le lezioni di ogni corso sono numerate progressivamente (lezione 1, 2, … del corso) e se ne conoscono data, ora e aula. Le aule sono identificate da un nome e se ne conosce la capienza.

### Passo 1 — Annotazione

| Frase | Costrutto |
|---|---|
| "codice univoco, nome, strumento, livello" | Entità **Corso**, chiave Codice; Strumento è solo un nome → **attributo**; Livello → attributo con valori ammessi |
| "tenuto da un solo insegnante; un insegnante può tenere più corsi" | Associazione **Docenza**: Corso (1,1), Insegnante (0,N) |
| "uno o più numeri di telefono" | Attributo **multivalore** Telefono (1,N) |
| "eventualmente l'email" | Email **(0,1)** |
| "degli allievi minorenni si registrano anche…" | **Sottoinsieme** Minorenne di Allievo |
| "di nuovo allo stesso corso in anni diversi… storico" | **Reificazione**: Iscrizione diventa entità |
| "lezioni numerate progressivamente **del corso**" | **Identificazione esterna**: Lezione ⟨Numero, Corso⟩ |
| "e se ne conoscono… aula" | Associazione Lezione (1,1) — Aula |

### Passo 2 — Schema ER

```mermaid
flowchart LR
    INS["Insegnante<br/>● CF · Nome · Cognome<br/>DataAssunzione · Telefono (1,N)"]
    COR["Corso<br/>● Codice · Nome<br/>Strumento · Livello"]
    ALL["Allievo<br/>● Tessera · Nome · Cognome<br/>DataNascita · Email (0,1)"]
    MIN["Minorenne<br/>NomeGenitore · TelGenitore"]
    ISC["Iscrizione<br/>Anno · Data<br/>● ⟨Allievo, Corso, Anno⟩"]
    LEZ["Lezione<br/>Numero · Data · Ora<br/>● ⟨Numero, Corso⟩"]
    AUL["Aula<br/>● Nome · Capienza"]
    DOC{Docenza}
    IA{I-A}
    IC{I-C}
    CAL{Calendario}
    SVO{Svolgimento}
    INS ---|"(0,N)"| DOC ---|"(1,1)"| COR
    ALL ---|"(1,N)"| IA ---|"(1,1)"| ISC
    ISC ---|"(1,1)"| IC ---|"(0,N)"| COR
    LEZ ---|"(1,1)"| CAL ---|"(0,N)"| COR
    LEZ ---|"(1,1)"| SVO ---|"(0,N)"| AUL
    MIN -->|"sottoinsieme"| ALL
```

| Entità | Attributi | Chiave |
|---|---|---|
| Insegnante | CF, Nome, Cognome, DataAssunzione, Telefono (1,N) | ⟨CF⟩ |
| Corso | Codice, Nome, Strumento, Livello | ⟨Codice⟩ |
| Allievo | Tessera, Nome, Cognome, DataNascita, Email (0,1) | ⟨Tessera⟩ |
| Minorenne ⊂ Allievo | NomeGenitore, TelGenitore | (ereditata) |
| Iscrizione (reificata) | Anno, Data | ⟨Allievo, Corso, Anno⟩ (esterna) |
| Lezione | Numero, Data, Ora | ⟨Numero, Corso⟩ (esterna) |
| Aula | Nome, Capienza | ⟨Nome⟩ |

| Associazione | Cardinalità | Note |
|---|---|---|
| Docenza (Insegnante–Corso) | Insegnante (0,N) · Corso (1,1) | un insegnante appena assunto può non avere corsi (interpretazione) |
| I-A (Allievo–Iscrizione) | Allievo (1,N) · Iscrizione (1,1) | "si iscrive a uno o più corsi" |
| I-C (Iscrizione–Corso) | Iscrizione (1,1) · Corso (0,N) | un corso nuovo può non avere iscritti |
| Calendario (Lezione–Corso) | Lezione (1,1) · Corso (0,N) | identificante |
| Svolgimento (Lezione–Aula) | Lezione (1,1) · Aula (0,N) | |

**Interpretazioni**: un allievo si iscrive a un certo corso al più una volta per anno (per questo Anno è nella chiave di Iscrizione); Ora è l'ora di inizio della lezione.

**Vincoli non esprimibili**
- RV1: Livello ∈ {base, intermedio, avanzato}.
- RV2: un'aula non ospita due lezioni nella stessa data e ora.
- RV3: un allievo è Minorenne se e solo se ha meno di 18 anni (si ricava da DataNascita).
- RV4: la Data di un'iscrizione cade nell'Anno indicato.

### Passo 3 — Ristrutturazione (solo le modifiche)

1. **Ridondanze**: nessuna (l'età non è memorizzata: si calcola da DataNascita).
2. **Sottoinsieme Minorenne**: accorpato nel padre → Allievo riceve `NomeGenitore (0,1)` e `TelGenitore (0,1)`. Non serve un attributo Tipo: l'appartenenza si ricava da DataNascita.
3. **Telefono multivalore**: nuova entità `Telefono` (● Numero) con associazione `Recapito`: Insegnante (1,N) · Telefono (1,1) (interpretazione: un numero appartiene a un solo insegnante).
4. **Identificatori**: tutti quelli già scelti (Iscrizione mantiene la chiave composta: si propaga in una sola tabella).

### Passo 4 — Schema relazionale

- INSEGNANTE(<u>CF</u>, Nome, Cognome, DataAssunzione)
- TELEFONO(<u>Numero</u>, Insegnante)
  FK: Insegnante → INSEGNANTE(CF)
- CORSO(<u>Codice</u>, Nome, Strumento, Livello, Insegnante)
  FK: Insegnante → INSEGNANTE(CF)
- ALLIEVO(<u>Tessera</u>, Nome, Cognome, DataNascita, Email\*, NomeGenitore\*, TelGenitore\*)
- ISCRIZIONE(<u>Allievo</u>, <u>Corso</u>, <u>Anno</u>, Data)
  FK: Allievo → ALLIEVO(Tessera); Corso → CORSO(Codice)
- AULA(<u>Nome</u>, Capienza)
- LEZIONE(<u>Corso</u>, <u>Numero</u>, Data, Ora, Aula)
  FK: Corso → CORSO(Codice); Aula → AULA(Nome)
  UNIQUE (Aula, Data, Ora) ← il vincolo RV2 diventa esprimibile

**Altri vincoli**: Livello ∈ {base, intermedio, avanzato}; NomeGenitore e TelGenitore entrambi nulli o entrambi non nulli, e non nulli solo per gli allievi minorenni; ogni insegnante compare in almeno una riga di TELEFONO (dalla cardinalità (1,N)).

> [!tip] Cosa notare in questo esempio
> - **Docenza** (uno a molti) **non** è diventata una tabella: è la colonna `Insegnante` in CORSO.
> - **Iscrizione** e **Lezione** hanno chiavi composte perché identificate esternamente.
> - Il vincolo "un'aula, una lezione per orario" è passato da non esprimibile in ER a **UNIQUE** nel relazionale.
