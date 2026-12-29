# Azure AI Electricity Complaint Classifier

An AI-powered electricity complaint classification system developed using Microsoft Foundry and GPT-4.1-mini.

## Project Overview

The application automatically analyzes electricity-related customer complaints and generates structured JSON responses containing complaint categories, priorities, responsible departments and recommended actions.

## Technologies Used

- Microsoft Azure
- Microsoft Foundry
- GPT-4.1-mini
- Python
- Azure CLI
- Microsoft Entra ID
- Azure RBAC
- Pydantic

## Features

- AI-powered complaint classification
- Complaint priority detection
- Department recommendations
- Structured JSON output
- Input and response validation
- Azure identity-based authentication

## How to Run

1. Create and activate a Python virtual environment.
2. Install the dependencies using `pip install -r requirements.txt`.
3. Authenticate using `az login`.
4. Configure the `FOUNDRY_PROJECT_ENDPOINT` and `FOUNDRY_MODEL` environment variables.
5. Run `python app.py`.

## Project Status

Version 1.0 — Basic complaint classification implemented.

Future improvements include multilingual complaint analysis, deterministic department routing, sentiment analysis, batch evaluation and automated testing.

## Developer

Khwaja Zubair Rahim

Developed as part of the PSEB AI Engineering training program.