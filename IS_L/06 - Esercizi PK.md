---
tags: [IS_L, logica, PK, esercizi]
fonti: "Esercizi aggiuntivi (versione PK, con α,β,γ → A,B,C); Possibili domande d'esame; sessioni di esercizio"
---
# Esercizi svolti: Calcolo PK

Teoria e strategia: [[05 - Calcolo PK (Sequenti)]]. Esercizi ND corrispondenti: [[02 - Esercizi ND]].

> [!tip] Come usare questo file
> Le soluzioni sono **chiuse**. Prova prima su carta, poi confronta. In PK l'**ordine** delle regole è libero: se il tuo albero è diverso ma ogni passaggio rispetta le regole, è corretto lo stesso.

## Metodo (riassunto)

1. **Dal basso:** scrivi il sequente da dimostrare e risali.
2. **Prima le regole a una premessa:** $\to$d, $\land$s, $\lor$d, $\neg$s, $\neg$d.
3. **Poi quelle che ramificano:** $\to$s, $\land$d, $\lor$s. Nelle premesse il **contesto** è lo stesso.
4. **Posizione:** la formula su cui lavori va **in testa** a sinistra o **in coda** a destra (ss, sd).
5. **Chiudi i rami:** parti da $p\Rightarrow p$ e aggiungi il resto con is (in testa a sinistra) e id (in coda a destra), più gli scambi.

> [!check] Controlli rapidi
> - Un sequente si chiude solo se una variabile compare **su entrambi i lati**. Se non succede, hai perso un pezzo per strada.
> - **$\to$s** ha due premesse: l'antecedente va a **destra** nel ramo sinistro, il conseguente a **sinistra** nel ramo destro.
> - is e id funzionano con **qualsiasi** formula, ma letti dal basso **buttano via** informazione: usali solo su formule inutili.

---

## Es. 1 (agg. 4): $\Rightarrow(A\to C)\to(A\to(B\to C))$
**Allena:** $\to$d, $\to$s, indebolimento al posto della chiusura vacua.

> [!success]- Soluzione
> Tre $\to$d, due ss per portare $A\to C$ in testa, poi $\to$s con $\Gamma=B,A$ e $\Delta=C$.
> $$
> \begin{prooftree}
> \AxiomC{$A\Rightarrow A$}
> \RightLabel{is}
> \UnaryInfC{$B,A\Rightarrow A$}
> \RightLabel{id}
> \UnaryInfC{$B,A\Rightarrow A,C$}
> \RightLabel{sd}
> \UnaryInfC{$B,A\Rightarrow C,A$}
> \AxiomC{$C\Rightarrow C$}
> \RightLabel{is}
> \UnaryInfC{$A,C\Rightarrow C$}
> \RightLabel{is}
> \UnaryInfC{$B,A,C\Rightarrow C$}
> \RightLabel{ss}
> \UnaryInfC{$B,C,A\Rightarrow C$}
> \RightLabel{ss}
> \UnaryInfC{$C,B,A\Rightarrow C$}
> \RightLabel{$\to$s}
> \BinaryInfC{$A\to C,B,A\Rightarrow C$}
> \RightLabel{ss}
> \UnaryInfC{$B,A\to C,A\Rightarrow C$}
> \RightLabel{ss}
> \UnaryInfC{$B,A,A\to C\Rightarrow C$}
> \RightLabel{$\to$d}
> \UnaryInfC{$A,A\to C\Rightarrow B\to C$}
> \RightLabel{$\to$d}
> \UnaryInfC{$A\to C\Rightarrow A\to(B\to C)$}
> \RightLabel{$\to$d}
> \UnaryInfC{$\Rightarrow(A\to C)\to(A\to(B\to C))$}
> \end{prooftree}
> $$
> **Confronto con ND:** tre $\to$d = tre $\to$I; $\to$s = $\to$E; $B$ aggiunta con **is** = chiusura vacua.

> [!warning] Errori fatti
> - **$\to$s con una sola premessa** ($B,A\Rightarrow C$): l'implicazione non si cancella, si divide in due rami.
> - **Le due premesse fuse in una** ($C,B,A\Rightarrow C,A$): sono due sequenti separati.
> - **id aggiunge in coda:** da $B,A\Rightarrow A$ con id si ottiene $B,A\Rightarrow A,C$; per $B,A\Rightarrow C,A$ serve anche uno sd.

## Es. 2 (agg. 6): $\Rightarrow(A\to B)\to(A\land C\to B\land C)$
**Allena:** $\land$s e $\land$d.

