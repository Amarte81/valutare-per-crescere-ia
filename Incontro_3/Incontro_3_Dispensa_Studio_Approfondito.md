# Dispensa di Studio e Approfondimento — Incontro 3 di 5 (4 ore)

## VALUTARE PER CRESCERE
### *VerifichIAmo con l'IA (Parte II): progettare Griglie e Rubriche secondo Anderson & Krathwohl × Criterio KSM, Schede di Autovalutazione Studente e Feedback Formativi (*Feed-Forward*) con Google Gemini*

> [!NOTE]
> **Come utilizzare questa dispensa**  
> Questo documento costituisce la **parte di studio approfondito e discorsivo** dell'**Incontro 3 (Giorno 3 di 5 · 4 ore)**, dedicato alla seconda parte del modulo centrale *"VerifichIAmo con l'Intelligenza Artificiale"* (`4h` su `10/20` del corso). Ogni **termine tecnico** è spiegato nel testo e dotato di un **collegamento esterno autorevole**. Tutti i richiami agli **esempi disciplinari dell'Incontro 3** sono collegati direttamente al [Ricettario dei 30 Esempi](../Materiali_Trasversali/01_Ricettario_Prompt_30_Esempi_Scuola_Media.md). In chiusura sono presenti il **Glossario Tecnico Linkato** (Capitolo 6) e la **Valutazione delle Fonti secondo il Criterio KSM** (Capitolo 7).

---

## Capitolo 1 — Dal Voto Numerico alla Valutazione Formativa: Il Senso di "Valutare per Crescere"

