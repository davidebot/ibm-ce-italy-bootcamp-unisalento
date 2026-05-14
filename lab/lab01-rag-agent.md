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

[← Lab index](./lab00-setup.md) · [Next: Lab 2 — API Agents →](./lab02-api-agent.md)