---
tags: [IS_L, logica, calcoli, HK]
fonti: "Dispensa Completezza 2.0 §1.1 (pp. 1-4); Percorsi di logica §3.10 (pp. 116-117); Possibili domande d'esame"
---
# Calcolo HK: il calcolo alla Hilbert

> [!abstract] In una riga
> HK è un calcolo **con molti assiomi e una sola regola** (il modus ponens). Una dimostrazione è una **sequenza** di formule: ogni riga è un'**istanza di un assioma**, un'**assunzione**, oppure si ottiene con **MP** da due righe precedenti. È l'opposto di ND, che non ha assiomi e ha molte regole.

Parte della [[00 - Indice|scaletta]], punto 1.2. Prima: [[01 - Calcolo ND (Deduzione Naturale)|ND]].

> [!tip] Ripasso per l'esame
> Definizioni e dimostrazioni d'esame, riga per riga: [[04 - HK - Definizioni e dimostrazioni]].

---

## 0. Cosa è in programma

- **Fonte principale:** la dispensa *Completezza 2.0*, §1.1. Il programma consiglia di usarla **al posto** del §3.10 del libro.
- **Attenzione:** il libro presenta un calcolo diverso, **H**, con solo 3 assiomi e linguaggio $\{\neg,\to\}$ (Def. 10.165). Nel corso si usa **HK**, con 11 assiomi. Vedi §8.
- La semantica e la completezza (§1.2 e seguenti della dispensa) sono del **terzo modulo**: qui ci sono solo gli enunciati, in §7.

**Domanda d'esame su HK** (dal file *Possibili domande*):

> *"Le presento la seguente dimostrazione (già fatta) nel calcolo HK: mi spieghi cosa viene fatto in ciascun passaggio."*
> Risultato atteso: lo studente sa spiegare come è **giustificato** ciascun passaggio (assioma, modus ponens) e individuare l'**istanza di sostituzione** che produce ciascuna formula.

Quindi la competenza chiave è **leggere** una dimostrazione HK e riconoscere le istanze degli assiomi (§4). Costruirne di nuove (§5) è utile, ma secondario.

---

## 1. Il linguaggio $\mathcal L_0$

- **Simboli descrittivi:** le variabili proposizionali $p_1,p_2,\dots$
- **Simboli logici:** $\neg$ (unario), $\land,\lor,\to$ (binari).
- **Simboli ausiliari:** le parentesi.

**Formule** $FOR(\mathcal L_0)$, definite induttivamente:
1. ogni variabile $p_i$ è una formula;
2. se $\alpha,\beta$ sono formule, lo sono anche $\neg\alpha$, $\alpha\land\beta$, $\alpha\lor\beta$, $\alpha\to\beta$;
3. nient'altro è una formula.

> [!warning] Convenzione sulle parentesi (la dispensa la sottolinea)
> $\land$ e $\lor$ legano **più** di $\to$: $\alpha\land\beta\to\gamma$ si legge $(\alpha\land\beta)\to\gamma$, **non** $\alpha\land(\beta\to\gamma)$. Per esempio A5 termina con $\alpha\to\beta\land\gamma$, cioè $\alpha\to(\beta\land\gamma)$.

---

## 2. Assiomi e regola di HK

Gli assiomi sono dati come **schemi**: $\alpha,\beta,\gamma$ sono **metavariabili**, al cui posto si può mettere qualsiasi formula.

> [!tip] Lettere: greche negli schemi, latine negli esercizi
> In questa nota gli **schemi** degli assiomi usano $\alpha,\beta,\gamma$, come la dispensa, mentre le **formule concrete** usano $A,B,C$. Così non si confonde mai lo schema con l'istanza.

