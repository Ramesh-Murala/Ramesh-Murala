# Ramesh Murala

**Applied AI Engineer | Production RAG, LLM Evaluation, Agent Reliability | Python, AWS**

I build AI applications where retrieval quality, model output, and operational reliability all matter. My background in Python services and AWS infrastructure informs how I approach LLM systems: establish the contract, handle failure explicitly, and measure results before shipping.

[Portfolio](https://ramesh-portfolio-steel.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/venkata-sri-sai-ramesh-murala-29b061175) · [Email](mailto:venkatasrisairameshmurala@gmail.com)

## Selected engineering work

### [LLM Observatory](https://github.com/Ramesh-Murala/LLM-Observatory) — evaluation and release integrity

A Python CLI, GitHub Action and local evaluation workspace for preventing critical regressions from slipping into production.

- **Release regression:** two synthetic candidates score 90%. A style-only regression passes; a critical citation regression blocks. The same aggregate score can lead to different release decisions. [Reproduce the release demo](https://github.com/Ramesh-Murala/LLM-Observatory#60-second-release-demo).
- **Evaluator coverage:** independently reproduced a reported Google ADK 2.17.1 scoring issue using the actual SDK and a scripted judge. One valid judgment and one judge error produced a 100% score at 50% coverage. Added a fail-closed coverage gate that blocks incomplete evaluations. [Implementation and 73 passing tests](https://github.com/Ramesh-Murala/LLM-Observatory/pull/4) · [Public technical comment on Google ADK #8838](https://github.com/google/adk-python/issues/8838#issuecomment-7961284819).

The ADK change is a standalone mitigation, not an upstream SDK fix. The examples test release decisions, not live model accuracy.

[Install and release](https://github.com/Ramesh-Murala/LLM-Observatory/releases/tag/v0.1.0) · [Architecture](https://github.com/Ramesh-Murala/LLM-Observatory/blob/main/docs/architecture.md) · [CI](https://github.com/Ramesh-Murala/LLM-Observatory/actions/workflows/quality.yml)

### [Agent Reliability Bench](https://github.com/Ramesh-Murala/agent-reliability-bench) — state-based agent testing

A reproducible support-ticket workflow running through real OpenAI Agents SDK and Google ADK runners. The tests verify the effect in the ticket store, rather than assuming an agent's final answer is correct.

| Scenario | Expected persisted state |
|---|---|
| Normal execution | 1 ticket |
| Timeout after saving, then retry | 1 ticket |
| Human denies approval | 0 tickets |
| Deduplication disabled | 2 tickets; regression test fails |

Both SDKs are exercised with scripted responses and mock application logic; the results do not claim an SDK bug or production adoption. [Quickstart and test matrix](https://github.com/Ramesh-Murala/agent-reliability-bench#quickstart) · [CI](https://github.com/Ramesh-Murala/agent-reliability-bench/actions/workflows/bench.yml)

## Other projects

| Project | Engineering focus |
|---|---|
| [Structured Output Agent](https://github.com/Ramesh-Murala/Structured-Output-Agent) | Typed API responses, Pydantic validation, bounded retries and failure reporting. [Live demo](https://structured-output-agent-demo.rameshmurala10.chatgpt.site/) |
| [RAG Agent with Citation Validation](https://github.com/Ramesh-Murala/RAG-Agent-with-Citation) | Retrieval quality, quoted-source attribution, citation validation and abstention; Recall@3/MRR@3 fixture. |
| [Healthcare MLOps Simulation](https://github.com/Ramesh-Murala/healthcare-mlops-pipeline) | Synthetic data, model comparison, MLflow, FastAPI serving and batch scoring. |
| [AgentShield Lab](https://github.com/Ramesh-Murala/Agent-Shield-Lab) | Prompt-injection signal scanning, Unicode normalization and evidence; documented misses and false alarms. [Demo](https://agent-shield-lab.rameshmurala10.chatgpt.site/) |

## Technical focus

- **Applied AI:** RAG, retrieval and reranking, LLM evaluation, structured output, agent workflows.
- **Software engineering:** Python, FastAPI, Pydantic, SQL, automated testing, Docker and CI/CD.
- **Cloud and ML systems:** AWS (SageMaker, ECS, Lambda, S3, CloudWatch), scikit-learn and MLflow.

These are independent public implementations and reproducible experiments; their READMEs explain the evidence, deployment status and limitations. I'm interested in building dependable AI systems that solve real operational problems.

[Additional ML application prototypes](https://github.com/Ramesh-Murala/ml-saas-portfolio)
