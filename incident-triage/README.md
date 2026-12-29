# Automated IT Service Desk Incident & Triage Agent

An AI-powered IT service desk solution that analyzes incident logs, classifies issues, recommends remediation actions, and routes incidents for automated handling or human review.

## Project Overview

Traditional IT service desks often rely on manual incident analysis, classification, prioritization, and assignment. This can increase resolution time and create operational overhead.

The **Automated IT Service Desk Incident & Triage Agent** uses Generative AI to streamline the incident triage process. It analyzes incident logs, generates structured triage recommendations, and organizes incidents into appropriate processing queues.

The project includes an interactive Streamlit dashboard for live incident analysis and batch processing.

## Key Features

- **AI-Powered Incident Analysis:** Uses Google's Gemini model through an OpenAI-compatible API interface to analyze incident logs.
- **Automated Classification:** Identifies incident categories, severity, and recommended actions.
- **Live Incident Triage:** Allows users to submit individual incidents through an interactive dashboard.
- **Bulk Incident Processing:** Supports uploading CSV files containing multiple incidents.
- **Automated Remediation:** Routes eligible incidents into the auto-remediation queue.
- **Human Escalation:** Identifies incidents requiring manual intervention.
- **Persistent Incident Queues:** Stores processed incident outcomes in JSON files.
- **Dashboard Monitoring:** Provides visibility into incident counts, escalations, and remediation activity.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Streamlit | Interactive dashboard |
| Google Gemini | AI-powered incident analysis |
| OpenAI Python SDK | API integration |
| Pydantic | Structured AI response validation |
| Pandas | CSV processing |
| Google Colab | Development and experimentation |
| GitHub | Source code management and portfolio |

## System Architecture

![Pasted image](https://markdownviewer.pages.dev/api/image/YvwriYjQEva9E-39azdTaCRK)


## Project Structure

```text
Automated-IT-Service-Desk-Incident-Triage-Agent/
│
├── app.py
├── IT_Incident_Triage_Project.ipynb
├── tickets.csv
├── requirements.txt
├── README.md
├── .gitignore
│
├── backups/
│
├── auto_remediation.json
├── escalation_queue.json
├── failed_tickets.json
├── manual_review.json
└── manual_review_required.json
```

*Note: The JSON files and backup directory are generated or maintained by the application. Include them in the repository only if they contain sanitized sample data that is useful for demonstration.*

## Installation and Local Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_REPOSITORY_NAME>
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure the Gemini API Key

Set your Gemini API key as an environment variable.

Linux / macOS:

```bash
export GEMINI_API_KEY="your_api_key"
```

Windows PowerShell:

```powershell
$env:GEMINI_API_KEY="your_api_key"
```

Never hardcode API keys or upload them to GitHub.

### 4. Run the Streamlit Application

```bash
streamlit run app.py
```

## Repository Structure

## Project Files Description

| File | Description |
|---|---|
| `app.py` | Main Streamlit application for AI-powered incident analysis, classification, dashboard visualization, and routing. |
| `IT_Incident_Triage_Agent.ipynb` | Google Colab notebook used for application development, testing, and code generation. |
| `tickets.csv` | Sample incident dataset used as input for bulk processing. |
| `escalation_queue.json` | Stores incidents requiring human escalation. |
| `auto_remediation.json` | Stores incidents eligible for automated remediation. |
| `requirements.txt` | Contains the Python dependencies required to run the project. |
| `failed_tickets.json` | Stores incidents that could not be processed successfully. |
| `manual_review.json` | Stores incidents flagged for manual review. |
| `manual_review_required.json` | Stores incidents explicitly requiring human review before further action. |


Open the local URL displayed in the terminal to access the dashboard.


## Dashboard Screenshots

Add screenshots of the application in this section.

### 1. Main Dashboard

![Pasted image](https://markdownviewer.pages.dev/api/image/oEonmuJ7bYJxrLtl5kkWBPyD)

### 2. Live Incident Triage

![Pasted image](https://markdownviewer.pages.dev/api/image/x3wHmW5Bmvq0Atmjqv2n4mm0)

### 3. Batch Incident Processing

![Pasted image](https://markdownviewer.pages.dev/api/image/fNJp0IDC3Pw7kj9DOTCbO-aR)

![Pasted image](https://markdownviewer.pages.dev/api/image/Q9bJEh_RoCRfsnZFbpxFFXSs)


## Sample Input

The application accepts incident data in CSV format.

Example:

| ticket_id | source | log |
|---|---|---|
| INC001 | Server | CPU utilization exceeded threshold |
| INC002 | Network | Connectivity failure detected |
| INC003 | Application | Application service unavailable |

Use sanitized sample data only. Do not upload confidential company logs or personally identifiable information.


