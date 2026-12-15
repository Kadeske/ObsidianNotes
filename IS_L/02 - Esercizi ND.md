---
tags: [IS_L, logica, ND, esercizi]
fonti: "Esercizi aggiuntivi (con α,β,γ → A,B,C); Possibili domande d'esame; sessioni di esercizio"
---
# Esercizi svolti: Calcolo ND

Teoria e strategia: [[01 - Calcolo ND (Deduzione Naturale)]]. Le lettere $\alpha,\beta,\gamma$ degli *Esercizi aggiuntivi* sono scritte qui come $A,B,C$.

> [!tip] Come usare questo file
> Le soluzioni sono **chiuse**. Per ogni esercizio:
> 1. leggi solo l'enunciato e prova a fare l'albero su carta;
> 2. **spiega a voce** ogni passaggio, come all'esame;
> 3. apri la soluzione e confronta, anche gli **indici**.
>
> Se sbagli, segna l'esercizio come "da rifare" e riprendilo qualche giorno dopo.

## Metodo (riassunto)

1. **Obiettivo e connettivo principale.** Implicazione: $\to$I, assumi l'antecedente. Congiunzione: $\land$I, due rami.
2. **Inventario:** le assunzioni sono **solo gli antecedenti** aperti con $\to$I, più le premesse del testo. Il lato destro di un'implicazione è un **obiettivo**, mai un'assunzione.
3. **L'obiettivo è già tra le assunzioni?** Fermati lì, anche se non è atomico.
4. **Obiettivo atomico:** cerca l'assunzione che lo contiene e usa le eliminazioni. Ogni $\to$E crea un nuovo sotto-obiettivo: l'antecedente.
5. **Disgiunzione tra le assunzioni:** prima $\lor$E (per casi), poi $\lor$I dentro ciascun caso.
6. **Ti serve $X\to Y$ e hai già $Y$:** $\to$I con chiusura **vacua** ($\varnothing$).
7. **Scendi:** ogni $\to$I chiude l'**antecedente** dell'implicazione che produce.

> [!check] Controllo finale (da fare sempre)
> - Ogni **foglia** ha parentesi e indice, e sotto di lei c'è una regola con quell'indice. Le uniche foglie senza indice sono le **premesse** date dal testo.
> - Per ogni $\to$I: l'antecedente compare tra le foglie sopra? Se sì, metti l'indice; se no, scrivi $\varnothing$.
> - Lo **stesso indice** non compare accanto a due regole diverse.
> - Nell'ultima riga c'è solo la formula, senza $\vdash$.

---

## Livello 1: solo implicazione

### Es. 1: $\vdash A\to(B\to A)$
**Allena:** la chiusura vacua.

> [!success]- Soluzione
> Assumo $A$ (obiettivo $B\to A$), poi assumo $B$ (obiettivo $A$). $A$ è già un'assunzione. Scendendo, il primo $\to$I non trova $B$ tra le foglie, quindi chiude in modo vacuo.
> $$
> \begin{prooftree}
> \AxiomC{$[A]^1$}
> \RightLabel{$\to$I, $\varnothing$}
> \UnaryInfC{$B\to A$}
> \RightLabel{$\to$I, 1}
> \UnaryInfC{$A\to(B\to A)$}
> \end{prooftree}
> $$
> È l'assioma A1 di HK, che in ND è un teorema.

### Es. 2: $\vdash (A\to B)\to((B\to C)\to(A\to C))$
**Allena:** la catena di $\to$E (transitività).

> [!success]- Soluzione
> Inventario: $A\to B$, $B\to C$, $A$. Obiettivo $C$, che si ottiene da $B\to C$ se ho $B$; $B$ si ottiene da $A\to B$ se ho $A$, e $A$ ce l'ho.
> $$
> \begin{prooftree}
> \AxiomC{$[A]^1$}
> \AxiomC{$[A\to B]^3$}
> \RightLabel{$\to$E}
> \BinaryInfC{$B$}
> \AxiomC{$[B\to C]^2$}
> \RightLabel{$\to$E}
> \BinaryInfC{$C$}
> \RightLabel{$\to$I, 1}
> \UnaryInfC{$A\to C$}
> \RightLabel{$\to$I, 2}
> \UnaryInfC{$(B\to C)\to(A\to C)$}
> \RightLabel{$\to$I, 3}
> \UnaryInfC{$(A\to B)\to((B\to C)\to(A\to C))$}
> \end{prooftree}
> $$

