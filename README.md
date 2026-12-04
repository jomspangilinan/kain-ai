# Kali

A nutrition tracker built around Filipino food, from sinigang to sorbetes. Snap a photo of your meal and Kali works out what it is, logs it against your goal, and answers questions about it in a chat.

[![Devpost](https://img.shields.io/badge/Devpost-Kali-003E54?logo=devpost&logoColor=white)](https://devpost.com/software/cali-lkg6mf)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-GPT--4o-0078D4)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-API-0062AD)
![Cosmos DB](https://img.shields.io/badge/Cosmos_DB-food_logs-2E6FBE)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black)

<p align="center"><img src="docs/cover.jpg" width="820" alt="Kali screens: daily summary, meal photo chat, food log and weight chart"></p>

Built for the [Azure AI Developer Hackathon](https://azureaidev.devpost.com/), 2025.

## What it does

- **Meal photos:** upload a photo and GPT-4o vision on Azure OpenAI identifies the dish and estimates calories and macros.
- **Chat:** ask follow-up questions about a meal or your day.
- **Food log and goals:** set a goal weight, log meals, and see calories, macros and weight trends.
- **Streaks:** a daily calendar that rewards logging.

## How it's built

| Part | Service |
| --- | --- |
| Front end | React, TypeScript and Vite, hosted on Azure Static Web Apps |
| API | Azure Functions (Node.js): save, list and delete food logs, chat history |
| Data | Azure Cosmos DB |
| Meal photos | Azure Blob Storage |
| AI | Azure OpenAI, GPT-4o with image input |

## Run it locally

```bash
npm install
npm run dev
```

The API lives in `api/` and runs with Azure Functions Core Tools (`func start`). Settings come from environment variables: `COSMOS_DB_ENDPOINT` and `COSMOS_DB_KEY` for the API, and the `VITE_AZURE_OPENAI_*` and `VITE_AZURE_SAS_TOKEN` values for the front end.

> Hackathon prototype. The front end calls Azure OpenAI directly, which is fine for a demo but not for production: a real deployment would move that call behind the API.
