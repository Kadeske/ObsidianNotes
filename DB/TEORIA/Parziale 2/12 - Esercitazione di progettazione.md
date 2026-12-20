# 12 - Esercitazione di progettazione

> Fonte: [[12 - Esercitazione di progettazione.pdf]]
> Teoria di riferimento: [[07 - Progettazione Concettuale e Modello Entità-Relazione|07]] · [[08 - Generalizzazioni in E-R|08]] · [[09 - Progettazione Logica|09]]
> Metodo passo per passo: [[Guida_progettazione]]

**Argomenti**
1. Finanziamenti ai comuni: costruzione guidata dello schema ER, poi schema relazionale
2. Ordini e giacenze: esercizio completo in formato d'esame
3. Noleggio di film: esercizio completo

> [!note] Come leggere questa nota
> Schemi e soluzioni sono quelli delle slide. Le spiegazioni che ho aggiunto, dove le slide mostrano solo il risultato, sono indicate come **"non presente nelle slide"**.

---

# Parte 1 — Finanziamenti ai comuni

> [!note] Testo
> Si vuole progettare un'applicazione relativa ai finanziamenti ottenuti dai comuni italiani. Di ogni comune interessa il codice identificativo, il nome, il numero di abitanti, la regione a cui appartiene e i finanziamenti erogati dalle varie istituzioni. Per ogni finanziamento interessa la quota di soldi ricevuta, l'anno di erogazione e l'istituzione che l'ha erogato. Si vuole che ogni comune possa ricevere **al più un finanziamento l'anno dalla stessa istituzione**. Di ogni comune vogliamo mantenere uno storico dei sindaci (con codice fiscale, nome, cognome) eletti nei vari anni in cui si sono tenute delle elezioni. Di ogni istituzione interessa il codice identificativo e il nome. Esistono **solo due tipi** di istituzioni: 'regione' e 'altri'. Delle regioni si vuole ricordare il nome, il comune capoluogo, le regioni confinanti ed eventualmente la superficie se nota. Di ogni altra istituzione che non sia una regione si vuole memorizzare l'anno di fondazione e il presidente attuale (con codice fiscale, nome, cognome).

^es-comuni

## 1.1 Quali sono le entità?

Si evidenziano nel testo i concetti candidati: **comune, regione, finanziamento, istituzione, sindaco, elezioni, altri, presidente**. Poi si parte dal più centrale, **Comune** (<u>Codice</u>, Nome, Abitanti), e si elencano i suoi legami:
- riceve dei finanziamenti;
- appartiene a una regione e ne può essere capoluogo;
- elegge un sindaco.

## 1.2 Finanziamento: associazione o entità?

**Primo tentativo: associazione** tra Comune e Istituzione.

![[DB12-finanziamento-associazione.png|680]]

**Non va bene**: un'associazione ammette **una sola volta** ogni coppia ⟨Comune, Istituzione⟩. La stessa istituzione non potrebbe finanziare due volte lo stesso comune, nemmeno in anni diversi.

**Soluzione: reificare**. Finanziamento diventa un'**entità**, collegata a Comune da `Beneficiario` (e poi a Istituzione da `Eroga`).

![[DB12-finanziamento-entita.png|380]]

> [!tip] Il vincolo del testo diventa la chiave
> "Al più un finanziamento l'anno dalla stessa istituzione" → chiave **⟨Anno, Comune, Istituzione⟩**, con identificazione esterna attraverso `Beneficiario` ed `Eroga` (entrambe (1,1) dal lato di Finanziamento).

## 1.3 Istituzione: generalizzazione

"Esistono **solo due tipi** di istituzioni" → **Istituzione** (<u>Codice</u>, Nome) è il genitore di **Regione** (Superficie (0,1)) e **Altra** (Anno di fondazione).

![[DB12-istituzione.png|680]]

Le slide non scrivono la sigla. Dal testo è **(t,e)**: non ci sono altri tipi (totale) e "altra istituzione che **non sia** una regione" esclude la sovrapposizione *(non presente nelle slide)*.

## 1.4 Le associazioni di Regione

![[DB12-regione.png|680]]

