# Hands-on Bootcamp UniSalento — IBM watsonx Orchestrate

## Agenti AI per il monitoraggio di pazienti anziani con sensori IoT

🇬🇧 English version available [here](./lab00-setup.md)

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
| `{prefix}ReportPublisherMCP`        | `team07ReportPublisherMCP`         |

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

## Documentazione laboratori

| Lab | Focus | Cosa si costruisce | Guida |
|---|---|---|---|
| **Lab 01** | RAG | Agente per interrogare le schede tecniche dei sensori | [Apri guida](./lab01-rag-agent.it.md) |
| **Lab 02** | API | Due agenti che recuperano dati di attività e sonno tramite REST API | [Apri guida](./lab02-api-agents.md) |
| **Lab 03** | A2A | Orchestratore che delega le richieste agli agenti specializzati | [Apri guida](./lab03-a2a-orchestration.it.md) |
| **Lab 04** | MCP | Agente che usa un server MCP per creare un report PDF | [Apri guida](./lab04-mcp-integration.it.md) |

---

## ✅ Conclusione

Al termine dei quattro laboratori avete costruito un sistema multi-agente completo con IBM watsonx Orchestrate che dimostra in modo concreto:

- come integrare conoscenza documentale tramite **RAG** sui PDF delle schede tecniche dei sensori IoT;
- come trasformare dati grezzi di sensori in report leggibili invocando **API REST** tramite OpenAPI;
- come orchestrare più agenti specializzati con il protocollo **agent-to-agent (A2A)**;
- come estendere un agente con strumenti esterni grazie al **Model Context Protocol (MCP)**.

Il design modulare — un agente per ogni responsabilità più un orchestratore che instrada — rende il sistema scalabile, spiegabile e facile da estendere a nuovi scenari sanitari.
