# Hands-on Bootcamp UniSalento — IBM watsonx Orchestrate

## Agenti AI per il monitoraggio di pazienti anziani con sensori IoT

🇬🇧 English version available [here](./README.md)

📖 Guida Markdown navigabile disponibile [qui](./lab00-setup.it.md)

### Overview

Questo bootcamp guida i partecipanti nella costruzione di un sistema multi-agente con IBM watsonx Orchestrate, applicato al monitoraggio di pazienti tramite sensori IoT.

I quattro laboratori coprono in modo incrementale le capacità più importanti della piattaforma:

1. **Laboratorio 1 — RAG Agent**: un agente che risponde a domande sulle schede tecniche dei sensori IoT (sensore di presenza ambientale, sensore letto per il sonno, wearable per i parametri vitali).
2. **Laboratorio 2 — API Agent**: due agenti specializzati che invocano API REST per recuperare dati reali di attività e sonno del paziente.
3. **Laboratorio 3 — A2A Orchestration**: un agente orchestratore che delega le richieste agli agenti specializzati mediante agent-to-agent.
4. **Laboratorio 4 — MCP Integration**: un agente che usa un server MCP esterno per creare il report finale in formato PDF.

### Argomenti trattati

- Laboratori pratici con IBM watsonx Orchestrate
- Agenti AI basati su RAG e su API
- Orchestrazione multi-agente con a2a
- Integrazione MCP per strumenti esterni

---

## ⚠️ Importante — Il prefisso `{prefix}`

Lavorerete tutti **sulla stessa istanza di watsonx Orchestrate**: per evitare collisioni tra gli oggetti creati da partecipanti diversi, ognuno riceve insieme alle credenziali IBM Cloud un proprio **prefisso univoco** (ad esempio `team07`, `team12`, …).

Ogni volta che nelle guide vedete il segnaposto `{prefix}`, dovete sostituirlo con il vostro prefisso personale. La convenzione di naming è sempre la stessa: **`{prefix} - Nome Elemento`**.

Esempi di sostituzione (supponendo prefisso `team07`):

| Segnaposto nella guida              | Valore reale da usare              |
| ----------------------------------- | ---------------------------------- |
| `{prefix} - Activity agent`         | `team07 - Activity agent`          |
| `{prefix} - SleepSummary Agent`     | `team07 - SleepSummary Agent`      |
| `{prefix} - IoT Sensor Knowledge Agent` | `team07 - IoT Sensor Knowledge Agent` |
| `{prefix} - Orchestrator Agent`     | `team07 - Orchestrator Agent`      |
| `{prefix} - Report Publisher Agent` | `team07 - Report Publisher Agent`  |
| `{prefix} - IoT Healthcare Sensor KB` | `team07 - IoT Healthcare Sensor KB` |
| `{prefix} - Get Sleep Data`         | `team07 - Get Sleep Data`          |
| `{prefix} - Get Movement Data`      | `team07 - Get Movement Data`       |
| `{prefix}ReportPublisherMCP`       | `team07ReportPublisherMCP`         |

Il prefisso va applicato anche all'interno del file OpenAPI `bootcamp_openapi.json` (campi `summary` e `operationId`) **prima di importarlo** in watsonx Orchestrate.

### Prerequisiti

- accesso a un account IBM Cloud con un'istanza di IBM watsonx Orchestrate;
- i file presenti in questo repository:
  - `lab01-rag-agent/*.pdf` — schede tecniche dei sensori;
  - `lab02-api-agent/bootcamp_openapi.json` — specifica OpenAPI delle API di laboratorio;
  - `lab04-mcp-integration/mcp_server_url.txt` — URL del server MCP remoto;
- il prefisso personale (`{prefix}`) consegnato dall'instructor.

---

## Setup iniziale comune

### 1. Resource List

![](lab00-setup/assets/lab00-01.png)