> [!warning] Errore fatto: "come derivo $B\to C$?"
> $B\to C$ è un'**assunzione**: non va derivata, va **chiusa** con il $\to$I che l'ha introdotta. **Derivare** riguarda gli obiettivi, **chiudere** riguarda le assunzioni.

### Es. 3 (agg. 4): $\vdash (A\to C)\to(A\to(B\to C))$
**Allena:** $\to$E combinata con la chiusura vacua.

> [!success]- Soluzione
> Inventario: $A\to C$, $A$, $B$. Obiettivo $C$, che ottengo da $A$ e $A\to C$. $B$ non serve, quindi la sua chiusura è vacua.
> $$
> \begin{prooftree}
> \AxiomC{$[A]^1$}
> \AxiomC{$[A\to C]^2$}
> \RightLabel{$\to$E}
> \BinaryInfC{$C$}
> \RightLabel{$\to$I, $\varnothing$}
> \UnaryInfC{$B\to C$}
> \RightLabel{$\to$I, 1}
> \UnaryInfC{$A\to(B\to C)$}
> \RightLabel{$\to$I, 2}
> \UnaryInfC{$(A\to C)\to(A\to(B\to C))$}
> \end{prooftree}
> $$

> [!warning] Errore fatto: mettere $B\to C$ nell'inventario
> Con $\to$I si assume solo l'**antecedente**. $B\to C$ è il conseguente di $A\to(B\to C)$, quindi è un **obiettivo**, che diventa a sua volta "assumo $B$, cerco $C$".

### Es. 4 (agg. 1): $\vdash (A\to B)\to((A\to C)\to(B\to(A\to C)))$
**Allena:** accorgersi che l'obiettivo è già tra le assunzioni.

> [!success]- Soluzione
> Dopo aver assunto $A\to B$, $A\to C$ e $B$, l'obiettivo $A\to C$ **è già un'assunzione**. $A\to B$ e $B$ non servono, quindi le loro chiusure sono vacue.
> $$
> \begin{prooftree}
> \AxiomC{$[A\to C]^1$}
> \RightLabel{$\to$I, $\varnothing$}
> \UnaryInfC{$B\to(A\to C)$}
> \RightLabel{$\to$I, 1}
> \UnaryInfC{$(A\to C)\to(B\to(A\to C))$}
> \RightLabel{$\to$I, $\varnothing$}
> \UnaryInfC{$(A\to B)\to((A\to C)\to(B\to(A\to C)))$}
> \end{prooftree}
> $$
> **Versione più lunga, anch'essa corretta** (smonta e ricostruisce $A\to C$):
> $$
> \begin{prooftree}
> \AxiomC{$[A]^1$}
> \AxiomC{$[A\to C]^2$}
> \RightLabel{$\to$E}
> \BinaryInfC{$C$}
> \RightLabel{$\to$I, 1}
> \UnaryInfC{$A\to C$}
> \RightLabel{$\to$I, $\varnothing$}
> \UnaryInfC{$B\to(A\to C)$}
> \RightLabel{$\to$I, 2}
> \UnaryInfC{$(A\to C)\to(B\to(A\to C))$}
> \RightLabel{$\to$I, $\varnothing$}
> \UnaryInfC{$(A\to B)\to((A\to C)\to(B\to(A\to C)))$}
> \end{prooftree}
> $$
> È in forma normale: $\to$E seguita da $\to$I non crea formule massimali, che nascono solo da un'introduzione seguita dall'eliminazione.

### Es. 5 (agg. 3): $\vdash ((A\to B)\to(A\to C))\to(A\to(B\to C))$
**Allena:** la chiusura vacua **a metà** della derivazione, per costruire un antecedente che manca.

