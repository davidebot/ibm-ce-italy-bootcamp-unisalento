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

[← Lab 3 — A2A Orchestration](./lab03-a2a-orchestration.md) · [Lab index](./lab00-setup.md) · [Conclusion](./lab00-setup.md#-conclusion)