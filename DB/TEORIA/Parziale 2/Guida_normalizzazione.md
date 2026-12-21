# Normalizzazione — guida ed esercizi

> Come risolvere gli esercizi su **dipendenze funzionali, chiusure, chiavi e BCNF**.
> Ogni tipo di esercizio ha **spiegazione → esempio svolto → esercizi**. Le soluzioni sono nei riquadri richiudibili: prova prima da solo. Tutte le chiusure sono state ricontrollate.
> Altri esercizi già svolti: [[10 - Normalizzazione#Esercizi della lezione|lezione 10]] · [[11 - Esercitazione normalizzazione#Esercizi della lezione|esercitazione 11]] · [[Esami_passati_DB#Esercizio 3 (3 punti)|esame 21/01/2021]] · [[Esami_passati_DB#Esame totale del 22 giugno 2023|esame 22/06/2023]]
> Riferimenti: [[10 - Normalizzazione|lezione 10]] · [[11 - Esercitazione normalizzazione|esercitazione 11]]

---

## Memo — Sigle e simboli

> [!note] Le due sigle da non confondere
> - **FD** = *Functional Dependency*, **dipendenza funzionale**. È un **legame tra attributi**: X → Y vuol dire che due righe con lo stesso X hanno per forza lo stesso Y. *Matricola → Nome* vale; *Nome → Matricola* no (due studenti possono chiamarsi Anna).
> - **BCNF** = *Boyce-Codd Normal Form*, **forma normale di Boyce-Codd**. È una **regola sulla tabella**: in ogni FD non banale il lato sinistro deve essere una superchiave.
>
> Le **FD** sono i dati dell'esercizio, la **BCNF** è il controllo che ci fai sopra.

| Sigla / simbolo | Si legge | Significato |
|---|---|---|
| **FD** | dipendenza funzionale | X → Y: X determina Y |
| **BCNF** | forma normale di Boyce-Codd | Ogni lato sinistro è superchiave: è l'obiettivo degli esercizi |
| **3NF** | terza forma normale | Versione più permissiva della BCNF: si usa quando la BCNF farebbe perdere delle FD |
| **FK** | *Foreign Key*, chiave esterna | Attributo che rimanda alla chiave di un'altra tabella |
| **ER** | entità-relazione | Lo schema della progettazione, non della normalizzazione |
| **R(A, B, C)** | relazione R | La tabella R con attributi A, B, C |
| **F** | insieme F | L'elenco di tutte le FD date dall'esercizio |
| **X → Y** | X determina Y | X = lato sinistro, Y = lato destro |
| **AB → C** | A e B **insieme** determinano C | AB sono due attributi, non uno |
| $X^+$ | chiusura di X | Tutti gli attributi che si ricavano da X |
| <u>A</u> | A sottolineato | A fa parte della chiave |

> [!warning] Attenzione a CF
> Negli esercizi con le lettere (R(A, B, C, …)) **CF** sono i due attributi **C** e **F**. Negli esercizi con un testo è **un solo** attributo, il **codice fiscale**. Allo stesso modo **F** può essere un attributo oppure l'insieme delle FD: lo capisci dal contesto ($F = \{…\}$ è l'insieme).

---

## Ripasso — Cos'è la normalizzazione e cosa serve sapere

**Normalizzare** vuol dire prendere una relazione "troppo grande", che mescola più concetti, e **dividerla in relazioni più piccole** in cui ogni informazione è scritta una volta sola, senza perdere dati.

### Il problema, con un esempio

ESAMI(<u>Matricola</u>, <u>Corso</u>, Nome, CFU, Voto)

| Matricola | Corso | Nome | CFU | Voto |
|---|---|---|---|---|
| 101 | Basi di dati | Anna | 9 | 28 |
| 101 | Reti | Anna | 6 | 30 |
| 102 | Basi di dati | Luca | 9 | 25 |

Il nome di Anna e i CFU di Basi di dati sono ripetuti (**ridondanza**). Ne derivano tre **anomalie**:

| Anomalia | Cosa succede qui |
|---|---|
| **Aggiornamento** | Se cambiano i CFU di Basi di dati, vanno modificate più righe; se ne dimentico una, i dati si contraddicono |
| **Cancellazione** | Se cancello l'esame di Luca, perdo anche il suo nome |
| **Inserimento** | Non posso registrare un corso nuovo finché nessuno ne sostiene l'esame |

**La causa**: Nome dipende solo da Matricola e CFU solo da Corso, cioè da **una parte** della chiave.
**La soluzione**: una relazione per ogni concetto.

- STUDENTI(<u>Matricola</u>, Nome)
- CORSI(<u>Corso</u>, CFU)
- ESAMI(<u>Matricola</u>, <u>Corso</u>, Voto)

### I concetti da sapere

| Concetto | In parole semplici | Nell'esempio |
|---|---|---|
| **Dipendenza funzionale (FD)** X → Y | Due righe con lo stesso X hanno per forza lo stesso Y | Matricola → Nome · Corso → CFU · Matricola, Corso → Voto |
| **FD banale** | Y è già contenuto in X: vale sempre, si ignora | Matricola, Corso → Corso |
| **Chiusura** $X^+$ | Tutti gli attributi che si ricavano partendo da X | {Matricola}⁺ = {Matricola, Nome} |
| **Superchiave** | Un insieme la cui chiusura contiene **tutti** gli attributi | {Matricola, Corso, Nome} |
| **Chiave** | Una superchiave **minimale**: non si può togliere niente | {Matricola, Corso} |
| **BCNF** | In ogni FD non banale il lato **sinistro è una superchiave** | ESAMI iniziale: no (Matricola → Nome) · le tre relazioni finali: sì |
| **Decomposizione senza perdita** | Con il join si riottiene esattamente la relazione di partenza | Matricola e Corso restano in ESAMI e fanno da collegamento |
| **Conservazione delle dipendenze** | Ogni FD si può ancora controllare dentro una sola relazione | Ognuna delle tre FD sta in una relazione |

### Come si collegano negli esercizi

1. Trovi le **FD** (date, oppure da ricavare dal testo) → [[#5. Tipo D — Trovare le FD da un testo o da una tabella|§5]]
2. Con la **chiusura** trovi le **chiavi** → [[#1. Calcolare la chiusura $X +$|§1]], [[#3. Tipo B — "$K$ è chiave?"|§3]], [[#4. Tipo C — Trovare tutte le chiavi|§4]]
3. Controlli se ogni lato sinistro è superchiave (**BCNF**) → [[#6. Tipo E — Verificare la BCNF|§6]]
4. Se una FD viola la BCNF, **decomponi** → [[#7. Tipo E — Decomporre in BCNF|§7]]

> [!summary] Il minimo indispensabile
> Saper **calcolare una chiusura**, riconoscere una **chiave**, dire **quale FD viola la BCNF** e **separarla** in una nuova relazione. Per la teoria completa: [[10 - Normalizzazione|lezione 10]].

---

## 0. I tipi di esercizio

| Tipo | Domanda tipica | Strumento | Sezione | Esempi a lezione |
|---|---|---|---|---|
| **A** | "Quali di queste FD sono sicuramente soddisfatte? Dimostrarlo" | Chiusura | [[#2. Tipo A — "$X \to Y$ è sicuramente soddisfatta?"\|§2]] | [[11 - Esercitazione normalizzazione#^es-implicate-1\|11 — es. 1]], [[11 - Esercitazione normalizzazione#^es-implicate-2\|es. 2]] |
| **B** | "Quali di questi insiemi sono chiavi di R? Dimostrarlo" | Chiusura + minimalità | [[#3. Tipo B — "$K$ è chiave?"\|§3]] | [[11 - Esercitazione normalizzazione#^es-chiavi-1\|11 — es. 3]], [[Esami_passati_DB#Esercizio 3 (3 punti)\|esame 21/01/2021]] |
| **C** | "Trova tutte le chiavi di R" | Classificazione degli attributi + chiusura | [[#4. Tipo C — Trovare tutte le chiavi\|§4]] | — |
| **D** | "Quali sono le FD di R?" (da un testo e/o una tabella) | Lettura del testo | [[#5. Tipo D — Trovare le FD da un testo o da una tabella\|§5]] | [[11 - Esercitazione normalizzazione#^es-biblioteca\|11 — prestiti]], [[10 - Normalizzazione#^es-palestra\|10 — palestra]] |
| **E** | "R è in BCNF? Se sì dimostrarlo, altrimenti decomporre" | Verifica FD per FD + decomposizione | [[#6. Tipo E — Verificare la BCNF\|§6]] · [[#7. Tipo E — Decomporre in BCNF\|§7]] | [[11 - Esercitazione normalizzazione#^es-bcnf-1\|11 — es. 5–8]], [[Esami_passati_DB#Esame totale del 22 giugno 2023\|esame 22/06/2023]] |
| **F** | Quiz: superchiave, FD implicata, tupla inseribile | Chiusura / confronto tuple | [[#8. Tipo F — Quiz\|§8]] | [[11 - Esercitazione normalizzazione#^quiz-1\|11 — quiz 1–6]] |

> [!important] Tutto ruota intorno alla chiusura
> Quasi ogni domanda si risolve calcolando una **chiusura** $X^+$ e confrontandola con qualcosa. Saperla calcolare velocemente e senza errori è il punto chiave.

---

## 1. Calcolare la chiusura $X^+$

### L'idea

La chiusura risponde a una domanda: **"se conosco X, quali altri attributi riesco a ricavare?"**

Ogni FD è una regola del tipo *"se hai tutto quello che sta a sinistra, ottieni quello che sta a destra"*. Tu parti con X in mano e usi le regole per raccogliere attributi, finché nessuna regola ti dà più niente.

**Esempio con i nomi.** Regole:
- Matricola → Nome, CodCittà
- CodCittà → NomeCittà
- Matricola, Corso → Voto

Parto conoscendo solo la **Matricola**:
1. Ho Matricola → ottengo **Nome** e **CodCittà**.
2. Ora ho anche CodCittà → ottengo **NomeCittà**.
3. Per Voto servono Matricola **e** Corso: Corso non ce l'ho → **non posso usarla**.

Quindi {Matricola}⁺ = {Matricola, Nome, CodCittà, NomeCittà}. Voto resta fuori.

### I passaggi

1. **Scrivi l'insieme di partenza**: all'inizio contiene solo gli attributi di X.
2. **Prendi la prima FD** e guarda **solo il lato sinistro**: ho **tutti** questi attributi nel mio insieme?
   - **Sì** → aggiungi all'insieme il lato destro.
   - **No**, ne manca anche solo uno → salta la FD, **per ora**.
3. **Passa alla FD successiva** e ripeti, fino in fondo alla lista. Hai finito un **giro**.
4. **L'insieme è cresciuto in questo giro?**
   - **Sì** → rifai un giro: le FD saltate prima ora potrebbero funzionare.
   - **No** → hai finito: l'insieme che hai è $X^+$.

> [!tip] Fermati prima se hai già tutto
> Se l'insieme contiene **tutti** gli attributi della relazione, non può più crescere: puoi smettere subito.

### Esempio guidato

R(A, B, C, D, E) con queste FD:

1. A → B
2. CD → E
3. B → C
4. E → A

**Calcolo di {A, D}⁺.** Parto da {A, D}.

| Giro | FD | Ho tutto il lato sinistro? | Insieme dopo |
|---|---|---|---|
| **1** | A → B | ✅ ho A | {A, **B**, D} |
| | CD → E | ❌ ho D, manca C | {A, B, D} |
| | B → C | ✅ ho B (appena aggiunto) | {A, B, **C**, D} |
| | E → A | ❌ manca E | {A, B, C, D} |
| **2** | A → B | già usata | {A, B, C, D} |
| | CD → E | ✅ **ora ho anche C** | {A, B, C, D, **E**} |

Ho tutti gli attributi → mi fermo. **{A, D}⁺ = {A, B, C, D, E}**.

Nota la FD CD → E: nel primo giro non si poteva usare, nel secondo sì. Per questo **un giro solo può non bastare**.

**Calcolo di {A}⁺**, con le stesse FD. Parto da {A}.

| Giro | FD | Ho tutto il lato sinistro? | Insieme dopo |
|---|---|---|---|
| **1** | A → B | ✅ ho A | {A, **B**} |
| | CD → E | ❌ mancano C e D | {A, B} |
| | B → C | ✅ ho B | {A, B, **C**} |
| | E → A | ❌ manca E | {A, B, C} |
| **2** | CD → E | ❌ ho C, manca D | {A, B, C} |
| | E → A | ❌ manca E | {A, B, C} |

Nel giro 2 non si è aggiunto niente → mi fermo. **{A}⁺ = {A, B, C}**.

### Come si legge il risultato

| Risultato | Cosa ti dice |
|---|---|
| {A, D}⁺ contiene **tutti** gli attributi | {A, D} è una **superchiave** |
| {A}⁺ = {A, B, C} | A determina B e C, quindi A → BC vale; A da solo **non** è superchiave |
| E **non** è in {A}⁺ | A → E **non** è garantita |

### Come scriverla nel compito

Non servono le FD saltate: basta scrivere, in ordine, quelle **usate** e il risultato.

> {A, D}⁺: A → B, B → C, CD → E → **{A, B, C, D, E}**

> [!question]- Prova tu: con le stesse FD calcola {B, D}⁺ e {C, E}⁺
> **{B, D}⁺** — parto da {B, D}
> - Giro 1: A → B ❌ (manca A) · CD → E ❌ (manca C) · B → C ✅ → {B, C, D} · E → A ❌ (manca E)
> - Giro 2: CD → E ✅ → {B, C, D, E} · E → A ✅ → **{A, B, C, D, E}**: ho tutto, mi fermo.
>
> **{C, E}⁺** — parto da {C, E}
> - Giro 1: A → B ❌ · CD → E ❌ (manca D) · B → C ❌ · E → A ✅ → {A, C, E}
> - Giro 2: A → B ✅ → {A, B, C, E} · CD → E ❌ (manca D) · B → C non aggiunge niente
> - Giro 3: niente di nuovo → **{A, B, C, E}**. D non si ottiene mai, perché non sta a destra di nessuna FD.
>
> Altri esercizi: le sezioni [[#Esercizi — FD implicate|2]] e [[#Esercizi — Chiusure, FD implicate e chiavi|3]] partono tutte da una chiusura.

> [!warning] Errori tipici
> - **Usare una FD con il lato sinistro incompleto.** Per CD → E servono C **e** D: con solo D non si può.
> - **Usare una FD al contrario.** A → B dà B se hai A, ma se hai B **non** ottieni A.
> - **Fermarsi al primo giro**, senza ricontrollare le FD saltate.
> - **Dimenticare gli attributi di partenza**: X sta sempre dentro $X^+$.

---

## 2. Tipo A — "$X \to Y$ è sicuramente soddisfatta?"

### Cosa ti chiedono
Se due righe hanno lo stesso X, hanno per forza anche lo stesso Y? In pratica: **partendo da X, con le FD date, riesci a ricavare Y?**

### I passaggi
1. Prendi il **lato sinistro** X della FD da verificare: è il tuo punto di partenza.
2. Calcola $X^+$ (sezione 1).
3. Controlla se contiene **tutto** il lato destro Y:
   - sì → la FD è **soddisfatta**;
   - no → **non** è soddisfatta: indica quale attributo di Y manca.

> [!tip] Puoi fermarti prima
> Non serve la chiusura completa: appena tutti gli attributi di Y sono entrati nell'insieme, la risposta è "sì".

### Esempio svolto
Stesse FD della sezione 1: R(A, B, C, D, E) con A → B, CD → E, B → C, E → A.
Quali di queste FD sono sicuramente soddisfatte? **A → C**, **AD → E**, **C → B**.

| FD da verificare | Parto da | Chiusura | Contiene il lato destro? | Risposta |
|---|---|---|---|---|
| A → C | {A} | A → B, B → C → {A, B, C} | C ✅ | **sì** |
| AD → E | {A, D} | A → B, B → C, CD → E → {A, B, C, D, E} | E ✅ | **sì** |
| C → B | {C} | nessuna FD ha a sinistra solo C → {C} | B ❌ | **no** |

**Come scriverlo nel compito**
> $\{A\}^+ = \{A, B, C\}$ (A → B, B → C): contiene C, quindi **A → C è soddisfatta**.
> $\{C\}^+ = \{C\}$: non contiene B, quindi **C → B non è soddisfatta**.

### Esercizi — FD implicate

> [!example] Esercizio 2.1
> $R(A, B, C, D, E, F, G, H)$, $F = \{AB \to C,\; C \to DE,\; E \to F,\; FG \to H,\; H \to A\}$
> Quali di queste FD sono sicuramente soddisfatte? **ABG → H**, **CG → B**, **EG → A**.

^es-2-1

> [!success]- Soluzione
> - $\{A, B, G\}^+$: AB → C, C → DE, E → F, FG → H → {A, B, C, D, E, F, G, H} ⊇ {H} → **sì**.
> - $\{C, G\}^+$: C → DE, E → F, FG → H, H → A → {A, C, D, E, F, G, H}: manca B → **no**.
> - $\{E, G\}^+$: E → F, FG → H, H → A → {A, E, F, G, H} ⊇ {A} → **sì**.


---

## 3. Tipo B — "$K$ è chiave?"

### Cosa ti chiedono
K è una chiave se rispetta **due condizioni**, e vanno dimostrate entrambe:

| Condizione | Come si verifica |
|---|---|
| 1. $K$ è **superchiave** | $K^+$ contiene **tutti** gli attributi di R |
| 2. $K$ è **minimale** | Togliendo **un** attributo qualsiasi da $K$, quello che resta **non** è più superchiave |

### I passaggi
1. Calcola $K^+$. Se non contiene tutti gli attributi → **non è chiave**, hai finito.
2. Se li contiene, K è superchiave. Ora controlla la minimalità: togli da K **un attributo alla volta** e calcola la chiusura di ciò che resta.
3. Se nessuno di questi sottoinsiemi è superchiave → **è chiave**. Se almeno uno lo è → è superchiave ma **non** chiave.

> [!tip] Scorciatoie
> - Basta togliere **un attributo alla volta**: se nessun "K meno un attributo" è superchiave, nessun sottoinsieme più piccolo lo è.
> - Se K **contiene** una chiave già trovata e ha attributi in più → superchiave **non minimale**, quindi non è chiave. Non serve altro calcolo.
> - Un solo attributo che è superchiave è sempre chiave.

### Esempio svolto
Stesse FD: R(A, B, C, D, E) con A → B, CD → E, B → C, E → A.
Quali di questi insiemi sono chiavi? **{A}**, **{A, D}**, **{A, D, E}**.

| Insieme | Passo 1: chiusura | Passo 2: minimalità | Risposta |
|---|---|---|---|
| {A} | {A, B, C}: mancano D ed E | — | **non è chiave** |
| {A, D} | {A, B, C, D, E}: tutti ✅ | {A}⁺ = {A, B, C} ❌ · {D}⁺ = {D} ❌ | **è chiave** |
| {A, D, E} | contiene {A, D}, che è già chiave | E è di troppo | superchiave, **non è chiave** |

**Come scriverlo nel compito**
> $\{A, D\}^+ = \{A, B, C, D, E\}$ → superchiave. Minimale: $\{A\}^+ = \{A, B, C\}$ e $\{D\}^+ = \{D\}$ non contengono tutti gli attributi → **{A, D} è chiave**.

### Esercizi — Chiusure, FD implicate e chiavi

> [!example] Esercizio 3.1
> $R(A, B, C, D, E, F)$, $F = \{A \to B,\; BC \to D,\; D \to E,\; E \to A,\; CF \to D\}$
> 1. Calcola $\{A\}^+$ e $\{B, C\}^+$.
> 2. CF → E è sicuramente soddisfatta?
> 3. DF → C è sicuramente soddisfatta?
> 4. CF è chiave di R?

^es-3-1

> [!success]- Soluzione
> 1. $\{A\}^+$: A → B → **{A, B}** (BC → D richiede C).
>    $\{B, C\}^+$: BC → D, D → E, E → A → **{A, B, C, D, E}**.
> 2. $\{C, F\}^+$: CF → D, D → E, E → A, A → B → {A, B, C, D, E, F} ⊇ {E} → **sì**.
> 3. $\{D, F\}^+$: D → E, E → A, A → B → {A, B, D, E, F}: manca C → **no**.
> 4. $\{C, F\}^+$ = tutti gli attributi → superchiave. C e F non compaiono mai a destra, quindi stanno in ogni chiave: CF è minimale → **è chiave** (ed è l'unica).

> [!example] Esercizio 3.2
> $R(A, B, C, D, E, F, G)$, $F = \{A \to D,\; BD \to E,\; E \to FG,\; C \to A\}$
> 1. BC è chiave di R?
> 2. AB → G è sicuramente soddisfatta?
> 3. CD → E è sicuramente soddisfatta?

^es-3-2

> [!success]- Soluzione
> 1. $\{B, C\}^+$: C → A, A → D, BD → E, E → FG → tutti gli attributi → superchiave. $\{B\}^+ = \{B\}$, $\{C\}^+ = \{A, C, D\}$ → minimale → **è chiave**.
> 2. $\{A, B\}^+$: A → D, BD → E, E → FG → {A, B, D, E, F, G} ⊇ {G} → **sì**.
> 3. $\{C, D\}^+$: C → A → {A, C, D}; BD → E richiede B → **no**.


---

## 4. Tipo C — Trovare tutte le chiavi

### Classifica gli attributi

| Dove compare l'attributo | Conseguenza |
|---|---|
| **Mai a destra** di una FD (solo a sinistra, o in nessuna FD) | sta in **ogni** chiave |
| **Solo a destra** | non sta in **nessuna** chiave |
| **Sia a destra sia a sinistra** | **può** stare in una chiave: va provato |

> [!warning] La regola funziona in un solo verso
> Dice che gli attributi che **non** stanno mai a destra devono stare in **ogni** chiave: nessuna FD li può ricavare, quindi bisogna partire già con loro.
> **Non** dice il contrario: una chiave può contenere anche attributi che stanno a destra. Sono quelli "da provare", che spesso servono a completare il nucleo.
> Esempio: con A → B, B → C, C → A, D → E le chiavi sono AD, BD e CD. D è nel nucleo; A, B e C stanno anche a destra, ma ne serve uno per ottenere gli altri due.

### Procedura

1. Forma il **nucleo** $N$ = attributi che non compaiono mai a destra.
2. Calcola $N^+$. Se contiene tutto → $N$ è l'**unica** chiave.
3. Altrimenti aggiungi al nucleo gli attributi "da provare", **uno alla volta**, poi a coppie, ecc. Ogni insieme la cui chiusura contiene tutto è una chiave, purché **non contenga** una chiave già trovata.

**Esempio** — $R(A, B, C, D, E, F)$, $F = \{AB \to C,\; C \to D,\; D \to A,\; E \to F\}$

| Attributo | A destra? | A sinistra? | Classe |
|---|---|---|---|
| B, E | no | sì | **nucleo** |
| F | sì | no | mai in una chiave |
| A, C, D | sì | sì | da provare |

- $\{B, E\}^+ = \{B, E, F\}$ → non basta.
- $\{A, B, E\}^+ = \{A, B, C, D, E, F\}$ ✓ · $\{B, C, E\}^+$: C → D, D → A, … ✓ · $\{B, D, E\}^+$: D → A, AB → C, … ✓
- **Chiavi: ABE, BCE, BDE.**

> [!tip] Cicli fra attributi
> Quando gli attributi "da provare" formano un ciclo (A → … → D → A) di solito ognuno di essi, aggiunto al nucleo, dà una chiave diversa.

### Esercizi — Trovare tutte le chiavi

> [!example] Esercizio 4.1
> $R(A, B, C, D, E)$, $F = \{A \to B,\; B \to C,\; C \to A,\; D \to E\}$. Trova tutte le chiavi.

^es-4-1

> [!success]- Soluzione
> - Mai a destra: **D** (nucleo). Solo a destra: **E**. Da provare: A, B, C (formano un ciclo).
> - $\{D\}^+ = \{D, E\}$: il nucleo da solo non basta, quindi gli va aggiunto qualcosa. Si prova con gli attributi "da provare", uno alla volta:
>   - $\{A, D\}^+$: A → B, B → C, D → E → {A, B, C, D, E} ✓
>   - $\{B, D\}^+$: B → C, C → A, D → E → tutti ✓
>   - $\{C, D\}^+$: C → A, A → B, D → E → tutti ✓
> - A, B e C stanno anche a destra, ma il ciclo A → B → C → A fa sì che **uno qualsiasi** dei tre dia gli altri due.
> - **Chiavi: AD, BD, CD.**

> [!example] Esercizio 4.2
> $R(A, B, C, D, E, F, G)$, $F = \{A \to BC,\; CD \to E,\; E \to A,\; F \to G\}$. Trova tutte le chiavi.

^es-4-2

> [!success]- Soluzione
> - Mai a destra: **D, F** (nucleo). Solo a destra: **B, G**. Da provare: A, C, E.
> - $\{D, F\}^+ = \{D, F, G\}$ → non basta.
> - $\{A, D, F\}^+$: A → BC, CD → E, F → G → tutti ✓
> - $\{C, D, F\}^+$: CD → E, E → A, A → BC, F → G → tutti ✓
> - $\{D, E, F\}^+$: E → A, A → BC, F → G → tutti ✓
> - **Chiavi: ADF, CDF, DEF.**

> [!example] Esercizio 4.3
> $R(A, B, C, D, E, F, G)$, $F = \{AB \to C,\; C \to B,\; D \to EF,\; F \to G\}$. Trova tutte le chiavi.

^es-4-3

> [!success]- Soluzione
> - Mai a destra: **A, D**. Solo a destra: **E, G**. Da provare: B, C, F.
> - $\{A, D\}^+ = \{A, D, E, F, G\}$ → mancano B e C.
> - $\{A, B, D\}^+$: AB → C, D → EF, F → G → tutti ✓
> - $\{A, C, D\}^+$: C → B, … → tutti ✓
> - $\{A, D, F\}^+$ = {A, D, E, F, G} ✗ (F è già nella chiusura del nucleo: aggiungerlo non serve).
> - **Chiavi: ABD, ACD.**


---

## 5. Tipo D — Trovare le FD da un testo o da una tabella

### Dal testo

| Frase | FD |
|---|---|
| "X **identifica** Y", "codice di Y" | X → (tutti gli attributi di Y) |
| "ogni X ha **un solo** Y", "X è tenuto da un solo Y" | X → Y |
| "ogni Y è **calcolato in base a** X" | X → Y |
| "in una sala, a un certo giorno e ora, si svolge **un solo** corso" | Sala, Giorno, Ora → Corso |
| "X **può avere più** Y" | **nessuna** FD X → Y |
| "lo stesso X può … più volte purché in date diverse" | la data entra nella **chiave** |
| "la chiave di R è …" | chiave → tutto (FD banale, non viola la BCNF) |

> [!tip] Scrivi solo le FD "utili"
> - Lato destro **raggruppato** (CF → Nome, Indirizzo, VotoM), lato sinistro **minimo**.
> - Non scrivere FD derivabili per transitività (se Ordine → Cliente e Cliente → Email, **non** serve Ordine → Email).
> - Ricorda la FD della **chiave** (chiave → resto): non viola la BCNF, ma serve a capire che cosa resta nella relazione finale.

### Dalla tabella

> [!warning] I dati possono solo **smentire** una FD, non dimostrarla
> - Due righe con **stesso X** e **Y diverso** → X → Y **non vale**.
> - Se nella tabella X → Y non è mai smentita, **non** è detto che valga: va confermata dal testo (FD "casuali" da ignorare).

### Esempio svolto — dal testo

> *Ogni studente ha una matricola e un nome. Ogni corso ha un codice, un titolo e **un solo** docente; un docente **può tenere più** corsi. Uno studente sostiene esami di più corsi e per ognuno ottiene **un** voto.*
> R(Matricola, Nome, Codice, Titolo, Docente, Voto)

1. **Per ogni concetto, il suo identificatore determina i suoi attributi.**
   - Studente: Matricola → Nome
   - Corso: Codice → Titolo, Docente ("un solo docente")
2. **Le frasi con "più" non danno FD.** "Un docente può tenere più corsi" → **niente** Docente → Codice.
3. **Gli attributi che dipendono da una coppia.** Il voto è di uno studente **in** un corso: Matricola, Codice → Voto.
4. **Chiave**: Matricola e Codice non stanno mai a destra e insieme determinano tutto → {Matricola, Codice}.

### Esempio svolto — dalla tabella

| Matricola | Codice | Docente |
|---|---|---|
| 1 | BD | Rossi |
| 2 | BD | Rossi |
| 1 | RT | Rossi |

- **Docente → Codice è smentita**: Rossi compare con BD e con RT.
- **Codice → Docente non è smentita**, ma la tabella da sola non basta a dire che vale: lo conferma il testo ("un solo docente").

### Esercizio — FD e dati di una tabella

Le FD da un testo si allenano anche negli [[#Esercizi — BCNF da un testo|esercizi 7.5–7.7]].

> [!example] Esercizio 5.1 — Cosa dicono i dati?
> | Ospite | Camera | Data | Tipo | Prezzo |
> |---|---|---|---|---|
> | Rossi | 101 | 01/07 | singola | 60 |
> | Bianchi | 102 | 01/07 | doppia | 90 |
> | Rossi | 102 | 02/07 | doppia | 90 |
> | Verdi | 101 | 02/07 | singola | 60 |
> | Neri | 103 | 02/07 | doppia | 95 |
>
> Quali di queste FD sono **smentite** dall'istanza? Per quelle non smentite, si può concludere che valgono?
> a) Camera → Tipo · b) Tipo → Prezzo · c) Ospite → Camera · d) Data → Ospite · e) Camera, Data → Ospite · f) Camera → Prezzo

^es-5-1

> [!success]- Soluzione
> - **Smentite**: b) le doppie costano 90 e 95; c) Rossi ha avuto 101 e 102; d) il 01/07 ci sono Rossi e Bianchi.
> - **Non smentite**: a), e), f). Ma **non si può concludere che valgano**: i dati possono solo smentire una FD. Che valgano (es. "una camera ha un solo tipo", "una camera in una data ha un solo ospite") deve dirlo il testo.


---

## 6. Tipo E — Verificare la BCNF

> [!tip] Regola
> R è in BCNF se **per ogni FD non banale X → Y, X è superchiave** di R. Basta **una** FD con X non superchiave per dire **no**.

### Procedura
1. Trova le chiavi di R (spesso sono date).
2. Per ogni FD $X \to Y$: se $X$ contiene una chiave → ok; altrimenti calcola $X^+$: se non contiene tutti gli attributi → **viola la BCNF**.

### Esempio svolto

R(A, B, C, D) con **A → B**, **B → C**, **A → D**. R è in BCNF?

1. **Chiavi.** A non compare mai a destra (nucleo) e $A^+ = \{A, B, C, D\}$ → **A è l'unica chiave**.
2. **Controllo ogni FD**

| FD | Il lato sinistro contiene una chiave? | Se no: chiusura | Esito |
|---|---|---|---|
| A → B | sì, A è chiave | — | ✅ |
| B → C | no | $B^+ = \{B, C\}$: non è superchiave | ❌ **viola** |
| A → D | sì | — | ✅ |

3. **Risposta**: R **non è in BCNF**, perché in B → C il lato sinistro B non è superchiave. Per sistemarla si decompone (sezione 7).

**Modello di risposta (sì)**
> R(A, B, C, D) con A → BCD e B → A. Chiavi: {A} e {B} ($B^+ = \{A, B, C, D\}$). Il lato sinistro di ogni FD è una chiave → **R è in BCNF**.

**Modello di risposta (no)**
> R non è in BCNF: nella FD X → ZD il lato sinistro X non è superchiave ($X^+ = \{X, Z, D\}$, mentre la chiave è {X, Y}).

> [!warning] Una FD il cui lato sinistro è una chiave **alternativa** non viola la BCNF
> In VISITE con chiavi ⟨Medico, Data, Ora⟩ e ⟨Ambulatorio, Data, Ora⟩, la FD Ambulatorio, Data, Ora → Medico è in regola. Controlla sempre la chiusura prima di dire "viola".

### Esercizio — Una relazione già in BCNF

> [!example] Esercizio 6.1 — Una relazione già in BCNF
> $R(A, B, C, D)$, $F = \{A \to BCD,\; B \to A\}$. R è in BCNF?

^es-6-1

> [!success]- Soluzione
> $A^+$ = {A, B, C, D} e $B^+$: B → A, A → BCD → {A, B, C, D}. **A e B sono entrambe chiavi.** Il lato sinistro di ogni FD è una chiave → **R è in BCNF**, non va decomposta.


---

## 7. Tipo E — Decomporre in BCNF

### Procedura

1. Scegli una FD $X \to Y$ che viola la BCNF.
2. Crea $R_1(X \cup Y)$ con chiave **X**.
3. Togli $Y$ da R: $R_2 = R - Y$ (X resta in $R_2$ e fa da "ponte"). Se le FD che violano sono più di una, scegli l'ordine come spiegato in [[#Decomporre conservando le dipendenze|Decomporre conservando le dipendenze]].
4. **Ricalcola le FD** sulle nuove relazioni (vedi sotto) e ripeti finché tutte sono in BCNF.
5. Scrivi il risultato con le chiavi sottolineate.

### Decomporre conservando le dipendenze

#### Cosa vuol dire

Una dipendenza è **conservata** se, dopo la decomposizione, sta **per intero dentro una sola relazione**: lato sinistro e lato destro nella stessa tabella. Solo così il DBMS può controllarla guardando una tabella alla volta.

> [!example] Cosa succede se se ne perde una
> R(A, B, C, D, E) con A → BC e C → D. Decomponendo male si ottiene (A, B, C), (A, D), (A, E): C e D non stanno più insieme.
> Si possono allora inserire (a1, b1, **c1**) e (a2, b2, **c1**) nella prima tabella, e (a1, **d1**) e (a2, **d2**) nella seconda. Nessuna tabella viola le sue regole, ma rimettendole insieme si scopre che C = c1 corrisponde sia a d1 sia a d2: **C → D è violata** e nessuno se n'è accorto.

#### I passaggi

1. **Trova le FD che violano** la BCNF (sezione 6).
2. **Mettile in ordine: dal fondo delle catene.** Per ogni FD che viola guarda il suo lato destro: contiene il lato sinistro di un'**altra** FD che viola? Se sì, quell'altra sta "a valle" e va separata **prima**.

   Con A → BC e C → D: il lato destro BC contiene C, che è il lato sinistro di C → D. Quindi l'ordine è **prima C → D, poi A → BC**.

   > [!tip] La regola in una frase
   > Non togliere mai da R un attributo che serve ancora come **lato sinistro** di una FD da separare.

3. **Separa una FD alla volta**, nell'ordine trovato. Per X → Y:
   - nuova relazione con X e Y, chiave **X**;
   - da R togli **solo Y** (X resta, fa da collegamento).
4. **Ripeti** sulla relazione rimasta finché non ci sono più violazioni. Conviene disegnare i passaggi come un **albero** (vedi l'esempio qui sotto).
5. **Controlla ogni FD originale** con una tabella come quella qui sotto: per ognuna, scrivi in quale relazione sta.
6. **Se una FD non sta in nessuna relazione**, prova a ricavarla da quelle che ci stanno (calcolando la chiusura del suo lato sinistro usando **solo** quelle). Se si ricava, è conservata; se no, è persa: prova un altro ordine.

#### Esempio completo

R(A, B, C, D, E), chiave {A, E}, FD: **A → BC**, **C → D**.

**Passo 1 — Chi viola?**
- A → BC: $A^+ = \{A, B, C, D\}$, non è superchiave → **viola**.
- C → D: $C^+ = \{C, D\}$ → **viola**.

**Passo 2 — Ordine.** Il lato destro di A → BC contiene C, lato sinistro di C → D. Quindi C → D sta a valle: **prima C → D**.

**Passo 3 — Separo C → D**: $R_1(\underline{C}, D)$; da R tolgo D → R'(A, B, C, E).

**Passo 4 — Ripeto su R'.** In R' vale ancora A → BC e A non è superchiave → separo: $R_2(\underline{A}, B, C)$; da R' tolgo B e C → $R_3(\underline{A}, \underline{E})$.

**L'albero della decomposizione**

![[albero-decomp-giusto.svg]]

> [!tip] Come si disegna l'albero
> - In cima c'è R. Ogni volta che separi una FD X → Y, il nodo si divide in **due figli**:
>   - a **sinistra** la nuova relazione con X e Y, chiave **X**;
>   - a **destra** quello che resta, cioè R senza Y.
> - Scrivi sul ramo **quale FD** hai separato, in ordine (1, 2, …).
> - Continui a dividere solo i nodi in cui qualche FD **viola ancora**.
> - Le **foglie**, cioè i nodi che non dividi più, sono il risultato.
> - Per controllare le dipendenze, cerchi ogni FD originale in **una foglia**: lato sinistro e lato destro devono stare nella stessa.

**Passo 5 — Controllo**

| FD originale | Sta in | Conservata? |
|---|---|---|
| A → BC | $R_2(\underline{A}, B, C)$ | ✅ |
| C → D | $R_1(\underline{C}, D)$ | ✅ |

**Risultato**: $R_1(\underline{C}, D)$, $R_2(\underline{A}, B, C)$, $R_3(\underline{A, E})$.

**Con l'ordine sbagliato**, cioè partendo da A → BC:

![[albero-decomp-sbagliato.svg]]

- Al passo 1 la FD separata, A → BC, si porta via **C**: R' resta con D ma senza C.
- In R' vale A → D, ricavata da A → C e C → D, e va separata anche quella.
- Alla fine C sta solo in R1 e D solo in R2: nessuna foglia contiene **C → D**, e non si ricava da A → BC e A → D → **persa**.

Il risultato è comunque in BCNF e senza perdita di dati, ma **non conserva le dipendenze**.

#### Quando una FD è conservata anche se non sta in nessuna relazione

R(A, B, C) con **A → B**, **B → C** e **A → C**. Decomposizione: (A, B) e (B, C).

A → C non sta in nessuna delle due. Ma con le FD che ci stanno: $A^+$ usando A → B e B → C = {A, B, C}, contiene C. Quindi A → C **si ricava** ed è conservata: il DBMS controlla A → B e B → C, e A → C segue da sole.

#### Quando non si può

A volte **nessun ordine** conserva tutte le dipendenze. Il caso tipico: una FD che viola ha a destra un pezzo di una chiave.

R(A, B, C, D) con **AB → CD** e **C → A** (chiavi AB e BC). C → A viola e va separata: (C, A) e (B, C, D). A e B finiscono in tabelle diverse, quindi **AB → CD è persa**, e non c'è altro modo di decomporre.

In questo caso si scrive: *"non esiste una decomposizione in BCNF che conservi tutte le dipendenze"*. La forma normale più debole, la **3NF**, accetta R così com'è (esercizio [[#^es-7-4|7.4]]).

#### Come scriverlo nel compito

> **FD che violano**: A → BC ($A^+$ = …), C → D ($C^+$ = …).
> **Ordine**: C → D è a valle di A → BC (C sta a destra di A → BC), quindi la separo per prima.
> **Decomposizione**: 1. … 2. …
> **Risultato**: $R_1(\underline{C}, D)$, $R_2(\underline{A}, B, C)$, $R_3(\underline{A, E})$.
> **Dipendenze**: A → BC sta in $R_2$, C → D sta in $R_1$ → conservate. Senza perdita: a ogni passo gli attributi comuni sono chiave di una delle due parti.

### Ricalcolare le FD su una relazione decomposta

Per ogni relazione $R_i$ ottenuta:
- tieni le FD che hanno **tutti** gli attributi dentro $R_i$;
- attenzione alle FD **derivate**: se in R valgono A → C e C → D, in una relazione che contiene A e D ma non C vale **A → D** (si vede calcolando $A^+$ e intersecandolo con gli attributi di $R_i$).

### Controlli finali (da scrivere nel compito)

| Controllo | Come |
|---|---|
| **Tutti gli attributi** conservati | L'unione delle relazioni dà gli attributi di R |
| **Senza perdita** (il join ricostruisce R) | A ogni passo gli attributi comuni (X) sono **chiave** di una delle due parti |
| **Dipendenze conservate** | Ogni FD originale sta per intero in una relazione (o si ricava da quelle che ci stanno): vedi [[#Decomporre conservando le dipendenze\|sopra]] |
| **BCNF** | In ogni relazione il lato sinistro di ogni FD è chiave |

### Modello di risposta completo

> R(X, Y, Z, D, E, F, G), chiave {X, Y}, FD: X → ZD, EF → G, XY → ZDEFG.
>
> **Verifica**: XY → ZDEFG ok (XY è chiave). X → ZD viola ($X^+ = \{X, Z, D\}$). EF → G viola ($\{E, F\}^+ = \{E, F, G\}$). → **R non è in BCNF**.
>
> **Decomposizione**
> 1. Separo X → ZD: $R_1(\underline{X}, Z, D)$, $R_2(X, Y, E, F, G)$.
> 2. In $R_2$ vale ancora EF → G (viola): $R_3(\underline{E, F}, G)$, $R_4(\underline{X, Y}, E, F)$.
>
> **Risultato**: $R_1(\underline{X}, Z, D)$, $R_3(\underline{E, F}, G)$, $R_4(\underline{X, Y}, E, F)$ — in ogni relazione il lato sinistro di ogni FD è chiave. Senza perdita (a ogni passo gli attributi comuni sono chiave di una parte); dipendenze conservate.

### Esercizi — Decomposizione

> [!example] Esercizio 7.1 — Attenzione all'ordine
> $R(A, B, C, D, E)$ con chiave {A, E}, $F = \{A \to BC,\; C \to D\}$. R è in BCNF? Se no, decomponi conservando le dipendenze.

^es-7-1

> [!success]- Soluzione
> - A → BC: $A^+ = \{A, B, C, D\}$, non superchiave → **viola**. C → D: $C^+ = \{C, D\}$ → **viola**. **R non è in BCNF.**
> - C → D è "a valle" di A → BC (C sta a destra di A → BC) → si separa **prima** C → D:
>   1. $R_1(\underline{C}, D)$ e $R'(A, B, C, E)$; in R' vale A → BC (viola).
>   2. $R_2(\underline{A}, B, C)$ e $R_3(\underline{A}, \underline{E})$.
>
> **Albero della decomposizione**
> ![[albero-es-7-1.svg]]
>
> - **Risultato**: $R_1(\underline{C}, D)$, $R_2(\underline{A}, B, C)$, $R_3(\underline{A, E})$. Entrambe le FD sono conservate.
> - Se si parte da A → BC si ottiene (A, B, C), (A, D), (A, E): è in BCNF, ma C → D non sta più in nessuna relazione.

> [!example] Esercizio 7.2
> $R(A, B, C, D, E, F)$ con chiave {A, B, F}, $F = \{AB \to C,\; C \to D,\; D \to E\}$. Decomponi in BCNF.

^es-7-2

> [!success]- Soluzione
> Tutte e tre le FD violano (nessun lato sinistro contiene F, che è nella chiave). Catena AB → C → D → E: si parte dal fondo.
> 1. D → E: $R_1(\underline{D}, E)$, resto $(A, B, C, D, F)$.
> 2. C → D: $R_2(\underline{C}, D)$, resto $(A, B, C, F)$.
> 3. AB → C: $R_3(\underline{A, B}, C)$, resto $R_4(\underline{A, B, F})$.
>
> **Albero della decomposizione**
> ![[albero-es-7-2.svg]]
>
> **Risultato**: $R_1(\underline{D}, E)$, $R_2(\underline{C}, D)$, $R_3(\underline{A, B}, C)$, $R_4(\underline{A, B, F})$.

> [!example] Esercizio 7.3
> $R(A, B, C, D, E, F, G)$, $F = \{A \to B,\; B \to C,\; DE \to F\}$. Trova la chiave, verifica la BCNF e decomponi.

^es-7-3

> [!success]- Soluzione
> - Mai a destra: A, D, E, G → $\{A, D, E, G\}^+$ = tutti → **chiave ADEG** (unica).
> - Tutte le FD violano.
> 1. B → C: $R_1(\underline{B}, C)$, resto (A, B, D, E, F, G).
> 2. A → B: $R_2(\underline{A}, B)$, resto (A, D, E, F, G).
> 3. DE → F: $R_3(\underline{D, E}, F)$, resto $R_4(\underline{A, D, E, G})$.
>
> **Albero della decomposizione**
> ![[albero-es-7-3.svg]]
>
> **Risultato**: $R_1(\underline{B}, C)$, $R_2(\underline{A}, B)$, $R_3(\underline{D, E}, F)$, $R_4(\underline{A, D, E, G})$.

> [!example] Esercizio 7.4 — Un caso in cui la BCNF "costa" una dipendenza (approfondimento)
> $R(A, B, C, D)$, $F = \{AB \to CD,\; C \to A\}$. Trova le chiavi e verifica la BCNF.

^es-7-4

> [!success]- Soluzione
> - Mai a destra: B. $\{B\}^+ = \{B\}$. $\{A, B\}^+$ = tutti ✓; $\{B, C\}^+$: C → A, AB → CD → tutti ✓. **Chiavi: AB, BC.**
> - AB → CD: lato sinistro chiave ✓. C → A: $C^+ = \{A, C\}$ → **viola**. **R non è in BCNF.**
> - Decomposizione: $R_1(\underline{C}, A)$, $R_2(\underline{B, C}, D)$. È in BCNF e senza perdita, ma **AB → CD non è conservata** (A e B non stanno più nella stessa relazione).
> - È il caso citato nella lezione 10: "in alcuni casi la BCNF non è raggiungibile" senza perdere dipendenze; si ripiega sulla **3NF** (che qui accetta R così com'è, perché A fa parte di una chiave).
>
> **Albero della decomposizione**
> ![[albero-es-7-4.svg]]


### La scorciatoia per gli esercizi "da testo"

> [!tip] Una relazione per ogni "concetto"
> Quando le FD sono del tipo *Codice → attributi di quel concetto*, il risultato è sempre:
> - una relazione per **ogni FD che viola** (lato sinistro = chiave);
> - una relazione con la **chiave originale** e gli attributi rimasti (le FK verso le altre).
>
> È lo stesso risultato di una buona progettazione ER (vedi [[11 - Esercitazione normalizzazione#^es-manutenzione|manutenzione]]: Tecnici, Macchine, Interventi).

### Esercizi — BCNF da un testo

> [!example] Esercizio 7.5 — Noleggio biciclette
> Un servizio di bike sharing registra i noleggi in un'unica tabella
> `R(CodNoleggio, CodCliente, NomeCliente, Telefono, CodBici, Modello, Tariffa, DataInizio, Ore)`.
> Ogni noleggio ha un codice univoco e riguarda un solo cliente e una sola bici; se ne conoscono la data di inizio e le ore di utilizzo. Di ogni cliente si conoscono nome e telefono. Ogni bici è di un certo modello e la tariffa oraria dipende solo dal modello.
> Trova le FD, verifica la BCNF e decomponi.

^es-7-5

> [!success]- Soluzione
> **FD**
> - CodNoleggio → CodCliente, CodBici, DataInizio, Ore *(chiave)*
> - CodCliente → NomeCliente, Telefono
> - CodBici → Modello
> - Modello → Tariffa
>
> **Chiave**: {CodNoleggio}. Violano: CodCliente → …, CodBici → Modello, Modello → Tariffa (nessuno dei lati sinistri è superchiave). **Non è in BCNF.**
>
> **Decomposizione** (catena CodBici → Modello → Tariffa: prima Modello → Tariffa)
> 1. MODELLI(<u>Modello</u>, Tariffa)
> 2. BICI(<u>CodBici</u>, Modello)
> 3. CLIENTI(<u>CodCliente</u>, NomeCliente, Telefono)
> 4. NOLEGGI(<u>CodNoleggio</u>, CodCliente, CodBici, DataInizio, Ore)
>
> **Albero della decomposizione**
> ![[albero-es-7-5.svg]]

> [!example] Esercizio 7.6 — Visite in un poliambulatorio
> `R(Medico, NomeMedico, Specializzazione, Paziente, NomePaziente, Data, Ora, Ambulatorio, Diagnosi)`.
> Ogni medico ha una sola specializzazione. Un medico non fa due visite contemporaneamente: una visita è identificata da medico, data e ora. In un ambulatorio, a una certa data e ora, si svolge una sola visita. Ogni visita riguarda un solo paziente e ha una diagnosi. Di ogni paziente si conosce il nome.
> Trova chiavi e FD, verifica la BCNF e decomponi.

^es-7-6

> [!success]- Soluzione
> **FD**
> - Medico → NomeMedico, Specializzazione
> - Paziente → NomePaziente
> - Medico, Data, Ora → Paziente, Ambulatorio, Diagnosi
> - Ambulatorio, Data, Ora → Medico
>
> **Chiavi**: {Medico, Data, Ora} e {Ambulatorio, Data, Ora} (la seconda determina Medico e quindi tutto).
>
> **Verifica**: Medico → … e Paziente → … violano. Ambulatorio, Data, Ora → Medico **non** viola: il lato sinistro è una chiave (alternativa).
>
> **Decomposizione**
> - MEDICI(<u>Medico</u>, NomeMedico, Specializzazione)
> - PAZIENTI(<u>Paziente</u>, NomePaziente)
> - VISITE(<u>Medico</u>, <u>Data</u>, <u>Ora</u>, Paziente, Ambulatorio, Diagnosi), con UNIQUE (Ambulatorio, Data, Ora)
>
> In VISITE entrambe le FD rimaste hanno a sinistra una chiave → BCNF.
>
> **Albero della decomposizione**
> ![[albero-es-7-6.svg]]

> [!example] Esercizio 7.7 — Corsi di lingua (testo + tabella)
> `R(Studente, NomeStudente, Corso, Lingua, Livello, Insegnante, Voto)`.
> Ogni corso ha una lingua, un livello e un solo insegnante. Ogni insegnante insegna una sola lingua, ma può tenere più corsi. Gli studenti frequentano più corsi e per ognuno ottengono un voto.
>
> | Studente | NomeStudente | Corso | Lingua | Livello | Insegnante | Voto |
> |---|---|---|---|---|---|---|
> | S1 | Anna | ING-B1 | inglese | B1 | Smith | 27 |
> | S1 | Anna | SPA-A2 | spagnolo | A2 | García | 30 |
> | S2 | Luca | ING-B1 | inglese | B1 | Smith | 24 |
> | S2 | Luca | ING-C1 | inglese | C1 | Smith | 28 |
> | S3 | Sara | SPA-A2 | spagnolo | A2 | García | 25 |
>
> Trova le FD e la chiave, verifica la BCNF, decomponi. Indica un'anomalia di aggiornamento presente nella tabella.

^es-7-7

> [!success]- Soluzione
> **FD**
> - Studente → NomeStudente
> - Corso → Livello, Insegnante *(e Lingua, che però si ricava: vedi sotto)*
> - Insegnante → Lingua
> - Studente, Corso → Voto
>
> **Chiave**: {Studente, Corso}.
> **Anomalia**: se Smith passasse a insegnare tedesco, andrebbero modificate 3 righe (e la lingua è ripetuta per ogni studente di ogni corso).
>
> **Decomposizione** (catena Corso → Insegnante → Lingua: prima Insegnante → Lingua)
> 1. INSEGNANTI(<u>Insegnante</u>, Lingua)
> 2. CORSI(<u>Corso</u>, Livello, Insegnante)
> 3. STUDENTI(<u>Studente</u>, NomeStudente)
> 4. VOTI(<u>Studente</u>, <u>Corso</u>, Voto)
>
> Corso → Lingua si ricava da CORSI ⋈ INSEGNANTI.
>
> **Albero della decomposizione**
> ![[albero-es-7-7.svg]]


---

## 8. Tipo F — Quiz

| Quiz | Come rispondere in fretta |
|---|---|
| "Quale insieme è superchiave?" | Scarta subito le opzioni che **non contengono il nucleo** (attributi mai a destra); poi calcola la chiusura delle rimanenti |
| "Quale FD è sicuramente soddisfatta?" | Chiusura del lato sinistro di ogni opzione |
| "Quale insieme **non** determina Y?" | Chiusura di ogni opzione; quella che non contiene Y |
| "Quale tupla si può inserire?" | Per ogni FD X → Y: se la nuova tupla ha lo **stesso X** di una tupla esistente, deve avere anche lo **stesso Y** |
| "Quante chiavi ha R?" | Procedura del tipo C |

**Esempio di tuple** — R contiene (0, 0, 0), valgono A → B e B → C. La tupla (0, 0, 2) **non** si può inserire: ha lo stesso B = 0 della tupla esistente ma C diverso (viola B → C).

### Esercizi — Quiz

> [!question] Esercizio 8.1 — Quale è una superchiave?
> $R(A, B, C, D, E)$, $F = \{A \to C,\; BC \to D,\; D \to E\}$
> a) AB · b) AC · c) BD · d) CDE

^es-8-1

> [!success]- Risposta
> **Risposta: a.** A e B non compaiono mai a destra: ogni superchiave li contiene (scarta b, c, d). $\{A, B\}^+$: A → C, BC → D, D → E → tutti ✓.

> [!question] Esercizio 8.2 — Quante chiavi ha R?
> $R(A, B, C, D, E)$, $F = \{AB \to C,\; C \to A,\; D \to E\}$
> a) 1 · b) 2 · c) 3 · d) 4

^es-8-2

> [!success]- Risposta
> **Risposta: b.** Nucleo {B, D} ($\{B, D\}^+ = \{B, D, E\}$). Aggiungendo A: {A, B, D}⁺ = tutti ✓. Aggiungendo C: C → A, AB → C → tutti ✓. **Chiavi: ABD e BCD.**

> [!question] Esercizio 8.3 — Quale tupla si può inserire?
> R(A, B, C) contiene (1, a, x) e (2, b, x); valgono A → B e B → C.
> a) (1, b, x) · b) (3, a, y) · c) (3, b, x) · d) (2, a, x)

^es-8-3

> [!success]- Risposta
> **Risposta: c.**
> - a) stesso A = 1 di (1, a, x) ma B diverso → viola A → B.
> - b) stesso B = a di (1, a, x) ma C diverso → viola B → C.
> - d) stesso A = 2 di (2, b, x) ma B diverso → viola A → B.
> - c) A = 3 è nuovo; B = b come (2, b, x) e C = x uguale → legale.

> [!question] Esercizio 8.4 — Quale FD **non** è implicata?
> $R(A, B, C, D, E)$, $F = \{A \to B,\; B \to C,\; CD \to E\}$
> a) A → C · b) AD → E · c) BD → E · d) C → E

^es-8-4

> [!success]- Risposta
> **Risposta: d.** $\{C\}^+ = \{C\}$ (CD → E richiede D). Le altre: $A^+ = \{A, B, C\}$ ⊇ C; $\{A, D\}^+$ = tutti ⊇ E; $\{B, D\}^+ = \{B, C, D, E\}$ ⊇ E.

> [!question] Esercizio 8.5 — R è in BCNF?
> $R(A, B, C, D)$ con chiave {A, B} e $F = \{AB \to CD,\; C \to D\}$
> a) Sì, perché AB è chiave · b) No, per C → D · c) No, per AB → CD · d) Sì, perché C non è nella chiave