> [!success]- Soluzione
> Inventario: $(A\to B)\to(A\to C)$, $A$, $B$. Obiettivo $C$. Mi servirebbe $A\to C$, che ottengo dalla prima assunzione se ho $A\to B$. Ho solo $B$, quindi costruisco $A\to B$ con un $\to$I **vacuo**.
> $$
> \begin{prooftree}
> \AxiomC{$[A]^1$}
> \AxiomC{$[B]^3$}
> \RightLabel{$\to$I, $\varnothing$}
> \UnaryInfC{$A\to B$}
> \AxiomC{$[(A\to B)\to(A\to C)]^2$}
> \RightLabel{$\to$E}
> \BinaryInfC{$A\to C$}
> \RightLabel{$\to$E}
> \BinaryInfC{$C$}
> \RightLabel{$\to$I, 3}
> \UnaryInfC{$B\to C$}
> \RightLabel{$\to$I, 1}
> \UnaryInfC{$A\to(B\to C)$}
> \RightLabel{$\to$I, 2}
> \UnaryInfC{$((A\to B)\to(A\to C))\to(A\to(B\to C))$}
> \end{prooftree}
> $$

> [!warning] Errore fatto: indice 1 sul $\to$I vacuo
> Una regola chiude solo assunzioni che stanno **sopra di lei nel suo ramo**. Sopra il $\to$I che produce $A\to B$ c'è solo $B$: la $[A]^1$ sta in un altro ramo. Quindi va scritto $\varnothing$. **Spia dell'errore:** lo stesso indice accanto a due regole diverse.

### Es. 6 (agg. 5): $\vdash ((A\to B)\to(B\to A))\to(B\to A)$
**Allena:** la chiusura vacua a metà, con un'assunzione usata due volte.

> [!success]- Soluzione
> Inventario: $(A\to B)\to(B\to A)$, $B$. Obiettivo $A$. Da $B$ costruisco $A\to B$ (vacuo), ottengo $B\to A$ e, con $B$, arrivo ad $A$. $B$ è usata **due volte** ed è chiusa da un solo $\to$I.
> $$
> \begin{prooftree}
> \AxiomC{$[B]^1$}
> \AxiomC{$[B]^1$}
> \RightLabel{$\to$I, $\varnothing$}
> \UnaryInfC{$A\to B$}
> \AxiomC{$[(A\to B)\to(B\to A)]^2$}
> \RightLabel{$\to$E}
> \BinaryInfC{$B\to A$}
> \RightLabel{$\to$E}
> \BinaryInfC{$A$}
> \RightLabel{$\to$I, 1}
> \UnaryInfC{$B\to A$}
> \RightLabel{$\to$I, 2}
> \UnaryInfC{$((A\to B)\to(B\to A))\to(B\to A)$}
> \end{prooftree}
> $$

> [!warning] Errore fatto: una $B$ senza parentesi né indice
> Ogni occorrenza di un'assunzione è una foglia, e va chiusa. Senza $[\;]^1$ la seconda $B$ resta aperta, e avresti dimostrato solo $B\vdash\dots$, non un teorema.

---

## Livello 2: congiunzione

### Es. 7 (agg. 6): $\vdash (A\to B)\to(A\land C\to B\land C)$
**Allena:** $\land$I letta a ritroso (due rami) e $\land$E.

> [!success]- Soluzione
> Inventario: $A\to B$, $A\land C$. Obiettivo $B\land C$, quindi $\land$I con due rami:
> - $B$: da $A\to B$, mi serve $A$, che estraggo da $A\land C$ con $\land$E(a);
> - $C$: lo estraggo da $A\land C$ con $\land$E(b).
>
> $A\land C$ è usata due volte, con lo stesso indice (chiusura multipla).
> $$
> \begin{prooftree}
> \AxiomC{$[A\land C]^1$}
> \RightLabel{$\land$E(a)}
> \UnaryInfC{$A$}
> \AxiomC{$[A\to B]^2$}
> \RightLabel{$\to$E}
> \BinaryInfC{$B$}
> \AxiomC{$[A\land C]^1$}
> \RightLabel{$\land$E(b)}
> \UnaryInfC{$C$}
> \RightLabel{$\land$I}
> \BinaryInfC{$B\land C$}
> \RightLabel{$\to$I, 1}
> \UnaryInfC{$A\land C\to B\land C$}
> \RightLabel{$\to$I, 2}
> \UnaryInfC{$(A\to B)\to(A\land C\to B\land C)$}
> \end{prooftree}
> $$

