---
title: Drug-Drug Interaction Safety Screener
emoji: 💊
colorFrom: red
colorTo: pink
sdk: gradio
sdk_version: 5.9.1
app_file: app.py
pinned: false
license: mit
short_description: AI drug interaction checker and safety screener
python_version: "3.10"
---

# Drug Interaction Safety Screener

Screens new prescriptions for drug interactions with OpenFDA and RxNorm and alerts clinicians on high risk.

**Status:** Working prototype | **Stack:** Python, Gradio, n8n | **Run:** `python app.py`

[What It Does](#what-it-does) · [Workflow Architecture](#workflow-architecture) · [Decision Logic](#decision-logic) · [Project Structure](#project-structure)

## What It Does

* **Prescription intake**: Receives patient data, the new drug, current medications, and allergies by webhook
* **Source checks**: Queries OpenFDA for contraindications and black box warnings and RxNorm for interaction pairs
* **Severity rating**: Classifies interactions as critical, high, moderate, or low
* **Clinician routing**: Holds high risk prescriptions with physician and pharmacist alerts and clears low risk ones
* **Alternatives**: Suggests safer substitute medications when the model finds a suitable option

## Workflow Architecture

The n8n workflow receives a prescription, queries both drug data sources, and routes by interaction severity. The Gradio app in this repo is the demo interface for the same screening flow.

```mermaid
flowchart TD
    A[Webhook Trigger] --> B[Extract Prescription Data]
    B --> C[Query OpenFDA]
    C --> D[Query RxNorm]
    D --> E[Analyze Severity]
    E --> F{High Risk}
    F -->|YES| G[Model Safety Reasoning]
    G --> H[Alert Physician and Pharmacist]
    F -->|NO| I[Send Clearance Note]
```

## Decision Logic

| Risk level | Criteria | Action |
| --- | --- | --- |
| Critical | Black box warning or known fatal interaction | Hold and alert the physician |
| High | Severe interaction requiring management | Hold and alert physician and pharmacist |
| Moderate | Clinically significant interaction | Approve with monitoring |
| Low | Minor or theoretical risk | Approve and send clearance note |

## Setup

* **Install**: Run `pip install -r requirements.txt`
* **Secret**: Add `OPENAI_API_KEY` in the Hugging Face Space settings for the live tab
* **Workflow**: Open the linked n8n workflow from the original Space page and set alert email addresses in the Gmail nodes
* **Run locally**: Run `python app.py`

## Project Structure

```text
drug-interaction-agent/
  app.py
  requirements.txt
  README.md
```

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
