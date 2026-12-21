# 11 - Esercitazione normalizzazione

> Fonte: [[11 - Esercitazione normalizzazione.pdf]]
> Teoria di riferimento: [[10 - Normalizzazione|10 - Normalizzazione]]

**Argomenti**
1. Dipendenze funzionali implicate
2. Verifica di chiavi candidate
3. BCNF: verifica e decomposizione
4. Quiz

---

# Metodo (riepilogo da [[10 - Normalizzazione|10]])

> [!summary] Tre domande, un solo strumento: la chiusura
> | Domanda | Come si risponde |
> |---|---|
> | $X \to Y$ è sicuramente soddisfatta? | Calcola $X^+$ e controlla se **contiene $Y$** |
> | $K$ è superchiave di $R(U)$? | Calcola $K^+$ e controlla se **contiene tutti gli attributi** $U$ |
> | $K$ è chiave? | $K$ è superchiave **e** nessun sottoinsieme proprio lo è (es. $\{H\}^+ = \{H\}$) |
> | $R$ è in BCNF? | Ogni FD non banale deve avere a sinistra una **superchiave**; altrimenti si decompone |

**Calcolo di $X^+$** — si parte da $X$; si applica ogni FD il cui lato sinistro è già tutto nell'insieme, aggiungendo il lato destro; si ripete finché non cambia più nulla.

---

# Parte 1 — Dipendenze funzionali implicate

> [!example]- Esercizio 1 — { BC → ADH }? { BGH → CD }?
> $R(A, B, C, D, E, F, G, H)$ con FD:
> BC → EH · G → A · GH → BD · DF → E · F → G · FH → C · CH → G
>
> **Domanda**: quali delle seguenti dipendenze funzionali sono **sicuramente soddisfatte**: { BC → ADH }, { BGH → CD }? Dimostrarlo.
>
> **Da dove si parte**: dal lato **sinistro** della dipendenza da verificare. Per BC → ADH si calcola $\{BC\}^+$ e si controlla se contiene A, D, H; per BGH → CD si calcola $\{BGH\}^+$ e si controlla se contiene C, D.
>
> **$\{BC\}^+$**
> 
> | Passo | FD | Insieme |
> |---|---|---|
> | 0 | — | {B, C} |
> | 1 | BC → EH | {B, C, E, H} |
> | 2 | CH → G | {B, C, E, G, H} |
> | 3 | G → A | {A, B, C, E, G, H} |
> | 4 | GH → BD | **{A, B, C, D, E, G, H}** |
>
> Comprende A, D, H → **BC → ADH è soddisfatta**.
>
> **$\{BGH\}^+$**: G → A, GH → BD → **{A, B, D, G, H}**. Non comprende C (né le FD con C o F a sinistra sono applicabili) → **BGH non determina CD**.

^es-implicate-1

> [!example]- Esercizio 2 — { A → BD }? { BD → ACE }?
> $R(A, B, C, D, E, F, G, H)$ con FD:
> E → BD · F → E · D → EC · A → C · AC → FG · H → A
>
> **Domanda**: quali delle seguenti dipendenze funzionali sono **sicuramente soddisfatte**: { A → BD }, { BD → ACE }? Dimostrarlo.
>
> **$\{A\}^+$**: A → C; AC → FG; F → E; E → BD → **{A, B, C, D, E, F, G}**. Comprende BD → **A → BD è soddisfatta**.
>
> **$\{BD\}^+$**: D → EC → **{B, C, D, E}**. Non comprende A → **BD non determina ACE**.

^es-implicate-2

---

# Parte 2 — Verifica di chiavi candidate

> [!example]- Esercizio 3 — {F}, {F,H}, {A,F,H} sono chiavi?
> $R(A, B, C, D, E, F, G, H)$ con FD:
> BC → EH · G → A · GH → BD · DF → E · F → G · FH → C · CH → G
>
> | Insieme | Chiusura | Verdetto |
> |---|---|---|
> | {F} | F → G, G → A → **{A, F, G}** | Non comprende tutti gli attributi → **non è chiave** |
> | {F, H} | F → G, G → A, FH → C, GH → BD, BC → EH → **{A, B, C, D, E, F, G, H}** | **Superchiave**. Minimale perché né F né H sono superchiavi ($\{H\}^+ = \{H\}$) → **è chiave** |
> | {A, F, H} | contiene la chiave {F, H} | **Superchiave non minimale** → **non è chiave** |

^es-chiavi-1