### 1.1 Limiti della valutazione puramente sommativa e distorsioni percettive
Nella tradizione scolastica, il momento valutativo rischia spesso di ridursi alla sola **[valutazione sommativa](https://it.wikipedia.org/wiki/Valutazione_scolastica)** (*Assessment of Learning*): una fotografia finale espressa tramite un voto numerico in decimi (nella Scuola Secondaria di Primo Grado, ai sensi del **[D.Lgs. 62/2017](https://www.normattiva.it/uri-res/N2Ls?urn:nir:stato:decreto.legislativo:2017-04-13;62)**) che certifica ciò che lo studente ha saputo fare in un dato giorno, ma dice pochissimo su **come migliorare**.

Inoltre, la ricerca in **[docimologia](https://it.wikipedia.org/wiki/Docimologia)** ha da tempo evidenziato come una correzione priva di criteri espliciti e strutturati sia esposta a forti distorsioni cognitive (*bias* del valutatore), tra cui:
* l'**[Effetto Alone (*Halo Effect*)](https://it.wikipedia.org/wiki/Effetto_alone)**, per cui l'impressione generale su uno studente (o il disordine grafico/ortografico di un elaborato) influenza inconsciamente il giudizio sulla qualità del suo ragionamento;
* l'**[Effetto Pigmalione (o profezia che si autoavvera)](https://it.wikipedia.org/wiki/Effetto_Pigmalione)**, studiato da Rosenthal e Jacobson, per cui le aspettative implicite dell'insegnante condizionano il rendimento e l'autostima dell'alunno;
* la **penalizzazione strumentale degli alunni con [DSA (L. 170/2010)](https://www.normattiva.it/uri-res/N2Ls?urn:nir:stato:legge:2010-10-08;170) o [BES](https://www.mim.gov.it/bisogni-educativi-speciali)**: valutare l'aspetto formale (es. il tratto grafico incerto in Tecnologia per un alunno con [disgrafia](https://it.wikipedia.org/wiki/Disgrafia) o il refuso ortografico residuo in Italiano/Inglese per chi ha [disortografia](https://it.wikipedia.org/wiki/Disortografia)) invece del processo cognitivo raggiunto.

### 1.2 Valutazione per l'apprendimento (*for Learning*) e come apprendimento (*as Learning*)
Il paradigma **"Valutare per crescere"** integra nella pratica quotidiana due dimensioni complementari:
1. **Valutazione Formativa (*Assessment for Learning*)**: la prova e la sua correzione forniscono al docente e allo studente informazioni azionabili per regolare l'insegnamento e lo studio prima della fine del percorso.
2. **Valutazione Formatrice (*Assessment as Learning*)**: lo studente stesso, grazie a criteri trasparenti e comprensibili, impara ad **[autovalutarsi](https://it.wikipedia.org/wiki/Autovalutazione)** e a monitorare i propri processi cognitivi (**[metacognizione](https://it.wikipedia.org/wiki/Metacognizione)**).

```mermaid
flowchart LR
    V["1. Verifica UDL<br/>(Incontro 2)"] --> R["2. Rubrica KSM<br/>Trasparente"]
    R --> A["3. Autovalutazione<br/>in Linguaggio Studente"]
    A --> F["4. Feedback Formativo<br/>(Feed-Forward)"]
    F --> M["5. Micro-Recupero Mirato<br/>e Crescita"]
```

---

## Capitolo 2 — Architettura delle Griglie e Rubriche di Valutazione: Anderson & Krathwohl × Criterio KSM

### 2.1 Che cos'è una Rubrica di Valutazione (*Scoring Rubric*) e perché l'IA generica la sbaglia
Una **[rubrica di valutazione (*rubric*)](https://en.wikipedia.org/wiki/Rubric_(academic))** è uno strumento docimologico che scompone una prestazione complessa in:
* **Dimensioni / Indicatori** (che cosa si osserva e con quale peso percentuale);
* **Livelli di padronanza** (graduati in 4 fasce: *Iniziale, Base, Intermedio, Avanzato*);
* **Descrittori analitici** (frasi che descrivono in modo concreto e osservabile cosa sa fare lo studente a ciascun livello).

Se chiediamo a [Google Gemini](https://gemini.google.com/) una griglia con un prompt generico (*"Fai una griglia di valutazione per questa verifica"*), il modello commette quasi sempre **due errori docimologici**:
1. **L'errore degli avverbi quantitativi vaghi**: differenzia i 4 livelli cambiando solo un aggettivo o un avverbio (*"Conosce gli argomenti in modo **insufficiente** / **sufficiente** / **buono** / **ottimo**"*). Una griglia simile non aiuta né il docente a essere oggettivo, né l'alunno a capire cosa deve fare per passare dal livello 6 al livello 8!
2. **Lo squilibrio sul solo Sapere dichiarativo**: valuta solo la quantità di nozioni ricordate, dimenticando l'applicazione procedurale e l'autonomia metacognitiva.

### 2.2 Tradurre la Matrice A&K × KSM dell'Incontro 2 in Indicatori di Rubrica (`40/40/20`)
Nell'Incontro 2 abbiamo già approfondito la **[Tassonomia di Anderson e Krathwohl (2001)](https://en.wikipedia.org/wiki/Bloom%27s_taxonomy#Revised_taxonomy_(2001))** (`4 × 6`) e i tre assi del **Criterio KSM**. Nell'Incontro 3 manteniamo **esattamente gli stessi pesi dell'Incontro 2 (`40% K / 40% S / 20% M`)** traducendoli negli **indicatori della rubrica**, in modalità **[Ragionamento (*Thinking*)](https://ai.google.dev/gemini-api/docs/thinking?hl=it)**:

| Pilastro KSM | Peso Standard *(Valori Incontro 2)* | Codici A&K in Rubrica | Cosa misura concretamente nella verifica |
| :--- | :---: | :---: | :--- |
| **K — Knowledge** *(Il Sapere)* | **40%** | `[A1, B2 → B4]` | Comprensione dei nuclei fondanti e delle relazioni causa-effetto (anche tramite mappe o glossari compensativi). |
| **S — Skills** *(Il Saper Fare)* | **40%** | `[C3 → C5]` | Applicazione di regole, risoluzione di problemi *step-by-step*, organizzazione di dati in tabella o struttura del testo/disegno. |
| **M — Mindset, Metacognition & Mastery** *(Il Saper Essere e Divenire)* | **20%** | `[D2 → D6]` | Individuazione e correzione dell'errore (*"Caccia all'errore"*), pensiero critico, uso consapevole degli aiuti e autovalutazione. |

### 2.3 Le 5 Regole Obbligatorie nei Prompt di Generazione delle Rubriche
Ogni prompt per generare una griglia su Gemini deve imporre questi **5 requisiti**:
1. **Standard unificato `40% K / 40% S / 20% M`**: pienamente coerente con i 6 quesiti della Verifica UDL progettata nell'Incontro 2.
2. **Tracciabilità tassonomica `[A-D][1-6]`**: ogni indicatore richiama i codici già usati nel correttorio della verifica (`[A1, B2 → B4]`, `[C3 → C5]`, `[D2 → D6]`).
3. **Progressione qualitativa `LOTS → HOTS` nei 4 livelli**:
   * *Livello 1 — Iniziale (Voto 4–5 / D)*: presidio parziale e frammentario dei processi **LOTS** anche se guidato;
   * *Livello 2 — Base (Voto 6 / C)*: presidio consolidato dei processi **LOTS (`1. Ricordare`, `2. Comprendere`, `3. Applicare esecutivo`)** in situazioni note (anche con strumenti compensativi);
   * *Livello 3 — Intermedio (Voto 7–8 / B)*: passaggio al ponte **LOTS → HOTS (`3. Applicare implementativo`, `4. Analizzare`)** con buona autonomia;
   * *Livello 4 — Avanzato (Voto 9–10 / A)*: piena padronanza dei processi **HOTS (`5. Valutare`, `6. Creare`)** e autoregolazione metacognitiva (`D`).
4. **Verbi d'azione osservabili** all'inizio di ogni descrittore (*"Individua...", "Spiega...", "Confronta...", "Argomenta..."*), con divieto assoluto di differenziare i livelli tramite i soli avverbi *"poco / abbastanza / molto"*.
5. **Clausola di equità inclusiva (PDP/PEI)**: esplicitare nei descrittori che si valuta il processo cognitivo e non l'ostacolo strumentale (tratto grafico in disgrafia, refusi ortografici in disortografia), garantendo che l'uso legittimo degli strumenti compensativi e dello *[scaffolding](https://it.wikipedia.org/wiki/Scaffolding)* consenta di raggiungere anche il **Livello 4 Avanzato**.

### 2.4 "Bonifica" di una Vecchia Griglia Reale con Gemini Multimodale
Proprio come la *"Radiografia"* di una vecchia verifica nell'Incontro 2, è possibile recuperare le griglie di dipartimento già in uso senza ripartire da zero:
1. si allega con `+` in Gemini il PDF, il Documento Google o la **foto** della griglia esistente;
2. si chiede al modello *Thinking* una **diagnosi rapida** (individuazione di avverbi vaghi, squilibri mnemonici `LOTS 1` e penalizzazioni strumentali per DSA/BES/NAI);
3. si fa riscrivere la stessa griglia in formato **Rubrica KSM `40/40/20`** con verbi osservabili e clausola PDP/PEI, pronta per *"Esporta in Fogli"*.

### 2.5 Evolvere la `Skill` dell'Incontro 2: Modificarla o Creare una Skill Gemella
Per non ripetere ogni volta le regole docimologiche, il docente può scegliere tra due strategie su Google Gemini:
* **Opzione 1 — Modificare la Skill dell'Incontro 2** (`Menu → Skill → ⋮ → Modifica`): aggiungere in fondo al campo *Istruzioni* la sezione dedicata a Rubriche KSM `40/40/20` e Feedback `🌟-🔍-🚀` e caricare in **Conoscenze (`+`)** la griglia d'istituto da Drive.
* **Opzione 2 — Creare una Skill Gemella dedicata** (`+ Nuova Skill`, es. `Valutatore KSM — [Materia]`): mantiene separata la progettazione delle verifiche dalla fase di valutazione, rubrica e feedback, con istruzioni permanenti sempre pronte.

---

## Capitolo 3 — Dalla Rubrica Docente all'Autovalutazione Studente e all'Importazione in Google Classroom

### 3.1 Tradurre la Rubrica in "Linguaggio Studente" (11–14 anni) con un solo Prompt
Una rubrica tecnica scritta con lessico docimologico è indispensabile per il docente e per il Consiglio di Classe, ma risulta ostica per un ragazzo di 11–14 anni. Una volta generata la rubrica docente in Gemini, basta un secondo prompt consecutivo nella stessa chat:
> *"Ora trasforma questa rubrica in una breve Scheda di Autovalutazione in prima persona ('Io so...', 'Come ho lavorato oggi') adatta a studenti di [1ª/2ª/3ª] media, usando parole semplici, incoraggianti e ad alta leggibilità."*

Questo attiva la dimensione **`D. Conoscenza Metacognitiva`** (sottotipi `Db` comprensione del compito e `Dc` conoscenza dei propri punti di forza e di miglioramento): lo studente non subisce il voto come un verdetto misterioso, ma impara a leggere la propria prova.

### 3.2 Esportazione in Google Fogli, Griglie Classroom (Template) e Banca Commenti (*Comment Bank*)
Quando Gemini restituisce la rubrica in formato tabellare (nella chat della verifica o tramite la **Skill** aggiornata/gemella), compare in basso il pulsante nativo **"Esporta in Fogli"**. Con un clic la rubrica diventa un file di **[Google Fogli](https://support.google.com/docs/topic/9054603?hl=it)** salvato nel Drive del docente, subito pronto come archivio docimologico o per la stampa.

All'interno di **[Google Classroom](https://support.google.com/edu/classroom/answer/9335069?hl=it)**, due funzioni moltiplicano la velocità di correzione:
1. **`+ Griglia` (*Rubric*) e Template Fogli ufficiale**: la funzione *Importa da Fogli* di Classroom riconosce **esclusivamente Fogli strutturati secondo il Template ufficiale di Google Classroom**, non una tabella libera esportata da Gemini. Per importarla basta copiare i descrittori validati dei 3 criteri (`K`, `S`, `M`) e dei 4 livelli nel **Template Fogli ufficiale** (oppure inserirli in *Crea griglia*). Lo studente vede la griglia prima della consegna e riceve il riscontro cliccabile per asse.
2. **[Banca Commenti (*Comment Bank*)](https://support.google.com/edu/classroom/answer/9048436?hl=it)** ([▶️ Video tutorial](https://www.youtube.com/watch?v=gYC9eB7mI2I)): aprendo un elaborato consegnato su Classroom (barra destra → icona *Banca commenti → `+ Aggiungi alla banca`*), il docente salva una sola volta i feedback formativi `🌟-🔍-🚀` generati da Gemini. Durante la correzione dei compiti, basta digitare `#` in un commento per richiamare e personalizzare il feedback in **1 clic**.

---

## Capitolo 4 — Feedback Formativo (*Feed-Forward*), Gemini Canvas, Doppio Registro Famiglie & I 6 Esempi dell'Incontro 3

### 4.1 Dal Feedback retrospettivo al *Feed-Forward* (Hattie & Timperley)
Secondo le celebri meta-analisi di John Hattie (*Visible Learning*), il **[feedback formativo](https://en.wikipedia.org/wiki/Corrective_feedback)** è uno dei fattori a più alto impatto sull'apprendimento degli studenti, a condizione che non si limiti a dire cosa è sbagliato nel passato (*feedback retrospettivo*), ma indichi **quale azione concreta compiere nel passo successivo**, secondo il modello del **[Feed-Forward](https://en.wikipedia.org/wiki/Feed_forward_(control))**:
1. **🌟 Punto di forza (*Glow*)**: riconoscere ciò che lo studente ha compreso o impostato bene (protegge l'autoefficacia e la motivazione, cruciale per BES e DSA);
2. **🔍 Punto di attenzione (*Grow*)**: spiegare con parole semplici la natura dell'errore commesso;
3. **🚀 Il tuo prossimo passo (*Feed-Forward*)**: assegnare **1 micro-esercizio mirato da 5–10 minuti** costruito da Gemini esattamente su quell'inciampo.

### 4.2 Cos'è `Gemini Canvas`, i Suoi 4 Vantaggi nella Didattica e la Calibrazione dal Compito Anonimo
**[Gemini Canvas](https://gemini.google/overview/canvas/)** è uno spazio di lavoro a due pannelli affiancati (chat a sinistra, documento modificabile a destra), utile in **tutta la didattica quotidiana** — non solo per rubriche e feedback, ma anche per adattare dispense *Easy-to-Read*, rifinire singole domande di una verifica UDL, scrivere schede di recupero, note per le famiglie e materiali interattivi. Offre **4 vantaggi operativi**:
1. **Modifica chirurgica col mouse**: evidenzi una sola frase, un paragrafo o un singolo quesito senza rigenerare l'intero documento;
2. **Calibrazione rapida di tono e lunghezza**: tramite i comandi rapidi puoi rendere qualsiasi testo più breve, più caldo o più semplice;
3. **Controllo visivo immediato**: vedi già la scheda, la verifica o la comunicazione impaginata come la leggerà il destinatario;
4. **Esportazione in 1 clic** verso Google Documenti (pronta per `Lexend 12 pt`).

Nella pratica di laboratorio (Fase 3B), si parte da **1 breve errore reale trascritto in forma anonima** (senza nome né foto riconoscibile) e lo si calibra in Canvas in due varianti: *Versione incoraggiante* (1ª media / bassa autostima) e *Versione Easy-to-Read / Italiano L2 (A2)* per alunni NAI.

### 4.3 Doppio Registro Comunicativo: Studente vs Famiglia / Registro Elettronico (e Mediazione Bilingue NAI)
Nella comunicazione scolastica il **[registro comunicativo](https://it.wikipedia.org/wiki/Registro_(linguistica))** deve adattarsi al destinatario:
* **Registro 1 — Per lo Studente** (su Classroom o sul compito): diretto ("tu"), breve (max 3 righe `🌟-🔍-🚀`), orientato a un'azione immediata e leggibile anche ad alta voce/nota audio per DSA.
* **Registro 2 — Per la Famiglia** (sul Registro Elettronico o ai colloqui): professionale, costruttivo e mai colpevolizzante; indica prima un progresso concreto osservato, poi l'aspetto da consolidare e **1 strategia serena** per supportare il ripasso a casa (es. 10 minuti con la scheda o l'Audio Overview dell'Incontro 1).
* **Mediazione linguistica bilingue per famiglie NAI**: Gemini può affiancare alla nota in italiano una traduzione cordiale e semplice nella lingua della famiglia, rafforzando l'alleanza educativa scuola-famiglia.

### 4.4 I 6 Esempi Disciplinari dell'Incontro 3 (con Collegamenti Diretti al Ricettario)
Per il laboratorio dell'Incontro 3 sono pronti **6 esempi completi** nel [Ricettario dei 30 Esempi](../Materiali_Trasversali/01_Ricettario_Prompt_30_Esempi_Scuola_Media.md) (clicca su ciascun collegamento per aprire il prompt completo):

1. **[Esempio #05 — Italiano (3ª Media)](../Materiali_Trasversali/01_Ricettario_Prompt_30_Esempi_Scuola_Media.md#esempio-05)**: Rubrica di valutazione KSM per la produzione di un testo argomentativo (con tutela per alunni con disortografia/PDP) + checklist di autovalutazione in 5 punti.
2. **[Esempio #20 — Seconda Lingua: Francese / Spagnolo (1ª–2ª Media)](../Materiali_Trasversali/01_Ricettario_Prompt_30_Esempi_Scuola_Media.md#esempio-20)**: Scheda di dialogo guidato, supporto fonetico/ortografico e feedback formativo per alunni con DSA.
3. **[Esempio #23 — Tecnologia / Disegno Tecnico (1ª–2ª Media)](../Materiali_Trasversali/01_Ricettario_Prompt_30_Esempi_Scuola_Media.md#esempio-23)**: Rubrica di valutazione KSM per una tavola di Disegno Geometrico / Proiezioni Ortogonali equa per alunni con **disgrafia o difficoltà grafo-motorie** + checklist di autoverifica prima della consegna.
4. **[Esempio #26 — Musica (1ª–2ª Media)](../Materiali_Trasversali/01_Ricettario_Prompt_30_Esempi_Scuola_Media.md#esempio-26)**: Rubrica KSM per prova pratica di esecuzione strumentale/vocale che valorizza l'uso dello spartito compensativo (note colorate) e l'ascolto in musica d'insieme.
5. **[Esempio #28 — Educazione Fisica (2ª Media)](../Materiali_Trasversali/01_Ricettario_Prompt_30_Esempi_Scuola_Media.md#esempio-28)**: Scheda di Autovalutazione Metacognitiva motoria (Asse `M`: impegno, Fair Play, gestione dell'errore in partita, ruolo di arbitro/osservatore) + quesiti situazionali.
6. **[Esempio #30 — IRC / Attività Alternativa ed Educazione Civica (2ª–3ª Media)](../Materiali_Trasversali/01_Ricettario_Prompt_30_Esempi_Scuola_Media.md#esempio-30)**: Prova autentica su Micro-Scenario di Cittadinanza Digitale con Rubrica KSM focalizzata sui processi superiori **HOTS (`4. Analizzare`, `5. Valutare`)** e sull'asse **M (`Mindset & Metacognition`)**.

---

## Capitolo 5 — Deontologia del Feedback Assistito dall'IA (*Human-in-the-Loop*)

Oltre al protocollo privacy/GDPR già affrontato nell'Incontro 1 (in fase di correzione si trascrive in Gemini esclusivamente il singolo passaggio errato anonimo, mai il nome o la foto riconoscibile del compito), la valutazione assistita dall'IA richiede due regole deontologiche di **[Human-in-the-Loop](https://en.wikipedia.org/wiki/Human-in-the-loop)** coerenti con l'**[AI Act europeo — Regolamento UE 2024/1689](https://digital-strategy.ec.europa.eu/it/policies/regulatory-framework-ai)**:
1. **Divieto di valutazione automatizzata cieca**: l'IA non attribuisce mai il voto finale a uno studente reale; propone la struttura della rubrica e una bozza di commento formativo che il docente valida e personalizza con la propria sensibilità pedagogica.
2. **Tono educativo e orientato alla crescita (*Growth Mindset*)**: verificare sempre che il feedback generato giudichi **la strategia o il passaggio del compito**, mai la persona o l'intelligenza dello studente (secondo la teoria del *[Growth Mindset](https://en.wikipedia.org/wiki/Mindset#Fixed_and_growth_mindset)* di Carol Dweck).

---

## Capitolo 6 — Glossario Ragionato dei Termini Tecnici dell'Incontro 3 (con Collegamenti Esterni)

| Termine Tecnico | Spiegazione sintetica per il docente | Collegamento esterno di approfondimento |
| :--- | :--- | :--- |
| **Autovalutazione (*Self-Assessment*)** | Processo metacognitivo con cui lo studente valuta la qualità del proprio lavoro e delle proprie strategie rispetto a criteri chiari e condivisi. | [Wikipedia IT — Autovalutazione](https://it.wikipedia.org/wiki/Autovalutazione) |
| **Banca Commenti (*Comment Bank*)** | Archivio personale in Google Classroom dove salvare feedback formativi ricorrenti e richiamarli con `#` durante la correzione dei compiti. | [Guida Google Classroom — Banca commenti](https://support.google.com/edu/classroom/answer/9048436?hl=it) |
| **Disgrafia e Disortografia** | Disturbi Specifici dell'Apprendimento (L. 170/2010) che riguardano rispettivamente la realizzazione grafica/motoria della scrittura e la correttezza ortografica; nelle griglie KSM non devono penalizzare la valutazione dei processi cognitivi. | [Wikipedia IT — Disgrafia](https://it.wikipedia.org/wiki/Disgrafia) · [Disortografia](https://it.wikipedia.org/wiki/Disortografia) |
| **Effetto Alone (*Halo Effect*)** | Bias cognitivo per cui un singolo tratto visibile (es. calligrafia ordinata o disordinata, comportamento in classe) influenza il giudizio complessivo sulla prova. | [Wikipedia IT — Effetto alone](https://it.wikipedia.org/wiki/Effetto_alone) |
| **Effetto Pigmalione** | Fenomeno psicopedagogico per cui le aspettative (positive o negative) del docente influenzano il rendimento reale degli studenti. | [Wikipedia IT — Effetto Pigmalione](https://it.wikipedia.org/wiki/Effetto_Pigmalione) |
| **Feed-Forward** | Evoluzione del feedback formativo: anziché soffermarsi solo sull'errore passato, fornisce indicazioni operative concrete su cosa fare nel passo successivo. | [Wikipedia EN — Feed forward](https://en.wikipedia.org/wiki/Feed_forward_(control)) |
| **Feedback Formativo (*Corrective Feedback*)** | Informazione restituita allo studente per colmare il divario tra il livello attuale della prestazione e l'obiettivo di apprendimento atteso. | [Wikipedia EN — Corrective feedback in education](https://en.wikipedia.org/wiki/Corrective_feedback) |
| **Gemini Canvas** | Spazio di lavoro affiancato di Google Gemini che permette di selezionare e modificare singole frasi col mouse, calibrare tono/lunghezza ed esportare in 1 clic in Google Documenti. | [Google Gemini — Canvas](https://gemini.google/overview/canvas/) |
| **Griglie di Google Classroom (*Rubrics*)** | Funzione nativa di Google Classroom che permette di allegare a un compito una rubrica strutturata in criteri e livelli (creata o importata tramite Template Fogli ufficiale). | [Guida di Google Classroom — Creare o riutilizzare una griglia](https://support.google.com/edu/classroom/answer/9335069?hl=it) |
| **Growth Mindset (Mentalità di crescita)** | Teoria psicologica (Carol Dweck) secondo cui le abilità cognitive si sviluppano attraverso l'impegno, le buone strategie e l'analisi costruttiva dell'errore (*Valutare per crescere*). | [Wikipedia EN — Fixed and growth mindset](https://en.wikipedia.org/wiki/Mindset#Fixed_and_growth_mindset) |
| **Registro Comunicativo** | Scelta del tono, del lessico e della struttura di un messaggio in base al destinatario (es. linguaggio diretto e operativo per lo studente vs nota collaborativa per la famiglia sul Registro Elettronico). | [Wikipedia IT — Registro (linguistica)](https://it.wikipedia.org/wiki/Registro_(linguistica)) |
| **Rubrica di Valutazione (*Scoring Rubric*)** | Tabella docimologica che incrocia indicatori/dimensioni con livelli graduati di padronanza descritti tramite comportamenti osservabili. | [Wikipedia EN — Rubric (academic)](https://en.wikipedia.org/wiki/Rubric_(academic)) |
| **Valutazione Formativa vs Sommativa** | La valutazione *formativa* accompagna il percorso per migliorarlo in itinere; quella *sommativa* tira le somme al termine di un'unità o quadrimestre. | [Wikipedia IT — Valutazione scolastica](https://it.wikipedia.org/wiki/Valutazione_scolastica) |

---

## Capitolo 7 — Valutazione delle Fonti secondo il Criterio KSM (Anderson & Krathwohl + KSM)

Tutte le fonti esterne citate nella presente dispensa sono state selezionate e classificate applicando i tre assi del **Criterio KSM** (**K `35%` `[A5, B5]`**, **S `40%` `[C4, C5]`**, **M `25%` `[B4, D5]`**):

| Fonte / Riferimento Esterno | Criterio K — Knowledge `[A5, B5]` (35%) | Criterio S — Skills & Metodo `[C4, C5]` (40%) | Criterio M — Mindset & Triangolazione `[B4, D5]` (25%) | Livello KSM |
| :--- | :--- | :--- | :--- | :---: |
| **Normattiva, MIM & Commissione Europea** (*D.Lgs. 62/2017, L. 170/2010, AI Act UE 2024/1689*) | **[A5/B5]** Fonti legislative primarie nazionali ed europee su valutazione nel primo ciclo, DSA e sorveglianza umana sull'IA. | **[C5]** Criteri giuridici vincolanti per l'equità valutativa e la trasparenza. | **[D5]** Piena neutralità e ufficialità istituzionale. | **Livello A** *(Primaria / Gold Standard)* |
| **Documentazione Ufficiale Google Workspace for Education (Guida Google Classroom — Griglie / Rubrics e Google Fogli)** | **[A5/B4]** Documentazione tecnica ufficiale sulle funzioni di creazione, importazione e condivisione delle griglie in Classroom. | **[C4/C5]** Istruzioni procedurali passo-passo direttamente verificabili nell'ambiente scolastico. | **[B4/D5]** Fonte primaria del produttore del software in uso nella scuola. | **Livello B** *(Qualificata / Ufficiale)* |
| **Voci Enciclopediche Scientifiche e Docimologiche (Wikipedia IT/EN)** (*Rubric, Valutazione scolastica, Docimologia, Effetto Alone, Effetto Pigmalione, Corrective Feedback, Growth Mindset*) | **[A2/B4]** Sintesi concettuali basate sulla letteratura psicopedagogica internazionale (Anderson & Krathwohl, Hattie & Timperley, Dweck, Rosenthal). | **[C3/C4]** Tracciabilità bibliografica verso gli studi empirici primari. | **[B4/D3]** Scopo informativo aperto, triangolato con i modelli formali del corso (Tassonomia A&K e Criterio KSM). | **Livello B / C** *(Qualificata / Divulgativa verificata)* |
