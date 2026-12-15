---
tags: [IS_L, logica, HK, esame, ripasso]
fonti: "Dispensa Completezza 2.0 §1.1 (pp. 1-4), Lemmi 4 e 6 (pp. 6-9); Possibili domande d'esame"
---
# HK: definizioni e dimostrazioni d'esame

File di **ripasso per l'esame**: tutto quello che su HK si può chiedere a voce. La spiegazione più ampia, con il metodo per costruire dimostrazioni, è in [[03 - Calcolo HK (Hilbert)]].

> [!abstract] Cosa chiede l'esame su HK
> 1. **Domanda pratica:** *"Le presento la seguente dimostrazione (già fatta) nel calcolo HK: mi spieghi cosa viene fatto in ciascun passaggio."* Bisogna dire per ogni riga se è un **assioma** (quale, con quale **sostituzione**), un'**assunzione** o un'applicazione di **R1** (da quali righe).
> 2. **Domande teoriche:** le definizioni della parte 1.
>
> Non si chiede di costruire dimostrazioni nuove in HK.

> [!tip] Come usare il file
> - **Parte 1:** leggi la definizione, poi chiudi gli occhi e ripetila.
> - **Parte 3:** copri le colonne "Giustificazione" e "Sostituzione" e prova a ricostruirle. Poi ripeti la spiegazione a voce.
> - Le domande della parte 4 sono pronte per la ripetizione dilazionata.

> [!info] Lettere
> Negli **schemi** degli assiomi uso $\alpha,\beta,\gamma$; nelle **dimostrazioni** uso $A,B,C$. La notazione $[\alpha:=A\to A]$ significa "al posto di $\alpha$ metto $A\to A$". La dispensa scrive le stesse dimostrazioni con $\alpha,\beta$: è la stessa cosa, perché valgono per qualsiasi formula. All'esame, se ti mostrano la versione con le lettere greche, basta dire "al posto della metavariabile $\alpha$ dello schema metto...".

---

## Parte 1: definizioni

### Il linguaggio
- **Linguaggio $\mathcal L_0$:** variabili proposizionali $p_1,p_2,\dots$ (simboli descrittivi); connettivi $\neg$ (unario) e $\land,\lor,\to$ (binari) (simboli logici); parentesi (simboli ausiliari).
- **Formule $FOR(\mathcal L_0)$**, definite induttivamente:
  1. ogni variabile $p_i$ è una formula;
  2. se $\alpha,\beta$ sono formule, lo sono $\neg\alpha$, $\alpha\land\beta$, $\alpha\lor\beta$, $\alpha\to\beta$;
  3. nient'altro è una formula.
- **Convenzione:** $\land$ e $\lor$ legano più di $\to$. $\alpha\land\beta\to\gamma$ è $(\alpha\land\beta)\to\gamma$.

### Il calcolo
- **Calcolo alla Hilbert:** è formato da 1) un linguaggio proposizionale e 2) un insieme di **postulati**, divisi in **assiomi** e **regole di inferenza**. Ha molti assiomi e pochissime regole: in HK una sola.
- **Assioma:** una formula definita come tale. In HK gli assiomi sono dati **schematicamente**.
- **Schema e metavariabili:** dire che $\neg\neg\alpha\to\alpha$ è un assioma significa che **ogni formula** ottenuta sostituendo alla **metavariabile** $\alpha$ una formula qualsiasi di $FOR(\mathcal L_0)$ è un assioma.
- **Istanza:** la formula ottenuta da uno schema con questa sostituzione.
  - la stessa metavariabile riceve la stessa formula in tutte le occorrenze;
  - metavariabili diverse possono ricevere la stessa formula.
- **Regola di inferenza:** un insieme di $n+1$ formule $\{\alpha_1,\dots,\alpha_n,\alpha_{n+1}\}$: $\alpha_1,\dots,\alpha_n$ sono le **premesse**, $\alpha_{n+1}$ la **conclusione**. Si scrive $\dfrac{\alpha_1,\dots,\alpha_n}{\alpha_{n+1}}$ e si legge: "dalle assunzioni $\alpha_1,\dots,\alpha_n$ si può concludere $\alpha_{n+1}$". Anche le regole sono date schematicamente.

### Assiomi e regola di HK

