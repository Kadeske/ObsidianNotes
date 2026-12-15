---
tags: [IS_L, logica, dimostrazioni, esame, ripasso]
fonti: "Programma 25/26; Percorsi di logica pp. 42-43, 57-80, 126-145; Dispensa Calcoli; Dispensa Completezza 2.0; Possibili domande d'esame"
---
# Dimostrazioni richieste

Punto 3 della [[00 - Indice|scaletta]]: **trovare** le dimostrazioni in programma e **memorizzarle**.

---

## 0. L'elenco

Ho controllato tutto il materiale in programma. Ecco cosa contiene davvero una dimostrazione da saper ripetere.

| # | Dimostrazione | Modulo | Fonte | Priorità |
|---|---|---|---|---|
| 1 | Principio d'induzione | 2 | PL pp. 42-43 | bassa |
| 2 | Teorema 1: eliminazione dell'identità in PK | 2 | Dispensa Calcoli | media |
| 3 | **Teorema 5: equivalenza ND-PK** | 2 | Dispensa Calcoli | **alta** (domanda d'esame) |
| 4 | Teorema 3: correttezza di HK | 3 | Completezza 2.0 | alta |
| 5 | Lemma 4: consistenza e contraddizioni | 3 | Completezza 2.0 | media |
| 6 | Lemma 5: soddisfacibile ⇒ consistente | 3 | Completezza 2.0 | media |
| 7 | Lemma 6: inconsistenza e negazione | 3 | Completezza 2.0 | media |
| 8 | Lemma 7: Lindenbaum | 3 | Completezza 2.0 | alta |
| 9 | Lemma 8: chiusura deduttiva | 3 | Completezza 2.0 | media |
| 10 | Lemma 9: clausole omofoniche | 3 | Completezza 2.0 | alta |
| 11 | Lemma 10: valutazione canonica | 3 | Completezza 2.0 | alta |
| 12 | **Teorema 11: completezza di HK** | 3 | Completezza 2.0 | **alta** |

**Da saper spiegare, non dimostrare:** le dimostrazioni HK già fatte (T1, T2), in [[04 - HK - Definizioni e dimostrazioni]].

> [!note] Cosa NON va dimostrato
> - **Capitolo "La logica proposizionale" (pp. 57-80):** tutte le dimostrazioni del capitolo sono escluse dal programma (Lemma 6.90, Lemma 7.103, Teoremi 7.109 e 7.110, Lemma 7.114). Restano **solo definizioni**: formula, convenzione sulle parentesi, sottoformula, tavole di verità, tautologia, valutazione, conseguenza logica.
> - **ND (§3.11):** il Teorema di forma normale è solo enunciato; il Teorema 11.194 e il Lemma 11.198 sono esclusi.
> - **PK (§3.12):** il programma si ferma al §3.12.1, che contiene solo esempi.
> - **Dispensa Completezza:** il **teorema di deduzione** (Teor. 1) e il **Lemma 2** sono enunciati senza dimostrazione. Vanno conosciuti perché si usano negli altri lemmi.
>
> Le domande d'esame che ho riguardano solo i moduli 1 e 2. Che per il modulo 3 si chiedano le dimostrazioni è una mia deduzione dal programma ("Dispensa Completezza 2.0: tutta"): verifica con il docente o con gli appunti.

---

## Metodo di memorizzazione

Per ogni dimostrazione il file dà quattro livelli. Studiali in quest'ordine:
1. **Enunciato:** va saputo a memoria, parola per parola.
2. **Idea in una frase:** il "perché funziona".
3. **Scheletro:** i 3-6 passaggi chiave. È questo che si memorizza.
4. **Dimostrazione completa** (a scomparsa o nel file collegato): si ricostruisce dallo scheletro.

> [!tip] Ripetizione dilazionata + Feynman
> - **Feynman:** chiudi il file e spiega la dimostrazione ad alta voce, come a un compagno che non la conosce. Dove ti blocchi o dici "e quindi..." senza sapere perché, torna allo scheletro.
> - **Ripetizione:** ripeti ogni dimostrazione dopo **1, 3, 7 e 14 giorni**. Ogni volta parti dalla domanda in fondo alla sezione, senza guardare.
> - **Ordine consigliato:** prima il blocco del modulo 2 (1-3), poi la correttezza (4), poi la catena della completezza (5-12) **nell'ordine**, perché ogni lemma usa i precedenti.

---

## Parte A: modulo 2

### A1. Principio d'induzione (PL pp. 42-43)

**Enunciato.** Sia $P$ una proprietà e $x_0,x_1,\dots$ una successione ordinata secondo gli indici. Se
- **(B) base:** $x_0$ soddisfa $P$;
- **(P) passo induttivo:** per ogni $n$, se $P(x_n)$ allora $P(x_{n+1})$;

allora **(C) conclusione:** per ogni $n$, $P(x_n)$ è vero. L'antecedente di (P) si chiama **ipotesi induttiva**.

**Idea:** se esistesse un controesempio, ce ne sarebbe uno **minimo**, ma il passo induttivo lo esclude.

**Scheletro (perché il principio è valido):**
1. Per assurdo: (B) e (P) veri, (C) falso.
2. Allora l'insieme $S=\{x_k:\ P(x_k)\text{ è falso}\}$ non è vuoto.
3. $\mathbb N$ è **ben fondato**: $S$ ha un elemento minimo $x_j$.
4. Per (B), $x_j\ne x_0$, quindi $x_{j-1}$ esiste e, per minimalità, $P(x_{j-1})$ è vero.
5. Per (P), $P(x_j)$ è vero: contraddizione.

> [!info] Varianti usate nel corso
> - **Induzione completa (forte):** l'ipotesi induttiva vale per **tutti** i casi minori di $n$, non solo per $n-1$. Le dimostrazioni dei Teoremi 1, 3, 5 e del Lemma 10 usano questa forma ("al massimo $m$").
> - **Su cosa si fa induzione:** numero di connettivi di una formula (Teor. 1, Lemma 10), numero di vertici di un albero (Teor. 5), lunghezza di una derivazione (Teor. 3).
> - **Definizioni induttive:** un insieme si costruisce da oggetti "primitivi" più regole per generarne di nuovi. È così che sono definite le formule.

> [!question]- Ripasso A1
> Enuncia il principio d'induzione e spiega perché è valido.

### A2. Teorema 1: eliminazione dell'identità (Dispensa Calcoli)

**Enunciato.** Per ogni formula $\alpha$: $\vdash_{PK}\alpha\Rightarrow\alpha$.

**Idea:** l'assioma vale solo per le variabili; per le formule composte si "ricostruisce" $\alpha\Rightarrow\alpha$ dai pezzi.

**Scheletro:**
1. **Induzione sul numero di connettivi** di $\alpha$.
2. **Base:** $\alpha$ è una variabile, quindi $\alpha\Rightarrow\alpha$ è un assioma.
3. **Passo:** per ipotesi induttiva le sottoformule immediate soddisfano già $\beta\Rightarrow\beta$, $\gamma\Rightarrow\gamma$.
4. Un caso per connettivo: si sistemano i contesti con indebolimenti e scambi, poi si applicano **le due regole del connettivo** (sinistra e destra).

**Dimostrazione completa** con i quattro alberi: [[05 - Calcolo PK (Sequenti)]], §6.

> [!question]- Ripasso A2
> Enuncia il Teorema 1. Perché serve? Disegna il caso $\alpha=\beta\land\gamma$.

### A3. Teorema 5: equivalenza tra ND e PK (Dispensa Calcoli) ⭐

**Definizioni da sapere prima:** successione, **supporto** $|\sigma|$ (gli elementi di $\sigma$ senza ordine né ripetizioni), **$Y$-successione** $\Gamma_Y$ (gli elementi di $Y$ una volta ciascuno, in un ordine qualsiasi).

**Enunciato.**
1. Se $Y\vdash_{ND}\varphi$, allora $\vdash_{PK}\Gamma_Y\Rightarrow\varphi$ per ogni $Y$-successione $\Gamma_Y$.
2. Se $\vdash_{PK}\Gamma\Rightarrow\varphi$, allora $|\Gamma|\vdash_{ND}\varphi$.

**Idea:** ogni regola di un calcolo si simula nell'altro. Introduzioni ND ↔ regole a destra di PK; eliminazioni ND ↔ regole a sinistra (+ cut).

**Scheletro di (1), ND → PK:**
1. **Induzione sul numero di vertici** della derivazione ND (minimo **1**, non 0).
2. **Base:** un vertice solo, quindi $\varphi\in Y$. Teorema 1 dà $\varphi\Rightarrow\varphi$; con is, ss si ottiene $\Gamma_Y\Rightarrow\varphi$.
3. **Passo,** un caso per regola ND (la dispensa ne fa tre):
   - **$\land$I** → ipotesi induttiva sui due rami + **$\land$d**;
   - **$\land$E(a)** → ipotesi induttiva dà $\Gamma_Y\Rightarrow\psi\land\chi$; si costruisce $\psi\land\chi\Rightarrow\psi$; **cut**;
   - **$\to$I** → ipotesi induttiva dà $\psi,\Gamma_Y\Rightarrow\chi$; **$\to$d**.

**Scheletro di (2), PK → ND:**
1. **Induzione sul numero di vertici** della dimostrazione PK (minimo 1).
2. **Base:** il sequente è un assioma $\varphi\Rightarrow\varphi$; in ND la sola foglia $\varphi$ deriva $\varphi$ da $\{\varphi\}$.
3. **Passo,** un caso per regola PK (la dispensa ne fa due):
   - **$\land$s** → nella derivazione ND data dall'ipotesi induttiva, ogni foglia $\psi$ (o $\chi$) si sostituisce con $\psi\land\chi$ + **$\land$E(a)** (o **$\land$E(b)**);
   - **$\to$d** → ipotesi induttiva dà una derivazione di $\chi$ da $\psi,\Gamma$; **$\to$I** chiude $\psi$.

**Dimostrazione completa:** [[05 - Calcolo PK (Sequenti)]], §7.

> [!question]- Ripasso A3
> Enuncia il Teorema 5 con le definizioni di supporto e $Y$-successione. Su cosa si fa l'induzione e perché il caso base è $n=1$? Come si traducono $\land$E(a) verso PK e $\land$s verso ND?

---

## Parte B: modulo 3, il teorema di adeguatezza per HK

### La mappa

> [!abstract] Cosa si dimostra
> **Adeguatezza:** $\Gamma\vdash_{HK}\alpha$ **se e solo se** $\Gamma\models_{HK}\alpha$. In particolare i teoremi di HK sono **tutte e sole le tautologie**.
> - **Correttezza** ($\vdash\Rightarrow\models$): Teorema 3, per induzione.
> - **Completezza** ($\models\Rightarrow\vdash$): Teorema 11, attraverso una catena di lemmi.

```
Teor. deduzione ─┐
Lemma 4 ─────────┼─► Lemma 6 ─► Lemma 8 ─┐
                 │                        ├─► Lemma 9 ─┐
Lemma 2(i) ──────┼────────────────────────┘            ├─► Lemma 10 ─► Teorema 11
Lemma 7 (Lindenbaum) ──────────────────────────────────┘                (completezza)
Teorema 3 ─► Lemma 5   (Lemma 5 è il converso del Lemma 10)
```

**Strategia della completezza in una frase:** se $\Gamma\nvdash\alpha$, allora $\Gamma\cup\{\neg\alpha\}$ è consistente; lo si estende a un insieme **consistente massimale** (Lindenbaum), che definisce una valutazione (canonica) che rende vere le formule di $\Gamma$ e falsa $\alpha$. Quindi $\Gamma\not\models\alpha$.

### Definizioni da sapere
- **Valutazione:** funzione $v:FOR(\mathcal L_0)\to\{0,1\}$ con $v(\neg\alpha)=1$ sse $v(\alpha)=0$; $v(\alpha\land\beta)=1$ sse $v(\alpha)=v(\beta)=1$; $v(\alpha\lor\beta)=1$ sse $v(\alpha)=1$ o $v(\beta)=1$; $v(\alpha\to\beta)=1$ sse $v(\alpha)=0$ o $v(\beta)=1$.
- **Conseguenza logica** $\Gamma\models_{HK}\alpha$: per ogni valutazione $v$, se $v(\gamma)=1$ per ogni $\gamma\in\Gamma$, allora $v(\alpha)=1$. Equivalentemente: non esiste $v$ che rende vere tutte le formule di $\Gamma$ e falsa $\alpha$.
- Una **tautologia** è conseguenza logica dell'insieme vuoto, e di qualsiasi insieme.
- $\Gamma$ è **consistente** se esiste almeno una formula $\alpha$ con $\Gamma\nvdash_{HK}\alpha$; **inconsistente** altrimenti (da $\Gamma$ si deriva tutto).
- $\Gamma$ è **consistente massimale** se (1) è consistente e (2) ogni $\Delta$ che include **propriamente** $\Gamma$ è inconsistente. Intuitivamente: non ci si può aggiungere niente senza renderlo inconsistente.

### Risultati usati senza dimostrazione
- **Teorema di deduzione (Teor. 1):** $\Gamma\cup\{\alpha\}\vdash\beta$ sse $\Gamma\vdash\alpha\to\beta$.
- **Lemma 2(i):** $\vdash_{HK}\alpha\to(\beta\to\alpha\land\beta)$.

---

### B1. Teorema 3: correttezza

**Enunciato.** Per ogni $\Gamma$ e ogni $\alpha$: se $\Gamma\vdash_{HK}\alpha$ allora $\Gamma\models_{HK}\alpha$.

**Idea:** gli assiomi sono tautologie e il modus ponens conserva la verità.

**Scheletro:**
1. **Induzione sulla lunghezza $n$** della derivazione di $\alpha$ da $\Gamma$.
2. **Base ($n=1$):** $\alpha\in\Gamma$ (ovvio) oppure $\alpha$ è un assioma (ogni assioma è una tautologia: si verifica con le tavole di verità).
3. **Passo ($n=m+1$):** se $\alpha$ è in $\Gamma$ o è un assioma, come sopra. Altrimenti viene da $\delta$ e $\delta\to\alpha$ con **R1**.
4. Togliendo $\alpha$ si ha una derivazione di lunghezza $m$ che contiene $\delta$ e $\delta\to\alpha$: per ipotesi induttiva $\Gamma\models\delta$ e $\Gamma\models\delta\to\alpha$.
5. Se $v$ rende vero $\Gamma$, allora $v(\delta)=v(\delta\to\alpha)=1$, quindi $v(\alpha)=1$.

> [!success]- Dimostrazione completa
> Per ipotesi esiste una derivazione di $\alpha$ da $\Gamma$ in HK. Si procede per induzione sulla lunghezza $n$ della derivazione, cioè sul numero di formule che contiene.
>
> **Base: $n=1$.** La derivazione consiste di un solo passo, quindi:
> 1. $\alpha\in\Gamma$: se $v(\gamma)=1$ per ogni $\gamma\in\Gamma$, in particolare $v(\alpha)=1$. Quindi $\Gamma\models\alpha$.
> 2. $\alpha$ è un assioma di HK: basta controllare che ogni assioma sia una tautologia (con le tavole di verità). Una tautologia è conseguenza logica di qualsiasi $\Gamma$.
>
> **Passo induttivo.** Ipotesi: l'enunciato vale per derivazioni di lunghezza al massimo $m$. Sia $\mathcal D$ una derivazione di $\alpha$ di lunghezza $m+1$. Se $\alpha\in\Gamma$ o è un assioma, ci si riconduce alla base. Altrimenti $\alpha$ è ottenuta con R1 da formule precedenti $\delta$ e $\delta\to\alpha$. Sia $\mathcal D'$ la derivazione di lunghezza $m$ ottenuta eliminando $\alpha$ da $\mathcal D$: contiene sia $\delta$ sia $\delta\to\alpha$, quindi per ipotesi induttiva $\Gamma\models\delta$ e $\Gamma\models\delta\to\alpha$. Sia $v$ una valutazione con $v(\gamma)=1$ per ogni $\gamma\in\Gamma$: allora $v(\delta)=v(\delta\to\alpha)=1$, e per la tavola di $\to$ deve essere $v(\alpha)=1$. Quindi $\Gamma\models\alpha$. $\blacksquare$

> [!question]- Ripasso B1
> Enuncia la correttezza. Su cosa si fa induzione? Quali sono i due casi base? Perché il passo usa la tavola di verità di $\to$?

### B2. Lemma 4: consistenza

**Enunciato.** $\Gamma$ è consistente se e solo se per **nessuna** formula $\beta$ si ha $\Gamma\vdash_{HK}\beta$ e $\Gamma\vdash_{HK}\neg\beta$.

**Idea:** da una contraddizione si deriva tutto (A10).

**Scheletro:**
1. **($\Rightarrow$) per contrapposizione:** se $\Gamma\vdash\beta$ e $\Gamma\vdash\neg\beta$, unisco le due derivazioni.
2. Aggiungo l'istanza $\beta\to(\neg\beta\to\alpha)$ di **A10**, con $\alpha$ arbitraria.
3. Due **R1** danno $\alpha$: da $\Gamma$ si deriva tutto, quindi $\Gamma$ è inconsistente.
4. **($\Leftarrow$) per contrapposizione:** se $\Gamma$ è inconsistente deriva tutto, in particolare $\beta$ e $\neg\beta$.

**Dimostrazione completa** (riga per riga): [[04 - HK - Definizioni e dimostrazioni]], §3.4.

> [!question]- Ripasso B2
> Enuncia il Lemma 4. Quale assioma si usa e con quale sostituzione?

### B3. Lemma 5: soddisfacibile implica consistente

**Enunciato.** Se c'è una valutazione $v$ tale che $v(\gamma)=1$ per ogni $\gamma\in\Gamma$, allora $\Gamma$ è consistente.

**Idea:** se $\Gamma$ derivasse una contraddizione, per la correttezza la contraddizione sarebbe vera in $v$.

**Scheletro:**
1. **Per contrapposizione:** sia $\Gamma$ inconsistente.
2. Per il **Lemma 4** c'è $\beta$ con $\Gamma\vdash\beta$ e $\Gamma\vdash\neg\beta$.
3. Per la **correttezza** (Teor. 3): $\Gamma\models\beta$ e $\Gamma\models\neg\beta$.
4. Una $v$ che rende vero $\Gamma$ darebbe $v(\beta)=v(\neg\beta)=1$: impossibile.

> [!question]- Ripasso B3
> Enuncia il Lemma 5. Quali due risultati usa? Di quale lemma è il converso?

### B4. Lemma 6: inconsistenza e negazione

**Enunciato.** (i) Se $\Gamma\cup\{\neg\alpha\}$ è inconsistente, allora $\Gamma\vdash_{HK}\alpha$. (ii) Se $\Gamma\cup\{\alpha\}$ è inconsistente, allora $\Gamma\vdash_{HK}\neg\alpha$.

**Idea:** è la **riduzione all'assurdo** dentro HK.

**Scheletro di (i):**
1. Per il **Lemma 4**: $\Gamma\cup\{\neg\alpha\}\vdash\beta$ e $\Gamma\cup\{\neg\alpha\}\vdash\neg\beta$.
2. Per il **teorema di deduzione**: $\Gamma\vdash\neg\alpha\to\beta$ e $\Gamma\vdash\neg\alpha\to\neg\beta$.
3. **A9** con $\alpha:=\neg\alpha$ e due R1: $\Gamma\vdash\neg\neg\alpha$.
4. **A11** e R1: $\Gamma\vdash\alpha$.

(ii) è "simile": A9 dà direttamente $\neg\alpha$, senza A11.

**Dimostrazione completa** (riga per riga): [[04 - HK - Definizioni e dimostrazioni]], §3.5.

> [!question]- Ripasso B4
> Enuncia il Lemma 6. Perché in (i) servono sia A9 sia A11, mentre in (ii) basta A9?

### B5. Lemma 7: Lemma di Lindenbaum

**Enunciato.** Se $\Gamma\subseteq FOR(\mathcal L_0)$ è consistente, allora esiste $\Delta$ consistente massimale tale che $\Gamma\subseteq\Delta$.

**Idea:** si passano in rassegna **tutte** le formule, una alla volta, e si aggiunge ciascuna se non rende l'insieme inconsistente.

**Scheletro:**
1. $FOR(\mathcal L_0)$ è **numerabile**: enumero le formule $\alpha_1,\alpha_2,\dots$
2. **Costruzione:** $\Gamma_1=\Gamma$; $\Gamma_{n+1}=\Gamma_n\cup\{\alpha_n\}$ se è consistente, altrimenti $\Gamma_{n+1}=\Gamma_n$; $\Delta=\bigcup_n\Gamma_n$. Ogni $\Gamma_n$ è consistente e $\Gamma\subseteq\Delta$.
3. **$\Delta$ è consistente:** se no, le derivazioni di $\beta$ e $\neg\beta$ usano un numero **finito** di assunzioni, tutte già presenti in un certo $\Gamma_k$; allora $\Gamma_k$ sarebbe inconsistente.
4. **$\Delta$ è massimale:** se $\Delta\subset\Delta'$, prendo $\psi\in\Delta'\setminus\Delta$; $\psi=\alpha_i$ per qualche $i$, e non è stata aggiunta, quindi $\Gamma_i\cup\{\psi\}$ è inconsistente; e $\Gamma_i\cup\{\psi\}\subseteq\Delta'$, quindi $\Delta'$ è inconsistente.

> [!success]- Dimostrazione completa
> Consideriamo un'enumerazione $\alpha_1,\alpha_2,\dots$ di $FOR(\mathcal L_0)$, che esiste perché $FOR(\mathcal L_0)$ è numerabile. Definiamo induttivamente:
> $$
> \Gamma_1=\Gamma,\qquad
> \Gamma_{n+1}=\begin{cases}\Gamma_n\cup\{\alpha_n\} & \text{se }\Gamma_n\cup\{\alpha_n\}\text{ è consistente}\\ \Gamma_n & \text{altrimenti}\end{cases},\qquad
> \Delta=\bigcup_{n\ge1}\Gamma_n.
> $$
> Per costruzione ogni $\Gamma_n$ è consistente e $\Gamma\subseteq\Delta$.
>
> **$\Delta$ è consistente.** Per assurdo, sia $\Delta$ inconsistente: per qualche $\beta$, $\Delta\vdash\beta$ e $\Delta\vdash\neg\beta$. Le derivazioni sono successioni **finite**, quindi nel loro complesso usano come assunzioni solo un sottoinsieme finito $\{\delta_1,\dots,\delta_m\}$ di $\Delta$. Ciascun $\delta_i$ è stato introdotto a qualche passo della costruzione: sia $k$ il più grande di questi indici. Allora in $\Gamma_k$ c'è tutto ciò che serve, e $\Gamma_k\vdash\beta$, $\Gamma_k\vdash\neg\beta$: $\Gamma_k$ sarebbe inconsistente. Contraddizione.
>
> **$\Delta$ è massimale.** Sia $\Delta\subset\Delta'$. Allora esiste $\psi\in\Delta'$ con $\psi\notin\Delta$. Nella nostra enumerazione $\psi=\alpha_i$ per qualche $i$. Poiché $\psi\notin\Delta$, al passo $i$ non è stata aggiunta: $\Gamma_i\cup\{\psi\}$ è inconsistente. Ma $\Gamma_i\cup\{\psi\}\subseteq\Delta'$, quindi a maggior ragione $\Delta'$ è inconsistente. $\blacksquare$

> [!question]- Ripasso B5
> Enuncia Lindenbaum. Come si costruisce $\Delta$? Perché è consistente (dove serve la finitezza delle derivazioni)? Perché è massimale?

### B6. Lemma 8: chiusura deduttiva

**Enunciato.** Se $\Gamma$ è consistente massimale e $\Gamma\vdash_{HK}\alpha$, allora $\alpha\in\Gamma$.

**Idea:** un insieme massimale contiene già tutto ciò che deriva.

**Scheletro:**
1. Per assurdo: $\Gamma\vdash\alpha$ ma $\alpha\notin\Gamma$.
2. Per **massimalità** $\Gamma\cup\{\alpha\}$ è inconsistente.
3. Per il **Lemma 6(ii)** $\Gamma\vdash\neg\alpha$.
4. Quindi $\Gamma$ deriva $\alpha$ e $\neg\alpha$: inconsistente (Lemma 4). Contraddizione.

> [!question]- Ripasso B6
> Enuncia il Lemma 8 e dimostralo in tre passaggi.

### B7. Lemma 9: clausole omofoniche

**Enunciato.** Se $\Gamma$ è consistente massimale, per formule arbitrarie $\alpha,\beta$:
1. $\neg\alpha\in\Gamma$ sse $\alpha\notin\Gamma$;
2. $\alpha\land\beta\in\Gamma$ sse $\alpha\in\Gamma$ e $\beta\in\Gamma$;
3. $\alpha\lor\beta\in\Gamma$ sse $\alpha\in\Gamma$ o $\beta\in\Gamma$;
4. $\alpha\to\beta\in\Gamma$ sse (se $\alpha\in\Gamma$ allora $\beta\in\Gamma$).

**Idea:** l'appartenenza a $\Gamma$ si comporta **esattamente come la verità** in una valutazione ("omofoniche": le clausole dicono la stessa cosa delle tavole di verità).

**Scheletro** (la dispensa fa solo i casi 1, 2, 4):
- **(1)** Non entrambi: $\Gamma$ è consistente (Lemma 4). Almeno uno: se $\Gamma\cup\{\alpha\}$ è inconsistente, **Lemma 6(ii)** e **Lemma 8** danno $\neg\alpha\in\Gamma$; se è consistente, per **massimalità** $\alpha\in\Gamma$.
- **(2)** $\Rightarrow$: **A3, A4** + R1 danno $\Gamma\vdash\alpha$, $\Gamma\vdash\beta$; **Lemma 8**. $\Leftarrow$: **Lemma 2(i)** + due R1 danno $\Gamma\vdash\alpha\land\beta$; **Lemma 8**.
- **(4)** $\Rightarrow$: R1 dà $\Gamma\vdash\beta$; **Lemma 8**. $\Leftarrow$: o $\alpha\notin\Gamma$, e allora $\neg\alpha\in\Gamma$ per (1), e con **A10** si ottiene $\alpha\to\beta$; oppure $\beta\in\Gamma$, e con **A1** si ottiene $\alpha\to\beta$. In entrambi i casi **Lemma 8**.

> [!success]- Dimostrazione completa
> **(1)** $\alpha$ e $\neg\alpha$ non possono appartenere entrambe a $\Gamma$, perché $\Gamma$ è consistente (Lemma 4). Mostriamo che almeno una ci appartiene. Consideriamo $\Gamma\cup\{\alpha\}$. Se è inconsistente, per il Lemma 6(ii) $\Gamma\vdash\neg\alpha$ e per il Lemma 8 $\neg\alpha\in\Gamma$. Se è consistente, allora $\alpha\in\Gamma$, perché $\Gamma$ è consistente massimale e non può essere esteso in modo consistente.
>
> **(2)** Sia $\alpha\land\beta\in\Gamma$. Per A3 e A4, $\vdash\alpha\land\beta\to\alpha$ e $\vdash\alpha\land\beta\to\beta$. Con R1, $\Gamma\vdash\alpha$ e $\Gamma\vdash\beta$; per il Lemma 8, $\alpha,\beta\in\Gamma$. Viceversa, siano $\alpha,\beta\in\Gamma$. Per il Lemma 2(i), $\vdash\alpha\to(\beta\to\alpha\land\beta)$; con R1 due volte, $\Gamma\vdash\alpha\land\beta$; per il Lemma 8, $\alpha\land\beta\in\Gamma$.
>
> **(4)** Siano $\alpha\to\beta\in\Gamma$ e $\alpha\in\Gamma$. Con R1, $\Gamma\vdash\beta$, e per il Lemma 8 $\beta\in\Gamma$. Viceversa, supponiamo che se $\alpha\in\Gamma$ allora $\beta\in\Gamma$: cioè $\alpha\notin\Gamma$ oppure $\beta\in\Gamma$.
> - Se $\alpha\notin\Gamma$: per (1), $\neg\alpha\in\Gamma$. La dispensa usa $\vdash\neg\alpha\to(\alpha\to\beta)$ "in virtù di A10"; quindi $\Gamma\vdash\alpha\to\beta$ e per il Lemma 8 $\alpha\to\beta\in\Gamma$.
> - Se $\beta\in\Gamma$: per A1, $\vdash\beta\to(\alpha\to\beta)$; con R1 $\Gamma\vdash\alpha\to\beta$ e per il Lemma 8 $\alpha\to\beta\in\Gamma$. $\blacksquare$

> [!warning] Un dettaglio su A10 nel caso (4)
> Lo schema A10 è $\alpha\to(\neg\alpha\to\beta)$, mentre qui serve $\neg\alpha\to(\alpha\to\beta)$, con gli antecedenti **scambiati**: non è un'istanza diretta di A10. Se te lo chiedono, si può giustificare così (ricostruzione mia): da $\Gamma\cup\{\alpha\}$ si derivano $\alpha$ e $\neg\alpha$ (che sta in $\Gamma$); con l'istanza $\alpha\to(\neg\alpha\to\beta)$ di A10 e due R1 si ottiene $\beta$; per il teorema di deduzione $\Gamma\vdash\alpha\to\beta$.

> [!question]- Ripasso B7
> Enuncia le quattro clausole. Dimostra (1): perché "non entrambi" e perché "almeno uno"? Quali assiomi servono in (2) e in (4)?

### B8. Lemma 10: valutazione canonica

**Enunciato.** Se $\Gamma$ è consistente, allora c'è una valutazione $v$ tale che $v(\gamma)=1$ per ogni $\gamma\in\Gamma$. (È il **converso del Lemma 5**.)

**Idea:** si estende $\Gamma$ a un massimale $\Delta$ e si dichiara vero ciò che sta in $\Delta$.

**Scheletro:**
1. Per **Lindenbaum** (Lemma 7), $\Gamma\subseteq\Delta$ con $\Delta$ consistente massimale.
2. Definisco $v(p)=1$ se $p\in\Delta$, $0$ altrimenti, e la estendo a tutte le formule nel modo consueto.
3. Dimostro **per induzione sul numero di connettivi**: $v(\alpha)=1$ sse $\alpha\in\Delta$.
4. Base: variabili, per definizione. Passo: un caso per connettivo, usando le **clausole del Lemma 9** (es. $v(\neg\beta)=1$ sse $v(\beta)=0$ sse $\beta\notin\Delta$ sse $\neg\beta\in\Delta$).
5. Poiché $\Gamma\subseteq\Delta$, $v(\gamma)=1$ per ogni $\gamma\in\Gamma$.

La valutazione così costruita si chiama **valutazione canonica** per $\Gamma$.

> [!success]- Dimostrazione completa
> Sia $\Gamma$ consistente. Per il Lemma 7, $\Gamma$ è contenuto in un $\Delta$ consistente massimale. Definiamo, per ogni variabile $p$, $v(p)=1$ se $p\in\Delta$ e $v(p)=0$ altrimenti. $v$ si estende a una valutazione di tutto $FOR(\mathcal L_0)$ nel modo consueto. Dimostriamo che per ogni $\alpha$: $v(\alpha)=1$ sse $\alpha\in\Delta$, per induzione sul numero $n$ di connettivi di $\alpha$.
>
> **Base: $n=0$.** $\alpha$ è una variabile, e $v(\alpha)=1$ sse $\alpha\in\Delta$ per definizione.
>
> **Passo induttivo.** Supponiamo l'enunciato vero per formule con al massimo $m$ connettivi, e sia $\alpha$ con $m+1$ connettivi. Se $\alpha=\neg\beta$, $\beta$ ha $m$ connettivi e per ipotesi induttiva $v(\beta)=1$ sse $\beta\in\Delta$. Per il Lemma 9(1), $\beta\in\Delta$ sse $\neg\beta\notin\Delta$, quindi $v(\beta)=1$ sse $\neg\beta\notin\Delta$. Allora
> $$
> v(\alpha)=v(\neg\beta)=1\iff v(\beta)=0\iff\neg\beta=\alpha\in\Delta.
> $$
> Se il connettivo principale è $\land$, $\lor$ o $\to$ si ragiona allo stesso modo con le altre clausole del Lemma 9. In particolare, $v(\gamma)=1$ per ogni $\gamma\in\Gamma\subseteq\Delta$. $\blacksquare$

> [!question]- Ripasso B8
> Enuncia il Lemma 10. Come si definisce la valutazione canonica? Cosa si dimostra per induzione e quale lemma serve nel passo?

### B9. Teorema 11: completezza ⭐

**Enunciato.** Per ogni $\Gamma$ e ogni $\alpha$: se $\Gamma\models_{HK}\alpha$ allora $\Gamma\vdash_{HK}\alpha$.

**Idea:** se $\alpha$ non è derivabile, la valutazione canonica di $\Gamma\cup\{\neg\alpha\}$ è un **controesempio** semantico.

**Scheletro:**
1. **Per contrapposizione:** suppongo $\Gamma\nvdash\alpha$ e mostro $\Gamma\not\models\alpha$.
2. Allora $\Gamma\cup\{\neg\alpha\}$ è **consistente** (se non lo fosse, per il **Lemma 6(i)** si avrebbe $\Gamma\vdash\alpha$).
3. Prendo la **valutazione canonica** $v$ per $\Gamma\cup\{\neg\alpha\}$ (**Lemma 10**): $v(\gamma)=1$ per ogni $\gamma\in\Gamma$ e $v(\neg\alpha)=1$, cioè $v(\alpha)=0$.
4. Quindi $\Gamma\not\models\alpha$.

**Corollari:**
- **Adeguatezza:** $\Gamma\vdash_{HK}\alpha$ sse $\Gamma\models_{HK}\alpha$ (Teoremi 3 e 11).
- **Teoremi = tautologie:** $\vdash_{HK}\alpha$ sse $\models_{HK}\alpha$ (caso $\Gamma=\varnothing$).

> [!question]- Ripasso B9
> Enuncia la completezza e dimostrala. Quali due lemmi usi? Racconta poi l'intera catena: Lemma 4 → 6 → 8 → 9, Lemma 7, Lemma 10, Teorema 11.

---

## Prossimi passi
- [ ] Parte A: A3 (equivalenza ND-PK) spiegata a voce senza guardare.
- [ ] Parte B: imparare la **mappa** e gli **enunciati** di tutti i lemmi.
- [ ] Parte B: uno scheletro al giorno, nell'ordine B1 → B9.
