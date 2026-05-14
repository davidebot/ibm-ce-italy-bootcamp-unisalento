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

[← Laboratorio 3 — A2A Orchestration](./lab03-a2a-orchestration.it.md) · [Indice laboratori](./lab00-setup.it.md) · [Conclusione](./lab00-setup.it.md#-conclusione)