| | Schema |
|---|---|
| **A1** | $\alpha\to(\beta\to\alpha)$ |
| **A2** | $(\alpha\to(\beta\to\gamma))\to((\alpha\to\beta)\to(\alpha\to\gamma))$ |
| **A3** | $\alpha\land\beta\to\alpha$ |
| **A4** | $\alpha\land\beta\to\beta$ |
| **A5** | $(\alpha\to\beta)\to((\alpha\to\gamma)\to(\alpha\to\beta\land\gamma))$ |
| **A6** | $\alpha\to\alpha\lor\beta$ |
| **A7** | $\beta\to\alpha\lor\beta$ |
| **A8** | $(\alpha\to\gamma)\to((\beta\to\gamma)\to(\alpha\lor\beta\to\gamma))$ |
| **A9** | $(\alpha\to\beta)\to((\alpha\to\neg\beta)\to\neg\alpha)$ |
| **A10** | $\alpha\to(\neg\alpha\to\beta)$ |
| **A11** | $\neg\neg\alpha\to\alpha$ |
| **R1** | $\dfrac{\alpha\qquad\alpha\to\beta}{\beta}$ (modus ponens) |

### Dimostrazioni, teoremi, derivazioni
- **Dimostrazione in HK:** una successione finita di formule $\alpha_1,\dots,\alpha_n$ di $FOR(\mathcal L_0)$ tale che, per ogni $i\le n$, $\alpha_i$ è un **assioma** di HK oppure è ottenuta da formule **precedenti** nella successione applicando l'unica regola di inferenza, R1.
- **Teorema** (formula dimostrabile): la formula conclusiva di una dimostrazione. Si scrive $\vdash_{HK}\alpha$.
  - Ogni assioma è un teorema: la dimostrazione è la successione che consiste solo di lui.
- **Derivazione di $\alpha$ da $\Gamma$** (le **assunzioni**): una successione finita $\alpha_1,\dots,\alpha_n=\alpha$ in cui ogni $\alpha_i$ è un **assioma**, **oppure un elemento di $\Gamma$**, oppure è ottenuta da formule precedenti con R1. Si scrive $\Gamma\vdash_{HK}\alpha$ ($\alpha$ è **derivabile** da $\Gamma$). Formalizza il ragionamento *ex hypothesi*.
- **Differenza:** in una derivazione i passi si possono giustificare anche con un'assunzione di $\Gamma$. Una dimostrazione è una derivazione dall'insieme **vuoto** di assunzioni.
- **Teoremi già dimostrati come righe:** una successione che cita un teorema già dimostrato (ad esempio T1) non è, in senso stretto, una dimostrazione, perché quella riga non è né un assioma né ottenuta con R1. Si trasforma in una dimostrazione **inserendo** al suo posto la dimostrazione del teorema.

### Teorema di deduzione (Teor. 1)
$$
\Gamma\cup\{\alpha\}\vdash_{HK}\beta\quad\text{se e solo se}\quad\Gamma\vdash_{HK}\alpha\to\beta
$$
La dispensa lo enuncia **senza dimostrazione**. Serve nella dimostrazione del Lemma 6.

### Consistenza (serve per i Lemmi 4 e 6)
- $\Gamma\subseteq FOR(\mathcal L_0)$ è **consistente** se esiste almeno una formula $\alpha$ tale che $\Gamma\nvdash_{HK}\alpha$: da $\Gamma$ **non si deriva tutto**.
- $\Gamma$ è **inconsistente** se non è consistente, cioè da $\Gamma$ si deriva ogni formula.

---

## Parte 2: come si spiega una riga

> [!important] Il procedimento da dire ad alta voce
> **Riga che è un assioma:** "È un'istanza dell'assioma A$n$, il cui schema è ... . Al posto di $\alpha$ metto ..., al posto di $\beta$ metto ..."
> **Riga ottenuta con R1:** "Si ottiene per modus ponens dalle righe $i$ e $j$: la riga $j$ è un'implicazione il cui antecedente è la riga $i$ e il cui conseguente è questa riga."
> **Riga che è un'assunzione:** "È un elemento dell'insieme di assunzioni $\Gamma$."
> **Riga che è un teorema:** "È il teorema T$n$, già dimostrato: in senso stretto andrebbe sostituita dalla sua dimostrazione."

