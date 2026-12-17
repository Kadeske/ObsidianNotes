# Esercizi di progettazione

> Esercizi nel formato del parziale: **schema ER → ristrutturazione → schema relazionale**. Il metodo è in [[Guida_progettazione]].
> Prima ci sono **allenamenti brevi** su una singola decisione, poi **esercizi completi** in formato d'esame. Le soluzioni sono nei riquadri richiudibili: prova prima da solo.
> Le soluzioni sono **una** possibile soluzione: dove il testo è ambiguo l'interpretazione scelta è scritta esplicitamente.

**Altri esercizi completi già svolti**
- [[Esami_passati_DB#Esercizio (11 punti) — Database "Lezioni"|Esame 22/06/2023 — Database "Lezioni"]]
- [[Guida_progettazione#6. Esempio svolto completo — Scuola di musica|Scuola di musica]] (esempio guidato della guida)
- Lezione 07: [[07 - Progettazione Concettuale e Modello Entità-Relazione#^ex-hotel|catena di hotel]], [[07 - Progettazione Concettuale e Modello Entità-Relazione#^es-noleggio|noleggio film]], [[07 - Progettazione Concettuale e Modello Entità-Relazione#^es-azienda-card|azienda]]
- Lezione 08: [[08 - Generalizzazioni in E-R#^es-veicoli|veicoli]], [[08 - Generalizzazioni in E-R#^es-centro|centro culturale]]
- Lezione 09: [[09 - Progettazione Logica#^es-aste-er|vendite all'asta]] (completo fino al relazionale)

---

# Parte 1 — Allenamenti brevi

> [!example]- 1. Entità o attributo?
> a) "Di ogni dipendente si conosce la città di residenza."
> b) "Di ogni dipendente si conosce la città di residenza; delle città si conoscono la provincia e il numero di abitanti."
> c) "Ogni film ha un genere (commedia, horror, …)."
> d) "Ogni film ha uno o più generi; di ogni genere si conosce una descrizione."
>
> **Soluzione**
> a) `Città` **attributo** di Dipendente (ha solo il nome).
> b) `Città` **entità** (ha proprietà proprie): Dipendente (1,1) — Residenza — (0,N) Città.
> c) `Genere` **attributo** (valori ammessi da elencare fra i vincoli).
> d) `Genere` **entità** (ha una descrizione), associazione Film (1,N) — Classificazione — (0,N) Genere.

^all-entita

> [!example]- 2. Associazione o reificazione?
> a) "Uno studente può iscriversi a più corsi; per ogni iscrizione si conosce la data."
> b) "Un cliente può noleggiare la stessa auto più volte; per ogni noleggio si conoscono data di inizio e di fine."
> c) "Un medico visita i pazienti; di ogni visita si conosce data e referto. Un paziente torna spesso dallo stesso medico."
> d) "Di ogni vasca si conosce quanti pesci di ogni specie contiene (numero attuale)."
>
> **Soluzione**
> a) **Associazione** Iscrizione (Data): la coppia (studente, corso) compare una volta.
> b) **Reifica**: Noleggio entità, chiave ⟨Cliente, Auto, DataInizio⟩.
> c) **Reifica**: Visita entità, chiave ⟨Medico, Paziente, Data⟩ (o ⟨Medico, Data, Ora⟩).
> d) **Associazione** Presenza (Numerosità): interessa solo il valore attuale, non lo storico.

^all-reificazione

> [!example]- 3. Ricorsive
> a) "Due utenti possono essere amici."
> b) "Ogni dipendente ha al più un responsabile, che è a sua volta un dipendente; un responsabile coordina più dipendenti."
> c) "Un prodotto può essere composto da altri prodotti, ognuno in una certa quantità."
>
> **Soluzione**
> a) Ricorsiva **simmetrica** `Amicizia` su Utente, (0,N) sui due rami.
> b) Ricorsiva **con ruoli** `Coordinamento`: ruolo *Coordinato* (0,1), ruolo *Responsabile* (0,N). Nel relazionale: DIPENDENTE(<u>Matricola</u>, …, Responsabile\*), FK Responsabile → DIPENDENTE (uno a molti: niente tabella).
> c) Ricorsiva con ruoli `Composizione` (Composto (0,N), Componente (0,N)), attributo Quantità. Nel relazionale: COMPOSIZIONE(<u>Composto</u>, <u>Componente</u>, Quantità) (molti a molti).

^all-ricorsive