^es-8-5

> [!success]- Risposta
> **Risposta: b.** $C^+ = \{C, D\}$: C non è superchiave. Decomposizione: (<u>C</u>, D), (<u>A, B</u>, C).
>
> **Albero della decomposizione**
> ![[albero-es-8-5.svg]]


---

## 9. Checklist ed errori tipici

- [ ] Ho scritto i **passi** della chiusura, non solo il risultato.
- [ ] Per dire "è chiave" ho verificato anche la **minimalità**.
- [ ] Per dire "non è in BCNF" ho indicato **quale FD** viola e **perché** (chiusura del lato sinistro).
- [ ] Nella decomposizione ho **ricalcolato le FD** dopo ogni passo (anche quelle derivate).
- [ ] Ho sottolineato le chiavi di **ogni** relazione finale.
- [ ] Nessun attributo perso; gli attributi comuni sono chiave di una delle parti.

> [!warning] Gli errori più frequenti
> 1. Confondere superchiave e chiave (dimenticare la minimalità).
> 2. Dire che una FD viola la BCNF quando il suo lato sinistro è una chiave **alternativa**.
> 3. Spezzare il lato **sinistro** di una FD (AB → C **non** implica A → C).
> 4. Usare la **simmetria** (A → B **non** implica B → A).
> 5. Decomporre togliendo anche X da R (X deve restare in entrambe le relazioni, altrimenti il join non ricostruisce R).
> 6. Ricavare FD dai dati della tabella invece che dal testo.

