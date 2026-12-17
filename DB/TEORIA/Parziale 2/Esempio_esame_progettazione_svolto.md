# Esempio d'esame svolto — dalla traccia allo schema relazionale

> Un esercizio di progettazione in formato d'esame, risolto **passo per passo** e commentato:
> **schema ER concettuale** (quello "generalizzato", fedele al testo) → **schema ER ristrutturato** ("sistemato") → **schema relazionale**.
> Il testo è costruito apposta per contenere **tutti** i casi che la ristrutturazione deve sistemare. Metodo generale: [[Guida_progettazione]] · altri esercizi: [[Esercizi_progettazione]] · esame reale: [[Esami_passati_DB#Esercizio (11 punti) — Database "Lezioni"|Database "Lezioni" (22/06/2023)]].

---

## Il testo

> [!note] Esercizio (11 punti) — Database "Palestre"
> Si consideri la base di dati di una catena di palestre.
>
> Ogni palestra ha un nome univoco, un indirizzo (via, numero civico, città) e uno o più numeri di telefono. In ogni palestra ci sono delle sale, numerate all'interno della palestra, di cui si conosce la superficie.
> Il personale è identificato da un codice interno; se ne conoscono anche il codice fiscale (univoco), nome, cognome e la palestra in cui lavora. Il personale è composto da istruttori, di cui si conoscono le certificazioni possedute (una o più), e da receptionist, di cui si conosce il turno (mattina o pomeriggio); alcuni dipendenti sono sia istruttori sia receptionist. Ogni istruttore può avere un altro istruttore come supervisore.
> I clienti hanno un numero di tessera, un codice fiscale, nome, cognome, data di nascita ed eventualmente un'email. I clienti sottoscrivono abbonamenti presso una palestra: di ogni abbonamento si conoscono il tipo (mensile o annuale), la data di inizio, la data di scadenza e il prezzo. Un cliente può sottoscrivere nel tempo più abbonamenti, anche presso la stessa palestra.
> Le palestre organizzano corsi (pilates, spinning, …) identificati da un codice; ogni corso si svolge sempre in una sala, in un giorno della settimana e a un orario, ed è tenuto da un istruttore. I clienti si prenotano alle lezioni dei corsi: di ogni prenotazione si conosce la data della lezione. Per ogni corso si vuole conoscere anche il numero di prenotazioni ricevute.
>
> 1. Si disegni lo **schema entità-relazione**, includendo entità, associazioni, attributi e identificatori, vincoli di cardinalità, generalizzazioni (indicando se parziali o totali, esclusive o sovrapposte), eventuali vincoli non esprimibili in ER. Ove necessario, indicare la propria interpretazione giustificando le scelte.
> 2. Si disegni lo **schema ER ristrutturato** (riportando solo le modifiche rispetto al precedente).
> 3. Si scriva lo **schema relazionale**, indicando le chiavi (sottolineate), gli attributi che ammettono valori nulli (con asterisco), i vincoli di integrità referenziale ed eventuali altri vincoli utili.

---

# Fase 0 — Lettura e annotazione

Prima di disegnare, si annota ogni frase con il costrutto che introduce.

| Frase del testo | Costrutto | Nota |
|---|---|---|
| "palestra ha un nome univoco" | Entità **Palestra**, chiave Nome | |
| "indirizzo (via, numero civico, città)" | Attributo **composto** | sarà da appiattire |
| "uno o più numeri di telefono" | Attributo **multivalore** (1,N) | sarà da trasformare in entità |
| "sale, numerate **all'interno** della palestra" | Entità **Sala**, **identificazione esterna** ⟨Numero, Palestra⟩ | serve (1,1) verso Palestra |
| "personale identificato da un codice; … codice fiscale (univoco)" | Entità **Personale** con **due chiavi** | la primaria si sceglie dopo |
| "la palestra in cui lavora" | Associazione **Lavoro** Personale–Palestra | una sola palestra → (1,1) |
| "composto da istruttori … e da receptionist; alcuni sono entrambi" | **Generalizzazione (t,s)** | "composto da" = totale; "entrambi" = sovrapposta |
| "certificazioni (una o più)" | Attributo multivalore di **Istruttore** | |
| "turno (mattina o pomeriggio)" | Attributo di **Receptionist** + vincolo sui valori | |
| "un altro istruttore come supervisore" | Associazione **ricorsiva con ruoli** su Istruttore | "può avere" → (0,1) |
| "tessera, codice fiscale, …" | Entità **Cliente** con due candidati: Tessera e CF | il testo non dice "univoco" per il CF: interpretazione |
| "eventualmente un'email" | Email **(0,1)** | |
| "più abbonamenti, **anche presso la stessa palestra**" | **Reificazione**: Abbonamento è un'entità | la coppia Cliente–Palestra si ripete |
| "corsi … identificati da un codice" | Entità **Corso** | "pilates, spinning" = attributo Disciplina |
| "si svolge in una sala, in un giorno e a un orario" | Associazione Corso–Sala; Giorno e Orario attributi di Corso | |
| "le palestre organizzano corsi" | Associazione **Organizzazione** Corso–Palestra | ⚠️ forma un ciclo con Sala → candidata ridondanza |
| "tenuto da un istruttore" | Associazione Corso–**Istruttore** (la figlia, non Personale) | |
| "si prenotano alle lezioni … data della lezione" | **Reificazione**: Prenotazione è un'entità | lo stesso cliente prenota lo stesso corso in date diverse |
| "numero di prenotazioni ricevute" | Attributo **derivato** NumPrenotazioni | candidata ridondanza |

---

# Fase 1 — Schema ER concettuale

> [!tip] Lo spirito di questa fase
> Si rappresenta **tutto quello che dice il testo** nel modo più naturale: generalizzazioni, attributi multivalore e composti, ridondanze, più chiavi. **Non** si pensa ancora alle tabelle.

### Lo schema

```mermaid
flowchart LR
    PAL["Palestra<br/>● Nome<br/>Indirizzo (Via, Civico, Città)<br/>Telefono (1,N)"]
    SAL["Sala<br/>Numero · Superficie<br/>● ⟨Numero, Palestra⟩"]
    PER["Personale<br/>● Codice · ● CF<br/>Nome · Cognome"]
    IST["Istruttore<br/>Certificazione (1,N)"]
    REC["Receptionist<br/>Turno"]
    CLI["Cliente<br/>● Tessera · ● CF<br/>Nome · Cognome · DataNascita<br/>Email (0,1)"]
    ABB["Abbonamento<br/>Tipo · DataInizio · DataScadenza · Prezzo<br/>● ⟨Cliente, Palestra, DataInizio⟩"]
    COR["Corso<br/>● Codice · Disciplina<br/>Giorno · Orario · NumPrenotazioni"]
    PRE["Prenotazione<br/>DataLezione<br/>● ⟨Cliente, Corso, DataLezione⟩"]
    UBI{Ubicazione}
    LAV{Lavoro}
    SUP{Supervisione}
    AC{A-C}
    AP{A-P}
    ORG{Organizzazione}
    SVO{Svolgimento}
    CON{Conduzione}
    PC{P-Cl}
    PCO{P-Co}
    SAL ---|"(1,1)"| UBI ---|"(1,N)"| PAL
    PER ---|"(1,1)"| LAV ---|"(1,N)"| PAL
    IST ---|"Supervisionato (0,1)"| SUP
    SUP ---|"Supervisore (0,N)"| IST
    ABB ---|"(1,1)"| AC ---|"(1,N)"| CLI
    ABB ---|"(1,1)"| AP ---|"(0,N)"| PAL
    COR ---|"(1,1)"| ORG ---|"(0,N)"| PAL
    COR ---|"(1,1)"| SVO ---|"(0,N)"| SAL
    COR ---|"(1,1)"| CON ---|"(0,N)"| IST
    PRE ---|"(1,1)"| PC ---|"(0,N)"| CLI
    PRE ---|"(1,1)"| PCO ---|"(0,N)"| COR
    IST -->|"(t,s)"| PER
    REC -->|"(t,s)"| PER
```

### Entità

| Entità | Attributi | Identificatori |
|---|---|---|
| Palestra | Nome, Indirizzo (Via, Civico, Città) composto, Telefono (1,N) | ⟨Nome⟩ |
| Sala | Numero, Superficie | ⟨Numero, Palestra⟩ (esterno) |
| Personale | Codice, CF, Nome, Cognome | ⟨Codice⟩ **e** ⟨CF⟩ |
| Istruttore ⊂ Personale | Certificazione (1,N) | (ereditati) |
| Receptionist ⊂ Personale | Turno | (ereditati) |
| Cliente | Tessera, CF, Nome, Cognome, DataNascita, Email (0,1) | ⟨Tessera⟩ **e** ⟨CF⟩ |
| Abbonamento (reificato) | Tipo, DataInizio, DataScadenza, Prezzo | ⟨Cliente, Palestra, DataInizio⟩ (esterno) |
| Corso | Codice, Disciplina, Giorno, Orario, NumPrenotazioni | ⟨Codice⟩ |
| Prenotazione (reificata) | DataLezione | ⟨Cliente, Corso, DataLezione⟩ (esterno) |

### Associazioni

| Associazione | Entità e cardinalità | Perché |
|---|---|---|
| Ubicazione | Sala (1,1) · Palestra (1,N) | ogni sala in una palestra (serve all'identificazione esterna); ogni palestra ha sale |
| Lavoro | Personale (1,1) · Palestra (1,N) | "la palestra in cui lavora"; interpretazione: ogni palestra ha personale |
| Supervisione (ricorsiva) | Supervisionato (0,1) · Supervisore (0,N) | "può avere un supervisore"; un supervisore segue più istruttori |
| A-C | Abbonamento (1,1) · Cliente (1,N) | interpretazione: è cliente chi ha almeno un abbonamento |
| A-P | Abbonamento (1,1) · Palestra (0,N) | una palestra nuova può non avere abbonamenti |
| Organizzazione | Corso (1,1) · Palestra (0,N) | "le palestre organizzano corsi" |
| Svolgimento | Corso (1,1) · Sala (0,N) | "si svolge sempre in una sala" |
| Conduzione | Corso (1,1) · Istruttore (0,N) | parte dalla **figlia**: solo gli istruttori tengono corsi |
| P-Cl | Prenotazione (1,1) · Cliente (0,N) | |
| P-Co | Prenotazione (1,1) · Corso (0,N) | |

### Generalizzazione

Personale → Istruttore, Receptionist: **totale** ("il personale è composto da…": nessun dipendente è fuori dalle due categorie) e **sovrapposta** ("alcuni sono sia istruttori sia receptionist").

### Interpretazioni
- I1: un corso ha un solo appuntamento settimanale (un giorno e un orario).
- I2: un cliente non sottoscrive due abbonamenti nella stessa palestra con la stessa data di inizio, e non si prenota due volte alla stessa lezione (quindi le chiavi di Abbonamento e Prenotazione).
- I3: anche il CF del cliente è univoco (è un codice fiscale).

### Vincoli non esprimibili in ER

| Codice | Vincolo |
|---|---|
| RV1 | L'istruttore che tiene un corso lavora nella palestra che organizza il corso |
| RV2 | La sala in cui si svolge un corso appartiene alla palestra che organizza il corso |
| RV3 | Una sala non ospita due corsi nello stesso giorno e orario |
| RV4 | Un istruttore non è supervisore di se stesso (né in ciclo) |
| RV5 | Un cliente si prenota a una lezione solo se ha un abbonamento valido alla data della lezione, nella palestra del corso |
| RV6 | La DataLezione cade nel giorno della settimana del corso |
| RV7 | DataScadenza > DataInizio; Tipo ∈ {mensile, annuale}; Turno ∈ {mattina, pomeriggio} |
| RV8 (derivazione) | NumPrenotazioni = numero di prenotazioni del corso |

> [!question]- Cosa di questo schema **non** si può ancora tradurre in tabelle?
> - La **generalizzazione** Personale → Istruttore, Receptionist.
> - Gli attributi **multivalore** Telefono e Certificazione.
> - L'attributo **composto** Indirizzo.
> - Le **due chiavi** di Personale e di Cliente (una tabella ha una sola chiave primaria).
> - Inoltre ci sono due **ridondanze** (NumPrenotazioni e Organizzazione) da valutare.
>
> È esattamente la lista di lavoro della fase 2.

---

# Fase 2 — Ristrutturazione

> [!tip] Lo spirito di questa fase
> Stesse informazioni, ma **solo** costrutti che si traducono uno a uno in tabelle. Quattro passi, sempre in quest'ordine.

## Passo 1 — Analisi delle ridondanze

**Ridondanza 1: NumPrenotazioni** (attributo derivabile: conteggio di Prenotazione).

| Operazione | Frequenza (ipotesi) | Senza NumPrenotazioni | Con NumPrenotazioni |
|---|---|---|---|
| Nuova prenotazione | centinaia al giorno | 1 inserimento in Prenotazione | 1 inserimento + 1 aggiornamento di Corso |
| Statistiche per corso | qualche volta al mese | conteggio delle prenotazioni del corso | lettura diretta |

→ **Elimino NumPrenotazioni**: appesantisce l'operazione frequente per velocizzarne una rara.

**Ridondanza 2: Organizzazione** (associazione derivabile da un **ciclo**). La palestra di un corso si ottiene già con il percorso Corso → Svolgimento → Sala → Ubicazione → Palestra (ogni corso ha una sola sala, ogni sala una sola palestra).
→ **Elimino Organizzazione**. Così sparisce anche il vincolo **RV2**, che serviva solo a tenere coerenti i due percorsi.

## Passo 2 — Eliminazione della generalizzazione

Personale (t,s) → Istruttore (Certificazione (1,N), Supervisione, Conduzione), Receptionist (Turno).

| Alternativa | Si può? | Valutazione |
|---|---|---|
| 1. **Figlie nel padre** | sì | Le figlie hanno pochi attributi propri (Turno; Certificazione) → **scelta** |
| 2. Padre nelle figlie | sì (è totale) | ✗ È **sovrapposta**: chi è entrambi verrebbe memorizzato due volte (CF, nome, palestra ripetuti) e Lavoro andrebbe sdoppiata |
| 3. Sostituzione con associazioni | sì | Accettabile (Istruttore ha associazioni proprie), ma aggiunge due entità e due associazioni per un solo attributo di Receptionist |

**Applico l'alternativa 1**:
- Personale riceve **Tipo ∈ {Istruttore, Receptionist, Entrambi}**: mai NULL perché la generalizzazione è totale; "Entrambi" perché è sovrapposta.
- **Turno** passa a Personale come **(0,1)**: i soli istruttori non hanno turno.
- **Certificazione (1,N)** passa a Personale come **(0,N)**: i receptionist non ne hanno, quindi il **minimo scende a 0**.
- **Supervisione** e **Conduzione** ora collegano Personale: Supervisionato (0,1), Supervisore (0,N); Corso (1,1) — Personale **(0,N)**.
- Nuovi vincoli (da scrivere!):
  - RV9: Turno non nullo se e solo se Tipo ∈ {Receptionist, Entrambi};
  - RV10: solo il personale con Tipo ∈ {Istruttore, Entrambi} ha certificazioni (almeno una), supervisiona, è supervisionato e conduce corsi.

## Passo 3 — Attributi multivalore e composti

- **Telefono (1,N)** di Palestra → nuova entità **Telefono** (● Numero); associazione **Recapito**: Palestra (1,N) · Telefono (1,1). Interpretazione: un numero appartiene a una sola palestra.
- **Certificazione (0,N)** di Personale → nuova entità **Certificazione** (● Nome); associazione **Possesso**: Personale (0,N) · Certificazione (1,N). Molti a molti, perché la stessa certificazione è posseduta da più istruttori.
- **Indirizzo** composto → tre attributi semplici: **Via, Civico, Città**.

## Passo 4 — Scelta degli identificatori primari

| Entità | Candidati | Scelta | Motivo |
|---|---|---|---|
| Personale | Codice, CF | **Codice** | Interno, semplice, usato in tutte le operazioni; CF → UNIQUE |
| Cliente | Tessera, CF | **Tessera** | È quella usata all'ingresso e nelle prenotazioni; CF → UNIQUE |
| Sala | ⟨Numero, Palestra⟩ | invariata | Composta ma breve |
| Abbonamento | ⟨Cliente, Palestra, DataInizio⟩ | invariata | Non si propaga in altre tabelle |
| Prenotazione | ⟨Cliente, Corso, DataLezione⟩ | invariata | Non si propaga in altre tabelle |

> [!note] Quando servirebbe una chiave artificiale?
> Se un'altra entità dovesse riferire Abbonamento (es. pagamenti rateali), la chiave a 3 attributi verrebbe copiata ovunque: lì converrebbe introdurre `IdAbbonamento` e lasciare la terna come UNIQUE.

## Lo schema ristrutturato

```mermaid
flowchart LR
    PAL["Palestra<br/>● Nome · Via · Civico · Città"]
    TEL["Telefono<br/>● Numero"]
    SAL["Sala<br/>Numero · Superficie<br/>● ⟨Numero, Palestra⟩"]
    PER["Personale<br/>● Codice · CF · Nome · Cognome<br/>Tipo · Turno (0,1)"]
    CER["Certificazione<br/>● Nome"]
    CLI["Cliente<br/>● Tessera · CF · Nome · Cognome<br/>DataNascita · Email (0,1)"]
    ABB["Abbonamento<br/>Tipo · DataInizio · DataScadenza · Prezzo<br/>● ⟨Cliente, Palestra, DataInizio⟩"]
    COR["Corso<br/>● Codice · Disciplina · Giorno · Orario"]
    PRE["Prenotazione<br/>DataLezione<br/>● ⟨Cliente, Corso, DataLezione⟩"]
    REC{Recapito}
    UBI{Ubicazione}
    LAV{Lavoro}
    POS{Possesso}
    SUP{Supervisione}
    AC{A-C}
    AP{A-P}
    SVO{Svolgimento}
    CON{Conduzione}
    PC{P-Cl}
    PCO{P-Co}
    PAL ---|"(1,N)"| REC ---|"(1,1)"| TEL
    SAL ---|"(1,1)"| UBI ---|"(1,N)"| PAL
    PER ---|"(1,1)"| LAV ---|"(1,N)"| PAL
    PER ---|"(0,N)"| POS ---|"(1,N)"| CER
    PER ---|"Supervisionato (0,1)"| SUP
    SUP ---|"Supervisore (0,N)"| PER
    ABB ---|"(1,1)"| AC ---|"(1,N)"| CLI
    ABB ---|"(1,1)"| AP ---|"(0,N)"| PAL
    COR ---|"(1,1)"| SVO ---|"(0,N)"| SAL
    COR ---|"(1,1)"| CON ---|"(0,N)"| PER
    PRE ---|"(1,1)"| PC ---|"(0,N)"| CLI
    PRE ---|"(1,1)"| PCO ---|"(0,N)"| COR
```

> [!example] Cosa scrivere nel compito per la richiesta 2 (solo le modifiche)
> 1. **Ridondanze**: elimino l'attributo NumPrenotazioni (conteggio di Prenotazione, aggiornato a ogni prenotazione, letto raramente) e l'associazione Organizzazione (derivabile dal ciclo Corso–Sala–Palestra); cade il vincolo RV2.
> 2. **Generalizzazione** Personale (t,s): accorpo le figlie nel padre → Personale + Tipo ∈ {Istruttore, Receptionist, Entrambi}, Turno (0,1), Certificazione (0,N); Supervisione e Conduzione ora collegano Personale (Conduzione: Personale (0,N)). Nuovi vincoli RV9, RV10.
> 3. **Multivalore/composti**: Telefono → entità Telefono(Numero), Palestra (1,N) — Recapito — (1,1) Telefono; Certificazione → entità Certificazione(Nome), Personale (0,N) — Possesso — (1,N) Certificazione; Indirizzo → Via, Civico, Città.
> 4. **Chiavi primarie**: Personale → Codice (CF UNIQUE); Cliente → Tessera (CF UNIQUE).
>
> *(+ disegno delle sole parti cambiate: Personale con le sue associazioni, Telefono, Certificazione, Palestra.)*

---

# Fase 3 — Schema relazionale

> [!tip] Lo spirito di questa fase
> Ora la traduzione è **meccanica**: ogni entità diventa una tabella; ogni associazione si traduce secondo il suo tipo.

### Come si traduce ogni elemento

| Elemento dello schema ristrutturato | Tipo | Traduzione |
|---|---|---|
| Palestra, Cliente, Corso, Personale, Certificazione | entità | una tabella ciascuna |
| Sala, Abbonamento, Prenotazione | entità con id. esterno | tabella; la chiave dell'entità identificante **entra nella chiave** |
| Telefono | entità | tabella (contiene anche Recapito) |
| Recapito, Lavoro, Svolgimento, Conduzione | uno a molti | **colonna FK** nella tabella del lato (1,1) |
| Supervisione | ricorsiva uno a molti | colonna `Supervisore*` in PERSONALE (opzionale: (0,1)) |
| Ubicazione, A-C, A-P, P-Cl, P-Co | uno a molti identificanti | già dentro la chiave di Sala/Abbonamento/Prenotazione |
| Possesso | **molti a molti** | **tabella propria** |

### Lo schema

- **PALESTRA**(<u>Nome</u>, Via, Civico, Città)
- **TELEFONO**(<u>Numero</u>, Palestra)
  FK: Palestra → PALESTRA(Nome)
- **SALA**(<u>Numero</u>, <u>Palestra</u>, Superficie)
  FK: Palestra → PALESTRA(Nome)
- **PERSONALE**(<u>Codice</u>, CF, Nome, Cognome, Palestra, Tipo, Turno\*, Supervisore\*)
  FK: Palestra → PALESTRA(Nome) · FK: Supervisore → PERSONALE(Codice)
  UNIQUE (CF)
- **CERTIFICAZIONE**(<u>Nome</u>)
- **POSSESSO**(<u>Personale</u>, <u>Certificazione</u>)
  FK: Personale → PERSONALE(Codice) · FK: Certificazione → CERTIFICAZIONE(Nome)
- **CLIENTE**(<u>Tessera</u>, CF, Nome, Cognome, DataNascita, Email\*)
  UNIQUE (CF)
- **ABBONAMENTO**(<u>Cliente</u>, <u>Palestra</u>, <u>DataInizio</u>, Tipo, DataScadenza, Prezzo)
  FK: Cliente → CLIENTE(Tessera) · FK: Palestra → PALESTRA(Nome)
- **CORSO**(<u>Codice</u>, Disciplina, Giorno, Orario, NumSala, Palestra, Istruttore)
  FK: (NumSala, Palestra) → SALA(Numero, Palestra) · FK: Istruttore → PERSONALE(Codice)
  UNIQUE (NumSala, Palestra, Giorno, Orario) ← è RV3, diventato esprimibile
- **PRENOTAZIONE**(<u>Cliente</u>, <u>Corso</u>, <u>DataLezione</u>)
  FK: Cliente → CLIENTE(Tessera) · FK: Corso → CORSO(Codice)

### Altri vincoli

| Vincolo | Origine |
|---|---|
| Tipo ∈ {Istruttore, Receptionist, Entrambi}; Turno ∈ {mattina, pomeriggio}; Tipo abbonamento ∈ {mensile, annuale} | RV7, ristrutturazione |
| Turno non nullo se e solo se Tipo ∈ {Receptionist, Entrambi} | RV9 |
| In POSSESSO, CORSO.Istruttore e PERSONALE.Supervisore compaiono solo codici con Tipo ∈ {Istruttore, Entrambi}; ogni istruttore ha almeno una riga in POSSESSO | RV10 |
| Supervisore ≠ Codice (e nessun ciclo) | RV4 |
| La palestra dell'istruttore (PERSONALE.Palestra) = CORSO.Palestra | RV1 |
| DataScadenza > DataInizio | RV7 |
| Ogni palestra ha almeno un telefono, una sala e un dipendente | cardinalità (1,N) |
| RV5, RV6 | restano vincoli applicativi (es. trigger) |

> [!note] La palestra in CORSO
> Organizzazione è stata eliminata, eppure CORSO contiene la colonna `Palestra`. Non è una contraddizione: è la seconda parte della FK verso SALA, che ha chiave composta (Numero, Palestra). È proprio il percorso Corso → Sala → Palestra del ciclo.

---

# Riepilogo: cosa è cambiato da una fase all'altra

| Elemento | Schema concettuale | Schema ristrutturato | Schema relazionale |
|---|---|---|---|
| NumPrenotazioni | attributo di Corso | **eliminato** | — |
| Organizzazione | associazione Corso–Palestra | **eliminata** (ciclo) | Palestra in CORSO solo come parte della FK verso SALA |
| Istruttore / Receptionist | generalizzazione (t,s) | **accorpate** in Personale + Tipo | PERSONALE(…, Tipo, Turno\*) |
| Supervisione | ricorsiva su Istruttore | ricorsiva su Personale | colonna Supervisore\* |
| Telefono | multivalore (1,N) | **entità** + Recapito | tabella TELEFONO |
| Certificazione | multivalore di Istruttore | **entità** + Possesso (molti a molti) | tabelle CERTIFICAZIONE, POSSESSO |
| Indirizzo | composto | **Via, Civico, Città** | tre colonne |
| Chiavi di Personale, Cliente | due ciascuna | **Codice**, **Tessera** | CF → UNIQUE |
| Abbonamento, Prenotazione | entità reificate | invariate | tabelle con chiave composta |
| RV3 (sala libera) | vincolo non esprimibile | — | **UNIQUE** in CORSO |

> [!warning] Gli errori che questo esempio insegna a evitare
> - Fare la ristrutturazione già nella fase 1 (ad esempio disegnare subito "Personale con Tipo"): la fase 1 vuole la **generalizzazione**.
> - Lasciare **(1,N)** sulla Certificazione dopo averla spostata nel padre: i receptionist non ne hanno → **(0,N)**.
> - Accorpare il padre nelle figlie con una generalizzazione **sovrapposta**: i dati comuni si duplicano.
> - Dimenticare che eliminare un'associazione di un ciclo **non** toglie la colonna se questa fa parte di una FK composta.
> - Non scrivere i **nuovi vincoli** introdotti dalla ristrutturazione (valori di Tipo, "Turno non nullo se…", "solo istruttori in…").