> [!example]- 4. Due binarie o una ternaria?
> a) "Ogni corso è tenuto da un solo docente e si svolge sempre nella stessa aula."
> b) "Un docente può insegnare lo stesso corso in aule diverse e nella stessa aula lo stesso corso può essere tenuto da docenti diversi: interessa sapere chi tiene quale corso in quale aula."
> c) "Un fornitore fornisce prodotti ai reparti di un'azienda; interessa quale fornitore rifornisce quale reparto di quale prodotto, e in che quantità."
>
> **Soluzione**
> a) **Due binarie**: Corso (1,1) — Docenza — (0,N) Docente; Corso (1,1) — Ubicazione — (0,N) Aula.
> b) **Ternaria** Docente–Corso–Aula.
> c) **Ternaria** Fornitura (Fornitore, Prodotto, Reparto), attributo Quantità.

^all-ternaria

> [!example]- 5. Cardinalità dalle frasi
> Scrivi le cardinalità.
> a) "Ogni ordine contiene almeno un prodotto; un prodotto può non essere mai stato ordinato."
> b) "Ogni persona ha al più una patente; ogni patente appartiene a una persona."
> c) "Ogni calciatore è tesserato con una squadra; ogni squadra ha almeno 11 tesserati."
> d) "Un cliente può avere più conti correnti e un conto può essere cointestato a più clienti."
>
> **Soluzione**
> a) Ordine **(1,N)** — Composizione — **(0,N)** Prodotto. *(Uno a molti? No: un prodotto può stare in più ordini → molti a molti.)*
> b) Persona **(0,1)** — Possesso — **(1,1)** Patente (uno a uno).
> c) Calciatore **(1,1)** — Tesseramento — **(1,N)** Squadra; "almeno 11" è un **vincolo non esprimibile** (le cardinalità usano solo 0, 1, N).
> d) Cliente **(1,N)** — Intestazione — **(1,N)** Conto (molti a molti; minimo 1 per entrambi, interpretazione: non esistono clienti senza conto).

^all-cardinalita

> [!example]- 6. Identificazione esterna
> a) "Le sale di ogni cinema sono numerate 1, 2, 3…"
> b) "Le fatture sono numerate da 1 ripartendo ogni anno."
> c) "I reparti di un ospedale hanno un nome univoco all'interno dell'ospedale; i letti sono numerati all'interno del reparto."
>
> **Soluzione**
> a) Sala: chiave ⟨Numero, Cinema⟩, con Sala (1,1) — Appartenenza — (1,N) Cinema.
> b) **Non** serve un'entità Anno: la chiave è **interna** ⟨Numero, Anno⟩.
> c) Reparto: ⟨Nome, Ospedale⟩; Letto: ⟨Numero, Reparto⟩ = ⟨Numero, NomeReparto, Ospedale⟩ (identificazione esterna **a catena**). Nel relazionale: LETTO(<u>Numero</u>, <u>NomeReparto</u>, <u>Ospedale</u>), FK (NomeReparto, Ospedale) → REPARTO.

^all-idesterno

> [!example]- 7. Che generalizzazione?
> a) "I dipendenti sono tecnici o amministrativi; dei tecnici si conosce la qualifica, degli amministrativi l'ufficio."
> b) "Alcuni clienti sono VIP e hanno uno sconto."
> c) "Un utente può essere venditore (IBAN), acquirente (indirizzo di spedizione) o entrambi."
> d) "Le persone registrate possono essere studenti (matricola), docenti (stipendio) o nessuno dei due (personale esterno); nessuno è sia studente sia docente."
> e) "I conti sono di tipo ordinario o deposito."
>
> **Soluzione**
> a) **(t,e)** Dipendente → Tecnico, Amministrativo.
> b) **Sottoinsieme** Cliente → VIP (Sconto).
> c) **(t,s)** Utente → Venditore, Acquirente.
> d) **(p,e)** Persona → Studente, Docente.
> e) **Nessuna generalizzazione**: i tipi non hanno nulla di proprio → attributo `Tipo ∈ {ordinario, deposito}`.

^all-generalizzazioni

