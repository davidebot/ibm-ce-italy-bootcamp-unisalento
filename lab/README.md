# Hands-on Bootcamp UniSalento — IBM watsonx Orchestrate

## AI agents for patient monitoring with IoT sensors

🇮🇹 Italian version available [here](./README.it.md)

📖 Browsable Markdown guide available [here](./lab00-setup.md)

### Overview

This bootcamp guides participants through building a multi-agent system on IBM watsonx Orchestrate, applied to patient monitoring with IoT sensors.

The four labs incrementally cover the most important capabilities of the platform:

1. **Lab 1 — RAG Agent**: an agent that answers questions about the technical sheets of IoT sensors (room presence sensor, bed sleep sensor, wearable vital-sign tracker).
2. **Lab 2 — API Agent**: two specialized agents that call REST APIs to retrieve real movement and sleep data for the patient.
3. **Lab 3 — A2A Orchestration**: an orchestrator agent that delegates requests to the specialized agents via agent-to-agent.
4. **Lab 4 — MCP Integration**: an agent that uses an external MCP server to produce the final report as a PDF.

### Topics covered

- Hands-on labs with IBM watsonx Orchestrate
- RAG and API-driven AI agents
- Multi-agent orchestration with a2a
- MCP integration for external tools

---

## ⚠️ Important — The `{prefix}` placeholder

All participants will work **on the same watsonx Orchestrate instance**: to avoid name collisions between objects created by different people, each of you receives — together with the IBM Cloud credentials — a unique **prefix** (for example `team07`, `team12`, …).

Whenever you see the `{prefix}` placeholder in the guide, replace it with your personal prefix. The naming convention is always the same: **`{prefix} - Element Name`**.

Replacement examples (assuming prefix `team07`):

| Placeholder in the guide               | Actual value to use                |
| -------------------------------------- | ---------------------------------- |
| `{prefix} - Activity agent`            | `team07 - Activity agent`          |
| `{prefix} - SleepSummary Agent`        | `team07 - SleepSummary Agent`      |
| `{prefix} - IoT Sensor Knowledge Agent`| `team07 - IoT Sensor Knowledge Agent` |
| `{prefix} - Orchestrator Agent`        | `team07 - Orchestrator Agent`      |
| `{prefix} - Report Publisher Agent`    | `team07 - Report Publisher Agent`  |
| `{prefix} - IoT Healthcare Sensor KB`  | `team07 - IoT Healthcare Sensor KB`|
| `{prefix} - Get Sleep Data`            | `team07 - Get Sleep Data`          |
| `{prefix} - Get Movement Data`         | `team07 - Get Movement Data`       |
| `{prefix}ReportPublisherMCP`          | `team07ReportPublisherMCP`         |

The prefix must also be applied inside the OpenAPI file `bootcamp_openapi.json` (both the `summary` and the `operationId` fields) **before importing it** into watsonx Orchestrate.

### Prerequisites

- access to an IBM Cloud account with an IBM watsonx Orchestrate instance;
- the files included in this repository:
  - `lab01-rag-agent/*.pdf` — sensor technical sheets;
  - `lab02-api-agent/bootcamp_openapi.json` — OpenAPI specification of the lab APIs;
  - `lab04-mcp-integration/mcp_server_url.txt` — URL of the remote MCP server;
- the personal prefix (`{prefix}`) handed out by the instructor.

---

## Common initial setup

### 1. Resource List

![](lab00-setup/assets/lab00-01.png)

