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

[← Laboratorio 1 — RAG Agent](./lab01-rag-agent.it.md) · [Indice laboratori](./lab00-setup.it.md) · [Avanti: Laboratorio 3 — A2A Orchestration →](./lab03-a2a-orchestration.it.md)