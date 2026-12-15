---
tags: [IS_L, logica, calcoli, ND]
fonti: "Percorsi di logica §3.11 (pp. 126-138); Dispensa Calcoli (Teor. 5); Esercizi aggiuntivi; Possibili domande d'esame"
---
# Calcolo ND: Deduzione Naturale

> [!abstract] In una riga
> ND è un calcolo **senza assiomi**, fatto **solo di regole** di introduzione (I) ed eliminazione (E) per ogni connettivo. Le derivazioni sono **alberi**: la radice è la conclusione, le foglie sono le **assunzioni**. Alcune regole **chiudono** (o "scaricano") assunzioni. Formalizza il **ragionamento ipotetico** della matematica ("supponiamo A... allora B").

Parte della [[00 - Indice|scaletta]], punto 1.1.

---

## 0. Cosa è in programma (e cosa no)

Dal *Programma 25/26*, §3.11 del libro: **tutto**, **saltando**:
- Def. 11.186 (definizione induttiva dell'insieme delle derivazioni);
- Teorema 11.194 (correttezza e completezza: $\Gamma\vdash A \iff \Gamma\models A$). Basta sapere che esiste;
- Lemma 11.198 (proprietà di $\vdash$). Il programma dice che si può usare come esercizio;
- **tutti gli esercizi che contengono la negazione** $\neg$.

**Domande d'esame che riguardano ND** (dal file *Possibili domande*):
1. *"Costruisca una derivazione di $A\to(B\to C)$ da $B\to(A\to C)$ nel calcolo ND"* (PL 126-135). → svolta in [[#6.1 Esempio d'esame B→(A→C) ⊢ A→(B→C)|§6.1]]
2. *"Cos'è una derivazione in forma normale nel calcolo ND?"* (PL 135-138). → [[#7. Forma normale|§7]]
3. *"Dimostri l'equivalenza tra ND e PK"* (Dispensa Calcoli, Teor. 5). → la riprenderemo dopo PK, anteprima in [[#9. Collegamento con PK (anteprima)|§9]]

> [!tip] Cosa si valuta
> Per gli esercizi: *"si farà attenzione più al **processo** (il ragionamento seguito) che al prodotto"*. All'esame bisogna saper **spiegare ad alta voce** perché si sceglie ogni regola. La strategia del [[#5. Strategia per costruire una derivazione|§5]] serve proprio a questo.

---

## 1. Idea di fondo

- **Introdotto da** Gentzen e, indipendentemente, da Jaśkowski (1934-35).
- **Nessun assioma**, solo regole d'inferenza. Questa è la differenza principale con HK/H (calcolo alla Hilbert: tanti assiomi e una sola regola, il MP).
- Per ogni connettivo ci sono due gruppi di regole:
  - **introduzione** ($\star$-I): da quali premesse posso *inferire* una formula con connettivo principale $\star$. Si va dal **semplice al complesso**;
  - **eliminazione** ($\star$-E): cosa posso *dedurre* da una formula con connettivo principale $\star$. Si va dal **complesso al semplice**.
- Ogni conclusione **dipende** da alcune **assunzioni** (ipotesi):
  - **aperta**: la conclusione dipende ancora da essa;
  - **chiusa** (scaricata): una regola ha "consumato" l'ipotesi, e la conclusione non dipende più da essa. Si scrive tra parentesi quadre con un indice, $[A]^i$.

> [!example] Intuizione di $\to$-I
> "Se, supponendo $A$, riesco a dedurre $B$, allora posso concludere $A\to B$ **senza più dipendere da $A$**". L'ipotesi $A$ è già "contenuta" nell'antecedente dell'implicazione, quindi la chiudo.

---

## 2. Le regole di ND

Linguaggio: $\{\neg,\to,\land,\lor\}$.

**Convenzione sulle parentesi** (dal legame più forte al più debole): $\neg$, poi $\land,\lor$, poi $\to$.
- $\neg$ si applica solo alla formula **immediatamente** alla sua destra:
  - $\neg A\land B$ vale $(\neg A)\land B$, **non** $\neg(A\land B)$;
  - $\neg A\lor B$ vale $(\neg A)\lor B$;
  - $\neg A\to B$ vale $(\neg A)\to B$.

  Per negare una formula composta servono le parentesi esplicite, come in $\neg(A\lor\neg A)$ o $\neg(A\land B)$.
- $\land,\lor$ legano più di $\to$:
  - $A\land B\to C$ vale $(A\land B)\to C$;
  - $\alpha\to\beta\land\gamma$ vale $\alpha\to(\beta\land\gamma)$.
- Combinando le due regole: $\neg A\land A\to B$ vale $((\neg A)\land A)\to B$ (Es. 11.193.1), e $A,\neg A\lor B\vdash B\land A$ ha come premessa $(\neg A)\lor B$ (Es. 11.193.2).

Le lettere $A,B,C$ nelle regole sono **schemi** (segnaposto): ogni regola rappresenta infinite istanze con la stessa forma. Al posto di $A$ e $B$ può andare **qualsiasi formula**, anche composta, e **non hanno niente a che fare** con le lettere $A,B,C$ degli esercizi.

> [!important] Cosa significano (a) e (b)
> Nelle regole $\land$E e $\lor$I la lettera indica la **posizione** nella formula con $\land$ o $\lor$:
> - **(a)** = il pezzo di **sinistra**;
> - **(b)** = il pezzo di **destra**.
>
> Il nome della formula non conta, conta solo dove sta.
>
> | Passaggio | Regola | Perché |
> |---|---|---|
> | da $A\land C$ a $A$ | $\land$E(a) | $A$ è a sinistra di $\land$ |
> | da $A\land C$ a $C$ | $\land$E(b) | $C$ è a destra di $\land$ |
> | da $B$ a $B\lor C$ | $\lor$I(a) | $B$ diventa il disgiunto di sinistra |
> | da $C$ a $B\lor C$ | $\lor$I(b) | $C$ diventa il disgiunto di destra |
> | da $B$ a $C\lor B$ | $\lor$I(**b**) | qui $B$ è a **destra**, anche se si chiama "B" |

### Congiunzione

$$
\begin{prooftree}
\AxiomC{$A$}
\AxiomC{$B$}
\RightLabel{$\land$I}
\BinaryInfC{$A\land B$}
\end{prooftree}
\qquad\qquad
\begin{prooftree}
\AxiomC{$A\land B$}
\RightLabel{$\land$E(a)}
\UnaryInfC{$A$}
\end{prooftree}
\qquad\qquad
\begin{prooftree}
\AxiomC{$A\land B$}
\RightLabel{$\land$E(b)}
\UnaryInfC{$B$}
\end{prooftree}
$$

- **$\land$I**: se ho una prova di $A$ e una di $B$, ho una prova di $A\land B$.
- **$\land$E**: ciò che prova $A\land B$ prova *a fortiori* $A$, e anche $B$. **(a)** estrae il congiunto di **sinistra**, **(b)** quello di **destra**.

### Implicazione

$$
\begin{prooftree}
\AxiomC{$[A]^i$}
\noLine
\UnaryInfC{$\vdots$}
\noLine
\UnaryInfC{$B$}
\RightLabel{$\to$I, $i$}
\UnaryInfC{$A\to B$}
\end{prooftree}
\qquad\qquad
\begin{prooftree}
\AxiomC{$A$}
\AxiomC{$A\to B$}
\RightLabel{$\to$E}
\BinaryInfC{$B$}
\end{prooftree}
$$

- **$\to$I**: se da una o più occorrenze di $A$ deduco $B$, concludo $A\to B$ e **chiudo** (tutte, alcune o nessuna delle) occorrenze di $A$, marcandole con l'indice $i$.
- **$\to$E**: è il **modus ponens** (MP) di H. Da $A\to B$ e $A$ ottengo $B$.

### Disgiunzione

$$
\begin{prooftree}
\AxiomC{$A$}
\RightLabel{$\lor$I(a)}
\UnaryInfC{$A\lor B$}
\end{prooftree}
\qquad\qquad
\begin{prooftree}
\AxiomC{$B$}
\RightLabel{$\lor$I(b)}
\UnaryInfC{$A\lor B$}
\end{prooftree}
\qquad\qquad
\begin{prooftree}
\AxiomC{$A\lor B$}
\AxiomC{$[A]^i$}
\noLine
\UnaryInfC{$\vdots$}
\noLine
\UnaryInfC{$C$}
\AxiomC{$[B]^j$}
\noLine
\UnaryInfC{$\vdots$}
\noLine
\UnaryInfC{$C$}
\RightLabel{$\lor$E, $i,j$}
\TrinaryInfC{$C$}
\end{prooftree}
$$

- **$\lor$I**: ciò che prova $A$ (o $B$) prova *a fortiori* $A\lor B$. **(a)** se la premessa diventa il disgiunto di **sinistra**, **(b)** se diventa quello di **destra**. L'altro disgiunto è una formula qualsiasi, scelta da te.
- **$\lor$E** (*ragionamento per casi*): se assumendo $A$ deduco $C$, **e** assumendo $B$ deduco $C$, allora ciò che prova $A\lor B$ prova anche $C$. Si chiudono le assunzioni $[A]^i$ e $[B]^j$, e $C$ dipende solo dalle assunzioni su cui si fonda $A\lor B$.

### Negazione (regole classiche)

$$
\begin{prooftree}
\AxiomC{$[\neg A]^i$}
\noLine
\UnaryInfC{$\vdots$}
\noLine
\UnaryInfC{$B$}
\AxiomC{$[\neg A]^i$}
\noLine
\UnaryInfC{$\vdots$}
\noLine
\UnaryInfC{$\neg B$}
\RightLabel{RAA, $i$}
\BinaryInfC{$A$}
\end{prooftree}
\qquad\qquad
\begin{prooftree}
\AxiomC{$A$}
\AxiomC{$\neg A$}
\RightLabel{EFQ}
\BinaryInfC{$B$}
\end{prooftree}
$$

- **RAA** (*reductio ad absurdum*): se assumendo $\neg A$ ottengo una contraddizione ($B$ e $\neg B$), concludo $A$ e chiudo $[\neg A]^i$.
- **EFQ** (*ex falso quodlibet*): da una contraddizione si deduce qualsiasi cosa.

> [!note] Le regole che chiudono assunzioni
> Solo **tre**: **$\to$I, $\lor$E, RAA**. Sono anche le uniche dove si scrive un indice accanto al nome della regola.

### Tabella riassuntiva

| Connettivo | Introduzione | Eliminazione | Chiude assunzioni? |
|---|---|---|---|
| $\land$ | da $A$ e $B$ → $A\land B$ | da $A\land B$ → $A$ (a, sinistra) oppure $B$ (b, destra) | no |
| $\to$ | da $[A]\vdots B$ → $A\to B$ | da $A$ e $A\to B$ → $B$ | sì, $\to$I |
| $\lor$ | da $A$ (a, sinistra) o da $B$ (b, destra) → $A\lor B$ | da $A\lor B$, $[A]\vdots C$, $[B]\vdots C$ → $C$ | sì, $\lor$E |
| $\neg$ | (RAA) da $[\neg A]\vdots B,\neg B$ → $A$ | (EFQ) da $A,\neg A$ → $B$ | sì, RAA |

---

## 3. Terminologia (da sapere definire)

- **Premesse** di una regola: le formule sopra la linea. **Conclusione**: la formula sotto.
- In una regola di **eliminazione**, la **premessa maggiore** è quella che contiene il connettivo eliminato, le altre sono **minori** (Def. 11.184). Esempi: in $\to$E la maggiore è $A\to B$ e la minore è $A$; in $\lor$E la maggiore è $A\lor B$.
- **Derivazione**: un **albero finito** etichettato da formule. La **radice** (in basso) è la conclusione, le **foglie** (in alto) sono le assunzioni, aperte o chiuse. Ogni nodo si ottiene dai nodi immediatamente sopra tramite un'istanza di una regola.
  - Differenza con H: in H una derivazione è una **sequenza** ordinata di formule, in ND è un **albero**.
  - Una singola formula $A$ è già una derivazione (di $A$ da $A$), con un solo vertice.
- **Dimostrazione**: una derivazione in cui **tutte** le assunzioni sono chiuse.
- **Derivabilità** (Def. 11.187): $\Gamma\vdash_{ND} A$ se esiste una derivazione di $A$ le cui eventuali assunzioni aperte stanno in $\Gamma$.
- **Teorema**: se $\Gamma=\varnothing$, cioè esiste una dimostrazione di $A$, si scrive $\vdash_{ND}A$.
- Notazione: $\Gamma, A_1,\dots,A_n\vdash B$ sta per $\Gamma\cup\{A_1,\dots,A_n\}\vdash B$.

### Chiusura vacua e chiusura multipla

Una regola che chiude assunzioni ($\to$I, $\lor$E, RAA) può chiuderne **un numero qualsiasi, anche zero**.

- **Chiusura vacua** (si annota con $\varnothing$). Esempio: $\vdash A\to(B\to A)$:
$$
\begin{prooftree}
\AxiomC{$[A]^1$}
\RightLabel{$\to$I, $\varnothing$}
\UnaryInfC{$B\to A$}
\RightLabel{$\to$I, 1}
\UnaryInfC{$A\to(B\to A)$}
\end{prooftree}
$$
  Nel primo passo applico $\to$I "rispetto a $B$", ma $B$ non compare tra le assunzioni. **Motivazione**: se ho una prova di $A$ indipendente da $B$, allora ho anche una prova in cui $A$ dipende (banalmente) da $B$.

- **Chiusura multipla**: un'unica applicazione chiude **più occorrenze** della stessa assunzione, che hanno tutte lo stesso indice. Esempio dal libro:
$$
\begin{prooftree}
\AxiomC{$[A]^1$}
\AxiomC{$[A\to(B\to C)]^4$}
\RightLabel{$\to$E}
\BinaryInfC{$B\to C$}
\AxiomC{$[A]^1$}
\AxiomC{$[A\to B]^3$}
\RightLabel{$\to$E}
\BinaryInfC{$B$}
\RightLabel{$\to$E}
\BinaryInfC{$C$}
\RightLabel{$\to$I, 1}
\UnaryInfC{$A\to C$}
\RightLabel{$\to$I, 3}
\UnaryInfC{$(A\to B)\to(A\to C)$}
\RightLabel{$\to$I, 4}
\UnaryInfC{$(A\to(B\to C))\to((A\to B)\to(A\to C))$}
\end{prooftree}
$$
  Le due occorrenze di $[A]^1$ vengono chiuse **insieme** dal $\to$I con indice 1. Nota: questa è proprio l'**(Ax2)** di H, che in ND è un teorema.

---

## 4. Regole derivabili

Una regola con premesse $A_1,\dots,A_k$, assunzioni chiuse $[B_1]^i,\dots$ e conclusione $C$ è **derivabile** da $R_1,\dots,R_n$ se $C$ si può ottenere da $A_1,\dots,A_k$ (eventualmente scaricando le $B$) applicando solo regole tra le $R_1,\dots,R_n$.

- **EFQ è derivabile dalle altre** (Oss. 11.188), grazie alla chiusura vacua:
$$
\begin{prooftree}
\AxiomC{$\mathcal D$}
\noLine
\UnaryInfC{$A$}
\AxiomC{$\mathcal D'$}
\noLine
\UnaryInfC{$\neg A$}
\RightLabel{RAA, $\varnothing$}
\BinaryInfC{$B$}
\end{prooftree}
$$
  Qui si chiude vacuamente $\neg B$. Quindi EFQ si poteva anche omettere dalla presentazione di ND.
- **Doppia negazione** (Lemma 11.189): $\dfrac{\neg\neg A}{A}\,\text{DN(a)}$ e $\dfrac{A}{\neg\neg A}\,\text{DN(b)}$.
- **RAA(b)** (Es. 11.190): da $[A]^i\vdots B$ e $[A]^i\vdots\neg B$ si conclude $\neg A$. È la variante "introduzione della negazione".
- Esempio d'uso (Es. 11.191): $\vdash A\lor\neg A$, il *terzo escluso*:
$$
\begin{prooftree}
\AxiomC{$[\neg(A\lor\neg A)]^2$}
\AxiomC{$[\neg(A\lor\neg A)]^2$}
\AxiomC{$[A]^1$}
\RightLabel{$\lor$I(a)}
\UnaryInfC{$A\lor\neg A$}
\RightLabel{RAA(b), 1}
\BinaryInfC{$\neg A$}
\RightLabel{$\lor$I(b)}
\UnaryInfC{$A\lor\neg A$}
\RightLabel{RAA, 2}
\BinaryInfC{$A\lor\neg A$}
\end{prooftree}
$$

> [!warning] Esercizi con $\neg$ esclusi dal programma
> Le regole RAA/EFQ vanno conosciute, ma gli **esercizi con la negazione non sono richiesti**. Concentrati su $\to,\land,\lor$ (sono tutti così gli *Esercizi aggiuntivi*).

---

## 5. Strategia per costruire una derivazione

ND **non offre una strategia meccanica** di ricerca delle prove: non tiene traccia delle assunzioni e la ricerca può non terminare (loop, vedi §7). Questo è proprio il limite che il calcolo dei sequenti (PK) supera. Esiste però un metodo che funziona quasi sempre negli esercizi: **ragionare dal basso verso l'alto** (*a ritroso*), guidati dal connettivo principale.

### Ricetta

1. **Scrivi in basso la formula da derivare** (la radice).
2. **Guarda il connettivo principale dell'obiettivo** e prova con la sua regola di **introduzione**:

| Obiettivo | Cosa fare | Nuovo obiettivo |
|---|---|---|
| $A\to B$ | $\to$I: **assumi $[A]^i$** | derivare $B$ (anche usando $A$) |
| $A\land B$ | $\land$I | derivare $A$ **e** derivare $B$ (due rami) |
| $A\lor B$ | $\lor$I | derivare $A$ (oppure $B$). Attenzione: spesso **non** funziona direttamente, vedi punto 4 |

3. Ripeti finché l'obiettivo è una formula **atomica** (o non si può più introdurre niente). A quel punto **lavora sulle assunzioni** con le regole di **eliminazione**:

| Ho (tra le assunzioni) | Cosa fare |
|---|---|
| $A\land B$ | $\land$E per estrarre $A$ o $B$ |
| $A\to B$ | se riesco a derivare $A$, con $\to$E ottengo $B$ |
| $A\lor B$ | $\lor$E: dimostro l'obiettivo $C$ **due volte**, una assumendo $[A]$ e una assumendo $[B]$ |

4. **Se tra le assunzioni c'è una disgiunzione**, di solito conviene usare **subito $\lor$E** con l'obiettivo corrente (*ragionamento per casi*), anche quando l'obiettivo è a sua volta una disgiunzione.
5. **Ti serve $A\to B$ ma hai solo $B$?** Usa $\to$I con **chiusura vacua** ($\varnothing$).
6. **Alla fine controlla**: ogni assunzione chiusa ha l'indice della regola che la chiude, e ogni assunzione aperta sta in $\Gamma$ (per un teorema, **nessuna** deve restare aperta).

> [!tip] Formule con più $\to$ annidate
> Per $A_1\to(A_2\to(\dots\to B))$: assumi **tutti** gli antecedenti $A_1,\dots,A_n$, deriva $B$, poi chiudi con una catena di $\to$I **in ordine inverso** (l'ultimo $\to$I chiude $A_1$). È l'Esercizio 11.193.5: $\Gamma,A_1,\dots,A_n\vdash B$ sse $\Gamma\vdash A_n\to(\dots(A_2\to(A_1\to B))\dots)$.

> [!tip] Come spiegarla a voce all'esame
> "L'obiettivo è un'implicazione, quindi l'ultima regola sarà $\to$I: assumo l'antecedente e cerco di ottenere il conseguente. Ora l'obiettivo è $C$, atomico, quindi guardo le assunzioni: ho $A\to C$, per cui mi basta derivare $A$ e applicare $\to$E..."

---

## 6. Esempi svolti

### 6.1 Esempio d'esame: B→(A→C) ⊢ A→(B→C)

**Ragionamento a ritroso:**
1. Obiettivo $A\to(B\to C)$, un'implicazione → l'ultima regola è $\to$I: assumo $[A]^2$, nuovo obiettivo $B\to C$.
2. $B\to C$ è un'implicazione → $\to$I: assumo $[B]^1$, nuovo obiettivo $C$.
3. $C$ è atomico → guardo le assunzioni: ho $B\to(A\to C)$ e $B$, quindi con $\to$E ottengo $A\to C$. Poi con $A$ e $\to$E ottengo $C$.
4. Chiudo $B$ (indice 1) e poi $A$ (indice 2). Resta aperta solo la premessa $B\to(A\to C)$, che sta in $\Gamma$. ✔

$$
\begin{prooftree}
\AxiomC{$[A]^2$}
\AxiomC{$[B]^1$}
\AxiomC{$B\to(A\to C)$}
\RightLabel{$\to$E}
\BinaryInfC{$A\to C$}
\RightLabel{$\to$E}
\BinaryInfC{$C$}
\RightLabel{$\to$I, 1}
\UnaryInfC{$B\to C$}
\RightLabel{$\to$I, 2}
\UnaryInfC{$A\to(B\to C)$}
\end{prooftree}
$$

> [!note] Variante teorema
> Applicando un ulteriore $\to$I che chiude anche $B\to(A\to C)$ si ottiene $\vdash_{ND}(B\to(A\to C))\to(A\to(B\to C))$. È l'**Esercizio aggiuntivo 2** (con $\alpha,\beta,\gamma$).

### 6.2 Esempio 11.185 del libro: ⊢ (A∧B→C)→(B→(A→C))

1. Tre implicazioni annidate: assumo $[A\land B\to C]^3$, $[B]^2$, $[A]^1$. Obiettivo: $C$.
2. Ho $A\land B\to C$: mi serve $A\land B$, che ottengo con $\land$I da $A$ e $B$.
3. $\to$E dà $C$. Chiudo nell'ordine $A$ (1), $B$ (2), $A\land B\to C$ (3).

$$
\begin{prooftree}
\AxiomC{$[A\land B\to C]^3$}
\AxiomC{$[A]^1$}
\AxiomC{$[B]^2$}
\RightLabel{$\land$I}
\BinaryInfC{$A\land B$}
\RightLabel{$\to$E}
\BinaryInfC{$C$}
\RightLabel{$\to$I, 1}
\UnaryInfC{$A\to C$}
\RightLabel{$\to$I, 2}
\UnaryInfC{$B\to(A\to C)$}
\RightLabel{$\to$I, 3}
\UnaryInfC{$(A\land B\to C)\to(B\to(A\to C))$}
\end{prooftree}
$$

(L'ordine sinistra/destra delle premesse di $\to$E non conta.)

### 6.3 Es. 11.193.3: ⊢ (A→(B→C))→(A∧B→C)

1. Assumo $[A\to(B\to C)]^2$ e $[A\land B]^1$. Obiettivo: $C$.
2. Da $A\land B$ estraggo $A$ ($\land$E(a)) e $B$ ($\land$E(b)). **Due occorrenze** di $[A\land B]^1$, chiuse insieme.
3. $A$ e $A\to(B\to C)$ danno $B\to C$; con $B$ ottengo $C$.

$$
\begin{prooftree}
\AxiomC{$[A\land B]^1$}
\RightLabel{$\land$E(b)}
\UnaryInfC{$B$}
\AxiomC{$[A\land B]^1$}
\RightLabel{$\land$E(a)}
\UnaryInfC{$A$}
\AxiomC{$[A\to(B\to C)]^2$}
\RightLabel{$\to$E}
\BinaryInfC{$B\to C$}
\RightLabel{$\to$E}
\BinaryInfC{$C$}
\RightLabel{$\to$I, 1}
\UnaryInfC{$A\land B\to C$}
\RightLabel{$\to$I, 2}
\UnaryInfC{$(A\to(B\to C))\to(A\land B\to C)$}
\end{prooftree}
$$

### 6.4 Es. aggiuntivo 11: ⊢ α∨(α∧β)→α (primo uso di ∨E)

1. Assumo $[\alpha\lor(\alpha\land\beta)]^3$. Obiettivo: $\alpha$, atomico.
2. Ho una disgiunzione → $\lor$E con obiettivo $\alpha$:
   - **caso 1**, assumo $[\alpha]^1$: ho già $\alpha$. La derivazione è la sola foglia;
   - **caso 2**, assumo $[\alpha\land\beta]^2$: con $\land$E(a) ottengo $\alpha$.
3. $\lor$E chiude 1 e 2, poi $\to$I chiude 3.

$$
\begin{prooftree}
\AxiomC{$[\alpha\lor(\alpha\land\beta)]^3$}
\AxiomC{$[\alpha]^1$}
\AxiomC{$[\alpha\land\beta]^2$}
\RightLabel{$\land$E(a)}
\UnaryInfC{$\alpha$}
\RightLabel{$\lor$E, 1, 2}
\TrinaryInfC{$\alpha$}
\RightLabel{$\to$I, 3}
\UnaryInfC{$\alpha\lor(\alpha\land\beta)\to\alpha$}
\end{prooftree}
$$

### 6.5 Es. aggiuntivo 9: ⊢ (α→γ)∨(β→γ)→(α∧β→γ)

1. Assumo $[(\alpha\to\gamma)\lor(\beta\to\gamma)]^4$ e $[\alpha\land\beta]^3$. Obiettivo: $\gamma$.
2. Ho una disgiunzione → $\lor$E con obiettivo $\gamma$:
   - **caso 1** $[\alpha\to\gamma]^1$: da $\alpha\land\beta$ estraggo $\alpha$, poi $\to$E dà $\gamma$;
   - **caso 2** $[\beta\to\gamma]^2$: da $\alpha\land\beta$ estraggo $\beta$, poi $\to$E dà $\gamma$.
3. $\lor$E (1, 2), poi $\to$I (3) e $\to$I (4).

$$
\begin{prooftree}
\AxiomC{$[(\alpha\to\gamma)\lor(\beta\to\gamma)]^4$}
\AxiomC{$[\alpha\land\beta]^3$}
\RightLabel{$\land$E(a)}
\UnaryInfC{$\alpha$}
\AxiomC{$[\alpha\to\gamma]^1$}
\RightLabel{$\to$E}
\BinaryInfC{$\gamma$}
\AxiomC{$[\alpha\land\beta]^3$}
\RightLabel{$\land$E(b)}
\UnaryInfC{$\beta$}
\AxiomC{$[\beta\to\gamma]^2$}
\RightLabel{$\to$E}
\BinaryInfC{$\gamma$}
\RightLabel{$\lor$E, 1, 2}
\TrinaryInfC{$\gamma$}
\RightLabel{$\to$I, 3}
\UnaryInfC{$\alpha\land\beta\to\gamma$}
\RightLabel{$\to$I, 4}
\UnaryInfC{$(\alpha\to\gamma)\lor(\beta\to\gamma)\to(\alpha\land\beta\to\gamma)$}
\end{prooftree}
$$

---

## 7. Forma normale

**Problema**: cercando una prova a ritroso possono comparire **loop**, cioè formule che si ripetono. Esempio: per provare $A\land B$ non posso escludere *a priori* che sia stata ottenuta con $\land$I da $A$ e $B$, a loro volta ottenute con $\land$E proprio da $A\land B$, e così via all'infinito.

### Definizioni

- **Formula massimale**: una formula che è **contemporaneamente**
  - la **conclusione** di una regola di **introduzione** di un connettivo, **e**
  - la **premessa maggiore** di una regola di **eliminazione** dello **stesso** connettivo.

  Nasce quando applico un'introduzione e subito dopo la relativa eliminazione: una deviazione inutile.
- **Derivazione in forma normale** (o *normalizzata*): una derivazione in cui **non occorrono formule massimali**. Intuitivamente non contiene occorrenze ridondanti di formule. Una derivazione non ha loop se e solo se nessuna sua formula è massimale.

### Esempio 11.195: derivazione NON normale

$$
\begin{prooftree}
\AxiomC{$[C]^1$}
\AxiomC{$[A]^2$}
\RightLabel{$\lor$I(a)}
\UnaryInfC{$A\lor B$}
\RightLabel{$\to$I, $\varnothing$}
\UnaryInfC{$C\to A\lor B$}
\RightLabel{$\to$E}
\BinaryInfC{$A\lor B$}
\RightLabel{$\to$I, 1}
\UnaryInfC{$C\to A\lor B$}
\RightLabel{$\to$I, 2}
\UnaryInfC{$A\to(C\to A\lor B)$}
\end{prooftree}
$$

Qui $C\to A\lor B$ è **massimale**: è conclusione di $\to$I e subito dopo premessa maggiore di $\to$E. Infatti $A\lor B$ e $C\to A\lor B$ compaiono due volte di seguito.

**Versione normalizzata** (stessa conclusione, stesse assunzioni):

$$
\begin{prooftree}
\AxiomC{$[A]^1$}
\RightLabel{$\lor$I(a)}
\UnaryInfC{$A\lor B$}
\RightLabel{$\to$I, $\varnothing$}
\UnaryInfC{$C\to A\lor B$}
\RightLabel{$\to$I, 1}
\UnaryInfC{$A\to(C\to A\lor B)$}
\end{prooftree}
$$

### Teorema della Forma Normale (Prawitz, 1965), Teor. 11.196

> [!important] Enunciato
> Ogni derivazione $\mathcal D$ di $A$ da assunzioni $\Gamma$ in ND può essere trasformata **in modo effettivo** in una derivazione $\mathcal D^*$ della **stessa formula** $A$ dalle **stesse assunzioni** $\Gamma$, in cui **non occorrono formule massimali**.

**Perché è importante**: garantisce che, quando cerchiamo una prova, possiamo limitarci a derivazioni **senza deviazioni né loop**, senza perdere nulla di ciò che è derivabile.

> [!info]- Per capire meglio: le "riduzioni" che eliminano una formula massimale (integrazione, non dal libro)
> La trasformazione effettiva di Prawitz elimina le formule massimali una alla volta. Le due riduzioni più semplici:
>
> **Riduzione per $\land$**: un $\land$I seguito da $\land$E(a) si sostituisce con la derivazione $\mathcal D_1$ di $A$.
> $$
> \begin{prooftree}
> \AxiomC{$\mathcal D_1$}
> \noLine
> \UnaryInfC{$A$}
> \AxiomC{$\mathcal D_2$}
> \noLine
> \UnaryInfC{$B$}
> \RightLabel{$\land$I}
> \BinaryInfC{$A\land B$}
> \RightLabel{$\land$E(a)}
> \UnaryInfC{$A$}
> \end{prooftree}
> \quad\leadsto\quad
> \begin{prooftree}
> \AxiomC{$\mathcal D_1$}
> \noLine
> \UnaryInfC{$A$}
> \end{prooftree}
> $$
> **Riduzione per $\to$**: un $\to$I seguito da $\to$E si sostituisce con $\mathcal D$, dove al posto di ogni assunzione $[A]$ si "innesta" la derivazione $\mathcal D'$ di $A$.
> $$
> \begin{prooftree}
> \AxiomC{$\mathcal D'$}
> \noLine
> \UnaryInfC{$A$}
> \AxiomC{$[A]^i$}
> \noLine
> \UnaryInfC{$\mathcal D$}
> \noLine
> \UnaryInfC{$B$}
> \RightLabel{$\to$I, $i$}
> \UnaryInfC{$A\to B$}
> \RightLabel{$\to$E}
> \BinaryInfC{$B$}
> \end{prooftree}
> \quad\leadsto\quad
> \begin{prooftree}
> \AxiomC{$\mathcal D'$}
> \noLine
> \UnaryInfC{$A$}
> \noLine
> \UnaryInfC{$\mathcal D$}
> \noLine
> \UnaryInfC{$B$}
> \end{prooftree}
> $$
> L'esempio 11.195 è un caso di riduzione per $\to$ con chiusura vacua: poiché $C$ non veniva usato, la derivazione si accorcia e basta.

> [!question] Risposta modello: "Cos'è una derivazione in forma normale?"
> Una derivazione in ND è in forma normale se non contiene **formule massimali**, cioè formule che sono insieme conclusione di un'introduzione e premessa maggiore dell'eliminazione dello stesso connettivo. Sono "deviazioni" inutili, legate ai loop nella ricerca di prove. *Esempio*: nella derivazione 11.195, $C\to A\lor B$ è massimale; eliminandola si ottiene una derivazione più corta della stessa conclusione. *Importanza*: per il Teorema di Prawitz (1965) ogni derivazione si può trasformare effettivamente in una in forma normale con stessa conclusione e stesse assunzioni, quindi nella ricerca di prove possiamo restringerci alle derivazioni normali, prive di ridondanze.

---

## 8. Proprietà di ⊢ (Lemma 11.198, fuori programma ma utile come esercizio)

Per $\Gamma\cup\{A,B,C\}\subseteq For$:
1. $A\vdash A$
2. $\Gamma\vdash B \Rightarrow \Gamma,A\vdash B$ (*monotonia*)
3. $\Gamma\vdash A$ e $\Delta,A\vdash B \Rightarrow \Gamma,\Delta\vdash B$ (*taglio/transitività*: si innesta la derivazione di $A$ al posto delle assunzioni $A$)
4. $\Gamma,A\vdash B$ oppure $\Gamma,C\vdash B \Rightarrow \Gamma,A\land C\vdash B$
5. $\Gamma\vdash A$ e $\Delta\vdash B \Rightarrow \Gamma,\Delta\vdash A\land B$
6. $\Gamma,A\vdash B$ e $\Delta,C\vdash B \Rightarrow \Gamma,\Delta,A\lor C\vdash B$
7. $\Gamma\vdash A$ oppure $\Gamma\vdash B \Rightarrow \Gamma\vdash A\lor B$
8. $\Gamma,A\vdash B \Rightarrow \Gamma\vdash A\to B$ (*teorema di deduzione*, dimostrato nel libro)
9. $\Gamma\vdash A$ e $\Delta,B\vdash C \Rightarrow \Gamma,\Delta,A\to B\vdash C$

Ciascuna è la "versione a livello di derivabilità" di una regola. **Prova di (8)**: se $\mathcal D$ deriva $B$ da $\Gamma,A$ e in $\mathcal D$ sono stati chiusi $j$ insiemi di assunzioni, applico $\to$I con indice $j+1$ chiudendo le occorrenze di $A$ e ottengo $A\to B$ da $\Gamma$.

> [!note] Correttezza e completezza (Teor. 11.194, fuori programma)
> $\Gamma\vdash_{ND}A \iff \Gamma\models A$: ND cattura esattamente la conseguenza logica. Nel corso ci si arriva passando dall'equivalenza con PK e dalla completezza (Dispensa *Completezza 2.0*).

---

## 9. Collegamento con PK (anteprima)

Per la domanda *"Dimostri l'equivalenza tra ND e PK"* (Dispensa Calcoli, Teor. 5):
1. Se $Y\vdash_{ND}\varphi$, allora $\vdash_{PK}\Gamma_Y\Rightarrow\varphi$ per ogni successione $\Gamma_Y$ degli elementi di $Y$.
2. Se $\vdash_{PK}\Gamma\Rightarrow\varphi$, allora $|\Gamma|\vdash_{ND}\varphi$, dove $|\Gamma|$ è l'insieme degli elementi di $\Gamma$.

Entrambe si provano per **induzione sul numero di vertici** dell'albero (base $n=1$, non $0$). Si traduce ogni regola di un calcolo nell'altro: in dispensa sono trattati i casi $\land$I, $\land$E(a), $\to$I (ND→PK) e $\land$s, $\to$d (PK→ND). Corrispondenze chiave: **$\to$I ↔ $\to$d**, **$\land$I ↔ $\land$d**, **$\land$E ↔ $\land$s + cut**. Dimostrazione completa in [[05 - Calcolo PK (Sequenti)#7. Equivalenza tra ND e PK (dispensa Calcoli, Teor. 5)|PK, §7]].

---

## 10. Esercizi

> [!tip] Esercizi svolti in sessione
> Tutti gli esercizi aggiuntivi sono risolti, con gli errori tipici, in [[02 - Esercizi ND]].

### Da fare (Esercizi aggiuntivi, tutti $\vdash_{ND}$)

Già svolti sopra: **2** (≈ §6.1), **9** (§6.5), **11** (§6.4).

- **1.** $(\alpha\to\beta)\to((\alpha\to\gamma)\to(\beta\to(\alpha\to\gamma)))$
- **3.** $((\alpha\to\beta)\to(\alpha\to\gamma))\to(\alpha\to(\beta\to\gamma))$
- **4.** $(\alpha\to\gamma)\to(\alpha\to(\beta\to\gamma))$
- **5.** $((\alpha\to\beta)\to(\beta\to\alpha))\to(\beta\to\alpha)$
- **6.** $(\alpha\to\beta)\to(\alpha\land\gamma\to\beta\land\gamma)$
- **7.** $(\alpha\to\beta)\to(\alpha\lor\gamma\to\beta\lor\gamma)$
- **8.** $(\alpha\to\beta\land\gamma)\to(\alpha\to\beta)\land(\alpha\to\gamma)$
- **10.** $(\alpha\to\beta)\lor(\alpha\to\gamma)\to(\alpha\to\beta\lor\gamma)$

Dal libro (Es. 11.193, senza $\neg$): **3** (svolto, §6.3), **5** e **7** (generali, con $\Gamma$).

> [!hint]- Suggerimenti (aprili solo se bloccato)
> - **1**: dopo aver assunto gli antecedenti, $\alpha\to\gamma$ è già un'assunzione. Basta un $\to$I **vacuo** per $\beta$.
> - **3**: assumi $(\alpha\to\beta)\to(\alpha\to\gamma)$, $\alpha$, $\beta$. Da $\beta$ ottieni $\alpha\to\beta$ con $\to$I **vacuo**, poi due $\to$E.
> - **4**: da $\alpha$ e $\alpha\to\gamma$ ottieni $\gamma$, poi $\to$I vacuo per $\beta$.
> - **5**: come il 3. Da $\beta$ ottieni $\alpha\to\beta$ (vacuo), $\to$E dà $\beta\to\alpha$, con $\beta$ ottieni $\alpha$.
> - **6**: assumi $\alpha\land\gamma$, estrai entrambi, $\to$E su $\alpha$, poi $\land$I.
> - **7**: $\lor$E su $\alpha\lor\gamma$ con obiettivo $\beta\lor\gamma$. Caso $\alpha$: $\to$E poi $\lor$I(a); caso $\gamma$: $\lor$I(b).
> - **8**: l'obiettivo dopo il primo $\to$I è una congiunzione, quindi $\land$I di due rami, ciascuno con il suo $\to$I (usa **indici diversi** per le due assunzioni di $\alpha$).
> - **10**: assumi la disgiunzione e $\alpha$. $\lor$E con obiettivo $\beta\lor\gamma$, poi in ciascun caso $\to$E e il $\lor$I giusto.

---

## 11. Errori comuni

- **Dimenticare gli indici** o metterne di sbagliati: ogni $[A]^i$ deve corrispondere a un'applicazione di $\to$I / $\lor$E / RAA con lo stesso $i$.
- **Lasciare assunzioni aperte** in un teorema ($\vdash A$ richiede che siano **tutte chiuse**).
- **Usare un'assunzione fuori dal suo ramo**: in $\lor$E, $[A]^i$ si usa solo nel ramo sinistro e $[B]^j$ solo in quello destro.
- **Provare $\lor$I troppo presto**: per $A\lor B$ spesso non si può derivare né $A$ né $B$ da soli. Prima si fa $\lor$E su una disgiunzione tra le ipotesi.
- **Confondere ND con H**: in ND **nessun assioma**, e le derivazioni sono **alberi**, non sequenze.
- **Dimenticare la chiusura vacua** quando serve un'implicazione il cui antecedente non si usa.

---

## 12. Autoverifica (ripetizione dilazionata)

> [!question]- Quali sono le differenze principali tra ND e il calcolo H?
> ND non ha assiomi, solo regole di introduzione/eliminazione, e le derivazioni sono alberi con assunzioni che possono essere chiuse. H ha 3 schemi di assiomi e la sola regola MP, e le derivazioni sono sequenze finite di formule.

> [!question]- Quali regole di ND chiudono assunzioni?
> $\to$I, $\lor$E, RAA. Possono chiudere un numero qualsiasi di occorrenze, anche zero (chiusura vacua, $\varnothing$).

> [!question]- Cos'è una premessa maggiore?
> In una regola di eliminazione, la premessa che contiene il connettivo eliminato (es. $A\to B$ in $\to$E, $A\lor B$ in $\lor$E). Le altre sono minori.

> [!question]- Differenza tra derivazione e dimostrazione in ND?
> Una derivazione può avere assunzioni aperte ($\Gamma\vdash A$). Una dimostrazione ha tutte le assunzioni chiuse ($\vdash A$, $A$ è un teorema).

> [!question]- Cos'è una formula massimale? E una derivazione normale?
> Massimale: conclusione di un'introduzione e premessa maggiore dell'eliminazione dello stesso connettivo. Normale: senza formule massimali. Teorema di Prawitz (1965): ogni derivazione si può trasformare effettivamente in una normale, con stessa conclusione e stesse assunzioni.

> [!question]- Perché si può chiudere vacuamente un'assunzione?
> Se ho una prova di $A$ che non dipende da $B$, a maggior ragione ne ho una in cui $A$ dipende (banalmente) da $B$. Così si deriva per esempio $A\to(B\to A)$.

> [!question]- Perché EFQ si potrebbe omettere da ND?
> È derivabile: da $A$ e $\neg A$ si applica RAA chiudendo vacuamente $[\neg B]$ e si ottiene $B$ (Oss. 11.188).

> [!question]- Qual è il limite di ND nella ricerca delle prove?
> Non offre una strategia effettiva (corretta e terminante): non tiene traccia delle assunzioni e la ricerca a ritroso può entrare in loop. PK supera questo limite.

> [!question]- Strategia per derivare A→B? E per usare un'ipotesi A∨B?
> $A\to B$: assumi $[A]$, deriva $B$, applica $\to$I. Ipotesi $A\lor B$: $\lor$E, cioè deriva l'obiettivo sia da $[A]$ sia da $[B]$.
