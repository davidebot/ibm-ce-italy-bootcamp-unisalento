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

[← Lab 1 — RAG Agent](./lab01-rag-agent.md) · [Lab index](./lab00-setup.md) · [Next: Lab 3 — A2A Orchestration →](./lab03-a2a-orchestration.md)