| Associazione | Cardinalità | Dal testo |
|---|---|---|
| `Appartiene` | Comune (1,1) · Regione (0,N) | "la regione a cui appartiene" |
| `Capoluogo` | Comune (0,1) · Regione (1,1) | "il comune capoluogo": un comune può non esserlo |
| `Confine` (ricorsiva) | Regione (0,N) · Regione (0,N) | "le regioni confinanti" |

> [!tip] Due associazioni tra le stesse entità
> `Appartiene` e `Capoluogo` collegano entrambe Comune e Regione, ma hanno **significati e cardinalità diversi**: servono tutte e due.

## 1.5 Sindaco, Presidente ed Elezioni

Sindaco e Presidente hanno gli stessi attributi (CF, Nome, Cognome) → si generalizzano in **Persona**. Altra — `Presidenza` — Presidente registra solo il presidente **attuale**, quindi (1,1) dal lato di Altra.

Per i sindaci serve invece uno **storico**. Le slide confrontano due soluzioni:

![[DB12-eletto-confronto.png|700]]

| | `Eletto` associazione con attributo Anno | `Elezioni` entità |
|---|---|---|
| Che cosa identifica un'occorrenza | ⟨Comune, Sindaco⟩ | ⟨Comune, Anno⟩ |
| Che cosa impone | Nello stesso comune lo stesso sindaco **non può essere eletto più di una volta** | Nello stesso comune **non più di un'elezione all'anno** |
| Rielezione dello stesso sindaco | ❌ impossibile | ✅ possibile in anni diversi |
| Due sindaci eletti nello stesso anno | ammesso (sbagliato) | impossibile |

→ Si sceglie **Elezioni come entità**. È lo stesso ragionamento fatto per Finanziamento: **guarda la chiave** e chiediti che cosa vieta. *(Le ultime due righe della tabella non sono presenti nelle slide.)*

## 1.6 Schema ER completo

![[DB12-comuni-er.png|760]]

> [!question]- Quali vincoli non si possono esprimere? (non presente nelle slide)
> - Il capoluogo di una regione deve **appartenere** a quella regione.
> - `Confine` è **simmetrica** e una regione non confina con se stessa.

## 1.7 Ristrutturazione

| Generalizzazione | Scelta delle slide | Perché *(non presente nelle slide)* |
|---|---|---|
| Persona → Sindaco, Presidente | **Accorpamento delle figlie** in Persona | Le figlie non hanno attributi propri. Il ruolo si ricava da `Eletto` e `Presidenza`, quindi **Tipo non serve** |
| Istituzione → Regione, Altra | **Sostituzione con associazioni**: due nuove associazioni, figlie identificate dal genitore | Il genitore ha una propria associazione (`Eroga`) e le figlie hanno attributi e associazioni molto diversi |

Dopo l'accorpamento, Persona partecipa a `Eletto` e `Presidenza` con minimo **0**: non tutte le persone sono sindaci, né tutte presidenti *(non presente nelle slide)*.

## 1.8 Schema relazionale

- **FINANZIAMENTO**(<u>codice_istituzione</u>, <u>anno</u>, <u>codice_comune</u>, quota)
  FK: codice_istituzione → ISTITUZIONE · FK: codice_comune → COMUNE
- **COMUNE**(<u>codice</u>, nome, abitanti, regione)
  FK: regione → REGIONE
- **ISTITUZIONE**(<u>codice</u>, nome)
- **REGIONE**(<u>istituzione</u>, superficie\*, capoluogo)
  FK: istituzione → ISTITUZIONE · FK: capoluogo → COMUNE
- **CONFINE**(<u>regione1</u>, <u>regione2</u>)
  FK: regione1 → REGIONE · FK: regione2 → REGIONE
- **PERSONA**(<u>CF</u>, cognome, nome)
- **ALTRA**(<u>istituzione</u>, presidente)
  FK: istituzione → ISTITUZIONE · FK: presidente → PERSONA
- **ELEZIONI**(<u>comune</u>, <u>anno</u>, sindaco)
  FK: comune → COMUNE · FK: sindaco → PERSONA

