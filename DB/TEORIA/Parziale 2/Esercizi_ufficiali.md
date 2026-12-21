# Esercizi ufficiali — slide ed esami (Parziale 2)

> Tutti gli esercizi di **progettazione** e **normalizzazione** presi dalle slide del corso (lezioni 07–12) e dai **vecchi esami**, in un solo posto e ordinati per argomento.
> - Il **testo** è sempre visibile; la **soluzione** è nel riquadro chiuso sotto. Prova prima da solo.
> - Accanto al titolo c'è la **fonte**: 📘 = slide della lezione, 📝 = vecchio esame.
> - Le soluzioni sono quelle delle slide o degli appunti delle lezioni. Dove le slide non davano la soluzione è scritto *"(soluzione non presente nelle slide)"*.
>
> Metodo: [[Guida_progettazione]] · [[Guida_normalizzazione]]. Esercizi in più, inventati per allenarsi: [[Esercizi_progettazione]] · [[Guida_normalizzazione#Riepilogo esercizi|Guida normalizzazione]].

| Parte | Argomento | Esercizi |
|---|---|---|
| A | [[#A1. Entità e associazioni]] | 10 |
| A | [[#A2. Attributi e identificatori]] | 5 |
| A | [[#A3. Cardinalità]] | 8 |
| A | [[#A4. Generalizzazioni]] | 5 |
| A | [[#A5. Schemi ER completi]] | 2 |
| A | [[#A6. Ristrutturazione]] | 4 |
| A | [[#A7. Traduzione nel modello relazionale]] | 4 |
| A | [[#A8. Esercizi completi in formato d'esame]] | 5 (uno è dell'esame del 2023) |
| B | [[#B1. Trovare le dipendenze funzionali]] | 3 |
| B | [[#B2. Chiusura e FD implicate]] | 5 |
| B | [[#B3. Chiavi]] | 4 (uno è dell'esame del 2021) |
| B | [[#B4. BCNF — verifica e decomposizione]] | 8 (uno è dell'esame del 2023) |
| B | [[#B5. Quiz a risposta multipla]] | 6 |
| B | [[#B6. Domande d'esame sulla normalizzazione]] | 2 |

> [!tip] Da dove partire
> Le tracce più simili al compito sono in [[#A8. Esercizi completi in formato d'esame|A8]] (progettazione) e in [[#B3. Chiavi|B3]]–[[#B4. BCNF — verifica e decomposizione|B4]] (normalizzazione). Tieni per ultimi gli esercizi 📝 degli esami: sono la simulazione migliore.

---

# Parte A — Progettazione

## A1. Entità e associazioni

> [!example] A1.1 — Biblioteca personale · 📘 Lez. 07
> Il proprietario presta libri ai suoi amici. Di ogni amico conosce nome, telefono e indirizzo; di ogni libro il nome e il prezzo. Per ogni libro in prestito annota la data del prestito e quella prevista di restituzione.
> *Definire entità e associazioni.* Poi: la soluzione `Amico` — `Prestito` — `Libro` va bene?

^u-a1-1

> [!success]- Soluzione
> **Prima soluzione**: `Amico` — `Prestito` — `Libro`.
> **Va bene?** No: nulla vieta di prestare **più volte lo stesso libro allo stesso amico** (in date diverse). Se si vuole tenere uno storico dei prestiti, `Prestito` non può essere un'associazione → si **materializza**:
> ```
> Libro ──◇ L-P ◇── Prestito ──◇ P-A ◇── Amico
> ```

> [!example] A1.2 — Acquario civico · 📘 Lez. 07
> Ogni tipo di pesce ha un nome univoco (es. Piranha) e una famiglia (ciclidi, caracidi…). Ogni vasca ha un nome univoco, una sala, un piano e una capienza in litri. Si vuole tenere traccia delle presenze e della numerosità dei pesci nelle vasche.
> *Definire entità e associazioni. Serve materializzare?*

^u-a1-2

> [!success]- Soluzione
> `TipoPesce` — `Presenza` — `Vasca`.
> **Serve materializzare `Presenza`?** No: per ogni coppia (tipo di pesce, vasca) interessa **una sola** numerosità attuale, non uno storico; quindi le coppie non si ripetono.

> [!example] A1.3 — Musicisti, strumenti e brani · 📘 Lez. 07
> Di ogni musicista si conosce nome, cognome e strumenti che sa suonare. Degli strumenti il nome e il tipo (a corda, a fiato…). Dei brani il titolo, l'anno e chi ha suonato quale strumento durante la registrazione.
> *Definire entità e associazioni. Serve materializzare?*

^u-a1-3

> [!success]- Soluzione
> ![[DB07-musicisti-capacita.png|520]]
> - `Capacità` (binaria): quali strumenti sa suonare ogni musicista.
> - `Registrazione` (**ternaria**): chi ha suonato **quale strumento** in **quale brano**.
>
> **Serve materializzare?** No: ogni terna (musicista, strumento, brano) compare una sola volta.

> [!example] A1.4 — Musicisti co-autori · 📘 Lez. 07
> Di ogni musicista si conosce nome, cognome e con quali altri musicisti ha scritto brani insieme.
> *Definire entità e associazioni.*

^u-a1-4

> [!success]- Soluzione
> Associazione ricorsiva **simmetrica** `Co-autore` su `Musicista`: se A è co-autore di B, B è co-autore di A, quindi non servono ruoli.

> [!example] A1.5 — Musicisti e generi musicali · 📘 Lez. 07
> Di ogni musicista si conosce nome, cognome, nazionalità e i generi che suona. Di ogni genere il nome, l'epoca e i suoi sottogeneri.
> *Definire entità e associazioni.*

^u-a1-5

> [!success]- Soluzione
> ![[DB07-gerarchia-generi.png|480]]
> - `Appartenenza` fra `Musicista` e `Genere`.
> - `Gerarchia`: ricorsiva **con ruoli** `Sottogenere` / `Supergenere` (non è simmetrica).

> [!example] A1.6 — Tennisti e superfici · 📘 Lez. 07
> Di ogni tennista si conosce nome, cognome e nazionalità; di ogni superficie il nome e l'anno di introduzione. Per alcune coppie di tennisti si sa chi è il migliore dei due su una certa superficie.
> *Definire entità e associazioni.*

^u-a1-6

> [!success]- Soluzione
> ![[DB07-tennisti.png|420]]
> **Associazione ternaria ricorsiva** `Confronto`: coinvolge `Tennista` due volte (ruoli `Migliore` e `Peggiore`) e `Superficie`.

> [!example] A1.7 — Che dominio dei dati descrive? (scheletro) · 📘 Lez. 07
> ![[DB07-scheletro.png|680]]

^u-a1-7

> [!success]- Soluzione *(non presente nelle slide)*
> Un'app di **consegna di cibo a domicilio** (tipo Deliveroo/Just Eat): i `Clienti` hanno un `Indirizzo` di domicilio, effettuano `Ordini` composti da `Piatti`; ogni ordine è preparato da un `Ristorante` e consegnato da un `Rider`; i ristoranti hanno un `Menù` di piatti e una `Categoria` (tipologia); i clienti scrivono `Recensioni` che valutano i ristoranti.

> [!example] A1.8 — Che dominio dei dati descrive? (calcio) · 📘 Lez. 07
> ![[DB07-dominio-calcio.png|560]]

^u-a1-8

> [!success]- Soluzione *(non presente nelle slide)*
> La gestione delle **formazioni** di una squadra di calcio: `Formazione` è un'associazione **ternaria** che indica in quale `Partita` un `Calciatore` ha giocato e con quale `Ruolo`; `Preferenza` indica i ruoli preferiti di ogni calciatore; `Calendario` collega ogni partita al proprio `Campionato`.

> [!example] A1.9 — Che dominio dei dati descrive? Perché `Emoji` è un'entità? · 📘 Lez. 07
> ![[DB07-dominio-social.png|560]]

^u-a1-9

> [!success]- Soluzione *(non presente nelle slide)*
> Un **social network** tipo Instagram: gli `Utenti` pubblicano `Post`, si seguono a vicenda (`Segue` è ricorsiva con ruoli *seguito*/*follower*) e reagiscono ai post; i post hanno `Hashtag` (`Etichetta`).
>
> `Emoji` è un'entità perché `Reazione` è **ternaria** (Utente, Post, Emoji): così lo stesso utente può reagire allo stesso post con emoji **diverse**. Se l'emoji fosse un attributo di un'associazione binaria Utente–Post, ogni utente potrebbe reagire a un post **una sola volta** (niente coppie ripetute). Inoltre le emoji sono un insieme predefinito di oggetti con esistenza autonoma.

> [!example] A1.10 — Va bene questo modello? · 📘 Lez. 07
> `Studente` — `Esame` — `Corso` e `Paziente` — `Visita` — `Medico`, con `Esame` e `Visita` associazioni.

^u-a1-10

> [!success]- Soluzione
> **No**: uno studente può sostenere più volte l'esame dello stesso corso (es. dopo una bocciatura) e un paziente può essere visitato più volte dallo stesso medico. Un'associazione memorizza **una sola** occorrenza per coppia.
> Si **reificano**: `Esame` e `Visita` diventano entità, collegate alle entità originarie da nuove associazioni.
>
> ![[DB07-reificazione.png|620]]

---

## A2. Attributi e identificatori

> [!example] A2.1 — Identificatore di `SALA` · 📘 Lez. 07
> L'entità `SALA` ha gli attributi Nome, Piano, Museo, Corrente_art. Stabilire l'identificatore in ciascuna ipotesi:
> 1. Nei musei considerati non vi sono sale con nomi uguali.
> 2. Su uno stesso piano non vi sono sale con lo stesso nome.
> 3. Le sale che espongono opere di una stessa corrente artistica hanno nomi diversi.
> 4. In ciascun museo, su ogni piano le sale hanno nomi diversi.

^u-a2-1

> [!success]- Soluzione *(non presente nelle slide)*
> | Ipotesi | Chiave |
> |---|---|
> | 1 | `<Nome>` |
> | 2 | `<Nome, Piano>` |
> | 3 | `<Nome, Corrente_art>` |
> | 4 | `<Nome, Piano, Museo>` |

> [!example] A2.2 — Acquario: attributi e chiavi · 📘 Lez. 07
> Riprendi l'[[#^u-a1-2|acquario (A1.2)]]: aggiungi attributi e identificatori.

^u-a2-2

> [!success]- Soluzione
> | Elemento | Attributi | Chiave |
> |---|---|---|
> | `TipoPesce` | Nome, Famiglia | `<Nome>` |
> | `Vasca` | Nome, Sala, Piano, Capienza | `<Nome>` |
> | `Presenza` (associazione) | Numerosità | — |

> [!example] A2.3 — Musicisti: attributi e chiavi · 📘 Lez. 07
> Riprendi i [[#^u-a1-3|musicisti (A1.3)]], con in più: per ogni strumento che un musicista sa suonare si conosce l'**anno** in cui l'ha imparato; per ogni registrazione si sa se il musicista ha suonato su un **proprio spartito** o su uno altrui. Aggiungi attributi e identificatori.

^u-a2-3

> [!success]- Soluzione
> | Elemento | Attributi | Chiave (come nella slide) |
> |---|---|---|
> | `Musicista` | Nome, Cognome | `<Cognome>` |
> | `Strumento` | Nome, Tipo | `<Nome>` |
> | `Brano` | Titolo, Anno | `<Titolo, Anno>` |
> | `Capacità` (assoc.) | Anno_inizio | — |
> | `Registrazione` (assoc.) | Proprio_spartito | — |
>
> Gli attributi che dipendono dalla **coppia/terna** (anno di apprendimento, spartito) vanno sulle **associazioni**, non sulle entità.

> [!example] A2.4 — Catena di alberghi · 📘 Lez. 07
> Di ogni albergo si conosce nome, città e telefono; esiste al più un albergo della catena in ogni città. Di ogni camera si conosce tipo (singola, matrimoniale), numero, piano e albergo.
> *Individuare entità, attributi e identificatori.*

^u-a2-4

> [!success]- Soluzione
> | Entità | Attributi | Chiave |
> |---|---|---|
> | `Albergo` | Nome, Città, Telefono | `<Città>` (un solo albergo per città) |
> | `Camera` | Tipo, Numero, Piano | `<Numero, Albergo>` (esterna, tramite `Appartenenza`) |

> [!example] A2.5 — Azienda · 📘 Lez. 07
> Di ogni impiegato si conosce codice, cognome, a quali dipartimenti afferisce e da quale anno. Del dipartimento si conosce nome, telefono, direttore e sede; possono esistere dipartimenti con lo stesso nome purché in sedi diverse. Di ogni sede si conosce l'indirizzo (via, CAP) e la città. Gli impiegati partecipano a progetti di cui si conosce nome e budget.
> *Individuare entità, associazioni, attributi e identificatori.*

^u-a2-5

> [!success]- Soluzione
> | Elemento | Attributi / note | Chiave |
> |---|---|---|
> | `Impiegato` | Codice, Cognome | `<Codice>` |
> | `Dipartimento` | Nome, Telefono | `<Telefono>` oppure `<Nome, Sede>` (esterna) |
> | `Sede` | Città, Indirizzo (composto: Via, CAP) | `<Città>` |
> | `Progetto` | Nome, Budget | `<Nome>` |
> | `Afferenza` (Imp.–Dip.) | Data | — |
> | `Direzione` (Imp.–Dip.) | — | — |
> | `Partecipazione` (Imp.–Prog.) | — | — |
> | `Composizione` (Dip.–Sede) | — | — |

---

## A3. Cardinalità

> [!example] A3.1 — Cardinalità di `Residenza` · 📘 Lez. 07
> `Studente` — `Residenza` — `Città`. Ogni studente risiede in una città; in una città possono risiedere più studenti, oppure nessuno. Scrivi le cardinalità e disegna alcune occorrenze.

^u-a3-1

> [!success]- Soluzione
> `Studente (1,1) — Residenza — (0,N) Città`: ogni studente risiede in **esattamente una** città; in una città possono risiedere **da 0 a N** studenti.
> Occorrenze: R1 = ⟨S1, C1⟩, R2 = ⟨S2, C1⟩, R3 = ⟨S3, C3⟩, R4 = ⟨S4, C3⟩. Ogni studente compare una volta; C2 e C4 non hanno studenti.

> [!example] A3.2 — Scrivi (e leggi) i vincoli di cardinalità · 📘 Lez. 07
> 1. Studente — Esame — Corso
> 2. Montagna — Scalata — Alpinista
> 3. Docente — Insegnamento — Corso

^u-a3-2

> [!success]- Soluzione
> | Schema | Lettura |
> |---|---|
> | Studente **(0,N)** — Esame — **(0,N)** Corso | uno studente può aver sostenuto 0 o più esami; un corso può avere 0 o più studenti che ne hanno sostenuto l'esame |
> | Montagna **(0,N)** — Scalata — **(1,N)** Alpinista | una montagna può non essere mai stata scalata; ogni alpinista ha scalato almeno una montagna |
> | Docente **(1,N)** — Insegnamento — **(1,1)** Corso | ogni docente insegna almeno un corso; ogni corso ha esattamente un docente |

> [!example] A3.3 — Spiega le differenze · 📘 Lez. 07
> - `Primo Ministro (1,1) — Governa — (0,1) Nazione`
> - `Dipartimento (1,1) — Appartiene — (0,N) Università`

^u-a3-3

> [!success]- Soluzione
> - `Governa` è **uno a uno**: ogni primo ministro governa esattamente una nazione; una nazione ha **al più** un primo ministro (alcune non ne hanno).
> - `Appartiene` è **uno a molti**: ogni dipartimento appartiene a esattamente un'università; un'università può avere **molti** dipartimenti (o nessuno).
>
> La differenza sta nella cardinalità massima dal lato destro: 1 contro N.

> [!example] A3.4 — Artisti e dischi: quali affermazioni sono vere? · 📘 Lez. 07
> `Artista` (chiave `id`; nome, nome d'arte, indirizzo) **(1,N)** — `Incisione` — **(1,N)** `Disco` (chiave `codice`; titolo, casa discografica).
> 1. Un disco è inciso da un solo cantante.
> 2. Un artista non può incidere più di N dischi.
> 3. Due artisti con lo stesso id devono avere nomi diversi.
> 4. Ci sono artisti che non hanno inciso dischi.
> 5. Si possono avere due dischi con stesso titolo e stesso codice.

^u-a3-4

> [!success]- Soluzione *(non presente nelle slide)*
> 1. **Falso**: `Disco` partecipa con (1,N).
> 2. **Falso**: N non pone alcun limite.
> 3. **Falso**: `id` è chiave, quindi due artisti con lo stesso id non possono esistere.
> 4. **Falso**: il minimo è 1.
> 5. **Falso**: `codice` è chiave.

> [!example] A3.5 — Esercizio — Svolgimento — Studente: determina le cardinalità · 📘 Lez. 07
> 1. Un esercizio è svolto da almeno uno studente; ogni studente svolge un solo esercizio.
> 2. Ci sono esercizi non svolti e altri svolti da più studenti; studenti senza esercizi e altri con molti.
> 3. Ogni esercizio è svolto da almeno uno studente (anche più); ogni studente svolge almeno un esercizio.

^u-a3-5

> [!success]- Soluzione *(non presente nelle slide)*
> | Caso | Esercizio | Studente |
> |---|---|---|
> | 1 | (1,N) | (1,1) |
> | 2 | (0,N) | (0,N) |
> | 3 | (1,N) | (1,N) |

> [!example] A3.6 — Trova l'errore · 📘 Lez. 07
> `Studente` è identificato da `<Matricola, Università.Nome>` (identificazione esterna tramite `Iscrizione`) e partecipa a `Iscrizione` con **(0,N)**.

^u-a3-6

> [!success]- Soluzione
> Se lo studente fosse iscritto a più università (o a nessuna) non si potrebbe sapere a quale si riferisce la matricola. Con identificazione esterna la cardinalità deve essere **(1,1)**.

> [!example] A3.7 — Aerei e compagnie: quali affermazioni sono vere? · 📘 Lez. 07
> `Aereo` (chiave `sigla`; numPosti, nome, dataCreazione) **(0,1)** — `Proprietario` (prezzo, dataAcquisto) — **(0,N)** `Compagnia` (chiave `nome`; numAerei, proprietario).
> 1. Ci possono essere più aerei della stessa compagnia.
> 2. Ci possono essere più compagnie con lo stesso nome.
> 3. Ci sono aeroplani che non appartengono ad alcuna compagnia.
> 4. Ogni compagnia possiede almeno un aereo.
> 5. Un aereo può appartenere a compagnie diverse.

^u-a3-7

> [!success]- Soluzione *(non presente nelle slide)*
> 1. **Vero** (Compagnia (0,N)).
> 2. **Falso** (`nome` è chiave).
> 3. **Vero**, possono esserci (Aereo (0,1)).
> 4. **Falso** (minimo 0).
> 5. **Falso** (massimo 1).

> [!example] A3.8 — Azienda: aggiungi le cardinalità · 📘 Lez. 07
> Stessa specifica dell'[[#^u-a2-5|azienda (A2.5)]], ma l'anno di afferenza è **eventuale**. Disegna lo schema ER completo di cardinalità.

^u-a3-8

> [!success]- Soluzione
> ![[DB07-azienda.png|620]]
>
> | Associazione | Cardinalità |
> |---|---|
> | Impiegato — **Direzione** — Dipartimento | Impiegato (0,1) · Dipartimento (1,1) |
> | Impiegato — **Afferenza** — Dipartimento | Impiegato (1,N) · Dipartimento (1,N) |
> | Impiegato — **Partecipazione** — Progetto | Impiegato (0,N) · Progetto (1,N) |
> | Dipartimento — **Composizione** — Sede | Dipartimento (1,1) · Sede (1,N) |
>
> `Dipartimento` partecipa a `Composizione` con (1,1): è la condizione che permette l'identificazione esterna `<Nome, Sede>`.

---

## A4. Generalizzazioni

> [!example] A4.1 — Spiega le differenze · 📘 Lez. 08
> ![[DB08-differenze.png|560]]

^u-a4-1

> [!success]- Soluzione *(non presente nelle slide)*
> - **A sinistra**: `cognome` è attributo **di ciascuna figlia** (`Utente` e `Impiegato`). Le persone che non sono né utenti né impiegati **non hanno** un cognome; inoltre l'attributo è ripetuto.
> - **A destra**: `cognome` è attributo del **genitore** `Persona`: tutte le persone hanno un cognome e le figlie lo **ereditano**. È la forma corretta se il cognome è una proprietà di ogni persona.

> [!example] A4.2 — Immobili: vero o falso · 📘 Lez. 08
> `Immobili` (metriquadrati, indirizzo) con generalizzazione **(t,e)** in `Appartamenti` (NumVani) e `Negozi`.
> 1. Un appartamento può essere usato come negozio.
> 2. Un negozio non è necessariamente un immobile.
> 3. Un immobile è necessariamente un appartamento o un negozio.
> 4. Le istanze dell'entità Negozio non hanno attributi.
> 5. Tra le proprietà di Negozio c'è il numero di vani.

^u-a4-2

> [!success]- Soluzione *(non presente nelle slide)*
> 1. **Falso**: generalizzazione esclusiva.
> 2. **Falso**: ogni occorrenza di una figlia è anche occorrenza del genitore.
> 3. **Vero**: generalizzazione totale.
> 4. **Falso**: ereditano metriquadrati e indirizzo.
> 5. **Falso**: `NumVani` è solo di `Appartamenti` (il genitore non eredita dalle figlie e le figlie non ereditano fra loro).

> [!example] A4.3 — Città, capoluoghi e capitali: vero o falso · 📘 Lez. 08
> `Città` (nome, abitanti) con generalizzazione **(p,s)** in `Capoluogo` (regione) e `Capitale` (nazione).
> 1. Ogni città è capoluogo o capitale.
> 2. Una capitale è anche capoluogo.
> 3. Un capoluogo può essere anche capitale.
> 4. Ogni capitale è caratterizzata dalla regione di appartenenza.
> 5. Ogni capitale è caratterizzata dal numero di abitanti.

^u-a4-3

> [!success]- Soluzione *(non presente nelle slide)*
> 1. **Falso**: parziale.
> 2. **Falso** come regola generale: la sovrapposizione lo permette, ma non lo impone.
> 3. **Vero**: sovrapposta.
> 4. **Falso**: `regione` è attributo di `Capoluogo`, non di `Capitale`.
> 5. **Vero**: `abitanti` è ereditato da `Città`.

> [!example] A4.4 — Veicoli per autonoleggio · 📘 Lez. 08
> I veicoli hanno targa, modello e anno di immatricolazione. Ogni veicolo è un'auto, un furgone o una moto: delle auto si conosce il numero di posti, dei furgoni la portata, delle moto la cilindrata. Le auto possono essere cabrio (tipo di capote) o station wagon (capacità del bagagliaio); le altre carrozzerie non interessano. Alcune auto sono di categoria premium e se ne conosce il supplemento giornaliero. Inoltre ogni veicolo è elettrico, a combustione o entrambi (ibrido): dei veicoli elettrici si conosce l'autonomia, di quelli a combustione il tipo di carburante.
> *Disegnare lo schema ER, indicando il tipo di ogni generalizzazione.*

^u-a4-4

> [!success]- Soluzione
> ![[DB08-veicoli.png|680]]
>
> | Generalizzazione | Tipo | Perché |
> |---|---|---|
> | Veicolo → Auto, Furgone, Moto | **(t,e)** | "ogni veicolo è un'auto, un furgone **o** una moto" |
> | Veicolo → Elettrico, A combustione | **(t,s)** | ogni veicolo è almeno uno dei due; gli ibridi sono entrambi |
> | Auto → Cabrio, Station wagon | **(p,e)** | le altre carrozzerie non interessano |
> | Auto → Premium | **sottoinsieme** | "alcune auto": una sola figlia |
>
> Attributi: Veicolo (Targa ●, Modello, Anno immatricolazione) · Auto (Posti) · Furgone (Portata) · Moto (Cilindrata) · Cabrio (Tipo capote) · Station wagon (Capacità bagagliaio) · Premium (Supplemento giornaliero) · Elettrico (Autonomia) · A combustione (Carburante).
> Veicolo ha **due generalizzazioni allo stesso livello**.

> [!example] A4.5 — Programmazione di un centro culturale · 📘 Lez. 08
> Ogni evento ha un codice, un titolo, la sala, la data, l'ora di inizio ed eventualmente una descrizione; è identificato dal codice **oppure** da sala, data e ora. Un evento è uno spettacolo (genere), una conferenza (tema) o un laboratorio (numero massimo di partecipanti); alcuni laboratori sono per bambini, con un'età minima. Delle persone si conosce CF, email (univoca), nome, cognome ed eventualmente il telefono. Una persona può essere artista (eventuale nome d'arte), relatore (ente di appartenenza), entrambi o nessuno dei due. Si vuole sapere chi si esibisce in ogni spettacolo e con quale ruolo, chi interviene a ogni conferenza, chi si iscrive a ogni laboratorio e in che data.
> *Disegnare lo schema ER.*

^u-a4-5

> [!success]- Soluzione
> ![[DB08-centro-culturale.png|680]]
>
> | Elemento | Scelta |
> |---|---|
> | Evento → Laboratorio, Conferenza, Spettacolo | **(t,e)** |
> | Laboratorio → Per bambini | **sottoinsieme** (Età minima) |
> | Persona → Artista, Relatore | **(p,s)**: entrambi o nessuno |
> | Chiavi di `Evento` | `<Codice>` e `<Sala, Data, Ora inizio>` |
> | Chiavi di `Persona` | `<CF>` e `<Email>` |
> | Attributi opzionali | Descrizione (0,1), Telefono (0,1), Nome d'arte (0,1) |
>
> | Associazione | Cardinalità | Attributi |
> |---|---|---|
> | Spettacolo — **Esibizione** — Artista | Spettacolo (1,N) · Artista (0,N) | Ruolo |
> | Conferenza — **Intervento** — Relatore | Conferenza (1,N) · Relatore (0,N) | — |
> | Laboratorio — **Iscrizione** — Persona | Laboratorio (0,N) · Persona (0,N) | Data iscrizione |
>
> Le associazioni partono dalla figlia giusta (es. `Esibizione` collega `Spettacolo` e `Artista`, non `Evento` e `Persona`): così il vincolo "solo gli artisti si esibiscono negli spettacoli" è già nello schema.

---

## A5. Schemi ER completi

> [!example] A5.1 — Prenotazioni in una catena di hotel · 📘 Lez. 07
> Di ogni camera si conosce il numero, il piano e l'hotel a cui appartiene. L'hotel ha un nome; se ne conosce l'indirizzo e il telefono. Le camere sono prenotate da clienti, di cui si conosce il codice fiscale, nome, cognome e telefono. Lo stesso cliente può prenotare più volte la stessa camera. Ogni prenotazione è identificata dalla camera e dalla data di pernottamento.
> *Disegnare lo schema ER.*

^u-a5-1

> [!success]- Soluzione
> Entità `Hotel`, `Camera`, `Cliente`, `Prenotazione` (reificata, perché lo stesso cliente può prenotare più volte la stessa camera).
>
> | Associazione | Cardinalità |
> |---|---|
> | Hotel — Appartenenza — Camera | Hotel (1,N) · Camera (1,1) |
> | Camera — Subisce — Prenotazione | Camera (0,N) · Prenotazione (1,1) |
> | Cliente — Intestazione — Prenotazione | Cliente (1,N) · Prenotazione (1,1) |
>
> ![[DB07-hotel.png|680]]
>
> | Entità | Attributi | Chiave |
> |---|---|---|
> | `Hotel` | Nome, Indirizzo, Telefono | `<Nome>` |
> | `Camera` | Numero, Piano | `<Numero, Hotel>` (esterna) |
> | `Cliente` | Codice, Nome, Cognome, Telefono | `<Codice>` |
> | `Prenotazione` | Data | `<Camera, Data>` (esterna) |

> [!example] A5.2 — Negozio di noleggio film · 📘 Lez. 07
> Di ogni film si conosce titolo, anno di produzione, casa cinematografica e regista. Nello stesso anno possono uscire due film con lo stesso nome purché prodotti da case diverse. Delle case cinematografiche si conosce la sigla (univoca), la città e il nome. Di clienti e registi si conosce CF, nome e cognome; dei clienti anche il telefono, dei registi l'anno di nascita. Per ogni film noleggiato si conosce il cliente, la data del noleggio ed eventualmente quella di restituzione. Un cliente può noleggiare più volte lo stesso film purché in date diverse.
> *Disegnare lo schema ER (senza generalizzazioni).*

^u-a5-2

> [!success]- Soluzione
> Entità `Film`, `Casa cinematografica`, `Cliente`, `Regista`; associazioni `Produzione`, `Regia`, `Noleggio`.
> **Reificazione**: lo stesso cliente può noleggiare più volte lo stesso film → `Noleggio` diventa un'**entità**, collegata da `F-N` (con Film) e `N-C` (con Cliente).
>
> ![[DB07-noleggio.png|680]]
>
> | Associazione | Cardinalità |
> |---|---|
> | Casa cinematografica — Produzione — Film | Casa (0,N) · Film (1,1) |
> | Film — Regia — Regista | Film (1,N) · Regista (1,N) |
> | Film — F-N — Noleggio | Film (0,N) · Noleggio (1,1) |
> | Cliente — N-C — Noleggio | Cliente (0,N) · Noleggio (1,1) |
>
> | Entità | Attributi | Chiave |
> |---|---|---|
> | `Casa cinematografica` | Sigla, Nome, Città | `<Sigla>` |
> | `Film` | Titolo, Anno | `<Titolo, Anno, Casa>` (esterna) |
> | `Cliente` | CF, Nome, Cognome, Telefono | `<CF>` |
> | `Regista` | CF, Nome, Cognome, Anno nascita | `<CF>` |
> | `Noleggio` | Data noleggio, Data restituzione (0,1) | `<Film, Cliente, Data noleggio>` (esterna) |
>
> La versione con generalizzazione e schema relazionale è l'[[#^u-a8-4|esercizio A8.4]].

---

## A6. Ristrutturazione

> [!example] A6.1 — Trova le ridondanze · 📘 Lez. 09
> ![[DB09-trova-ridondanze.png|620]]
> Utente (Username ●, Email, NumeroPlaylist) (0,N) — Creazione — (1,1) Playlist (ID_PL ●, Nome, DurataTotale); Playlist (0,N) — Contenuto (Posizione) — (0,N) Brano (ID_B ●, Titolo, Durata); Artista (ID_A ●, Nome, NumeroBrani) (1,N) — Interpretazione — (1,N) Brano.

^u-a6-1

> [!success]- Soluzione
> | Attributo ridondante | Si ricava da |
> |---|---|
> | `NumeroPlaylist` | Quante playlist l'utente ha creato (conteggio di Creazione) |
> | `DurataTotale` | Somma delle Durata dei brani contenuti (via Contenuto) |
> | `NumeroBrani` | Quanti brani l'artista interpreta (conteggio di Interpretazione) |

> [!example] A6.2 — Trova la ridondanza · 📘 Lez. 09
> ![[DB09-trova-ridondanza.png|560]]
> Squadra (Nome ●, Città); Giocatore (CF ●, Nome, Ruolo) (1,1) — Tesseramento (NumeroMaglia) — (1,N) Squadra; Squadra (1,1) — Partecipazione — (1,N) Campionato (Codice ●, Nome, Stagione); Giocatore (1,1) — Iscrizione — (1,N) Campionato.

^u-a6-2

> [!success]- Soluzione
> **`Iscrizione` è ridondante**: il campionato di un giocatore è quello della sua squadra. Ogni giocatore ha una sola squadra (1,1) e ogni squadra un solo campionato (1,1), quindi il ciclo Giocatore–Tesseramento–Squadra–Partecipazione–Campionato determina già l'iscrizione.

> [!example] A6.3 — Scegli la chiave primaria: `Automobile` · 📘 Lez. 09
> Attributi: Targa, NumeroTelaio, CodiceTelepass (0,1), Marca, Modello, Colore.
> **Operazioni**: ogni giorno accessi ZTL e multe, registrati leggendo la targa; raramente il richiamo dal produttore, per numero di telaio.

^u-a6-3

> [!success]- Soluzione
> ![[DB09-chiave-automobile.png|620]]
>
> | Candidato | Scelta |
> |---|---|
> | **Targa** | 🔑 **Chiave primaria**: obbligatoria, semplice, usata nelle operazioni frequenti |
> | NumeroTelaio | `UNIQUE`: poco usato (solo richiami), ma resta univoco |
> | CodiceTelepass (0,1) | `UNIQUE`: opzionale, univoco quando presente (ammette NULL) |

> [!example] A6.4 — Scegli la chiave primaria: `Lezione` · 📘 Lez. 09
> Attributi: Aula, Data, OraInizio, Docente, Argomento, CodiceRegistro (0,1).
> **Candidati**: (Aula, Data, OraInizio), (Docente, Data, OraInizio), CodiceRegistro (0,1).
> **Operazioni**: ogni giorno consultazione e prenotazione delle aule; ogni mese report delle ore svolte da ogni docente.

^u-a6-4

> [!success]- Soluzione
> ![[DB09-chiave-lezione.png|620]]
>
> Nessun candidato è sia semplice sia obbligatorio → **chiave artificiale `IdLezione`**: semplice e obbligatoria, nessuna chiave composta da propagare nelle altre tabelle.
>
> | Candidato | Resta come vincolo |
> |---|---|
> | (Aula, Data, OraInizio) | `UNIQUE`: una sola lezione per aula e orario |
> | (Docente, Data, OraInizio) | `UNIQUE`: un docente non fa due lezioni insieme |
> | CodiceRegistro (0,1) | `UNIQUE`: univoco quando presente (ammette NULL) |

---

## A7. Traduzione nel modello relazionale

> [!example] A7.1 — Acquario · 📘 Lez. 09
> TipoPesce (Nome ●, Famiglia) (0,N) — Presenza (Numerosità) — (0,N) Vasca (Nome ●, Sala, Piano, Capienza).
> *Scrivere lo schema relazionale.*

^u-a7-1

> [!success]- Soluzione
> Presenza è **molti a molti** → diventa tabella.
> - TipoPesce(<u>Nome</u>, Famiglia)
> - Vasca(<u>Nome</u>, Sala, Piano, Capienza)
> - Presenza(<u>TipoPesce</u>, <u>Vasca</u>, Numerosità)
>
> Vincoli di integrità referenziale: da `TipoPesce` di Presenza alla relazione TipoPesce; da `Vasca` di Presenza alla relazione Vasca.

> [!example] A7.2 — Musicisti · 📘 Lez. 09
> Schema ER dei [[#^u-a2-3|musicisti (A2.3)]]: Musicista, Strumento, Brano; `Capacità` (Anno_inizio) tra Musicista e Strumento; `Registrazione` (Proprio_spartito) tra Musicista, Strumento e Brano.
> *Scrivere i vincoli di cardinalità e lo schema relazionale.*

^u-a7-2

> [!success]- Soluzione
> Cardinalità: Musicista (1,N) — Capacità — (0,N) Strumento; Musicista (0,N) — Registrazione — (0,N) Strumento, (1,N) Brano. Entrambe molti a molti → tabelle.
> - Musicista(<u>Nome</u>, <u>Cognome</u>)
> - Strumento(<u>Nome</u>, Tipo)
> - Brano(<u>Titolo</u>, <u>Anno</u>)
> - Capacità(<u>NomeMus</u>, <u>CognomeMus</u>, <u>NomeStrum</u>, Anno_inizio)
> - Registrazione(<u>NomeMus</u>, <u>CognomeMus</u>, <u>NomeStrm</u>, <u>TitoloBrano</u>, <u>AnnoBrano</u>, ProprioStrm)
>
> Vincoli di integrità referenziale verso Musicista, Strumento e Brano.

> [!example] A7.3 — Azienda · 📘 Lez. 09
> Schema ER dell'[[#^u-a3-8|azienda (A3.8)]]. *Scrivere lo schema relazionale.*

^u-a7-3

> [!success]- Soluzione
> - Sede(<u>Città</u>, Via, CAP)
> - Dipartimento(<u>Nome</u>, <u>CittàSede</u>, Telefono, Direttore)
> - Impiegato(<u>Codice</u>, Cognome, NomeDip, CittàDip, Data\*)
> - Progetto(<u>Nome</u>, Budget)
> - Partecipazione(<u>Impiegato</u>, <u>Progetto</u>)
>
> | Associazione | Come è tradotta |
> |---|---|
> | Composizione (uno a molti, id. esterna) | `CittàSede` entra nella chiave di Dipartimento |
> | Direzione (uno a uno) | Colonna `Direttore` in Dipartimento (lato (1,1)) |
> | Afferenza | Colonne `NomeDip`, `CittàDip` e `Data*` in Impiegato: la slide la tratta come **uno a molti** (un impiegato afferisce a un solo dipartimento) |
> | Partecipazione (molti a molti) | Nuova tabella |

> [!example] A7.4 — Catena di hotel · 📘 Lez. 09
> Schema ER dell'[[#^u-a5-1|hotel (A5.1)]]. *Scrivere lo schema relazionale.*

^u-a7-4

> [!success]- Soluzione
> - Hotel(<u>Nome</u>, Indirizzo, Tel)
> - Camera(<u>Numero</u>, <u>NomeHotel</u>, Piano)
> - Cliente(<u>Cod</u>, Nome, Cognome, Tel)
> - Prenotazione(<u>Data</u>, <u>NumCamera</u>, <u>NomeHotel</u>, CodCliente)
>
> Vincoli di integrità referenziale:
> - tra ⟨NumCamera, NomeHotel⟩ di Prenotazione e la relazione Camera;
> - tra CodCliente di Prenotazione e la relazione Cliente;
> - tra NomeHotel di Camera e la relazione Hotel.

---

## A8. Esercizi completi in formato d'esame

> [!important] Consegna tipica (identica nel 2023 e nella lezione 12)
> 1. Schema **ER**: entità, associazioni, attributi e identificatori, cardinalità, generalizzazioni con il tipo (t/p, e/s), vincoli non esprimibili. Se il testo è ambiguo, scrivi la tua interpretazione.
> 2. Schema ER **ristrutturato**, solo le modifiche.
> 3. Schema **relazionale**: chiavi sottolineate, `*` per i nulli, vincoli di integrità referenziale e altri vincoli.

> [!example] A8.1 — Vendite all'asta · 📘 Lez. 09
> Gli oggetti hanno un nome, e si conosce il venditore a cui appartengono, il prezzo di partenza e le date di inizio e fine asta. Oggetti diversi possono avere nomi uguali, ma non se sono dello stesso venditore. Di ogni venditore si conosce CF, nome, cognome e telefono. Di ogni offerente CF, nome, cognome e indirizzo di spedizione. Di ogni offerta si conosce l'offerente, l'oggetto, la data e la cifra. Lo stesso offerente può fare più offerte per lo stesso oggetto, purché la cifra sia diversa.
> *Schema ER, ristrutturazione, schema relazionale.*

^u-a8-1

> [!success]- Soluzione
> **1. Schema ER**
> - Generalizzazione di Venditore e Offerente in `Persona` (CF, Nome, Cognome comuni), di tipo **(t,s)**: una persona può essere entrambi.
> - **Materializzazione di `Offerta`**: lo stesso offerente può fare più offerte per lo stesso oggetto → entità collegata da `Presentazione` (con Offerente) e `Ricezione` (con Oggetto).
> - Cardinalità: Venditore (1,N) — Appartenenza — (1,1) Oggetto; Offerente (1,N) — Presentazione — (1,1) Offerta; Oggetto (0,N) — Ricezione — (1,1) Offerta.
>
> ![[DB09-aste-er.png|620]]
>
> | Entità | Attributi | Chiave |
> |---|---|---|
> | `Persona` | CF, Nome, Cognome | `<CF>` |
> | `Venditore` | Telefono | (ereditata) |
> | `Offerente` | Indirizzo | (ereditata) |
> | `Oggetto` | Nome, Prezzo partenza, Data inizio asta, Data fine asta | `<Nome, Venditore>` (esterna) |
> | `Offerta` | Cifra, Data | `<Oggetto, Offerente, Cifra>` (esterna) |
>
> **2. Ristrutturazione**
> - Ridondanze, attributi multivalore: nessuno. Identificatori: quelli già scelti.
> - Generalizzazione: **accorpamento delle figlie nel genitore** → `Persona` con `Telefono` (0,1), `Indirizzo` (0,1) e `Tipo` ∈ {"Venditore", "Offerente", "Entrambi"}. `Appartenenza` e `Presentazione` partono ora da `Persona` con cardinalità **(0,N)**.
>
> ![[DB09-aste-ristrutturato.png|620]]
>
> **3. Schema relazionale**
> - Persona(<u>CF</u>, Nome, Cognome, Tipo, Indirizzo\*, Telefono\*)
> - Oggetto(<u>Nome</u>, <u>CF_Venditore</u>, Prezzo_part, Data_inizio, Data_fine)
> - Offerta(<u>Nome_Oggetto</u>, <u>CF_Venditore</u>, <u>CF_Offerente</u>, <u>Cifra</u>, Data)
>
> Vincoli: CF_Venditore di Oggetto → Persona; (Nome_Oggetto, CF_Venditore) di Offerta → Oggetto; CF_Offerente di Offerta → Persona.

> [!example] A8.2 — Finanziamenti ai comuni · 📘 Lez. 12
> Si vuole progettare un'applicazione relativa ai finanziamenti ottenuti dai comuni italiani. Di ogni comune interessa il codice identificativo, il nome, il numero di abitanti, la regione a cui appartiene e i finanziamenti erogati dalle varie istituzioni. Per ogni finanziamento interessa la quota di soldi ricevuta, l'anno di erogazione e l'istituzione che l'ha erogato. Si vuole che ogni comune possa ricevere al più un finanziamento l'anno dalla stessa istituzione. Di ogni comune vogliamo mantenere uno storico dei sindaci (con codice fiscale, nome, cognome) eletti nei vari anni in cui si sono tenute delle elezioni. Di ogni istituzione interessa il codice identificativo e il nome. Esistono solo due tipi di istituzioni: 'regione' e 'altri'. Delle regioni si vuole ricordare il nome, il comune capoluogo, le regioni confinanti ed eventualmente la superficie se nota. Di ogni altra istituzione che non sia una regione si vuole memorizzare l'anno di fondazione e il presidente attuale (con codice fiscale, nome, cognome).
> *Schema ER, ristrutturazione, schema relazionale.*

^u-a8-2

> [!success]- Soluzione
> Costruzione passo per passo: [[12 - Esercitazione di progettazione#Parte 1 — Finanziamenti ai comuni|lezione 12, parte 1]].
>
> **1. Schema ER**
>
> ![[DB12-comuni-er.png|760]]
>
> | Frase del testo | Scelta |
> |---|---|
> | "al più un finanziamento l'anno dalla stessa istituzione" | `Finanziamento` è **reificato**, con chiave ⟨Anno, Comune, Istituzione⟩ (esterna, via `Beneficiario` ed `Eroga`) |
> | "solo due tipi di istituzioni" | Istituzione → Regione (Superficie (0,1)), Altra (Anno fondazione): **(t,e)** |
> | regione di appartenenza, capoluogo, confinanti | `Appartiene` Comune (1,1)–Regione (0,N) · `Capoluogo` Comune (0,1)–Regione (1,1) · `Confine` ricorsiva (0,N)–(0,N) |
> | storico dei sindaci | `Elezioni` **entità**, chiave ⟨Comune, Anno⟩: permette la rielezione e vieta due elezioni nello stesso anno |
> | sindaco e presidente con CF, nome, cognome | generalizzazione **Persona** → Sindaco, Presidente |
>
> Vincoli non esprimibili: il capoluogo deve appartenere alla sua regione; `Confine` è simmetrica e non riflessiva.
>
> **2. Ristrutturazione**
> - Persona → Sindaco, Presidente: **accorpamento delle figlie** in Persona (non hanno attributi propri; il ruolo si ricava da `Eletto` e `Presidenza`).
> - Istituzione → Regione, Altra: **sostituzione con associazioni**, figlie identificate dal genitore.
>
> **3. Schema relazionale**
> - FINANZIAMENTO(<u>codice_istituzione</u>, <u>anno</u>, <u>codice_comune</u>, quota) — FK → ISTITUZIONE, COMUNE
> - COMUNE(<u>codice</u>, nome, abitanti, regione) — FK regione → REGIONE
> - ISTITUZIONE(<u>codice</u>, nome)
> - REGIONE(<u>istituzione</u>, superficie\*, capoluogo) — FK → ISTITUZIONE, COMUNE; capoluogo UNIQUE
> - CONFINE(<u>regione1</u>, <u>regione2</u>) — FK entrambe → REGIONE
> - PERSONA(<u>CF</u>, cognome, nome)
> - ALTRA(<u>istituzione</u>, anno_fondazione, presidente) — FK → ISTITUZIONE, PERSONA
> - ELEZIONI(<u>comune</u>, <u>anno</u>, sindaco) — FK → COMUNE, PERSONA
>
> *Nelle slide ALTRA non ha anno_fondazione e capoluogo non è UNIQUE: sono due correzioni.*

> [!example] A8.3 — Ordini e giacenze · 📘 Lez. 12
> Si consideri la base di dati di un archivio per la gestione degli ordini e delle giacenze di una società di vendita di prodotti.
>
> I prodotti hanno un codice e si conosce l'azienda che li fornisce. Prodotti diversi possono avere lo stesso codice ma non se forniti dalla stessa azienda. Delle aziende si conosce CF, nome, sigla e telefono. Dei prodotti si sa il prezzo e la descrizione. Ogni prodotto può essere soltanto un prodotto lavorato (in questo caso si conosce anche il colore) o una materia prima. I prodotti sono stoccati in magazzini, identificati da indirizzo e stanza; se ne conosce eventualmente la metratura. Si conosce la quantità di prodotto che è stoccata in un certo magazzino.
>
> I prodotti sono ordinati da soggetti che possono essere persone o aziende. Delle persone si conosce CF, nome, cognome, telefono e indirizzo. Di ogni azienda si conosce la persona responsabile. Per ogni ordine si conosce il prodotto ordinato, il soggetto che lo ordina, la quantità di prodotto e la data dell'ordine. Lo stesso soggetto può acquistare più volte lo stesso prodotto purché in giorni diversi.
> *Schema ER, ristrutturazione, schema relazionale (consegna completa sopra).*

^u-a8-3

> [!success]- Soluzione
> Spiegazione completa: [[12 - Esercitazione di progettazione#Parte 2 — Ordini e giacenze|lezione 12, parte 2]].
>
> **1. Schema ER**
>
> ![[DB12-ordini-er.png|720]]
>
> | Frase del testo | Scelta |
> |---|---|
> | "stesso codice ma non se forniti dalla stessa azienda" | Prodotto ha **chiave esterna** ⟨Codice, Azienda⟩ tramite `Fornisce` |
> | "soltanto un prodotto lavorato … o una materia prima" | Generalizzazione di Prodotto, **(t,e)** |
> | "soggetti che possono essere persone o aziende" | Generalizzazione di **Soggetto**, (t,e): CF, Nome, Telefono salgono sul genitore |
> | "Di ogni azienda si conosce la persona responsabile" | `Responsabile` tra le **due figlie**: Azienda (1,1) · Persona (0,N) |
> | "la quantità … stoccata in un certo magazzino" | Quantità è attributo di `Stoccaggio` |
> | "più volte lo stesso prodotto purché in giorni diversi" | **Ordine è reificato**, chiave ⟨Soggetto, Prodotto, Data⟩ |
>
> **2. Ristrutturazione**
>
> ![[DB12-ordini-ristrutturato.png|720]]
>
> - Soggetto → Persona, Azienda: **sostituzione con associazioni** `P-S` e `A-S` (Soggetto (0,1), figlie (1,1) e identificate da Soggetto).
> - Prodotto → Lavorato, Materia prima: **accorpamento delle figlie**, con **Tipo** e **Colore (0,1)**.
>
> **3. Schema relazionale**
> - Magazzino(<u>Indirizzo</u>, <u>Stanza</u>, Metratura\*)
> - Prodotto(<u>Codice</u>, <u>CFazienda</u>, Desc, Prezzo, Colore\*, Tipo) — FK CFazienda → Azienda
> - Stoccaggio(<u>CodiceP</u>, <u>CFaziendaP</u>, <u>IndirizzoM</u>, <u>StanzaM</u>, Quantità) — FK ⟨CodiceP, CFaziendaP⟩ → Prodotto · ⟨IndirizzoM, StanzaM⟩ → Magazzino
> - Azienda(<u>CFsoggetto</u>, Sigla, Responsabile) — FK → Soggetto, Persona
> - Persona(<u>CFsoggetto</u>, Indirizzo, Cognome) — FK → Soggetto
> - Soggetto(<u>CF</u>, Tel, Nome)
> - Ordine(<u>CodiceP</u>, <u>CFaziendaP</u>, <u>CFcliente</u>, <u>Data</u>, Quantità) — FK ⟨CodiceP, CFaziendaP⟩ → Prodotto · CFcliente → Soggetto
>
> **Vincoli di tupla**: Tipo ∈ {"Materia prima", "Prodotto lavorato"}; Colore ≠ NULL se e solo se Tipo = "Prodotto lavorato". Ogni Soggetto compare in **esattamente una** tra Persona e Azienda *(quest'ultimo non presente nelle slide)*.

> [!example] A8.4 — Noleggio di film · 📘 Lez. 12
> Si rappresenti la base di dati di un negozio di noleggio di film. Di ogni film si conosce titolo, anno di produzione, casa cinematografica e regista. Nello stesso anno possono uscire due film con lo stesso nome purché prodotti da case diverse. Delle case cinematografiche si conosce la sigla (univoca), la città e il nome. Dei clienti e dei registi si conosce CF, nome e cognome. Dei clienti si conosce anche il telefono; dei registi si conosce anche l'anno di nascita. Per ogni film noleggiato si conosce il cliente, la data del noleggio ed eventualmente quella di restituzione. Un cliente può noleggiare più volte lo stesso film purché in date diverse. La data di noleggio deve precedere quella di restituzione (quando presente).
> *Schema ER, ristrutturazione, schema relazionale.*

^u-a8-4

> [!success]- Soluzione
> Spiegazione completa: [[12 - Esercitazione di progettazione#Parte 3 — Noleggio di film|lezione 12, parte 3]].
>
> **1. Schema ER**
>
> ![[DB12-film-er.png|720]]
>
> - Film: **chiave esterna** ⟨Titolo, Anno, Casa cinematografica⟩.
> - Generalizzazione **Persona → Cliente, Regista**, (t,e) nelle slide.
> - **Noleggio reificato**, chiave ⟨Film, Cliente, Data noleggio⟩; Data restituzione (0,1).
> - Vincolo non esprimibile in ER: data noleggio < data restituzione (quando presente).
>
> **2. Ristrutturazione**: le figlie sono fortemente disgiunte → si **elimina il genitore**, CF, Nome e Cognome si copiano in Cliente e Regista.
>
> ![[DB12-film-ristrutturato.png|520]]
>
> **3. Schema relazionale**
> - CasaCinematografica(<u>Sigla</u>, Città, Nome)
> - Film(<u>Titolo</u>, <u>Anno</u>, <u>SiglaCasaCinematografica</u>) — FK → CasaCinematografica
> - Regista(<u>CF</u>, Nome, Cognome, AnnoNascita)
> - Cliente(<u>CF</u>, Nome, Cognome, Telefono)
> - Regia(<u>Titolo</u>, <u>Anno</u>, <u>SiglaCasaCinematografica</u>, <u>CfRegista</u>) — FK → Film, Regista
> - Noleggio(<u>Titolo</u>, <u>Anno</u>, <u>SiglaCasaCinematografica</u>, <u>DataNoleggio</u>, <u>CfCliente</u>, DataRestituzione\*) — FK → Film, Cliente
>
> Se interpreti che una persona può essere sia cliente sia regista, la generalizzazione è (t,s) e conviene accorpare in Persona: vedi [[Guida_progettazione#3.2 Generalizzazioni — come scegliere|Guida, §3.2]].

> [!example] A8.5 — Database "Lezioni" (11 punti) · 📝 Esame 22/06/2023
> Si consideri la base di dati di un archivio per la gestione delle lezioni di un corso di studi universitario.
>
> Di ogni insegnamento (ad es. Programmazione 1) si conosce il nome, la sigla univoca, i docenti che lo erogano (possono essere più di uno), e le eventuali propedeuticità (ad es. Programmazione 1 è propedeutica ad Algoritmi e strutture dati). Per ogni insegnamento si sa in quali aule e orari (giorno dell'anno, data di inizio e data di fine) è erogata ogni lezione. Per ogni lezione si conosce anche il docente che la eroga. Ogni lezione è erogata da un solo docente, ma diverse lezioni dello stesso insegnamento possono essere erogate da docenti diversi. Del docente si conoscono nome, cognome e matricola (univoca). Delle aule si conosce il nome, la sede, il piano e la capienza. Le aule possono essere computerizzate o meno. Delle aule computerizzate si conosce anche il sistema operativo e la versione delle macchine. Possono esistere aule con lo stesso nome purché in sedi diverse. Delle sedi si conosce il nome, l'indirizzo, il telefono, e quali aule ospitano.
>
> 1. Si disegni lo schema entità-relazione che rappresenti la base di dati, includendo entità, associazioni, attributi e identificatori, vincoli di cardinalità, generalizzazioni, eventuali vincoli non esprimibili in ER e qualsiasi altro costrutto necessario. Per ogni generalizzazione si indichi se è parziale o totale, esclusiva o sovrapposta. Il testo è soggetto a interpretazione: ove necessario, indicare la propria interpretazione giustificando le scelte.
> 2. Si disegni lo schema ER ristrutturato (riportando solo le modifiche rispetto al precedente).
> 3. Si scriva lo schema relazionale ottenuto, indicando le chiavi (sottolineate), gli attributi che ammettono valori nulli (con asterisco), i vincoli di integrità referenziale ed eventuali altri vincoli utili.

^u-a8-5

> [!success]- Una possibile soluzione *(non ufficiale: l'esame non ha soluzione)*
> **Interpretazione**: "giorno dell'anno, data di inizio e data di fine" indica la data della lezione con l'**ora di inizio** e l'**ora di fine**. Una lezione è identificata dall'insegnamento, dalla data e dall'ora di inizio.
>
> **1. Schema ER**
>
> | Entità | Attributi (identificatore sottolineato) |
> |---|---|
> | INSEGNAMENTO | <u>Sigla</u>, Nome |
> | DOCENTE | <u>Matricola</u>, Nome, Cognome |
> | LEZIONE | <u>Data, OraInizio</u> + insegnamento (esterna), OraFine |
> | SEDE | <u>Nome</u>, Indirizzo, Telefono |
> | AULA | <u>Nome</u> + sede (esterna), Piano, Capienza |
> | AULA COMPUTERIZZATA (figlia di AULA) | SistemaOperativo, Versione |
>
> | Associazione | Tra | Cardinalità |
> |---|---|---|
> | EROGA | DOCENTE – INSEGNAMENTO | DOCENTE (0,N) · INSEGNAMENTO (1,N) |
> | PROPEDEUTICITÀ (ricorsiva) | INSEGNAMENTO (*propedeutico*) – INSEGNAMENTO (*successivo*) | (0,N) – (0,N) |
> | DI (identificante) | LEZIONE – INSEGNAMENTO | LEZIONE (1,1) · INSEGNAMENTO (0,N) |
> | TENUTA DA | LEZIONE – DOCENTE | LEZIONE (1,1) · DOCENTE (0,N) |
> | SVOLTA IN | LEZIONE – AULA | LEZIONE (1,1) · AULA (0,N) |
> | OSPITA (identificante) | AULA – SEDE | AULA (1,1) · SEDE (1,N) |
>
> Generalizzazione AULA → AULA COMPUTERIZZATA: **parziale** ed **esclusiva** (un solo figlio).
>
> Vincoli non esprimibili in ER: il docente della lezione deve essere tra quelli che **erogano** l'insegnamento; la propedeuticità non è riflessiva né ciclica; un'aula non ospita lezioni sovrapposte; OraFine > OraInizio.
>
> **2. Ristrutturazione**: si **accorpa il figlio nel padre**: AULA riceve `SistemaOperativo*` e `Versione*`.
>
> **3. Schema relazionale**
> - SEDE(<u>Nome</u>, Indirizzo, Telefono)
> - AULA(<u>Nome, Sede</u>, Piano, Capienza, SistemaOperativo\*, Versione\*) — FK Sede → SEDE
> - INSEGNAMENTO(<u>Sigla</u>, Nome)
> - DOCENTE(<u>Matricola</u>, Nome, Cognome)
> - EROGAZIONE(<u>Insegnamento, Docente</u>) — FK → INSEGNAMENTO, DOCENTE
> - PROPEDEUTICITÀ(<u>Insegnamento, Propedeutico</u>) — FK entrambi → INSEGNAMENTO
> - LEZIONE(<u>Insegnamento, Data, OraInizio</u>, OraFine, Docente, NomeAula, SedeAula) — FK ⟨Insegnamento, Docente⟩ → EROGAZIONE · ⟨NomeAula, SedeAula⟩ → AULA
>
> Altri vincoli: SistemaOperativo e Versione entrambi nulli o entrambi non nulli; Insegnamento ≠ Propedeutico; OraFine > OraInizio. La FK verso EROGAZIONE impone già "il docente della lezione eroga l'insegnamento".

---

# Parte B — Normalizzazione

## B1. Trovare le dipendenze funzionali

> [!example] B1.1 — Iscrizioni ai corsi di una palestra · 📘 Lez. 10
> Una palestra organizza corsi settimanali (yoga, zumba, spinning…). Ogni corso è tenuto da un istruttore e si svolge sempre nella stessa sala, nello stesso giorno della settimana e alla stessa ora; un istruttore può tenere più corsi. In una sala, in un certo giorno e a una certa ora, si svolge un solo corso. I soci, di cui si conosce il telefono, possono iscriversi a più corsi.
>
> | Socio | Telefono | Corso | Istruttore | Sala | Giorno | Ora |
> |---|---|---|---|---|---|---|
> | Leonard | 333 1111 | Zumba | Penny | Sala Verde | Mer | 19 |
> | Leonard | 333 1111 | Yoga | Bernadette | Sala Blu | Lun | 18 |
> | Howard | 347 2222 | Yoga | Bernadette | Sala Blu | Lun | 18 |
> | Howard | 347 2222 | Spinning | Penny | Sala Blu | Gio | 20 |
> | Raj | 320 3333 | Zumba | Penny | Sala Verde | Mer | 19 |
>
> *Trova le dipendenze funzionali e la chiave.*

^u-b1-1

> [!success]- Soluzione
> - `Socio → Telefono`
> - `Corso → Istruttore, Sala, Giorno, Ora`
> - `Sala, Giorno, Ora → Corso`
>
> **Chiave**: `(Socio, Corso)` oppure `(Socio, Sala, Giorno, Ora)`.
> - `Istruttore → Corso` non vale: un istruttore tiene più corsi.
> - `Corso → Socio` non vale: a un corso sono iscritti più soci.

> [!example] B1.2 — Righe d'ordine di un negozio online · 📘 Lez. 10
> Un negozio online registra gli ordini dei suoi clienti. Ogni ordine viene effettuato da un cliente in una certa data ed è composto da più prodotti, ognuno acquistato in una certa quantità. Uno stesso cliente può fare più ordini, in date diverse. Di ogni cliente si conosce l'email. Ogni prodotto ha un prezzo di listino, uguale in tutti gli ordini.
>
> | Ordine | Data | Cliente | Email | Prodotto | Prezzo | Quantità |
> |---|---|---|---|---|---|---|
> | O-101 | 03/11 | Sheldon | sheldon@caltech.edu | Treno elettrico | 79 | 1 |
> | O-101 | 03/11 | Sheldon | sheldon@caltech.edu | Maglietta Flash | 25 | 2 |
> | O-102 | 05/11 | Penny | penny@cheesecake.com | Maglietta Flash | 25 | 1 |
> | O-103 | 07/11 | Sheldon | sheldon@caltech.edu | Fumetto raro | 120 | 1 |
> | O-103 | 07/11 | Sheldon | sheldon@caltech.edu | Maglietta Flash | 25 | 3 |
>
> *Trova le dipendenze funzionali e la chiave.*

^u-b1-2

> [!success]- Soluzione
> - `Ordine → Data, Cliente`
> - `Cliente → Email`
> - `Prodotto → Prezzo`
> - `Ordine, Prodotto → Quantità`
>
> **Chiave**: `(Ordine, Prodotto)`.
> - `Ordine → Email` non va scritta a parte: si ricava da `Ordine → Cliente` e `Cliente → Email` (transitività).
> - `Cliente → Data` non vale: lo stesso cliente fa ordini in date diverse.

> [!example] B1.3 — Perché queste regole non valgono? · 📘 Lez. 10
> Mostra con un controesempio che non valgono:
> 1. lo **splitting sul lato sinistro**: $A_1, A_2 \to B \Rightarrow A_1 \to B$;
> 2. la **simmetria**: $A \to B \Rightarrow B \to A$.

^u-b1-3

> [!success]- Soluzione *(controesempi non presenti nelle slide)*
> Sulla tabella Impiegato–Progetto della lezione 10:
> 1. `Impiegato, Progetto → Ruolo` vale, ma `Impiegato → Ruolo` no: Neri ha ruoli diversi in progetti diversi.
> 2. `Impiegato → Stipendio` vale, ma `Stipendio → Impiegato` no: Mori e Bianchi guadagnano entrambi 48.

---

## B2. Chiusura e FD implicate

> [!example] B2.1 — Chiusura di { CF, CodCorsoStudi } · 📘 Lez. 10
> `Iscrizione(CF, Nome, Indirizzo, VotoM, PuntPartenza, CodCorsoStudi, Univ, CS)` con
> `CF → Nome, Indirizzo, VotoM` · `VotoM → PuntPartenza` · `CodCorsoStudi → Univ, CS`.
> *Calcola $\{CF, CodCorsoStudi\}^+$. È una superchiave?*

^u-b2-1

> [!success]- Soluzione
> | Passo | FD usata | $X^+$ |
> |---|---|---|
> | 0 | — | { CF, CodCorsoStudi } |
> | 1 | CF → Nome, Indirizzo, VotoM | { CF, CodCorsoStudi, Nome, Indirizzo, VotoM } |
> | 2 | CodCorsoStudi → Univ, CS | { …, Univ, CS } |
> | 3 | VotoM → PuntPartenza | { …, PuntPartenza } = tutti |
>
> Contiene **tutti gli attributi** → **{ CF, CodCorsoStudi } è superchiave**.

> [!example] B2.2 — Chiusure e superchiave · 📘 Lez. 10
> $R(A, B, C, D, E, F, G)$, FD = { C → AB, BC → DE, D → B, F → C }.
> *Calcola $\{A, B\}^+$ e $\{C\}^+$. ⟨F, G⟩ è superchiave?*

^u-b2-2

> [!success]- Soluzione
> - $\{A, B\}^+ = \{A, B\}$ (nessuna FD ha il lato sinistro contenuto in AB).
> - $\{C\}^+$: C → AB dà {A, B, C}; BC → DE dà **{A, B, C, D, E}**.
> - $\{F, G\}^+$: F → C, poi C → AB, BC → DE → tutti gli attributi → **sì, superchiave**.

> [!example] B2.3 — Esistono queste dipendenze? · 📘 Lez. 10
> $R(A, B, C, D, E, F, G, H)$, FD = { AB → C, CD → FG, F → E, E → AH, H → D }.
> *E → D? EF → AG?*

^u-b2-3

> [!success]- Soluzione
> - **E → D?** $\{E\}^+$: E → AH dà {A, E, H}; H → D dà **{A, D, E, H}** → **sì**.
> - **EF → AG?** $\{E, F\}^+ = \{A, D, E, F, H\}$: comprende A ma **non G** → **no**.

> [!example] B2.4 — { BC → ADH }? { BGH → CD }? · 📘 Lez. 11
> $R(A, B, C, D, E, F, G, H)$ con FD: BC → EH · G → A · GH → BD · DF → E · F → G · FH → C · CH → G.
> Quali delle seguenti dipendenze funzionali sono **sicuramente soddisfatte**: { BC → ADH }, { BGH → CD }? Dimostrarlo.

^u-b2-4

> [!success]- Soluzione
> **$\{BC\}^+$**: BC → EH → {B, C, E, H}; CH → G → {B, C, E, G, H}; G → A → {A, B, C, E, G, H}; GH → BD → **{A, B, C, D, E, G, H}**. Comprende A, D, H → **BC → ADH è soddisfatta**.
>
> **$\{BGH\}^+$**: G → A, GH → BD → **{A, B, D, G, H}**. Non comprende C → **BGH → CD non è soddisfatta**.

> [!example] B2.5 — { A → BD }? { BD → ACE }? · 📘 Lez. 11
> $R(A, B, C, D, E, F, G, H)$ con FD: E → BD · F → E · D → EC · A → C · AC → FG · H → A.
> Quali delle seguenti dipendenze funzionali sono **sicuramente soddisfatte**: { A → BD }, { BD → ACE }? Dimostrarlo.

^u-b2-5

> [!success]- Soluzione
> **$\{A\}^+$**: A → C; AC → FG; F → E; E → BD → **{A, B, C, D, E, F, G}**. Comprende BD → **A → BD è soddisfatta**.
>
> **$\{BD\}^+$**: D → EC → **{B, C, D, E}**. Non comprende A → **BD → ACE non è soddisfatta**.

---

## B3. Chiavi

> [!example] B3.1 — L'attributo A è chiave? · 📘 Lez. 10
> $R(A, B, C, D, E, F, G, H, I)$ con FD: A → CD · C → I · D → F · E → H · F → EB.
> 1. A è chiave di R?
> 2. Quale altra FD renderebbe A chiave?
> 3. Qual è una (super)chiave di R?
> 4. È minimale?

^u-b3-1

> [!success]- Soluzione
> 1. No: $A^+ = \{A, B, C, D, E, F, H, I\}$, **manca G**.
> 2. Ad esempio $B \to G$.
> 3. $\langle A, G \rangle$.
> 4. Sì: $G^+ = \{G\}$ e A da solo non è chiave.

> [!example] B3.2 — {F}, {F,H}, {A,F,H} sono chiavi? · 📘 Lez. 11
> $R(A, B, C, D, E, F, G, H)$ con FD: BC → EH · G → A · GH → BD · DF → E · F → G · FH → C · CH → G.
> Quali di questi insiemi sono chiavi di R: {F}, {F, H}, {A, F, H}? Dimostrarlo.

^u-b3-2

> [!success]- Soluzione
> | Insieme | Chiusura | Verdetto |
> |---|---|---|
> | {F} | F → G, G → A → **{A, F, G}** | Non comprende tutti gli attributi → **non è chiave** |
> | {F, H} | F → G, G → A, FH → C, GH → BD, BC → EH → **tutti** | **Superchiave**, minimale ($\{F\}^+$ non basta, $\{H\}^+ = \{H\}$) → **è chiave** |
> | {A, F, H} | contiene {F, H} | **Superchiave non minimale** → **non è chiave** |

> [!example] B3.3 — {A}, {A,E}, {A,D,E} sono chiavi? · 📘 Lez. 11
> $R(A, B, C, D, E, F, G)$ con FD: A → FG · E → B · D → B · AB → C · AF → D.
> Quali di questi insiemi sono chiavi di R: {A}, {A, E}, {A, D, E}? Dimostrarlo.

^u-b3-3

> [!success]- Soluzione
> | Insieme | Chiusura | Verdetto |
> |---|---|---|
> | {A} | A → FG, AF → D, D → B, AB → C → **{A, B, C, D, F, G}** | Manca E → **non è chiave** |
> | {A, E} | come sopra + E → **tutti** | **Superchiave**, minimale ($\{E\}^+ = \{B, E\}$) → **è chiave** |
> | {A, D, E} | contiene {A, E} | **Superchiave non minimale** → **non è chiave** |
>
> A ed E non compaiono mai a destra: devono stare in ogni chiave.

> [!example] B3.4 — Esercizio 3 (3 punti) · 📝 Esame 21/01/2021
> Si consideri la relazione R(A, B, C, D, E, F, G, H) con dipendenze funzionali:
> $A \to CF$ · $FH \to CD$ · $BEH \to AG$ · $AH \to B$ · $ACF \to H$.
> Quali di questi insiemi di attributi sono chiavi di R: {A}, {A, E}, {A, E, G}? Dimostrarlo.

^u-b3-4

> [!success]- Soluzione
> - **{A}⁺**: A → CF dà {A, C, F}; ACF → H; AH → B; FH → CD → {A, B, C, D, F, H}. BEH → AG non si applica (manca E). Mancano **E** e **G** → **non è chiave**.
> - **{A, E}⁺**: come sopra più E; ora BEH → AG dà G → **tutti** gli attributi. Minimale: {A}⁺ non basta e {E}⁺ = {E} → **è chiave**.
> - **{A, E, G}**: contiene {A, E} → superchiave **non minimale** → **non è chiave**.

---

## B4. BCNF — verifica e decomposizione

> [!example] B4.1 — Iscrizione in BCNF · 📘 Lez. 10
> `Iscrizione(CF, Nome, Indirizzo, VotoM, PuntPartenza, CodCorsoStudi, Univ, CS)` con
> `VotoM → PuntPartenza` · `CF → Nome, Indirizzo, VotoM` · `CodCorsoStudi → Univ, CS`.
> *Portare Iscrizione in BCNF.*

^u-b4-1

> [!success]- Soluzione
> 1. `VotoM → PuntPartenza` viola → Punteggio(<u>VotoM</u>, PuntPartenza); resta Iscrizione(CF, Nome, Indirizzo, VotoM, CodCorsoStudi, Univ, CS).
> 2. `CF → Nome, Indirizzo, VotoM` viola → Iscritto(<u>CF</u>, Nome, Indirizzo, VotoM); resta Iscrizione(CF, CodCorsoStudi, Univ, CS).
> 3. `CodCorsoStudi → Univ, CS` viola → Corsi(<u>CodCorsoStudi</u>, Univ, CS); resta Iscrizione(<u>CF</u>, <u>CodCorsoStudi</u>).
>
> **Risultato**: Punteggio, Iscritto, Corsi, Iscrizione. In ogni relazione il lato sinistro di ogni FD è chiave.

> [!example] B4.2 — Esami in BCNF · 📘 Lez. 10
> `Esami(CodEsame, Nome, CodProf, NomeProf, NumStudenti, Dip)` con
> `CodEsame → Nome, NumStudenti` · `CodProf → Dip, NomeProf`.
> Portare Esami in BCNF, con una suddivisione **senza perdite** e che **mantenga le FD**.

^u-b4-2

> [!success]- Soluzione
> Una relazione per ciascuna FD:
> - Corso(<u>CodEsame</u>, Nome, NumStudenti)
> - Prof(<u>CodProf</u>, Dip, NomeProf)
> - Esami(<u>CodEsame</u>, <u>CodProf</u>)
>
> È in BCNF perché la parte sinistra di ogni FD è chiave.

> [!example] B4.3 — CorsiStud · 📘 Lez. 10
> `CorsiStud(CodCorso, NomeCorso, NomeProf, CodProf, Dip, MatricolaStud, NomeStud, NumeroOreCorso, NumeroCreditiCorso)` contiene i corsi seguiti dagli studenti. Ciascun corso è tenuto da un solo docente; ciascun professore afferisce a un solo dipartimento e può tenere più corsi.
> *Individuare le FD e decomporre in BCNF.*

^u-b4-3

> [!success]- Soluzione
> **FD**
> - `CodCorso → NomeCorso, NumeroOreCorso, NumCreditiCorso, CodProf`
> - `CodProf → NomeProf, Dip`
> - `MatricolaStud → NomeStud`
>
> **Decomposizione in BCNF**
> - Corsi(<u>CodCorso</u>, NomeCorso, NumeroOreCorso, NumCreditiCorso, CodProf)
> - Prof(<u>CodProf</u>, NomeProf, Dip)
> - Stud(<u>MatricolaStud</u>, NomeStud)
> - Frequenze(<u>CodCorso</u>, <u>MatricolaStud</u>)

> [!example] B4.4 — R(A, B, C, D, E) · 📘 Lez. 11
> Chiave {A, B, C}; FD: A → E · ABC → D. R è in BCNF? Se no, decomponi.

^u-b4-4

> [!success]- Soluzione
> **Non è in BCNF**: A compare a sinistra di una FD ma **non è chiave**.
> Decomposizione: R1(<u>A</u>, E) · R2(<u>A</u>, <u>B</u>, <u>C</u>, D).

> [!example] B4.5 — R(A, B, C, D, E, F) · 📘 Lez. 11
> Chiave {A, B, C}; FD: AC → E · B → D. R è in BCNF? Se no, decomponi.

^u-b4-5

> [!success]- Soluzione
> **Non è in BCNF**: AC (e anche B) compare a sinistra di una FD ma non è chiave.
> Decomposizione: R1(<u>A</u>, <u>C</u>, E) · R2(<u>B</u>, D) · R'(<u>A</u>, <u>B</u>, <u>C</u>, F).

> [!example] B4.6 — Prestiti in biblioteca · 📘 Lez. 11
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
> *Trova le FD, verifica la BCNF e decomponi.*

^u-b4-6

> [!success]- Soluzione
> **FD**: CodUtente → NomeUtente · CodLibro → Titolo, Autore.
> **Non è in BCNF**: né CodUtente né CodLibro, da soli, sono chiave di R.
>
> **Decomposizione**
> - R1(<u>CodUtente</u>, NomeUtente)
> - R2(<u>CodLibro</u>, Titolo, Autore)
> - R3(<u>CodUtente</u>, <u>CodLibro</u>, <u>DataPrestito</u>, DataRestituzione)

> [!example] B4.7 — Manutenzione · 📘 Lez. 11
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
> *Trova le FD, verifica la BCNF e decomponi.*

^u-b4-7

> [!success]- Soluzione
> **FD**: CodTecnico → NomeTecnico, AnnoAssunzione · CodMacchina → Modello, AnnoAcquisto (più CodIntervento → tutto, che non viola perché è la chiave).
> **Non è in BCNF**: né CodTecnico né CodMacchina sono chiave.
>
> **Decomposizione**
> - R1(<u>CodTecnico</u>, NomeTecnico, AnnoAssunzione)
> - R2(<u>CodMacchina</u>, Modello, AnnoAcquisto)
> - R3(<u>CodIntervento</u>, CodTecnico, CodMacchina, DataIntervento, OreImpiego)

> [!example] B4.8 — Esercizio 3 (4 punti) · 📝 Esame 22/06/2023
> Si consideri la relazione R(X, Y, Z, D, E, F, G) con chiave {X, Y} e dipendenze funzionali $X \to ZD$, $EF \to G$ e $XY \to ZDEFG$. R è in BCNF? Se sì, dimostrarlo. Altrimenti, decomporre R in BCNF mostrando i passaggi.

^u-b4-8

> [!success]- Soluzione
> - $XY \to ZDEFG$: XY è la chiave ✅
> - $X \to ZD$: $X^+ = \{X, Z, D\}$, non è superchiave ❌
> - $EF \to G$: $EF^+ = \{E, F, G\}$, non è superchiave ❌
>
> → R **non è in BCNF**.
>
> 1. Si separa $X \to ZD$: $R_1(\underline{X}, Z, D)$ ✅ e $R_2(X, Y, E, F, G)$, che contiene ancora $EF \to G$ ❌
> 2. Si separa $EF \to G$ da $R_2$: $R_3(\underline{E, F}, G)$ ✅ e $R_4(\underline{X, Y}, E, F)$ ✅
>
> **Risultato**: $R_1(\underline{X}, Z, D)$, $R_3(\underline{E, F}, G)$, $R_4(\underline{X, Y}, E, F)$. Senza perdita e con dipendenze conservate: $X \to ZD$ in $R_1$, $EF \to G$ in $R_3$, $XY \to EF$ in $R_4$, e $XY \to ZDG$ si ricava da queste.

---

## B5. Quiz a risposta multipla

> [!question] B5.1 — Quale insieme **non** determina funzionalmente E? · 📘 Lez. 11
> $R(A, B, C, D, E)$, FD = { AB → C, C → D, BD → E }
> a) BE · b) AB · c) ABC · d) ACD

^u-b5-1

> [!success]- Risposta
> **d.** $\{ACD\}^+ = \{A, C, D\}$: senza B non si applicano né AB → C né BD → E.
> Le altre: BE contiene E; $\{AB\}^+ = \{A, B, C, D, E\}$, e lo stesso vale per ABC.

> [!question] B5.2 — Quale è una superchiave? · 📘 Lez. 11
> $R(A, B, C, D, E)$, FD = { D → C, CE → A, AE → D }
> a) CDE · b) BDE · c) A · d) BD

^u-b5-2

> [!success]- Risposta
> **b.** $\{BDE\}^+$: D → C, CE → A → tutti ✓
> $\{CDE\}^+ = \{A, C, D, E\}$ (manca B, che non compare mai a destra); $\{A\}^+ = \{A\}$; $\{BD\}^+ = \{B, C, D\}$.

> [!question] B5.3 — Quale è una superchiave? · 📘 Lez. 11
> $R(A, B, C, D, E, F)$, FD = { CDE → B, ACD → F, BEF → C, B → D }
> a) BDF · b) ABEF · c) ADEF · d) ABE

^u-b5-3

> [!success]- Risposta
> **b.** $\{ABEF\}^+$: B → D, BEF → C → tutti ✓
> $\{BDF\}^+ = \{B, D, F\}$ (mancano A ed E, mai a destra); $\{ADEF\}^+ = \{A, D, E, F\}$; $\{ABE\}^+ = \{A, B, D, E\}$ (per BEF → C serve F).

> [!question] B5.4 — Quale dipendenza è sicuramente soddisfatta? · 📘 Lez. 11
> $R(A, B, C, D, E)$, FD = { AB → C, BC → D, CD → E, DE → A, AE → B }
> a) C → E · b) A → C · c) CE → A · d) CD → B

^u-b5-4

> [!success]- Risposta
> **d.** $\{CD\}^+$: CD → E, DE → A, AE → B → tutti ⊇ {B} ✓
> $\{C\}^+ = \{C\}$; $\{A\}^+ = \{A\}$; $\{CE\}^+ = \{C, E\}$.

> [!question] B5.5 — Quale dipendenza è sicuramente soddisfatta? · 📘 Lez. 11
> $R(A, B, C, D, E, F, G, H)$, FD = { A → B, CH → A, B → E, BD → C, EG → H, DE → F }
> a) CGH → BF · b) ADE → CH · c) BCD → FH · d) BED → CF

^u-b5-5

> [!success]- Risposta
> **d.** $\{BDE\}^+$: BD → C, DE → F → $\{B, C, D, E, F\}$ ⊇ {C, F} ✓
> $\{CGH\}^+ = \{A, B, C, E, G, H\}$ (manca F); $\{ADE\}^+ = \{A, B, C, D, E, F\}$ (manca H); $\{BCD\}^+ = \{B, C, D, E, F\}$ (manca H).

> [!question] B5.6 — Quale tupla si può inserire legalmente? · 📘 Lez. 11
> $R(A, B, C)$ contiene solo la tupla (0, 0, 0) e valgono A → B e B → C.
> a) (0,0,2) · b) (0,1,0) · c) (1,0,0) · d) (0,2,1)

^u-b5-6

> [!success]- Risposta
> **c.**
> - (0,0,2): stesso B = 0 ma C diverso → viola **B → C**.
> - (0,1,0) e (0,2,1): stesso A = 0 ma B diverso → violano **A → B**.
> - (1,0,0): A nuovo; B = 0 e C = 0 come la tupla esistente → **legale**.

---

## B6. Domande d'esame sulla normalizzazione

> [!question] B6.1 — BCNF e 3NF · 📝 Esame 21/01/2021
> *Testo originale (risposta aperta)*: "Per quale motivo ogni relazione che soddisfa la BCNF (Boyce-Codd Normal Form) soddisfa anche la 3NF (Third Normal Form)?"
> - **A)** Perché la 3NF impone condizioni più restrittive della BCNF su ogni dipendenza
> - **B)** Perché la condizione della BCNF è uno dei due casi ammessi dalla 3NF
> - **C)** Non è vero: esistono relazioni in BCNF che non soddisfano la 3NF
> - **D)** Perché entrambe vietano qualsiasi dipendenza funzionale non banale

^u-b6-1

> [!success]- Risposta
> **B.** La 3NF richiede che, per ogni FD non banale $X \to Y$, $X$ sia superchiave **oppure** ogni attributo di $Y$ appartenga a una chiave. La BCNF richiede sempre la prima condizione: la 3NF è quindi **più permissiva**, e ogni relazione in BCNF è anche in 3NF (non vale il contrario).

> [!question] B6.2 — Vero o falso · 📝 Esame 22/06/2023 (domanda 1, affermazione g)
> "Ogni relazione priva di vincoli di integrità referenziale soddisfa necessariamente la BCNF."

^u-b6-2

> [!success]- Risposta
> **Falso**: la BCNF dipende dalle **dipendenze funzionali**, non dai vincoli referenziali. Una tabella isolata come quella di [[#^u-b4-6|B4.6]] non ha FK ma non è in BCNF.
