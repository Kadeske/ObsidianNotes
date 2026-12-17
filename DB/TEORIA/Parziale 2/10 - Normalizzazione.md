# 10 - Normalizzazione

> Fonte: [[10 - Normalizzazione.pdf]]
> Slide tratte in parte da Atzeni, Ceri, Fraternali, Paraboschi, Torlone — *Basi di dati*, McGraw-Hill

**Argomenti**
1. Anomalie e forme normali
2. Dipendenze funzionali e loro regole
3. Chiusura di un insieme di attributi e (super)chiavi
4. Forma normale di Boyce-Codd (BCNF) e decomposizione

> Esercizi aggiuntivi e quiz in [[11 - Esercitazione normalizzazione|11]].

---

# Parte 1 — Anomalie e forme normali

## 1.1 Alcune "grandi" relazioni presentano anomalie

![[DB10-anomalie-intro.png|680]]

Una tabella `Esami(Matricola, Nome, CdL, Corso, CFU, Voto)` con le FD *Matricola → Nome, CdL* e *Corso → CFU* presenta:

| Problema | Esempio |
|---|---|
| **Ridondanza** | Nome, CdL e CFU sono ripetuti a ogni esame |
| **Aggiornamento** | Se Analisi passa a 9 CFU, vanno cambiate più righe |
| **Cancellazione** | Cancellando gli esami di Verdi si perdono anche il suo nome e il suo CdL |
| **Inserimento** | Un nuovo corso non si può inserire finché nessuno ne sostiene l'esame |

Decomponendo in `STUDENTI(Matricola, Nome, CdL)`, `CORSI(Corso, CFU)` ed `ESAMI(Matricola, Corso, Voto)` non ci sono più ripetizioni: nome, CdL e CFU sono scritti una sola volta. In queste lezioni si impara a **riconoscere e risolvere** questi problemi.

## 1.2 Forme normali

> [!definition] Forma normale
> Una **forma normale** è una proprietà di una base di dati relazionale che ne garantisce la **"qualità"**.

Quando una relazione **non è normalizzata**:
- presenta **ridondanze**;
- si presta a **comportamenti poco desiderabili durante gli aggiornamenti**.

Le forme normali sono utili anche per la **memorizzazione efficiente** su DBMS e per l'**ottimizzazione della risposta alle query**.

## 1.3 Una relazione con anomalie

Immaginiamo che questa sia **l'unica relazione** della base di dati:

| <u>Impiegato</u> | Stipendio | <u>Progetto</u> | Bilancio | Ruolo |
|---|---|---|---|---|
| Rossi | 20 | Marte | 2 | tecnico |
| Verdi | 35 | Giove | 15 | progettista |
| Verdi | 35 | Venere | 15 | progettista |
| Neri | 55 | Venere | 15 | direttore |
| Neri | 55 | Giove | 15 | consulente |
| Neri | 55 | Marte | 2 | consulente |
| Mori | 48 | Marte | 2 | direttore |
| Mori | 48 | Venere | 15 | progettista |
| Bianchi | 48 | Venere | 15 | progettista |
| Bianchi | 48 | Giove | 15 | direttore |

Non ci sono inconsistenze, però:

| Anomalia | Esempio |
|---|---|
| **Ridondanza** | Lo stipendio di Verdi, Neri, Mori, Bianchi e il bilancio dei progetti sono ripetuti in più ennuple |
| **Anomalia di aggiornamento** | Se lo stipendio di Neri passa a 60, vanno modificate **3 ennuple** |
| **Anomalia di cancellazione** | Se Rossi lascia Marte, la sua unica ennupla viene cancellata: si perde anche il suo **stipendio** (20) |
| **Anomalia di inserimento** | Gialli non ha ancora progetti: **non si può inserire**, perché Progetto fa parte della chiave e non può essere NULL |

> [!important] Perché questi fenomeni indesiderabili?
> Abbiamo usato **un'unica relazione** per rappresentare **informazioni eterogenee**:
> 1. gli impiegati con i loro stipendi;
> 2. i progetti con i loro bilanci;
> 3. le partecipazioni degli impiegati ai progetti, con i ruoli.

