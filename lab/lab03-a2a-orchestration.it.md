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

[← Laboratorio 2 — API Agents](./lab02-api-agent.it.md) · [Indice laboratori](./lab00-setup.it.md) · [Avanti: Laboratorio 4 — MCP Integration →](./lab04-mcp-integration.it.md)