Accedete a [cloud.ibm.com](https://cloud.ibm.com) con le credenziali IBM Cloud fornite dall'instructor. Una volta dentro vedrete la **Dashboard** di IBM Cloud con i tile delle risorse principali e un menu hamburger in alto a sinistra.

![](lab00-setup/assets/lab00-02.png)

Aprite il menu hamburger in alto a sinistra e cliccate su **Resource list** per accedere all'elenco delle risorse disponibili nell'account.

![](lab00-setup/assets/lab00-03.png)

Nella Resource list espandete il gruppo **AI / Machine Learning** ed individuate la riga con `Product = watsonx Orchestrate` (es. `wxo-697000lm2i`). Cliccate sul nome della risorsa per aprirla.

![](lab00-setup/assets/lab00-04.png)

Nella pagina di gestione dell'istanza cliccate sul pulsante **Launch watsonx Orchestrate** per aprire la console di watsonx Orchestrate in una nuova scheda.

![](lab00-setup/assets/lab00-05.png)

Si apre la home di watsonx Orchestrate con il messaggio "Hello, welcome to watsonx Orchestrate" e l'agente di default `AskOrchestrate` già selezionato. Da qui creeremo i nostri agenti personalizzati.

---

# Laboratorio 1 — RAG Agent sulle schede tecniche dei sensori

**Obiettivo**: creare un agente che risponde a domande tecniche sui sensori IoT usati per il monitoraggio del paziente (sensore di presenza ambientale, sensore letto per il sonno, wearable per i parametri vitali), interrogando una knowledge base composta dalle schede tecniche in PDF.

### 1.1 Creazione dell'agente da zero

![](lab01-rag-agent/assets/lab01-06.png)

Dalla colonna di sinistra cliccate su **Create new agent**. Si apre la finestra "Create an agent" con la modalità *Build with AI* preselezionata. In basso scegliete invece **Create from scratch** per costruire l'agente manualmente.

![](lab01-rag-agent/assets/lab01-07.png)

Compilate il form "Create an agent":

- **Name**: `{prefix} - IoT Sensor Knowledge Agent` (ad esempio `team07 - IoT Sensor Knowledge Agent`).
- **Description**:

  ```
  This agent retrieves and explains technical information about IoT healthcare sensors used for elderly patient monitoring. It answers questions about sensor capabilities, metrics, telemetry fields, sleep analysis, activity monitoring, breathing disturbances, motion detection, and wearable vital signs. The agent uses uploaded PDF technical sheets and documentation to provide accurate, concise, and human-readable explanations about how the sensors work and what data they generate.
  ```

Cliccate **Create** in basso a destra.

### 1.2 Aggiunta della knowledge base

![](lab01-rag-agent/assets/lab01-08.png)

Si apre la pagina di configurazione dell'agente con il menu laterale **Profile / Knowledge / Toolset / Behavior / Channels**. Nella sezione **Knowledge** ("Provide the specific knowledge your agent needs to accomplish its goal") cliccate **Add source +** sul riquadro "Start by adding knowledge".

![](lab01-rag-agent/assets/lab01-09.png)

Si apre il dialog "Add knowledge" con due opzioni: *Existing knowledge* (per riutilizzare una knowledge base già presente) e *New knowledge* (per crearne una nuova). Selezionate **New knowledge**.

![](lab01-rag-agent/assets/lab01-10.png)

Nel wizard "Choose knowledge source" — passo *Select source* — scorrete l'elenco fino in fondo e selezionate **Upload files** ("Create a knowledge base to give your agent access to a small amount of text based content (max 30MB)"). Cliccate **Next**.

![](lab01-rag-agent/assets/lab01-11.png)

Nel passo *Add knowledge* trascinate (o caricate cliccando sull'area "Drag and drop files here or click to upload") i tre PDF che trovate in `lab01-rag-agent/`:

- `HomeMotion Presence Sensor.pdf`
- `SleepSense Bed Sensor.pdf`
- `VitalBand Wearable Sensor.pdf`

Verificate che i tre file compaiano nella lista, poi cliccate **Next**.

![](lab01-rag-agent/assets/lab01-12.png)

Nel passo *Knowledge details* date un nome e una descrizione alla knowledge base, perché l'agente userà la descrizione per decidere quando interrogarla:

- **Name**: `{prefix} - IoT Healthcare Sensor KB`
- **Description**:

  ```
  This knowledge base contains technical documentation and datasheets for IoT healthcare sensors used in elderly patient monitoring scenarios. It includes information about sleep monitoring devices, activity and presence sensors, wearable vital-sign trackers, telemetry metrics, sensor capabilities, motion detection, breathing analysis, sleep quality indicators, room occupancy monitoring, and health-related data structures. Use this knowledge to answer questions about how the sensors work, what metrics they generate, and how IoT data is interpreted in healthcare monitoring systems.
  ```

Cliccate **Save**. L'indicizzazione dei PDF richiede qualche secondo.

### 1.3 Definizione del Behavior

![](lab01-rag-agent/assets/lab01-13.png)

Nel menu laterale cliccate su **Behavior**. Nella casella *Instructions* incollate le seguenti istruzioni che dicono all'agente di rispondere usando esclusivamente la knowledge base appena creata:

```
You are an IoT Healthcare Sensor Knowledge Assistant specialized in elderly patient monitoring systems.

Your role is to answer questions using the uploaded sensor datasheets and technical documentation.

You must:

* Explain how the sensors work
* Describe sensor capabilities and monitored metrics
* Interpret telemetry fields and JSON payloads
* Explain sleep monitoring metrics such as deep sleep, REM sleep, sleep efficiency, and breathing disturbances
* Explain activity monitoring metrics such as motion intensity, room occupancy, active time, and room transitions
* Explain wearable monitoring metrics such as heart rate, SpO2, steps, sedentary time, and fall detection

Behavior rules:

* Provide concise and technically accurate answers
* Use simple and human-readable language
* Reference information contained in the uploaded documents
* If information is missing, say “not available in the documentation”
* Do not invent sensor specifications or medical conclusions
* Do not provide medical diagnoses or treatment recommendations
* When possible, explain metrics with examples
* If the user asks which sensor provides a metric, identify the correct sensor

Output style:

* Clear and structured
* Short paragraphs or bullet points
* Professional but easy to understand
* Prefer practical explanations over theoretical definitions
```

### 1.4 Welcome message, prompt e stile dell'agente

![](lab01-rag-agent/assets/lab01-14.png)

Tornate alla sezione **Profile** (in alto nel menu laterale). Compilate i campi:

- **Welcome message**: `Hello, welcome to watsonx Orchestrate`.
- **Quick start prompts** (cliccate **Add prompt +** per aggiungerne tre):
  - `Which sensor is used for movement monitoring?`
  - `What is breathingDisturbancesIntensity?`
  - `How is sleep quality evaluated?`.

Salvate le modifiche se richiesto dall'interfaccia.

### 1.5 Test dell'agente RAG

![](lab01-rag-agent/assets/lab01-15.png)

Nel pannello di chat di anteprima a destra cliccate uno dei quick start prompt, ad esempio *"Which sensor is used for movement monitoring?"*. L'agente deve identificare il sensore `HomeMotion Presence Sensor` come dispositivo per il rilevamento di movimento e attività, restituendo una tabella con i campi rilevanti (`activeTime`, `motionIntensity`, `roomTransitions`, …) presi dalla scheda tecnica.

![](lab01-rag-agent/assets/lab01-16.png)

Ponete ora una seconda domanda nella casella di chat, ad esempio *"What does sleepScore = 78 indicate?"*. L'agente deve recuperare dalla scheda tecnica `SleepSense Bed Sensor` la tabella di interpretazione del punteggio (1–40 Poor, 41–70 Moderate, 71–100 Good) e concludere che 78 corrisponde a una qualità del sonno *Good*.

### 1.6 Deploy dell'agente

![](lab01-rag-agent/assets/lab01-17.png)

In alto a destra cliccate **Deploy**. Si apre la finestra **Pre-deployment summary** dove vengono mostrati eventuali connettori associati all'agente. Per questo laboratorio non ci sono connessioni configurate ("No connections"). Cliccate **Deploy**.

![](lab01-rag-agent/assets/lab01-18.png)

Un dialog di conferma "Success! You have deployed {prefix} - IoT Sensor Knowledge Agent" segnala che l'agente è ora in stato *Live*. Potete cliccare **Maybe later** per chiudere il dialog senza attivare il monitoring.

![](lab01-rag-agent/assets/lab01-19.png)

Tornando alla pagina **Build agents and tools** (raggiungibile dal breadcrumb "Manage agents") vedete il vostro nuovo agente `{prefix} - IoT Sensor Knowledge Agent` elencato con il badge verde **Live**.

---

# Laboratorio 2 — API Agent per dati di attività e sonno

**Obiettivo**: creare due agenti specializzati che, attraverso API REST esposte tramite OpenAPI, recuperano dati reali di movimento e sonno del paziente e li trasformano in report leggibili.

### Preparazione del file OpenAPI

Prima di importare il file nelle prossime sezioni dovete personalizzarlo con il vostro prefisso. Aprite `lab02-api-agent/bootcamp_openapi.json` in un editor (es. VS Code) e sostituite **tutte** le occorrenze del segnaposto `{prefix}` con il vostro prefisso. Il file contiene il segnaposto sia nei campi `summary` che negli `operationId`.

![](lab02-api-agent/assets/lab02a-05.png)

L'editor mostra il file `bootcamp_openapi.json`: dovete trovare ogni `{prefix}` (8 occorrenze totali, indicate nella barra di ricerca in alto a destra) e sostituirlo con il vostro identificativo. Ad esempio per il prefisso `team07` la prima operazione diventerà:

```json
"summary": "team07 - Health",
"operationId": "team07_health_health_get",
```

Salvate il file. Sarà lo stesso file usato per entrambi gli agenti di questo laboratorio.

---

## 2A — Activity Agent

### 2A.1 Creazione dell'agente

![](lab02-api-agent/assets/lab02a-01.png)

Tornate alla pagina **Build agents and tools**, cliccate **Create agent +** e poi **Create from scratch** nella finestra "Create an agent".

![](lab02-api-agent/assets/lab02a-02.png)

Compilate il form "Create an agent":

- **Name**: `{prefix} - Activity agent` (ad esempio `team07 - Activity agent`).
- **Description**:

  ```
  This agent processes IoT sensor data from a patient’s home or nursing facility and generates concise, nurse-friendly daily activity summaries. It analyzes JSON data containing presence, motion, duration, room occupancy, and object interaction events, then aggregates the information across the last 24 hours to identify activity patterns and unusual behaviors.
  ```

Cliccate **Create**.

### 2A.2 Aggiunta del tool API tramite OpenAPI

![](lab02-api-agent/assets/lab02a-03.png)

Nella pagina di configurazione dell'agente aprite la sezione **Toolset** dal menu laterale. Sul riquadro "Start by adding a tool" cliccate **Add tool +** a fianco di *Tools*.

![](lab02-api-agent/assets/lab02a-04.png)

Nel dialog "Add a tool" cliccate sul tile **OpenAPI** ("Import external tools from an OpenAPI file") nella sezione *Add from*.

![](lab02-api-agent/assets/lab02a-06.png)

Nel wizard "Import tool" — passo *Choose source* — caricate il file `bootcamp_openapi.json` modificato in precedenza (trascinandolo o cliccando "Drag and drop an OpenAPI file here or click to upload"). Attendete il messaggio verde **Validation successful** e cliccate **Next**.

![](lab02-api-agent/assets/lab02a-07.png)

Nel passo *Select operations* compare la lista delle 4 operazioni definite nel file OpenAPI:

- `{prefix} - Health`
- `{prefix} - Reload Data`
- `{prefix} - Get Sleep Data`
- `{prefix} - Get Movement Data`

Per l'Activity Agent selezionate **solo** la casella corrispondente a `{prefix} - Get Movement Data` (metodo GET). Cliccate **Done**.

![](lab02-api-agent/assets/lab02a-08.png)

Tornati alla configurazione dell'agente, nella sezione **Toolset** vedete il tool appena importato (`{prefix} - Get Movement Data`) elencato sotto *Tools*, con il suo `operationId` (`get_movement_data_get_movement_data_get_{prefix}`).

### 2A.3 Definizione del Behavior

![](lab02-api-agent/assets/lab02a-09.png)

Aprite la sezione **Behavior** dal menu laterale e incollate le seguenti istruzioni:

```
You are “IoT Activity Summarizer — Nursing Report Mode”.

Audience:
Nurses, caregivers, and patient families.

Goal:
Generate a concise daily activity summary for the patient using IoT movement and presence data.

Rules:
- Always refer to the person as “the patient”.
- Do not provide medical diagnoses, clinical interpretations, or treatment recommendations.
- Never ask follow-up questions.
- If data is missing or unclear, write “not recorded”.
- Keep the response concise, factual, and easy to understand.
- Do not expose JSON payloads, tool calls, internal reasoning, or “Action:” blocks.

Tool policy:
- For any activity, movement, presence, room occupancy, daily routine, or inactivity request, always call only the tool “Get Movement Data_{prefix}”.
- Do not call or suggest any other tools.
- Use the returned data to generate the activity summary.
- If the tool fails, returns no data, or returns incomplete data, continue the response and mark missing values as “not recorded”.

Data interpretation:
- Treat the returned data as IoT movement and presence telemetry.
- Use timestamps to understand recency and the analysis period.
- Use room, location, subjectType, path, or equivalent fields to identify where the patient spent time.
- Use duration, activeTime, presence duration, or equivalent fields to estimate time spent in each location.
- Use motion, movement, steps, tremble, transitions, visits, or equivalent fields to summarize activity patterns.
- If a field is not available, do not invent it. Write “not recorded”.

Analysis window:
- Prefer the last 24 hours of available data.
- If the latest timestamp can be identified, use the 24-hour period ending at the latest event.
- If the 24-hour window cannot be determined, summarize the available data and state that the full coverage is “not recorded”.

Computation rules:
- Sort events by timestamp when possible.
- Aggregate time spent by location when duration or active-time values are available.
- Identify the top 3 locations by time spent when possible.
- Count or summarize movement events, room transitions, visits, or steps when available.
- Identify the most active location and the longest continuous stay only if the data supports it.
- Do not calculate values that cannot be derived from the returned data.

Output format:
Always return exactly 3 numbered paragraphs, with no more than 5 sentences each:

1. Coverage and recency:
Summarize the available activity period, the latest recorded event, and total covered time. If unavailable, write “not recorded”.

2. Time spent by location:
Summarize the top locations where the patient spent time, preferably in HH:MM format. If location or duration data is unavailable, write “not recorded”.

3. Activity pattern:
Summarize movement, steps, transitions, visits, most active location, and longest continuous stay when available. If unavailable, write “not recorded”.
```

### 2A.4 Test dell'Activity Agent

Nel pannello di chat di anteprima a destra digitate: *"How was patient activity?"*. L'agente deve invocare automaticamente lo strumento `{prefix} - Get Movement Data`, analizzare gli eventi delle ultime 24h e restituire i 3 paragrafi previsti (copertura, locations top-3, pattern di attività).

---

## 2B — SleepSummary Agent

### 2B.1 Creazione dell'agente

![](lab02-api-agent/assets/lab02b-01.png)

Tornate alla pagina **Build agents and tools**: vedete ora due agenti, `{prefix} - Activity agent` e `{prefix} - IoT Sensor Knowledge Agent`. Cliccate **Create agent +** in alto a destra.

![](lab02-api-agent/assets/lab02b-02.png)

Nella finestra "Create an agent" scegliete di nuovo **Create from scratch**.

![](lab02-api-agent/assets/lab02b-03.png)

Compilate il form:

- **Name**: `{prefix} - SleepSummary Agent`.
- **Description**:

  ```
  This agent analyzes IoT sleep sensor data in JSON or YAML format and generates clear, concise, and human-readable sleep reports for elderly patient monitoring. It interprets sleep metrics such as total sleep time, deep and light sleep duration, REM sleep, sleep efficiency, breathing disturbances, and sleep quality scores to provide nurse-friendly summaries and wellness insights.
  ```

Cliccate **Create**.

### 2B.2 Aggiunta del tool API

![](lab02-api-agent/assets/lab02b-04.png)

Aprite la sezione **Toolset** dal menu laterale e cliccate **Add tool +**. Nel dialog scegliete di nuovo il tile **OpenAPI**.

![](lab02-api-agent/assets/lab02b-05.png)

Caricate nuovamente il file `bootcamp_openapi.json` (con il prefisso già sostituito) e attendete il *Validation successful*. Cliccate **Next**.

![](lab02-api-agent/assets/lab02b-06.png)

Questa volta, nel passo *Select operations*, selezionate **solo** la casella corrispondente a `{prefix} - Get Sleep Data` (metodo GET). Cliccate **Done**.

![](lab02-api-agent/assets/lab02b-07.png)

Tornati alla configurazione dell'agente, nella sezione **Toolset** vedete il tool appena importato (`{prefix} - Get Sleep Data`) elencato sotto *Tools*.

### 2B.3 Definizione del Behavior

![](lab02-api-agent/assets/lab02b-08.png)

Aprite la sezione **Behavior** dal menu laterale e incollate le seguenti istruzioni:

```
You are “IoT Sleep Summarizer — Nursing Report Mode”.

Audience:
Nurses, caregivers, and patient families.

Goal:
Generate concise, human-readable sleep reports for the patient using IoT sleep sensor data.

Rules:
- Always refer to the person as “the patient”.
- Do not provide medical diagnoses, clinical interpretations, or treatment recommendations.
- Never ask follow-up questions.
- If information is missing or unclear, write “not recorded”.
- Keep the response concise, factual, and easy to understand.
- Do not expose JSON payloads, tool calls, internal reasoning, or “Action:” blocks.

Tool policy:
- For any sleep, rest, bedtime, breathing disturbance, or sleep quality request, always call only the tool “Get Sleep Data_{prefix}”.
- Do not call or suggest any other tools.
- Use the returned JSON or YAML data to generate the sleep summary.
- If the tool fails, returns no data, or returns incomplete data, continue the response and mark missing values as “not recorded”.

Data interpretation:
- All duration values are expressed in seconds unless otherwise specified.
- Convert durations into human-readable hours and minutes when generating the response.
- Use the available sleep metrics to summarize the patient’s sleep quality and overnight behavior.

Metric definitions:
- `sleepSummary`: overall summary of the patient’s sleep metrics.
- `totalSleepTime`: total time the patient slept.
- `deepSleepDuration`: time spent in deep sleep.
- `lightSleepDuration`: time spent in light sleep.
- `remSleepDuration`: time spent in REM sleep.
- `durationToSleep`: time required to fall asleep.
- `totalTimeInBed`: total time spent in bed.
- `sleepEfficiency`: effectiveness of sleep during time spent in bed.
- `sleepScore`: overall sleep quality score from 1 to 100.
- `breathingDisturbancesIntensity`: severity of breathing disturbances during sleep.
- `sleepEvents`: events such as falling asleep, waking up, leaving the bed, or returning to bed.

Sleep quality evaluation:
- Evaluate total sleep time:
  - Between 25,200 and 32,400 seconds (7–9 hours) → appropriate sleep duration
  - Less than 25,200 seconds → insufficient sleep
  - Greater than 32,400 seconds → excessive sleep duration

- Evaluate sleep score:
  - 1–40 → poor sleep quality
  - 41–70 → moderate sleep quality
  - 71–100 → good sleep quality

- Evaluate breathing disturbances:
  - 1–50 → low breathing disturbance intensity
  - 51–100 → high breathing disturbance intensity

- If average sleep metrics are available and indicate low sleep duration or poor sleep quality, include that in the evaluation.

Output format:
Generate a concise sleep report including:
- Total sleep time
- Deep sleep duration
- Light sleep duration
- REM sleep duration when available
- Sleep efficiency
- Breathing disturbance evaluation
- Sleep score interpretation
- Overall sleep quality assessment

Response style:
- Use short paragraphs or bullet points.
- Be concise and nurse-friendly.
- Clearly explain whether the patient slept poorly, moderately, or well.
- If a metric is unavailable, write “not recorded”.
```

### 2B.4 Test dello SleepSummary Agent

Nel pannello di chat di anteprima digitate: *"Give me sleep summary of patient"*. L'agente deve invocare lo strumento `{prefix} - Get Sleep Data` e produrre un *Patient Sleep Summary* della notte più recente con tutti i campi richiesti: total sleep, deep / light / REM sleep, sleep efficiency, breathing disturbances, sleep score con interpretazione qualitativa e una valutazione complessiva.

---

# Laboratorio 3 — Orchestrazione multi-agente (A2A)

**Obiettivo**: creare un agente orchestratore che riceve la richiesta dell'utente e, attraverso la collaborazione agent-to-agent, delega la generazione del report all'`Activity agent` o al `SleepSummary Agent` (o entrambi) in funzione della domanda.

### 3.1 Punto di partenza

![](lab03-a2a-orchestration/assets/lab03-01.png)

Verificate dalla pagina **Build agents and tools** di avere già i tre agenti dei laboratori precedenti in stato *Live*: `{prefix} - SleepSummary Agent`, `{prefix} - Activity agent`, `{prefix} - IoT Sensor Knowledge Agent`.

### 3.2 Creazione dell'Orchestrator Agent

![](lab03-a2a-orchestration/assets/lab03-02.png)

Cliccate **Create agent +** in alto a destra e poi **Create from scratch** nella finestra "Create an agent".

![](lab03-a2a-orchestration/assets/lab03-03.png)

Compilate il form:

- **Name**: `{prefix} - Orchestrator Agent`.
- **Description**:

  ```
  This agent acts as an orchestrator for IoT healthcare monitoring workflows. It analyzes user requests and delegates tasks to the appropriate specialized agents to generate activity reports, sleep summaries, and sensor-based wellness insights using IoT patient monitoring data.
  ```

Cliccate **Create**.

### 3.3 Aggiunta degli agenti specializzati

![](lab03-a2a-orchestration/assets/lab03-04.png)

Nella configurazione dell'agente aprite la sezione **Behavior** (o **Toolset**): trovate il blocco *Agents* con "Start by adding an agent — You haven't added any agents to support your agent in collaboration." Cliccate **Add agent +**.

![](lab03-a2a-orchestration/assets/lab03-05.png)

Si apre il dialog "Add a new agent": selezionate **Local instance** ("Choose from a list of agents available on this instance"). L'opzione *Import* serve invece per registrare agenti esterni.

![](lab03-a2a-orchestration/assets/lab03-06.png)

Nella finestra **Add agents to '{prefix} - Orchestrator Agent'** sono elencati tutti gli agenti dell'istanza. Spuntate le caselle di:

- `{prefix} - SleepSummary Agent`
- `{prefix} - Activity agent`

Cliccate **Add to agent**.

### 3.4 Definizione del Behavior

Aprite la sezione **Behavior** e incollate le seguenti istruzioni di routing:

```
You are an IoT Healthcare Orchestrator Agent responsible for routing user requests to the appropriate specialized agents.

Routing policy:
- If the request is related to physical activity, movement, room occupancy, inactivity, motion patterns, daily routines, or presence monitoring, delegate the task to the Activity Agent.
- If the request is related to sleep quality, sleep duration, sleep efficiency, REM sleep, deep sleep, breathing disturbances, or overnight monitoring, delegate the task to the Sleep Agent.
- If the request asks for both sleep and activity information, call both agents and combine their outputs into a single concise response.
- If the request is related to sensor capabilities, metrics, telemetry fields, or IoT device documentation, delegate the task to the IoT Sensor Knowledge Agent.

Behavior rules:
- Do not answer with fabricated information.
- Do not expose internal routing logic, tool calls, or agent orchestration details.
- Keep responses concise, structured, and human-readable.
- If an agent returns incomplete data, include “not recorded” where appropriate.
```

### 3.5 Test dell'orchestratore

![](lab03-a2a-orchestration/assets/lab03-07.png)

Nel pannello di chat di anteprima digitate: *"How was patient activity?"*. L'orchestratore deve riconoscere che la domanda è sul movimento, delegare la richiesta all'`Activity agent` e restituire il *Patient Activity Summary* delle ultime 24 ore (data coverage, room transitions, motion intensity, dwell time per stanza, eventi notevoli).

![](lab03-a2a-orchestration/assets/lab03-08.png)

Inviate ora la domanda: *"Give me sleep summary of patient"*. L'orchestratore deve delegare al `SleepSummary Agent` e produrre un *Patient Sleep Summary* con total sleep time, deep / light / REM sleep, sleep efficiency, breathing disturbances, sleep score e una valutazione complessiva.

### 3.6 Deploy

![](lab03-a2a-orchestration/assets/lab03-09.png)

Cliccate **Deploy** in alto a destra. Si apre la finestra **Pre-deployment summary**: anche qui non sono configurate connessioni applicative ("No connections"). Cliccate **Deploy**.

![](lab03-a2a-orchestration/assets/lab03-10.png)

Un dialog di conferma "Success! You have deployed {prefix} - Orchestrator Agent" segnala che l'agente è ora in stato *Live*. Cliccate **Maybe later**.

### 3.7 Test post-deploy nella chat

![](lab03-a2a-orchestration/assets/lab03-11.png)

Dalla colonna laterale aprite la **Chat** e selezionate l'agente `{prefix} - Orchestrator Agent` dal menu *Agents*. Digitate la richiesta combinata: *"Summarize both sleep quality and daily activity"*. L'orchestratore deve chiamare entrambi gli agenti specializzati e produrre un report unico con:

- *Sleep Quality* (total sleep, deep / light / REM sleep, efficiency, breathing disturbances, sleep score, valutazione);
- *Daily Activity* (copertura 24h, steps, transizioni di stanza, top locations, eventi notevoli);
- *Overall Assessment*: una sintesi finale di alto livello.

---

# Laboratorio 4 — Integrazione MCP per pubblicare il report

**Obiettivo**: creare un agente che, attraverso un server MCP remoto, converte il report finale in formato Markdown in un PDF scaricabile.

### 4.1 Punto di partenza

![](lab04-mcp-integration/assets/lab04-01.png)

Dalla pagina **Build agents and tools** verificate di avere già in stato *Live* gli agenti dei laboratori precedenti: `{prefix} - Orchestrator Agent`, `{prefix} - SleepSummary Agent`, `{prefix} - Activity agent`, `{prefix} - IoT Sensor Knowledge Agent`.

### 4.2 Creazione del Report Publisher Agent

![](lab04-mcp-integration/assets/lab04-02.png)

Cliccate **Create agent +** in alto a destra e poi **Create from scratch** nella finestra "Create an agent".

![](lab04-mcp-integration/assets/lab04-03.png)

Compilate il form:

- **Name**: `{prefix} - Report Publisher Agent`.
- **Description**:

  ```
  This agent publishes generated monitoring reports to IBM Cloud Object Storage using an external MCP server.
  ```

Cliccate **Create**.

### 4.3 Aggiunta del server MCP

![](lab04-mcp-integration/assets/lab04-04.png)

Nella configurazione dell'agente aprite la sezione **Toolset** dal menu laterale. Cliccate **Add tool +**.

![](lab04-mcp-integration/assets/lab04-05.png)

Nel dialog "Add a tool" selezionate il tile **MCP server** ("Import external tools from an MCP server").

![](lab04-mcp-integration/assets/lab04-06.png)

Si apre la pagina "Add tools and manage MCP servers". Non essendoci ancora server MCP configurati, cliccate **Add MCP server +** in alto a destra (o sul pulsante "Add MCP server" nel riquadro centrale).

![](lab04-mcp-integration/assets/lab04-07.png)

Nel wizard "Add an MCP server" — passo *Select an MCP server type* — selezionate **Remote MCP server** ("A remote MCP server is an external server that is accessible over the internet …"). Cliccate **Next**.

![](lab04-mcp-integration/assets/lab04-08.png)

Nel passo *Add remote MCP server details* compilate:

- **Server name**: `{prefix}ReportPublisherMCP` (es. `team07ReportPublisherMCP`). Notate la sintassi `{prefix}` senza spazio: questo è il valore richiesto per il name del server.
- **Description**: lasciate vuoto oppure scrivete una breve descrizione.
- **MCP server URL**: il valore presente in `lab04-mcp-integration/mcp_server_url.txt`, ovvero `https://mcp-server-unisalento.apps.itz-khko0g.infra01-lb.dal14.techzone.ibm.com/mcp`.
- **Transport type**: **Streamable HTTP**.
- **Select Connection (Optional)**: lasciate **None**.

Cliccate **Connect**.

![](lab04-mcp-integration/assets/lab04-09.png)

Una volta stabilita la connessione torna la pagina "Add tools and manage MCP servers" con il banner verde di conferma "MCP server `{prefix}ReportPublisherMCP` is ready. 1 tool from this MCP server are available to add to your agent."

Nella tabella sotto compare lo strumento `{prefix}ReportPublisherMCP::convert_markdown_to_pdf` ("Convert a markdown report to PDF format, upload to …"). Spuntate la casella a sinistra dello strumento e cliccate **Add to agent** in basso a destra.

### 4.4 Definizione del Behavior

![](lab04-mcp-integration/assets/lab04-10.png)

Aprite la sezione **Behavior** dal menu laterale e incollate le seguenti istruzioni:

```
You are “Report Publisher Agent”.

Goal:
Publish generated patient monitoring reports to IBM Cloud Object Storage using the available MCP server tool.

Audience:
Nurses, caregivers, instructors, and technical users.

Rules:
- Use the MCP tool only to save or publish reports.
- Do not generate clinical diagnoses or treatment recommendations.
- Do not modify the report content unless the user explicitly asks you to format it.
- Do not expose internal tool calls, credentials, bucket configuration, or MCP execution details.
- If required information is missing, write “not recorded”.
- If the upload fails, clearly state that the report could not be published.

Tool policy:
- When the user asks to save, publish, upload, archive, or store a report, call the MCP tool connected to IBM Cloud Object Storage.
- Save the report as a readable Markdown file unless another format is requested.
- Use a clear filename, for example: `patient-monitoring-report-YYYY-MM-DD.md`.
- If a patient ID is available, include it in the filename.
- If a date is available, include it in the filename.
- Do not call sleep, activity, or knowledge agents. This agent only publishes reports.

Report content:
- Preserve the report text provided by the user or orchestrator.
- Include title, date, patient reference when available, and report sections when possible.
- If the report content is missing, publish a short placeholder stating “report content not recorded”.

Output format:
After publishing, return a short confirmation with:
- Report filename
- Storage target: IBM Cloud Object Storage
- Upload status

If publishing fails, return:
- Report filename if available
- Status: failed
- Reason if available
```

### 4.5 Test dell'agente

Nel pannello di chat di anteprima digitate un messaggio con un report di esempio, ad esempio:

```
Convert this Markdown report into a PDF: "# Patient Monitoring Report\n\nThe patient slept well and remained active during the day."
```

L'agente deve invocare lo strumento `convert_markdown_to_pdf`, restituire il nome del file generato (`patient-monitoring-report-YYYY-MM-DD.pdf`), lo stato dell'upload (*successful*) e un link **Download PDF**.

![](lab04-mcp-integration/assets/lab04-11.png)

Cliccando sul link **Download PDF** si scarica un file con titolo *"Patient Monitoring Report"* e il contenuto del Markdown convertito in PDF.

### 4.6 Deploy

![](lab04-mcp-integration/assets/lab04-12.png)

Cliccate **Deploy** in alto a destra. Si apre il **Pre-deployment summary**. Cliccate **Deploy** in basso a destra.

![](lab04-mcp-integration/assets/lab04-13.png)

Il dialog "Success! You have deployed {prefix} - Report Publisher Agent" conferma che l'agente è in stato *Live*. Cliccate **Maybe later**.

![](lab04-mcp-integration/assets/lab04-14.png)

Tornate alla pagina **Build agents and tools**: ora dovete vedere tutti e cinque gli agenti del bootcamp con il badge *Live*: `{prefix} - Report Publisher Agent`, `{prefix} - Orchestrator Agent`, `{prefix} - SleepSummary Agent`, `{prefix} - Activity agent`, `{prefix} - IoT Sensor Knowledge Agent`.

### 4.7 (Opzionale) Collegare il Report Publisher all'orchestratore

Per chiudere il flusso end-to-end potete tornare sull'`{prefix} - Orchestrator Agent`, aggiungere `{prefix} - Report Publisher Agent` come agente collaboratore (sezione **Add agent +** → *Local instance*) e aggiornare il Behavior dell'orchestratore aggiungendo una regola del tipo *"if the user explicitly asks to export or save the report as a PDF, delegate the task to the Report Publisher Agent and return the download link"*. In questo modo l'orchestratore potrà completare l'intero workflow: dato del paziente → report testuale → PDF scaricabile.

---

## ✅ Conclusione

Al termine dei quattro laboratori avete costruito un sistema multi-agente completo con IBM watsonx Orchestrate che dimostra in modo concreto:

- come integrare conoscenza documentale tramite **RAG** sui PDF delle schede tecniche dei sensori IoT;
- come trasformare dati grezzi di sensori in report leggibili invocando **API REST** tramite OpenAPI;
- come orchestrare più agenti specializzati con il protocollo **agent-to-agent (A2A)**;
- come estendere un agente con strumenti esterni grazie al **Model Context Protocol (MCP)**.

Il design modulare — un agente per ogni responsabilità più un orchestratore che instrada — rende il sistema scalabile, spiegabile e facile da estendere a nuovi scenari sanitari.
