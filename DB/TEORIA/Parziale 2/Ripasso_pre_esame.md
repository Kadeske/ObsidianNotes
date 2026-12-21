# Ripasso pre-esame — Parziale 2

> Ultimi esercizi prima del compito: **tutti nuovi**, mai visti nelle altre note, in formato d'esame.
> - **Riscaldamento** (15 min): domande veloci sugli errori più frequenti.
> - **Simulazione 1** e **Simulazione 2**: ognuna è un compito completo, con 1 progettazione (**60 min**) e la normalizzazione (**20 min**).
>
> Le soluzioni sono nei riquadri chiusi. Le soluzioni di normalizzazione sono state verificate al computer.

> [!important] Come usarlo
> 1. Fai le simulazioni **a tempo**, con timer, **senza appunti**, su carta come al compito.
> 2. Correggi con la soluzione e con la [[#Griglia di correzione della progettazione|griglia]] in fondo.
> 3. Per ogni errore, rileggi la sezione indicata della [[Guida_progettazione]] o della [[Guida_normalizzazione]].
> 4. Una soluzione di progettazione **diversa** dalla mia non è per forza sbagliata: conta che rispetti tutte le frasi del testo e che le interpretazioni siano scritte.

---

# Riscaldamento (15 minuti)

> [!example] R1 — Che tipo di generalizzazione?
> a) "Ogni dipendente è a tempo pieno oppure part-time."
> b) "Alcuni clienti sono aziende, altri sono privati; esistono anche clienti occasionali di cui non interessa il tipo."
> c) "Un socio può essere atleta, allenatore o entrambi; ogni socio è almeno una delle due cose."

^r1

> [!success]- Soluzione
> a) **(t,e)** — b) **(p,e)** — c) **(t,s)**.
> Parola chiave: "oppure / solo uno" → esclusiva; "o entrambi" → sovrapposta; "esistono anche altri" → parziale.

> [!example] R2 — Associazione o entità?
> a) "Un medico può visitare lo stesso paziente più volte; di ogni visita interessa la data."
> b) "Per ogni attore si sa in quali film ha recitato e con quale ruolo." (un ruolo per film)

^r2

> [!success]- Soluzione
> a) **Entità** `Visita` (reificazione): la coppia ⟨medico, paziente⟩ si ripete. Chiave ad esempio ⟨Medico, Paziente, Data⟩.
> b) **Associazione** `Recita` con attributo `Ruolo`: ogni coppia ⟨attore, film⟩ compare una sola volta.

> [!example] R3 — Cardinalità
> "Ogni corso ha un solo docente titolare; un docente può non essere titolare di alcun corso, o esserlo di più corsi."

^r3

> [!success]- Soluzione
> Corso **(1,1)** — Titolarità — **(0,N)** Docente. In tabella: colonna `Titolare` (FK) in CORSO.

> [!example] R4 — Traduci l'uno a uno
> Dipendente **(0,1)** — Dirige — **(1,1)** Reparto. Come diventa in tabelle?

^r4

> [!success]- Soluzione
> La FK va dal lato **(1,1)**: REPARTO(<u>Codice</u>, …, Direttore) con Direttore → DIPENDENTE, **NOT NULL** e **UNIQUE** (un dipendente dirige al più un reparto).
> Metterla in DIPENDENTE darebbe una colonna quasi sempre NULL.

> [!example] R5 — Identificatore esterno
> Una camera è identificata dal suo numero e dall'albergo. Con che cardinalità partecipa `Camera` all'associazione con `Albergo`?

^r5

