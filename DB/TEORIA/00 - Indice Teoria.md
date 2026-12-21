---
corso: Basi di Dati 1
parte: Teoria
tags: [DB, teoria, parziale1, parziale2, indice]
---

# Basi di Dati 1 – Teoria: indice, esame e metodo di studio

> Punto di partenza per la parte di **teoria**: com'è fatto l'esame, che materiale c'è e in che ordine usarlo.
> Per la parte di laboratorio (SQL) vedi [[DB/LAB/00 - Indice|Indice del laboratorio]].

| | Parziale 1 | Parziale 2 |
|---|---|---|
| **Lezioni** | 01–06 | 07–12 |
| **Argomenti** | DBMS, modello relazionale, algebra, livello fisico, caratteristiche evolute, Big Data | Progettazione (ER → relazionale) e normalizzazione |
| **Tipo di prova** | Domande a **risposta multipla** + **2 esercizi di algebra** | **1 esercizio di progettazione** + **1 o più di normalizzazione** |
| **Tempo** | 40 min (circa) per le domande + 20 min per l'algebra | 1 ora per la progettazione + 20 min per la normalizzazione (da confermare) |
| **Come si prepara** | Capire i concetti, fare **molti quiz**, esercitarsi sull'algebra | **Esercitarsi** con un metodo fisso |
| **Vai a** | [[#Parziale 1]] | [[#Parziale 2]] |

---

# Come funziona l'esame

Dalle slide del corso ([[DB/TEORIA/Parziale 1/01 - Introduzione al corso|lezione 01]], A.A. 2026/27).

- L'esame ha **due parti**, teoria e laboratorio, sostenibili anche in appelli diversi.
- I **due parziali** sono facoltativi e **sostituiscono la teoria**.

$$\text{Voto} = \left(\text{Teoria} \cdot \tfrac{2}{3} + \text{Laboratorio} \cdot \tfrac{1}{3}\right) + \text{bonus}$$

| Regola | Dettaglio |
|---|---|
| **Date** | 1° parziale: 17 novembre 2026 · 2° parziale: a fine corso |
| **Voti** | In 31esimi; voto finale ≥ 30,5 → 30 e lode |
| **Bonus +2** | Teoria e laboratorio superati **al primo tentativo entro febbraio**, senza insufficienze precedenti |
| **1° parziale non superato** | Non puoi fare il 2° e perdi il bonus |
| **2° parziale non superato** (insufficiente, ritirato o assente) | Rifai **tutta la teoria** in un appello normale e perdi il bonus |
| **Rifiuto del voto** | Non ammesso, nemmeno per le singole prove |
| **Validità** | 12 mesi per ogni prova |
| **Appelli** | Iscrizione su ESSE3 con nota `TEORIA`, `LAB` o `ENTRAMBI`. Iscriversi e non presentarsi fa perdere il bonus |

> [!warning] Ritirarsi costa
> Chi si ritira da una prova perde il bonus di 2 punti. Vale anche per i parziali: è scritto sul compito del 2022.

> [!note] Cosa non è scritto nelle slide
> Non è indicato come si combinano i voti dei due parziali nel voto di teoria, né la data precisa del secondo. Controlla su Moodle o chiedi al docente.

---

# Parziale 1

## Com'è fatta la prova

| Parte | Tempo | Contenuto |
|---|---|---|
| **Domande** | 40 min (circa) | Solo **a risposta multipla**, sulle lezioni 01–06. **Nessuna penalità** per le risposte sbagliate |
| **Algebra relazionale** | 20 min | **2 esercizi**: interrogazioni da tradurre in algebra |

> [!warning] I vecchi compiti hanno un formato diverso
> Nei parziali dell'8 novembre 2022 c'erano anche **domande aperte**, che ora non ci sono più. Restano utili per gli **argomenti** e per gli **esercizi di algebra**, non per la struttura, i tempi o i punti.

> [!important] Cosa ne segue
> - Non serve imparare risposte da scrivere: serve **distinguere opzioni simili**, quindi contano le definizioni precise e le differenze (chiave o superchiave, hash o B-tree, …).
> - I 2 esercizi di algebra vanno invece **scritti da zero**: sono la parte da allenare a mano.
> - Le risposte sbagliate **non tolgono punti**: **rispondi sempre a tutto**. Se sei in dubbio, scarta le opzioni sicuramente false e scegli tra quelle rimaste.
> - Per l'algebra hai circa **10 minuti a esercizio**.

### Cosa è stato chiesto negli esami passati

| Argomento | Domande viste | Lezione |
|---|---|---|
| Chiavi e superchiavi | Esiste sempre una chiave? Quante chiavi con 2 attributi? | [[02 - DBMS e Modello Relazionale\|02]] |
| Livelli e indipendenza dei dati | Schema fisico, logico, esterno; viste; DDL e DML | [[02 - DBMS e Modello Relazionale\|02]] |
| Relazione matematica e modello relazionale | Differenze; significato di `NULL` | [[02 - DBMS e Modello Relazionale\|02]] |
| Interrogazioni | Join a più tabelle, "ma non", "nessuno", "sia… sia…" | [[03 - Algebra relazionale\|03]] |
| Indici | Hash, bitmap, B-tree; quando indicizzare una colonna | [[04 - Architettura fisica dei DBMS\|04]] |
| File e record | Formato fisso o auto-descrittivo, spanned o unspanned, row e column store | [[04 - Architettura fisica dei DBMS\|04]] |
| Esecuzione delle query | Buffer manager, algoritmi di join, *push selections down* | [[04 - Architettura fisica dei DBMS\|04]] |
| Transazioni | Vantaggi e svantaggi delle proprietà ACID | [[05 - Caratteristiche evolute dei DBMS\|05]] |

Trigger, autorizzazioni (lezione 05) e Big Data (lezione 06) non compaiono in questi vecchi esami, ma **fanno parte del programma** e si prestano bene alla risposta multipla: non saltarli.

## Il materiale

| Tipo | File | A cosa serve |
|---|---|---|
| **Lezioni** | [[02 - DBMS e Modello Relazionale]] · [[03 - Algebra relazionale]] · [[04 - Architettura fisica dei DBMS]] · [[05 - Caratteristiche evolute dei DBMS]] · [[06 - Database per Big Data ed AI]] | Studiare la teoria. In fondo a ognuna c'è una tabella riassuntiva |
| **Approfondimento** | [[Dispense_algebra_relazionale]] | Ogni operatore spiegato con tabelle di esempio |
| **Esercizi** | [[Esercizi_algebra_relazionale]] | Allenarsi: espressione e risultato |
| | [[Esercizi_algebra_esami_passati]] | Tutta l'algebra dei vecchi esami, per tecnica |
| **Verifica** | [[Quiz_DB]] | 62 quiz, divisi per lezione |
| | [[Esami_passati_DB]] | Vecchi esami con soluzioni. Le domande aperte sono già **trasformate in risposta multipla** |

## Come studiarlo

1. **Lezione 02.** È la base di tutto: chiavi, vincoli e `NULL` tornano anche nell'algebra e nel secondo parziale. Poi i quiz DB-02.
2. **Algebra.** Leggi la [[03 - Algebra relazionale|lezione 03]], tenendo aperte le [[Dispense_algebra_relazionale|dispense]] per gli operatori meno chiari. Poi [[Esercizi_algebra_relazionale]], scrivendo le soluzioni **a mano** prima di aprirle.
3. **Lezione 04.** È ricca di concetti che si confondono facilmente. Per ogni struttura (hash, bitmap, B-tree, …) fissa **come funziona, quando conviene e quando no**: è lì che le opzioni sbagliate ingannano.
4. **Lezioni 05 e 06**, con i relativi quiz.
5. **Quiz.** Rifai [[Quiz_DB]] tutto di seguito, poi le domande di [[Esami_passati_DB]]. Per ogni domanda spiega anche **perché le altre opzioni sono sbagliate**, e ripassa la lezione di quelle che sbagli.
6. **Algebra d'esame.** [[Esercizi_algebra_esami_passati]]: impara la tabella [[Esercizi_algebra_esami_passati#Schemi ricorrenti negli esercizi d'esame|Schemi ricorrenti]] e disegna anche l'**albero**: nei vecchi esami era richiesto quasi sempre.
7. **Simulazione**, senza appunti: le domande di un vecchio esame, poi 2 esercizi di algebra in **20 minuti**.