**Riconoscere l'assioma a colpo d'occhio:**

| Assioma | Impronta |
|---|---|
| A1 | $X\to(Y\to X)$: l'ultimo pezzo è uguale al primo |
| A2 | $(X\to(Y\to Z))\to((X\to Y)\to(X\to Z))$: $X$ in testa a tre blocchi |
| A9 | $(X\to Y)\to((X\to\neg Y)\to\neg X)$ |
| A10 | $X\to(\neg X\to Y)$ |
| A11 | $\neg\neg X\to X$ |

**Righe lunghe:** dai un nome ($X,Y,Z$) ai blocchi che si ripetono, così la forma dello schema diventa visibile.

---

## Parte 3: le dimostrazioni

> [!important] Cosa serve adesso e cosa dopo
> | Sezione | Modulo | Cosa serve sapere |
> |---|---|---|
> | 3.1 T1, 3.2 T2, 3.3 derivazione | **2** (dispensa §1.1) | **spiegarle riga per riga**: sono il materiale della domanda d'esame su HK |
> | 3.4 Lemma 4, 3.5 Lemma 6, 3.6 Lemma 2(i) | **3** (completezza) | per ora basta l'**enunciato**; le dimostrazioni servono quando studierai la completezza |

### 3.1 T1: $\vdash_{HK} A\to A$ (principio di identità)
*Dispensa p. 3.*

| | Formula | Giustificazione | Sostituzione |
|---|---|---|---|
| 1 | $(A\to((A\to A)\to A))\to((A\to(A\to A))\to(A\to A))$ | A2 | $[\alpha:=A,\ \beta:=A\to A,\ \gamma:=A]$ |
| 2 | $A\to((A\to A)\to A)$ | A1 | $[\alpha:=A,\ \beta:=A\to A]$ |
| 3 | $(A\to(A\to A))\to(A\to A)$ | R1, 1, 2 | |
| 4 | $A\to(A\to A)$ | A1 | $[\alpha:=A,\ \beta:=A]$ |
| 5 | $A\to A$ | R1, 3, 4 | |

> [!example] Spiegazione a voce
> "La riga 1 è un'istanza di A2: al posto di $\alpha$ e di $\gamma$ metto $A$, al posto di $\beta$ metto $A\to A$. La riga 2 è un'istanza di A1, con $\alpha:=A$ e $\beta:=A\to A$; è proprio l'antecedente della riga 1. Quindi con modus ponens dalle righe 1 e 2 ottengo la riga 3, cioè il conseguente della riga 1. La riga 4 è ancora A1, stavolta con $\alpha$ e $\beta$ entrambe uguali ad $A$, ed è l'antecedente della riga 3. Modus ponens dalle righe 3 e 4 dà $A\to A$."

**Da ricordare:** A2, A1, R1, A1, R1. Le due istanze di A1 sono gli antecedenti, uno dopo l'altro, dell'istanza di A2.

### 3.2 T2: $\vdash_{HK} (A\to(A\to B))\to(A\to B)$ (assorbimento o contrazione)
*Dispensa p. 3. Usa T1.*

| | Formula | Giustificazione | Sostituzione |
|---|---|---|---|
| 1 | $(A\to(A\to B))\to((A\to A)\to(A\to B))$ | A2 | $[\alpha:=A,\ \beta:=A,\ \gamma:=B]$ |
| 2 | $A\to A$ | T1 | |
| 3 | $(A\to A)\to((A\to(A\to B))\to(A\to A))$ | A1 | $[\alpha:=A\to A,\ \beta:=A\to(A\to B)]$ |
| 4 | $(A\to(A\to B))\to(A\to A)$ | R1, 2, 3 | |
| 5 | (vedi sotto) | A2 | $[\alpha:=A\to(A\to B),\ \beta:=A\to A,\ \gamma:=A\to B]$ |
| 6 | $((A\to(A\to B))\to(A\to A))\to((A\to(A\to B))\to(A\to B))$ | R1, 1, 5 | |
| 7 | $(A\to(A\to B))\to(A\to B)$ | R1, 4, 6 | |

Riga 5:
$$
\big((A\to(A\to B))\to((A\to A)\to(A\to B))\big)\to\big(((A\to(A\to B))\to(A\to A))\to((A\to(A\to B))\to(A\to B))\big)
$$

