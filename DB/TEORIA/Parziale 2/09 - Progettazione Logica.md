# 09 - Progettazione Logica

> Fonte: [[09 - Progettazione Logica.pdf]]
> Slide tratte in parte da Atzeni, Ceri, Fraternali, Paraboschi, Torlone — *Basi di dati*, McGraw-Hill

**Argomenti**
1. Ristrutturazione dello schema ER (ridondanze, generalizzazioni, attributi multivalore, identificatori primari)
2. Traduzione verso il modello relazionale
3. Esercitazione completa (vendite all'asta) ed esercizi di traduzione

---

# Introduzione

## Dove siamo nel percorso di progettazione

```
Requisiti della base di dati
        │  Progettazione concettuale   ← lezioni 07–08
        ▼
  Schema concettuale
        │  Progettazione LOGICA        ← questa lezione
        ▼
  Schema logico
        │  Progettazione fisica
        ▼
  Schema fisico
```

## Input e output

![[DB09-io.png|620]]

| Ingresso | Uscita |
|---|---|
| **Schema concettuale** (ER) | **Schema logico** (tabelle) |
| **Modello logico** (es. relazionale) | **Documentazione** associata |
| **Carico applicativo**: dati, operazioni e query più frequenti | |

## Obiettivo e problematiche

- **Obiettivo**: tradurre lo schema concettuale in uno schema logico che rappresenti gli **stessi dati** in maniera **corretta ed efficiente**.
- **Problema**: non tutti i costrutti ER possono essere tradotti direttamente in uno schema relazionale (ad esempio **non è possibile tradurre le gerarchie**).

## Le due fasi

![[DB09-fasi.png|520]]

1. **Ristrutturazione dello schema ER** (prima): usa il carico applicativo e produce uno **schema ER ristrutturato**, senza costrutti intraducibili.
2. **Traduzione nel modello logico** (poi): dallo schema ristrutturato alle tabelle.

---

# Parte 1 — Ristrutturazione dello schema ER

Le attività, nell'ordine:

| # | Attività | Cosa elimina o decide |
|---|---|---|
| 1 | **Analisi delle ridondanze** | Se tenere o togliere informazioni derivabili |
| 2 | **Eliminazione delle generalizzazioni** | Le gerarchie (non esistono nel relazionale) |
| 3 | **Eliminazione degli attributi multivalore** | Attributi con cardinalità massima N |
| 4 | **Scelta degli identificatori primari** | Una sola chiave primaria per entità |

## 1.1 Analisi delle ridondanze

> [!definition] Ridondanza
> Una ridondanza in uno schema ER è un'informazione **significativa ma derivabile** da altre.

In questa fase si decide se **eliminare** le ridondanze presenti, **mantenerle** o anche **introdurne di nuove**.

### Vantaggi e svantaggi

![[DB09-ridondanze-pro-contro.png|560]]

| | Effetto | Esempio |
|---|---|---|
| ✅ **Vantaggio** | **Interrogazioni più semplici** | Il numero di dipendenti di ACME si legge direttamente, senza contare gli impiegati |
| ❌ Svantaggio | **Aggiornamenti più pesanti** | Ogni assunzione o licenziamento richiede due modifiche (riga in IMPIEGATO + NumDip in AZIENDA) |
| ❌ Svantaggio | **Più spazio occupato** | Un valore in più memorizzato per ogni azienda |
| ❌ Svantaggio | **Possibili inconsistenze** | Se un aggiornamento viene dimenticato, il valore non è più corretto (NumDip = 3 ma 4 impiegati) |

### Forme di ridondanza

- **Attributi derivabili**:
  - da **altri attributi della stessa** entità (o associazione);
  - da attributi di **altre** entità (o associazioni);
- **Associazioni derivabili** dalla composizione di altre (più in generale: **cicli** di associazioni).

**Attributo derivabile dalla stessa entità**
- `Fattura` (Importo netto, IVA, Importo lordo): Importo lordo = Importo netto + IVA.
- `Persona` (Codice fiscale, Data di nascita, **Età**): Età = oggi − Data di nascita.

**Attributo derivabile da altra entità**

```
  ○ ID_A   ○ Importo totale        ○ Quantità          ○ Prezzo  ○ ID_P
┌──────────┐ (1,N)   ◇─────────────◇   (0,N) ┌──────────┐
│ Acquisto │─────────◇ Composizione ◇────────│ Prodotto │
└──────────┘         ◇─────────────◇         └──────────┘
```

Importo totale = Σ (Quantità × Prezzo) sui prodotti che compongono l'acquisto.

### Ridondanza dovuta a ciclo

```
                     ◇ Docenza ◇
          (0,N) ┌───────────────────────────────┐ (0,N)
┌──────────┐ (0,N)  ◇ Frequenza ◇ (1,N) ┌───────┐ (1,1) ◇ Insegnamento ◇ (0,N) ┌────────────┐
│ Studente │────────────────────────────│ Corso │──────────────────────────────│ Professore │
└──────────┘                            └───────┘                              └────────────┘
```

Il percorso Studente–Frequenza–Corso–Insegnamento–Professore equivale al collegamento diretto `Docenza`: i professori di uno studente sono i professori dei corsi che frequenta.

> [!important] Decidere guardando il carico applicativo
> Una ridondanza si **mantiene** se velocizza operazioni frequenti più di quanto appesantisca gli aggiornamenti; altrimenti si **elimina**.

**Caso 1 — `Docenza` va eliminata**

![[DB09-ciclo-docenza.png|680]]

| Operazione | Frequenza | Senza Docenza | Con Docenza |
|---|---|---|---|
| Professori di uno studente | ~500 volte al giorno (consultazione occasionale) | Legge i suoi corsi (una decina) e il professore di ciascuno: pochi accessi | Lettura diretta, ma il guadagno è minimo |
| Iscrizione a un corso | 20.000 volte al giorno (nel periodo delle iscrizioni) | Un inserimento in Frequenza | Un inserimento in Frequenza + controllo e inserimento in Docenza |
| Cambio del professore di un corso | Qualche volta a semestre | Si modifica una riga di Insegnamento | Vanno aggiornate le righe di Docenza di tutti gli studenti del corso (centinaia): rischio di incoerenze |

→ **Conviene eliminare `Docenza`**: la lettura è già economica, mentre la ridondanza appesantisce gli aggiornamenti.

**Caso 2 — `Fruizione` va mantenuta**

![[DB09-ciclo-fruizione.png|680]]

Utente (0,N) — Ascolto — (0,N) Brano (1,1) — Interpretazione — (1,N) Artista; la ridondanza `Fruizione` collega direttamente Utente (0,N) e Artista (0,N).

| Operazione | Frequenza | Senza Fruizione | Con Fruizione |
|---|---|---|---|
| Mostrare gli artisti ascoltati | 10 milioni di volte al giorno (ogni apertura della home dell'app) | Legge tutti i suoi ascolti (anche migliaia), risale all'artista di ogni brano ed elimina i doppioni | Legge direttamente le poche righe di Fruizione relative a quell'utente |
| Registrare un ascolto | 50 milioni di volte al giorno | Un inserimento in Ascolto | Un inserimento in Ascolto + un controllo in Fruizione; nuova riga solo la prima volta che l'utente ascolta quell'artista |

→ **Conviene mantenere `Fruizione`**: la lettura diventa molto più veloce, mentre la scrittura costa quasi uguale.

> [!note] In generale
> - **Non tutte** le ridondanze vanno eliminate.
> - Ma se si mantiene una ridondanza **occorre motivarne l'utilità**, ad esempio: "mantengo `Iscrizione` perché molte query riguardano direttamente quella informazione".

## 1.2 Eliminazione delle generalizzazioni

Il modello relazionale **non può rappresentare direttamente le generalizzazioni**, mentre entità e associazioni sono direttamente rappresentabili. Si eliminano quindi le gerarchie sostituendole con entità e associazioni. **Tre alternative**:

1. **Accorpamento delle figlie nel genitore**;
2. **Accorpamento del genitore nelle figlie**;
3. **Sostituzione della generalizzazione con associazioni**.

**Schema di partenza** (astratto):

```
     ● A01  ○ A02
   ┌────┐          ┌────┐
   │ E0 │──◇ R1 ◇──│ E3 │
   └─▲──┘          └────┘
 ┌───┴────┐
┌┴─┐    ┌─┴┐          ┌────┐
│E1│    │E2│──◇ R2 ◇──│ E4 │
└──┘    └──┘          └────┘
○ A11   ○ A21
```

### Alternativa 1 — Accorpamento delle figlie nel genitore

![[DB09-accorp-figlie-schema.png|560]]

- Gli attributi delle figlie (`A11`, `A21`) passano al genitore come attributi **opzionali (0,1)**.
- Si aggiunge un attributo **`TIPO`** che dice a quale figlia appartiene l'istanza.
- Le associazioni delle figlie (`R2`) passano al genitore con cardinalità minima **0**.

> [!tip] Quando conviene
> Quando c'è **poca distinzione** tra figlie e padre: molti attributi in comune, pochi delle singole figlie.

I valori ammessi per `TIPO` dipendono dal tipo di generalizzazione:

| Generalizzazione | Valori di TIPO |
|---|---|
| (t,e) | E1 oppure E2 |
| (p,e) | E1, E2 oppure NULL |
| (t,s) | E1, E2 oppure "entrambe" |
| (p,s) | E1, E2, "entrambe" oppure NULL |

(Le ultime due righe sono un'estensione dell'esempio delle slide, che cita solo T-E e P-E.)

**Esempio** — `Persona` (p,e) → `Studente` (Matricola), `Docente` (Stipendio), con `Docente` (1,1) — Afferenza — (1,N) `Dipartimento`:

![[DB09-accorp-figlie-prima.png|520]]

↓

![[DB09-accorp-figlie-dopo.png|520]]

`Persona` ottiene `Matricola` (0,1), `Stipendio` (0,1) e `Tipo` ∈ {Studente, Docente, NULL}; `Afferenza` ora parte da `Persona` con cardinalità **(0,1)** (le persone che non sono docenti non afferiscono).

### Alternativa 2 — Accorpamento del genitore nelle figlie

![[DB09-accorp-genitore-schema.png|560]]

- Gli attributi del genitore (`A01`, `A02`) vengono **copiati in ciascuna figlia**; il genitore sparisce.
- Ogni associazione del genitore (`R1`) si **sdoppia**, una per figlia (`R11`, `R12`).

> [!tip] Quando conviene
> Quando c'è **molta distinzione** tra figlie e padre. È possibile **solo con generalizzazione totale**.

**Esempio con generalizzazione totale** — `Utente` (Username, Email) (1,1) — Sottoscrizione — (0,N) `Piano`; `Utente` (t,s) → `Acquirente` (IndirizzoSped), `Venditore` (IBAN), con `Venditore` (1,N) — Pubblicazione — (1,1) `Articolo`:

![[DB09-accorp-genitore-prima.png|520]]

> [!warning] Soluzione sbagliata — mantenere una sola `Sottoscrizione`
> ![[DB09-accorp-genitore-sbagliata.png|620]]
> **Semantica diversa**: così `Sottoscrizione` diventa una **ternaria**, in cui ogni occorrenza mette insieme un acquirente, un venditore e un piano, come se il piano fosse condiviso dalla coppia. Invece ogni utente sottoscrive il proprio piano, indipendentemente dagli altri: servono **due associazioni binarie**.

**Soluzione corretta**: `Sottoscrizione A.` (Acquirente (1,1) – Piano (0,N)) e `Sottoscrizione V.` (Venditore (1,1) – Piano (0,N)); `Username` ed `Email` sono copiati in entrambe le figlie.

![[DB09-accorp-genitore-corretta.png|620]]

> [!warning] Con generalizzazione parziale non si può fare
> ![[DB09-accorp-genitore-parziale.png|620]]
> Con `Persona` (p,e) → `Studente`, `Docente`: una persona che non è né studente né docente (es. il personale tecnico) **non ha più un'entità** in cui essere memorizzata → **l'informazione va persa**.

### Alternativa 3 — Sostituzione della generalizzazione con associazioni

![[DB09-sost-assoc-schema.png|560]]

- Genitore e figlie restano **entità distinte**, collegate da nuove associazioni binarie (`RG1`, `RG2`).
- Il genitore partecipa con **(0,1)**, ogni figlia con **(1,1)**; le figlie sono identificate **esternamente** tramite il genitore.

> [!tip] Quando conviene
> Quando c'è **molta distinzione tra le figlie**.

**Esempio 1** — `Contenuto` (Codice, Titolo, Anno) (0,N) — Visualizzazione (Data, Dispositivo) — (0,N) `Utente`; `Contenuto` (t,e) → `Film` (Durata, Regista), `Serie` (NumeroStagioni, InCorso):

![[DB09-sost-contenuto-prima.png|560]]

↓

![[DB09-sost-contenuto-dopo.png|620]]

Contenuto (0,1) — `Tipo film` — (1,1) Film e Contenuto (0,1) — `Tipo serie` — (1,1) Serie.
**Vincolo esterno** (da t,e): ogni `Contenuto` partecipa a **esattamente una** tra `Tipo film` e `Tipo serie`.

**Esempio 2** — `Cliente` (Telefono, Indirizzo) (t,e) → `Privato` (CF, Nome), `Azienda` (Partita IVA, Ragione sociale), con Cliente (0,N) — Recensione — (0,N) Prodotto:

![[DB09-sost-cliente-prima.png|560]]

↓

![[DB09-sost-cliente-dopo.png|620]]

`Cliente` **non aveva una propria chiave** (ammesso per una generalizzazione totale, vedi [[08 - Generalizzazioni in E-R#1.5 Altre proprietà|08]]): ora è un'entità autonoma, quindi gli si aggiunge una chiave **artificiale** `IdCliente`. Vincolo esterno: ogni `Cliente` partecipa a esattamente una tra `Profilo privato` e `Profilo aziendale`.

### Confronto fra le tre alternative (sintesi aggiunta, non presente nelle slide)

| Alternativa | Quando conviene | Vincoli | Costi |
|---|---|---|---|
| **1. Figlie nel genitore** | Poca distinzione fra figlie e padre | Sempre applicabile | Valori NULL per gli attributi delle figlie; serve l'attributo TIPO |
| **2. Genitore nelle figlie** | Molta distinzione fra figlie e padre | **Solo** generalizzazione **totale** | Associazioni del genitore sdoppiate; con generalizzazione sovrapposta i dati comuni si ripetono |
| **3. Sostituzione con associazioni** | Molta distinzione fra le figlie | Sempre applicabile | Servono vincoli esterni (es. "esattamente una" per t,e); più join |

## 1.3 Eliminazione degli attributi multivalore

Un attributo **multivalore** si trasforma in una **nuova entità**, legata all'entità originaria da un'associazione.

**Esempio** — `Agenzia` (Nome, Indirizzo, Città, **Telefono (1,N)**):

```
Prima:   ┌─────────┐── ○ Nome
         │ Agenzia │── ○ Indirizzo
         └─────────┘── ○ Città
                    └── ○ Telefono (1,N)

Dopo:    ┌─────────┐ (1,N)  ◇─────────◇  (1,N) oppure (1,1) ┌──────────┐
         │ Agenzia │────────◇ Utenza  ◇──────────────────────│ Telefono │── ● Numero
         └─────────┘        ◇─────────◇                      └──────────┘
```

- Lato `Agenzia`: **(1,N)**, la cardinalità dell'attributo.
- Lato `Telefono`: **(1,N)** se lo stesso numero può essere condiviso da più agenzie, **(1,1)** altrimenti.

## 1.4 Scelta degli identificatori primari

Operazione **indispensabile** per la traduzione nel modello relazionale.

**Criteri** per scegliere la chiave primaria fra gli identificatori candidati:
- **assenza di opzionalità** (nessun valore NULL);
- **semplicità** (pochi attributi);
- **utilizzo nelle operazioni più frequenti o importanti**.

Se nessuno degli identificatori soddisfa i requisiti si introduce una **chiave artificiale** (un codice).

> [!example] Esempio 1 — `Automobile`
> Attributi: Targa, NumeroTelaio, CodiceTelepass (0,1), Marca, Modello, Colore.
> **Operazioni**: ogni giorno accessi ZTL e multe, registrati leggendo la targa; raramente il richiamo dal produttore, per numero di telaio.
>
> ![[DB09-chiave-automobile.png|620]]
>
> | Candidato | Scelta |
> |---|---|
> | **Targa** | 🔑 **Chiave primaria**: obbligatoria, semplice, usata nelle operazioni frequenti |
> | NumeroTelaio | `UNIQUE`: poco usato (solo richiami), ma resta univoco |
> | CodiceTelepass (0,1) | `UNIQUE`: opzionale, univoco quando presente (ammette NULL) |

^ex-chiave-auto

> [!example] Esempio 2 — `Lezione`
> Attributi: Aula, Data, OraInizio, Docente, Argomento, CodiceRegistro (0,1).
> **Candidati**: (Aula, Data, OraInizio), (Docente, Data, OraInizio), CodiceRegistro (0,1).
> **Operazioni**: ogni giorno consultazione e prenotazione delle aule; ogni mese report delle ore svolte da ogni docente.
>
> ![[DB09-chiave-lezione.png|620]]
>
> Nessun candidato è sia semplice sia obbligatorio → **chiave artificiale `IdLezione`**: semplice e obbligatoria, nessuna chiave composta da propagare nelle altre tabelle.
>
> | Candidato | Resta come vincolo |
> |---|---|
> | (Aula, Data, OraInizio) | `UNIQUE`: una sola lezione per aula e orario |
> | (Docente, Data, OraInizio) | `UNIQUE`: un docente non fa due lezioni insieme |
> | CodiceRegistro (0,1) | `UNIQUE`: univoco quando presente (ammette NULL) |

^ex-chiave-lezione

---

# Parte 2 — Traduzione verso il modello relazionale

## 2.1 Idea di base

- Le **entità** diventano **tabelle** sugli stessi attributi (che diventano colonne).
- Le **associazioni** diventano tabelle **solo se sono molti-a-molti**.
  - Quando diventano tabelle, hanno come **chiave gli identificatori delle entità coinvolte** e come altre colonne i loro attributi.
- Le altre associazioni (**uno-a-uno** e **uno-a-molti**) vengono **"inglobate"** in una delle entità che collegano, portandosi dietro i propri attributi.

> [!note] Notazione
> Nelle slide la chiave si **sottolinea** (qui <u>così</u>); un attributo **opzionale** (che ammette NULL) si indica con `*`.

## 2.2 Associazioni molti a molti

```
 ○ Cognome ● Matricola        ○ Data inizio          ● Codice ○ Nome
┌───────────┐ (0,N)  ◇────────────────◇  (1,N) ┌──────────┐
│ Impiegato │────────◇ Partecipazione ◇────────│ Progetto │
└───────────┘        ◇────────────────◇        └──────────┘
 ○ Stipendio                                     ○ Budget
```

- Impiegato(<u>Matricola</u>, Cognome, Stipendio)
- Progetto(<u>Codice</u>, Nome, Budget)
- Partecipazione(<u>Matricola</u>, <u>Codice</u>, DataInizio)

con **vincoli di integrità referenziale** fra:
- `Matricola` in Partecipazione e (la chiave di) Impiegato;
- `Codice` in Partecipazione e (la chiave di) Progetto.

**Nomi più espressivi** per le colonne chiave: Partecipazione(<u>Impiegato</u>, <u>Progetto</u>, DataInizio).

### Associazioni ricorsive molti a molti

`Prodotto` (Codice, Nome, Costo) con `Composizione` ricorsiva, ruoli `Composto` (0,N) e `Componente` (0,N), attributo `Quantità`:

- Prodotto(<u>Codice</u>, Nome, Costo)
- Composizione(<u>Composto</u>, <u>Componente</u>, Quantità)

Entrambe le colonne sono chiavi esterne verso `Prodotto`; i **nomi dei ruoli** le distinguono.

### Associazioni n-arie molti a molti

`Fornitore` (PartitaIVA, Nome) (0,N), `Prodotto` (Codice, Genere) (1,N), `Dipartimento` (Nome, Telefono) (1,N), legati da `Fornitura` (Quantità):

- Fornitore(<u>PartitaIVA</u>, Nome)
- Prodotto(<u>Codice</u>, Genere)
- Dipartimento(<u>Nome</u>, Telefono)
- Fornitura(<u>Fornitore</u>, <u>Prodotto</u>, <u>Dipartimento</u>, Quantità)

## 2.3 Associazioni uno a molti

```
  ● Cognome ● Data nascita        ○ Ingaggio        ○ Città  ● Nome
┌───────────┐ (1,1)  ◇──────────◇  (0,N) ┌─────────┐
│ Giocatore │────────◇ Contratto ◇───────│ Squadra │
└───────────┘        ◇──────────◇        └─────────┘
  ○ Ruolo                                  ○ Colori sociali
```

- Giocatore(<u>Cognome</u>, <u>DataNasc</u>, Ruolo, Squadra, Ingaggio)
- Squadra(<u>Nome</u>, Città, ColoriSociali)

L'associazione è inglobata nell'entità **dal lato (1,1)** (`Giocatore`), che riceve la chiave dell'altra entità (`Squadra`) e gli attributi dell'associazione (`Ingaggio`).
- Vincolo di integrità referenziale fra `Squadra` in Giocatore e la chiave di Squadra.
- Se la cardinalità **minima** dell'associazione è **0**, allora `Squadra` in Giocatore deve **ammettere valore nullo**: con Giocatore **(0,1)** → Giocatore(<u>Cognome</u>, <u>DataNasc</u>, Ruolo, Squadra\*, Ingaggio\*).

## 2.4 Entità con identificazione esterna

```
 ○ Cognome ● Matricola                     ○ Città  ● Nome
┌──────────┐ (1,1)  ◇────────────◇  (1,N) ┌────────────┐
│ Studente │────────◇ Iscrizione ◇────────│ Università │
└──────────┘        ◇────────────◇        └────────────┘
 ○ AnnoDiCorso                              ○ Indirizzo
```

- Studente(<u>Matricola</u>, <u>NomeUniv</u>, Cognome, AnnoDiCorso)
- Università(<u>Nome</u>, Città, Indirizzo)

La chiave dell'entità identificante (`NomeUniv`) **entra nella chiave** dell'entità identificata; vincolo di integrità referenziale fra NomeUniv e Università.

## 2.5 Associazioni uno a uno

```
 ○ Cognome ● Codice          ○ Data inizio         ○ Sede ● Nome
┌───────────┐ (1,1)  ◇───────────◇  (1,1) ┌──────────────┐
│ Impiegato │────────◇ Direzione ◇────────│ Dipartimento │
└───────────┘        ◇───────────◇        └──────────────┘
 ○ Stipendio                                ○ Telefono
```

Varie possibilità: fondere `Direzione` da una parte o dall'altra? Fondere tutto?

| Cardinalità | Traduzione | Vincoli |
|---|---|---|
| Impiegato **(0,1)** · Dipartimento **(1,1)** — *possibilità privilegiata* | Impiegato(<u>Codice</u>, Cognome, Stipendio) · Dipartimento(<u>Nome</u>, Sede, Telefono, **Direttore**, **InizioD**) | Integrità referenziale; **senza valori nulli**; `Direttore` **UNIQUE** (altrimenti lo stesso impiegato potrebbe dirigere più dipartimenti) |
| Impiegato **(0,1)** · Dipartimento **(0,1)** | Impiegato(<u>Codice</u>, Cognome, Stipendio) · Dipartimento(<u>Nome</u>, Sede, Telefono, Direttore\*, InizioD\*) | Integrità referenziale; valori nulli per Direttore; `Direttore` UNIQUE |
| Impiegato **(0,1)** · Dipartimento **(0,1)** — *altro caso* | Impiegato(<u>Codice</u>, Cognome, Stipendio) · Dipartimento(<u>Nome</u>, Sede, Telefono) · **Direzione**(Impiegato, <u>Dipartimento</u>, DataInizio) | Integrità referenziale; `Impiegato` UNIQUE in Direzione |

> [!tip] Regola pratica
> Si ingloba l'associazione nell'entità che vi partecipa con minimo **1** (così la colonna non è mai NULL); la chiave esterna aggiunta va dichiarata **UNIQUE**, altrimenti l'associazione diventerebbe uno a molti. Se entrambi i lati sono opzionali si può usare una tabella separata.

---

# Tabella riassuntiva per gli esercizi

### Ristrutturazione

| Situazione nello schema ER | Cosa fare |
|---|---|
| Attributo calcolabile da altri / ciclo di associazioni | Valutare il carico: **eliminare** se appesantisce gli aggiornamenti, **mantenere** (motivando) se velocizza letture frequenti |
| Generalizzazione con figlie poco diverse dal padre | **Accorpare le figlie nel genitore** (+ TIPO, attributi (0,1)) |
| Generalizzazione **totale** con figlie molto diverse dal padre | **Accorpare il genitore nelle figlie** (associazioni del padre sdoppiate) |
| Figlie molto diverse fra loro / generalizzazione parziale | **Sostituire con associazioni** (genitore (0,1), figlia (1,1)) |
| Attributo multivalore | **Nuova entità** + associazione |
| Più chiavi candidate | Primaria: obbligatoria, semplice, usata spesso; le altre **UNIQUE**; nessuna adatta → **chiave artificiale** |

### Traduzione

| Costrutto ER | Traduzione relazionale |
|---|---|
| Entità | Tabella con i suoi attributi; chiave = identificatore primario |
| Associazione **molti a molti** (anche ricorsiva o n-aria) | Nuova tabella: chiave = chiavi delle entità coinvolte, + attributi dell'associazione |
| Associazione **uno a molti** | Nella tabella del lato **(x,1)**: chiave esterna verso l'altra + attributi dell'associazione; NULL ammessi se il minimo è 0 |
| Associazione **uno a uno** | Nella tabella con partecipazione obbligatoria (meglio): chiave esterna **UNIQUE** |
| Entità con **identificazione esterna** | La chiave dell'entità identificante entra **nella chiave** |
| Attributo opzionale | Colonna con `*` (ammette NULL) |

---

# Esercizi della lezione

**Ristrutturazione**

| # | Esercizio | Dove |
|---|---|---|
| 1 | Trova le ridondanze (utenti, playlist, brani, artisti) | [[#^es-ridondanze-playlist]] |
| 2 | Trova la ridondanza (squadre, giocatori, campionati) | [[#^es-ridondanza-squadre]] |
| 3 | Scegli la chiave primaria: `Automobile` | [[#^ex-chiave-auto]] |
| 4 | Scegli la chiave primaria: `Lezione` | [[#^ex-chiave-lezione]] |

**Esercitazione completa — vendite all'asta**

| # | Esercizio | Dove |
|---|---|---|
| 5 | Schema ER | [[#^es-aste-er]] |
| 6 | Ristrutturazione | [[#^es-aste-ristr]] |
| 7 | Schema relazionale | [[#^es-aste-rel]] |

**Traduzione**

| # | Esercizio | Dove |
|---|---|---|
| 8 | Acquario: tipi di pesce e vasche | [[#^es-tr-acquario]] |
| 9 | Musicisti, strumenti e brani | [[#^es-tr-musicisti]] |
| 10 | Azienda: impiegati, dipartimenti, sedi, progetti | [[#^es-tr-azienda]] |
| 11 | Catena di hotel | [[#^es-tr-hotel]] |

---

## Testi e soluzioni

> [!example]- 1. Trova le ridondanze
> Utente (Username ●, Email, NumeroPlaylist) (0,N) — Creazione — (1,1) Playlist (ID_PL ●, Nome, DurataTotale); Playlist (0,N) — Contenuto (Posizione) — (0,N) Brano (ID_B ●, Titolo, Durata); Artista (ID_A ●, Nome, NumeroBrani) (1,N) — Interpretazione — (1,N) Brano.
>
> ![[DB09-trova-ridondanze.png|620]]
>
> | Attributo ridondante | Si ricava da |
> |---|---|
> | `NumeroPlaylist` | Quante playlist l'utente ha creato (conteggio di Creazione) |
> | `DurataTotale` | Somma delle Durata dei brani contenuti (via Contenuto) |
> | `NumeroBrani` | Quanti brani l'artista interpreta (conteggio di Interpretazione) |

^es-ridondanze-playlist

> [!example]- 2. Trova la ridondanza
> Squadra (Nome ●, Città); Giocatore (CF ●, Nome, Ruolo) (1,1) — Tesseramento (NumeroMaglia) — (1,N) Squadra; Squadra (1,1) — Partecipazione — (1,N) Campionato (Codice ●, Nome, Stagione); Giocatore (1,1) — Iscrizione — (1,N) Campionato.
>
> ![[DB09-trova-ridondanza.png|560]]
>
> **`Iscrizione` è ridondante**: il campionato di un giocatore è quello della sua squadra. Ogni giocatore ha una sola squadra (1,1) e ogni squadra un solo campionato (1,1), quindi il ciclo Giocatore–Tesseramento–Squadra–Partecipazione–Campionato determina già l'iscrizione.

^es-ridondanza-squadre

> [!example]- 5. Vendite all'asta — schema ER
> Gli oggetti hanno un nome, e si conosce il venditore a cui appartengono, il prezzo di partenza e le date di inizio e fine asta. Oggetti diversi possono avere nomi uguali, ma non se sono dello stesso venditore. Di ogni venditore si conosce CF, nome, cognome e telefono. Di ogni offerente CF, nome, cognome e indirizzo di spedizione. Di ogni offerta si conosce l'offerente, l'oggetto, la data e la cifra. Lo stesso offerente può fare più offerte per lo stesso oggetto, purché la cifra sia diversa.
>
> **Passi**
> 1. Entità e associazioni: `Venditore`, `Offerente`, `Oggetto`; `Appartenenza` (Venditore–Oggetto); `Offerta` (Offerente–Oggetto).
> 2. **Generalizzazione** di Venditore e Offerente in `Persona` (CF, Nome, Cognome comuni), di tipo **(t,s)**: una persona può essere entrambi.
> 3. **Materializzazione di `Offerta`**: lo stesso offerente può fare più offerte per lo stesso oggetto → entità collegata da `Presentazione` (con Offerente) e `Ricezione` (con Oggetto).
> 4. Cardinalità: Venditore (1,N) — Appartenenza — (1,1) Oggetto; Offerente (1,N) — Presentazione — (1,1) Offerta; Oggetto (0,N) — Ricezione — (1,1) Offerta.
> 5. Attributi e chiavi:
>
> ![[DB09-aste-er.png|620]]
>
> | Entità | Attributi | Chiave |
> |---|---|---|
> | `Persona` | CF, Nome, Cognome | `<CF>` |
> | `Venditore` | Telefono | (ereditata) |
> | `Offerente` | Indirizzo | (ereditata) |
> | `Oggetto` | Nome, Prezzo partenza, Data inizio asta, Data fine asta | `<Nome, Venditore>` (esterna) |
> | `Offerta` | Cifra, Data | `<Oggetto, Offerente, Cifra>` (esterna) |

^es-aste-er

> [!example]- 6. Vendite all'asta — ristrutturazione
> 1. **Ridondanze**: nessuna.
> 2. **Generalizzazione**: accorpamento delle figlie nel genitore → `Persona` con `Telefono` (0,1), `Indirizzo` (0,1) e `Tipo` ∈ {"Venditore", "Offerente", "Entrambi"} (generalizzazione totale e sovrapposta: niente NULL, c'è il valore "Entrambi"). `Appartenenza` e `Presentazione` partono ora da `Persona` con cardinalità **(0,N)**.
> 3. **Attributi multivalore**: nessuno.
> 4. **Identificatori primari**: quelli già scelti.
>
> ![[DB09-aste-ristrutturato.png|620]]

^es-aste-ristr

> [!example]- 7. Vendite all'asta — schema relazionale
> - Persona(<u>CF</u>, Nome, Cognome, Tipo, Indirizzo\*, Telefono\*)
> - Oggetto(<u>Nome</u>, <u>CF_Venditore</u>, Prezzo_part, Data_inizio, Data_fine)
> - Offerta(<u>Nome_Oggetto</u>, <u>CF_Venditore</u>, <u>CF_Offerente</u>, <u>Cifra</u>, Data)
>
> Vincoli di integrità referenziale: CF_Venditore di Oggetto → Persona; (Nome_Oggetto, CF_Venditore) di Offerta → Oggetto; CF_Offerente di Offerta → Persona.
> *(Le chiavi non sono sottolineate nella slide: sono ricavate dagli identificatori dello schema ER.)*

^es-aste-rel

> [!example]- 8. Acquario — scrivi lo schema relazionale
> TipoPesce (Nome ●, Famiglia) (0,N) — Presenza (Numerosità) — (0,N) Vasca (Nome ●, Sala, Piano, Capienza). Presenza è **molti a molti** → diventa tabella.
>
> - TipoPesce(<u>Nome</u>, Famiglia)
> - Vasca(<u>Nome</u>, Sala, Piano, Capienza)
> - Presenza(<u>TipoPesce</u>, <u>Vasca</u>, Numerosità)
>
> Vincoli di integrità referenziale: da `TipoPesce` di Presenza alla relazione TipoPesce; da `Vasca` di Presenza alla relazione Vasca.

^es-tr-acquario

> [!example]- 9. Musicisti — cardinalità e schema relazionale
> Cardinalità: Musicista (1,N) — Capacità (Anno_inizio) — (0,N) Strumento; Musicista (0,N) — Registrazione (Proprio_spartito) — (0,N) Strumento, (1,N) Brano. Entrambe molti a molti → tabelle.
>
> - Musicista(<u>Nome</u>, <u>Cognome</u>)
> - Strumento(<u>Nome</u>, Tipo)
> - Brano(<u>Titolo</u>, <u>Anno</u>)
> - Capacità(<u>NomeMus</u>, <u>CognomeMus</u>, <u>NomeStrum</u>, Anno_inizio)
> - Registrazione(<u>NomeMus</u>, <u>CognomeMus</u>, <u>NomeStrm</u>, <u>TitoloBrano</u>, <u>AnnoBrano</u>, ProprioStrm)
>
> Vincoli di integrità referenziale verso Musicista, Strumento e Brano.

^es-tr-musicisti

> [!example]- 10. Azienda — scrivi lo schema relazionale
> Schema ER dell'[[07 - Progettazione Concettuale e Modello Entità-Relazione#^es-azienda-card|esercizio 23 della lezione 07]].
>
> - Sede(<u>Città</u>, Via, CAP)
> - Dipartimento(<u>Nome</u>, <u>CittàSede</u>, Telefono, Direttore)
> - Impiegato(<u>Codice</u>, Cognome, NomeDip, CittàDip, Data\*)
> - Progetto(<u>Nome</u>, Budget)
> - Partecipazione(<u>Impiegato</u>, <u>Progetto</u>)
>
> Vincoli di integrità referenziale; `*` indica attributo opzionale.
>
> | Associazione | Come è tradotta |
> |---|---|
> | Composizione (uno a molti, id. esterna) | `CittàSede` entra nella chiave di Dipartimento |
> | Direzione (uno a uno) | Colonna `Direttore` in Dipartimento (lato (1,1)) |
> | Afferenza | Colonne `NomeDip`, `CittàDip` e `Data*` in Impiegato: la traduzione la tratta come **uno a molti** (un impiegato afferisce a un solo dipartimento, come nel dizionario dei dati di [[08 - Generalizzazioni in E-R#2.2 Cosa contiene la documentazione\|08]]) |
> | Partecipazione (molti a molti) | Nuova tabella |

^es-tr-azienda

> [!example]- 11. Catena di hotel — scrivi lo schema relazionale
> Schema ER dell'[[07 - Progettazione Concettuale e Modello Entità-Relazione#^ex-hotel|esempio guidato della lezione 07]].
>
> - Hotel(<u>Nome</u>, Indirizzo, Tel)
> - Camera(<u>Numero</u>, <u>NomeHotel</u>, Piano)
> - Cliente(<u>Cod</u>, Nome, Cognome, Tel)
> - Prenotazione(<u>Data</u>, <u>NumCamera</u>, <u>NomeHotel</u>, CodCliente)
>
> Vincoli di integrità referenziale:
> - tra ⟨NumCamera, NomeHotel⟩ di Prenotazione e la relazione Camera;
> - tra CodCliente di Prenotazione e la relazione Cliente;
> - tra NomeHotel di Camera e la relazione Hotel.
>
> *(Chiavi ricavate dagli identificatori dello schema ER: nella slide non sono sottolineate.)*

^es-tr-hotel
