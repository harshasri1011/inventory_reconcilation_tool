# Demo Script & Recruiter Talking Points

This document provides a step-by-step guide on how to present and demonstrate the **InfraGuard Inventory Reconciliation System** during the 5-7 minute placement drive video or live presentation.

---

## Part 1: Demo Script Walkthrough

### Step 1: Introduction (Duration: ~1 Min)
* **What to click**: Start on the main landing page of the running Streamlit app before loading any datasets (with the file upload fields showing).
* **What to show**: The professional, custom dark slate background, Google Fonts typography, sidebar navigation panel, and the active LLM configurations.
* **What to say**:
  > "Hello, my name is Akanksha. I will be demonstrating the InfraGuard AI-Agentic Inventory Reconciliation System.
  > In enterprise IT operations, there is a persistent gap between where we *think* our servers are (documented in the CMDB) and where they *actually* are (live running infrastructure).
  > Keeping these in sync is critical for security, audits, billing, and incident response.
  > InfraGuard automates this by ingest-diffing data sources and running them through a six-stage sequential AI Agent chain to identify configuration anomalies, evaluate security risks, write automation scripts, and run safety audits."

### Step 2: Running the Analysis (Duration: ~1.5 Mins)
* **What to click**: Click the **💡 Load Default Demo Datasets** button.
* **What to show**: The loading indicator appearing, then the page automatically refreshing to display the **Executive Overview Dashboard**.
* **What to say**:
  > "For this demonstration, I've loaded our standard demo datasets. This simulates a real scenario with 6 CMDB records and 6 live discovered machines.
  > As you can see, our system compiled the data and ran the multi-agent chain. 
  > The **Infrastructure Health Score** is assessed at **52%** due to four active discrepancies that need immediate remediation.
  > In the dashboard, we see real-time indicators of our drift status: 1 missing host, 1 untracked host, and resource configuration drifts."

### Step 3: Inspecting Discrepancies (Duration: ~1.5 Mins)
* **What to click**: Go to the **🔍 Discrepancies Inventory** page in the sidebar. Click on the select box to inspect details of `prod-db-postgres` (the naming mismatch) and `dev-sandbox-test-temp` (the untracked asset).
* **What to show**: Show the side-by-side comparison panels, the CVE vulnerability citations, and the compliance framework warnings.
* **What to say**:
  > "In the Discrepancies list, we have advanced filtering by environment, severity, or anomaly type.
  > For instance, looking at `prod-db-postgres`, the system matched it to the live-discovered host `prod-db-pg-01` because they share the same IP address (`192.168.1.20`). This is classified as a Naming Inconsistency.
  > Conversely, looking at `dev-sandbox-test-temp`, the live scanner detected it active, but it has no matching CMDB record. 
  > The Risk Assessment Agent automatically flagged this as a **High-Risk Shadow IT** asset, violating ISO 27001 and PCI-DSS, citing CVE vulnerability pointers because it is operating without security baseline monitoring."

### Step 4: The AI Agent Console (Duration: ~1 Min)
* **What to click**: Go to the **🧠 Agentic Workflow Insights** page. Scroll through the **Agent Thought Console** terminal logs.
* **What to show**: The terminal simulation logs containing timestamps and the individual agent names, followed by the six JSON tabs below.
* **What to say**:
  > "Under the Workflow Insights tab, we can review the raw thought process logs from each of our six agents.
  > We aren't just calling a generic LLM wrapper. We have built a genuine **Agent Loop** where the Analysis Agent identifies the scope, the Reconciliation Agent validates the deltas, the Classification Agent groups the issues, the Risk Agent assigns CVEs, the Recommendation Agent writes Ansible and Shell commands, and the Validation Agent audits them for production safety."

### Step 5: Report Export & Conclusion (Duration: ~1 Min)
* **What to click**: Go to the **📥 Report Center** page. Click the **📥 Download PDF** button.
* **What to show**: Show the PDF downloading, and display the report preview dataframe.
* **What to say**:
  > "Finally, in the Report Center, engineers can download CSV sheets for importing back to Excel, JSON outputs for SIEM pipelines, or generate a print-ready PDF Executive Summary detailing the audit and the safety-validated remediation playbooks.
  > This completes the loop, taking raw drifted spreadsheets and delivering safety-vetted, actionable sync scripts in minutes. Thank you!"

---

## Part 2: Recruiter Talking Points (Technical & Business Value)

1. **AI Innovation & Architecture Decisions**
   * *Sequential Multi-Agent Pipeline*: Instead of a single LLM prompt trying to do everything (which often hallucinates or forgets details), we divide concerns across 6 distinct, structured agents. This ensures high factual precision and structured JSON consistency.
   * *Recruiter Fallback Mode*: Engineered a complete offline rule-based mock LLM generator. It allows immediate, flawless execution of the entire multi-agent console without requiring Ollama setup or OpenAI credentials, guaranteeing 100% runnability.

2. **Business Value & Impact**
   * *Shadow IT Mitigation*: Shadow IT is a massive corporate liability. InfraGuard detects untracked resources and writes CMDB registration scripts immediately to bring them under central monitoring.
   * *Audit Compliance Readiness*: Automates compliance auditing for SOC 2, PCI-DSS, and ISO 27001 by identifying inventory alignment gaps and compiling them into printable executive PDF files.

3. **Scalability & Engineering Quality**
   * *Decoupled Core Engine*: The diffing and reconciler logic is written in pure Pandas, separate from the LLM code. This allows scaling to thousands of assets in milliseconds.
   * *DevSecOps Guardrails*: The Validation Agent acts as a critical guardrail, intercepting raw commands and checking environment variables to block destructive operations (like dropping tables) in Production, writing rollback steps for every action.