### Es. 8 (agg. 8): $\vdash (A\to B\land C)\to(A\to B)\land(A\to C)$
**Allena:** un $\to$I **dentro ciascun ramo** di $\land$I. Si legge $(A\to(B\land C))\to((A\to B)\land(A\to C))$.

> [!success]- Soluzione
> Dopo il primo $\to$I l'obiettivo è una congiunzione, quindi $\land$I. Ogni ramo è un'implicazione e ha il **suo** $\to$I: assumo $A$ separatamente nei due rami, con indici diversi.
> $$
> \begin{prooftree}
> \AxiomC{$[A]^1$}
> \AxiomC{$[A\to B\land C]^3$}
> \RightLabel{$\to$E}
> \BinaryInfC{$B\land C$}
> \RightLabel{$\land$E(a)}
> \UnaryInfC{$B$}
> \RightLabel{$\to$I, 1}
> \UnaryInfC{$A\to B$}
> \AxiomC{$[A]^2$}
> \AxiomC{$[A\to B\land C]^3$}
> \RightLabel{$\to$E}
> \BinaryInfC{$B\land C$}
> \RightLabel{$\land$E(b)}
> \UnaryInfC{$C$}
> \RightLabel{$\to$I, 2}
> \UnaryInfC{$A\to C$}
> \RightLabel{$\land$I}
> \BinaryInfC{$(A\to B)\land(A\to C)$}
> \RightLabel{$\to$I, 3}
> \UnaryInfC{$(A\to B\land C)\to(A\to B)\land(A\to C)$}
> \end{prooftree}
> $$
> **Indici:** le due $A$ sono chiuse da **due** $\to$I diversi, quindi indici 1 e 2. Le due $A\to B\land C$ sono chiuse dallo **stesso** $\to$I, quindi indice 3.

> [!warning] Errore fatto: "non ho assunto $A$, come faccio?"
> $A\to B$ e $A\to C$ sono **obiettivi** implicativi: $A$ si assume lì, dentro ciascun ramo, con il $\to$I di quel ramo.

---

## Livello 3: disgiunzione

### Es. 9 (agg. 7): $\vdash (A\to B)\to(A\lor C\to B\lor C)$
**Allena:** $\lor$E prima di $\lor$I. 🔁 **Da rifare senza aiuto.**

> [!success]- Soluzione
> Obiettivo $B\lor C$: con $\lor$I non posso scegliere, perché non so quale caso di $A\lor C$ valga. Quindi prima $\lor$E su $A\lor C$:
> - **caso $[A]^1$:** $\to$E dà $B$, poi $\lor$I(a) dà $B\lor C$;
> - **caso $[C]^2$:** $\lor$I(b) dà subito $B\lor C$.
> $$
> \begin{prooftree}
> \AxiomC{$[A\lor C]^3$}
> \AxiomC{$[A]^1$}
> \AxiomC{$[A\to B]^4$}
> \RightLabel{$\to$E}
> \BinaryInfC{$B$}
> \RightLabel{$\lor$I(a)}
> \UnaryInfC{$B\lor C$}
> \AxiomC{$[C]^2$}
> \RightLabel{$\lor$I(b)}
> \UnaryInfC{$B\lor C$}
> \RightLabel{$\lor$E, 1, 2}
> \TrinaryInfC{$B\lor C$}
> \RightLabel{$\to$I, 3}
> \UnaryInfC{$A\lor C\to B\lor C$}
> \RightLabel{$\to$I, 4}
> \UnaryInfC{$(A\to B)\to(A\lor C\to B\lor C)$}
> \end{prooftree}
> $$

### Es. 10 (agg. 10): $\vdash (A\to B)\lor(A\to C)\to(A\to B\lor C)$
**Allena:** $\lor$E su un'ipotesi complessa, e capire chi chiude cosa. 🔁 **Da rifare senza aiuto.**

