# Hands-on Bootcamp UniSalento — IBM watsonx Orchestrate

## AI agents for patient monitoring with IoT sensors

🇮🇹 Italian version available [here](./lab00-setup.it.md)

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
| `{prefix}ReportPublisherMCP`           | `team07ReportPublisherMCP`         |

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

## Lab documentation

| Lab | Focus | What you build | Guide |
|---|---|---|---|
| **Lab 01** | RAG | An agent that queries the technical sheets of the sensors | [Open guide](./lab01-rag-agent.md) |
| **Lab 02** | API | Two agents that retrieve activity and sleep data through REST APIs | [Open guide](./lab02-api-agents.md) |
| **Lab 03** | A2A | An orchestrator that delegates requests to specialized agents | [Open guide](./lab03-a2a-orchestration.md) |
| **Lab 04** | MCP | An agent that uses an MCP server to create a PDF report | [Open guide](./lab04-mcp-integration.md) |

---

## ✅ Conclusion

At the end of the four labs you have built a complete multi-agent system on IBM watsonx Orchestrate that demonstrates in a concrete way:

- how to integrate document-based knowledge with **RAG** over the PDF technical sheets of IoT sensors;
- how to turn raw sensor data into readable reports by invoking **REST APIs** through OpenAPI;
- how to orchestrate multiple specialized agents with the **agent-to-agent (A2A)** protocol;
- how to extend an agent with external tools thanks to the **Model Context Protocol (MCP)**.

The modular design — one agent per responsibility plus an orchestrator that routes — makes the system scalable, explainable and easy to extend to new healthcare scenarios.