## 1.4 Quindi basta rifare la progettazione concettuale?

**Aiuta molto**: con uno schema ER ben fatto (Impiegato – Partecipazione – Progetto), la traduzione `IMPIEGATI(Nome, Stipendio, Comune, Provincia)`, `PROGETTI(Nome, Bilancio)`, `PARTECIPAZIONI(Impiegato, Progetto, Ruolo)` evita gran parte delle anomalie.

**Ma non basta**:
1. **Legami nascosti in un'entità**: la provincia dipende dal comune, ma lo schema ER non lo mostra ("Bologna, BO" ripetuto per ogni impiegato).
2. **Dati che non nascono da uno schema ER**: fogli di calcolo, basi di dati esistenti.
3. Serve **uno strumento di verifica** per controllare la qualità delle relazioni prodotte.

## 1.5 Normalizzazione

- La normalizzazione è una procedura svolta **dopo la progettazione logica**.
- Serve a **identificare** possibili anomalie e a **correggerle**, **decomponendo** le relazioni "scorrette" in più relazioni.

> [!definition] Normalizzazione
> Procedura che permette di trasformare schemi non normalizzati in schemi che soddisfano una forma normale.
> - Va usata come **tecnica di verifica** dei risultati della progettazione di una base di dati.
> - **Non** costituisce una metodologia di progettazione.

---

# Parte 2 — Dipendenze funzionali

## 2.1 Definizione

Per studiare sistematicamente questi aspetti serve un nuovo concetto, la **dipendenza funzionale**. Esempi:
- ogni impiegato ha **un solo stipendio** (anche se partecipa a più progetti);
- ogni progetto ha **un solo bilancio**;
- ogni impiegato **in ciascun progetto** ha **una sola funzione** (anche se può avere funzioni diverse in progetti diversi).

> [!definition] Dipendenza funzionale (FD)
> Data una relazione $R$ con attributi $X$ e due sottoinsiemi **non vuoti** $Y$ e $Z$ di $X$, esiste in $R$ una dipendenza funzionale da $Y$ a $Z$ se, **per ogni coppia di tuple** $t_1$ e $t_2$ di $R$ con gli **stessi valori su $Y$**, risulta che $t_1$ e $t_2$ hanno gli **stessi valori anche su $Z$**.

### Notazione

$$Y \to Z \qquad \text{"$Y$ determina $Z$", "$Z$ dipende funzionalmente da $Y$"}$$

Esempi: `Impiegato → Stipendio`, `Progetto → Bilancio`, `Impiegato, Progetto → Funzione`.

![[DB10-notazione.png|620]]

- ✅ `Impiegato, Progetto → Ruolo`: a ogni coppia (impiegato, progetto) corrisponde un solo ruolo.
- ❌ `Impiegato → Ruolo` **non vale**: $t_1$ e $t_2$ hanno lo stesso Impiegato (Neri) ma Ruolo diverso (direttore, consulente). Serve anche il Progetto.

**Esempio formale** — in $R(A, B, C)$ con $A \to B$ ($A$, $B$ e $C$ sono insiemi di attributi la cui unione dà tutti gli attributi di $R$):

| A | B | C |
|---|---|---|
| 1 | 2 | c1 |
| 1 | 2 | c2 |

Le due tuple hanno lo stesso $A$, quindi devono avere lo stesso $B$; $C$ può differire.

## 2.2 Come scoprire le dipendenze funzionali

> [!warning] Le FD vengono dalla realtà, non dai dati
> - Le FD si basano sulla **conoscenza del dominio** dei dati che si stanno modellando ("sul mondo reale").
> - FD **"casuali"**, trovate nei dati ma senza corrispondenza col mondo reale, **non vanno considerate**. (Nella tabella sopra Bianchi e Mori hanno lo stesso stipendio, ma `Stipendio → Impiegato` non è una FD.)

## 2.3 FD banali e non banali