> [!example]- Esercizio 4 — {A}, {A,E}, {A,D,E} sono chiavi?
> $R(A, B, C, D, E, F, G)$ con FD:
> A → FG · E → B · D → B · AB → C · AF → D
>
> | Insieme | Chiusura | Verdetto |
> |---|---|---|
> | {A} | A → FG, AF → D, D → B, AB → C → **{A, B, C, D, F, G}** | Manca E → **non è chiave** |
> | {A, E} | come sopra + E → **{A, B, C, D, E, F, G}** | **Superchiave**. Minimale perché né A né E sono superchiavi ($\{E\}^+ = \{B, E\}$) → **è chiave** |
> | {A, D, E} | contiene la chiave {A, E} | **Superchiave non minimale** → **non è chiave** |
>
> *(Osservazione non presente nelle slide.)* E non compare mai a destra di una FD, quindi deve stare in ogni chiave; lo stesso vale per A.

^es-chiavi-2

---

# Parte 3 — BCNF: verifica e decomposizione

> [!example]- Esercizio 5 — R(A, B, C, D, E), chiave {A, B, C}
> FD: A → E · ABC → D
>
> **R non è in BCNF**: A compare a sinistra di una FD ma **non è chiave** di R.
> **Decomposizione**: R1(<u>A</u>, E) · R2(<u>A</u>, <u>B</u>, <u>C</u>, D)

^es-bcnf-1

> [!example]- Esercizio 6 — R(A, B, C, D, E, F), chiave {A, B, C}
> FD: AC → E · B → D
>
> **R non è in BCNF**: AC compare a sinistra di una FD ma non è chiave di R (vale anche per B).
> **Decomposizione**: R1(<u>A</u>, <u>C</u>, E) · R2(<u>B</u>, D) · R'(<u>A</u>, <u>B</u>, <u>C</u>, F)

^es-bcnf-2

> [!example]- Esercizio 7 — Prestiti in biblioteca
> Una biblioteca tiene traccia dei prestiti in un'unica tabella
> `R(CodUtente, CodLibro, DataPrestito, NomeUtente, Titolo, Autore, DataRestituzione)`.
> Per ogni prestito si conoscono il codice tessera dell'utente (che identifica l'utente), il codice del libro (che identifica il libro), la data del prestito, il nome dell'utente, titolo e autore del libro (un solo autore per libro) e la data di restituzione prevista. Lo stesso utente può prendere in prestito più volte lo stesso libro purché in date diverse. **Chiave**: {CodUtente, CodLibro, DataPrestito}.
>
> | CodUtente | CodLibro | DataPrestito | NomeUtente | Titolo | Autore | DataRestit. |
> |---|---|---|---|---|---|---|
> | U1 | L1 | 10/01/24 | Mario Rossi | Il nome della rosa | Umberto Eco | 24/01/24 |
> | U1 | L2 | 03/02/24 | Mario Rossi | 1984 | George Orwell | 17/02/24 |
> | U1 | L1 | 15/03/24 | Mario Rossi | Il nome della rosa | Umberto Eco | 29/03/24 |
> | U2 | L1 | 12/01/24 | Anna Bianchi | Il nome della rosa | Umberto Eco | 26/01/24 |
> | U2 | L3 | 20/02/24 | Anna Bianchi | Se questo è un uomo | Primo Levi | 05/03/24 |
> | U2 | L4 | 01/04/24 | Anna Bianchi | Il piccolo principe | A. de Saint-Exupéry | 15/04/24 |
> | U3 | L2 | 18/01/24 | Luca Verdi | 1984 | George Orwell | 01/02/24 |
> | U3 | L3 | 22/02/24 | Luca Verdi | Se questo è un uomo | Primo Levi | 08/03/24 |
> | U3 | L1 | 10/03/24 | Luca Verdi | Il nome della rosa | Umberto Eco | 24/03/24 |
> | U1 | L4 | 05/04/24 | Mario Rossi | Il piccolo principe | A. de Saint-Exupéry | 19/04/24 |
>
> **FD**
> - CodUtente → NomeUtente
> - CodLibro → Titolo, Autore
>
> **R non è in BCNF**: sia CodUtente sia CodLibro compaiono a sinistra di una FD, ma nessuno dei due, da solo, è chiave di R.
>
> **Decomposizione in BCNF**
> - R1(<u>CodUtente</u>, NomeUtente)
> - R2(<u>CodLibro</u>, Titolo, Autore)
> - R3(<u>CodUtente</u>, <u>CodLibro</u>, <u>DataPrestito</u>, DataRestituzione)