> [!success]- Soluzione
> **(1,1)**. Con (0,N) o (0,1) non si saprebbe a quale albergo riferire il numero (è l'errore dell'[[Esercizi_ufficiali#^u-a3-6|esercizio ufficiale A3.6]]).

> [!example] R6 — Attributo multivalore
> `Cliente` (<u>CF</u>, Nome, Telefono (1,N)). Come lo traduci?

^r6

> [!success]- Soluzione
> CLIENTE(<u>CF</u>, Nome) e TELEFONO(<u>Numero</u>, Cliente), con FK Cliente → CLIENTE.
> Se lo stesso numero può appartenere a più clienti (telefono di casa condiviso), la chiave diventa ⟨Numero, Cliente⟩.
> Vincolo: ogni cliente compare almeno una volta in TELEFONO, per il minimo 1.

> [!example] R7 — Ridondanza
> `Corso` ha l'attributo `NumeroIscritti`, e c'è l'associazione `Iscrizione` tra Studente e Corso. Cosa fai in ristrutturazione?

^r7

> [!success]- Soluzione
> `NumeroIscritti` è **ridondante**: si ricava contando le iscrizioni. Due scelte, entrambe accettabili se **motivate**:
> - **la elimini**: niente rischio di incoerenza;
> - **la tieni**: il numero è letto spesso, ad esempio per mostrare i posti liberi; va aggiornata a ogni iscrizione.

> [!example] R8 — Chiusura e chiave
> R(A, B, C, D, E), F = { A → B, B → C, CD → E }. Calcola $\{A, D\}^+$. AD è chiave? È l'unica?

^r8

> [!success]- Soluzione
> $\{A, D\}^+$: A → B, B → C, CD → E → **{A, B, C, D, E}**: superchiave. Minimale: $A^+ = \{A, B, C\}$, $D^+ = \{D\}$ → **chiave**.
> È l'**unica**: A e D non compaiono mai a destra, quindi stanno in ogni chiave, e AD basta già.

> [!example] R9 — BCNF in 30 secondi
> R(A, B, C) con chiave {A} e F = { A → BC, B → C }. È in BCNF?

^r9

> [!success]- Soluzione
> **No**: B → C ha a sinistra B, che non è superchiave ($B^+ = \{B, C\}$). Decomposizione: (<u>B</u>, C), (<u>A</u>, B).

> [!example] R10 — Il nucleo
> Perché un attributo che **non compare mai a destra** di una FD deve stare in **ogni** chiave? E vale il contrario?

^r10

> [!success]- Soluzione
> Nessuna FD può "produrlo": l'unico modo per averlo nella chiusura è metterlo all'inizio. Il contrario **non vale**: un attributo che compare a destra può comunque far parte di una chiave (vedi N1 qui sotto).

---

# Simulazione 1 — 80 minuti

## Progettazione (60 min) — Rete di autoscuole

> [!example] S1.P — Rete di autoscuole
> Si vuole progettare la base di dati di una rete di autoscuole.
>
> Di ogni autoscuola si conosce un codice univoco, il nome, l'indirizzo e uno o più numeri di telefono. Ogni autoscuola impiega almeno un istruttore e possiede almeno un veicolo.
>
> Delle persone si conoscono codice fiscale, nome e cognome. Le persone sono istruttori, allievi o entrambe le cose: un istruttore può infatti iscriversi come allievo per conseguire una patente superiore. Degli istruttori si conosce la data di assunzione e l'autoscuola in cui lavorano (una sola). Degli allievi si conosce la data di nascita, l'autoscuola a cui sono iscritti (una sola) e la data di iscrizione. Per ogni allievo si vuole conoscere anche il numero di guide svolte.
>
> Dei veicoli si conosce la targa, il modello, il tipo di patente per cui sono usati (A, B, C…) e l'autoscuola proprietaria.
>
> Un allievo svolge guide con un istruttore su un veicolo, in una certa data e ora. Lo stesso allievo può fare più guide con lo stesso istruttore. Un veicolo non può essere usato per due guide nella stessa data e ora.
>
> Gli allievi sostengono esami, che possono ripetere se bocciati, ma non più di un esame nello stesso giorno. Di ogni esame si conosce la data e l'esito. Ogni esame è di teoria o di pratica: degli esami di teoria si conosce il numero di errori, di quelli di pratica il nome dell'esaminatore.
>
> 1. Si disegni lo **schema ER**: entità, associazioni, attributi e identificatori, cardinalità, generalizzazioni (totale/parziale, esclusiva/sovrapposta), vincoli non esprimibili. Ove necessario, indicare la propria interpretazione.
> 2. Si disegni lo schema ER **ristrutturato**, riportando solo le modifiche.
> 3. Si scriva lo **schema relazionale**: chiavi sottolineate, `*` per gli attributi che ammettono valori nulli, vincoli di integrità referenziale ed eventuali altri vincoli.

^s1-p

> [!success]- Soluzione — 1. Schema ER
> **Le frasi che decidono**
>
> | Frase | Scelta |
> |---|---|
> | "uno o più numeri di telefono" | Telefono attributo **multivalore (1,N)** |
> | "istruttori, allievi o entrambe le cose" | Persona → Istruttore, Allievo: **(t,s)** |
> | "più guide con lo stesso istruttore" | `Guida` **reificata** (entità) |
> | "un veicolo non può essere usato per due guide nella stessa data e ora" | chiave di Guida: ⟨**Veicolo**, Data, Ora⟩ (esterna) |
> | "non più di un esame nello stesso giorno" | chiave di Esame: ⟨**Allievo**, Data⟩ (esterna) |
> | "di teoria o di pratica" | Esame → Teoria, Pratica: **(t,e)** |
> | "numero di guide svolte" | attributo `NumGuide` di Allievo: **ridondante** (si decide in ristrutturazione) |
>
> **Entità**
>
> | Entità | Attributi | Identificatore |
> |---|---|---|
> | AUTOSCUOLA | Codice, Nome, Indirizzo, Telefono (1,N) | Codice |
> | PERSONA | CF, Nome, Cognome | CF |
> | ISTRUTTORE (figlia) | DataAssunzione | ereditato |
> | ALLIEVO (figlia) | DataNascita, NumGuide | ereditato |
> | VEICOLO | Targa, Modello, TipoPatente | Targa |
> | GUIDA | Data, Ora | ⟨Veicolo, Data, Ora⟩ esterno |
> | ESAME | Data, Esito | ⟨Allievo, Data⟩ esterno |
> | TEORIA (figlia) | NumErrori | ereditato |
> | PRATICA (figlia) | Esaminatore | ereditato |
>
> **Associazioni**
>
> | Associazione | Cardinalità | Attributi |
> |---|---|---|
> | Lavora: Istruttore – Autoscuola | Istruttore (1,1) · Autoscuola (1,N) | — |
> | Iscrizione: Allievo – Autoscuola | Allievo (1,1) · Autoscuola (0,N) | DataIscrizione |
> | Possiede: Veicolo – Autoscuola | Veicolo (1,1) · Autoscuola (1,N) | — |
> | Svolge: Guida – Allievo | Guida (1,1) · Allievo (0,N) | — |
> | Tiene: Guida – Istruttore | Guida (1,1) · Istruttore (0,N) | — |
> | Usa: Guida – Veicolo (identificante) | Guida (1,1) · Veicolo (0,N) | — |
> | Sostiene: Esame – Allievo (identificante) | Esame (1,1) · Allievo (0,N) | — |
>
> **Vincoli non esprimibili in ER**
> - In una guida, l'istruttore non può essere anche l'allievo (stesso CF).
> - Istruttore e veicolo di una guida appartengono all'autoscuola dell'allievo.
> - Un istruttore (e un allievo) non può avere due guide nella stessa data e ora.
> - `NumGuide` deve essere uguale al numero di guide dell'allievo (se la si tiene).

> [!success]- Soluzione — 2. Ristrutturazione
> | Cosa | Scelta | Perché |
> |---|---|---|
> | `NumGuide` (ridondanza) | **eliminato** | si ricava contando le guide; accettabile anche tenerlo, motivando (letto spesso) |
> | Telefono (1,N) | nuova entità **TELEFONO**(Numero) con Autoscuola (1,N) — Recapito — (1,1) Telefono | i multivalore non esistono nel relazionale |
> | Persona → Istruttore, Allievo (t,s) | **sostituzione con associazioni**: Istruttore e Allievo restano, collegati a Persona con (1,1) dal lato figlia e (0,1) dal lato Persona | le figlie hanno associazioni proprie e diverse (Lavora, Tiene / Iscrizione, Svolge, Sostiene); sovrapposta → una persona può comparire in entrambe senza duplicare nome e cognome |
> | Esame → Teoria, Pratica (t,e) | **accorpamento delle figlie** in Esame, con **Tipo**, NumErrori (0,1), Esaminatore (0,1) | le figlie hanno un solo attributo e nessuna associazione |
>
> *Alternativa accettabile per Persona*: accorpare tutto in PERSONA con Tipo ∈ {Istruttore, Allievo, Entrambi}; ma le associazioni di istruttore e allievo partirebbero tutte da Persona, con minimo 0 e molti NULL.

> [!success]- Soluzione — 3. Schema relazionale
> - AUTOSCUOLA(<u>Codice</u>, Nome, Indirizzo)
> - TELEFONO(<u>Numero</u>, Autoscuola) — FK Autoscuola → AUTOSCUOLA
> - PERSONA(<u>CF</u>, Nome, Cognome)
> - ISTRUTTORE(<u>CF</u>, DataAssunzione, Autoscuola) — FK CF → PERSONA, Autoscuola → AUTOSCUOLA
> - ALLIEVO(<u>CF</u>, DataNascita, Autoscuola, DataIscrizione) — FK CF → PERSONA, Autoscuola → AUTOSCUOLA
> - VEICOLO(<u>Targa</u>, Modello, TipoPatente, Autoscuola) — FK Autoscuola → AUTOSCUOLA
> - GUIDA(<u>Veicolo</u>, <u>Data</u>, <u>Ora</u>, Allievo, Istruttore) — FK Veicolo → VEICOLO, Allievo → ALLIEVO, Istruttore → ISTRUTTORE
> - ESAME(<u>Allievo</u>, <u>Data</u>, Esito, Tipo, NumErrori\*, Esaminatore\*) — FK Allievo → ALLIEVO
>
> **Altri vincoli**
> - GUIDA: UNIQUE(Istruttore, Data, Ora) e UNIQUE(Allievo, Data, Ora); Allievo ≠ Istruttore.
> - ESAME: Tipo ∈ {'Teoria', 'Pratica'}; se Tipo = 'Teoria' allora NumErrori NOT NULL ed Esaminatore NULL, se 'Pratica' il contrario.
> - Ogni AUTOSCUOLA compare in almeno una riga di TELEFONO, ISTRUTTORE e VEICOLO (minimi 1).
> - Ogni PERSONA compare in almeno una tra ISTRUTTORE e ALLIEVO (generalizzazione totale).

## Normalizzazione (20 min)

> [!example] S1.N1 — Tutte le chiavi (circa 8 min)
> R(A, B, C, D, E, F) con F = { AB → C, C → D, D → B, E → F }.
> Trova **tutte** le chiavi di R. R è in BCNF?

^s1-n1

> [!success]- Soluzione
> - **Mai a destra**: A, E → stanno in ogni chiave. $\{A, E\}^+ = \{A, E, F\}$: non basta.
> - Aggiungo un attributo alla volta:
>   - $\{A, B, E\}^+$: E → F, AB → C, C → D → **tutti** ✓
>   - $\{A, C, E\}^+$: C → D, D → B, AB → C, E → F → **tutti** ✓
>   - $\{A, D, E\}^+$: D → B, AB → C, E → F → **tutti** ✓
>   - $\{A, E, F\}^+ = \{A, E, F\}$ ✗
> - Sono minimali (togliendo B, C o D resta AE, che non basta).
>
> **Chiavi: ABE, ACE, ADE.** Nota che B, C e D compaiono a destra ma stanno comunque in una chiave ([[#^r10|R10]]).
>
> **BCNF? No**: nessun lato sinistro (AB, C, D, E) è superchiave. Ad esempio E → F, con $E^+ = \{E, F\}$.

> [!example] S1.N2 — Prenotazioni del circolo tennis (circa 12 min)
> Un circolo registra le lezioni di tennis in un'unica tabella
> `R(Socio, NomeSocio, Campo, Superficie, Data, Ora, Maestro, TariffaMaestro)`.
> Ogni socio ha un nome. Ogni campo ha una sola superficie. Su un campo, in una certa data e ora, si svolge una sola lezione, con un socio e un maestro. Un maestro non può tenere due lezioni nella stessa data e ora. La tariffa dipende solo dal maestro.
> Trova le FD e le chiavi, verifica la BCNF e decomponi conservando le dipendenze.

^s1-n2

> [!success]- Soluzione
> **FD**
> - Socio → NomeSocio
> - Campo → Superficie
> - Campo, Data, Ora → Socio, Maestro
> - Maestro, Data, Ora → Campo
> - Maestro → TariffaMaestro
>
> **Chiavi**: {Campo, Data, Ora} e {Maestro, Data, Ora}. La seconda determina Campo, e quindi tutto.
>
> **Verifica**: violano Socio → NomeSocio, Campo → Superficie e Maestro → TariffaMaestro. Le due FD con Data, Ora hanno a sinistra una chiave → non violano.
>
> **Decomposizione**
> - SOCI(<u>Socio</u>, NomeSocio)
> - CAMPI(<u>Campo</u>, Superficie)
> - MAESTRI(<u>Maestro</u>, TariffaMaestro)
> - LEZIONI(<u>Campo</u>, <u>Data</u>, <u>Ora</u>, Socio, Maestro), con UNIQUE(Maestro, Data, Ora)
>
> Tutte le FD stanno in una relazione → **dipendenze conservate**. In LEZIONI entrambe le FD hanno a sinistra una chiave → BCNF.

---

# Simulazione 2 — 80 minuti

## Progettazione (60 min) — Compagnia aerea

> [!example] S2.P — Compagnia aerea
> Si vuole progettare la base di dati di una compagnia aerea.
>
> Degli aeroporti si conosce il codice IATA (univoco), il nome, la città e la nazione. Ogni volo ha un codice univoco, un aeroporto di partenza, un aeroporto di arrivo, l'orario di partenza e la durata prevista.
>
> Ogni volo viene effettuato in più date. Per ogni volo effettuato in una certa data interessa l'aereo utilizzato e il numero di posti venduti. Degli aerei si conosce la matricola, il modello, il numero di posti e la data di acquisto.
>
> Del personale si conosce la matricola, il nome, il cognome, l'indirizzo (via, numero civico, città) ed eventualmente il telefono. Parte del personale è composta da piloti, di cui si conosce il numero di brevetto (univoco) e le ore di volo, e parte da assistenti di volo, di cui si conoscono le lingue parlate (almeno una). Del restante personale (personale di terra) non interessano altre informazioni. Nessuno è sia pilota sia assistente.
>
> Ogni volo effettuato ha un comandante e un copilota, entrambi piloti, e da 2 a 6 assistenti di volo. Ogni pilota con meno di 500 ore di volo è affiancato da un pilota tutor; un tutor può seguire più piloti.
>
> 1. Si disegni lo **schema ER**: entità, associazioni, attributi e identificatori, cardinalità, generalizzazioni (totale/parziale, esclusiva/sovrapposta), vincoli non esprimibili. Ove necessario, indicare la propria interpretazione.
> 2. Si disegni lo schema ER **ristrutturato**, riportando solo le modifiche.
> 3. Si scriva lo **schema relazionale**: chiavi sottolineate, `*` per gli attributi che ammettono valori nulli, vincoli di integrità referenziale ed eventuali altri vincoli.

^s2-p

> [!success]- Soluzione — 1. Schema ER
> **Le frasi che decidono**
>
> | Frase | Scelta |
> |---|---|
> | "aeroporto di partenza, aeroporto di arrivo" | **due associazioni** distinte tra Volo e Aeroporto |
> | "effettuato in più date … aereo e posti venduti" | entità **EFFETTUAZIONE** (Data, PostiVenduti), identificata da ⟨Volo, Data⟩ |
> | "indirizzo (via, numero civico, città)" | attributo **composto** |
> | "eventualmente il telefono" | Telefono **(0,1)** |
> | "lingue parlate (almeno una)" | Lingua **multivalore (1,N)** |
> | "parte … piloti, parte … assistenti, del restante personale …; nessuno è entrambi" | Personale → Pilota, Assistente: **(p,e)** |
> | "comandante e copilota, entrambi piloti" | **due associazioni** tra Effettuazione e Pilota |
> | "da 2 a 6 assistenti" | Assistenza con cardinalità (2,N) dal lato Effettuazione + vincolo "massimo 6" |
> | "affiancato da un pilota tutor" | associazione **ricorsiva con ruoli** su Pilota |
>
> **Entità**
>
> | Entità | Attributi | Identificatore |
> |---|---|---|
> | AEROPORTO | IATA, Nome, Città, Nazione | IATA |
> | VOLO | Codice, OraPartenza, Durata | Codice |
> | EFFETTUAZIONE | Data, PostiVenduti | ⟨Volo, Data⟩ esterno |
> | AEREO | Matricola, Modello, NumPosti, DataAcquisto | Matricola |
> | PERSONALE | Matricola, Nome, Cognome, Indirizzo (Via, Civico, Città), Telefono (0,1) | Matricola |
> | PILOTA (figlia) | Brevetto, OreVolo | ereditato (Brevetto è un secondo identificatore) |
> | ASSISTENTE (figlia) | Lingua (1,N) | ereditato |
>
> **Associazioni**
>
> | Associazione | Cardinalità |
> |---|---|
> | Partenza: Volo – Aeroporto | Volo (1,1) · Aeroporto (0,N) |
> | Arrivo: Volo – Aeroporto | Volo (1,1) · Aeroporto (0,N) |
> | Di: Effettuazione – Volo (identificante) | Effettuazione (1,1) · Volo (0,N) |
> | Utilizzo: Effettuazione – Aereo | Effettuazione (1,1) · Aereo (0,N) |
> | Comandante: Effettuazione – Pilota | Effettuazione (1,1) · Pilota (0,N) |
> | Copilota: Effettuazione – Pilota | Effettuazione (1,1) · Pilota (0,N) |
> | Assistenza: Effettuazione – Assistente | Effettuazione (2,N) · Assistente (0,N) |
> | Tutor: Pilota (*tutor*) – Pilota (*affiancato*) | tutor (0,N) · affiancato (0,1) |
>
> **Vincoli non esprimibili in ER**
> - Aeroporto di partenza ≠ aeroporto di arrivo.
> - Comandante ≠ copilota.
> - Al massimo 6 assistenti per effettuazione.
> - PostiVenduti ≤ NumPosti dell'aereo utilizzato.
> - Un pilota ha un tutor **se e solo se** ha meno di 500 ore di volo; un pilota non è tutor di se stesso.

> [!success]- Soluzione — 2. Ristrutturazione
> | Cosa | Scelta | Perché |
> |---|---|---|
> | Ridondanze | nessuna | — |
> | Indirizzo (composto) | sostituito da **Via, Civico, Città** | i composti non esistono nel relazionale |
> | Lingua (1,N) | nuova entità **LINGUA**(Nome) con Assistente (1,N) — Parla — (0,N) Lingua | multivalore |
> | Personale → Pilota, Assistente (p,e) | **sostituzione con associazioni**: Pilota e Assistente collegati a Personale, (1,1) dal lato figlia e (0,1) dal lato Personale | le figlie hanno molte associazioni proprie |
>
> > [!warning] Qui non si può eliminare il genitore
> > La generalizzazione è **parziale**: il personale di terra non è né pilota né assistente. Togliendo PERSONALE andrebbe perso.
> > Accorpare le figlie nel genitore è possibile, ma Comandante, Copilota, Tutor e Assistenza partirebbero da Personale e servirebbero vincoli sul Tipo per ognuna.

> [!success]- Soluzione — 3. Schema relazionale
> - AEROPORTO(<u>IATA</u>, Nome, Città, Nazione)
> - VOLO(<u>Codice</u>, OraPartenza, Durata, AeroportoPartenza, AeroportoArrivo) — FK entrambi → AEROPORTO
> - AEREO(<u>Matricola</u>, Modello, NumPosti, DataAcquisto)
> - PERSONALE(<u>Matricola</u>, Nome, Cognome, Via, Civico, Città, Telefono\*)
> - PILOTA(<u>Matricola</u>, Brevetto, OreVolo, Tutor\*) — FK Matricola → PERSONALE, Tutor → PILOTA; Brevetto UNIQUE
> - ASSISTENTE(<u>Matricola</u>) — FK Matricola → PERSONALE
> - PARLA(<u>Assistente</u>, <u>Lingua</u>) — FK Assistente → ASSISTENTE
> - EFFETTUAZIONE(<u>Volo</u>, <u>Data</u>, PostiVenduti, Aereo, Comandante, Copilota) — FK Volo → VOLO, Aereo → AEREO, Comandante e Copilota → PILOTA
> - ASSISTENZA(<u>Volo</u>, <u>Data</u>, <u>Assistente</u>) — FK ⟨Volo, Data⟩ → EFFETTUAZIONE, Assistente → ASSISTENTE
>
> La relazione LINGUA con la sola colonna Nome si può omettere: PARLA basta.
>
> **Altri vincoli**
> - VOLO: AeroportoPartenza ≠ AeroportoArrivo. EFFETTUAZIONE: Comandante ≠ Copilota.
> - PILOTA: Tutor ≠ Matricola; Tutor NOT NULL se e solo se OreVolo < 500.
> - Una matricola non compare sia in PILOTA sia in ASSISTENTE (esclusiva).
> - Ogni ASSISTENTE compare almeno una volta in PARLA; ogni EFFETTUAZIONE ha da 2 a 6 righe in ASSISTENZA.
> - PostiVenduti ≤ NumPosti dell'aereo.
>
> **Errore tipico**: la FK di ASSISTENZA verso EFFETTUAZIONE è sulla **coppia** ⟨Volo, Data⟩, non sul solo Volo.

## Normalizzazione (20 min)

> [!example] S2.N1 — FD implicate, chiave e BCNF (circa 12 min)
> R(A, B, C, D, E, F, G) con F = { A → BC, CD → E, E → F, BF → G }.
> 1. AD → G è sicuramente soddisfatta? E C → G?
> 2. Trova la chiave di R.
> 3. R è in BCNF? Se no, decomponi conservando le dipendenze.

^s2-n1

> [!success]- Soluzione
> **1.** $\{A, D\}^+$: A → BC, CD → E, E → F, BF → G → **{A, B, C, D, E, F, G}** ⊇ G → **AD → G sì**. $\{C\}^+ = \{C\}$ → **C → G no**.
>
> **2.** A e D non compaiono mai a destra; $\{A, D\}^+$ = tutti → **chiave AD**, ed è l'unica.
>
> **3.** Tutte e quattro le FD violano: nessun lato sinistro contiene sia A sia D. Si parte dal fondo delle catene (G e F sono "a valle"):
> 1. BF → G: R1(<u>B, F</u>, G); resto (A, B, C, D, E, F)
> 2. E → F: R2(<u>E</u>, F); resto (A, B, C, D, E)
> 3. CD → E: R3(<u>C, D</u>, E); resto (A, B, C, D)
> 4. A → BC: R4(<u>A</u>, B, C); resto R5(<u>A, D</u>)
>
> **Risultato**: R1(<u>B, F</u>, G), R2(<u>E</u>, F), R3(<u>C, D</u>, E), R4(<u>A</u>, B, C), R5(<u>A, D</u>). Ogni FD sta in una relazione → **dipendenze conservate**.
>
> > [!warning] E se separi prima E → F?
> > Ottieni (E, F) e il resto (A, B, C, D, E, G): **F esce dal resto**, quindi B, F e G non stanno più insieme e **BF → G va persa**. Per questo BF → G va separata **prima**: F serve ancora a lei. Regola: prima di togliere un attributo, controlla che nessuna FD ancora da separare lo usi a sinistra.

> [!example] S2.N2 — Quiz (circa 4 min)
> R(A, B, C, D, E), F = { A → B, BC → D, D → E }.
> 1. Quale è una superchiave? a) AB · b) AC · c) BC · d) AD
> 2. Quale FD **non** è implicata? a) AC → E · b) AB → B · c) BC → E · d) A → E
>
> 3. R(A, B, C) contiene (1, x, 5) e (2, y, 6); valgono A → B e C → B. Quale tupla si può inserire?
> a) (1, y, 7) · b) (3, x, 6) · c) (3, y, 6) · d) (2, x, 8)

