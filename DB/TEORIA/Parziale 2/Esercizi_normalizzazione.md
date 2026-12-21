# Esercizi di normalizzazione

> Esercizi su chiusure, chiavi, dipendenze funzionali e BCNF, con soluzioni passo-passo. Il metodo è in [[Guida_normalizzazione]].
> Le soluzioni sono nei riquadri richiudibili: prova prima da solo. Tutte le chiusure sono state ricontrollate.

**Altri esercizi già svolti**: [[10 - Normalizzazione#Esercizi della lezione|lezione 10]] · [[11 - Esercitazione normalizzazione#Esercizi della lezione|esercitazione 11]] · [[Esami_passati_DB#Esercizio 3 (3 punti)|esame 21/01/2021]] · [[Esami_passati_DB#Esame totale del 22 giugno 2023|esame 22/06/2023]]

---

# Parte A — Chiusure e FD implicate

> [!example] A1
> $R(A, B, C, D, E, F)$, $F = \{A \to B,\; BC \to D,\; D \to E,\; E \to A,\; CF \to D\}$
> 1. Calcola $\{A\}^+$ e $\{B, C\}^+$.
> 2. CF → E è sicuramente soddisfatta?
> 3. DF → C è sicuramente soddisfatta?
> 4. CF è chiave di R?

^a1

> [!success]- Soluzione
> 1. $\{A\}^+$: A → B → **{A, B}** (BC → D richiede C).
>    $\{B, C\}^+$: BC → D, D → E, E → A → **{A, B, C, D, E}**.
> 2. $\{C, F\}^+$: CF → D, D → E, E → A, A → B → {A, B, C, D, E, F} ⊇ {E} → **sì**.
> 3. $\{D, F\}^+$: D → E, E → A, A → B → {A, B, D, E, F}: manca C → **no**.
> 4. $\{C, F\}^+$ = tutti gli attributi → superchiave. C e F non compaiono mai a destra, quindi stanno in ogni chiave: CF è minimale → **è chiave** (ed è l'unica).

> [!example] A2
> $R(A, B, C, D, E, F, G, H)$, $F = \{AB \to C,\; C \to DE,\; E \to F,\; FG \to H,\; H \to A\}$
> Quali di queste FD sono sicuramente soddisfatte? **ABG → H**, **CG → B**, **EG → A**.

^a2

> [!success]- Soluzione
> - $\{A, B, G\}^+$: AB → C, C → DE, E → F, FG → H → {A, B, C, D, E, F, G, H} ⊇ {H} → **sì**.
> - $\{C, G\}^+$: C → DE, E → F, FG → H, H → A → {A, C, D, E, F, G, H}: manca B → **no**.
> - $\{E, G\}^+$: E → F, FG → H, H → A → {A, E, F, G, H} ⊇ {A} → **sì**.

> [!example] A3
> $R(A, B, C, D, E, F, G)$, $F = \{A \to D,\; BD \to E,\; E \to FG,\; C \to A\}$
> 1. BC è chiave di R?
> 2. AB → G è sicuramente soddisfatta?
> 3. CD → E è sicuramente soddisfatta?

^a3

> [!success]- Soluzione
> 1. $\{B, C\}^+$: C → A, A → D, BD → E, E → FG → tutti gli attributi → superchiave. $\{B\}^+ = \{B\}$, $\{C\}^+ = \{A, C, D\}$ → minimale → **è chiave**.
> 2. $\{A, B\}^+$: A → D, BD → E, E → FG → {A, B, D, E, F, G} ⊇ {G} → **sì**.
> 3. $\{C, D\}^+$: C → A → {A, C, D}; BD → E richiede B → **no**.

---

# Parte B — Trovare tutte le chiavi

> [!example] B1
> $R(A, B, C, D, E)$, $F = \{A \to B,\; B \to C,\; C \to A,\; D \to E\}$. Trova tutte le chiavi.

^b1

> [!success]- Soluzione
> - Mai a destra: **D** (nucleo). Solo a destra: **E**. Da provare: A, B, C (formano un ciclo).
> - $\{D\}^+ = \{D, E\}$: il nucleo da solo non basta, quindi gli va aggiunto qualcosa. Si prova con gli attributi "da provare", uno alla volta:
>   - $\{A, D\}^+$: A → B, B → C, D → E → {A, B, C, D, E} ✓
>   - $\{B, D\}^+$: B → C, C → A, D → E → tutti ✓
>   - $\{C, D\}^+$: C → A, A → B, D → E → tutti ✓
> - A, B e C stanno anche a destra, ma il ciclo A → B → C → A fa sì che **uno qualsiasi** dei tre dia gli altri due.
> - **Chiavi: AD, BD, CD.**

> [!example] B2
> $R(A, B, C, D, E, F, G)$, $F = \{A \to BC,\; CD \to E,\; E \to A,\; F \to G\}$. Trova tutte le chiavi.

^b2

> [!success]- Soluzione
> - Mai a destra: **D, F** (nucleo). Solo a destra: **B, G**. Da provare: A, C, E.
> - $\{D, F\}^+ = \{D, F, G\}$ → non basta.
> - $\{A, D, F\}^+$: A → BC, CD → E, F → G → tutti ✓
> - $\{C, D, F\}^+$: CD → E, E → A, A → BC, F → G → tutti ✓
> - $\{D, E, F\}^+$: E → A, A → BC, F → G → tutti ✓
> - **Chiavi: ADF, CDF, DEF.**

> [!example] B3
> $R(A, B, C, D, E, F, G)$, $F = \{AB \to C,\; C \to B,\; D \to EF,\; F \to G\}$. Trova tutte le chiavi.

^b3

> [!success]- Soluzione
> - Mai a destra: **A, D**. Solo a destra: **E, G**. Da provare: B, C, F.
> - $\{A, D\}^+ = \{A, D, E, F, G\}$ → mancano B e C.
> - $\{A, B, D\}^+$: AB → C, D → EF, F → G → tutti ✓
> - $\{A, C, D\}^+$: C → B, … → tutti ✓
> - $\{A, D, F\}^+$ = {A, D, E, F, G} ✗ (F è già nella chiusura del nucleo: aggiungerlo non serve).
> - **Chiavi: ABD, ACD.**

---

# Parte C — BCNF su relazioni astratte

> [!example] C1 — Attenzione all'ordine
> $R(A, B, C, D, E)$ con chiave {A, E}, $F = \{A \to BC,\; C \to D\}$. R è in BCNF? Se no, decomponi conservando le dipendenze.

^c1

> [!success]- Soluzione
> - A → BC: $A^+ = \{A, B, C, D\}$, non superchiave → **viola**. C → D: $C^+ = \{C, D\}$ → **viola**. **R non è in BCNF.**
> - C → D è "a valle" di A → BC (C sta a destra di A → BC) → si separa **prima** C → D:
>   1. $R_1(\underline{C}, D)$ e $R'(A, B, C, E)$; in R' vale A → BC (viola).
>   2. $R_2(\underline{A}, B, C)$ e $R_3(\underline{A}, \underline{E})$.
> - **Risultato**: $R_1(\underline{C}, D)$, $R_2(\underline{A}, B, C)$, $R_3(\underline{A, E})$. Entrambe le FD sono conservate.
> - Se si parte da A → BC si ottiene (A, B, C), (A, D), (A, E): è in BCNF, ma C → D non sta più in nessuna relazione.

> [!example] C2
> $R(A, B, C, D, E, F)$ con chiave {A, B, F}, $F = \{AB \to C,\; C \to D,\; D \to E\}$. Decomponi in BCNF.

^c2

> [!success]- Soluzione
> Tutte e tre le FD violano (nessun lato sinistro contiene F, che è nella chiave). Catena AB → C → D → E: si parte dal fondo.
> 1. D → E: $R_1(\underline{D}, E)$, resto $(A, B, C, D, F)$.
> 2. C → D: $R_2(\underline{C}, D)$, resto $(A, B, C, F)$.
> 3. AB → C: $R_3(\underline{A, B}, C)$, resto $R_4(\underline{A, B, F})$.
>
> **Risultato**: $R_1(\underline{D}, E)$, $R_2(\underline{C}, D)$, $R_3(\underline{A, B}, C)$, $R_4(\underline{A, B, F})$.

> [!example] C3
> $R(A, B, C, D, E, F, G)$, $F = \{A \to B,\; B \to C,\; DE \to F\}$. Trova la chiave, verifica la BCNF e decomponi.

^c3

> [!success]- Soluzione
> - Mai a destra: A, D, E, G → $\{A, D, E, G\}^+$ = tutti → **chiave ADEG** (unica).
> - Tutte le FD violano.
> 1. B → C: $R_1(\underline{B}, C)$, resto (A, B, D, E, F, G).
> 2. A → B: $R_2(\underline{A}, B)$, resto (A, D, E, F, G).
> 3. DE → F: $R_3(\underline{D, E}, F)$, resto $R_4(\underline{A, D, E, G})$.
>
> **Risultato**: $R_1(\underline{B}, C)$, $R_2(\underline{A}, B)$, $R_3(\underline{D, E}, F)$, $R_4(\underline{A, D, E, G})$.

> [!example] C4 — Una relazione già in BCNF
> $R(A, B, C, D)$, $F = \{A \to BCD,\; B \to A\}$. R è in BCNF?

^c4

> [!success]- Soluzione
> $A^+$ = {A, B, C, D} e $B^+$: B → A, A → BCD → {A, B, C, D}. **A e B sono entrambe chiavi.** Il lato sinistro di ogni FD è una chiave → **R è in BCNF**, non va decomposta.

> [!example] C5 — Un caso in cui la BCNF "costa" una dipendenza (approfondimento)
> $R(A, B, C, D)$, $F = \{AB \to CD,\; C \to A\}$. Trova le chiavi e verifica la BCNF.

^c5

> [!success]- Soluzione
> - Mai a destra: B. $\{B\}^+ = \{B\}$. $\{A, B\}^+$ = tutti ✓; $\{B, C\}^+$: C → A, AB → CD → tutti ✓. **Chiavi: AB, BC.**
> - AB → CD: lato sinistro chiave ✓. C → A: $C^+ = \{A, C\}$ → **viola**. **R non è in BCNF.**
> - Decomposizione: $R_1(\underline{C}, A)$, $R_2(\underline{B, C}, D)$. È in BCNF e senza perdita, ma **AB → CD non è conservata** (A e B non stanno più nella stessa relazione).
> - È il caso citato nella lezione 10: "in alcuni casi la BCNF non è raggiungibile" senza perdere dipendenze; si ripiega sulla **3NF** (che qui accetta R così com'è, perché A fa parte di una chiave).

---

# Parte D — BCNF da un testo

> [!example] D1 — Noleggio biciclette
> Un servizio di bike sharing registra i noleggi in un'unica tabella
> `R(CodNoleggio, CodCliente, NomeCliente, Telefono, CodBici, Modello, Tariffa, DataInizio, Ore)`.
> Ogni noleggio ha un codice univoco e riguarda un solo cliente e una sola bici; se ne conoscono la data di inizio e le ore di utilizzo. Di ogni cliente si conoscono nome e telefono. Ogni bici è di un certo modello e la tariffa oraria dipende solo dal modello.
> Trova le FD, verifica la BCNF e decomponi.

^d1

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

> [!example] D2 — Visite in un poliambulatorio
> `R(Medico, NomeMedico, Specializzazione, Paziente, NomePaziente, Data, Ora, Ambulatorio, Diagnosi)`.
> Ogni medico ha una sola specializzazione. Un medico non fa due visite contemporaneamente: una visita è identificata da medico, data e ora. In un ambulatorio, a una certa data e ora, si svolge una sola visita. Ogni visita riguarda un solo paziente e ha una diagnosi. Di ogni paziente si conosce il nome.
> Trova chiavi e FD, verifica la BCNF e decomponi.

^d2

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

> [!example] D3 — Corsi di lingua (testo + tabella)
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

^d3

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

---

# Parte E — FD e dati di una tabella

> [!example] E1 — Cosa dicono i dati?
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

^e1

> [!success]- Soluzione
> - **Smentite**: b) le doppie costano 90 e 95; c) Rossi ha avuto 101 e 102; d) il 01/07 ci sono Rossi e Bianchi.
> - **Non smentite**: a), e), f). Ma **non si può concludere che valgano**: i dati possono solo smentire una FD. Che valgano (es. "una camera ha un solo tipo", "una camera in una data ha un solo ospite") deve dirlo il testo.