> [!tip] Sei pronto quando…
> - [ ] nei quiz sai dire perché ogni opzione sbagliata è sbagliata;
> - [ ] traduci "ma non", "nessuno" e "sia… sia…" in algebra senza esitare;
> - [ ] risolvi due esercizi di algebra, alberi compresi, in **20 minuti** e senza aprire le dispense.

---

# Parziale 2

## Com'è fatta la prova

La prova contiene **1 esercizio di progettazione** e **1 o più esercizi di normalizzazione**, senza domande di teoria. Tra i vecchi compiti **non c'è un secondo parziale**: il riferimento migliore sono gli stessi esercizi nell'**esame totale del 22 giugno 2023**.

| Esercizio | Tempo previsto | Cosa può chiedere | Nell'esame del 2023 |
|---|---|---|---|
| **Progettazione** (1) | 1 ora | 1. Schema **ER** con vincoli e interpretazioni · 2. ER **ristrutturato** (solo le modifiche) · 3. Schema **relazionale** con chiavi, NULL e FK | **11 punti**, 1 ora e 10 minuti |
| **Normalizzazione** (1 o più) | 20 min | R è in **BCNF**? Se no, decomporre mostrando i passaggi | **4 punti**, in un foglio da 25 minuti insieme a due esercizi di algebra |