- `Impiegato, Progetto → Progetto`
- `Impiegato, Progetto → Funzione`

Sono FD **"banali"**, sempre soddisfatte per definizione: la prima perché il lato destro è contenuto nel sinistro, la seconda perché `Impiegato, Progetto` è la chiave.

> [!definition] FD non banale
> $Y \to Z$ è **non banale** se **nessun attributo di $Z$ appartiene a $Y$** e se **$Y$ non è superchiave**.
> Se $Y$ è (super)chiave allora $Y \to Z$ vale per **qualunque** $Z$.

## 2.4 Proprietà e regole

**Transitività** — in $R(A, B, C, D)$, se $A \to B$ e $B \to C$ allora $A \to C$.

| A | B | C | D |
|---|---|---|---|
| 1 | 2 | 3 | d1 |
| 1 | 2 | 3 | d2 |

**FD e superchiave** — se $A$ determina **tutti gli altri** attributi di $R$ ($R(A, B, C)$, $A \to B, C$), non possono esistere due tuple diverse con lo stesso valore di $A$: altrimenti anche il resto sarebbe uguale e le tuple coinciderebbero. Quindi **$A$ è superchiave**.

| Regola | Enunciato | Vale? |
|---|---|---|
| **Splitting** (lato destro) | $A \to B_1, B_2, \dots, B_n \;\Rightarrow\; A \to B_1,\; A \to B_2,\; \dots,\; A \to B_n$ | ✅ |
| **Combinazione** | $A \to B_1,\; A \to B_2,\; \dots,\; A \to B_n \;\Rightarrow\; A \to B_1, B_2, \dots, B_n$ | ✅ |
| **Transitività** | $A \to B,\; B \to C \;\Rightarrow\; A \to C$ | ✅ |
| Splitting sul **lato sinistro** | $A_1, A_2, \dots, A_n \to B \;\Rightarrow\; A_1 \to B, \dots$ ? | ❌ |
| **Simmetria** | $A \to B \;\Rightarrow\; B \to A$ ? | ❌ |

> [!question]- Perché lo splitting a sinistra e la simmetria non valgono? (controesempi non presenti nelle slide)
> - **Lato sinistro**: `Impiegato, Progetto → Ruolo` vale, ma `Impiegato → Ruolo` no (Neri ha ruoli diversi in progetti diversi).
> - **Simmetria**: `Impiegato → Stipendio` vale, ma `Stipendio → Impiegato` no (Mori e Bianchi guadagnano entrambi 48).

^q-regole

## 2.5 Trovare le dipendenze

> [!example]- Esercizio — iscrizioni ai corsi di una palestra
> Una palestra organizza corsi settimanali (yoga, zumba, spinning…). Ogni corso è tenuto da un istruttore e si svolge sempre nella stessa sala, nello stesso giorno della settimana e alla stessa ora; un istruttore può tenere più corsi. In una sala, in un certo giorno e a una certa ora, si svolge un solo corso. I soci, di cui si conosce il telefono, possono iscriversi a più corsi.
>
> | Socio | Telefono | Corso | Istruttore | Sala | Giorno | Ora |
> |---|---|---|---|---|---|---|
> | Leonard | 333 1111 | Zumba | Penny | Sala Verde | Mer | 19 |
> | Leonard | 333 1111 | Yoga | Bernadette | Sala Blu | Lun | 18 |
> | Howard | 347 2222 | Yoga | Bernadette | Sala Blu | Lun | 18 |
> | Howard | 347 2222 | Spinning | Penny | Sala Blu | Gio | 20 |
> | Raj | 320 3333 | Zumba | Penny | Sala Verde | Mer | 19 |
>
> **Soluzione**
> - `Socio → Telefono`
> - `Corso → Istruttore, Sala, Giorno, Ora`
> - `Sala, Giorno, Ora → Corso`
>
> **Chiave**: `(Socio, Corso)` oppure `(Socio, Sala, Giorno, Ora)`.
> - `Istruttore → Corso` non vale: un istruttore tiene più corsi.
> - `Corso → Socio` non vale: a un corso sono iscritti più soci.