> [!example]- 8. Ristrutturare una generalizzazione
> `Contenuto` (● Codice, Titolo, Anno) con generalizzazione **(t,e)** → `Film` (Durata, Regista), `Serie` (NumStagioni); solo le serie hanno un'associazione `Episodi` con l'entità `Episodio`. `Contenuto` partecipa a `Visualizzazione` con `Utente`.
> Applica le tre alternative e scrivi le tabelle che ne derivano.
>
> **Soluzione**
> **1. Figlie nel padre**
> - CONTENUTO(<u>Codice</u>, Titolo, Anno, Tipo, Durata\*, Regista\*, NumStagioni\*) — Tipo ∈ {Film, Serie}
> - EPISODIO(…, Serie) — FK Serie → CONTENUTO (vincolo: deve essere un contenuto di Tipo = Serie)
> - Vincoli: Durata, Regista non nulli sse Tipo = Film; NumStagioni non nullo sse Tipo = Serie.
>
> **2. Padre nelle figlie** (possibile: è totale)
> - FILM(<u>Codice</u>, Titolo, Anno, Durata, Regista) · SERIE(<u>Codice</u>, Titolo, Anno, NumStagioni)
> - `Visualizzazione` si sdoppia: VIS_FILM(<u>Utente</u>, <u>Film</u>, …) e VIS_SERIE(<u>Utente</u>, <u>Serie</u>, …)
> - Vincolo: lo stesso Codice non compare sia in FILM sia in SERIE.
>
> **3. Sostituzione con associazioni**
> - CONTENUTO(<u>Codice</u>, Titolo, Anno) · FILM(<u>Contenuto</u>, Durata, Regista) · SERIE(<u>Contenuto</u>, NumStagioni)
> - FK Contenuto → CONTENUTO in FILM e SERIE.
> - Vincolo (da t,e): ogni codice di CONTENUTO compare **esattamente** in una fra FILM e SERIE.
>
> **Quale scegliere?** La 1 è la più semplice (pochi attributi specifici); la 3 è preferibile se le figlie hanno molte associazioni proprie; la 2 sdoppia `Visualizzazione`, quindi qui è la meno comoda.

^all-ristrutturazione

> [!example]- 9. Traduci in tabelle
> a) Studente (● Matricola) **(0,1)** — Tutoraggio (DataInizio) — **(0,N)** Docente (● Codice)
> b) Nazione (● Nome) **(1,1)** — Capitale — **(1,1)** Città (● Nome, ● Nazione: chiave esterna tramite un'altra associazione `Appartenenza`)
> c) Attore (● CF) **(1,N)** — Interpretazione (Ruolo) — **(1,N)** Film (● Codice)
> d) Paziente (● CF) **(1,1)** — Assegnazione — **(0,1)** Letto (● Numero)
>
> **Soluzione**
> a) Uno a molti, lato "1" = Studente (0,1): STUDENTE(<u>Matricola</u>, …, Tutor\*, DataInizio\*), FK Tutor → DOCENTE.
> b) Uno a uno con entrambi (1,1): NAZIONE(<u>Nome</u>, NomeCapitale), FK (NomeCapitale, Nome) → CITTÀ(Nome, Nazione), NomeCapitale UNIQUE. *(Si può anche mettere in CITTÀ, ma la colonna sarebbe nulla per tutte le città non capitali.)*
> c) Molti a molti: INTERPRETAZIONE(<u>Attore</u>, <u>Film</u>, Ruolo). *(Se un attore può avere due ruoli nello stesso film, Ruolo entra nella chiave.)*
> d) Uno a uno: la FK va nella tabella con partecipazione obbligatoria → PAZIENTE(<u>CF</u>, …, Letto) con Letto UNIQUE, FK Letto → LETTO.

^all-traduzione

> [!example]- 10. Trova i vincoli non esprimibili
> Schema: Corso (1,1) — Docenza — (0,N) Docente; Studente (0,N) — Esame (Voto, Data) — (0,N) Corso; Corso — Propedeuticità (ricorsiva, ruoli *Propedeutico* / *Successivo*).
> Elenca almeno quattro vincoli non esprimibili sensati.
>
> **Soluzione (esempi)**
> 1. Voto fra 18 e 30.
> 2. Uno studente può sostenere l'esame di un corso solo dopo aver superato gli esami dei corsi propedeutici (Data successiva).
> 3. Un corso non è propedeutico a se stesso, né direttamente né tramite un ciclo.
> 4. La data di un esame non è nel futuro.
> 5. Un docente non tiene più di N corsi (se il testo lo dice).

^all-vincoli

---

# Parte 2 — Esercizi completi (formato d'esame)

Per ogni esercizio:
1. Si disegni lo **schema ER** (entità, associazioni, attributi, identificatori, cardinalità, generalizzazioni con tipo, vincoli non esprimibili, interpretazioni).
2. Si disegni lo **schema ER ristrutturato** (solo le modifiche).
3. Si scriva lo **schema relazionale** (chiavi sottolineate, attributi opzionali con \*, vincoli di integrità referenziale, altri vincoli).

---