> [!success]- Soluzione
> Due $\to$d, $\land$s (resta $A,C,A\to B\Rightarrow B\land C$), poi $\land$d: un ramo per $B$, uno per $C$.
>
> **Tronco:**
> $$
> \begin{prooftree}
> \AxiomC{$\mathcal D_1$}
> \noLine
> \UnaryInfC{$A,C,A\to B\Rightarrow B$}
> \AxiomC{$\mathcal D_2$}
> \noLine
> \UnaryInfC{$A,C,A\to B\Rightarrow C$}
> \RightLabel{$\land$d}
> \BinaryInfC{$A,C,A\to B\Rightarrow B\land C$}
> \RightLabel{$\land$s}
> \UnaryInfC{$A\land C,A\to B\Rightarrow B\land C$}
> \RightLabel{$\to$d}
> \UnaryInfC{$A\to B\Rightarrow A\land C\to B\land C$}
> \RightLabel{$\to$d}
> \UnaryInfC{$\Rightarrow(A\to B)\to(A\land C\to B\land C)$}
> \end{prooftree}
> $$
> **$\mathcal D_1$**, $\to$s con $\Gamma=A,C$, $\Delta=B$:
> $$
> \begin{prooftree}
> \AxiomC{$A\Rightarrow A$}
> \RightLabel{is}
> \UnaryInfC{$C,A\Rightarrow A$}
> \RightLabel{ss}
> \UnaryInfC{$A,C\Rightarrow A$}
> \RightLabel{id}
> \UnaryInfC{$A,C\Rightarrow A,B$}
> \RightLabel{sd}
> \UnaryInfC{$A,C\Rightarrow B,A$}
> \AxiomC{$B\Rightarrow B$}
> \RightLabel{is}
> \UnaryInfC{$C,B\Rightarrow B$}
> \RightLabel{is}
> \UnaryInfC{$A,C,B\Rightarrow B$}
> \RightLabel{ss}
> \UnaryInfC{$A,B,C\Rightarrow B$}
> \RightLabel{ss}
> \UnaryInfC{$B,A,C\Rightarrow B$}
> \RightLabel{$\to$s}
> \BinaryInfC{$A\to B,A,C\Rightarrow B$}
> \RightLabel{ss}
> \UnaryInfC{$A,A\to B,C\Rightarrow B$}
> \RightLabel{ss}
> \UnaryInfC{$A,C,A\to B\Rightarrow B$}
> \end{prooftree}
> $$
> **$\mathcal D_2$:**
> $$
> \begin{prooftree}
> \AxiomC{$C\Rightarrow C$}
> \RightLabel{is}
> \UnaryInfC{$A,C\Rightarrow C$}
> \RightLabel{is}
> \UnaryInfC{$A\to B,A,C\Rightarrow C$}
> \RightLabel{ss}
> \UnaryInfC{$A,A\to B,C\Rightarrow C$}
> \RightLabel{ss}
> \UnaryInfC{$A,C,A\to B\Rightarrow C$}
> \end{prooftree}
> $$
> **Confronto con ND:** $\land$s = i due $\land$E, $\land$d = $\land$I. In PK $A\land C$ si smonta **una volta sola** e i pezzi restano in entrambi i rami.

## Es. 3 (agg. 7): $\Rightarrow(A\to B)\to(A\lor C\to B\lor C)$
**Allena:** $\lor$d e $\lor$s; eliminare con is/id le formule inutili.

> [!success]- Soluzione
> Due $\to$d, $\lor$d (a destra restano $B,C$, senza scegliere), poi $\lor$s su $A\lor C$ con $\Gamma=A\to B$, $\Delta=B,C$.
>
> **Tronco:**
> $$
> \begin{prooftree}
> \AxiomC{$\mathcal D_1$}
> \noLine
> \UnaryInfC{$A,A\to B\Rightarrow B,C$}
> \AxiomC{$\mathcal D_2$}
> \noLine
> \UnaryInfC{$C,A\to B\Rightarrow B,C$}
> \RightLabel{$\lor$s}
> \BinaryInfC{$A\lor C,A\to B\Rightarrow B,C$}
> \RightLabel{$\lor$d}
> \UnaryInfC{$A\lor C,A\to B\Rightarrow B\lor C$}
> \RightLabel{$\to$d}
> \UnaryInfC{$A\to B\Rightarrow A\lor C\to B\lor C$}
> \RightLabel{$\to$d}
> \UnaryInfC{$\Rightarrow(A\to B)\to(A\lor C\to B\lor C)$}
> \end{prooftree}
> $$
> **$\mathcal D_1$, caso $A$** ($C$ è inutile, la tolgo con id; poi $\to$s con $\Gamma=A$, $\Delta=B$):
> $$
> \begin{prooftree}
> \AxiomC{$A\Rightarrow A$}
> \RightLabel{id}
> \UnaryInfC{$A\Rightarrow A,B$}
> \RightLabel{sd}
> \UnaryInfC{$A\Rightarrow B,A$}
> \AxiomC{$B\Rightarrow B$}
> \RightLabel{is}
> \UnaryInfC{$A,B\Rightarrow B$}
> \RightLabel{ss}
> \UnaryInfC{$B,A\Rightarrow B$}
> \RightLabel{$\to$s}
> \BinaryInfC{$A\to B,A\Rightarrow B$}
> \RightLabel{ss}
> \UnaryInfC{$A,A\to B\Rightarrow B$}
> \RightLabel{id}
> \UnaryInfC{$A,A\to B\Rightarrow B,C$}
> \end{prooftree}
> $$
> **$\mathcal D_2$, caso $C$** ($A\to B$ è inutile, la aggiungo con is):
> $$
> \begin{prooftree}
> \AxiomC{$C\Rightarrow C$}
> \RightLabel{id}
> \UnaryInfC{$C\Rightarrow C,B$}
> \RightLabel{sd}
> \UnaryInfC{$C\Rightarrow B,C$}
> \RightLabel{is}
> \UnaryInfC{$A\to B,C\Rightarrow B,C$}
> \RightLabel{ss}
> \UnaryInfC{$C,A\to B\Rightarrow B,C$}
> \end{prooftree}
> $$
> **Confronto con ND:** in ND bisognava scegliere $\lor$I(a) o $\lor$I(b) dentro ciascun caso di $\lor$E. In PK $\lor$d tiene entrambi i disgiunti a destra, e la scelta si fa da sola nelle foglie.