---

## Riepilogo esercizi

| Cosa allena | Sezione | Esercizi |
|---|---|---|
| Chiusura e FD implicate | §2 | [[#^es-2-1\|2.1]] |
| Chiusure, FD implicate e chiavi | §3 | [[#^es-3-1\|3.1]] · [[#^es-3-2\|3.2]] |
| Trovare tutte le chiavi | §4 | [[#^es-4-1\|4.1]] · [[#^es-4-2\|4.2]] · [[#^es-4-3\|4.3]] |
| FD e dati di una tabella | §5 | [[#^es-5-1\|5.1]] |
| Relazione già in BCNF | §6 | [[#^es-6-1\|6.1]] |
| Decomposizione e conservazione delle dipendenze | §7 | [[#^es-7-1\|7.1]] · [[#^es-7-2\|7.2]] · [[#^es-7-3\|7.3]] · [[#^es-7-4\|7.4]] |
| BCNF da un testo | §7 | [[#^es-7-5\|7.5]] · [[#^es-7-6\|7.6]] · [[#^es-7-7\|7.7]] |
| Quiz a risposta multipla | §8 | [[#^es-8-1\|8.1]] · [[#^es-8-2\|8.2]] · [[#^es-8-3\|8.3]] · [[#^es-8-4\|8.4]] · [[#^es-8-5\|8.5]] |