**Il trucco dei nomi.** Pongo $X:=A\to(A\to B)$, $Y:=A\to A$, $Z:=A\to B$. Allora:

| Riga | Con i nomi | |
|---|---|---|
| 1 | $X\to(Y\to Z)$ | |
| 2 | $Y$ | |
| 3 | $Y\to(X\to Y)$ | A1 |
| 4 | $X\to Y$ | |
| 5 | $(X\to(Y\to Z))\to((X\to Y)\to(X\to Z))$ | A2 |
| 6 | $(X\to Y)\to(X\to Z)$ | |
| 7 | $X\to Z$ | |

> [!example] Spiegazione a voce
> "La riga 1 è A2 con $\alpha:=A$, $\beta:=A$, $\gamma:=B$. La riga 2 è il teorema T1, già dimostrato: in senso stretto questa successione non è una dimostrazione, ma lo diventa inserendo qui la dimostrazione di T1. La riga 3 è A1 con $\alpha:=A\to A$ e $\beta:=A\to(A\to B)$, e il suo antecedente è la riga 2, quindi con R1 da 2 e 3 ottengo la riga 4. La riga 5 è A2 con $\alpha:=A\to(A\to B)$, $\beta:=A\to A$, $\gamma:=A\to B$: chiamando questi tre blocchi $X,Y,Z$ la riga diventa proprio lo schema di A2. Il suo antecedente è la riga 1, quindi R1 da 1 e 5 dà la riga 6. L'antecedente della riga 6 è la riga 4, quindi R1 da 4 e 6 dà la conclusione."

**Struttura:**
- righe 2-4: da $Y$ ottengo $X\to Y$ con A1 (**indebolimento**);
- righe 1, 4-7: da $X\to(Y\to Z)$ e $X\to Y$ ottengo $X\to Z$ con A2 (**distribuzione**).

### 3.3 Derivazione: $A\to B,\ B\to C,\ A\vdash_{HK} C$
*Dispensa p. 4.*

| | Formula | Giustificazione |
|---|---|---|
| 1 | $A\to B$ | assunzione |
| 2 | $B\to C$ | assunzione |
| 3 | $A$ | assunzione |
| 4 | $B$ | R1, 1, 3 |
| 5 | $C$ | R1, 2, 4 |

> [!example] Spiegazione a voce
> "È una derivazione, non una dimostrazione: le prime tre righe sono assunzioni, elementi di $\Gamma=\{A\to B,\ B\to C,\ A\}$. La riga 4 viene da R1 sulle righe 1 e 3, la riga 5 da R1 sulle righe 2 e 4. Non si usa nessun assioma."

---

> [!note] Da qui in poi: terzo modulo
> Lemmi che servono per dimostrare la **completezza** di HK. Per ora impara solo gli enunciati; le dimostrazioni le riprendiamo al punto 3 della scaletta.

### 3.4 Lemma 4: da una contraddizione si deriva tutto
*Dispensa pp. 6-7. Terzo modulo.*

> **Lemma 4.** $\Gamma$ è consistente se e solo se per nessuna formula $\beta$ si ha $\Gamma\vdash_{HK}\beta$ e $\Gamma\vdash_{HK}\neg\beta$.

**Dimostrazione.**

**($\Rightarrow$), per contrapposizione.** Supponiamo che esista $B$ con $\Gamma\vdash B$ e $\Gamma\vdash\neg B$. Mostriamo che da $\Gamma$ si deriva una **qualsiasi** formula $A$, quindi $\Gamma$ è inconsistente. Unifico le due derivazioni (sono dalle stesse assunzioni) e le prolungo:

| | Formula | Giustificazione | Sostituzione |
|---|---|---|---|
| $\vdots$ | $\vdots$ | derivazione $\mathcal D$ | |
| $i$ | $B$ | (da $\mathcal D$) | |
| $\vdots$ | $\vdots$ | | |
| $j$ | $\neg B$ | (da $\mathcal D$) | |
| $j+1$ | $B\to(\neg B\to A)$ | A10 | $[\alpha:=B,\ \beta:=A]$ |
| $j+2$ | $\neg B\to A$ | R1, $i$, $j+1$ | |
| $j+3$ | $A$ | R1, $j$, $j+2$ | |