Nell'esame del 21 gennaio 2021 la normalizzazione chiedeva invece **quali insiemi sono chiavi**, con dimostrazione (3 punti).

> [!warning] Tempi da confermare, punti indicativi
> I tempi previsti non sono ancora ufficiali. Nell'esame totale c'erano anche domande e algebra: in questo parziale i punteggi saranno distribuiti diversamente.
> Gli esercizi di normalizzazione possono essere **più di uno**: allenati su tutti i tipi (chiusure, chiavi, FD da un testo, BCNF), non solo sulla decomposizione.

> [!important] Nel compito
> - "Il testo è soggetto ad interpretazione": se una frase è ambigua, **scrivi** come la interpreti e perché.
> - Nel 2023 la progettazione andava consegnata sulle **prime 2 pagine** del foglio protocollo, con le altre per la brutta copia.
> - Il testo si può **sottolineare**: usalo per marcare entità, attributi e vincoli.

> [!tip] Come dividere l'ora di progettazione (suggerimento)
> | Fase | Tempo |
> |---|---|
> | Leggere e sottolineare il testo | 10 min |
> | Schema ER, vincoli e interpretazioni | 25 min |
> | Ristrutturazione (solo le modifiche) | 10 min |
> | Schema relazionale con FK e vincoli | 10 min |
> | Controllo finale | 5 min |

## Il materiale

