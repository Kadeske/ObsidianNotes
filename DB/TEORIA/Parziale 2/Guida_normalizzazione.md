# Guida agli esercizi di normalizzazione

> Come risolvere gli esercizi su **dipendenze funzionali, chiusure, chiavi e BCNF**.
> Un breve ripasso iniziale, poi solo pratica: procedure, modelli di risposta ed errori da evitare. Per gli esercizi da svolgere vedi [[Esercizi_normalizzazione]].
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

| Tipo | Domanda tipica | Strumento | Esempi già svolti |
|---|---|---|---|
| **A** | "Quali di queste FD sono sicuramente soddisfatte? Dimostrarlo" | Chiusura | [[11 - Esercitazione normalizzazione#^es-implicate-1\|11 — es. 1]], [[11 - Esercitazione normalizzazione#^es-implicate-2\|es. 2]] |
| **B** | "Quali di questi insiemi sono chiavi di R? Dimostrarlo" | Chiusura + minimalità | [[11 - Esercitazione normalizzazione#^es-chiavi-1\|11 — es. 3]], [[Esami_passati_DB#Esercizio 3 (3 punti)\|esame 21/01/2021]] |
| **C** | "Trova tutte le chiavi di R" | Classificazione degli attributi + chiusura | [[Esercizi_normalizzazione#Parte B — Trovare tutte le chiavi\|Esercizi, parte B]] |
| **D** | "Quali sono le FD di R?" (da un testo e/o una tabella) | Lettura del testo | [[11 - Esercitazione normalizzazione#^es-biblioteca\|11 — prestiti]], [[10 - Normalizzazione#^es-palestra\|10 — palestra]] |
| **E** | "R è in BCNF? Se sì dimostrarlo, altrimenti decomporre" | Verifica FD per FD + decomposizione | [[11 - Esercitazione normalizzazione#^es-bcnf-1\|11 — es. 5–8]], [[Esami_passati_DB#Esame totale del 22 giugno 2023\|esame 22/06/2023]] |
| **F** | Quiz: superchiave, FD implicata, tupla inseribile | Chiusura / confronto tuple | [[11 - Esercitazione normalizzazione#^quiz-1\|11 — quiz 1–6]] |

> [!important] Tutto ruota intorno alla chiusura
> Quasi ogni domanda si risolve calcolando una **chiusura** $X^+$ e confrontandola con qualcosa. Saperla calcolare velocemente e senza errori è il punto chiave.

---

## 1. Calcolare la chiusura $X^+$

### Procedura

1. Parti da $X^+ = X$.
2. Scorri le FD: se il lato **sinistro è tutto contenuto** in $X^+$ e il destro porta qualcosa di nuovo, **aggiungi** il lato destro.
3. Ricomincia da capo la lista delle FD con l'insieme aggiornato.
4. Fermati quando un giro completo non aggiunge niente.

### Come scriverla nel compito

Scrivi i passi: rendono la dimostrazione leggibile (e verificabile).

**Esempio** — $F = \{A \to B,\; BC \to D,\; D \to E,\; E \to A,\; CF \to D\}$, calcolo di $\{C, F\}^+$:

| Passo | FD applicata | $X^+$ |
|---|---|---|
| 0 | — | {C, F} |
| 1 | CF → D | {C, D, F} |
| 2 | D → E | {C, D, E, F} |
| 3 | E → A | {A, C, D, E, F} |
| 4 | A → B | **{A, B, C, D, E, F}** |

> [!warning] Errori tipici
> - Applicare una FD con il lato sinistro **solo in parte** presente (BC → D con solo B in mano: **non** si può).
> - Fermarsi dopo un solo giro: un attributo aggiunto tardi può sbloccare una FD già scartata (in $\{BC\}^+$ dell'esercizio 1 della lezione 11, CH → G si usa solo dopo aver ottenuto H).
> - Dimenticare che $X \subseteq X^+$ (gli attributi di partenza ci sono sempre).

---

## 2. Tipo A — "$X \to Y$ è sicuramente soddisfatta?"

> [!tip] Regola
> Calcola $X^+$. Se $Y \subseteq X^+$ → **sì**; altrimenti → **no**, e indica l'attributo di $Y$ che manca.

**Modello di risposta**
> $\{B, C\}^+ = \{A, B, C, D, E, G, H\}$ (passi: BC → EH, CH → G, G → A, GH → BD). Comprende A, D, H, quindi **BC → ADH è soddisfatta**.
> $\{B, G, H\}^+ = \{A, B, D, G, H\}$. Non comprende C, quindi **BGH → CD non è soddisfatta**.

---

## 3. Tipo B — "$K$ è chiave?"

Due condizioni:

| Condizione | Come si verifica |
|---|---|
| 1. $K$ è **superchiave** | $K^+$ = **tutti** gli attributi di R |
| 2. $K$ è **minimale** | Togliendo **un** attributo qualsiasi da $K$ non si ha più una superchiave |

> [!tip] Basta togliere un attributo alla volta
> Se nessun sottoinsieme "K meno un attributo" è superchiave, nessun sottoinsieme più piccolo lo è (aggiungere attributi non toglie mai superchiavità). Per K = {F, H} basta controllare {F}⁺ e {H}⁺.

**Casi frequenti**
- $K$ **contiene** una chiave già trovata e ha attributi in più → superchiave **ma non chiave** (non minimale). Non serve altro calcolo.
- $K$ di un solo attributo che è superchiave → è sempre chiave.

**Modello di risposta**
> $\{F\}^+ = \{A, F, G\}$: non contiene tutti gli attributi → **non è chiave**.
> $\{F, H\}^+ = \{A, B, C, D, E, F, G, H\}$ → superchiave. Minimale: $\{F\}^+$ non contiene tutto e $\{H\}^+ = \{H\}$ → **è chiave**.
> $\{A, F, H\}$ contiene la chiave $\{F, H\}$ → superchiave non minimale → **non è chiave**.

---

## 4. Tipo C — Trovare tutte le chiavi

### Classifica gli attributi

| Dove compare l'attributo | Conseguenza |
|---|---|
| **Mai a destra** di una FD (solo a sinistra, o in nessuna FD) | sta in **ogni** chiave |
| **Solo a destra** | non sta in **nessuna** chiave |
| **Sia a destra sia a sinistra** | da provare |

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

---

## 6. Tipo E — Verificare la BCNF

> [!tip] Regola
> R è in BCNF se **per ogni FD non banale X → Y, X è superchiave** di R. Basta **una** FD con X non superchiave per dire **no**.

### Procedura
1. Trova le chiavi di R (spesso sono date).
2. Per ogni FD $X \to Y$: se $X$ contiene una chiave → ok; altrimenti calcola $X^+$: se non contiene tutti gli attributi → **viola la BCNF**.

**Modello di risposta (sì)**
> R(A, B, C, D) con A → BCD e B → A. Chiavi: {A} e {B} ($B^+ = \{A, B, C, D\}$). Il lato sinistro di ogni FD è una chiave → **R è in BCNF**.

**Modello di risposta (no)**
> R non è in BCNF: nella FD X → ZD il lato sinistro X non è superchiave ($X^+ = \{X, Z, D\}$, mentre la chiave è {X, Y}).

> [!warning] Una FD il cui lato sinistro è una chiave **alternativa** non viola la BCNF
> In VISITE con chiavi ⟨Medico, Data, Ora⟩ e ⟨Ambulatorio, Data, Ora⟩, la FD Ambulatorio, Data, Ora → Medico è in regola. Controlla sempre la chiusura prima di dire "viola".

---

## 7. Tipo E — Decomporre in BCNF

### Procedura

1. Scegli una FD $X \to Y$ che viola la BCNF.
2. Crea $R_1(X \cup Y)$ con chiave **X**.
3. Togli $Y$ da R: $R_2 = R - Y$ (X resta in $R_2$ e fa da "ponte").
4. **Ricalcola le FD** sulle nuove relazioni (vedi sotto) e ripeti finché tutte sono in BCNF.
5. Scrivi il risultato con le chiavi sottolineate.

### Da quale FD partire?

> [!important] Parti dal **fondo delle catene**
> Se una FD che viola ha a destra un attributo che è a sinistra di **un'altra** FD che viola (A → BC e C → D), separa **prima** quella più "a valle" (C → D), poi l'altra. Così ogni FD resta dentro una relazione.

**Esempio** — $R(A, B, C, D, E)$, $F = \{A \to BC,\; C \to D\}$, chiave {A, E}.

| Ordine | Passi | Risultato | FD conservate? |
|---|---|---|---|
| ✅ C → D, poi A → BC | (C, D) + R'(A, B, C, E); poi (A, B, C) + (A, E) | **(<u>C</u>, D), (<u>A</u>, B, C), (<u>A</u>, <u>E</u>)** | sì |
| ⚠️ A → BC, poi … | (A, B, C) + R'(A, D, E); in R' vale A → D (derivata!) → (A, D) + (A, E) | (A, B, C), (A, D), (A, E) | **no**: C → D non sta in nessuna relazione |

Entrambe le decomposizioni sono in BCNF e senza perdita, ma la seconda **perde la dipendenza** C → D.

### Ricalcolare le FD su una relazione decomposta

Per ogni relazione $R_i$ ottenuta:
- tieni le FD che hanno **tutti** gli attributi dentro $R_i$;
- attenzione alle FD **derivate**: se in R valgono A → C e C → D, in una relazione che contiene A e D ma non C vale **A → D** (si vede calcolando $A^+$ e intersecandolo con gli attributi di $R_i$).

### Controlli finali (da scrivere nel compito)

| Controllo | Come |
|---|---|
| **Tutti gli attributi** conservati | L'unione delle relazioni dà gli attributi di R |
| **Senza perdita** (il join ricostruisce R) | A ogni passo gli attributi comuni (X) sono **chiave** di una delle due parti |
| **Dipendenze conservate** | Ogni FD originale sta per intero in una relazione (o si ricava da quelle che ci stanno) |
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

### La scorciatoia per gli esercizi "da testo"

> [!tip] Una relazione per ogni "concetto"
> Quando le FD sono del tipo *Codice → attributi di quel concetto*, il risultato è sempre:
> - una relazione per **ogni FD che viola** (lato sinistro = chiave);
> - una relazione con la **chiave originale** e gli attributi rimasti (le FK verso le altre).
>
> È lo stesso risultato di una buona progettazione ER (vedi [[11 - Esercitazione normalizzazione#^es-manutenzione|manutenzione]]: Tecnici, Macchine, Interventi).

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
