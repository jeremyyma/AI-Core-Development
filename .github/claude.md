# CLAUDE.md — SAP AI Core + Nebius Token Factory (BYOM)

## Project Overview
This project integrates **Nebius Token Factory** (Bring Your Own Model / external inference) with **SAP AI Core / Generative AI Hub** (enterprise orchestration, governance, grounding, and security) using the **SAP Cloud SDK for AI (Python)** (`sap-ai-sdk-gen[all]==6.10.0`).

Reference patterns:
- SAP Orchestration Workflows (`02-Orchestration-Workflows-With-Cloud-AI-SDK-for-Python.ipynb`)
- SAP Custom Agentic Cookbook (`https://github.com/SAP/custom-agentic-cookbook/blob/main/recipes/optional/bring-your-own-model/README.md`)
- Nebius Token Factory API (OpenAI-compatible `/v1/chat/completions`)

## Architecture & Module Split

Keep **policy, context, privacy, and routing** inside SAP; delegate **model inference** to Nebius Token Factory.

| Concern | Owner | Implementation |
| :--- | :--- | :--- |
| Prompt templates & JSON schema contracts | **SAP / App Layer** | `Template`, `SystemMessage`, `UserMessage`, `{{?placeholder}}`, `ResponseFormatJsonSchema` |
| Data Masking / PII anonymization | **SAP AI Core** | `DataMasking` + `SAPDataPrivacyIntegration` (`PERSON`, `PHONE`, `EMAIL`, `ORG`) *before* external calls |
| Content Filtering & Prompt Hardening | **SAP AI Core / App Layer** | `ContentFiltering`, `AzureContentFilter` (`PromptShield=True`), hardened `SystemMessage`, locked `temperature` & `max_tokens` |
| Document Grounding (RAG) | **SAP AI Core** | `DocumentGrounding` (HANA Vector / repos -> `{{?grounding_response}}`) |
| Translation | **SAP AI Core** | `SAPDocumentTranslation` (`InputTranslationConfig` / `OutputTranslationConfig`, normalize to `en-US`) |
| Model Inference (BYOM) | **Nebius Token Factory** | `OpenAI(base_url="https://api.tokenfactory.nebius.com/v1/", api_key=NEBIUS_API_KEY)` |
| Agent Tool Loops / MCP | **Orchestrator / Runtime** | Keep SAP/business APIs governed; test tool loops against Nebius models |

## Environment Variables & Secrets
Never hardcode API keys or commit `.env` files. Load credentials from your secret store or environment:
```bash
# SAP AI Core
AICORE_AUTH_URL=<xsuaa-url>
AICORE_CLIENT_ID=<client-id>
AICORE_CLIENT_SECRET=<client-secret>
AICORE_RESOURCE_GROUP=grounding-rg
AICORE_BASE_URL=<ai-api-url>

# Nebius Token Factory
NEBIUS_API_KEY=<nebius-api-key>
NEBIUS_BASE_URL=[https://api.tokenfactory.nebius.com/v1/](https://api.tokenfactory.nebius.com/v1/)
NEBIUS_MODEL_ID=<model-id-from-token-factory>