^es-palestra

> [!example]- Esercizio — righe d'ordine di un negozio online
> Un negozio online registra gli ordini dei suoi clienti. Ogni ordine viene effettuato da un cliente in una certa data ed è composto da più prodotti, ognuno acquistato in una certa quantità. Uno stesso cliente può fare più ordini, in date diverse. Di ogni cliente si conosce l'email. Ogni prodotto ha un prezzo di listino, uguale in tutti gli ordini.
>
> | Ordine | Data | Cliente | Email | Prodotto | Prezzo | Quantità |
> |---|---|---|---|---|---|---|
> | O-101 | 03/11 | Sheldon | sheldon@caltech.edu | Treno elettrico | 79 | 1 |
> | O-101 | 03/11 | Sheldon | sheldon@caltech.edu | Maglietta Flash | 25 | 2 |
> | O-102 | 05/11 | Penny | penny@cheesecake.com | Maglietta Flash | 25 | 1 |
> | O-103 | 07/11 | Sheldon | sheldon@caltech.edu | Fumetto raro | 120 | 1 |
> | O-103 | 07/11 | Sheldon | sheldon@caltech.edu | Maglietta Flash | 25 | 3 |
>
> **Soluzione**
> - `Ordine → Data, Cliente`
> - `Cliente → Email`
> - `Prodotto → Prezzo`
> - `Ordine, Prodotto → Quantità`
>
> **Chiave**: `(Ordine, Prodotto)`.
> - `Ordine → Email` non va scritta a parte: si ricava da `Ordine → Cliente` e `Cliente → Email` (transitività).
> - `Cliente → Data` non vale: lo stesso cliente fa ordini in date diverse.

^es-negozio

---

# Parte 3 — Chiusura di un insieme di attributi

## 3.1 Definizione

> [!definition] Chiusura $X^+_F$
> Dati uno schema di relazione $R(U)$, un insieme $F$ di FD definite su $U$ e un insieme di attributi $X \subseteq U$, la **chiusura di $X$ rispetto a $F$** è l'insieme degli attributi che **dipendono funzionalmente da $X$**:
> $$X^+_F = \{\, A \mid A \in U \text{ e } F \text{ implica } X \to A \,\}$$
> In altri termini: se $A \in X^+_F$ allora $X \to A$ è implicata da $F$.

## 3.2 Algoritmo di calcolo

1. Si parte dagli attributi di $X$: è l'insieme di partenza $X_p$, gli attributi che **sicuramente conosciamo** a partire da $X$.
2. Si scorrono le dipendenze di $F$. Si cerca una dipendenza il cui **lato sinistro è fatto solo di attributi che abbiamo già** e il cui **lato destro contiene almeno un attributo che non abbiamo ancora**.
3. Se la si trova, si **aggiungono** a $X_p$ gli attributi del lato destro. Ora conosciamo anche quelli, e questo può rendere utilizzabili altre dipendenze.
4. Si **ricomincia** il controllo con l'insieme aggiornato.
5. Ci si ferma quando **nessuna dipendenza aggiunge attributi nuovi**. A quel punto $X_p$ è la chiusura di $X$: tutti gli attributi che $X$ determina, direttamente o "a catena".

**Esempio** — F = { Ordine → Data, Cliente; Cliente → Email; Prodotto → Prezzo; Ordine, Prodotto → Quantità }. Calcoliamo {Ordine}⁺:

| Passo | Dipendenza applicata | Insieme |
|---|---|---|
| 0 | inizio | { Ordine } |
| 1 | Ordine → Data, Cliente | { Ordine, Data, Cliente } |
| 2 | Cliente → Email | { Ordine, Data, Cliente, Email } |
| — | nessun'altra FD applicabile: stop | **{Ordine}⁺ = { Ordine, Data, Cliente, Email }** |

Prodotto, Prezzo e Quantità restano fuori: Ordine da solo non li determina.

## 3.3 Esempio guidato — iscrizione a test di ammissione