> [!warning] Due dettagli che mancano nelle slide
> - In **ALTRA** manca l'**anno di fondazione**, che però è nel testo e nello schema ER: la tabella completa è ALTRA(<u>istituzione</u>, anno_fondazione, presidente).
> - In **REGIONE**, `capoluogo` dovrebbe essere **UNIQUE**: un comune è capoluogo di al più una regione (Comune (0,1)).

---

# Parte 2 — Ordini e giacenze

> [!note] Testo
> Si consideri la base di dati di un archivio per la gestione degli ordini e delle giacenze di una società di vendita di prodotti.
>
> I prodotti hanno un codice e si conosce l'azienda che li fornisce. Prodotti diversi possono avere lo stesso codice ma non se forniti dalla stessa azienda. Delle aziende si conosce CF, nome, sigla e telefono. Dei prodotti si sa il prezzo e la descrizione. Ogni prodotto può essere soltanto un prodotto lavorato (in questo caso si conosce anche il colore) o una materia prima. I prodotti sono stoccati in magazzini, identificati da indirizzo e stanza; se ne conosce eventualmente la metratura. Si conosce la quantità di prodotto che è stoccata in un certo magazzino.
>
> I prodotti sono ordinati da soggetti che possono essere persone o aziende. Delle persone si conosce CF, nome, cognome, telefono e indirizzo. Di ogni azienda si conosce la persona responsabile. Per ogni ordine si conosce il prodotto ordinato, il soggetto che lo ordina, la quantità di prodotto e la data dell'ordine. Lo stesso soggetto può acquistare più volte lo stesso prodotto purché in giorni diversi.
>
> 1. Si disegni lo **schema entità-relazione**, includendo entità, associazioni, attributi e identificatori, vincoli di cardinalità, generalizzazioni (parziale o totale; esclusiva o sovrapposta), eventuali vincoli non esprimibili in ER. Il testo è soggetto ad interpretazione: ove necessario, lo studente indichi la propria interpretazione, giustificando le scelte.
> 2. Si disegni lo schema ER **ristrutturato**, riportando **soltanto le modifiche** rispetto allo schema precedente.
> 3. Si scriva lo **schema relazionale**, indicando le chiavi (sottolineate), gli attributi che ammettono valori nulli (asterisco), i vincoli di integrità referenziale ed eventuali altri vincoli utili.

^es-ordini

## 2.1 Schema ER

![[DB12-ordini-er.png|720]]

**Le decisioni importanti** *(spiegazione non presente nelle slide)*

| Frase del testo | Scelta |
|---|---|
| "stesso codice ma non se forniti dalla stessa azienda" | Prodotto ha **chiave esterna** ⟨Codice, Azienda⟩ tramite `Fornisce` |
| "soltanto un prodotto lavorato … o una materia prima" | Generalizzazione di Prodotto, **(t,e)** |
| "soggetti che possono essere persone o aziende" | Generalizzazione di **Soggetto**, (t,e): gli attributi comuni (CF, Nome, Telefono) salgono sul genitore |
| "Di ogni azienda si conosce la persona responsabile" | `Responsabile` tra le **due figlie**: Azienda (1,1) · Persona (0,N) |
| "la quantità … stoccata in un certo magazzino" | Quantità è attributo di `Stoccaggio`: dipende dalla **coppia** Prodotto–Magazzino |
| "più volte lo stesso prodotto purché in giorni diversi" | **Ordine è reificato**, con chiave ⟨Soggetto, Prodotto, Data⟩ |

> [!warning] Il tipo delle generalizzazioni va scritto
> Lo schema delle slide non riporta le sigle, ma la consegna le chiede esplicitamente: nel compito scrivi **(t,e)** accanto a entrambe le frecce.

## 2.2 Ristrutturazione

![[DB12-ordini-ristrutturato.png|720]]

I riquadri blu segnano le sole parti cambiate.

| Generalizzazione | Scelta delle slide | Perché *(non presente nelle slide)* |
|---|---|---|
| Soggetto → Persona, Azienda | **Sostituzione con associazioni** `P-S` e `A-S`: Soggetto (0,1), figlie (1,1) e identificate da Soggetto | Gli ordini si collegano al genitore, `Responsabile` e `Fornisce` alle figlie |
| Prodotto → Lavorato, Materia prima | **Accorpamento delle figlie**: si aggiungono **Tipo** e **Colore (0,1)** | L'unica differenza è il Colore |