| | Assioma | Cosa dice | Gemello in ND |
|---|---|---|---|
| **A1** | $\alpha\to(\beta\to\alpha)$ | ciò che è vero resta vero sotto qualsiasi ipotesi | $\to$I vacuo |
| **A2** | $(\alpha\to(\beta\to\gamma))\to((\alpha\to\beta)\to(\alpha\to\gamma))$ | distribuzione dell'implicazione | $\to$E sotto ipotesi |
| **A3** | $\alpha\land\beta\to\alpha$ | da una congiunzione, il pezzo sinistro | $\land$E(a) |
| **A4** | $\alpha\land\beta\to\beta$ | da una congiunzione, il pezzo destro | $\land$E(b) |
| **A5** | $(\alpha\to\beta)\to((\alpha\to\gamma)\to(\alpha\to\beta\land\gamma))$ | se $\alpha$ dà $\beta$ e dà $\gamma$, dà $\beta\land\gamma$ | $\land$I |
| **A6** | $\alpha\to\alpha\lor\beta$ | introduzione a sinistra | $\lor$I(a) |
| **A7** | $\beta\to\alpha\lor\beta$ | introduzione a destra | $\lor$I(b) |
| **A8** | $(\alpha\to\gamma)\to((\beta\to\gamma)\to(\alpha\lor\beta\to\gamma))$ | ragionamento per casi | $\lor$E |
| **A9** | $(\alpha\to\beta)\to((\alpha\to\neg\beta)\to\neg\alpha)$ | se $\alpha$ porta a una contraddizione, $\neg\alpha$ | RAA(b) |
| **A10** | $\alpha\to(\neg\alpha\to\beta)$ | da una contraddizione segue tutto | EFQ |
| **A11** | $\neg\neg\alpha\to\alpha$ | doppia negazione | DN(a) |

**Unica regola, R1 (modus ponens):**
$$
\dfrac{\alpha\qquad\alpha\to\beta}{\beta}\;\text{R1}
$$

> [!note] Come memorizzarli
> Quasi ogni assioma è la **versione "formula"** di una regola di ND (ultima colonna). A1 e A2 sono proprio i teoremi ND che hai dimostrato: A1 è l'Es. 1 di [[02 - Esercizi ND]], A2 è l'esempio di chiusura multipla nella nota ND (§3). Gruppi:
> - **implicazione:** A1, A2;
> - **congiunzione:** A3, A4 (eliminazione), A5 (introduzione);
> - **disgiunzione:** A6, A7 (introduzione), A8 (eliminazione);
> - **negazione:** A9, A10, A11.

---

## 3. Definizioni (da saper enunciare)

- **Regola di inferenza:** un insieme di $n+1$ formule $\{\alpha_1,\dots,\alpha_n,\alpha_{n+1}\}$; le prime $n$ sono le **premesse**, l'ultima la **conclusione**. Si legge: "dalle assunzioni $\alpha_1,\dots,\alpha_n$ si può concludere $\alpha_{n+1}$". In HK ce n'è una sola, R1.
- **Istanza** di uno schema: la formula che si ottiene sostituendo a ogni metavariabile una formula di $FOR(\mathcal L_0)$.
  - la **stessa metavariabile** riceve **la stessa formula** in tutte le sue occorrenze;
  - metavariabili **diverse** possono ricevere formule uguali (ad esempio $\alpha:=A$, $\beta:=A$ in A1 dà $A\to(A\to A)$).