## Esercizio A — Clinica veterinaria

> [!note] Testo
> Una clinica veterinaria vuole gestire visite e prescrizioni. Dei proprietari si conosce CF, nome, cognome, indirizzo (via, città, CAP) ed eventualmente il telefono. Ogni animale appartiene a un solo proprietario ed è identificato dal suo nome insieme al proprietario (lo stesso proprietario non dà lo stesso nome a due animali); se ne conosce la specie e la data di nascita. Dei cani si conosce anche la razza e il numero di microchip (univoco); dei gatti si sa se vivono in appartamento. Ci sono anche animali di altre specie (conigli, criceti…) di cui non interessano altre informazioni. Dei veterinari si conosce la matricola, nome, cognome e le specializzazioni (una o più). Ogni visita riguarda un animale ed è effettuata da un veterinario in una certa data e ora; se ne registrano la diagnosi e il costo. Un animale può essere visitato più volte, anche dallo stesso veterinario. In una visita possono essere prescritti più farmaci, ognuno con un dosaggio; dei farmaci si conosce il codice, il nome commerciale e il principio attivo.

> [!success]- 1. Schema ER
> ```mermaid
> flowchart LR
>     PRO["Proprietario<br/>● CF · Nome · Cognome<br/>Indirizzo (Via, Città, CAP) · Telefono (0,1)"]
>     ANI["Animale<br/>Nome · Specie · DataNascita<br/>● ⟨Nome, Proprietario⟩"]
>     CAN["Cane<br/>Razza · Microchip"]
>     GAT["Gatto<br/>Appartamento"]
>     VET["Veterinario<br/>● Matricola · Nome · Cognome<br/>Specializzazione (1,N)"]
>     VIS["Visita<br/>Data · Ora · Diagnosi · Costo<br/>● ⟨Veterinario, Data, Ora⟩"]
>     FAR["Farmaco<br/>● Codice · NomeCommerciale<br/>PrincipioAttivo"]
>     POS{Possesso}
>     VA{V-A}
>     VV{V-V}
>     PRE{"Prescrizione<br/>(Dosaggio)"}
>     PRO ---|"(1,N)"| POS ---|"(1,1)"| ANI
>     VIS ---|"(1,1)"| VA ---|"(0,N)"| ANI
>     VIS ---|"(1,1)"| VV ---|"(0,N)"| VET
>     VIS ---|"(0,N)"| PRE ---|"(0,N)"| FAR
>     CAN -->|"(p,e)"| ANI
>     GAT -->|"(p,e)"| ANI
> ```
>
> **Scelte**
> - `Visita` è **reificata**: lo stesso animale può essere visitato più volte dallo stesso veterinario.
> - Chiave di Visita ⟨Veterinario, Data, Ora⟩ (interpretazione: un veterinario non fa due visite contemporaneamente). Anche ⟨Animale, Data, Ora⟩ è un identificatore.
> - Generalizzazione Animale → Cane, Gatto **(p,e)**: esistono altre specie (parziale), un animale non è sia cane sia gatto (esclusiva).
> - `Microchip` è univoco, ma sta su una figlia: non può essere chiave di Animale (lo si segna come vincolo).
> - `Specializzazione` attributo multivalore (1,N); `Indirizzo` composto.
>
> **Vincoli non esprimibili**
> - RV1: un animale è Cane se e solo se Specie = "cane" (lo stesso per Gatto).
> - RV2: due cani non hanno lo stesso Microchip.
> - RV3: un animale non ha due visite nella stessa data e ora.
> - RV4: la data della visita non precede la data di nascita dell'animale.

> [!success]- 2. Ristrutturazione
> 1. **Ridondanze**: Specie e la generalizzazione dicono la stessa cosa per cani e gatti; Specie si mantiene perché serve per le altre specie (RV1 garantisce la coerenza).
> 2. **Generalizzazione** (p,e) → **figlie nel padre**: Animale riceve `Razza (0,1)`, `Microchip (0,1)`, `Appartamento (0,1)`. Non serve un attributo Tipo: c'è già Specie.
> 3. **Multivalore** Specializzazione → entità `Specializzazione` (● Nome) con associazione `Competenza`: Veterinario (1,N) · Specializzazione (1,N) (più veterinari possono avere la stessa specializzazione). **Composto** Indirizzo → Via, Città, CAP.
> 4. **Identificatori**: la chiave di Visita (3 attributi) si propagherebbe in Prescrizione → si introduce la chiave artificiale `CodVisita`; ⟨Veterinario, Data, Ora⟩ resta UNIQUE.

