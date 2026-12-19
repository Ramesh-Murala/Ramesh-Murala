# Ramesh Murala

**AI / Machine Learning Engineer · Python APIs · Retrieval · ML Systems**

I build services around machine learning and language models, with a focus on validation, retrieval quality, failure handling, and cloud deployment. My background spans backend engineering, applied ML, and AWS infrastructure.

This GitHub collects independent projects and reproducible experiments. Each repository separates implemented behavior from deployment work and states what its evaluation does—and does not—measure.

[Portfolio](https://ramesh-portfolio-steel.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/venkata-sri-sai-ramesh-murala-29b061175) · [Email](mailto:venkatasrisairameshmurala@gmail.com)

## Featured: LLM Observatory

**A broken citation can slip through when CI only checks the average score.** I built LLM Observatory to compare saved evaluation reports case by case and block releases when a critical case regresses. It runs as a Python CLI or GitHub Action without rerunning models or needing API keys.

| Synthetic test from my Structured Output Agent repo | Baseline → candidate | CI result |
|---|---|---|
| Critical citation still passes | 50% → 50% | [Pass](https://github.com/Ramesh-Murala/Structured-Output-Agent/actions/runs/50519630255) |
| Critical citation breaks | 50% → 50% | [Blocked](https://github.com/Ramesh-Murala/Structured-Output-Agent/actions/runs/50519630191) |

The result shows that the release gate catches a regression the average misses. It does not measure live model quality. Both runs produced HTML reports without exposing raw prompts or responses.

[Release and install instructions](https://github.com/Ramesh-Murala/LLM-Observatory/releases/tag/v0.1.0) · [Two-minute dashboard walkthrough](https://github.com/Ramesh-Murala/LLM-Observatory#a-two-minute-walkthrough)

## Selected engineering projects

| Project | Problem and implementation | Evidence to inspect |
|---|---|---|
| [Structured Output Agent](https://github.com/Ramesh-Murala/Structured-Output-Agent) | Make LLM responses usable by typed APIs: Pydantic validation, corrective retries, a shared deadline, and metadata-only failure logs | [Try live demo](https://structured-output-agent-demo.rameshmurala10.chatgpt.site/), API/failure-path tests, CI, scripted fault-injection evaluation |
| [RAG Agent with Citation Validation](https://github.com/Ramesh-Murala/RAG-Agent-with-Citation) | Check retrieved-source attribution and quoted evidence; abstain on missing context and retry invalid citations | Recall@3/MRR@3 fixture, citation-integrity tests, documented semantic limitations |
| [Healthcare MLOps Simulation](https://github.com/Ramesh-Murala/healthcare-mlops-pipeline) | Connect synthetic data generation, model comparison, MLflow tracking, FastAPI serving, and batch scoring | Reproducible training, synthetic evaluation, API tests, container checks |
| [AgentShield Lab](https://github.com/Ramesh-Murala/Agent-Shield-Lab) | Python scanner and FastAPI service for prompt-injection signals in untrusted agent inputs; normalize Unicode, highlight evidence, and withhold flagged text through an integration gate | [Explore Python scan examples](https://agent-shield-lab.rameshmurala10.chatgpt.site/), local Python API, CI, reproducible 56-case evaluation with reported misses and false alarms |

## How I approach AI engineering

- Define the API contract and failure behavior before adding a model.
- Compare against a simple baseline and keep evaluation inputs reproducible.
- Separate schema correctness, retrieval relevance, and factual accuracy.
- Make unavailable dependencies and exhausted retries visible to callers.
- Document design trade-offs and the work required before deployment.

## Technical focus

**Application engineering:** Python, SQL, FastAPI, Pydantic, automated testing, Docker, GitHub Actions.

**AI and ML:** retrieval-augmented generation, structured output, NLP, scikit-learn, evaluation, MLflow.

**Cloud experience:** AWS inference services and data infrastructure, including SageMaker, ECS, Lambda, S3, and CloudWatch. The public projects above are independent implementations; their READMEs describe what is deployed and what was tested with fixtures.

## Additional work

[ML application prototypes](https://github.com/Ramesh-Murala/ml-saas-portfolio) explore API/frontend integration with explicitly documented mocks and baselines. They are supporting examples, separate from the selected projects above.

I’m interested in AI engineering and ML platform roles where reliable backend systems and measurable model behavior matter.
