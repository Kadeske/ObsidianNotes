# 07 - Progettazione Concettuale e Modello Entità-Relazione

> Fonte: [[07 - Progettazione Concettuale e Modello Entità-Relazione.pdf]]
> Slide tratte in parte da Atzeni, Ceri, Fraternali, Paraboschi, Torlone — *Basi di dati*, 4ª ed., McGraw-Hill 2014

**Argomenti**
1. Progettazione concettuale (ciclo di vita, fasi della progettazione, requisiti)
2. ER: entità e associazioni
3. ER: attributi, chiavi e cardinalità
4. Metodo per disegnare uno schema ER ed esercizi guidati

> Generalizzazioni, documentazione e vincoli non esprimibili in ER sono in [[08 - Generalizzazioni in E-R|08]].

---

# Parte 1 — Progettazione concettuale

## 1.1 Perché progettare?

Proviamo a modellare un database scrivendo **direttamente lo schema logico** (le tabelle):
- Da dove cominciamo?
- Come suddividiamo le informazioni in tabelle? Che metodologia seguiamo?

> [!important] Serve una **metodologia di progettazione**
> Partire subito dalle tabelle porta a schemi con ridondanze e anomalie (vedi [[10 - Normalizzazione|10]]). Si parte invece da una rappresentazione **astratta** della realtà (lo schema concettuale) e la si traduce in tabelle solo dopo.

## 1.2 Il ciclo di vita dei sistemi informativi

La progettazione di basi di dati è **una delle attività** del processo di sviluppo dei sistemi informativi, quindi va inquadrata nel loro **ciclo di vita**:
- insieme delle attività svolte da analisti, progettisti e utenti nello sviluppo e nell'uso dei sistemi informativi;
- attività **iterativa**, quindi un *ciclo*: ogni fase può richiedere di tornare su una fase precedente.

```
   Studio di fattibilità
            │
            ▼
   Raccolta e analisi dei requisiti
            │
            ▼
   Progettazione            ◄── (oggetto di queste lezioni)
            │
            ▼
   Realizzazione
            │
            ▼
   Validazione e collaudo
            │
            ▼
   Funzionamento ───────────► (si torna indietro quando serve) ↻
```

## 1.3 Le tre fasi della progettazione

```
Requisiti della base di dati
        │  1. Progettazione CONCETTUALE
        ▼
  Schema concettuale  (modello ER)
        │  2. Progettazione LOGICA
        ▼
  Schema logico       (relazioni / tabelle)
        │  3. Progettazione FISICA
        ▼
  Schema fisico       (tabelle, vincoli e indici nel DBMS)
```

| Fase | Input | Output | Dove |
|---|---|---|---|
| **Concettuale** | Specifica dei requisiti | Schema **ER** | questa lezione e [[08 - Generalizzazioni in E-R\|08]] |
| **Logica** | Schema ER | Schema **relazionale** (tabelle) | [[09 - Progettazione Logica\|09]] |
| **Fisica** | Schema logico | Organizzazione dei file e **indici** | [[04 - Architettura fisica dei DBMS\|04]] |

> [!note] Progettazione fisica
> Serve a **ottimizzare le prestazioni**: organizzazione dei file e scelta degli indici. Le tecniche disponibili **dipendono dal DBMS** utilizzato.

## 1.4 Requisiti

Possibili fonti:
- **Utenti e committenti**, attraverso interviste e documentazione apposita;
- **Documentazione esistente**:
  - normative (leggi, regolamenti di settore);
  - regolamenti interni, procedure aziendali;
  - realizzazioni preesistenti.

---

# Parte 2 — Modello ER: entità e associazioni

## 2.1 Il modello Entità-Relazione

Il **modello ER** è il più diffuso modello concettuale; la rappresentazione è prevalentemente **grafica**. Si basa su:

| Costrutto | Simbolo grafico | Cosa rappresenta |
|---|---|---|
| **Entità** | Rettangolo | Classe di oggetti con esistenza autonoma |
| **Associazione** (*relationship*) | Rombo | Legame logico fra entità |
| **Attributo** | Cerchietto **bianco** ○ | Proprietà elementare |
| **Chiave** (identificatore) | Cerchietto **nero** ● | Attributi che identificano l'entità |

…e altri aspetti: generalizzazioni (lezione [[08 - Generalizzazioni in E-R|08]]), vincoli di integrità, cardinalità.

## 2.2 Entità

> [!definition] Entità
> Classe di oggetti (fatti, persone, cose) della realtà di interesse con **proprietà comuni** (attributi) e con **esistenza "autonoma"**.

| Entità | Esempio di significato |
|---|---|
| `Impiegato` | una persona assunta dall'azienda |
| `Città` | un centro abitato in cui le persone risiedono |
| `Conto corrente` | un rapporto bancario intestato a un cliente |
| `Corso` | un insegnamento seguito dagli studenti |

Le entità **diventeranno tabelle** del database.

### Schema e istanza