> [!success]- 3. Schema relazionale
> - PROPRIETARIO(<u>CF</u>, Nome, Cognome, Via, Città, CAP, Telefono\*)
> - ANIMALE(<u>Nome</u>, <u>Proprietario</u>, Specie, DataNascita, Razza\*, Microchip\*, Appartamento\*)
>   FK: Proprietario → PROPRIETARIO(CF) · UNIQUE (Microchip)
> - VETERINARIO(<u>Matricola</u>, Nome, Cognome)
> - SPECIALIZZAZIONE(<u>Nome</u>)
> - COMPETENZA(<u>Veterinario</u>, <u>Specializzazione</u>)
>   FK: Veterinario → VETERINARIO; Specializzazione → SPECIALIZZAZIONE
> - VISITA(<u>CodVisita</u>, NomeAnimale, Proprietario, Veterinario, Data, Ora, Diagnosi, Costo)
>   FK: (NomeAnimale, Proprietario) → ANIMALE(Nome, Proprietario); Veterinario → VETERINARIO
>   UNIQUE (Veterinario, Data, Ora) · UNIQUE (NomeAnimale, Proprietario, Data, Ora)
> - FARMACO(<u>Codice</u>, NomeCommerciale, PrincipioAttivo)
> - PRESCRIZIONE(<u>Visita</u>, <u>Farmaco</u>, Dosaggio)
>   FK: Visita → VISITA(CodVisita); Farmaco → FARMACO(Codice)
>
> **Altri vincoli**: Razza e Microchip non nulli se e solo se Specie = "cane"; Appartamento non nullo se e solo se Specie = "gatto"; Costo ≥ 0; ogni veterinario compare in almeno una riga di COMPETENZA.

^es-veterinaria

---

## Esercizio B — Rete di biblioteche

> [!note] Testo
> Una rete di biblioteche comunali vuole gestire il proprio patrimonio. Ogni biblioteca ha un nome univoco, un indirizzo e un orario di apertura. Dei libri si conosce ISBN, titolo, anno di pubblicazione, editore e gli autori (uno o più), di cui si conoscono codice, nome e cognome. Ogni biblioteca possiede una o più copie dei libri; ogni copia è identificata da un numero di inventario progressivo all'interno della biblioteca e se ne conosce lo stato di conservazione. Gli utenti hanno un numero di tessera valido in tutte le biblioteche; se ne conoscono nome, cognome ed email. Gli utenti sono studenti (se ne conosce la scuola) o adulti; alcuni adulti sono volontari, e per loro si registra la biblioteca in cui prestano servizio. Ogni prestito riguarda una copia e un utente; si registrano la data di inizio, la data di scadenza e, quando avviene, la data di restituzione. Lo stesso utente può prendere in prestito più volte la stessa copia.

