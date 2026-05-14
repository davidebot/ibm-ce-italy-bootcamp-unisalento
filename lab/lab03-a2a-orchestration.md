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

[← Lab 2 — API Agents](./lab02-api-agent.md) · [Lab index](./lab00-setup.md) · [Next: Lab 4 — MCP Integration →](./lab04-mcp-integration.md)