^es-biblioteca

> [!example]- Esercizio 8 — Manutenzione
> Un'azienda manifatturiera registra gli interventi di manutenzione in un'unica tabella
> `R(CodIntervento, CodTecnico, NomeTecnico, AnnoAssunzione, CodMacchina, Modello, AnnoAcquisto, DataIntervento, OreImpiego)`.
> Di ogni intervento si conosce il codice, la macchina, la data e le ore impiegate. Del tecnico responsabile si conosce codice, nome e anno di assunzione. Di ogni macchina codice, modello e anno di acquisto. **Chiave**: {CodIntervento}.
>
> | CodInt. | CodTecn. | NomeTecn. | AnnoAs. | CodMacc. | Modello | AnnoAc. | DataInt. | OreI. |
> |---|---|---|---|---|---|---|---|---|
> | I1 | T1 | Giulia Conti | 2015 | M1 | Trapano CNC X200 | 2019 | 05/01/24 | 3 |
> | I2 | T2 | Marco Ferri | 2018 | M2 | Pressa Idraulica P50 | 2021 | 10/01/24 | 5 |
> | I3 | T1 | Giulia Conti | 2015 | M3 | Fresatrice FR10 | 2017 | 18/01/24 | 2 |
> | I4 | T3 | Elena Rossi | 2020 | M1 | Trapano CNC X200 | 2019 | 02/02/24 | 4 |
> | I5 | T2 | Marco Ferri | 2018 | M4 | Saldatrice SA5 | 2022 | 14/02/24 | 6 |
> | I6 | T1 | Giulia Conti | 2015 | M2 | Pressa Idraulica P50 | 2021 | 20/02/24 | 3 |
> | I7 | T3 | Elena Rossi | 2020 | M3 | Fresatrice FR10 | 2017 | 05/03/24 | 2 |
> | I8 | T2 | Marco Ferri | 2018 | M1 | Trapano CNC X200 | 2019 | 12/03/24 | 5 |
> | I9 | T1 | Giulia Conti | 2015 | M4 | Saldatrice SA5 | 2022 | 25/03/24 | 4 |
> | I10 | T3 | Elena Rossi | 2020 | M2 | Pressa Idraulica P50 | 2021 | 02/04/24 | 3 |
>
> **FD**
> - CodTecnico → NomeTecnico, AnnoAssunzione
> - CodMacchina → Modello, AnnoAcquisto
>
> (Valgono anche CodIntervento → tutti gli attributi, ma CodIntervento è chiave: non viola nulla.)
>
> **R non è in BCNF**: sia CodTecnico sia CodMacchina compaiono a sinistra di una FD, ma nessuno dei due è chiave di R (la chiave è {CodIntervento}).
>
> **Decomposizione in BCNF**
> - R1(<u>CodTecnico</u>, NomeTecnico, AnnoAssunzione)
> - R2(<u>CodMacchina</u>, Modello, AnnoAcquisto)
> - R3(<u>CodIntervento</u>, CodTecnico, CodMacchina, DataIntervento, OreImpiego)

^es-manutenzione

> [!tip] Lo schema ricorrente (osservazione non presente nelle slide)
> In tutti questi esercizi la decomposizione segue lo stesso schema: **una relazione per ogni FD che viola la BCNF** (lato sinistro = chiave) più **una relazione con la chiave originale** e gli attributi rimasti.

---

# Parte 4 — Quiz

> [!question]- Quiz 1 — Quale insieme **non** determina funzionalmente E?
> $R(A, B, C, D, E)$, FD = { AB → C, C → D, BD → E }
> a) BE · b) AB · c) ABC · d) ACD
>
> **Risposta: d.** Per stabilire se $Y$ è determinato da $X$ si calcola $X^+$ e si controlla se contiene $Y$.
> - $\{BE\}^+$ contiene E per definizione.
> - $\{AB\}^+ = \{A, B, C, D, E\}$ (AB → C, C → D, BD → E); lo stesso per ABC.
> - $\{ACD\}^+ = \{A, C, D\}$: senza B non si applicano né AB → C né BD → E.

^quiz-1

> [!question]- Quiz 2 — Quale è una superchiave?
> $R(A, B, C, D, E)$, FD = { D → C, CE → A, AE → D }
> a) CDE · b) BDE · c) A · d) BD
>
> **Risposta: b.** Per stabilire se $K$ è superchiave di $R(X)$ si calcola $K^+$ e si controlla se contiene $X$.
> - $\{BDE\}^+$: D → C, CE → A → $\{A, B, C, D, E\}$ ✓
> - $\{CDE\}^+ = \{A, C, D, E\}$: manca B (B non compare mai a destra, quindi deve stare in ogni chiave).
> - $\{A\}^+ = \{A\}$; $\{BD\}^+ = \{B, C, D\}$.