^s2-n2

> [!success]- Soluzione
> 1. **b.** A e C non compaiono mai a destra, quindi stanno in ogni superchiave (scarta a, c, d). $\{A, C\}^+$: A → B, BC → D, D → E → tutti ✓
> 2. **d.** $A^+ = \{A, B\}$, non contiene E. Le altre: $\{A, C\}^+$ = tutti; AB → B è banale; $\{B, C\}^+ = \{B, C, D, E\}$.
> 3. **c.** a) e d) violano A → B (stessa A, B diversa); b) viola C → B (C = 6 ha B = y). c) ha A nuova e C = 6 con B = y → legale.

> [!example] S2.N3 — Si può sempre conservare tutto? (circa 4 min)
> R(Studente, Corso, Docente). Ogni studente, per ogni corso che segue, ha un solo docente; ogni docente insegna un solo corso (un corso può avere più docenti).
> Trova le FD e le chiavi. R è in BCNF? Se no, si può decomporre in BCNF **conservando le dipendenze**?

^s2-n3

> [!success]- Soluzione
> **FD**: Studente, Corso → Docente · Docente → Corso.
> **Chiavi**: {Studente, Corso} e {Studente, Docente}.
> **BCNF? No**: Docente → Corso ha a sinistra Docente, che non è superchiave.
>
> Decomposizione: (<u>Docente</u>, Corso), (<u>Studente, Docente</u>). È in BCNF e senza perdita, ma **Studente, Corso → Docente non è conservata**: Studente e Corso non stanno più insieme in nessuna relazione.
> Nessun altro ordine aiuta: **non esiste** una decomposizione in BCNF che conservi tutte le dipendenze. R è già in **3NF** (Corso fa parte di una chiave), quindi si può lasciare così.
> È lo stesso caso dell'[[Guida_normalizzazione#^es-7-4|esercizio 7.4 della guida]].

