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

[← Indice laboratori](./lab00-setup.it.md) · [Avanti: Laboratorio 2 — API Agents →](./lab02-api-agent.it.md)