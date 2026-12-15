---
tags: [IS_L, logica, calcoli, PK]
fonti: "Percorsi di logica §3.12-3.12.1 (pp. 139-145); Dispensa Calcoli (Teor. 1, Def. 2-4, Teor. 5); Esercizi aggiuntivi; Possibili domande d'esame"
---
# Calcolo PK: il calcolo dei sequenti

> [!abstract] In una riga
> PK lavora con **sequenti** $\Gamma\Rightarrow\Delta$, letti come "dalla congiunzione delle formule di $\Gamma$ si deriva la disgiunzione delle formule di $\Delta$". Ha un solo assioma, $p\Rightarrow p$, e regole che **introducono** i connettivi a **sinistra** (s) o a **destra** (d) del $\Rightarrow$: non ci sono regole di eliminazione. Per questo la ricerca di una dimostrazione è quasi **meccanica**: si smontano le formule dal basso verso l'alto finché restano solo variabili.

Parte della [[00 - Indice|scaletta]], punto 1.3. Prima: [[01 - Calcolo ND (Deduzione Naturale)|ND]], [[03 - Calcolo HK (Hilbert)|HK]].

---

## 0. Cosa è in programma

- **Libro:** §3.12 fino al §3.12.1 compreso, cioè la presentazione di PK e gli esempi di dimostrazione (pp. 139-145). Il §3.12.2 (proprietà della sottoformula, sequenti validi) è escluso.
- **Dispensa *Calcoli*:**
  - **Teorema 1** (eliminazione dell'identità) → §6;
  - **Definizioni 2, 3, 4 e Teorema 5** (equivalenza tra ND e PK), che sostituiscono il §3.13 del libro → §7.

**Domande d'esame su PK** (dal file *Possibili domande*):
1. *"Come si interpreta una sequenza nel calcolo PK?"* (PL 139-140) → §1. Va sottolineata la **diversa interpretazione della virgola** a destra e a sinistra, usando i termini **antecedente** e **conseguente**.
2. *"Quali sono le regole del calcolo PK?"* (PL 140-142) → §2, §3. Per ogni regola va data l'**interpretazione intuitiva**, usando i termini **formula principale**, **formula ausiliaria**, **contesto**.
3. *"Costruisca una dimostrazione di $\neg(A\land B)\Rightarrow\neg A\lor\neg B$ nel calcolo PK"* (PL 138-145) → §5.1. Conta il **processo** più del prodotto.
4. *"Dimostri l'equivalenza tra ND e PK"* (Dispensa Calcoli) → §7.

Inoltre gli *Esercizi aggiuntivi* si possono svolgere anche in PK → §8.

---

## 1. Sequenti e loro interpretazione

Un **sequente** è un'espressione
$$
\Gamma\Rightarrow\Delta
$$
dove $\Gamma$ e $\Delta$ sono **sequenze finite** di formule, eventualmente vuote. Se $\Gamma=(A_1,\dots,A_n)$ e $\Delta=(B_1,\dots,B_m)$ si scrive $A_1,\dots,A_n\Rightarrow B_1,\dots,B_m$.

- $\Gamma$ (a sinistra) è l'**antecedente**, $\Delta$ (a destra) il **conseguente**.
- Se entrambi sono vuoti si scrive solo $\Rightarrow$: è il **sequente vuoto**.
- Sono **sequenze**, non insiemi: contano l'**ordine** e le **ripetizioni**. Per questo servono le regole di scambio e contrazione (§2.1).

> [!important] Interpretazione (risposta modello)
> $A_1,\dots,A_n\Rightarrow B_1,\dots,B_m$ si legge: **dalla congiunzione** $A_1\land\dots\land A_n$ delle formule dell'antecedente **si deriva la disgiunzione** $B_1\lor\dots\lor B_m$ delle formule del conseguente (nel senso di ND).
> - la **virgola a sinistra** vale "**e**": devono valere tutte le ipotesi;
> - la **virgola a destra** vale "**o**": basta che valga una delle conclusioni.

**Casi particolari:**

| Sequente | Significato |
|---|---|
| $\Rightarrow A$ | $A$ si deriva senza ipotesi: è un **teorema** |
| $\Gamma\Rightarrow$ | le ipotesi $\Gamma$ sono **contraddittorie** (la disgiunzione vuota è il falso) |
| $\Rightarrow$ | il sequente vuoto: dal vero si deriva il falso, quindi non è mai dimostrabile |

> [!tip] Perché la virgola a destra è una "o"
> Pensa a $A\Rightarrow B,C$: "se vale $A$, allora vale $B$ oppure vale $C$". E le regole lo confermano: $\lor$d trasforma $\Rightarrow A,B$ in $\Rightarrow A\lor B$, mentre $\land$s trasforma $A,B\Rightarrow$ in $A\land B\Rightarrow$.

### Derivazioni e dimostrazioni
- Una **derivazione** in PK è un **albero diadico finito** (ogni nodo ha al più due nodi sopra) in cui ogni nodo è un **sequente**.
- La **radice** (in basso) è ciò che si dimostra. Le **foglie** (in alto) sono **assiomi** oppure **assunzioni**.
- Una derivazione in cui ogni foglia è un assioma è una **dimostrazione**, e il sequente finale è **dimostrabile**: $\vdash_{PK}\Gamma\Rightarrow\Delta$.
- Se le foglie sono assiomi o sequenti di un insieme $S$: $S\vdash_{PK}s$.
- Come in ND, l'albero si disegna "capovolto": radice in basso, foglie in alto.

---

## 2. Le regole di PK

**Assioma** (Def. 12.199): $p\Rightarrow p$, dove $p$ è una **variabile proposizionale**.

> [!note] Solo variabili negli assiomi
> L'assioma vale solo per le formule **atomiche**. Che $A\Rightarrow A$ sia dimostrabile per **qualsiasi** formula $A$ è un teorema: il Teorema 1 della dispensa (§6). Per questo negli esercizi si può partire da foglie $A\Rightarrow A$ anche con $A$ composta.

### 2.1 Regole strutturali
Agiscono sulla **struttura** del sequente, non sui connettivi.

**Scambio** (sinistro e destro): l'ordine non conta.
$$
\dfrac{\Gamma,A,B,\Pi\Rightarrow\Delta}{\Gamma,B,A,\Pi\Rightarrow\Delta}\;\text{ss}
\qquad\qquad
\dfrac{\Gamma\Rightarrow\Delta,A,B,\Pi}{\Gamma\Rightarrow\Delta,B,A,\Pi}\;\text{sd}
$$

**Contrazione** (sinistra e destra): le ripetizioni non contano.
$$
\dfrac{A,A,\Gamma\Rightarrow\Delta}{A,\Gamma\Rightarrow\Delta}\;\text{cs}
\qquad\qquad
\dfrac{\Gamma\Rightarrow\Delta,A,A}{\Gamma\Rightarrow\Delta,A}\;\text{cd}
$$

**Indebolimento** (sinistro e destro): aggiungere un'ipotesi o un'alternativa non fa danni.
$$
\dfrac{\Gamma\Rightarrow\Delta}{A,\Gamma\Rightarrow\Delta}\;\text{is}
\qquad\qquad
\dfrac{\Gamma\Rightarrow\Delta}{\Gamma\Rightarrow\Delta,A}\;\text{id}
$$

**Cesura** (cut): se $\Gamma$ dà $A$ (o $\Delta$), e $A$ con $\Gamma$ dà $\Delta$, allora $\Gamma$ dà $\Delta$. $A$ è la **formula di taglio** e sparisce: è l'uso di un lemma.
$$
\dfrac{\Gamma\Rightarrow\Delta,A\qquad A,\Gamma\Rightarrow\Delta}{\Gamma\Rightarrow\Delta}\;\text{cut}
$$

### 2.2 Regole operazionali
Introducono un connettivo a **sinistra** (s) o a **destra** (d) del $\Rightarrow$.

| | Sinistra (s) | Destra (d) |
|---|---|---|
| $\neg$ | $\dfrac{\Gamma\Rightarrow\Delta,A}{\neg A,\Gamma\Rightarrow\Delta}$ | $\dfrac{A,\Gamma\Rightarrow\Delta}{\Gamma\Rightarrow\Delta,\neg A}$ |
| $\land$ | $\dfrac{A,B,\Gamma\Rightarrow\Delta}{A\land B,\Gamma\Rightarrow\Delta}$ | $\dfrac{\Gamma\Rightarrow\Delta,A\qquad\Gamma\Rightarrow\Delta,B}{\Gamma\Rightarrow\Delta,A\land B}$ |
| $\lor$ | $\dfrac{A,\Gamma\Rightarrow\Delta\qquad B,\Gamma\Rightarrow\Delta}{A\lor B,\Gamma\Rightarrow\Delta}$ | $\dfrac{\Gamma\Rightarrow\Delta,A,B}{\Gamma\Rightarrow\Delta,A\lor B}$ |
| $\to$ | $\dfrac{\Gamma\Rightarrow\Delta,A\qquad B,\Gamma\Rightarrow\Delta}{A\to B,\Gamma\Rightarrow\Delta}$ | $\dfrac{A,\Gamma\Rightarrow\Delta,B}{\Gamma\Rightarrow\Delta,A\to B}$ |

> [!warning] Dove stanno le formule
> Nelle regole così come sono scritte, la formula su cui si lavora sta **in testa all'antecedente** (a sinistra) o **in coda al conseguente** (a destra). Se non è in quella posizione, prima la si sposta con **ss** o **sd**. Le regole a due premesse hanno lo **stesso contesto** $\Gamma,\Delta$ in entrambe le premesse.

### 2.3 Interpretazione intuitiva (da saper dire)

| Regola | Intuizione |
|---|---|
| **$\neg$s** | se $\Gamma$ dà $\Delta$ oppure $A$, allora $\Gamma$ insieme a $\neg A$ dà $\Delta$: $A$ "passa a sinistra" negata |
| **$\neg$d** | se $\Gamma$ insieme ad $A$ dà $\Delta$, allora $\Gamma$ dà $\Delta$ oppure $\neg A$: $A$ "passa a destra" negata |
| **$\land$s** | la virgola a sinistra è già una "e": avere $A$ e $B$ come ipotesi equivale ad avere $A\land B$ |
| **$\land$d** | se $\Gamma$ dà ($\Delta$ o $A$) e dà ($\Delta$ o $B$), allora dà ($\Delta$ o $A\land B$) |
| **$\lor$s** | ragionamento per casi: se da $A$ segue $\Delta$ e da $B$ segue $\Delta$, allora da $A\lor B$ segue $\Delta$ |
| **$\lor$d** | la virgola a destra è già una "o": concludere $A$ o $B$ equivale a concludere $A\lor B$ |
| **$\to$s** | se $\Gamma$ dà $A$ (o $\Delta$), e $B$ con $\Gamma$ dà $\Delta$, allora $A\to B$ con $\Gamma$ dà $\Delta$: è il **modus ponens** |
| **$\to$d** | se assumendo $A$ ottengo $B$, allora ottengo $A\to B$: è il **$\to$I** di ND, o il teorema di deduzione di HK |

> [!tip] Il negato "attraversa" il $\Rightarrow$
> Le regole del $\neg$ si ricordano così: una formula cambia lato del $\Rightarrow$ e, attraversandolo, prende una negazione.

---

## 3. Terminologia

In ogni regola:
- **contesti:** le occorrenze di $\Gamma$, $\Delta$, $\Pi$, che passano dalle premesse alla conclusione senza cambiare;
- **formula principale:** la formula della **conclusione** che non fa parte dei contesti, cioè quella appena introdotta. Per esempio $A\land B$ in $\land$s;
- **formule ausiliarie:** le formule delle **premesse** che non fanno parte dei contesti, cioè i pezzi da cui si costruisce la principale. Per esempio $A$ e $B$ in $\land$s.

Esempio su $\to$d:
$$
\dfrac{\overbrace{A}^{\text{ausiliaria}},\underbrace{\Gamma}_{\text{contesto}}\Rightarrow\underbrace{\Delta}_{\text{contesto}},\overbrace{B}^{\text{ausiliaria}}}{\Gamma\Rightarrow\Delta,\underbrace{A\to B}_{\text{principale}}}
$$

Altri termini:
- **regole strutturali** (scambio, contrazione, indebolimento, cesura) e **operazionali** (quelle dei connettivi);
- **regole forti:** le operazionali e la cesura. **Deboli:** tutte le altre;
- le regole, come in ND e HK, sono **schemi**: ognuna rappresenta infinite regole con la stessa struttura.

> [!note] Differenza con ND (Oss. 12.200)
> In ND ogni connettivo ha regole di **introduzione** e di **eliminazione**. In PK ci sono **solo regole di introduzione**, a sinistra e a destra. Di conseguenza, a parte cut, ogni regola produce un **aumento** e mai una perdita di informazione: le formule delle premesse sono **sottoformule** di quelle della conclusione. È questo che rende meccanica la ricerca delle dimostrazioni.

---

## 4. Strategia per costruire una dimostrazione

Si lavora **dal basso verso l'alto**, partendo dal sequente da dimostrare. A differenza di ND, ogni passo è quasi obbligato.

1. **Scegli una formula non atomica**, a sinistra o a destra.
2. **Portala in posizione** con ss o sd: **in testa** all'antecedente se è a sinistra, **in coda** al conseguente se è a destra.
3. **Applica a ritroso la regola del suo connettivo principale:** la formula viene sostituita dai suoi pezzi, le ausiliarie.
4. **Ripeti** finché in ogni ramo restano solo variabili.
5. **Chiudi ogni ramo:** se una variabile $p$ compare **su entrambi i lati**, parti da $p\Rightarrow p$ e ricostruisci il sequente con **is, id, ss, sd**. Se nessuna variabile compare da entrambi i lati, il sequente non è dimostrabile.

> [!tip] Prima le regole a una premessa
> Applica prima le regole a **una** premessa ($\neg$s, $\neg$d, $\land$s, $\lor$d, $\to$d) e solo dopo quelle che **ramificano** ($\land$d, $\lor$s, $\to$s). L'albero viene più piccolo. In PK l'ordine non cambia il risultato, solo la lunghezza.

> [!info] Abbreviare i passaggi strutturali
> Nella dispensa *Calcoli* più passaggi strutturali consecutivi vengono scritti in **una sola riga**, con le etichette elencate: ad esempio "(is; ss)". Anche il libro a volte li salta. Se non sei sicuro di cosa accetta il docente, **scrivili tutti**: non è mai sbagliato.

---

## 5. Esempi svolti

Gli alberi seguono le regole **alla lettera**. Dove il libro salta dei passaggi è indicato.

### 5.1 Domanda d'esame: $\neg(A\land B)\Rightarrow\neg A\lor\neg B$ (De Morgan 2)
*Libro p. 144: lì l'albero arriva a $\Rightarrow\neg(A\land B)\to\neg A\lor\neg B$ con un $\to$d finale.*

**Ragionamento a ritroso:**
1. A destra c'è $\neg A\lor\neg B$: **$\lor$d** a una premessa, che lascia $\neg(A\land B)\Rightarrow\neg A,\neg B$.
2. A destra ci sono due negazioni, $\neg B$ in coda: **$\neg$d** sposta $B$ a sinistra. Poi **sd** porta $\neg A$ in coda e un altro **$\neg$d** sposta $A$ a sinistra.
3. Resta $B,A,\neg(A\land B)\Rightarrow$ (vuoto a destra). Porto $\neg(A\land B)$ in testa con **ss** e applico **$\neg$s**, che la sposta a destra senza negazione: $B,A\Rightarrow A\land B$.
4. A destra c'è una congiunzione: **$\land$d**, due rami, $A,B\Rightarrow A$ e $A,B\Rightarrow B$, chiusi con assiomi e indebolimenti.

$$
\begin{prooftree}
\AxiomC{$A\Rightarrow A$}
\RightLabel{is}
\UnaryInfC{$B,A\Rightarrow A$}
\RightLabel{ss}
\UnaryInfC{$A,B\Rightarrow A$}
\AxiomC{$B\Rightarrow B$}
\RightLabel{is}
\UnaryInfC{$A,B\Rightarrow B$}
\RightLabel{$\land$d}
\BinaryInfC{$A,B\Rightarrow A\land B$}
\RightLabel{ss}
\UnaryInfC{$B,A\Rightarrow A\land B$}
\RightLabel{$\neg$s}
\UnaryInfC{$\neg(A\land B),B,A\Rightarrow$}
\RightLabel{ss}
\UnaryInfC{$B,\neg(A\land B),A\Rightarrow$}
\RightLabel{ss}
\UnaryInfC{$B,A,\neg(A\land B)\Rightarrow$}
\RightLabel{$\neg$d}
\UnaryInfC{$A,\neg(A\land B)\Rightarrow\neg B$}
\RightLabel{$\neg$d}
\UnaryInfC{$\neg(A\land B)\Rightarrow\neg B,\neg A$}
\RightLabel{sd}
\UnaryInfC{$\neg(A\land B)\Rightarrow\neg A,\neg B$}
\RightLabel{$\lor$d}
\UnaryInfC{$\neg(A\land B)\Rightarrow\neg A\lor\neg B$}
\end{prooftree}
$$

> [!warning] Differenza con il libro
> Il secondo $\neg$d, secondo la regola, mette $\neg A$ **in coda**: si ottiene $\neg(A\land B)\Rightarrow\neg B,\neg A$. Per avere $\neg A,\neg B$ nell'ordine giusto per $\lor$d serve uno **sd**, che il libro omette. Per la formula $\Rightarrow\neg(A\land B)\to\neg A\lor\neg B$ si aggiunge in fondo un $\to$d.

> [!example] Spiegazione a voce (sintesi)
> "Lavoro dal basso. A destra ho una disgiunzione: con $\lor$d la trasformo in due formule separate dalla virgola, che a destra vale 'o'. Poi con $\neg$d sposto $B$ e $A$ a sinistra togliendo la negazione, con uno scambio per avere $\neg A$ in coda. Rimane $\neg(A\land B)$ a sinistra: la porto in testa e con $\neg$s la sposto a destra, dove diventa $A\land B$. A destra ho una congiunzione, quindi $\land$d apre due rami, $A,B\Rightarrow A$ e $A,B\Rightarrow B$, che si ottengono dagli assiomi con indebolimento e scambio."

### 5.2 Esempi del libro (§3.12.1)

**Ex falso quodlibet**, $A\land\neg A\Rightarrow$:
$$
\begin{prooftree}
\AxiomC{$A\Rightarrow A$}
\RightLabel{$\neg$s}
\UnaryInfC{$\neg A,A\Rightarrow$}
\RightLabel{ss}
\UnaryInfC{$A,\neg A\Rightarrow$}
\RightLabel{$\land$s}
\UnaryInfC{$A\land\neg A\Rightarrow$}
\end{prooftree}
$$

**A fortiori**, $\Rightarrow A\to(B\to A)$ (è A1 di HK):
$$
\begin{prooftree}
\AxiomC{$A\Rightarrow A$}
\RightLabel{is}
\UnaryInfC{$B,A\Rightarrow A$}
\RightLabel{$\to$d}
\UnaryInfC{$A\Rightarrow B\to A$}
\RightLabel{$\to$d}
\UnaryInfC{$\Rightarrow A\to(B\to A)$}
\end{prooftree}
$$
L'indebolimento con $B$ corrisponde alla **chiusura vacua** in ND.

**Modus ponens**, $\Rightarrow(A\to B)\land A\to B$. Il libro scrive $\to$s direttamente su $A\Rightarrow A$ e $B\Rightarrow B$. Con la regola alla lettera i contesti devono coincidere, quindi servono prima degli indebolimenti:
$$
\begin{prooftree}
\AxiomC{$A\Rightarrow A$}
\RightLabel{id}
\UnaryInfC{$A\Rightarrow A,B$}
\RightLabel{sd}
\UnaryInfC{$A\Rightarrow B,A$}
\AxiomC{$B\Rightarrow B$}
\RightLabel{is}
\UnaryInfC{$A,B\Rightarrow B$}
\RightLabel{ss}
\UnaryInfC{$B,A\Rightarrow B$}
\RightLabel{$\to$s}
\BinaryInfC{$A\to B,A\Rightarrow B$}
\RightLabel{$\land$s}
\UnaryInfC{$(A\to B)\land A\Rightarrow B$}
\RightLabel{$\to$d}
\UnaryInfC{$\Rightarrow(A\to B)\land A\to B$}
\end{prooftree}
$$
Nel $\to$s: $\Gamma=A$, $\Delta=B$; premessa sinistra $\Gamma\Rightarrow\Delta,A$, cioè $A\Rightarrow B,A$; premessa destra $B,\Gamma\Rightarrow\Delta$, cioè $B,A\Rightarrow B$.

**Idempotenza della congiunzione**, $\Rightarrow A\land A\to A$:
$$
\begin{prooftree}
\AxiomC{$A\Rightarrow A$}
\RightLabel{is}
\UnaryInfC{$A,A\Rightarrow A$}
\RightLabel{$\land$s}
\UnaryInfC{$A\land A\Rightarrow A$}
\RightLabel{$\to$d}
\UnaryInfC{$\Rightarrow A\land A\to A$}
\end{prooftree}
$$

Il libro dimostra anche **De Morgan 1**, $\Rightarrow\neg A\land\neg B\to\neg(A\lor B)$ (p. 143). È un buon esercizio da rifare (§8).

### 5.3 Esercizio aggiuntivo 2: $\Rightarrow(A\to(B\to C))\to(B\to(A\to C))$
*È la stessa formula della domanda d'esame su ND, qui in PK.*

**Ragionamento a ritroso:**
1. Tre $\to$d (una premessa ciascuno): gli antecedenti passano a sinistra, resta $A,B,A\to(B\to C)\Rightarrow C$.
2. Porto $A\to(B\to C)$ in testa con due ss, poi **$\to$s**: ramo sinistro $A,B\Rightarrow A$ (a destra va $A$), ramo destro $B\to C,A,B\Rightarrow C$.
3. Ancora **$\to$s** su $B\to C$: rami $A,B\Rightarrow B$ e $C,A,B\Rightarrow C$.
4. Tutte le foglie hanno una variabile su entrambi i lati: si chiudono con assioma, is e ss.

$$
\begin{prooftree}
\AxiomC{$A\Rightarrow A$}
\RightLabel{is}
\UnaryInfC{$B,A\Rightarrow A$}
\RightLabel{ss}
\UnaryInfC{$A,B\Rightarrow A$}
\AxiomC{$B\Rightarrow B$}
\RightLabel{is}
\UnaryInfC{$A,B\Rightarrow B$}
\AxiomC{$C\Rightarrow C$}
\RightLabel{is}
\UnaryInfC{$B,C\Rightarrow C$}
\RightLabel{ss}
\UnaryInfC{$C,B\Rightarrow C$}
\RightLabel{is}
\UnaryInfC{$A,C,B\Rightarrow C$}
\RightLabel{ss}
\UnaryInfC{$C,A,B\Rightarrow C$}
\RightLabel{$\to$s}
\BinaryInfC{$B\to C,A,B\Rightarrow C$}
\RightLabel{$\to$s}
\BinaryInfC{$A\to(B\to C),A,B\Rightarrow C$}
\RightLabel{ss}
\UnaryInfC{$A,A\to(B\to C),B\Rightarrow C$}
\RightLabel{ss}
\UnaryInfC{$A,B,A\to(B\to C)\Rightarrow C$}
\RightLabel{$\to$d}
\UnaryInfC{$B,A\to(B\to C)\Rightarrow A\to C$}
\RightLabel{$\to$d}
\UnaryInfC{$A\to(B\to C)\Rightarrow B\to(A\to C)$}
\RightLabel{$\to$d}
\UnaryInfC{$\Rightarrow(A\to(B\to C))\to(B\to(A\to C))$}
\end{prooftree}
$$

> [!note] Confronto con ND
> In ND bisognava capire **quali** ipotesi usare e in che ordine. In PK le scelte sono solo di ordine: smontando tutto si arriva comunque alle foglie. I tre $\to$d corrispondono ai tre $\to$I, i due $\to$s ai due $\to$E.

---

## 6. Teorema 1: eliminazione dell'identità (dispensa Calcoli)

> [!important] Enunciato
> Per ogni formula $\alpha$: $\vdash_{PK}\alpha\Rightarrow\alpha$.

Serve perché l'assioma vale solo per le **variabili**. Il teorema dice che $\alpha\Rightarrow\alpha$ è comunque dimostrabile per qualsiasi formula.

**Dimostrazione.** Per **induzione sul numero $n$ di connettivi** di $\alpha$.

**Base ($n=0$).** $\alpha$ non ha connettivi, quindi è una variabile $p$, e $p\Rightarrow p$ è un assioma.

**Passo induttivo ($n=m+1$).** Ipotesi di induzione: $\vdash_{PK}\beta\Rightarrow\beta$ per ogni formula $\beta$ con al massimo $m$ connettivi. Sia $\alpha$ con $m+1$ connettivi. Distinguo i casi secondo il connettivo principale. Le sottoformule immediate hanno al massimo $m$ connettivi, quindi per esse vale l'ipotesi di induzione: le loro dimostrazioni sono indicate con $\mathcal D$, $\mathcal D_1$, $\mathcal D_2$.

**Caso $\alpha=\neg\beta$:**
$$
\begin{prooftree}
\AxiomC{$\mathcal D$}
\noLine
\UnaryInfC{$\beta\Rightarrow\beta$}
\RightLabel{$\neg$d}
\UnaryInfC{$\Rightarrow\beta,\neg\beta$}
\RightLabel{sd}
\UnaryInfC{$\Rightarrow\neg\beta,\beta$}
\RightLabel{$\neg$s}
\UnaryInfC{$\neg\beta\Rightarrow\neg\beta$}
\end{prooftree}
$$

**Caso $\alpha=\beta\land\gamma$:**
$$
\begin{prooftree}
\AxiomC{$\mathcal D_1$}
\noLine
\UnaryInfC{$\beta\Rightarrow\beta$}
\RightLabel{is}
\UnaryInfC{$\gamma,\beta\Rightarrow\beta$}
\RightLabel{ss}
\UnaryInfC{$\beta,\gamma\Rightarrow\beta$}
\AxiomC{$\mathcal D_2$}
\noLine
\UnaryInfC{$\gamma\Rightarrow\gamma$}
\RightLabel{is}
\UnaryInfC{$\beta,\gamma\Rightarrow\gamma$}
\RightLabel{$\land$d}
\BinaryInfC{$\beta,\gamma\Rightarrow\beta\land\gamma$}
\RightLabel{$\land$s}
\UnaryInfC{$\beta\land\gamma\Rightarrow\beta\land\gamma$}
\end{prooftree}
$$

**Caso $\alpha=\beta\lor\gamma$:**
$$
\begin{prooftree}
\AxiomC{$\mathcal D_1$}
\noLine
\UnaryInfC{$\beta\Rightarrow\beta$}
\RightLabel{id}
\UnaryInfC{$\beta\Rightarrow\beta,\gamma$}
\AxiomC{$\mathcal D_2$}
\noLine
\UnaryInfC{$\gamma\Rightarrow\gamma$}
\RightLabel{id}
\UnaryInfC{$\gamma\Rightarrow\gamma,\beta$}
\RightLabel{sd}
\UnaryInfC{$\gamma\Rightarrow\beta,\gamma$}
\RightLabel{$\lor$s}
\BinaryInfC{$\beta\lor\gamma\Rightarrow\beta,\gamma$}
\RightLabel{$\lor$d}
\UnaryInfC{$\beta\lor\gamma\Rightarrow\beta\lor\gamma$}
\end{prooftree}
$$

**Caso $\alpha=\beta\to\gamma$:**
$$
\begin{prooftree}
\AxiomC{$\mathcal D_1$}
\noLine
\UnaryInfC{$\beta\Rightarrow\beta$}
\RightLabel{id}
\UnaryInfC{$\beta\Rightarrow\beta,\gamma$}
\RightLabel{sd}
\UnaryInfC{$\beta\Rightarrow\gamma,\beta$}
\AxiomC{$\mathcal D_2$}
\noLine
\UnaryInfC{$\gamma\Rightarrow\gamma$}
\RightLabel{is}
\UnaryInfC{$\beta,\gamma\Rightarrow\gamma$}
\RightLabel{ss}
\UnaryInfC{$\gamma,\beta\Rightarrow\gamma$}
\RightLabel{$\to$s}
\BinaryInfC{$\beta\to\gamma,\beta\Rightarrow\gamma$}
\RightLabel{ss}
\UnaryInfC{$\beta,\beta\to\gamma\Rightarrow\gamma$}
\RightLabel{$\to$d}
\UnaryInfC{$\beta\to\gamma\Rightarrow\beta\to\gamma$}
\end{prooftree}
$$

In tutti i casi $\vdash_{PK}\alpha\Rightarrow\alpha$. $\blacksquare$

> [!tip] Come ricordarla
> In ogni caso si fa la stessa cosa: si prende la dimostrazione per le sottoformule, si sistemano i contesti con indebolimenti e scambi, poi si applicano le **due regole del connettivo**, una a sinistra e una a destra. L'ordine: **prima quella a due premesse**, che unisce i due rami ($\land$d, $\lor$s, $\to$s), **poi quella a una premessa** ($\land$s, $\lor$d, $\to$d). Per $\neg$ entrambe hanno una premessa: prima $\neg$d, poi $\neg$s.

---

## 7. Equivalenza tra ND e PK (dispensa Calcoli, Teor. 5)

### 7.1 Definizioni preliminari

**Def. 2, successione.** Sia $X$ un insieme non vuoto. Una **successione di lunghezza $n$ su $X$** è una funzione $\sigma$ con dominio $[1,\dots,n]$ (gli interi da 1 a $n$) e codominio $X$. Si scrive $\langle\sigma(1),\dots,\sigma(n)\rangle$. Una **successione finita** è una successione di lunghezza $n$ per qualche intero positivo $n$.
- Esempio: $\sigma(1)=\sigma(2)=\sigma(5)=a$, $\sigma(3)=b$, $\sigma(4)=\sigma(6)=c$ dà $\langle a,a,b,c,a,c\rangle$.

**Def. 3, supporto.** L'**insieme supporto** di $\sigma$ è
$$
|\sigma|=\{x\in X:\ x=\sigma(m)\text{ per qualche }m\le n\}
$$
cioè l'insieme degli elementi che compaiono in $\sigma$, dimenticando **ordine** e **ripetizioni**.
- Esempio: $\sigma=\langle p,\ p\lor q,\ r,\ p\to q,\ p\lor q,\ p\lor q,\ r\rangle$ ha supporto $|\sigma|=\{p,\ p\to q,\ p\lor q,\ r\}$.

**Def. 4, $Y$-successione.** Sia $Y=\{a_1,\dots,a_n\}$ un sottoinsieme finito di $X$. Una **$Y$-successione** $\Gamma_Y$ è una successione di lunghezza $n$ su $X$ che elenca gli elementi di $Y$ **una volta ciascuno, in un ordine qualsiasi**: $\Gamma_Y=\langle a_{\pi(1)},\dots,a_{\pi(n)}\rangle$ per qualche permutazione $\pi$.
- Esempio: per $Y=\{p,\ p\to q,\ p\lor q,\ r\}$, $\langle p\to q,\ p,\ r,\ p\lor q\rangle$ è una $Y$-successione.

> [!note] Perché servono
> In ND le assunzioni formano un **insieme**, in PK l'antecedente è una **sequenza**. Supporto e $Y$-successione sono i due modi di passare dall'una all'altro: da sequenza a insieme si prende il **supporto**, da insieme a sequenza una **$Y$-successione**.

### 7.2 Enunciato

> [!important] Teorema 5
> 1. Sia $Y$ un sottoinsieme finito di $FOR$ e $\varphi$ una formula. Se $Y\vdash_{ND}\varphi$, allora $\vdash_{PK}\Gamma_Y\Rightarrow\varphi$ per **ogni** $Y$-successione $\Gamma_Y$.
> 2. Sia $\Gamma$ una successione finita di formule e $\varphi$ una formula. Se $\vdash_{PK}\Gamma\Rightarrow\varphi$, allora $|\Gamma|\vdash_{ND}\varphi$.

Si considerano solo sequenti con **una formula a destra**, perché le derivazioni ND hanno una sola conclusione.

### 7.3 Dimostrazione di (1): da ND a PK
Sia $Y\vdash_{ND}\varphi$: esiste una derivazione ad albero $\mathcal D$ di $\varphi$ con assunzioni aperte in $Y$. **Induzione sul numero $n$ di vertici di $\mathcal D$.** Il minimo è 1, non 0, perché ogni albero ha almeno un vertice.

**Base ($n=1$).** L'unico vertice è insieme radice e foglia. Come radice è etichettato da $\varphi$; come foglia è un'assunzione aperta, quindi $\varphi\in Y$. Per il Teorema 1, $\vdash_{PK}\varphi\Rightarrow\varphi$. Con **is** e **ss** aggiungo e riordino le altre formule di $Y$ e ottengo qualsiasi $Y$-successione: $\vdash_{PK}\Gamma_Y\Rightarrow\varphi$.

**Passo ($n=m+1$).** Ipotesi di induzione: il teorema vale per derivazioni con al massimo $m$ vertici. Se $\varphi$ è un'assunzione si procede come nella base. Altrimenti $\varphi$ è la conclusione di una regola: un caso per ogni regola di ND. La dispensa tratta **$\land$I, $\land$E(a), $\to$I**.

- **$\land$I**, $\varphi=\psi\land\chi$ dalle derivazioni $\mathcal D_1$ di $\psi$ e $\mathcal D_2$ di $\chi$. Ognuna ha al massimo $m$ vertici e le sue assunzioni aperte stanno in $Y$. Per ipotesi di induzione (ed eventualmente is, ss) $\vdash_{PK}\Gamma_Y\Rightarrow\psi$ e $\vdash_{PK}\Gamma_Y\Rightarrow\chi$. Con **$\land$d**: $\vdash_{PK}\Gamma_Y\Rightarrow\psi\land\chi$.

- **$\land$E(a)**, $\varphi=\psi$ dalla derivazione $\mathcal D_1$ di $\psi\land\chi$, che ha $m$ vertici e le stesse assunzioni aperte. Per ipotesi di induzione $\vdash_{PK}\Gamma_Y\Rightarrow\psi\land\chi$. Inoltre da $\psi\Rightarrow\psi$ (Teorema 1) con is, ss e $\land$s si ottiene $\psi\land\chi\Rightarrow\psi$. Con **cut**:
$$
\dfrac{\Gamma_Y\Rightarrow\psi\land\chi\qquad\psi\land\chi\Rightarrow\psi}{\Gamma_Y\Rightarrow\psi}\;\text{cut}
$$
  A rigore cut vuole gli **stessi contesti** nelle due premesse ($\Gamma\Rightarrow\Delta,A$ e $A,\Gamma\Rightarrow\Delta$, con $\Gamma=\Gamma_Y$, $\Delta=\psi$, $A=\psi\land\chi$). Quindi la premessa sinistra va portata a $\Gamma_Y\Rightarrow\psi,\psi\land\chi$ (id, sd) e la destra a $\psi\land\chi,\Gamma_Y\Rightarrow\psi$ (is, ss). La dispensa lo sottintende.

- **$\to$I**, $\varphi=\psi\to\chi$ da una derivazione $\mathcal D_1$ di $\chi$ in cui $\psi$ è un'assunzione (per semplicità, tutte le occorrenze di $\psi$ vengono chiuse da questo $\to$I). $\mathcal D_1$ ha $m$ vertici e assunzioni aperte $Y\cup\{\psi\}$. Per ipotesi di induzione $\vdash_{PK}\psi,\Gamma_Y\Rightarrow\chi$. Con **$\to$d**: $\vdash_{PK}\Gamma_Y\Rightarrow\psi\to\chi$.

### 7.4 Dimostrazione di (2): da PK a ND
Sia $\vdash_{PK}\Gamma\Rightarrow\varphi$: esiste una dimostrazione ad albero $\mathcal D$. **Induzione sul numero $n$ di vertici di $\mathcal D$** (minimo 1).

**Base ($n=1$).** L'unico vertice è radice e foglia, quindi $\Gamma\Rightarrow\varphi$ è un **assioma**: $\Gamma$ consiste solo di $\varphi$ e $|\Gamma|=\{\varphi\}$. In ND la sola foglia $\varphi$ è una derivazione di $\varphi$ dall'assunzione aperta $\varphi$. Quindi $|\Gamma|\vdash_{ND}\varphi$.

**Passo ($n=m+1$).** Ipotesi di induzione: il teorema vale per dimostrazioni con al massimo $m$ vertici. $\Gamma\Rightarrow\varphi$ è la conclusione di una regola: un caso per ogni regola di PK. La dispensa tratta **$\land$s e $\to$d**.

- **$\land$s**, $\Gamma=\psi\land\chi,\Pi$, ottenuto dalla premessa $\psi,\chi,\Pi\Rightarrow\varphi$ (dimostrazione con $m$ vertici). Per ipotesi di induzione $|\psi,\chi,\Pi|\vdash_{ND}\varphi$: c'è una derivazione $\mathcal D$ di $\varphi$ con assunzioni aperte $\psi,\chi,\Pi$. Sostituisco ogni foglia $\psi$ con $\psi\land\chi$ seguita da $\land$E(a), e ogni foglia $\chi$ con $\psi\land\chi$ seguita da $\land$E(b):
$$
\begin{prooftree}
\AxiomC{$\psi\land\chi$}
\RightLabel{$\land$E(a)}
\UnaryInfC{$\psi$}
\AxiomC{$\psi\land\chi$}
\RightLabel{$\land$E(b)}
\UnaryInfC{$\chi$}
\AxiomC{$\Pi$}
\noLine
\TrinaryInfC{$\mathcal D$}
\noLine
\UnaryInfC{$\varphi$}
\end{prooftree}
$$
  Ora le assunzioni aperte sono $\psi\land\chi,\Pi$, quindi $|\psi\land\chi,\Pi|\vdash_{ND}\varphi$, cioè $|\Gamma|\vdash_{ND}\varphi$.

- **$\to$d**, $\varphi=\psi\to\chi$, ottenuto dalla premessa $\psi,\Gamma\Rightarrow\chi$ (con $m$ vertici). Per ipotesi di induzione $|\psi,\Gamma|\vdash_{ND}\chi$: c'è una derivazione $\mathcal D$ di $\chi$ dalle assunzioni aperte $\psi,\Gamma$. Applico **$\to$I** chiudendo tutte le occorrenze di $\psi$:
$$
\begin{prooftree}
\AxiomC{$[\psi]^1$}
\noLine
\UnaryInfC{$\mathcal D$}
\noLine
\UnaryInfC{$\chi$}
\RightLabel{$\to$I, 1}
\UnaryInfC{$\psi\to\chi$}
\end{prooftree}
$$
  Quindi $|\Gamma|\vdash_{ND}\psi\to\chi$. $\blacksquare$

> [!tip] Corrispondenze da ricordare
> | ND | PK |
> |---|---|
> | assunzione | assioma (Teor. 1) + is, ss |
> | $\land$I | $\land$d |
> | $\land$E | $\land$s + cut |
> | $\to$I | $\to$d |
>
> **Le regole d'introduzione di ND corrispondono alle regole a destra di PK.** Quelle di eliminazione invece richiedono la regola a sinistra più una cesura. Nell'altra direzione, una regola a sinistra di PK diventa un'**eliminazione** in ND, innestata sopra le assunzioni.

---

## 8. Esercizi

### Esercizi aggiuntivi (versione PK, con $A,B,C$)
Già svolto: **2** (§5.3).

- **1.** $\Rightarrow(A\to B)\to((A\to C)\to(B\to(A\to C)))$
- **3.** $\Rightarrow((A\to B)\to(A\to C))\to(A\to(B\to C))$
- **4.** $\Rightarrow(A\to C)\to(A\to(B\to C))$
- **5.** $\Rightarrow((A\to B)\to(B\to A))\to(B\to A)$
- **6.** $\Rightarrow(A\to B)\to(A\land C\to B\land C)$
- **7.** $\Rightarrow(A\to B)\to(A\lor C\to B\lor C)$
- **8.** $\Rightarrow(A\to B\land C)\to(A\to B)\land(A\to C)$
- **9.** $\Rightarrow(A\to C)\lor(B\to C)\to(A\land B\to C)$
- **10.** $\Rightarrow(A\to B)\lor(A\to C)\to(A\to B\lor C)$
- **11.** $\Rightarrow A\lor(A\land B)\to A$

### Dal libro
- **De Morgan 1** (p. 143): $\Rightarrow\neg A\land\neg B\to\neg(A\lor B)$.
- **Es. 12.201** (p. 144), per esempio: 1. $(A\to B)\lor(B\to A)$; 10. $(A\to B)\to(\neg B\to\neg A)$; 12. $\neg\neg A\leftrightarrow A$.
- **Es. 12.202:** per ogni $A$ e ogni sequenza $\Gamma$, $\vdash_{PK}\Gamma,A\Rightarrow A$. *Suggerimento:* Teorema 1, poi indebolimenti e scambi.

> [!hint]- Suggerimenti
> - **4:** dopo i tre $\to$d, l'unica regola ramificante è un $\to$s su $A\to C$. $B$ resta a sinistra inutilizzata: va aggiunta con un **is** (in ND era la chiusura vacua).
> - **6:** dopo i $\to$d c'è $A\land C$ a sinistra: prima **$\land$s** (una premessa), poi $\land$d a destra.
> - **7 e 10:** a sinistra c'è una disgiunzione: **$\lor$s** apre i due casi, come $\lor$E in ND. A destra la disgiunzione si smonta con **$\lor$d** (una premessa): conviene farlo subito.
> - **1 (Es. 12.201):** $\lor$d, poi due $\to$d (con uno sd in mezzo). Arrivi a un sequente con $A$ e $B$ su entrambi i lati, che si chiude con $A\Rightarrow A$ e indebolimenti. In PK è facile perché a destra possono stare più formule; in ND servirebbe RAA.

---

## 9. ND, HK e PK a confronto

| | HK | ND | PK |
|---|---|---|---|
| Oggetti | formule | formule | **sequenti** $\Gamma\Rightarrow\Delta$ |
| Assiomi | 11 schemi | nessuno | $p\Rightarrow p$ |
| Regole | solo MP | introduzione ed eliminazione | introduzione a sinistra e a destra, più strutturali |
| Forma | sequenza | albero | albero |
| Assunzioni | elementi di $\Gamma$ | si chiudono | stanno nell'antecedente |
| Ricerca delle prove | difficile | guidata, ma non meccanica | quasi **meccanica** |

---

## 10. Errori comuni
- **Formula nella posizione sbagliata:** prima di applicare una regola la formula va in **testa** a sinistra o in **coda** a destra (con ss/sd).
- **Contesti diversi nelle regole a due premesse:** in $\land$d, $\lor$s, $\to$s e cut le premesse hanno lo **stesso** $\Gamma$ e $\Delta$. Uniformali con gli indebolimenti.
- **$\to$s al contrario:** l'antecedente $A$ va a **destra** nella premessa sinistra, il conseguente $B$ a **sinistra** nella premessa destra.
- **Usare $A\Rightarrow A$ come assioma per $A$ composta** senza saperlo giustificare: si giustifica con il Teorema 1.
- **Confondere la virgola:** a sinistra è "e", a destra è "o".

---

## 11. Autoverifica

> [!question]- Come si interpreta il sequente $A_1,\dots,A_n\Rightarrow B_1,\dots,B_m$?
> Dalla congiunzione delle formule dell'antecedente si deriva la disgiunzione delle formule del conseguente. La virgola a sinistra vale "e", quella a destra vale "o".

> [!question]- Cosa significano $\Rightarrow A$, $\Gamma\Rightarrow$ e $\Rightarrow$?
> $\Rightarrow A$: $A$ è un teorema. $\Gamma\Rightarrow$: le formule di $\Gamma$ sono contraddittorie. $\Rightarrow$: il sequente vuoto, che non è dimostrabile.

> [!question]- Cosa sono contesti, formula principale e formule ausiliarie?
> Contesti: le occorrenze di $\Gamma,\Delta,\Pi$, che restano invariate. Principale: la formula della conclusione che non è contesto (quella introdotta). Ausiliarie: le formule delle premesse che non sono contesto (i pezzi della principale).

> [!question]- Quali sono le regole strutturali e cosa esprimono?
> Scambio (l'ordine non conta), contrazione (le ripetizioni non contano), indebolimento (si possono aggiungere ipotesi o alternative), cesura (uso di un lemma, la formula di taglio sparisce).

> [!question]- Quali regole sono forti e quali deboli?
> Forti: le operazionali e la cesura. Deboli: le altre strutturali.

> [!question]- Differenza fondamentale tra le regole di PK e quelle di ND?
> ND ha introduzione ed eliminazione; PK solo introduzione, a sinistra e a destra. Quindi, a parte cut, le regole di PK non perdono mai informazione: le premesse contengono solo sottoformule della conclusione.

> [!question]- Perché serve il Teorema 1? Come si dimostra?
> Perché l'assioma è solo $p\Rightarrow p$ con $p$ variabile. Si dimostra $\vdash\alpha\Rightarrow\alpha$ per induzione sul numero di connettivi: base, $\alpha$ variabile; passo, un caso per connettivo, usando l'ipotesi sulle sottoformule e le due regole del connettivo.

> [!question]- Enuncia il Teorema 5 (equivalenza ND-PK).
> (1) Se $Y\vdash_{ND}\varphi$ allora $\vdash_{PK}\Gamma_Y\Rightarrow\varphi$ per ogni $Y$-successione $\Gamma_Y$. (2) Se $\vdash_{PK}\Gamma\Rightarrow\varphi$ allora $|\Gamma|\vdash_{ND}\varphi$. Entrambe per induzione sul numero di vertici dell'albero.

> [!question]- Cosa sono il supporto e una $Y$-successione?
> Supporto $|\sigma|$: l'insieme degli elementi che compaiono nella successione $\sigma$, senza ordine né ripetizioni. $Y$-successione: una successione che elenca gli elementi dell'insieme finito $Y$ una volta ciascuno, in un ordine qualsiasi.

> [!question]- Nella prova (1), come si traduce $\land$E(a)? E nella prova (2), come si traduce $\land$s?
> (1) Ipotesi induttiva $\Gamma_Y\Rightarrow\psi\land\chi$, più $\psi\land\chi\Rightarrow\psi$ (Teor. 1, is, ss, $\land$s), poi cut. (2) Nella derivazione ND data dall'ipotesi induttiva si sostituisce ogni foglia $\psi$ (o $\chi$) con $\psi\land\chi$ seguita da $\land$E(a) (o $\land$E(b)).