^quiz-2

> [!question]- Quiz 3 — Quale è una superchiave?
> $R(A, B, C, D, E, F)$, FD = { CDE → B, ACD → F, BEF → C, B → D }
> a) BDF · b) ABEF · c) ADEF · d) ABE
>
> **Risposta: b.** $\{ABEF\}^+$: B → D, BEF → C → $\{A, B, C, D, E, F\}$ ✓
> - $\{BDF\}^+ = \{B, D, F\}$ (mancano A ed E, che non compaiono mai a destra).
> - $\{ADEF\}^+ = \{A, D, E, F\}$: per CDE → B serve C, per BEF → C serve B.
> - $\{ABE\}^+ = \{A, B, D, E\}$: per BEF → C serve F.

^quiz-3

> [!question]- Quiz 4 — Quale dipendenza è sicuramente soddisfatta?
> $R(A, B, C, D, E)$, FD = { AB → C, BC → D, CD → E, DE → A, AE → B }
> a) C → E · b) A → C · c) CE → A · d) CD → B
>
> **Risposta: d.** Per stabilire se $X \to Y$ è soddisfatta si calcola $X^+$ e si controlla se contiene $Y$.
> - $\{CD\}^+$: CD → E, DE → A, AE → B → $\{A, B, C, D, E\}$ ⊇ {B} ✓
> - $\{C\}^+ = \{C\}$; $\{A\}^+ = \{A\}$; $\{CE\}^+ = \{C, E\}$.

^quiz-4

> [!question]- Quiz 5 — Quale dipendenza è sicuramente soddisfatta?
> $R(A, B, C, D, E, F, G, H)$, FD = { A → B, CH → A, B → E, BD → C, EG → H, DE → F }
> a) CGH → BF · b) ADE → CH · c) BCD → FH · d) BED → CF
>
> **Risposta: d.** $\{BDE\}^+$: BD → C, DE → F → $\{B, C, D, E, F\}$ ⊇ {C, F} ✓
> - $\{CGH\}^+ = \{A, B, C, E, G, H\}$: manca F (serve D).
> - $\{ADE\}^+ = \{A, B, C, D, E, F\}$: manca H (serve G).
> - $\{BCD\}^+ = \{B, C, D, E, F\}$: manca H (serve G).

^quiz-5

> [!question]- Quiz 6 — Quale tupla si può inserire legalmente?
> $R(A, B, C)$ contiene solo la tupla (0, 0, 0) e valgono A → B e B → C.
> a) (0,0,2) · b) (0,1,0) · c) (1,0,0) · d) (0,2,1)
>
> **Risposta: c.**
> - (0,0,2): stesso B = 0 della tupla esistente ma C diverso → viola **B → C**.
> - (0,1,0) e (0,2,1): stesso A = 0 ma B diverso → violano **A → B**.
> - (1,0,0): A è nuovo; B = 0 come la tupla esistente e C = 0 uguale → **legale**.

^quiz-6

---

# Esercizi della lezione

| # | Esercizio | Argomento | Dove |
|---|---|---|---|
| 1 | { BC → ADH }, { BGH → CD } | FD implicate | [[#^es-implicate-1]] |
| 2 | { A → BD }, { BD → ACE } | FD implicate | [[#^es-implicate-2]] |
| 3 | {F}, {F,H}, {A,F,H} | Chiavi candidate | [[#^es-chiavi-1]] |
| 4 | {A}, {A,E}, {A,D,E} | Chiavi candidate | [[#^es-chiavi-2]] |
| 5 | R(A,B,C,D,E) con A → E | BCNF | [[#^es-bcnf-1]] |
| 6 | R(A,B,C,D,E,F) con AC → E, B → D | BCNF | [[#^es-bcnf-2]] |
| 7 | Prestiti in biblioteca | BCNF | [[#^es-biblioteca]] |
| 8 | Manutenzione | BCNF | [[#^es-manutenzione]] |
| 9–14 | Quiz 1–6 | Chiusura, superchiavi, FD, tuple legali | [[#^quiz-1]] · [[#^quiz-2]] · [[#^quiz-3]] · [[#^quiz-4]] · [[#^quiz-5]] · [[#^quiz-6]] |