Quindi $\Gamma\vdash A$ con $A$ arbitraria: $\Gamma$ è inconsistente.

**($\Leftarrow$), per contrapposizione.** Se $\Gamma$ è inconsistente, da $\Gamma$ si deriva tutto, quindi in particolare $B$ e $\neg B$. $\blacksquare$

> [!warning] Attenzione alla sostituzione
> Lo schema A10 è $\alpha\to(\neg\alpha\to\beta)$, mentre la dispensa chiama $\beta$ la formula contraddetta e $\alpha$ quella arbitraria. Quindi la sostituzione è "**incrociata**": nello schema $\alpha$ diventa la formula contraddetta, e $\beta$ la formula arbitraria. Per questo qui le chiamo $B$ e $A$.

### 3.5 Lemma 6: inconsistenza e negazione
*Dispensa pp. 8-9. Terzo modulo.*

> **Lemma 6.** (i) Se $\Gamma\cup\{\neg\alpha\}$ è inconsistente, allora $\Gamma\vdash_{HK}\alpha$. (ii) Se $\Gamma\cup\{\alpha\}$ è inconsistente, allora $\Gamma\vdash_{HK}\neg\alpha$.

**Dimostrazione di (i).** Sia $\Gamma\cup\{\neg A\}$ inconsistente. Per il Lemma 4 esiste $B$ con $\Gamma\cup\{\neg A\}\vdash B$ e $\Gamma\cup\{\neg A\}\vdash\neg B$. Per il **teorema di deduzione**: $\Gamma\vdash\neg A\to B$ e $\Gamma\vdash\neg A\to\neg B$. Unifico le due derivazioni e le prolungo:

| | Formula | Giustificazione | Sostituzione |
|---|---|---|---|
| $\vdots$ | $\vdots$ | derivazione $\mathcal D$ | |
| $i$ | $\neg A\to B$ | (da $\mathcal D$) | |
| $\vdots$ | $\vdots$ | | |
| $j$ | $\neg A\to\neg B$ | (da $\mathcal D$) | |
| $j+1$ | $(\neg A\to B)\to((\neg A\to\neg B)\to\neg\neg A)$ | A9 | $[\alpha:=\neg A,\ \beta:=B]$ |
| $j+2$ | $(\neg A\to\neg B)\to\neg\neg A$ | R1, $i$, $j+1$ | |
| $j+3$ | $\neg\neg A$ | R1, $j$, $j+2$ | |
| $j+4$ | $\neg\neg A\to A$ | A11 | $[\alpha:=A]$ |
| $j+5$ | $A$ | R1, $j+3$, $j+4$ | |

Quindi $\Gamma\vdash A$. $\blacksquare$

> [!note] Nella sostituzione di A9
> Lo schema è $(\alpha\to\beta)\to((\alpha\to\neg\beta)\to\neg\alpha)$. Con $\alpha:=\neg A$ la conclusione $\neg\alpha$ diventa $\neg\neg A$, **non** $A$. Per questo serve un passo in più con A11.

**Dimostrazione di (ii).** La dispensa dice solo "simile". Ecco come si fa (ricostruzione mia): da $\Gamma\cup\{A\}$ inconsistente, per il Lemma 4 e il teorema di deduzione si ha $\Gamma\vdash A\to B$ e $\Gamma\vdash A\to\neg B$. Poi:

| | Formula | Giustificazione | Sostituzione |
|---|---|---|---|
| $i$ | $A\to B$ | (da $\mathcal D$) | |
| $j$ | $A\to\neg B$ | (da $\mathcal D$) | |
| $j+1$ | $(A\to B)\to((A\to\neg B)\to\neg A)$ | A9 | $[\alpha:=A,\ \beta:=B]$ |
| $j+2$ | $(A\to\neg B)\to\neg A$ | R1, $i$, $j+1$ | |
| $j+3$ | $\neg A$ | R1, $j$, $j+2$ | |

Qui A11 non serve, perché A9 dà direttamente $\neg A$.

### 3.6 Lemma 2(i): $\vdash_{HK} A\to(B\to A\land B)$
*La dispensa dice solo "in HK si dimostra" e lo usa nel Lemma 9. La dimostrazione che segue è **mia**: se a lezione è stata fatta in un altro modo, usa quella.*