| Tipo | Progettazione | Normalizzazione |
|---|---|---|
| **Guida pratica** (parti da qui) | [[Guida_progettazione]] | [[Guida_normalizzazione]] |
| **Lezioni** (da consultare) | [[07 - Progettazione Concettuale e Modello Entità-Relazione\|07 – Modello ER]] · [[08 - Generalizzazioni in E-R\|08 – Generalizzazioni]] · [[09 - Progettazione Logica\|09 – Progettazione logica]] | [[10 - Normalizzazione\|10 – Normalizzazione]] |
| **Esercitazioni del prof** | [[12 - Esercitazione di progettazione]] | [[11 - Esercitazione normalizzazione]] |
| **Esempio completo** | [[Esempio_esame_progettazione_svolto]] | [[Guida_normalizzazione#Modello di risposta completo\|Modello di risposta]] |
| **Esercizi ufficiali** (slide + esami, tutti insieme) | [[Esercizi_ufficiali#Parte A — Progettazione\|Esercizi ufficiali, parte A]] | [[Esercizi_ufficiali#Parte B — Normalizzazione\|Esercizi ufficiali, parte B]] |
| **Esercizi** in più | [[Esercizi_progettazione]] | Dentro [[Guida_normalizzazione]], dopo la spiegazione di ogni tipo |
| **Ripasso pre-esame** (2 simulazioni a tempo) | [[Ripasso_pre_esame#Simulazione 1 — 80 minuti\|Simulazione 1]] · [[Ripasso_pre_esame#Simulazione 2 — 80 minuti\|Simulazione 2]] | Stesse simulazioni, parte di normalizzazione |
| **Esame vero** | [[Esami_passati_DB#Esercizio (11 punti) — Database "Lezioni"\|Database "Lezioni"]] | [[Esami_passati_DB#Esame totale del 22 giugno 2023\|22/06/2023]] · [[Esami_passati_DB#Appello del 21 gennaio 2021\|21/01/2021]] |

In [[Esami_passati_DB]] il simbolo 🔜 segna proprio gli argomenti di questo parziale.

## Come studiarlo

Qui la teoria serve solo a risolvere gli esercizi: parti dalle **guide** e torna alle lezioni quando un passaggio non è chiaro.

**Progettazione** (è la parte più lunga: comincia da qui)
1. Leggi [[Guida_progettazione]] per avere il metodo completo.
2. Segui [[Esempio_esame_progettazione_svolto]] dalla traccia alle tabelle.
3. Fai gli **allenamenti brevi** di [[Esercizi_progettazione#Parte 1 — Allenamenti brevi|Esercizi, parte 1]]: ognuno allena una sola decisione (entità o associazione, cardinalità, …).
4. Rifai da zero i tre esercizi della [[12 - Esercitazione di progettazione|lezione 12]] e confronta con le soluzioni del prof.
5. Passa agli **esercizi completi** di [[Esercizi_progettazione#Parte 2 — Esercizi completi (formato d'esame)|Esercizi, parte 2]].
6. Se le generalizzazioni ti bloccano: [[Guida_progettazione#3.2 Generalizzazioni — come scegliere|Guida, sezione 3.2]].

**Normalizzazione** (meccanica: si impara con la ripetizione)
1. Leggi il memo delle sigle e il ripasso all'inizio di [[Guida_normalizzazione]], la guida che contiene anche gli esercizi.
2. Impara bene la **chiusura**: serve in quasi ogni esercizio.
3. Per ogni tipo di esercizio, dalla sezione 2 alla 8: leggi la spiegazione, segui l'esempio svolto, poi fai gli esercizi della sezione.
4. Rifai la [[11 - Esercitazione normalizzazione|lezione 11]] senza guardare le soluzioni.

**Simulazione finale:** l'esercizio "Lezioni" del 2023 in **1 ora** (nel 2023 c'erano 10 minuti in più), poi l'esercizio BCNF dello stesso esame e uno sulle chiavi ([[Esami_passati_DB#Appello del 21 gennaio 2021|21/01/2021]]) in **20 minuti**. **Non leggerne prima la soluzione**: è l'unica traccia d'esame completa di progettazione che hai.

> [!tip] Come correggerti nella progettazione
> Una soluzione diversa non è per forza sbagliata. Controlla tre cose: rispetta **tutte** le frasi del testo? Le interpretazioni sono **scritte**? I tre schemi sono **coerenti** tra loro? Poi usa la [[Guida_progettazione#5. Checklist finale ed errori tipici|checklist]].

> [!tip] Sei pronto quando…
> - [ ] dalla traccia arrivi alle tabelle in **1 ora**;
> - [ ] sai dire **perché** un'associazione va reificata e come eliminare ogni tipo di generalizzazione;
> - [ ] calcoli una chiusura e dimostri se un insieme è chiave, minimalità compresa;
> - [ ] decomponi in BCNF **scrivendo i passaggi** e controllando che le FD siano conservate;
> - [ ] chiudi gli esercizi di normalizzazione in **20 minuti**.

---

# Se devi fare l'esame totale

L'appello normale copre **tutto il programma**. Anche qui il formato può essere cambiato; questa è la struttura del 22 giugno 2023: **2 ore e 5 minuti, 31 punti**.

| Parte | Tempo | Punti |
|---|---|---|
| Domande di teoria | 30 min | 10 |
| Algebra (2 esercizi) e normalizzazione (1 esercizio) | 25 min | 6 + 4 |
| Progettazione | 1 ora e 10 min | 11 |

Progettazione e normalizzazione valevano **15 punti su 31**, circa metà della prova. Conviene quindi studiare entrambi i parziali nell'ordine indicato sopra e chiudere con questo esame come simulazione.

---

# Vecchi esami (file originali)

| Data | Prova | File |
|---|---|---|
| 21/01/2021 | Esame di teoria | [[TemiBD1Teoria.txt\|Domande]] · [[BD1-Esercizi-21gen2021-1.pdf\|Esercizi]] |
| 08/11/2022 | 1° parziale, compito C (scansione) | [[primo_parziale_8_11_2022 (1).pdf\|PDF]] |
| 08/11/2022 | 1° parziale, compito D | [[Parziale_1_BD_-_08.11.2022 (2).pdf\|PDF]] |
| 22/06/2023 | Esame totale (scansione) | [[Esame_Totale_BD_22_06_23 (1).pdf\|PDF]] |