> [!success]- Soluzione
> Inventario: $(A\to B)\lor(A\to C)$, $A$. $\lor$E con obiettivo $B\lor C$:
> - **caso $[A\to B]^1$:** con $A$ ottengo $B$, poi $\lor$I(a);
> - **caso $[A\to C]^2$:** con $A$ ottengo $C$, poi $\lor$I(b).
> $$
> \begin{prooftree}
> \AxiomC{$[(A\to B)\lor(A\to C)]^4$}
> \AxiomC{$[A]^3$}
> \AxiomC{$[A\to B]^1$}
> \RightLabel{$\to$E}
> \BinaryInfC{$B$}
> \RightLabel{$\lor$I(a)}
> \UnaryInfC{$B\lor C$}
> \AxiomC{$[A]^3$}
> \AxiomC{$[A\to C]^2$}
> \RightLabel{$\to$E}
> \BinaryInfC{$C$}
> \RightLabel{$\lor$I(b)}
> \UnaryInfC{$B\lor C$}
> \RightLabel{$\lor$E, 1, 2}
> \TrinaryInfC{$B\lor C$}
> \RightLabel{$\to$I, 3}
> \UnaryInfC{$A\to B\lor C$}
> \RightLabel{$\to$I, 4}
> \UnaryInfC{$(A\to B)\lor(A\to C)\to(A\to B\lor C)$}
> \end{prooftree}
> $$

> [!warning] Punto delicato: chi chiude la disgiunzione?
> $\lor$E chiude le assunzioni **dei due casi** ($A\to B$ e $A\to C$), **non** la disgiunzione su cui lavora. Quella, essendo un'assunzione, la chiude un $\to$I più in basso. L'ordine dei $\to$I segue la formula: prima $A$, poi la disgiunzione.

---

## Livello 4: con premesse (domanda d'esame)

### Es. 11: $B\to(A\to C)\;\vdash_{ND}\;A\to(B\to C)$
**Allena:** le premesse aperte. È una **domanda d'esame** (PL 126-135).

> [!success]- Soluzione
> La premessa $B\to(A\to C)$ si usa come foglia **senza parentesi né indice**: resta aperta fino alla fine. $A$ e $B$ le assumo io e le chiudo.
> $$
> \begin{prooftree}
> \AxiomC{$[A]^2$}
> \AxiomC{$[B]^1$}
> \AxiomC{$B\to(A\to C)$}
> \RightLabel{$\to$E}
> \BinaryInfC{$A\to C$}
> \RightLabel{$\to$E}
> \BinaryInfC{$C$}
> \RightLabel{$\to$I, 1}
> \UnaryInfC{$B\to C$}
> \RightLabel{$\to$I, 2}
> \UnaryInfC{$A\to(B\to C)$}
> \end{prooftree}
> $$
> **Spiegazione a voce:** "L'obiettivo è un'implicazione, quindi uso $\to$I: assumo $A$ e cerco $B\to C$. Anche questa è un'implicazione: assumo $B$ e cerco $C$. $C$ è atomico, quindi guardo cosa ho: dalla premessa e da $B$ ottengo $A\to C$ con $\to$E, e con $A$ ottengo $C$. Scendendo, il primo $\to$I chiude $B$ e il secondo chiude $A$. Resta aperta solo la premessa, come richiesto."

> [!note] Premessa vs assunzione
> | | Premessa (a sinistra di $\vdash$) | Assunzione per $\to$I / $\lor$E |
> |---|---|---|
> | Chi la introduce | il testo | tu |
> | Alla fine | **aperta** | **chiusa** |
> | Come si scrive | $B\to(A\to C)$ | $[A]^1$ |
>
> All'esame è meglio dire "la do per data" o "è un'assunzione aperta", non "è vera".

---

## Svolti nella nota di teoria
- **Agg. 2** $(A\to(B\to C))\to(B\to(A\to C))$: variante dell'Es. 11 → [[01 - Calcolo ND (Deduzione Naturale)#6.1 Esempio d'esame B→(A→C) ⊢ A→(B→C)|§6.1]]
- **Agg. 9** $(A\to C)\lor(B\to C)\to(A\land B\to C)$ → §6.5
- **Agg. 11** $A\lor(A\land B)\to A$ → §6.4
- **Libro 11.185** e **11.193.3** → §6.2, §6.3

## Da fare
- [ ] Rifare l'**Es. 9** e l'**Es. 10** senza guardare la soluzione.
- [ ] Rifare l'**Es. 11** spiegandolo a voce, senza leggere.
- [ ] Rifare gli **agg. 2, 9, 11** senza aprire la nota.