Per il teorema di deduzione basta mostrare $A\vdash_{HK}B\to A\land B$:

|     | Formula                                   | Giustificazione | Sostituzione                         |
| --- | ----------------------------------------- | --------------- | ------------------------------------ |
| 1   | $A$                                       | assunzione      |                                      |
| 2   | $A\to(B\to A)$                            | A1              | $[\alpha:=A,\ \beta:=B]$             |
| 3   | $B\to A$                                  | R1, 1, 2        |                                      |
| 4   | $(B\to A)\to((B\to B)\to(B\to A\land B))$ | A5              | $[\alpha:=B,\ \beta:=A,\ \gamma:=B]$ |
| 5   | $(B\to B)\to(B\to A\land B)$              | R1, 3, 4        |                                      |
| 6   | $B\to B$                                  | T1              |                                      |
| 7   | $B\to A\land B$                           | R1, 5, 6        |                                      |

Dunque $A\vdash B\to A\land B$, e per il teorema di deduzione $\vdash A\to(B\to A\land B)$.

---

## Parte 4: domande di ripasso

> [!question]- Com'è fatto un calcolo alla Hilbert?
> Da un linguaggio proposizionale e da un insieme di postulati: assiomi e regole di inferenza. Molti assiomi, poche regole: HK ha 11 schemi di assiomi e una sola regola, R1 (modus ponens).

> [!question]- Cosa significa che gli assiomi sono dati schematicamente?
> Che uno schema come $\neg\neg\alpha\to\alpha$ rappresenta infiniti assiomi: è un assioma ogni formula ottenuta sostituendo alla metavariabile $\alpha$ una formula qualsiasi.

> [!question]- Cos'è una regola di inferenza?
> Un insieme di $n+1$ formule, $n$ premesse e una conclusione. Si legge: dalle premesse si può concludere la conclusione.

> [!question]- Definisci dimostrazione e teorema in HK.
> Dimostrazione: successione finita di formule in cui ogni formula è un assioma o è ottenuta da formule precedenti con R1. Teorema: formula conclusiva di una dimostrazione, $\vdash_{HK}\alpha$.

> [!question]- Perché ogni assioma è un teorema?
> Perché la successione formata dal solo assioma è già una dimostrazione.

> [!question]- Definisci derivazione. Che differenza c'è con una dimostrazione?
> Derivazione di $\alpha$ da $\Gamma$: successione finita in cui ogni formula è un assioma, un elemento di $\Gamma$, o ottenuta con R1. Differenza: le righe possono essere giustificate anche come assunzioni. Una dimostrazione è una derivazione da $\Gamma=\varnothing$.

> [!question]- La dimostrazione di T2 è una dimostrazione in senso stretto?
> No: la riga 2 ($A\to A$) non è né un assioma né ottenuta con R1, ma è il teorema T1. Diventa una dimostrazione inserendo al suo posto la dimostrazione di T1.

> [!question]- Enuncia il teorema di deduzione.
> $\Gamma\cup\{\alpha\}\vdash_{HK}\beta$ se e solo se $\Gamma\vdash_{HK}\alpha\to\beta$.

> [!question]- Quando un insieme di formule è consistente?
> Quando esiste almeno una formula che non si deriva da esso. Equivalentemente (Lemma 4): quando non si derivano da esso sia una formula sia la sua negazione.

> [!question]- Dimostra T1, con le sostituzioni.
> A2 $[\alpha:=A,\beta:=A\to A,\gamma:=A]$; A1 $[\alpha:=A,\beta:=A\to A]$; R1 1,2; A1 $[\alpha:=A,\beta:=A]$; R1 3,4.

> [!question]- Nel Lemma 4, quale assioma serve e con quale sostituzione?
> A10, $\alpha\to(\neg\alpha\to\beta)$, con $\alpha:=$ la formula contraddetta e $\beta:=$ la formula arbitraria. Poi due R1.

> [!question]- Nel Lemma 6(i), perché servono sia A9 sia A11?
> A9 con $\alpha:=\neg A$ dà $\neg\neg A$. Per arrivare ad $A$ serve A11, $\neg\neg A\to A$, e un altro R1.