| **Entità** | **Occorrenza** (o istanza) |
|---|---|
| Classe di oggetti, persone… "omogenei" | Elemento della classe (l'oggetto, la persona…) |

> Nello schema concettuale si rappresentano le **entità**, non le singole istanze.

### Convenzioni sui nomi
Ogni entità ha un nome che la **identifica univocamente** nello schema:
- nomi **espressivi**;
- opportune convenzioni: nome **al singolare** → ✓ `Impiegato`, ✗ `impiegati`.

## 2.3 Associazioni

> [!definition] Associazione (*relationship*)
> **Legame logico** fra due o più entità, rilevante nell'applicazione di interesse.

Esempi: `Residenza` (fra `Persona` e `Città`), `Esame` (fra `Studente` e `Corso`).
A volte le associazioni diventano tabelle, **ma non sempre** (lo si vedrà in [[09 - Progettazione Logica#2.3 Associazioni uno a molti|09]]).

```
┌──────────┐      ◇──────◇      ┌────────┐
│ Studente │──────◇ Esame ◇─────│ Corso  │
└──────────┘      ◇──────◇      └────────┘
```

### Occorrenze di un'associazione
- Un'occorrenza di un'associazione **binaria** è una **coppia** di occorrenze di entità, una per ciascuna entità coinvolta.
- Un'occorrenza di un'associazione **n-aria** è una **n-upla** di occorrenze di entità.
- Nell'ambito di un'associazione **non ci possono essere occorrenze ripetute**.

**Esempio** — `Studente`–`Esame`–`Corso`:

| Occorrenza di Esame | Studente | Corso |
|---|---|---|
| E1 | S1 | C1 |
| E2 | S2 | C1 |
| E3 | S2 | C3 |
| E4 | S3 | C3 |

S4 non partecipa ad alcun esame, C2 non è legato ad alcuno studente.

> [!warning] Niente ripetizioni
> Se due entità sono legate da un'associazione, **non possono esistere coppie di occorrenze ripetute**:
> - con `Cliente`–`Ordine`–`Prodotto`, un cliente **non** può comprare due volte lo stesso prodotto;
> - con `Persona`–`Residenza`–`Città`, una persona non può risiedere due volte nella stessa città.

### Convenzioni sui nomi
- Nome che identifica univocamente l'associazione nello schema, **espressivo**.
- **Singolare** e, se possibile, **sostantivi invece che verbi**: ✓ `Residenza`, ✗ `Risiede`, ✗ `Residenze`.

### Lo "scheletro" di uno schema ER
Entità e associazioni, senza attributi, bastano già a capire il dominio descritto:

![[DB07-scheletro.png|680]]

> [!question]- Che dominio dei dati descrive? (risposta non presente nelle slide)
> Un'app di **consegna di cibo a domicilio** (tipo Deliveroo/Just Eat): i `Clienti` hanno un `Indirizzo` di domicilio, effettuano `Ordini` composti da `Piatti`; ogni ordine è preparato da un `Ristorante` e consegnato da un `Rider`; i ristoranti hanno un `Menù` di piatti e una `Categoria` (tipologia); i clienti scrivono `Recensioni` che valutano i ristoranti.

^q-scheletro

## 2.4 Reificazione (materializzazione)

Poiché un'associazione **non ammette coppie ripetute**, a volte non va bene così com'è.

> [!question]- Va bene questo modello? `Studente`–`Esame`–`Corso` e `Paziente`–`Visita`–`Medico`
> **No**: uno studente può sostenere più volte l'esame dello stesso corso (es. dopo una bocciatura) e un paziente può essere visitato più volte dallo stesso medico. Con un'associazione si potrebbe memorizzare **una sola** occorrenza per coppia.

^q-reificazione

> [!definition] Reificazione
> Se un'associazione non va bene così com'è, la si **trasforma in entità**, collegata alle entità originarie da nuove associazioni.

![[DB07-reificazione.png|620]]

Ora `Esame` e `Visita` sono entità: le loro occorrenze possono ripetersi per la stessa coppia studente/corso o medico/paziente (distinte, ad esempio, dalla data).

> [!tip] Nomi delle nuove associazioni
> Se non si trovano termini adatti per le nuove associazioni, si possono usare **sigle** (es. `L-P`, `P-A`).

## 2.5 Più associazioni sulle stesse entità

Due entità possono essere legate da **più associazioni** con significati diversi:

```
             ◇ Sede di lavoro ◇
           ┌──────────────────────┐
┌──────────┴┐                    ┌┴──────┐
│ Impiegato │──── ◇ Residenza ◇──│ Città │
└───────────┘                    └───────┘
```

La stessa persona può risiedere in una città e avere sede di lavoro in un'altra.

## 2.6 Associazioni n-arie

Un'associazione può coinvolgere **più di due** entità. Esempio: `Fornitura` fra `Fornitore`, `Prodotto` e `Dipartimento` (il fornitore F fornisce il prodotto P al dipartimento D).

| Occorrenza di Fornitura | Fornitore | Prodotto | Dipartimento |
|---|---|---|---|
| f1 | F1 | P1 | D1 |
| f2 | F2 | P2 | D3 |

## 2.7 Associazioni ricorsive

**Simmetrica** — coinvolge "due volte" la stessa entità:

```
        ◇ Conoscenza ◇
        │            │
        └──┐      ┌──┘
         ┌─┴──────┴─┐
         │ Persona  │
         └──────────┘
```

**Con ruoli** (non simmetrica) — gli archi hanno un'**etichetta**, il ruolo dell'entità nell'associazione:

```
          ◇ Successione ◇
   Successore │       │ Predecessore
            ┌─┴───────┴─┐
            │  Ministro │
            └───────────┘
```

Occorrenze di `Successione`: ⟨S1, S2⟩ (S1 è il successore, S2 il predecessore), ⟨S2, S3⟩. Il primo elemento della coppia è il successore, il secondo il predecessore.

> [!example]- Esercizio — che dominio dei dati descrive? (Calciatore, Ruolo, Partita, Campionato)
> ![[DB07-dominio-calcio.png|560]]
> *(Risposta non presente nelle slide.)* La gestione delle **formazioni** di una squadra di calcio: `Formazione` è un'associazione **ternaria** che indica in quale `Partita` un `Calciatore` ha giocato e con quale `Ruolo`; `Preferenza` indica i ruoli preferiti di ogni calciatore; `Calendario` collega ogni partita al proprio `Campionato`.

^es-dominio-calcio

> [!example]- Esercizio — che dominio dei dati descrive? Perché `Emoji` è un'entità?
> ![[DB07-dominio-social.png|560]]
> *(Risposta non presente nelle slide.)* Un **social network** tipo Instagram: gli `Utenti` pubblicano `Post`, si seguono a vicenda (`Segue` è ricorsiva con ruoli *seguito*/*follower*) e reagiscono ai post; i post hanno `Hashtag` (`Etichetta`).
> `Emoji` è un'entità perché `Reazione` è **ternaria** (Utente, Post, Emoji): così lo stesso utente può reagire allo stesso post con emoji **diverse**. Se l'emoji fosse un attributo di un'associazione binaria Utente–Post, ogni utente potrebbe reagire a un post **una sola volta** (niente coppie ripetute). Inoltre le emoji sono un insieme predefinito di oggetti con esistenza autonoma.

^es-dominio-social

---

# Parte 3 — Attributi, chiavi e cardinalità

## 3.1 Attributi

> [!definition] Attributo
> **Proprietà elementare** di un'entità o di un'associazione, di interesse ai fini dell'applicazione.
> Associa a ogni occorrenza di entità o associazione **un valore** appartenente a un insieme detto **dominio** dell'attributo.

![[DB07-attributo.png|620]]

- `Matricola` e `Cognome` sono attributi dell'**entità** `Studente`.
- `Voto` è un attributo dell'**associazione** `Esame`: ogni occorrenza di `Esame` (es. ⟨60/61/000001, Basi di dati⟩) ha un voto nel dominio {18, …, 30}.

## 3.2 Attributi composti

Raggruppano attributi di una medesima entità o associazione che presentano **affinità** nel loro significato o uso.
Esempio: `Via`, `Numero civico` e `CAP` formano un `Indirizzo`.

```
                  ○ Cognome
┌───────────┐    ○ Età
│ Impiegato │──── Indirizzo ⬭ ──○ Via
└───────────┘                 ──○ Numero
                              ──○ CAP
```

## 3.3 Identificatori (chiavi)

> [!definition] Identificatore (chiave) di un'entità
> "Strumento" per l'**identificazione univoca** delle occorrenze di un'entità. È costituito da:
> - **identificazione interna**: attributi dell'entità stessa, e/o
> - **identificazione esterna**: attributi di un'**altra entità** direttamente collegata tramite un'associazione.

- **Ogni entità deve possedere almeno una chiave**, ma può averne più di una: nella progettazione logica si sceglierà qual è la **chiave primaria** ([[09 - Progettazione Logica#1.4 Scelta degli identificatori primari|09]]).
- **Le associazioni non hanno chiave**: un'occorrenza di associazione è già identificata dalle occorrenze delle entità che collega (e non ci sono coppie ripetute).

### Identificatori interni
- `Automobile` → chiave `Targa`.
- `Persona` → chiave composta `<Cognome, Nome, Data nascita>` (nessuno dei tre basta da solo).

Nel disegno una chiave **composta** si indica con una linea che unisce gli attributi e termina con un pallino nero.

![[DB07-attributi-chiave.png|620]]

- `Studente` ha **2 chiavi**: `<Matricola>` e `<Cognome>`.
- `Corso` ha **una sola chiave**, composta: `<Cod, Nome>`.

**Esempi di occorrenze**

| Studente | Corso | Esame (Data, Voto) |
|---|---|---|
| S1: 34567, Rossi Mario | C1: Inf205, Basi di dati | ⟨S1, C1⟩: 25/07/2026, 26 |
| S2: 46742, Neri Piero | C2: Inf310, Reti di calcolatori | ⟨S2, C2⟩: 12/09/2026, 28 |

### Identificatori esterni

> [!definition] Identificazione esterna
> L'entità è identificata (**in tutto o in parte**) usando gli identificatori di un'**altra entità** a cui è collegata direttamente tramite un'associazione.

![[DB07-chiave-esterna-hotel.png|560]]

Il numero di camera non basta (la camera 102 esiste sia all'hotel Aurora sia al Lido): **chiave di `Camera` = `<Numero, Hotel.Nome>`**.

Altro esempio: lo studente è identificato dalla sua `Matricola` e dalla chiave di `Università` → **chiave di `Studente` = `<Matricola, Università.Nome>`**. La linea della chiave attraversa l'associazione `Iscrizione` per indicare la chiave dell'entità collegata.

## 3.4 Cardinalità delle associazioni

> [!definition] Cardinalità
> Coppia di valori **(min, max)** associata a ogni entità che partecipa a un'associazione. Specifica il **numero minimo e massimo di occorrenze dell'associazione** cui ciascuna occorrenza dell'entità può partecipare.

![[DB07-cardinalita-residenza.png|620]]

`Persona (1,1) — Residenza — (0,N) Città`: ogni persona ha **esattamente una** residenza; ogni città ha **da 0 a N** residenti (Milano 3, Roma 1, Torino 0).

> [!warning] Dove si scrive la cardinalità
> La coppia scritta **vicino a un'entità** dice a quante occorrenze dell'associazione partecipa **ogni occorrenza di quell'entità**. In `Impiegato (2,5) — Assegnamento — (0,50) Incarico`: ogni impiegato ha da 2 a 5 incarichi; ogni incarico è assegnato da 0 a 50 impiegati.

### I tre simboli usati

Per semplicità si usano solo tre simboli:
- **0 e 1** per la cardinalità **minima**:
  - 0 = partecipazione **opzionale**;
  - 1 = partecipazione **obbligatoria**;
- **1 e N** per la **massima** ("N" non pone alcun limite).

![[DB07-cardinalita-simboli.png|480]]

| Cardinalità | Significato | Esempio |
|---|---|---|
| **(0,1)** | al più uno | Ordine → Recensione |
| **(0,N)** | nessuno o tanti | Cliente → Ordine |
| **(1,1)** | esattamente uno | Ordine → Rider |
| **(1,N)** | almeno uno | Ordine → Piatto |

`Impiegato (1,N) — Assegnamento — (1,1) Incarico`:
- a ogni impiegato si possono assegnare da 1 a N (illimitati) incarichi;
- ogni incarico è assegnato a uno e un solo impiegato.

### Cardinalità e identificazione esterna

> [!important] Regola
> Un'**identificazione esterna** è possibile **solo** attraverso un'associazione a cui l'entità da identificare partecipa con cardinalità **(1,1)**.

![[DB07-id-esterno-cardinalita.png|560]]

- Minimo 0: una camera senza hotel non sarebbe identificabile.
- Massimo N: se la camera 102 fosse legata ad Aurora **e** a Lido, quale hotel completerebbe la chiave?

Allo stesso modo, se lo studente fosse iscritto a più università (o a nessuna), non si potrebbe sapere a quale di esse si riferisce la matricola.

## 3.5 Tipi di associazioni

In base alle **cardinalità massime** (1 oppure N):

![[DB07-tipi-associazioni.png|680]]

| Tipo | Cardinalità massime | Esempio |
|---|---|---|
| **Uno a uno** | 1 e 1 | Nazione–Capitale |
| **Uno a molti** | 1 e N | Hotel–Camera |
| **Molti a molti** | N e N | Studente–Corso |

Esempi dalle slide:

| Schema | Tipo |
|---|---|
| Studente (0,N) — Esame — (0,N) Corso | molti a molti |
| Persona (0,1) — Possesso — (1,1) Patente B | uno a uno |
| Calciatore (1,1) — Tesseramento — (1,N) Squadra | uno a molti |
| Persona (0,N) — Impiego — (0,N) Azienda | molti a molti |
| Cinema (1,1) — Ubicazione — (0,N) Località | uno a molti |
| Comune (1,1) — Ubicazione — (1,N) Regione | uno a molti |

## 3.6 Cardinalità degli attributi

Si possono associare cardinalità anche agli **attributi**, con due scopi:
- indicare **opzionalità** ("informazione incompleta") → **(0,1)**;
- indicare attributi **multivalore** → **(1,N)** o **(0,N)**.

![[DB07-cardinalita-attributi.png|560]]

Mario Rossi ha patente `U1A2B3C4D` e due telefoni; Lucia Bianchi non ha patente e ha un solo telefono. Se la cardinalità non è indicata, vale **(1,1)**.

> [!warning] Attributi opzionali o multivalore non possono essere chiave
> Non garantiscono di poter identificare le istanze: un valore assente non identifica nulla e un attributo multivalore non dà un solo valore per istanza.

---

# Parte 4 — Come si disegna uno schema ER

## 4.1 Il metodo in sei passi

1. Individua le **entità** e le **associazioni**.
2. Disegna le entità (rettangoli), le associazioni (rombi) e collegale.
3. Scrivi i **vincoli di cardinalità** delle associazioni: (0,1), (0,N), (1,1), (1,N).
4. Individua gli **attributi** di entità e associazioni e aggiungili allo schema (cerchietti bianchi).
5. Individua le **chiavi** di ogni entità e segnale nello schema (cerchietti neri).
6. Alla fine **ricontrolla** il tutto: lo schema deve riprodurre fedelmente la specifica. **Non deve mancare nessuna informazione** e **non ci devono essere informazioni non richieste**.

> [!tip] Domande da farsi a ogni associazione (sintesi aggiunta, non presente nelle slide)
> - La stessa coppia di occorrenze può ripetersi (storico, più volte in date diverse)? → **reificare**.
> - L'informazione dipende da tre concetti insieme? → associazione **ternaria**.
> - Lega un'entità a se stessa? → associazione **ricorsiva**, con ruoli se non è simmetrica.
> - Un'entità non ha attributi che la identificano da soli? → **identificazione esterna** tramite un'associazione (1,1).

## 4.2 Esempio guidato — prenotazioni in una catena di hotel

> Di ogni camera si conosce il numero, il piano e l'hotel a cui appartiene. L'hotel ha un nome; se ne conosce l'indirizzo e il telefono. Le camere sono prenotate da clienti, di cui si conosce il codice fiscale, nome, cognome e telefono. **Lo stesso cliente può prenotare più volte la stessa camera.** Ogni prenotazione è identificata dalla camera e dalla data di pernottamento.

**Passi 1–3** — entità `Hotel`, `Camera`, `Cliente`, `Prenotazione` (reificata, perché lo stesso cliente può prenotare più volte la stessa camera):

| Associazione | Cardinalità |
|---|---|
| Hotel — Appartenenza — Camera | Hotel (1,N) · Camera (1,1) |
| Camera — Subisce — Prenotazione | Camera (0,N) · Prenotazione (1,1) |
| Cliente — Intestazione — Prenotazione | Cliente (1,N) · Prenotazione (1,1) |

**Passi 4–5** — attributi e chiavi:

![[DB07-hotel.png|680]]

| Entità | Attributi | Chiave |
|---|---|---|
| `Hotel` | Nome, Indirizzo, Telefono | `<Nome>` |
| `Camera` | Numero, Piano | `<Numero, Hotel>` (esterna) |
| `Cliente` | Codice, Nome, Cognome, Telefono | `<Codice>` |
| `Prenotazione` | Data | `<Camera, Data>` (esterna) |

^ex-hotel

---

# Tabella riassuntiva per gli esercizi

### Dalla specifica al costrutto ER

| Nella specifica compare… | Costrutto |
|---|---|
| Un oggetto/concetto con proprietà proprie ed esistenza autonoma | **Entità** |
| Un legame fra concetti | **Associazione** |
| "più volte", "in date diverse", "storico" fra gli stessi elementi | **Reificazione** dell'associazione |
| Un fatto che coinvolge tre concetti insieme (chi suona cosa in quale brano) | Associazione **ternaria** |
| Un legame fra elementi dello stesso tipo (co-autori, sottogeneri, successori) | Associazione **ricorsiva** (con ruoli se asimmetrica) |
| "univoco", "identifica" | **Chiave** (cerchietto nero) |
| "univoco *nell'ambito di*…" (camera nell'albergo, dipartimento nella sede) | **Identificazione esterna** + cardinalità (1,1) |
| "eventualmente", "se presente" | Cardinalità **(0,…)** (attributo o partecipazione opzionale) |
| "uno o più", "i telefoni" | Attributo **multivalore** (1,N) |
| Insieme di attributi affini (via, CAP, città) | Attributo **composto** |

### Cardinalità

| Domanda per ogni entità di un'associazione | Risposta | Valore |
|---|---|---|
| Può esistere un'occorrenza che **non** partecipa? | sì / no | min **0** / min **1** |
| Un'occorrenza può partecipare **più volte**? | sì / no | max **N** / max **1** |

| Massimi | Tipo |
|---|---|
| 1 – 1 | uno a uno |
| 1 – N | uno a molti |
| N – N | molti a molti |

### Regole da ricordare
- Le **associazioni non hanno chiave**; non ammettono occorrenze ripetute.
- Ogni **entità** ha **almeno una** chiave.
- L'identificazione esterna richiede partecipazione **(1,1)**.
- Attributi opzionali o multivalore **non** possono essere chiave.

---

# Esercizi della lezione

**Entità e associazioni**

| # | Esercizio | Dove |
|---|---|---|
| 1 | Biblioteca personale: prestiti di libri agli amici | [[#^es-biblioteca]] |
| 2 | Acquario civico: tipi di pesce nelle vasche | [[#^es-acquario]] |
| 3 | Musicisti, strumenti e brani | [[#^es-musicisti]] |
| 4 | Musicisti co-autori (ricorsiva) | [[#^es-coautori]] |
| 5 | Musicisti e generi con sottogeneri | [[#^es-generi]] |
| 6 | Tennisti e superfici (ternaria ricorsiva) | [[#^es-tennisti]] |
| 7 | Che dominio descrive? Scheletro di schema | [[#^q-scheletro]] |
| 8 | Che dominio descrive? Calcio | [[#^es-dominio-calcio]] |
| 9 | Che dominio descrive? Social network ed emoji | [[#^es-dominio-social]] |
| 10 | Va bene questo modello? (reificazione) | [[#^q-reificazione]] |

**Attributi e chiavi**

| # | Esercizio | Dove |
|---|---|---|
| 11 | Identificatore di `SALA` in quattro ipotesi | [[#^es-sala]] |
| 12 | Acquario: attributi e chiavi | [[#^es-acquario-attr]] |
| 13 | Musicisti: attributi e chiavi | [[#^es-musicisti-attr]] |
| 14 | Catena di alberghi | [[#^es-alberghi]] |
| 15 | Azienda: impiegati, dipartimenti, sedi, progetti | [[#^es-azienda]] |

**Cardinalità**

| # | Esercizio | Dove |
|---|---|---|
| 16 | Cardinalità di `Residenza` | [[#^es-residenza]] |
| 17 | Scrivi i vincoli di cardinalità (3 schemi) | [[#^es-scrivi-card]] |
| 18 | Spiega le differenze: Governa vs Appartiene | [[#^es-differenze]] |
| 19 | Artisti e dischi: vero o falso | [[#^es-artisti]] |
| 20 | Esercizi e studenti: determina le cardinalità | [[#^es-svolgimento]] |
| 21 | Trova l'errore: matricola e università | [[#^es-errore]] |
| 22 | Aerei e compagnie: vero o falso | [[#^es-aerei]] |
| 23 | Azienda: aggiungi le cardinalità | [[#^es-azienda-card]] |

**Schemi completi**

| # | Esercizio | Dove |
|---|---|---|
| 24 | Prenotazioni in una catena di hotel (esempio guidato) | [[#^ex-hotel]] |
| 25 | Negozio di noleggio film | [[#^es-noleggio]] |

---

## Testi e soluzioni

> [!example]- 1. Biblioteca personale
> Il proprietario presta libri ai suoi amici. Di ogni amico conosce nome, telefono e indirizzo; di ogni libro il nome e il prezzo. Per ogni libro in prestito annota la data del prestito e quella prevista di restituzione. *Definire entità e associazioni.*
>
> **Prima soluzione**: `Amico` — `Prestito` — `Libro`.
> **Va bene?** No: nulla vieta di prestare **più volte lo stesso libro allo stesso amico** (in date diverse). Se si vuole tenere uno storico dei prestiti, `Prestito` non può essere un'associazione → si **materializza**:
> ```
> Libro ──◇ L-P ◇── Prestito ──◇ P-A ◇── Amico
> ```

^es-biblioteca

> [!example]- 2. Acquario civico
> Ogni tipo di pesce ha un nome univoco (es. Piranha) e una famiglia (ciclidi, caracidi…). Ogni vasca ha un nome univoco, una sala, un piano e una capienza in litri. Si vuole tenere traccia delle presenze e della numerosità dei pesci nelle vasche.
>
> **Soluzione**: `TipoPesce` — `Presenza` — `Vasca`.
> **Serve materializzare `Presenza`?** No: per ogni coppia (tipo di pesce, vasca) interessa **una sola** numerosità attuale, non uno storico; quindi le coppie non si ripetono.

^es-acquario

> [!example]- 3. Musicisti, strumenti e brani
> Di ogni musicista si conosce nome, cognome e strumenti che sa suonare. Degli strumenti il nome e il tipo (a corda, a fiato…). Dei brani il titolo, l'anno e chi ha suonato quale strumento durante la registrazione.
>
> ![[DB07-musicisti-capacita.png|520]]
> - `Capacità` (binaria): quali strumenti sa suonare ogni musicista.
> - `Registrazione` (**ternaria**): chi ha suonato **quale strumento** in **quale brano**.
>
> **Serve materializzare?** No: ogni terna (musicista, strumento, brano) compare una sola volta.

^es-musicisti

> [!example]- 4. Musicisti co-autori
> Di ogni musicista si conosce nome, cognome e con quali altri musicisti ha scritto brani insieme.
>
> **Soluzione**: associazione ricorsiva **simmetrica** `Co-autore` su `Musicista` (se A è co-autore di B, B è co-autore di A: non servono ruoli).

^es-coautori

> [!example]- 5. Musicisti e generi musicali
> Di ogni musicista si conosce nome, cognome, nazionalità e i generi che suona. Di ogni genere il nome, l'epoca e i suoi sottogeneri.
>
> ![[DB07-gerarchia-generi.png|480]]
> - `Appartenenza` fra `Musicista` e `Genere`.
> - `Gerarchia`: ricorsiva **con ruoli** `Sottogenere` / `Supergenere` (non è simmetrica).

^es-generi

> [!example]- 6. Tennisti e superfici
> Di ogni tennista si conosce nome, cognome e nazionalità; di ogni superficie il nome e l'anno di introduzione. Per alcune coppie di tennisti si sa chi è il migliore dei due su una certa superficie.
>
> ![[DB07-tennisti.png|420]]
> **Associazione ternaria ricorsiva** `Confronto`: coinvolge `Tennista` due volte (ruoli `Migliore` e `Peggiore`) e `Superficie`.

^es-tennisti

> [!example]- 11. Identificatore di `SALA` (attributi Nome, Piano, Museo, Corrente_art)
> Stabilire l'identificatore nelle diverse ipotesi *(soluzioni non presenti nelle slide)*:
>
> | Ipotesi | Chiave |
> |---|---|
> | 1. Nei musei considerati non vi sono sale con nomi uguali | `<Nome>` |
> | 2. Su uno stesso piano non vi sono sale con lo stesso nome | `<Nome, Piano>` |
> | 3. Le sale che espongono opere di una stessa corrente artistica hanno nomi diversi | `<Nome, Corrente_art>` |
> | 4. In ciascun museo, su ogni piano le sale hanno nomi diversi | `<Nome, Piano, Museo>` |

^es-sala

> [!example]- 12. Acquario: attributi e chiavi
> | Elemento | Attributi | Chiave |
> |---|---|---|
> | `TipoPesce` | Nome, Famiglia | `<Nome>` |
> | `Vasca` | Nome, Sala, Piano, Capienza | `<Nome>` |
> | `Presenza` (associazione) | Numerosità | — |

^es-acquario-attr

> [!example]- 13. Musicisti: attributi e chiavi
> Specifica estesa: per ogni strumento che un musicista sa suonare si conosce l'**anno** in cui l'ha imparato; per ogni registrazione si sa se il musicista ha suonato su un **proprio spartito** o su uno altrui.
>
> | Elemento | Attributi | Chiave (come nella slide) |
> |---|---|---|
> | `Musicista` | Nome, Cognome | `<Cognome>` |
> | `Strumento` | Nome, Tipo | `<Nome>` |
> | `Brano` | Titolo, Anno | `<Titolo, Anno>` |
> | `Capacità` (assoc.) | Anno_inizio | — |
> | `Registrazione` (assoc.) | Proprio_spartito | — |
>
> Gli attributi che dipendono dalla **coppia/terna** (anno di apprendimento, spartito) vanno sulle **associazioni**, non sulle entità.

^es-musicisti-attr

> [!example]- 14. Catena di alberghi
> Di ogni albergo si conosce nome, città e telefono; esiste al più un albergo della catena in ogni città. Di ogni camera si conosce tipo (singola, matrimoniale), numero, piano e albergo.
>
> | Entità | Attributi | Chiave |
> |---|---|---|
> | `Albergo` | Nome, Città, Telefono | `<Città>` (un solo albergo per città) |
> | `Camera` | Tipo, Numero, Piano | `<Numero, Albergo>` (esterna, tramite `Appartenenza`) |

^es-alberghi

> [!example]- 15. Azienda (entità, associazioni, attributi, chiavi)
> Di ogni impiegato si conosce codice, cognome, a quali dipartimenti afferisce e da quale anno. Del dipartimento si conosce nome, telefono, direttore e sede; possono esistere dipartimenti con lo stesso nome purché in sedi diverse. Di ogni sede si conosce l'indirizzo (via, CAP) e la città. Gli impiegati partecipano a progetti di cui si conosce nome e budget.
>
> | Elemento | Attributi / note | Chiave |
> |---|---|---|
> | `Impiegato` | Codice, Cognome | `<Codice>` |
> | `Dipartimento` | Nome, Telefono | `<Telefono>` oppure `<Nome, Sede>` (esterna) |
> | `Sede` | Città, Indirizzo (composto: Via, CAP) | `<Città>` |
> | `Progetto` | Nome, Budget | `<Nome>` |
> | `Afferenza` (Imp.–Dip.) | Data | — |
> | `Direzione` (Imp.–Dip.) | — | — |
> | `Partecipazione` (Imp.–Prog.) | — | — |
> | `Composizione` (Dip.–Sede) | — | — |

^es-azienda

> [!example]- 16. Cardinalità di `Residenza`
> `Studente (1,1) — Residenza — (0,N) Città`: ogni studente risiede in **esattamente una** città; in una città possono risiedere **da 0 a N** studenti.
> Occorrenze: R1 = ⟨S1, C1⟩, R2 = ⟨S2, C1⟩, R3 = ⟨S3, C3⟩, R4 = ⟨S4, C3⟩ — ogni studente compare una volta; C2 e C4 non hanno studenti.

^es-residenza

> [!example]- 17. Scrivi (e leggi) i vincoli di cardinalità
> | Schema | Lettura |
> |---|---|
> | Studente **(0,N)** — Esame — **(0,N)** Corso | uno studente può aver sostenuto 0 o più esami; un corso può avere 0 o più studenti che ne hanno sostenuto l'esame |
> | Montagna **(0,N)** — Scalata — **(1,N)** Alpinista | una montagna può non essere mai stata scalata; ogni alpinista ha scalato almeno una montagna |
> | Docente **(1,N)** — Insegnamento — **(1,1)** Corso | ogni docente insegna almeno un corso; ogni corso ha esattamente un docente |

^es-scrivi-card

> [!example]- 18. Spiega le differenze
> - `Primo Ministro (1,1) — Governa — (0,1) Nazione`: associazione **uno a uno**. Ogni primo ministro governa esattamente una nazione; una nazione ha **al più** un primo ministro (alcune non ne hanno).
> - `Dipartimento (1,1) — Appartiene — (0,N) Università`: associazione **uno a molti**. Ogni dipartimento appartiene a esattamente un'università; un'università può avere **molti** dipartimenti (o nessuno).
>
> *(Commento non presente nelle slide.)* La differenza sta nella cardinalità massima dal lato destro: 1 contro N.

^es-differenze

> [!example]- 19. Artisti e dischi — quali affermazioni sono vere?
> Schema: `Artista` (chiave `id`; nome, nome d'arte, indirizzo) **(1,N)** — `Incisione` — **(1,N)** `Disco` (chiave `codice`; titolo, casa discografica).
>
> *(Soluzioni non presenti nelle slide.)*
> 1. Un disco è inciso da un solo cantante → **Falso**: `Disco` partecipa con (1,N).
> 2. Un artista non può incidere più di N dischi → **Falso**: N non pone alcun limite.
> 3. Due artisti con stesso id devono avere nomi diversi → **Falso**: `id` è chiave, quindi due artisti con lo stesso id non possono esistere.
> 4. Ci sono artisti che non hanno inciso dischi → **Falso**: minimo 1.
> 5. Si possono avere due dischi con stesso titolo e stesso codice → **Falso**: `codice` è chiave.

^es-artisti

> [!example]- 20. Esercizio — Svolgimento — Studente: determina le cardinalità
> *(Soluzioni non presenti nelle slide.)*
>
> | Caso | Esercizio | Studente |
> |---|---|---|
> | 1. Un esercizio è svolto da almeno uno studente; ogni studente svolge un solo esercizio | (1,N) | (1,1) |
> | 2. Esercizi non svolti e altri svolti da più studenti; studenti senza esercizi e altri con molti | (0,N) | (0,N) |
> | 3. Ogni esercizio svolto da almeno uno studente (anche più); ogni studente svolge almeno un esercizio | (1,N) | (1,N) |

^es-svolgimento

> [!example]- 21. Trova l'errore
> `Studente` è identificato da `<Matricola, Università.Nome>` ma partecipa a `Iscrizione` con **(0,N)**.
> **Errore**: se lo studente fosse iscritto a più università (o a nessuna) non si potrebbe sapere a quale di esse si riferisce la matricola. Con identificazione esterna la cardinalità deve essere **(1,1)**.

^es-errore

> [!example]- 22. Aerei e compagnie — quale affermazione è vera?
> Schema: `Aereo` (chiave `sigla`; numPosti, nome, dataCreazione) **(0,1)** — `Proprietario` (prezzo, dataAcquisto) — **(0,N)** `Compagnia` (chiave `nome`; numAerei, proprietario).
>
> *(Soluzioni non presenti nelle slide.)*
> 1. Ci possono essere più aerei della stessa compagnia → **Vero** (Compagnia (0,N)).
> 2. Ci possono essere più compagnie con lo stesso nome → **Falso** (`nome` è chiave).
> 3. Ci sono aeroplani che non appartengono ad alcuna compagnia → **Vero**, possono esserci (Aereo (0,1)).
> 4. Ogni compagnia possiede almeno un aereo → **Falso** (minimo 0).
> 5. Un aereo può appartenere a compagnie diverse → **Falso** (massimo 1).

^es-aerei

> [!example]- 23. Azienda: aggiungi le cardinalità
> Specifica come nell'esercizio 15, ma l'anno di afferenza è **eventuale**.
>
> ![[DB07-azienda.png|620]]
>
> | Associazione | Cardinalità |
> |---|---|
> | Impiegato — **Direzione** — Dipartimento | Impiegato (0,1) · Dipartimento (1,1) |
> | Impiegato — **Afferenza** — Dipartimento | Impiegato (1,N) · Dipartimento (1,N) |
> | Impiegato — **Partecipazione** — Progetto | Impiegato (0,N) · Progetto (1,N) |
> | Dipartimento — **Composizione** — Sede | Dipartimento (1,1) · Sede (1,N) |
>
> `Dipartimento` partecipa a `Composizione` con (1,1): è la condizione che permette l'identificazione esterna `<Nome, Sede>`.

^es-azienda-card

> [!example]- 25. Negozio di noleggio film
> Di ogni film si conosce titolo, anno di produzione, casa cinematografica e regista. Nello stesso anno possono uscire due film con lo stesso nome purché prodotti da case diverse. Delle case cinematografiche si conosce la sigla (univoca), la città e il nome. Di clienti e registi si conosce CF, nome e cognome; dei clienti anche il telefono, dei registi l'anno di nascita. Per ogni film noleggiato si conosce il cliente, la data del noleggio ed eventualmente quella di restituzione. Un cliente può noleggiare più volte lo stesso film purché in date diverse.
>
> **Passo 1–2**: entità `Film`, `Casa cinematografica`, `Cliente`, `Regista`; associazioni `Produzione`, `Regia`, `Noleggio`.
> **Reificazione**: lo stesso cliente può noleggiare più volte lo stesso film → `Noleggio` diventa un'**entità**, collegata da `F-N` (con Film) e `N-C` (con Cliente).
>
> ![[DB07-noleggio.png|680]]
>
> | Associazione | Cardinalità |
> |---|---|
> | Casa cinematografica — Produzione — Film | Casa (0,N) · Film (1,1) |
> | Film — Regia — Regista | Film (1,N) · Regista (1,N) |
> | Film — F-N — Noleggio | Film (0,N) · Noleggio (1,1) |
> | Cliente — N-C — Noleggio | Cliente (0,N) · Noleggio (1,1) |
>
> | Entità | Attributi | Chiave |
> |---|---|---|
> | `Casa cinematografica` | Sigla, Nome, Città | `<Sigla>` |
> | `Film` | Titolo, Anno | `<Titolo, Anno, Casa>` (esterna) |
> | `Cliente` | CF, Nome, Cognome, Telefono | `<CF>` |
> | `Regista` | CF, Nome, Cognome, Anno nascita | `<CF>` |
> | `Noleggio` | Data noleggio, Data restituzione (0,1) | `<Film, Cliente, Data noleggio>` (esterna) |

^es-noleggio
