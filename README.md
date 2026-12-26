# SAP AI Core Development

Hands-on notebooks and study notes for building with **SAP AI Core** and the **SAP Generative AI Hub**, using the [SAP Cloud SDK for AI (Python)](https://sap.github.io/ai-sdk/).

Prepared for:

- Certification: [SAP Certified Associate – SAP Generative AI Developer](https://learning.sap.com/certifications/sap-certified-associate-sap-generative-ai-developer)
- Training: [Solving Business Problems Using SAP's Generative AI Hub](https://learning.sap.com/learning-journeys/solving-business-problems-using-sap-s-generative-ai-hub)

Each module folder has a `README.md` with the full walkthrough: lesson text, code, saved outputs, and links to the matching [SAP Help Portal](https://help.sap.com) documentation.

> **Status:** Modules 01-03 are frozen and accept no further changes (enforced by a CI check). New work goes in folders `04` and up.

## Learning path

| # | Module | Focus |
| --- | --- | --- |
| 01 | [AI Core General](<01 AI Core General/README.md>) | Generative AI Hub fundamentals |
| 02 | [AI Core Orchestration](<02 AI Core Orchestration/README.md>) | Orchestration pipelines and guardrails |
| 03 | [AI RAG HanaCloud](<03 AI RAG HanaCloud/README.md>) | Retrieval-Augmented Generation with SAP HANA Cloud Vector Engine |

## 01 AI Core General

Introduction to Generative AI Hub in seven lessons.

| Lesson | Topic |
| --- | --- |
| 1 | Authenticating to AI Core with environment variables |
| 2–3 | LLM fundamentals, history and building blocks |
| 4 | System prompts and the `system` / `user` / `assistant` roles in `chat.completions()` |
| 5 | Tuning `max_tokens`, `temperature` and `top_p` |
| 6 | Limitations of LLMs: benchmarking models by success rate |
| 7 | LLM security: prompt hardening, SAP AI Guardrails, data usage guidelines |

- Guide: [01 AI Core General/README.md](<01 AI Core General/README.md>)
- Assignment: [02-SAPCloudSDKForAI_Intro_Hands_On.ipynb](<01 AI Core General/02-SAPCloudSDKForAI_Intro_Hands_On.ipynb>) — a role-based chatbot that manages roles and experiments with model parameters.

## 02 AI Core Orchestration

Orchestration workflows with the SAP Cloud SDK for AI, in six lessons.

| Lesson | Topic |
| --- | --- |
| 1 | Orchestration basics: templating, LLM config, structured JSON output (`response_format`) |
| 2 | Data masking and privacy (anonymization of PII) |
| 3 | Content filtering on input and output, with adjustable thresholds |
| 4 | Grounding with document retrieval (RAG against SAP Help and a document repository) |
| 5 | Multi-language support with the Translation module |
| 6 | Security exercise: prompt hardening, guardrails and PromptShield |

- Guide: [02 AI Core Orchestration/README.md](<02 AI Core Orchestration/README.md>)
- Assignment: [02-Orchestration-Workflows-With-Cloud-AI-SDK-for-Python.ipynb](<02 AI Core Orchestration/02-Orchestration-Workflows-With-Cloud-AI-SDK-for-Python.ipynb>) — multilingual social-media post analysis with a reusable `OrchestrationConfig` pipeline builder.

## 03 AI RAG HanaCloud

Retrieval-Augmented Generation with SAP HANA Cloud Vector Engine and LangChain.

| Step | Topic |
| --- | --- |
| 1 | Why RAG: a motivating example |
| 2 | Document loading, chunk size and overlap, chunking strategies |
| 3 | Embeddings, semantic search and distance functions (L2, cosine) |
| 4 | Setting up the HANA vector store |
| 5 | Building the RAG pipeline with a retrieval chain |
| 6 | Limitations (hallucination) and best practices |

- Guide: [03 AI RAG HanaCloud/README.md](<03 AI RAG HanaCloud/README.md>)
- Assignment: [02-Assignment-ChromaDB.ipynb](<03 AI RAG HanaCloud/02-Assignment-ChromaDB.ipynb>) — integrating generative AI with RAG and a vector store, with observations and experiment notes.
- Alternative: [Alternative 01-RAG_With_ChromaDB.ipynb](<Alternative 01-RAG_With_ChromaDB.ipynb>) — the RAG lesson variant using a ChromaDB vector store.

## Setup notes

- The notebooks were run in a Databricks-based training environment. Credentials were read from a secret scope (`dbutils.secrets`) and exposed as `AICORE_*` environment variables. To run them elsewhere, provide your own [AI Core service key](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/create-service-key) through environment variables.
- Install the SDK with `pip install "sap-ai-sdk-gen[all]==6.10.0" pandas`.
- Never commit service keys, `.env` files, or database credentials (for example `hana_config.json`).
- Links to SAP-internal systems and training-platform videos were removed for the public version; the matching SAP Help Portal pages are referenced instead.