- **Dimostrazione** in HK: una successione finita $\alpha_1,\dots,\alpha_n$ in cui ogni $\alpha_i$
  - è un **assioma** (un'istanza di uno schema), oppure
  - si ottiene da formule **precedenti** con R1.
- **Teorema:** la formula finale di una dimostrazione. Si scrive $\vdash_{HK}\alpha$. Ogni assioma è un teorema: la dimostrazione è la sola riga dell'assioma.
- **Derivazione** di $\alpha$ da $\Gamma$ (le **assunzioni**): come una dimostrazione, ma ogni riga può essere anche un **elemento di $\Gamma$**. Si scrive $\Gamma\vdash_{HK}\alpha$. Formalizza il ragionamento *ex hypothesi*.
  - Una dimostrazione è una derivazione dall'insieme **vuoto** di assunzioni.

> [!info] Usare teoremi già dimostrati
> Una volta dimostrato un teorema (ad esempio T1: $\alpha\to\alpha$) lo si può citare come giustificazione di una riga. In senso stretto quella successione non è una dimostrazione, perché la riga non è né un assioma né ottenuta con R1. Si trasforma però in una dimostrazione **inserendo** al suo posto la dimostrazione del teorema citato.

### Come si scrive una dimostrazione
Tre colonne: numero di riga, formula, giustificazione.
- **Assioma:** si indica lo schema (A1, A2, ...). All'esame va saputa dire anche la **sostituzione**, per esempio "A1 con $\alpha:=A$, $\beta:=A\to A$".
- **R1, $i$, $j$:** la formula si ottiene con modus ponens dalle righe $i$ e $j$, una della forma $X$ e l'altra $X\to Y$. Nella dispensa l'ordine dei due numeri non è fisso.
- **assunzione:** solo nelle derivazioni, se la formula sta in $\Gamma$.
- **T1, T2, ...:** un teorema già dimostrato.

---

## 4. Leggere una dimostrazione (domanda d'esame)

### 4.1 Esempio della dispensa: T1, $\vdash A\to A$ (principio di identità)

| | Formula | Giustificazione | Sostituzione |
|---|---|---|---|
| 1 | $(A\to((A\to A)\to A))\to((A\to(A\to A))\to(A\to A))$ | A2 | $\alpha:=A,\ \beta:=A\to A,\ \gamma:=A$ |
| 2 | $A\to((A\to A)\to A)$ | A1 | $\alpha:=A,\ \beta:=A\to A$ |
| 3 | $(A\to(A\to A))\to(A\to A)$ | R1, 1, 2 | |
| 4 | $A\to(A\to A)$ | A1 | $\alpha:=A,\ \beta:=A$ |
| 5 | $A\to A$ | R1, 3, 4 | |

**Spiegazione a voce:**
- *Riga 1:* è un'istanza di A2. Lo schema è $(\alpha\to(\beta\to\gamma))\to((\alpha\to\beta)\to(\alpha\to\gamma))$; mettendo $A$ al posto di $\alpha$ e di $\gamma$ e $A\to A$ al posto di $\beta$ si ottiene la riga.
- *Riga 2:* istanza di A1 con $\alpha:=A$ e $\beta:=A\to A$. Nota che è esattamente l'**antecedente** della riga 1.
- *Riga 3:* modus ponens dalle righe 1 e 2: la 1 è "riga 2 $\to$ riga 3".
- *Riga 4:* istanza di A1 con $\alpha:=A$, $\beta:=A$. È l'antecedente della riga 3.
- *Riga 5:* modus ponens dalle righe 3 e 4.

### 4.2 Metodo per riconoscere un assioma

1. **Trova la $\to$ principale** della riga e dividi la formula in antecedente e conseguente.
2. **Confronta la forma** con le "impronte" degli assiomi:

| Assioma | Impronta da cercare |
|---|---|
| A1 | $X\to(Y\to X)$: l'**ultimo** pezzo è uguale al **primo** |
| A2 | $(X\to(Y\to Z))\to((X\to Y)\to(X\to Z))$: $X$ compare **tre volte** in testa a tre blocchi |
| A3 / A4 | $X\land Y\to X$ / $X\land Y\to Y$ |
| A5 | come A2 ma finisce con $X\to Y\land Z$ |
| A6 / A7 | $X\to X\lor Y$ / $Y\to X\lor Y$ |
| A8 | finisce con $X\lor Y\to Z$, e $Z$ compare tre volte |
| A9 | finisce con $\neg X$, e contiene $X\to\neg Y$ |
| A10 | $X\to(\neg X\to Y)$ |
| A11 | $\neg\neg X\to X$ |

3. **Assegna le metavariabili** leggendo da sinistra a destra.
4. **Verifica** che ogni occorrenza della stessa metavariabile riceva esattamente la stessa formula. Se non torna, prova un altro assioma.

**Per una riga ottenuta con R1:** la riga è $Y$, e prima ci sono due righe della forma $X$ e $X\to Y$. Un indizio pratico: in una dimostrazione HK, spesso la riga subito prima è proprio l'antecedente $X$.

> [!tip] Trucco per le righe lunghe: dai un nome ai pezzi
> Se una riga è troppo lunga, sostituisci i blocchi che si ripetono con lettere nuove $X,Y,Z$. La struttura diventa visibile.

### 4.3 Esempio della dispensa: T2, $\vdash (A\to(A\to B))\to(A\to B)$ (contrazione)

| | Formula | Giustificazione | Sostituzione |
|---|---|---|---|
| 1 | $(A\to(A\to B))\to((A\to A)\to(A\to B))$ | A2 | $\alpha:=A,\ \beta:=A,\ \gamma:=B$ |
| 2 | $A\to A$ | T1 | |
| 3 | $(A\to A)\to((A\to(A\to B))\to(A\to A))$ | A1 | $\alpha:=A\to A,\ \beta:=A\to(A\to B)$ |
| 4 | $(A\to(A\to B))\to(A\to A)$ | R1, 2, 3 | |
| 5 | $((A\to(A\to B))\to((A\to A)\to(A\to B)))$ $\to(((A\to(A\to B))\to(A\to A))\to((A\to(A\to B))\to(A\to B)))$ | A2 | $\alpha:=A\to(A\to B),\ \beta:=A\to A,\ \gamma:=A\to B$ |
| 6 | $((A\to(A\to B))\to(A\to A))\to((A\to(A\to B))\to(A\to B))$ | R1, 1, 5 | |
| 7 | $(A\to(A\to B))\to(A\to B)$ | R1, 4, 6 | |

**Riga 5 con il trucco dei nomi:** pongo $X:=A\to(A\to B)$, $Y:=A\to A$, $Z:=A\to B$. La riga diventa
$$
(X\to(Y\to Z))\to((X\to Y)\to(X\to Z))
$$
che è A2. Allo stesso modo la riga 1 è $X\to(Y\to Z)$, la 4 è $X\to Y$, la 6 è $(X\to Y)\to(X\to Z)$ e la 7 è $X\to Z$.

**Struttura di T2:** è lo schema "distribuzione" del §5.1 (P2), applicato a $X\to(Y\to Z)$ (riga 1) e $X\to Y$ (riga 4). La riga 4 a sua volta si ottiene per "indebolimento" (P1) da $A\to A$.

### 4.4 Esempio di derivazione (dispensa): $A\to B,\ B\to C,\ A\vdash_{HK} C$

| | Formula | Giustificazione |
|---|---|---|
| 1 | $A\to B$ | assunzione |
| 2 | $B\to C$ | assunzione |
| 3 | $A$ | assunzione |
| 4 | $B$ | R1, 1, 3 |
| 5 | $C$ | R1, 2, 4 |

---

## 5. Costruire una dimostrazione

In HK costruire dimostrazioni è **molto meno naturale** che in ND: non c'è una regola per connettivo da seguire. Aiutano tre cose: alcuni **schemi ricorrenti**, il **ragionamento a ritroso** e il **teorema di deduzione**.

### 5.1 Schemi ricorrenti (da riconoscere al volo)

**(P1) Indebolimento, con A1.** Da $Y$ ottengo $X\to Y$:

| | | |
|---|---|---|
| $i$ | $Y$ | (già ottenuta) |
| $i+1$ | $Y\to(X\to Y)$ | A1 [$\alpha:=Y,\ \beta:=X$] |
| $i+2$ | $X\to Y$ | R1, $i$, $i+1$ |

**(P2) Distribuzione, con A2.** Da $X\to(Y\to Z)$ e $X\to Y$ ottengo $X\to Z$:

| | | |
|---|---|---|
| $i$ | $X\to(Y\to Z)$ | (già ottenuta) |
| $j$ | $X\to Y$ | (già ottenuta) |
| $k$ | $(X\to(Y\to Z))\to((X\to Y)\to(X\to Z))$ | A2 [$\alpha:=X,\ \beta:=Y,\ \gamma:=Z$] |
| $k+1$ | $(X\to Y)\to(X\to Z)$ | R1, $i$, $k$ |
| $k+2$ | $X\to Z$ | R1, $j$, $k+1$ |

**(P3) Congiunzione, con A5.** Da $X\to Y$ e $X\to Z$ ottengo $X\to Y\land Z$: istanza di A5 più due R1.

**(P4) Casi, con A8.** Da $X\to Z$ e $Y\to Z$ ottengo $X\lor Y\to Z$: istanza di A8 più due R1.

> [!tip] La forma generale
> Gli assiomi A2, A5, A8, A9 hanno tutti la forma $P\to(Q\to R)$. Per ottenere $R$: scrivi l'istanza, poi ottieni $P$ e $Q$, poi due R1. È l'equivalente dell'uso di $\to$E a ritroso in ND.

### 5.2 Ragionamento a ritroso
1. **L'obiettivo è un'istanza di un assioma?** Allora la dimostrazione è una riga sola.
2. **Quale assioma ha come conseguente finale l'obiettivo?**
   - obiettivo $X\to Y\land Z$: A5;
   - obiettivo $X\lor Y\to Z$: A8;
   - obiettivo $X\to Z$, avendo $X\to(Y\to Z)$: A2;
   - obiettivo $X\to Y$, avendo $Y$: A1.
3. Gli **antecedenti** dell'istanza scelta diventano i nuovi obiettivi. Ripeti.
4. Alla fine scrivi tutto **dall'alto in basso** e chiudi con la catena di R1.

### 5.3 Teorema di deduzione (Teor. 1 della dispensa)

> [!important] Enunciato
> $\Gamma\cup\{\alpha\}\vdash_{HK}\beta\quad$ se e solo se $\quad\Gamma\vdash_{HK}\alpha\to\beta$.

La dispensa lo enuncia **senza dimostrazione**.

- **Uso:** per mostrare che $\vdash_{HK}X\to Y$ basta derivare $Y$ **assumendo** $X$. Con le assunzioni le derivazioni sono molto più corte. È il corrispettivo di $\to$I in ND, ma in HK è un **metateorema**, non una regola.
- **Direzione facile ($\Leftarrow$):** se $\Gamma\vdash\alpha\to\beta$, aggiungo l'assunzione $\alpha$ e applico R1.

> [!info]- Idea della direzione difficile ($\Rightarrow$) (integrazione, non nella dispensa)
> Si prende la derivazione $\delta_1,\dots,\delta_n=\beta$ da $\Gamma\cup\{\alpha\}$ e si trasforma ogni riga $\delta_i$ in $\alpha\to\delta_i$, per induzione sulla lunghezza:
> - $\delta_i$ è un **assioma** o sta in $\Gamma$: scrivo $\delta_i$, poi $\delta_i\to(\alpha\to\delta_i)$ (A1), poi R1. È lo schema **P1**;
> - $\delta_i=\alpha$: mi serve $\alpha\to\alpha$, cioè **T1**;
> - $\delta_i$ si ottiene con **R1** da $\delta_j$ e $\delta_j\to\delta_i$: per induzione ho già $\alpha\to\delta_j$ e $\alpha\to(\delta_j\to\delta_i)$, quindi con A2 e due R1 ottengo $\alpha\to\delta_i$. È lo schema **P2**.
>
> Si spiega così perché A1, A2 e T1 compaiono ovunque: sono esattamente ciò che serve per "spostare" un'assunzione a sinistra di $\to$.

### 5.4 Esempio: Lemma 2(i), $\vdash_{HK} A\to(B\to A\land B)$

Per il teorema di deduzione basta mostrare $A\vdash_{HK}B\to A\land B$:

| | Formula | Giustificazione | Sostituzione |
|---|---|---|---|
| 1 | $A$ | assunzione | |
| 2 | $A\to(B\to A)$ | A1 | $\alpha:=A,\ \beta:=B$ |
| 3 | $B\to A$ | R1, 1, 2 | |
| 4 | $(B\to A)\to((B\to B)\to(B\to A\land B))$ | A5 | $\alpha:=B,\ \beta:=A,\ \gamma:=B$ |
| 5 | $(B\to B)\to(B\to A\land B)$ | R1, 3, 4 | |
| 6 | $B\to B$ | T1 | (con $B$ al posto di $A$) |
| 7 | $B\to A\land B$ | R1, 5, 6 | |

Quindi $A\vdash B\to A\land B$, e per il teorema di deduzione $\vdash A\to(B\to A\land B)$.

**Ragionamento:** l'obiettivo $B\to A\land B$ finisce con una congiunzione, quindi A5 con $\alpha:=B$. Servono $B\to A$ (da $A$ per indebolimento, P1) e $B\to B$ (T1).

---

## 6. HK e ND a confronto

| | HK | ND |
|---|---|---|
| Assiomi | 11 schemi | nessuno |
| Regole | solo R1 (MP) | introduzione ed eliminazione per ogni connettivo |
| Forma della derivazione | **sequenza** finita di formule | **albero** |
| Assunzioni | elementi di $\Gamma$, restano sempre aperte | si possono **chiudere** ($\to$I, $\lor$E, RAA) |
| "Assumo $X$ per ottenere $X\to Y$" | teorema di deduzione (metateorema) | regola $\to$I |
| Ricerca di una prova | difficile, poco intuitiva | guidata dai connettivi |
| Pregio | semplice da definire e da studiare (una sola regola) | vicino al ragionamento matematico |

---

## 7. Correttezza e completezza (anteprima, terzo modulo)

La dispensa prosegue con la semantica delle valutazioni e dimostra:
- **Correttezza** (Teor. 3): se $\Gamma\vdash_{HK}\alpha$ allora $\Gamma\models\alpha$. In particolare ogni teorema è una tautologia.
- **Completezza** (Teor. 11): se $\Gamma\models\alpha$ allora $\Gamma\vdash_{HK}\alpha$. Passa per insiemi consistenti, Lemma di Lindenbaum e valutazione canonica.

Insieme: i teoremi di HK sono **tutte e sole le tautologie**. Questo rientra nel punto 3 della scaletta (dimostrazioni).

---

## 8. Il calcolo H del libro (§3.10)

Il libro usa un calcolo alla Hilbert più piccolo, **H**, nel linguaggio $\{\neg,\to\}$:
- (Ax1) $A\to(B\to A)$, uguale ad **A1**;
- (Ax2) $(A\to(B\to C))\to((A\to B)\to(A\to C))$, uguale ad **A2**;
- (Ax3) $(\neg B\to\neg A)\to(A\to B)$;
- (MP) come R1.

Gli altri connettivi sono definibili da $\neg,\to$. L'Esercizio 10.168 del libro (derivare $A\to A$ in H) è **T1**, con la stessa dimostrazione. Per l'esame segui la dispensa e HK.

---

## 9. Esercizi

### A. Leggere (tipo domanda d'esame)
Per ogni riga indica la giustificazione e, se è un assioma, la sostituzione.

**L1.** $A\to B,\ B\to C\vdash_{HK}A\to C$ (sillogismo ipotetico)

| | Formula |
|---|---|
| 1 | $B\to C$ |
| 2 | $(B\to C)\to(A\to(B\to C))$ |
| 3 | $A\to(B\to C)$ |
| 4 | $(A\to(B\to C))\to((A\to B)\to(A\to C))$ |
| 5 | $(A\to B)\to(A\to C)$ |
| 6 | $A\to B$ |
| 7 | $A\to C$ |

> [!success]- Soluzione L1
> 1. assunzione
> 2. A1 con $\alpha:=B\to C$, $\beta:=A$
> 3. R1, 1, 2 (righe 1-3: schema **P1**, indebolimento)
> 4. A2 con $\alpha:=A$, $\beta:=B$, $\gamma:=C$
> 5. R1, 3, 4
> 6. assunzione
> 7. R1, 5, 6 (righe 3-7: schema **P2**, distribuzione)

**L2.** $\vdash_{HK}A\land B\to B\land A$

| | Formula |
|---|---|
| 1 | $(A\land B\to B)\to((A\land B\to A)\to(A\land B\to B\land A))$ |
| 2 | $A\land B\to B$ |
| 3 | $(A\land B\to A)\to(A\land B\to B\land A)$ |
| 4 | $A\land B\to A$ |
| 5 | $A\land B\to B\land A$ |

> [!success]- Soluzione L2
> 1. A5 con $\alpha:=A\land B$, $\beta:=B$, $\gamma:=A$ (trucco dei nomi: $X:=A\land B$, quindi $(X\to B)\to((X\to A)\to(X\to B\land A))$)
> 2. A4 con $\alpha:=A$, $\beta:=B$
> 3. R1, 1, 2
> 4. A3 con $\alpha:=A$, $\beta:=B$
> 5. R1, 3, 4
>
> È lo schema **P3**.

### B. Costruire
**C1.** $\vdash_{HK}A\lor B\to B\lor A$. *Suggerimento:* l'obiettivo finisce con "$\dots\lor\dots\to Z$", quindi A8 con $Z:=B\lor A$.

> [!success]- Soluzione C1
> | | Formula | Giustificazione |
> |---|---|---|
> | 1 | $(A\to B\lor A)\to((B\to B\lor A)\to(A\lor B\to B\lor A))$ | A8 [$\alpha:=A,\ \beta:=B,\ \gamma:=B\lor A$] |
> | 2 | $A\to B\lor A$ | A7 [$\alpha:=B,\ \beta:=A$] |
> | 3 | $(B\to B\lor A)\to(A\lor B\to B\lor A)$ | R1, 1, 2 |
> | 4 | $B\to B\lor A$ | A6 [$\alpha:=B,\ \beta:=A$] |
> | 5 | $A\lor B\to B\lor A$ | R1, 3, 4 |
>
> Attenzione alla riga 2: $A\to B\lor A$ è **A7**, non A6, perché $A$ è il disgiunto di **destra**.

**C2.** $A\land B\vdash_{HK}B\land A$. *Suggerimento:* usa il teorema dimostrato in L2.

> [!success]- Soluzione C2
> 1. $A\land B$, assunzione
> 2. $A\land B\to B\land A$, teorema (esercizio L2)
> 3. $B\land A$, R1, 1, 2

**C3.** $\vdash_{HK}(A\to B)\to((B\to C)\to(A\to C))$. *Suggerimento:* con il teorema di deduzione (due volte) basta $A\to B,\ B\to C\vdash A\to C$, cioè l'esercizio L1. Confronta con l'Es. 2 di [[02 - Esercizi ND]]: stessa formula, calcolo diverso.

---

## 10. Errori comuni
- **Sostituzione non uniforme:** dare due formule diverse alla stessa metavariabile.
- **Confondere A6 e A7** (o A3 e A4): conta la **posizione** del disgiunto o congiunto, non il nome.
- **Leggere male le parentesi:** $\alpha\to\beta\land\gamma$ è $\alpha\to(\beta\land\gamma)$.
- **Applicare R1 con le righe sbagliate:** delle due righe, una deve essere **esattamente** l'antecedente dell'altra.
- **Dimenticare che il teorema di deduzione non è una regola di HK:** dice che una dimostrazione **esiste**, non è una riga della dimostrazione.
- **Mescolare H (libro) e HK (dispensa):** all'esame si usa HK.

---

## 11. Autoverifica

> [!question]- Quanti assiomi e quante regole ha HK? E ND?
> HK: 11 schemi di assiomi e una regola (R1, modus ponens). ND: nessun assioma, regole di introduzione ed eliminazione per ogni connettivo.

> [!question]- Cos'è un'istanza di uno schema di assioma?
> La formula ottenuta sostituendo a ogni metavariabile una formula qualsiasi, con la stessa formula in tutte le occorrenze della stessa metavariabile. Metavariabili diverse possono ricevere la stessa formula.

> [!question]- Differenza tra dimostrazione e derivazione in HK?
> In una derivazione da $\Gamma$ le righe possono essere anche elementi di $\Gamma$ (assunzioni). Una dimostrazione è una derivazione dall'insieme vuoto.

> [!question]- Enuncia il teorema di deduzione. A cosa corrisponde in ND?
> $\Gamma\cup\{\alpha\}\vdash\beta$ sse $\Gamma\vdash\alpha\to\beta$. In ND corrisponde alla regola $\to$I (in HK è un metateorema).

> [!question]- Scrivi A1, A2, A5 e A8.
> A1: $\alpha\to(\beta\to\alpha)$. A2: $(\alpha\to(\beta\to\gamma))\to((\alpha\to\beta)\to(\alpha\to\gamma))$. A5: $(\alpha\to\beta)\to((\alpha\to\gamma)\to(\alpha\to\beta\land\gamma))$. A8: $(\alpha\to\gamma)\to((\beta\to\gamma)\to(\alpha\lor\beta\to\gamma))$.

> [!question]- Dimostra $\vdash A\to A$ e giustifica ogni riga.
> A2 [$\alpha:=A$, $\beta:=A\to A$, $\gamma:=A$]; A1 [$\alpha:=A$, $\beta:=A\to A$]; R1; A1 [$\alpha:=A$, $\beta:=A$]; R1. Vedi §4.1.

> [!question]- Perché una successione che usa T1 come riga non è, in senso stretto, una dimostrazione?
> Perché quella riga non è né un assioma né ottenuta con R1. Diventa una dimostrazione inserendo al suo posto la dimostrazione di T1.

> [!question]- Come riconosci un'istanza di A1 a colpo d'occhio?
> Ha la forma $X\to(Y\to X)$: l'ultimo pezzo è identico al primo.