`Iscrizione(CF, Nome, Indirizzo, VotoM, PuntPartenza, CodCorsoStudi, Univ, CS)`

Lo studente con codice fiscale `CF` (di cui si conosce `Nome`, `Indirizzo` e voto di maturità `VotoM`) si iscrive al test di ammissione del corso di studi `CS` dell'università `Univ` (identificato dal codice `CodCorsoStudi`); il suo punteggio di partenza `PuntPartenza` è calcolato in base al voto di maturità. Lo stesso studente si può iscrivere al test di più corsi di studio.

**FD non banali**
- `CF → Nome, Indirizzo, VotoM`
- `VotoM → PuntPartenza`
- `CodCorsoStudi → Univ, CS`

**Chiusura di X = { CF, CodCorsoStudi }**

| Passo | FD usata | $X^+_F$ |
|---|---|---|
| 0 | — | { CF, CodCorsoStudi } |
| 1 | CF → Nome, Indirizzo, VotoM | { CF, CodCorsoStudi, Nome, Indirizzo, VotoM } |
| 2 | CodCorsoStudi → Univ, CS | { CF, CodCorsoStudi, Nome, Indirizzo, VotoM, Univ, CS } |
| 3 | VotoM → PuntPartenza (usabile perché VotoM ∈ $X^+_F$) | { CF, CodCorsoStudi, Nome, Indirizzo, VotoM, Univ, CS, PuntPartenza } |

$X^+_F$ contiene **tutti gli attributi** di Iscrizione, quindi $X \to$ (tutti gli attributi): **{ CF, CodCorsoStudi } è (super)chiave** di Iscrizione.

^ex-iscrizione-chiusura

## 3.4 Chiusura e (super)chiave

> [!important] Test di superchiave
> Un insieme di attributi $K$ è **(super)chiave** per $R(U)$ con FD $F$ se e solo se
> $$K^+_F = U$$
> Per dire che è una **chiave** (minimale) bisogna anche verificare che nessun sottoinsieme proprio di $K$ sia superchiave.

> [!example]- Esercizio — l'attributo A è chiave?
> $R(A, B, C, D, E, F, G, H, I)$ con FD: $A \to C, D$ · $C \to I$ · $D \to F$ · $E \to H$ · $F \to E, B$
>
> - **A è chiave di R?** No: $A^+ = \{A, B, C, D, E, F, H, I\}$, **manca G**.
> - **Che altra FD renderebbe A chiave?** Ad esempio $B \to G$.
> - **Qual è una (super)chiave di R?** $\langle A, G \rangle$.
> - **$\langle A, G \rangle$ è minimale?** Sì: $G^+ = \{G\}$, quindi G non è chiave (e A già sappiamo che non lo è).

^es-chiave-a

---

# Parte 4 — Forma normale di Boyce-Codd

## 4.1 Le anomalie sono legate ad alcune FD

Nella relazione Impiegato–Progetto valgono tre FD:

| FD | Corrisponde a una chiave? | Effetto |
|---|---|---|
| ① `Impiegato → Stipendio` | No: la coppia (Impiegato, Stipendio) si ripete in più righe | **Anomalie** |
| ② `Progetto → Bilancio` | No: la coppia (Progetto, Bilancio) si ripete in più righe | **Anomalie** |
| ③ `Impiegato, Progetto → Ruolo` | Sì: (Impiegato, Progetto) è la chiave, ogni coppia compare una sola volta | Nessuna anomalia |

## 4.2 Le forme normali