> [!success]- 1. Schema ER
> ```mermaid
> flowchart LR
>     BIB["Biblioteca<br/>● Nome · Indirizzo · Orario"]
>     LIB["Libro<br/>● ISBN · Titolo · Anno · Editore"]
>     AUT["Autore<br/>● Codice · Nome · Cognome"]
>     COP["Copia<br/>NumInventario · Stato<br/>● ⟨NumInventario, Biblioteca⟩"]
>     UTE["Utente<br/>● Tessera · Nome · Cognome · Email"]
>     STU["Studente<br/>Scuola"]
>     ADU["Adulto"]
>     VOL["Volontario"]
>     PRE["Prestito<br/>DataInizio · DataScadenza<br/>DataRestituzione (0,1)<br/>● ⟨Copia, DataInizio⟩"]
>     SCR{Scrittura}
>     ESE{Esemplare}
>     POS{Possesso}
>     PC{P-C}
>     PU{P-U}
>     SER{Servizio}
>     LIB ---|"(1,N)"| SCR ---|"(1,N)"| AUT
>     COP ---|"(1,1)"| ESE ---|"(1,N)"| LIB
>     COP ---|"(1,1)"| POS ---|"(1,N)"| BIB
>     PRE ---|"(1,1)"| PC ---|"(0,N)"| COP
>     PRE ---|"(1,1)"| PU ---|"(0,N)"| UTE
>     VOL ---|"(1,1)"| SER ---|"(0,N)"| BIB
>     STU -->|"(t,e)"| UTE
>     ADU -->|"(t,e)"| UTE
>     VOL -->|"sottoinsieme"| ADU
> ```
>
> **Scelte**
> - `Copia` identificata esternamente dalla biblioteca (numero progressivo **all'interno** della biblioteca).
> - `Prestito` **reificato** (stesso utente, stessa copia, più volte). Chiave ⟨Copia, DataInizio⟩ — interpretazione: una copia non viene prestata due volte nello stesso giorno.
> - Utente → Studente, Adulto **(t,e)**; Adulto → Volontario **sottoinsieme**; l'associazione `Servizio` parte dalla figlia Volontario.
> - `Editore` è un attributo (solo il nome).
> - Libro (1,N) su Esemplare: interpretazione, in catalogo ci sono solo libri con almeno una copia.
>
> **Vincoli non esprimibili**
> - RV1: DataScadenza > DataInizio; DataRestituzione ≥ DataInizio.
> - RV2: due prestiti della stessa copia non si sovrappongono nel tempo.
> - RV3: una copia non può essere prestata se un suo prestito precedente non è ancora stato restituito (caso particolare di RV2).

> [!success]- 2. Ristrutturazione
> 1. **Ridondanze**: nessuna.
> 2. **Generalizzazioni**: tutto accorpato in `Utente` (figlie con pochissimi attributi):
>    - `Tipo ∈ {Studente, Adulto}` (t,e: mai NULL);
>    - `Scuola (0,1)`;
>    - `Servizio` ora collega Utente **(0,1)** e Biblioteca (0,N): un utente è volontario se e solo se partecipa a Servizio.
> 3. **Multivalore/composti**: nessuno.
> 4. **Identificatori**: invariati.

> [!success]- 3. Schema relazionale
> - BIBLIOTECA(<u>Nome</u>, Indirizzo, Orario)
> - LIBRO(<u>ISBN</u>, Titolo, Anno, Editore)
> - AUTORE(<u>Codice</u>, Nome, Cognome)
> - SCRITTURA(<u>Libro</u>, <u>Autore</u>)
>   FK: Libro → LIBRO(ISBN); Autore → AUTORE(Codice)
> - COPIA(<u>NumInventario</u>, <u>Biblioteca</u>, Libro, Stato)
>   FK: Biblioteca → BIBLIOTECA(Nome); Libro → LIBRO(ISBN)
> - UTENTE(<u>Tessera</u>, Nome, Cognome, Email, Tipo, Scuola\*, BibliotecaServizio\*)
>   FK: BibliotecaServizio → BIBLIOTECA(Nome)
> - PRESTITO(<u>NumInventario</u>, <u>Biblioteca</u>, <u>DataInizio</u>, Utente, DataScadenza, DataRestituzione\*)
>   FK: (NumInventario, Biblioteca) → COPIA(NumInventario, Biblioteca); Utente → UTENTE(Tessera)
>
> **Altri vincoli**: Tipo ∈ {Studente, Adulto}; Scuola non nulla se e solo se Tipo = Studente; BibliotecaServizio nulla se Tipo = Studente; RV1 e RV2.
>
> **Osservazione**: le associazioni uno a molti `Esemplare`, `Possesso`, `P-C`, `P-U`, `Servizio` **non** sono diventate tabelle; solo `Scrittura` (molti a molti) lo è.

^es-biblioteca

---

## Esercizio C — Tornei di calcetto

> [!note] Testo
> Un'associazione sportiva organizza tornei di calcetto. Ogni torneo è identificato da nome ed edizione (anno) e ha una quota di iscrizione. Le squadre hanno un nome univoco e un colore di maglia; ogni squadra si iscrive a uno o più tornei. Per ogni torneo a cui è iscritta, ogni squadra presenta una rosa di giocatori, ognuno con un numero di maglia; un giocatore può giocare in squadre diverse in tornei diversi, ma in un torneo gioca per una sola squadra. Dei giocatori si conoscono CF, nome, cognome e data di nascita. Le partite di un torneo sono numerate progressivamente; di ogni partita si conoscono la data, il campo, la squadra di casa, quella ospite e il risultato. Di ogni gol si conoscono la partita, il minuto e il giocatore che l'ha segnato. Ogni partita è diretta da un arbitro, di cui si conoscono codice, nome e cognome.

> [!success]- 1. Schema ER
> ```mermaid
> flowchart LR
>     TOR["Torneo<br/>● ⟨Nome, Edizione⟩ · Quota"]
>     SQU["Squadra<br/>● Nome · ColoreMaglia"]
>     GIO["Giocatore<br/>● CF · Nome · Cognome · DataNascita"]
>     PAR["Partita<br/>Numero · Data · Campo<br/>GolCasa (0,1) · GolOspite (0,1)<br/>● ⟨Numero, Torneo⟩"]
>     GOL["Gol<br/>Minuto<br/>● ⟨Partita, Minuto, Giocatore⟩"]
>     ARB["Arbitro<br/>● Codice · Nome · Cognome"]
>     ISC{Iscrizione}
>     ROS{"Rosa<br/>(NumeroMaglia)"}
>     CAL{Calendario}
>     CAS{Casa}
>     OSP{Ospite}
>     DIR{Direzione}
>     MAR{Marcatura}
>     NEL{G-P}
>     SQU ---|"(1,N)"| ISC ---|"(0,N)"| TOR
>     GIO ---|"(1,N)"| ROS
>     ROS ---|"(1,N)"| SQU
>     ROS ---|"(0,N)"| TOR
>     PAR ---|"(1,1)"| CAL ---|"(0,N)"| TOR
>     PAR ---|"(1,1)"| CAS ---|"(0,N)"| SQU
>     PAR ---|"(1,1)"| OSP ---|"(0,N)"| SQU
>     PAR ---|"(1,1)"| DIR ---|"(0,N)"| ARB
>     GOL ---|"(1,1)"| NEL ---|"(0,N)"| PAR
>     GOL ---|"(1,1)"| MAR ---|"(0,N)"| GIO
> ```
>
> **Scelte**
> - `Rosa` è **ternaria** (Giocatore, Squadra, Torneo): il numero di maglia dipende da tutti e tre.
> - Due associazioni distinte `Casa` e `Ospite` fra Partita e Squadra.
> - `Gol` **reificato**: lo stesso giocatore può segnare più gol nella stessa partita. Chiave ⟨Partita, Minuto, Giocatore⟩.
> - Risultato = `GolCasa`, `GolOspite`, opzionali (partita non ancora giocata).
>
> **Vincoli non esprimibili**
> - RV1: in un torneo un giocatore compare nella rosa di **una sola** squadra.
> - RV2: una squadra presenta una rosa solo per i tornei a cui è iscritta.
> - RV3: squadra di casa ≠ squadra ospite; entrambe iscritte al torneo della partita.
> - RV4: chi segna un gol è nella rosa della squadra di casa o ospite per quel torneo.
> - RV5 (derivazione): GolCasa e GolOspite = numero di gol segnati dai giocatori delle due squadre.
> - RV6: nella stessa squadra e nello stesso torneo due giocatori non hanno lo stesso numero di maglia.

> [!success]- 2. Ristrutturazione
> 1. **Ridondanza**: il risultato è derivabile dai gol (RV5). Si **mantiene**: classifiche e calendari lo leggono continuamente, mentre i gol si inseriscono raramente (una volta per partita).
> 2. **Generalizzazioni / multivalore**: nessuno.
> 3. **Identificatori**: la chiave di Partita ⟨Numero, NomeTorneo, Edizione⟩ si propagherebbe in Gol (5 attributi) → chiave artificiale `IdPartita`; ⟨Numero, NomeTorneo, Edizione⟩ resta UNIQUE.

> [!success]- 3. Schema relazionale
> - TORNEO(<u>Nome</u>, <u>Edizione</u>, Quota)
> - SQUADRA(<u>Nome</u>, ColoreMaglia)
> - ISCRIZIONE(<u>Squadra</u>, <u>NomeTorneo</u>, <u>Edizione</u>)
>   FK: Squadra → SQUADRA; (NomeTorneo, Edizione) → TORNEO
> - GIOCATORE(<u>CF</u>, Nome, Cognome, DataNascita)
> - ROSA(<u>Giocatore</u>, <u>NomeTorneo</u>, <u>Edizione</u>, Squadra, NumeroMaglia)
>   FK: Giocatore → GIOCATORE; (Squadra, NomeTorneo, Edizione) → ISCRIZIONE
>   UNIQUE (Squadra, NomeTorneo, Edizione, NumeroMaglia)
> - ARBITRO(<u>Codice</u>, Nome, Cognome)
> - PARTITA(<u>IdPartita</u>, Numero, NomeTorneo, Edizione, Data, Campo, Casa, Ospite, GolCasa\*, GolOspite\*, Arbitro)
>   FK: (Casa, NomeTorneo, Edizione) → ISCRIZIONE; (Ospite, NomeTorneo, Edizione) → ISCRIZIONE; Arbitro → ARBITRO
>   UNIQUE (Numero, NomeTorneo, Edizione)
> - GOL(<u>Partita</u>, <u>Minuto</u>, <u>Giocatore</u>)
>   FK: Partita → PARTITA(IdPartita); Giocatore → GIOCATORE
>
> **Altri vincoli**: Casa ≠ Ospite; RV4 e RV5; GolCasa e GolOspite entrambi nulli o entrambi non nulli.
>
> > [!tip] Vincoli diventati esprimibili
> > - **RV1** è diventato la **chiave** di ROSA: ⟨Giocatore, Torneo⟩ **senza** Squadra.
> > - **RV2** e la parte "iscritte al torneo" di **RV3** sono diventati **FK verso ISCRIZIONE**.
> > - **RV6** è diventato un **UNIQUE**.

^es-torneo

---

## Esercizio D — Piattaforma di corsi online (da svolgere)

> [!note] Testo
> Una piattaforma di e-learning offre corsi online. Ogni corso ha un codice, un titolo, una descrizione, un prezzo e una categoria (informatica, lingue, …); un corso può avere come prerequisito altri corsi. Ogni corso è composto da moduli numerati progressivamente nel corso, ognuno con un titolo e una durata in minuti. I corsi sono creati da uno o più docenti (email univoca, nome, cognome, biografia); per ogni corso uno dei docenti è il responsabile. Gli utenti (email univoca, nome, data di registrazione) acquistano corsi: per ogni acquisto si registrano la data e il prezzo pagato (che può differire dal prezzo del corso per via degli sconti). Un utente non acquista due volte lo stesso corso. Per ogni modulo si registra quando ciascun utente lo ha completato. Gli utenti possono lasciare al più una recensione per corso acquistato, con un voto da 1 a 5 e un commento facoltativo. Alcuni utenti sono aziende, di cui si conoscono partita IVA e ragione sociale.

> [!success]- Traccia di soluzione
> **ER**
> - Entità: Corso (● Codice), Modulo (● ⟨Numero, Corso⟩), Docente (● Email), Utente (● Email), Azienda ⊂ Utente (sottoinsieme: PartitaIVA, RagioneSociale).
> - `Categoria`: attributo (ha solo il nome).
> - `Prerequisito`: ricorsiva con ruoli su Corso, (0,N)–(0,N).
> - `Creazione` Docente (0,N) — (1,N) Corso; `Responsabile` Docente (0,N) — (1,1) Corso.
> - `Acquisto` Utente (0,N) — (0,N) Corso, attributi Data, PrezzoPagato: **associazione**, non reificata ("non acquista due volte lo stesso corso").
> - `Completamento` Utente (0,N) — (0,N) Modulo, attributo Data.
> - `Recensione` Utente (0,N) — (0,N) Corso, attributi Voto, Commento (0,1). *(In alternativa: attributi opzionali di Acquisto, visto che si recensisce solo un corso acquistato.)*
>
> **Vincoli non esprimibili**: il responsabile è uno dei creatori del corso; si recensisce e si completa un modulo solo di un corso acquistato; Voto ∈ [1, 5]; niente cicli di prerequisiti; PartitaIVA univoca.
>
> **Ristrutturazione**: sottoinsieme Azienda accorpato in Utente (PartitaIVA\*, RagioneSociale\*).
>
> **Relazionale**
> - CORSO(<u>Codice</u>, Titolo, Descrizione, Prezzo, Categoria, Responsabile) — FK Responsabile → DOCENTE
> - PREREQUISITO(<u>Corso</u>, <u>Richiesto</u>) — FK entrambi → CORSO
> - MODULO(<u>Corso</u>, <u>Numero</u>, Titolo, Durata) — FK Corso → CORSO
> - DOCENTE(<u>Email</u>, Nome, Cognome, Biografia)
> - CREAZIONE(<u>Docente</u>, <u>Corso</u>)
> - UTENTE(<u>Email</u>, Nome, DataRegistrazione, PartitaIVA\*, RagioneSociale\*) — UNIQUE PartitaIVA
> - ACQUISTO(<u>Utente</u>, <u>Corso</u>, Data, PrezzoPagato)
> - COMPLETAMENTO(<u>Utente</u>, <u>Corso</u>, <u>NumModulo</u>, Data) — FK (Corso, NumModulo) → MODULO; FK (Utente, Corso) → ACQUISTO (impone "solo moduli di corsi acquistati")
> - RECENSIONE(<u>Utente</u>, <u>Corso</u>, Voto, Commento\*) — FK (Utente, Corso) → ACQUISTO
>
> Altri vincoli: (Responsabile, Codice) deve comparire in CREAZIONE; Voto fra 1 e 5; Corso ≠ Richiesto.

^es-elearning