---

# Griglia di correzione della progettazione

Usala dopo ogni simulazione. Ogni riga non soddisfatta è un punto da ripassare.

| # | Controllo | Se manca, ripassa |
|---|---|---|
| 1 | Ogni frase del testo è rappresentata (rileggi il testo riga per riga) | [[Guida_progettazione]] §1 |
| 2 | Ogni entità ha l'identificatore; quelli esterni hanno (1,1) | [[Esercizi_ufficiali#A2. Attributi e identificatori\|A2]] |
| 3 | Le coppie che si ripetono sono **reificate** | [[Esercizi_ufficiali#A1. Entità e associazioni\|A1]] |
| 4 | Ogni associazione ha **entrambe** le cardinalità | [[Esercizi_ufficiali#A3. Cardinalità\|A3]] |
| 5 | Ogni generalizzazione ha il tipo **scritto**: (t/p, e/s) | [[Guida_progettazione#3.2 Generalizzazioni — come scegliere\|Guida §3.2]] |
| 6 | Opzionali (0,1), multivalore (1,N) e composti sono segnati | [[Esercizi_ufficiali#A7. Traduzione nel modello relazionale\|A7]] |
| 7 | I vincoli non esprimibili sono elencati | [[Esercizi_ufficiali#A8. Esercizi completi in formato d'esame\|A8]] |
| 8 | Ristrutturazione: ridondanze, generalizzazioni, multivalore e composti, ognuno con il **perché** | [[Esercizi_ufficiali#A6. Ristrutturazione\|A6]] |
| 9 | Tabelle: chiavi sottolineate, `*` sui nulli, **tutte** le FK (anche quelle su chiavi composte) | [[Esercizi_ufficiali#A7. Traduzione nel modello relazionale\|A7]] |
| 10 | Altri vincoli: UNIQUE, CHECK sul Tipo, minimi 1 non garantiti dalle FK | [[Guida_progettazione]] |

> [!tip] La sera prima
> Non fare esercizi nuovi. Rileggi il [[Guida_normalizzazione#Memo — Sigle e simboli|memo delle sigle]], la checklist della [[Guida_progettazione]] e gli errori che hai segnato in queste simulazioni.
