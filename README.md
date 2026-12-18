# AI and Agentic Engineering: a 20-week self-study route

A public log of my self-study route into AI engineering, from cloud basics to agents in production. It follows the syllabus of the Johns Hopkins certificate *AI and Agentic Engineering* (4 courses, 3 portfolio projects) using free, open resources.

**Schedule:** January 4 to May 23, 2027, about 8 hours a week (~160 hours).
**Rule:** I don't move to the next week until its Build is done and pushed here.

> Independent study plan. Not affiliated with or endorsed by Johns Hopkins University.

## Route at a glance

| Weeks | Block | Hours | Portfolio project |
|---|---|---|---|
| 0 | Pre-work: cloud basics | 3 | |
| 1 to 6 | Foundations and agents | 48 | Project 1, week 6 |
| 7 and 8 | AI Ops | 16 | |
| 9 to 12 | MLOps | 32 | Project 2, week 12 |
| 13 to 19 | LLMOps and agents in production | 56 | Project 3, weeks 18 and 19 |
| 20 | Claude workflows and wrap-up | 8 | |

## Portfolio projects

| Project | Data | Done when |
|---|---|---|
| 1. Health insurance claim approval | [HLT-015 sample](https://huggingface.co/datasets/xpertsystems/hlt015-sample) and [augmented clinical notes](https://huggingface.co/datasets/AGBonnet/augmented-clinical-notes) | A classifier predicts approval, an LLM step extracts fields from the notes, and a one-page model card explains the threshold |
| 2. Credit default risk scoring | [UCI Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) | The full pipeline runs on every push: validate, train, log to MLflow, pass the gate, build the API in Docker, generate the drift report |
| 3. Agentic shopping assistant | [Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and one category of [Amazon Reviews 2023](https://amazon-reviews-2023.github.io) | A LangGraph agent searches products, checks orders in SQL, escalates when unsure, passes its evals in CI and has a Streamlit UI |

Each project will get its own README and a 3-minute demo video.

## Week by week

From week 5 to week 16 I also watch one lecture a week of the [Berkeley Agentic AI MOOC](https://agenticai-learning.org/f25).

### Pre-work

#### Week 0: Cloud basics
- Learn: [Microsoft Learn, Describe cloud concepts](https://learn.microsoft.com/en-us/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/) (AZ-900)
  - [x] Describe cloud computing
  - [ ] Describe the benefits of using cloud services
  - [ ] Describe cloud service types
- [x] **Build:** this public repo, with a README that lists the 20 weeks

### Block 1: Foundations and agents

#### Week 1: AI landscape and Python with AI
- [ ] Learn: [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners), lessons 1 to 3; [Claude Code in Action](https://academy.claude.com/)
- [ ] **Build:** data-cleaning script written with Claude Code, with tests and a clean commit history

#### Week 2: EDA, regression, classification and risk
- [ ] Learn: [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course), regression and classification; [scikit-learn model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [ ] **Build:** churn classifier on BankChurners, with the threshold chosen by business cost

#### Week 3: Prompt engineering and LangChain
- [ ] Learn: [Anthropic prompt engineering docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) and [interactive tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial); [Introduction to LangChain](https://academy.langchain.com/)
- [ ] **Build:** a prompt that extracts JSON from 20 messy notes, with a 20-case test set, on a local model

#### Week 4: RAG and RAG evaluation
- [ ] Learn: [LangChain RAG tutorial](https://docs.langchain.com/oss/python/langchain/rag), [Chroma getting started](https://docs.trychroma.com/docs/overview/getting-started), [Ragas get started](https://docs.ragas.io/en/stable/getstarted/)
- [ ] **Build:** Q&A over 3 real PDFs, with Ragas scores before and after one change

#### Week 5: Intro to agents: PEAS, environments, ReAct
- [ ] Learn: [Berkeley CS188: Agents](https://inst.eecs.berkeley.edu/~cs188/textbook/search/agents.html), [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) units 1 and 2, [Introduction to LangGraph](https://academy.langchain.com/courses/intro-to-langgraph) first modules
- [ ] Berkeley Agentic AI MOOC, lecture 1
- [ ] **Build:** ReAct agent with 2 tools (a calculator and the week 4 retriever), plus its PEAS table

#### Week 6: Project 1, health insurance claim approval
- [ ] **Build:** classifier that predicts approval (HLT-015)
- [ ] **Build:** LLM step that extracts fields from the clinical notes
- [ ] **Build:** one-page model card that explains the threshold
- [ ] Berkeley Agentic AI MOOC, lecture 2

### Block 2: AI Ops

#### Week 7: Intro to AIOps and operable data
- [ ] Learn: [Google MLOps: continuous delivery](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning), [MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) module 1, [Pandera](https://pandera.readthedocs.io/en/latest/), [DVC Get Started](https://doc.dvc.org/start)
- [ ] Berkeley Agentic AI MOOC, lecture 3
- [ ] **Build:** ingest, validate and version the credit dataset: one schema and one versioned file

#### Week 8: Model training and evaluation
- [ ] Learn: MLOps Zoomcamp module 2, [MLflow tracking quickstart](https://mlflow.org/docs/latest/ml/tracking/quickstart), [scikit-learn model selection](https://scikit-learn.org/stable/model_selection.html)
- [ ] Berkeley Agentic AI MOOC, lecture 4
- [ ] **Build:** 3 models logged in MLflow, compared on one metric, with the best one in the registry

### Block 3: MLOps

#### Week 9: MLOps fundamentals and deployment
- [ ] Learn: MLOps Zoomcamp module 4, [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial), [Docker workshop](https://docs.docker.com/get-started/workshop/)
- [ ] Azure free account activated
- [ ] Berkeley Agentic AI MOOC, lecture 5
- [ ] **Build:** the model as an API in Docker, with a prediction endpoint and tests

#### Week 10: CI/CD, experiment tracking and versioning
- [ ] Learn: MLOps Zoomcamp modules 3 and 6, [GitHub Actions quickstart](https://docs.github.com/en/actions/get-started/quickstart), [Hello GitHub Actions](https://github.com/skills/hello-github-actions), [MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry/)
- [ ] Berkeley Agentic AI MOOC, lecture 6
- [ ] **Build:** a workflow that tests, trains, checks a metric gate and builds the image on every push

#### Week 11: Monitoring, degradation and drift
- [ ] Learn: [Evidently ML observability course](https://www.evidentlyai.com/ml-observability-course) and [quickstart](https://docs.evidentlyai.com/quickstart_ml), MLOps Zoomcamp module 5
- [ ] Berkeley Agentic AI MOOC, lecture 7
- [ ] **Build:** drift report on a simulated month with changes, plus a written retraining rule

#### Week 12: Project 2, credit default risk scoring
- [ ] **Build:** validation and training on UCI Default of Credit Card Clients, logged in MLflow
- [ ] **Build:** metric gate and Docker API inside the CI pipeline
- [ ] **Build:** drift report at the end of the pipeline, everything running on every push
- [ ] Berkeley Agentic AI MOOC, lecture 8

### Block 4: LLMOps and agents in production

#### Week 13: LLMOps fundamentals and data for LLMs
- [ ] Learn: [DeepLearning.AI LLMOps](https://www.deeplearning.ai/short-courses/llmops/), [LLM Zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp) evaluation module, [Label Studio](https://github.com/HumanSignal/label-studio), [Hugging Face Datasets](https://huggingface.co/docs/datasets)
- [ ] Berkeley Agentic AI MOOC, lecture 9
- [ ] **Build:** a versioned golden set of 50 labeled question and answer pairs

#### Week 14: CI/CD for LLMs, fine-tuning and feedback
- [ ] Learn: [promptfoo GitHub Action](https://www.promptfoo.dev/docs/integrations/github-action/), [MLX LM](https://github.com/ml-explore/mlx-lm), [MLflow GenAI tracing](https://mlflow.org/docs/latest/genai/tracing)
- [ ] Berkeley Agentic AI MOOC, lecture 10
- [ ] **Build:** evals that run on every pull request, with tracing on
- [ ] **Build:** a LoRA fine-tune on my Mac, compared with the base model

#### Week 15: Agents in production: patterns, memory, tracing
- [ ] Learn: [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), Introduction to LangGraph remaining modules, [Introduction to MCP](https://anthropic.skilljar.com/introduction-to-model-context-protocol)
- [ ] Berkeley Agentic AI MOOC, lecture 11
- [ ] **Build:** an agent with an API tool, a SQL tool and a RAG tool, with memory and one trace per step

#### Week 16: Evaluating and securing agents
- [ ] Learn: [Anthropic, Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents), [DeepEval agent metrics](https://deepeval.com/guides/guides-ai-agent-evaluation-metrics), [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/), [Microsoft AI Red Teaming 101](https://learn.microsoft.com/en-us/security/ai-red-team/training), [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)
- [ ] Berkeley Agentic AI MOOC, lecture 12
- [ ] **Build:** eval set (task success, tool-call accuracy, groundedness) and 15 attack prompts
- [ ] **Build:** one guardrail and a one-page incident runbook

#### Week 17: Responsible AI and adoption plan
- [ ] Learn: [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) and [Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence), [Microsoft Responsible AI principles](https://learn.microsoft.com/en-us/training/modules/embrace-responsible-ai-principles-practices), [Fed SR 26-2 on model risk](https://www.federalreserve.gov/supervisionreg/srletters/sr2602.htm)
- [ ] **Build:** a risk register and a 2-page adoption blueprint for project 3

#### Weeks 18 and 19: Project 3, agentic shopping assistant
- [ ] **Build:** Olist data loaded into SQL and a script that downloads one Amazon Reviews category
- [ ] **Build:** the agent searches products and checks order status
- [ ] **Build:** the agent escalates when it is not sure
- [ ] **Build:** its evals pass in CI
- [ ] **Build:** Streamlit UI deployed

### Wrap-up

#### Week 20: Claude workflows and wrap-up
- [ ] Learn: [Claude with the Anthropic API](https://anthropic.skilljar.com/claude-with-the-anthropic-api)
- [ ] **Build:** one real work task documented as Plan, Approve, Execute, Iterate
- [ ] **Build:** README and 3-minute video for project 1
- [ ] **Build:** README and 3-minute video for project 2
- [ ] **Build:** README and 3-minute video for project 3

## Planned structure

Folders will be added as the route advances:

```
weeks/      one folder per week: notes and that week's Build
projects/   the 3 portfolio projects, each with its own README
```

Datasets will not be committed. Data download scripts and instructions will be added with each project. HLT-015 and Olist are for non-commercial use; for Amazon Reviews, only a download script will be included.

## Stack

Python, pandas, scikit-learn, LangChain, LangGraph, Chroma, Ragas, MLflow, DVC, FastAPI, Docker, GitHub Actions, Evidently, promptfoo, MLX, Streamlit. Local models with Ollama and MLX.