## Es. 4 (domanda d'esame): $\neg(A\land B)\Rightarrow\neg A\lor\neg B$
**Allena:** $\neg$s e $\neg$d. È la **domanda d'esame** su PK (PL 138-145).

> [!success]- Soluzione
> $\lor$d, due $\neg$d (con uno sd per l'ordine), il lato destro resta vuoto; ss per portare $\neg(A\land B)$ in testa e $\neg$s, che la manda a destra come $A\land B$; infine $\land$d.
> $$
> \begin{prooftree}
> \AxiomC{$A\Rightarrow A$}
> \RightLabel{is}
> \UnaryInfC{$B,A\Rightarrow A$}
> \RightLabel{ss}
> \UnaryInfC{$A,B\Rightarrow A$}
> \AxiomC{$B\Rightarrow B$}
> \RightLabel{is}
> \UnaryInfC{$A,B\Rightarrow B$}
> \RightLabel{$\land$d}
> \BinaryInfC{$A,B\Rightarrow A\land B$}
> \RightLabel{ss}
> \UnaryInfC{$B,A\Rightarrow A\land B$}
> \RightLabel{$\neg$s}
> \UnaryInfC{$\neg(A\land B),B,A\Rightarrow$}
> \RightLabel{ss}
> \UnaryInfC{$B,\neg(A\land B),A\Rightarrow$}
> \RightLabel{ss}
> \UnaryInfC{$B,A,\neg(A\land B)\Rightarrow$}
> \RightLabel{$\neg$d}
> \UnaryInfC{$A,\neg(A\land B)\Rightarrow\neg B$}
> \RightLabel{$\neg$d}
> \UnaryInfC{$\neg(A\land B)\Rightarrow\neg B,\neg A$}
> \RightLabel{sd}
> \UnaryInfC{$\neg(A\land B)\Rightarrow\neg A,\neg B$}
> \RightLabel{$\lor$d}
> \UnaryInfC{$\neg(A\land B)\Rightarrow\neg A\lor\neg B$}
> \end{prooftree}
> $$
> **Spiegazione a voce:** "Lavoro dal basso. A destra ho una disgiunzione: con $\lor$d la trasformo in due formule separate dalla virgola, che a destra vale 'o'. Con $\neg$d sposto $B$ e poi $A$ a sinistra, togliendo la negazione; serve uno scambio perché $\neg A$ sia in coda. Il lato destro ora è vuoto: le ipotesi sono contraddittorie. Porto $\neg(A\land B)$ in testa e con $\neg$s la sposto a destra, dove diventa $A\land B$. Con $\land$d apro due rami, $A,B\Rightarrow A$ e $A,B\Rightarrow B$, che si chiudono con gli assiomi, un indebolimento e uno scambio."
>
> Per la formula $\Rightarrow\neg(A\land B)\to\neg A\lor\neg B$ (versione del libro) si aggiunge un $\to$d in fondo.

## Svolto nella nota di teoria
- **Agg. 2** $\Rightarrow(A\to(B\to C))\to(B\to(A\to C))$ → [[05 - Calcolo PK (Sequenti)|PK]], §5.3

## Da fare
- [ ] Agg. **1, 3, 5, 8** (solo implicazione e congiunzione).
- [ ] Agg. **9, 10, 11** (disgiunzione).
- [ ] **De Morgan 1** (libro p. 143): $\Rightarrow\neg A\land\neg B\to\neg(A\lor B)$.
- [ ] Rifare l'**Es. 4** spiegandolo a voce, senza leggere.
