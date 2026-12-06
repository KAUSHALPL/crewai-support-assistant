# CrewAI Support Assistant

## 1. Project Overview

This project demonstrates a multi-agent customer support workflow built using CrewAI and Google's Gemini API.
The objective is to investigate a customer-reported technical issue, distinguish confirmed findings from assumptions, and generate a clear customer-facing response.

### Agents

1. Customer Support Analyst

- Reviews customer-reported issues.
- Identifies symptoms and available evidence.
- Evaluates possible causes.
- Highlights further investigation required.

2. Customer Communication Specialist

- Reviews the investigation findings.
- Prepares a professional customer response.
- Communicates the current status and recommended next steps.

### Workflow

The crew uses a sequential process:

1. The Customer Support Analyst investigates the supplied customer issue.
2. The Customer Communication Specialist uses the investigation findings to prepare a customer-ready response.

## 2. Technology Stack

| Component                            | Version / Technology |
| ------------------------------------ | -------------------- |
| Python                               | 3.10.2               |
| CrewAI CLI (global)                  | 1.15.50              |
| CrewAI (project virtual environment) | 1.15.50              |
| CrewAI CLI package (project)         | 1.15.50              |
| LLM Provider                         | Google Gemini        |
| Dependency management                | UV                   |
| Configuration                        | JSONC                |


The global CrewAI CLI, project CrewAI package and project CLI package were all verified at version 1.15.50. 
No version mismatch was observed. 

## 3. Prerequisites

- Python 3.10-3.13
- UV package manager
- Google Gemini API key
- Internet connectivity

## 4. Installation and Setup

### Step 1: Install UV

Follow the official UV installation instructions:

[https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/)

### Step 2: Install CrewAI CLI

powershell
uv tool install crewai


If PowerShell does not recognize the 'crewai' command, ensure the UV tool directory is included in PATH. For a typical Windows installation:

powershell
$env:Path = "$env:USERPROFILE\.local\bin;$env:Path"


Restart PowerShell if necessary.

### Step 3: Clone the repository

powershell
git clone <repository-url>
cd support_assistant


### Step 4: Install project dependencies

powershell
uv sync


This creates the project virtual environment and installs the dependencies specified in 'pyproject.toml'.

### Step 5: Configure environment variables

Create a local environment file:

powershell
Copy-Item .env.example .env


Update '.env' with your Gemini API key:

env
MODEL=gemini/gemini-3.8-flash
GEMINI_API_KEY=your_gemini_api_key


Obtain an API key from:

[https://aistudio.google.com/apikey](https://aistudio.google.com/apikey)

Never commit the actual '.env' file or expose API credentials.

## 5. Run the Project

From the project directory, execute:

powershell
crewai run


The crew executes both tasks sequentially and displays the final customer communication.

## 6. Project Structure

text
support_assistant/
│
├── agents/
│   ├── customer_support_analyst.jsonc
│   └── customer_communication_special.jsonc
│
├── knowledge/
├── skills/
├── tools/
│
├── crew.jsonc
├── pyproject.toml
├── uv.lock
├── .env.example
├── .gitignore
└── README.md


## 7. Sample Use Case

Customer issue: An RMA closure notification is not reaching the customer's Order Management System.
Available evidence: The RMA was successfully created and received in the returns platform. An HTTP 504 response was recorded during outbound notification delivery.

Expected agent outputs:

- Investigation summary containing confirmed facts, possible causes and further checks.
- Customer-facing update explaining the investigation status and next steps.

The sample scenario uses fictional data and does not contain actual customer information.

## 8. Troubleshooting and Error Resolution

### Issue: CrewAI command not recognized

Observed behaviour: PowerShell initially could not recognize the 'crewai' command.
Investigation: Verified the CLI installation and checked the executable's availability through the system PATH.

Resolution: Installed CrewAI CLI using UV and added the UV tool installation directory to the current PowerShell PATH.

Result: The 'crewai run' command executed successfully.

### Additional execution troubleshooting

During initial testing, the first agent attempted coworker delegation without producing investigation output. 
Delegation and planning were disabled for this sequential two-agent demonstration and sample customer issue details were added to the crew inputs.

The project subsequently completed both tasks successfully.

## 9. Security Considerations

- API keys are stored in the local '.env' file.
- '.env' is excluded through '.gitignore'.
- '.env.example' contains placeholders only.
- No API credentials or real customer information should be committed to the repository.

## 10. Verification

The project was successfully executed using: crewai run
Both tasks completed successfully:

- Customer Support Analyst - completed.
- Customer Communication Specialist - completed.

The successful test generated an investigation workflow and a customer-ready response.

---

Project: CrewAI Support Assistant
Status: End-to-end execution verified