## 2.3 Schema relazionale

- **Magazzino**(<u>Indirizzo</u>, <u>Stanza</u>, Metratura\*)
- **Prodotto**(<u>Codice</u>, <u>CFazienda</u>, Desc, Prezzo, Colore\*, Tipo)
  FK: CFazienda → Azienda
- **Stoccaggio**(<u>CodiceP</u>, <u>CFaziendaP</u>, <u>IndirizzoM</u>, <u>StanzaM</u>, Quantità)
  FK: ⟨CodiceP, CFaziendaP⟩ → Prodotto · FK: ⟨IndirizzoM, StanzaM⟩ → Magazzino
- **Azienda**(<u>CFsoggetto</u>, Sigla, Responsabile)
  FK: CFsoggetto → Soggetto · FK: Responsabile → Persona
- **Persona**(<u>CFsoggetto</u>, Indirizzo, Cognome)
  FK: CFsoggetto → Soggetto
- **Soggetto**(<u>CF</u>, Tel, Nome)
- **Ordine**(<u>CodiceP</u>, <u>CFaziendaP</u>, <u>CFcliente</u>, <u>Data</u>, Quantità)
  FK: ⟨CodiceP, CFaziendaP⟩ → Prodotto · FK: CFcliente → Soggetto

**Vincoli di tupla**
- In Prodotto, Tipo = "Materia prima" OR Tipo = "Prodotto lavorato".
- In Prodotto, se Tipo = "Prodotto lavorato" allora Colore ≠ NULL; altrimenti Colore = NULL.

> [!tip] Vincolo da aggiungere (non presente nelle slide)
> La generalizzazione di Soggetto è (t,e) ed è stata sostituita con associazioni: ogni Soggetto deve comparire in **esattamente una** tra Persona e Azienda.

> [!warning] Le FK verso chiavi composte
> Prodotto ha una chiave di due attributi, quindi Stoccaggio e Ordine devono riferirlo con la **coppia** ⟨CodiceP, CFaziendaP⟩, non con il solo codice.

---

# Parte 3 — Noleggio di film

> [!note] Testo
> Si rappresenti la base di dati di un negozio di noleggio di film. Di ogni film si conosce titolo, anno di produzione, casa cinematografica e regista. Nello stesso anno possono uscire due film con lo stesso nome purché prodotti da case diverse. Delle case cinematografiche si conosce la sigla (univoca), la città e il nome. Dei clienti e dei registi si conosce CF, nome e cognome. Dei clienti si conosce anche il telefono; dei registi si conosce anche l'anno di nascita. Per ogni film noleggiato si conosce il cliente, la data del noleggio ed eventualmente quella di restituzione. Un cliente può noleggiare più volte lo stesso film purché in date diverse. La data di noleggio deve precedere quella di restituzione (quando presente).

^es-film