---

# Parte F — Quiz

> [!question] F1 — Quale è una superchiave?
> $R(A, B, C, D, E)$, $F = \{A \to C,\; BC \to D,\; D \to E\}$
> a) AB · b) AC · c) BD · d) CDE

^f1

> [!success]- Risposta
> **Risposta: a.** A e B non compaiono mai a destra: ogni superchiave li contiene (scarta b, c, d). $\{A, B\}^+$: A → C, BC → D, D → E → tutti ✓.

> [!question] F2 — Quante chiavi ha R?
> $R(A, B, C, D, E)$, $F = \{AB \to C,\; C \to A,\; D \to E\}$
> a) 1 · b) 2 · c) 3 · d) 4

^f2

> [!success]- Risposta
> **Risposta: b.** Nucleo {B, D} ($\{B, D\}^+ = \{B, D, E\}$). Aggiungendo A: {A, B, D}⁺ = tutti ✓. Aggiungendo C: C → A, AB → C → tutti ✓. **Chiavi: ABD e BCD.**

> [!question] F3 — Quale tupla si può inserire?
> R(A, B, C) contiene (1, a, x) e (2, b, x); valgono A → B e B → C.
> a) (1, b, x) · b) (3, a, y) · c) (3, b, x) · d) (2, a, x)