| Forma normale | Requisito |
|---|---|
| **1NF** | Relazioni **"piatte"**: solo attributi atomici |
| **2NF** | Tutti gli attributi dipendono dalla **chiave primaria** (non da una sua parte) |
| **3NF** | Forma **debole** di BCNF |
| **BCNF** | Boyce-Codd (vedi sotto) |
| **4NF, 5NF** | Riguardano attributi che possono assumere **più valori** in corrispondenza dello stesso valore di un altro attributo (es. una pizzeria ha più pizze e consegna in più zone: in un'unica tabella ogni pizza va ripetuta per ogni zona) |

## 4.3 Definizione di BCNF

> [!definition] Forma normale di Boyce-Codd (BCNF)
> Una relazione $R$ è in **BCNF** se, **per ogni dipendenza funzionale (non banale) $X \to Y$** definita su di essa, **$X$ è (super)chiave** di $R$.

La forma normale richiede che i concetti in una relazione siano **omogenei**: solo proprietà direttamente associate alla chiave.

**Violazioni nell'esempio**: la chiave è (Impiegato, Progetto), ma le due FD `Impiegato → Stipendio` e `Progetto → Bilancio` dipendono solo da **una parte** della chiave → **violano la BCNF**.

## 4.4 Decomposizione

Se una relazione non soddisfa la BCNF la si **rimpiazza** con altre relazioni che la soddisfano, **decomponendo sulla base delle FD** per separare i concetti.

> [!definition] Decomposizione
> $R(A)$ con $A = A_1, \dots, A_n$ si decompone in $R_1(B)$ e $R_2(C)$ con:
> - $B \cup C = A$: si **conservano tutti gli attributi** di $R$;
> - $R_1 \bowtie R_2 = R$: facendo il **join naturale** si ri-ottiene **esattamente** $R$ (nessuna tupla persa o aggiunta).

![[DB10-decomposizione.png|680]]

Con $R(\text{Utente, Paese, Film, Voto})$ e FD `Utente → Paese`, `Utente, Film → Voto`: $R_1(\text{Utente, Paese})$ e $R_2(\text{Utente, Film, Voto})$. Utente è in entrambe e determina Paese, quindi il join ricostruisce $R$.

> [!tip] Collegamento con l'algebra relazionale
> Il join naturale è quello di [[03 - Algebra relazionale|03]]. La condizione che rende la decomposizione corretta è che **gli attributi comuni siano chiave** di almeno una delle due relazioni.

## 4.5 Procedura intuitiva di normalizzazione in BCNF

> [!warning] Validità
> Non è valida in generale, ma solo nei **"casi semplici"**: in alcuni casi la BCNF non è raggiungibile (e si usa la 3NF).

**Idea**: per ogni dipendenza $X \to Y$ che viola la BCNF, si definisce una relazione su $XY$ e si elimina $Y$ dalla relazione originaria.

- **Input**: relazione $R$ e le sue FD.
- **Output**: decomposizione di $R$ in BCNF.
- **Ripetere** finché tutte le relazioni sono in BCNF:
  1. scegliere una relazione $R'$ che viola la BCNF;
  2. decomporla in $R_1(A, B)$ e $R_2(A, C)$ in modo che gli attributi comuni ($A$) siano **chiave di $R_1$ o di $R_2$** (o di entrambe);
  3. ricalcolare le FD.

**Applicazione all'esempio Impiegato–Progetto**

![[DB10-procedura-bcnf.png|680]]

| Passo | FD | Viola BCNF? | Nuova relazione su XY | Elimino Y da R |
|---|---|---|---|---|
| 1 | Impiegato → Stipendio | Sì (Impiegato non è chiave) | R1(<u>Impiegato</u>, Stipendio) | Stipendio |
| 2 | Progetto → Bilancio | Sì (Progetto non è chiave) | R2(<u>Progetto</u>, Bilancio) | Bilancio |
| 3 | Impiegato, Progetto → Ruolo | No (X è chiave) | R3 = ciò che resta | — |

**Risultato**: R1(<u>Impiegato</u>, Stipendio) · R2(<u>Progetto</u>, Bilancio) · R3(<u>Impiegato</u>, <u>Progetto</u>, Ruolo)

**IMPIEGATI**

| <u>Impiegato</u> | Stipendio |
|---|---|
| Rossi | 20 |
| Verdi | 35 |
| Neri | 55 |
| Mori | 48 |
| Bianchi | 48 |

**PROGETTI**

| <u>Progetto</u> | Bilancio |
|---|---|
| Marte | 2 |
| Giove | 15 |
| Venere | 15 |

**RUOLI** — le stesse 10 coppie (Impiegato, Progetto) della relazione originale, con il ruolo:

| <u>Impiegato</u> | <u>Progetto</u> | Ruolo |
|---|---|---|
| Rossi | Marte | tecnico |
| Verdi | Giove | progettista |
| Verdi | Venere | progettista |
| Neri | Venere | direttore |
| Neri | Giove | consulente |
| Neri | Marte | consulente |
| Mori | Marte | direttore |
| Mori | Venere | progettista |
| Bianchi | Venere | progettista |
| Bianchi | Giove | direttore |

- IMPIEGATI è in BCNF (Impiegato → Stipendio, Impiegato è chiave); PROGETTI anche (Progetto è chiave); RUOLI non ha FD non banali.
- Le **righe ripetute spariscono**: ogni stipendio e ogni bilancio è scritto una sola volta.
- **Ricomposizione**: RUOLI ⋈ IMPIEGATI ⋈ PROGETTI (il join collega le righe con lo stesso Impiegato e lo stesso Progetto) = la relazione di partenza, con le **stesse 10 tuple**.

> [!example]- Esercizio guidato — Iscrizione in BCNF
> `Iscrizione(CF, Nome, Indirizzo, VotoM, PuntPartenza, CodCorsoStudi, Univ, CS)` con
> `VotoM → PuntPartenza` · `CF → Nome, Indirizzo, VotoM` · `CodCorsoStudi → Univ, CS`
>
> **Passo 1** — `VotoM → PuntPartenza` viola la BCNF:
> - Punteggio(<u>VotoM</u>, PuntPartenza)
> - Iscrizione(CF, Nome, Indirizzo, VotoM, CodCorsoStudi, Univ, CS)
>
> **Passo 2** — `CF → Nome, Indirizzo, VotoM` viola la BCNF:
> - Iscritto(<u>CF</u>, Nome, Indirizzo, VotoM)
> - Punteggio(<u>VotoM</u>, PuntPartenza)
> - Iscrizione(CF, CodCorsoStudi, Univ, CS)
>
> **Passo 3** — `CodCorsoStudi → Univ, CS` viola la BCNF:
> - Corsi(<u>CodCorsoStudi</u>, Univ, CS)
> - Iscritto(<u>CF</u>, Nome, Indirizzo, VotoM)
> - Punteggio(<u>VotoM</u>, PuntPartenza)
> - Iscrizione(<u>CF</u>, <u>CodCorsoStudi</u>)
>
> Ora in ogni relazione il lato sinistro di ogni FD è chiave.

^es-iscrizione-bcnf

---

# Tabella riassuntiva per gli esercizi

### Procedure

| Domanda | Procedura |
|---|---|
| $X \to Y$ è implicata da $F$? | Calcola $X^+$; **sì** se $Y \subseteq X^+$ |
| $K$ è superchiave? | Calcola $K^+$; **sì** se $K^+$ = tutti gli attributi |
| $K$ è chiave? | $K$ superchiave **e** nessun sottoinsieme proprio di $K$ è superchiave (basta controllare i sottoinsiemi ottenuti togliendo un attributo) |
| $R$ è in BCNF? | Per ogni FD non banale $X \to Y$: $X$ è superchiave? Basta un **no** per violare la BCNF |
| Come decomporre in BCNF | Per ogni FD violante $X \to Y$: nuova relazione $XY$ (chiave $X$), togli $Y$ da $R$; ripeti |

### Regole sulle FD

| Vale | Non vale |
|---|---|
| Splitting a **destra**, combinazione, transitività | Splitting a **sinistra**, simmetria |
| Se $X$ è superchiave, $X \to Z$ per ogni $Z$ | FD "casuali" trovate nei dati |

### Trucchi per la chiusura (sintesi aggiunta, non presente nelle slide)
- Un attributo che **non compare mai a destra** di una FD deve stare **in ogni chiave**.
- Un attributo che compare **solo a destra** non sta in nessuna chiave.
- Un sovrainsieme di una chiave è superchiave ma **non** chiave.

---

# Esercizi della lezione

| # | Esercizio | Dove |
|---|---|---|
| 1 | Perché splitting a sinistra e simmetria non valgono | [[#^q-regole]] |
| 2 | Trova le dipendenze: palestra | [[#^es-palestra]] |
| 3 | Trova le dipendenze: negozio online | [[#^es-negozio]] |
| 4 | Chiusura di { CF, CodCorsoStudi } | [[#^ex-iscrizione-chiusura]] |
| 5 | L'attributo A è chiave? | [[#^es-chiave-a]] |
| 6 | Iscrizione in BCNF | [[#^es-iscrizione-bcnf]] |
| 7 | Esami in BCNF | [[#^es-esami]] |
| 8 | CorsiStud: FD e decomposizione in BCNF | [[#^es-corsistud]] |
| 9 | Chiusure e superchiave con FD = {C → AB, BC → DE, D → B, F → C} | [[#^es-chiusure-1]] |
| 10 | E → D? EF → AG? | [[#^es-chiusure-2]] |

> [!example]- 7. Esami in BCNF
> `Esami(CodEsame, Nome, CodProf, NomeProf, NumStudenti, Dip)` con
> `CodEsame → Nome, NumStudenti` · `CodProf → Dip, NomeProf`.
> Portare Esami in BCNF, con una suddivisione **senza perdite** e che **mantenga le FD**.
>
> **Soluzione** — una relazione per ciascuna FD:
> - Corso(<u>CodEsame</u>, Nome, NumStudenti)
> - Prof(<u>CodProf</u>, Dip, NomeProf)
> - Esami(<u>CodEsame</u>, <u>CodProf</u>)
>
> Lo schema è in BCNF perché la parte sinistra di ogni FD è chiave.

^es-esami

> [!example]- 8. CorsiStud
> `CorsiStud(CodCorso, NomeCorso, NomeProf, CodProf, Dip, MatricolaStud, NomeStud, NumeroOreCorso, NumeroCreditiCorso)` contiene i corsi seguiti dagli studenti. Si supponga che ciascun corso sia tenuto da un solo docente, che ciascun professore afferisca a un solo dipartimento e possa tenere più corsi.
>
> **FD**
> - `CodCorso → NomeCorso, NumeroOreCorso, NumCreditiCorso, CodProf`
> - `CodProf → NomeProf, Dip`
> - `MatricolaStud → NomeStud`
>
> **Decomposizione in BCNF**
> - Corsi(<u>CodCorso</u>, NomeCorso, NumeroOreCorso, NumCreditiCorso, CodProf)
> - Prof(<u>CodProf</u>, NomeProf, Dip)
> - Stud(<u>MatricolaStud</u>, NomeStud)
> - Frequenze(<u>CodCorso</u>, <u>MatricolaStud</u>)

^es-corsistud

> [!example]- 9. Chiusure e superchiave
> $R(A, B, C, D, E, F, G)$, FD = { C → AB, BC → DE, D → B, F → C }
>
> - $\{A, B\}^+ = \{A, B\}$ (nessuna FD ha il lato sinistro contenuto in AB).
> - $\{C\}^+$: C → AB dà {A, B, C}; BC → DE dà **{A, B, C, D, E}**.
> - **⟨F, G⟩ è superchiave?** $\{F, G\}^+$: F → C, poi C → AB, BC → DE → $\{A, B, C, D, E, F, G\}$ = tutti gli attributi di R → **sì**.

^es-chiusure-1

> [!example]- 10. Esistono queste dipendenze?
> $R(A, B, C, D, E, F, G, H)$, FD = { AB → C, CD → FG, F → E, E → AH, H → D }
>
> - **E → D?** $\{E\}^+$: E → AH dà {A, E, H}; H → D dà **{A, D, E, H}**, che comprende D → **sì, E → D**.
> - **EF → AG?** $\{E, F\}^+ = \{A, D, E, F, H\}$: comprende A ma **non G** → EF **non** determina AG.

^es-chiusure-2