La costruzione dello schema senza generalizzazione è già nella lezione 07: [[07 - Progettazione Concettuale e Modello Entità-Relazione#^es-noleggio|noleggio film]].

## 3.1 Schema ER

![[DB12-film-er.png|720]]

**Le decisioni importanti** *(spiegazione non presente nelle slide)*

| Frase del testo | Scelta |
|---|---|
| "stesso nome purché prodotti da case diverse" | Film ha **chiave esterna** ⟨Titolo, Anno, Casa cinematografica⟩ |
| "Dei clienti e dei registi si conosce CF, nome e cognome" | Generalizzazione **Persona → Cliente, Regista**, che le slide indicano come **(T,E)** |
| "più volte lo stesso film purché in date diverse" | **Noleggio è reificato**, con chiave ⟨Film, Cliente, Data noleggio⟩ |
| "eventualmente quella di restituzione" | Data restituzione **(0,1)** |

**Vincolo non esprimibile in ER**: la data di noleggio deve precedere quella di restituzione (quando presente).

> [!note] Uno o più registi? (non presente nelle slide)
> Il testo dice "regista" al singolare, ma le slide mettono Film **(1,N)** in `Regia`, cioè ammettono più registi. Con l'interpretazione "un solo regista" Film sarebbe (1,1): `Regia` non diventerebbe una tabella e `CfRegista` sarebbe una colonna di Film.

## 3.2 Ristrutturazione

L'unica modifica è l'**eliminazione della generalizzazione**. Siccome le figlie sono **fortemente disgiunte**, conviene eliminare il genitore Persona e tenere **Cliente** e **Regista**: CF, Nome e Cognome si copiano in entrambe.

![[DB12-film-ristrutturato.png|520]]

> [!question]- E se una persona può essere sia cliente sia regista? (non presente nelle slide)
> È un'interpretazione diversa: la generalizzazione diventa **(t,s)** e conviene accorpare le figlie in Persona, con Tipo ∈ {Cliente, Regista, Entrambi}. Va dichiarata già nello schema iniziale. Soluzione completa in [[Guida_progettazione#3.2 Generalizzazioni — come scegliere|Guida, sezione 3.2]].

## 3.3 Schema relazionale

- **CasaCinematografica**(<u>Sigla</u>, Città, Nome)
- **Film**(<u>Titolo</u>, <u>Anno</u>, <u>SiglaCasaCinematografica</u>)
  FK: SiglaCasaCinematografica → CasaCinematografica
- **Regista**(<u>CF</u>, Nome, Cognome, AnnoNascita)
- **Cliente**(<u>CF</u>, Nome, Cognome, Telefono)
- **Regia**(<u>Titolo</u>, <u>Anno</u>, <u>SiglaCasaCinematografica</u>, <u>CfRegista</u>)
  FK: ⟨Titolo, Anno, SiglaCasaCinematografica⟩ → Film · FK: CfRegista → Regista
- **Noleggio**(<u>Titolo</u>, <u>Anno</u>, <u>SiglaCasaCinematografica</u>, <u>DataNoleggio</u>, <u>CfCliente</u>, DataRestituzione\*)
  FK: ⟨Titolo, Anno, SiglaCasaCinematografica⟩ → Film · FK: CfCliente → Cliente

---

# Tabella riassuntiva per gli esercizi

*(Sintesi aggiunta, non presente nelle slide)*

### Le stesse frasi portano alle stesse scelte

| Frase tipica | Costrutto | Esempi |
|---|---|---|
| "più volte … purché in date/anni diversi", "al più uno l'anno" | **Reificazione**: la data entra nella chiave | Finanziamento, Elezioni, Ordine, Noleggio |
| "stesso codice/nome ma non se dello stesso …" | **Identificazione esterna** | Prodotto, Film |
| "esistono solo due tipi", "può essere soltanto A o B" | Generalizzazione **(t,e)** | Istituzione, Prodotto |
| "eventualmente", "se nota" | Attributo **(0,1)** → asterisco | Superficie, Metratura, Data restituzione |
| "quantità di X in Y" | Attributo dell'**associazione** | Quantità di Stoccaggio |

### Come sono state ristrutturate le generalizzazioni

| Generalizzazione | Modo | Segnale da riconoscere |
|---|---|---|
| Persona → Sindaco, Presidente | Figlie nel genitore, senza Tipo | Le figlie non hanno niente di proprio |
| Prodotto → Lavorato, Materia prima | Figlie nel genitore, con Tipo | Un solo attributo di differenza |
| Persona → Cliente, Regista | Genitore nelle figlie | Figlie disgiunte, genitore senza associazioni |
| Istituzione → Regione, Altra | Associazioni | Associazioni sia sul genitore sia sulle figlie |
| Soggetto → Persona, Azienda | Associazioni | Associazioni sia sul genitore sia sulle figlie |

---

# Esercizi della lezione

| # | Esercizio | Argomento | Dove |
|---|---|---|---|
| 1 | Finanziamenti ai comuni | ER guidato, ristrutturazione, relazionale | [[#^es-comuni]] |
| 2 | Ordini e giacenze | Esercizio completo in formato d'esame | [[#^es-ordini]] |
| 3 | Noleggio di film | Esercizio completo | [[#^es-film]] |