Sign in to [cloud.ibm.com](https://cloud.ibm.com) using the IBM Cloud credentials provided by the instructor. You will land on the IBM Cloud **Dashboard** with tiles for the main resources and a hamburger menu in the top-left corner.

![](lab00-setup/assets/lab00-02.png)

Open the hamburger menu in the top-left corner and click on **Resource list** to access the list of resources available in the account.

![](lab00-setup/assets/lab00-03.png)

In the Resource list expand the **AI / Machine Learning** group and find the row with `Product = watsonx Orchestrate` (e.g., `wxo-697000lm2i`). Click on the resource name to open it.

![](lab00-setup/assets/lab00-04.png)

On the instance management page click the **Launch watsonx Orchestrate** button to open the watsonx Orchestrate console in a new tab.

![](lab00-setup/assets/lab00-05.png)

The watsonx Orchestrate home page opens with the message "Hello, welcome to watsonx Orchestrate" and the default `AskOrchestrate` agent already selected. From here you will create your own agents.

---

# Lab 1 — RAG Agent on the sensor technical sheets

**Goal**: create an agent that answers technical questions about the IoT sensors used for patient monitoring (room presence sensor, bed sleep sensor, wearable vital-sign tracker) by querying a knowledge base built from the PDF technical sheets.

### 1.1 Create the agent from scratch

![](lab01-rag-agent/assets/lab01-06.png)

From the left column click **Create new agent**. The "Create an agent" window opens with the *Build with AI* mode preselected. At the bottom click instead **Create from scratch** to build the agent manually.

![](lab01-rag-agent/assets/lab01-07.png)

Fill in the "Create an agent" form:

- **Name**: `{prefix} - IoT Sensor Knowledge Agent` (e.g., `team07 - IoT Sensor Knowledge Agent`).
- **Description**:

  ```
  This agent retrieves and explains technical information about IoT healthcare sensors used for elderly patient monitoring. It answers questions about sensor capabilities, metrics, telemetry fields, sleep analysis, activity monitoring, breathing disturbances, motion detection, and wearable vital signs. The agent uses uploaded PDF technical sheets and documentation to provide accurate, concise, and human-readable explanations about how the sensors work and what data they generate.
  ```

Click **Create** at the bottom right.

### 1.2 Add the knowledge base

![](lab01-rag-agent/assets/lab01-08.png)

The agent configuration page opens with the side menu **Profile / Knowledge / Toolset / Behavior / Channels**. In the **Knowledge** section ("Provide the specific knowledge your agent needs to accomplish its goal") click **Add source +** on the "Start by adding knowledge" tile.

![](lab01-rag-agent/assets/lab01-09.png)

The "Add knowledge" dialog opens with two options: *Existing knowledge* (to reuse an existing knowledge base) and *New knowledge* (to create a new one). Select **New knowledge**.

![](lab01-rag-agent/assets/lab01-10.png)

In the "Choose knowledge source" wizard — *Select source* step — scroll down to the bottom of the list and select **Upload files** ("Create a knowledge base to give your agent access to a small amount of text based content (max 30MB)"). Click **Next**.

![](lab01-rag-agent/assets/lab01-11.png)

In the *Add knowledge* step drag and drop (or upload by clicking the "Drag and drop files here or click to upload" area) the three PDFs found in `lab01-rag-agent/`:

- `HomeMotion Presence Sensor.pdf`
- `SleepSense Bed Sensor.pdf`
- `VitalBand Wearable Sensor.pdf`

Verify that all three files appear in the list, then click **Next**.

![](lab01-rag-agent/assets/lab01-12.png)

In the *Knowledge details* step give the knowledge base a name and a description, because the agent uses the description to decide when to query it:

- **Name**: `{prefix} - IoT Healthcare Sensor KB`
- **Description**:

  ```
  This knowledge base contains technical documentation and datasheets for IoT healthcare sensors used in elderly patient monitoring scenarios. It includes information about sleep monitoring devices, activity and presence sensors, wearable vital-sign trackers, telemetry metrics, sensor capabilities, motion detection, breathing analysis, sleep quality indicators, room occupancy monitoring, and health-related data structures. Use this knowledge to answer questions about how the sensors work, what metrics they generate, and how IoT data is interpreted in healthcare monitoring systems.
  ```

Click **Save**. Indexing the PDFs takes a few seconds.

### 1.3 Define the Behavior

![](lab01-rag-agent/assets/lab01-13.png)

In the side menu click **Behavior**. In the *Instructions* text area paste the following instructions, which tell the agent to rely exclusively on the knowledge base you just created:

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

### 1.4 Welcome message, quick start prompts and agent style

![](lab01-rag-agent/assets/lab01-14.png)

Go back to the **Profile** section (at the top of the side menu). Fill in:

- **Welcome message**: `Hello, welcome to watsonx Orchestrate`.
- **Quick start prompts** (click **Add prompt +** to add three of them):
  - `Which sensor is used for movement monitoring?`
  - `What is breathingDisturbancesIntensity?`
  - `How is sleep quality evaluated?`.

Save the changes if the UI prompts you to.

### 1.5 Test the RAG agent

![](lab01-rag-agent/assets/lab01-15.png)

In the preview chat on the right click one of the quick start prompts, for example *"Which sensor is used for movement monitoring?"*. The agent should identify the `HomeMotion Presence Sensor` as the device for movement and activity detection and return a table with the relevant fields (`activeTime`, `motionIntensity`, `roomTransitions`, …) taken from the technical sheet.

![](lab01-rag-agent/assets/lab01-16.png)

Now type a second question in the chat box, for example *"What does sleepScore = 78 indicate?"*. The agent should pull the score interpretation table from the `SleepSense Bed Sensor` technical sheet (1–40 Poor, 41–70 Moderate, 71–100 Good) and conclude that 78 corresponds to *Good* sleep quality.

### 1.6 Deploy the agent

![](lab01-rag-agent/assets/lab01-17.png)

At the top right click **Deploy**. The **Pre-deployment summary** window opens, showing any application connections used by the agent. For this lab there are no connections ("No connections"). Click **Deploy**.

![](lab01-rag-agent/assets/lab01-18.png)

A "Success! You have deployed {prefix} - IoT Sensor Knowledge Agent" confirmation dialog states that the agent is now *Live*. Click **Maybe later** to close the dialog without enabling monitoring.

![](lab01-rag-agent/assets/lab01-19.png)

Going back to the **Build agents and tools** page (reachable through the "Manage agents" breadcrumb) you now see your new `{prefix} - IoT Sensor Knowledge Agent` with the green **Live** badge.

---

# Lab 2 — API Agents for activity and sleep data

**Goal**: create two specialized agents that, through REST APIs exposed via OpenAPI, retrieve real movement and sleep data for the patient and turn them into readable reports.

### Prepare the OpenAPI file

Before importing the file in the next sections you must customize it with your prefix. Open `lab02-api-agent/bootcamp_openapi.json` in an editor (for example VS Code) and replace **every** occurrence of the placeholder `{prefix}` with your prefix. The file contains the placeholder both in the `summary` fields and in the `operationId` fields.

![](lab02-api-agent/assets/lab02a-05.png)

The editor displays `bootcamp_openapi.json`: you have to find every `{prefix}` (8 occurrences in total, shown in the search bar at the top right) and replace it with your identifier. For example, with the prefix `team07` the first operation becomes:

```json
"summary": "team07 - Health",
"operationId": "team07_health_health_get",
```

Save the file. The same file will be used for both agents in this lab.

---

## 2A — Activity Agent

### 2A.1 Create the agent

![](lab02-api-agent/assets/lab02a-01.png)

Go back to the **Build agents and tools** page, click **Create agent +** and then **Create from scratch** in the "Create an agent" window.

![](lab02-api-agent/assets/lab02a-02.png)

Fill in the "Create an agent" form:

- **Name**: `{prefix} - Activity agent` (e.g., `team07 - Activity agent`).
- **Description**:

  ```
  This agent processes IoT sensor data from a patient’s home or nursing facility and generates concise, nurse-friendly daily activity summaries. It analyzes JSON data containing presence, motion, duration, room occupancy, and object interaction events, then aggregates the information across the last 24 hours to identify activity patterns and unusual behaviors.
  ```

Click **Create**.

### 2A.2 Add the API tool via OpenAPI

![](lab02-api-agent/assets/lab02a-03.png)

In the agent configuration page open the **Toolset** section from the side menu. On the "Start by adding a tool" tile click **Add tool +** next to *Tools*.

![](lab02-api-agent/assets/lab02a-04.png)

In the "Add a tool" dialog click the **OpenAPI** tile ("Import external tools from an OpenAPI file") in the *Add from* section.

![](lab02-api-agent/assets/lab02a-06.png)

In the "Import tool" wizard — *Choose source* step — upload the `bootcamp_openapi.json` file you previously edited (drag and drop or click "Drag and drop an OpenAPI file here or click to upload"). Wait for the green **Validation successful** message and click **Next**.

![](lab02-api-agent/assets/lab02a-07.png)

In the *Select operations* step the list of the 4 operations defined in the OpenAPI file appears:

- `{prefix} - Health`
- `{prefix} - Reload Data`
- `{prefix} - Get Sleep Data`
- `{prefix} - Get Movement Data`

For the Activity Agent select **only** the checkbox next to `{prefix} - Get Movement Data` (GET method). Click **Done**.

![](lab02-api-agent/assets/lab02a-08.png)

Back in the agent configuration, the **Toolset** section shows the imported tool (`{prefix} - Get Movement Data`) listed under *Tools*, together with its `operationId` (`get_movement_data_get_movement_data_get_{prefix}`).

### 2A.3 Define the Behavior

![](lab02-api-agent/assets/lab02a-09.png)

Open the **Behavior** section from the side menu and paste the following instructions:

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

### 2A.4 Test the Activity Agent

In the preview chat on the right type: *"How was patient activity?"*. The agent should automatically invoke the `{prefix} - Get Movement Data` tool, analyze the events of the last 24h and return the three expected paragraphs (coverage, top-3 locations, activity pattern).

---

## 2B — SleepSummary Agent

### 2B.1 Create the agent

![](lab02-api-agent/assets/lab02b-01.png)

Go back to the **Build agents and tools** page: you now see two agents, `{prefix} - Activity agent` and `{prefix} - IoT Sensor Knowledge Agent`. Click **Create agent +** at the top right.

![](lab02-api-agent/assets/lab02b-02.png)

In the "Create an agent" window pick **Create from scratch** again.

![](lab02-api-agent/assets/lab02b-03.png)

Fill in the form:

- **Name**: `{prefix} - SleepSummary Agent`.
- **Description**:

  ```
  This agent analyzes IoT sleep sensor data in JSON or YAML format and generates clear, concise, and human-readable sleep reports for elderly patient monitoring. It interprets sleep metrics such as total sleep time, deep and light sleep duration, REM sleep, sleep efficiency, breathing disturbances, and sleep quality scores to provide nurse-friendly summaries and wellness insights.
  ```

Click **Create**.

### 2B.2 Add the API tool

![](lab02-api-agent/assets/lab02b-04.png)

Open the **Toolset** section from the side menu and click **Add tool +**. In the dialog pick the **OpenAPI** tile again.

![](lab02-api-agent/assets/lab02b-05.png)

Upload the `bootcamp_openapi.json` file again (with your prefix already applied) and wait for the *Validation successful* message. Click **Next**.

![](lab02-api-agent/assets/lab02b-06.png)

This time, in the *Select operations* step, tick **only** the checkbox next to `{prefix} - Get Sleep Data` (GET method). Click **Done**.

![](lab02-api-agent/assets/lab02b-07.png)

Back in the agent configuration, the **Toolset** section shows the imported tool (`{prefix} - Get Sleep Data`) listed under *Tools*.

### 2B.3 Define the Behavior

![](lab02-api-agent/assets/lab02b-08.png)

Open the **Behavior** section from the side menu and paste the following instructions:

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

### 2B.4 Test the SleepSummary Agent

In the preview chat type: *"Give me sleep summary of patient"*. The agent should invoke the `{prefix} - Get Sleep Data` tool and produce a *Patient Sleep Summary* for the most recent night with all the required fields: total sleep, deep / light / REM sleep, sleep efficiency, breathing disturbances, sleep score with qualitative interpretation, and an overall assessment.

---

# Lab 3 — Multi-agent orchestration (A2A)

**Goal**: build an orchestrator agent that receives the user request and, through agent-to-agent collaboration, delegates the generation of the report to the `Activity agent` or the `SleepSummary Agent` (or both) depending on the question.

### 3.1 Starting point

![](lab03-a2a-orchestration/assets/lab03-01.png)

From the **Build agents and tools** page verify that you already have the three agents from the previous labs in the *Live* state: `{prefix} - SleepSummary Agent`, `{prefix} - Activity agent`, `{prefix} - IoT Sensor Knowledge Agent`.

### 3.2 Create the Orchestrator Agent

![](lab03-a2a-orchestration/assets/lab03-02.png)

Click **Create agent +** at the top right and then **Create from scratch** in the "Create an agent" window.

![](lab03-a2a-orchestration/assets/lab03-03.png)

Fill in the form:

- **Name**: `{prefix} - Orchestrator Agent`.
- **Description**:

  ```
  This agent acts as an orchestrator for IoT healthcare monitoring workflows. It analyzes user requests and delegates tasks to the appropriate specialized agents to generate activity reports, sleep summaries, and sensor-based wellness insights using IoT patient monitoring data.
  ```

Click **Create**.

### 3.3 Add the specialized agents

![](lab03-a2a-orchestration/assets/lab03-04.png)

In the agent configuration open the **Behavior** (or **Toolset**) section: you find the *Agents* block with "Start by adding an agent — You haven't added any agents to support your agent in collaboration." Click **Add agent +**.

![](lab03-a2a-orchestration/assets/lab03-05.png)

The "Add a new agent" dialog opens: select **Local instance** ("Choose from a list of agents available on this instance"). The *Import* option is instead for registering external agents.

![](lab03-a2a-orchestration/assets/lab03-06.png)

In the **Add agents to '{prefix} - Orchestrator Agent'** window all the agents on the instance are listed. Tick the boxes of:

- `{prefix} - SleepSummary Agent`
- `{prefix} - Activity agent`

Click **Add to agent**.

### 3.4 Define the Behavior

Open the **Behavior** section and paste the following routing instructions:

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

### 3.5 Test the orchestrator

![](lab03-a2a-orchestration/assets/lab03-07.png)

In the preview chat type: *"How was patient activity?"*. The orchestrator should recognize that the question is about movement, delegate the request to the `Activity agent` and return the *Patient Activity Summary* of the last 24 hours (data coverage, room transitions, motion intensity, dwell time per room, notable events).

![](lab03-a2a-orchestration/assets/lab03-08.png)

Now send: *"Give me sleep summary of patient"*. The orchestrator should delegate to the `SleepSummary Agent` and produce a *Patient Sleep Summary* with total sleep time, deep / light / REM sleep, sleep efficiency, breathing disturbances, sleep score and an overall assessment.

### 3.6 Deploy

![](lab03-a2a-orchestration/assets/lab03-09.png)

Click **Deploy** at the top right. The **Pre-deployment summary** window opens: there are no application connections here either ("No connections"). Click **Deploy**.

![](lab03-a2a-orchestration/assets/lab03-10.png)

A "Success! You have deployed {prefix} - Orchestrator Agent" confirmation states that the agent is now *Live*. Click **Maybe later**.

### 3.7 Post-deploy test in Chat

![](lab03-a2a-orchestration/assets/lab03-11.png)

From the side bar open **Chat** and select the `{prefix} - Orchestrator Agent` from the *Agents* menu. Type the combined request: *"Summarize both sleep quality and daily activity"*. The orchestrator should call both specialized agents and produce a single report with:

- *Sleep Quality* (total sleep, deep / light / REM sleep, efficiency, breathing disturbances, sleep score, assessment);
- *Daily Activity* (24h coverage, steps, room transitions, top locations, notable events);
- *Overall Assessment*: a high-level final synthesis.

---

# Lab 4 — MCP integration to publish the report

**Goal**: create an agent that, through a remote MCP server, converts the final report from Markdown format into a downloadable PDF.

### 4.1 Starting point

![](lab04-mcp-integration/assets/lab04-01.png)

From the **Build agents and tools** page verify that the agents from the previous labs are already in the *Live* state: `{prefix} - Orchestrator Agent`, `{prefix} - SleepSummary Agent`, `{prefix} - Activity agent`, `{prefix} - IoT Sensor Knowledge Agent`.

### 4.2 Create the Report Publisher Agent

![](lab04-mcp-integration/assets/lab04-02.png)

Click **Create agent +** at the top right and then **Create from scratch** in the "Create an agent" window.

![](lab04-mcp-integration/assets/lab04-03.png)

Fill in the form:

- **Name**: `{prefix} - Report Publisher Agent`.
- **Description**:

  ```
  This agent publishes generated monitoring reports to IBM Cloud Object Storage using an external MCP server.
  ```

Click **Create**.

### 4.3 Add the MCP server

![](lab04-mcp-integration/assets/lab04-04.png)

In the agent configuration page open the **Toolset** section from the side menu. Click **Add tool +**.

![](lab04-mcp-integration/assets/lab04-05.png)

In the "Add a tool" dialog select the **MCP server** tile ("Import external tools from an MCP server").

![](lab04-mcp-integration/assets/lab04-06.png)

The "Add tools and manage MCP servers" page opens. Since no MCP server is configured yet, click **Add MCP server +** at the top right (or on the "Add MCP server" button inside the central tile).

![](lab04-mcp-integration/assets/lab04-07.png)

In the "Add an MCP server" wizard — *Select an MCP server type* step — choose **Remote MCP server** ("A remote MCP server is an external server that is accessible over the internet …"). Click **Next**.

![](lab04-mcp-integration/assets/lab04-08.png)

In the *Add remote MCP server details* step fill in:

- **Server name**: `{prefix}ReportPublisherMCP` (e.g., `team07ReportPublisherMCP`). Note the `{prefix}` form with no spaces: that is the value required for the server name.
- **Description**: leave empty or write a short description.
- **MCP server URL**: the value contained in `lab04-mcp-integration/mcp_server_url.txt`, namely `https://mcp-server-unisalento.apps.itz-khko0g.infra01-lb.dal14.techzone.ibm.com/mcp`.
- **Transport type**: **Streamable HTTP**.
- **Select Connection (Optional)**: leave it on **None**.

Click **Connect**.

![](lab04-mcp-integration/assets/lab04-09.png)

Once the connection is established the "Add tools and manage MCP servers" page comes back with the green confirmation banner "MCP server `{prefix}ReportPublisherMCP` is ready. 1 tool from this MCP server are available to add to your agent."

In the table below the tool `{prefix}ReportPublisherMCP::convert_markdown_to_pdf` ("Convert a markdown report to PDF format, upload to …") appears. Tick the checkbox to the left of the tool and click **Add to agent** at the bottom right.

### 4.4 Define the Behavior

![](lab04-mcp-integration/assets/lab04-10.png)

Open the **Behavior** section from the side menu and paste the following instructions:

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

### 4.5 Test the agent

In the preview chat type a message containing a sample report, for example:

```
Convert this Markdown report into a PDF: "# Patient Monitoring Report\n\nThe patient slept well and remained active during the day."
```

The agent must invoke the `convert_markdown_to_pdf` tool, return the generated filename (`patient-monitoring-report-YYYY-MM-DD.pdf`), the upload status (*successful*) and a **Download PDF** link.

![](lab04-mcp-integration/assets/lab04-11.png)

Clicking the **Download PDF** link downloads a file with the title *"Patient Monitoring Report"* and the Markdown content rendered as PDF.

### 4.6 Deploy

![](lab04-mcp-integration/assets/lab04-12.png)

Click **Deploy** at the top right. The **Pre-deployment summary** opens. Click **Deploy** at the bottom right.

![](lab04-mcp-integration/assets/lab04-13.png)

The "Success! You have deployed {prefix} - Report Publisher Agent" dialog confirms that the agent is *Live*. Click **Maybe later**.

![](lab04-mcp-integration/assets/lab04-14.png)

Go back to the **Build agents and tools** page: you should now see all five agents from the bootcamp with the *Live* badge: `{prefix} - Report Publisher Agent`, `{prefix} - Orchestrator Agent`, `{prefix} - SleepSummary Agent`, `{prefix} - Activity agent`, `{prefix} - IoT Sensor Knowledge Agent`.

### 4.7 (Optional) Wire the Report Publisher into the orchestrator

To close the end-to-end flow you can go back to the `{prefix} - Orchestrator Agent`, add `{prefix} - Report Publisher Agent` as a collaborating agent (section **Add agent +** → *Local instance*) and update the orchestrator Behavior with a rule such as *"if the user explicitly asks to export or save the report as a PDF, delegate the task to the Report Publisher Agent and return the download link"*. The orchestrator will then be able to complete the entire workflow: patient data → textual report → downloadable PDF.

---

## ✅ Conclusion

At the end of the four labs you have built a complete multi-agent system on IBM watsonx Orchestrate that demonstrates in a concrete way:

- how to integrate document-based knowledge with **RAG** over the PDF technical sheets of IoT sensors;
- how to turn raw sensor data into readable reports by invoking **REST APIs** through OpenAPI;
- how to orchestrate multiple specialized agents with the **agent-to-agent (A2A)** protocol;
- how to extend an agent with external tools thanks to the **Model Context Protocol (MCP)**.

The modular design — one agent per responsibility plus an orchestrator that routes — makes the system scalable, explainable and easy to extend to new healthcare scenarios.