^f3

> [!success]- Risposta
> **Risposta: c.**
> - a) stesso A = 1 di (1, a, x) ma B diverso → viola A → B.
> - b) stesso B = a di (1, a, x) ma C diverso → viola B → C.
> - d) stesso A = 2 di (2, b, x) ma B diverso → viola A → B.
> - c) A = 3 è nuovo; B = b come (2, b, x) e C = x uguale → legale.

> [!question] F4 — Quale FD **non** è implicata?
> $R(A, B, C, D, E)$, $F = \{A \to B,\; B \to C,\; CD \to E\}$
> a) A → C · b) AD → E · c) BD → E · d) C → E

^f4

> [!success]- Risposta
> **Risposta: d.** $\{C\}^+ = \{C\}$ (CD → E richiede D). Le altre: $A^+ = \{A, B, C\}$ ⊇ C; $\{A, D\}^+$ = tutti ⊇ E; $\{B, D\}^+ = \{B, C, D, E\}$ ⊇ E.

> [!question] F5 — R è in BCNF?
> $R(A, B, C, D)$ con chiave {A, B} e $F = \{AB \to CD,\; C \to D\}$
> a) Sì, perché AB è chiave · b) No, per C → D · c) No, per AB → CD · d) Sì, perché C non è nella chiave

^f5

> [!success]- Risposta
> **Risposta: b.** $C^+ = \{C, D\}$: C non è superchiave. Decomposizione: (<u>C</u>, D), (<u>A, B</u>, C).

---

# Riepilogo esercizi

| Parte | Esercizi | Cosa allena |
|---|---|---|
| A | [[#^a1\|A1]] · [[#^a2\|A2]] · [[#^a3\|A3]] | Chiusura, FD implicate, verifica di chiave |
| B | [[#^b1\|B1]] · [[#^b2\|B2]] · [[#^b3\|B3]] | Trovare tutte le chiavi |
| C | [[#^c1\|C1]] · [[#^c2\|C2]] · [[#^c3\|C3]] · [[#^c4\|C4]] · [[#^c5\|C5]] | BCNF astratta, ordine di decomposizione, casi particolari |
| D | [[#^d1\|D1]] · [[#^d2\|D2]] · [[#^d3\|D3]] | FD dal testo, chiavi alternative, catene transitive |
| E | [[#^e1\|E1]] | FD e istanze |
| F | [[#^f1\|F1]] · [[#^f2\|F2]] · [[#^f3\|F3]] · [[#^f4\|F4]] · [[#^f5\|F5]] | Quiz a risposta multipla |
