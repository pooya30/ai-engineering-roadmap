# AI Engineering Roadmap

A structured, hands-on **AI Engineering Roadmap** based on the Senior AI Engineer roadmap video by **`IG: metti.tech`** (shared via [`@FreeePegasus` on X](https://x.com/FreeePegasus/status/2132145224554086741)), enriched with curated, high-signal resources for every stage.

Use this repository as your **living study workspace**: check off boxes directly in GitHub as you progress, and commit your notes, notebooks, and milestone projects into each phase's folder.

---

## Visual Roadmap

```mermaid
flowchart TD
    P1["Phase 1: Python<br/>Data Analysis • Libraries • Web API / Backend"]
    P2["Phase 2: Git & Docker<br/>Version Control • Containers"]
    P3["Phase 3: Math Foundations<br/>High-School Math • Linear Algebra"]
    P4["Phase 4: AI & Machine Learning<br/>Supervised • Unsupervised • Reinforcement"]
    P5["Phase 5: Deep Learning & LLMs<br/>Neural Networks • Attention • Transformers"]
    P6["Phase 6: Applied LLM Engineering<br/>RAG • Fine-Tuning • Post-Training • Agents"]
    GOAL["Core Competencies<br/>Train • Fine-tune • Post-train • RAG • Agents"]

    P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> GOAL
```

---

## Quick Navigation

| Phase | Folder | Focus | Core Resource(s) |
| :---: | :--- | :--- | :--- |
| **01** | [`01-python/`](./01-python/) | Python for AI & Backend | [Harvard CS50P](https://cs50.harvard.edu/python/) · [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/) · [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) |
| **02** | [`02-git-and-docker/`](./02-git-and-docker/) | Git & Docker | [Learn Git Branching](https://learngitbranching.js.org/) · [Pro Git](https://git-scm.com/book/en/v2) · [KodeKloud Docker Labs](https://kodekloud.com/) |
| **03** | [`03-math-foundations/`](./03-math-foundations/) | High-School Math & Linear Algebra | [3Blue1Brown: Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) · [Mathematics for ML](https://mml-book.com/) |
| **04** | [`04-ai-and-ml/`](./04-ai-and-ml/) | AI Concepts & Core ML | [Microsoft AI for Beginners](https://github.com/microsoft/AI-For-Beginners) · [Andrew Ng ML Specialization](https://www.coursera.org/specializations/machine-learning-introduction) |
| **05** | [`05-deep-learning-and-llms/`](./05-deep-learning-and-llms/) | Neural Networks, Attention, Transformers, LLMs | [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) · [Karpathy Zero to Hero](https://karpathy.ai/zero-to-hero.html) · [HF LLM Course](https://github.com/huggingface/llm-course) |
| **06** | [`06-rag-and-agents/`](./06-rag-and-agents/) | RAG, Fine-Tuning & AI Agents | [LangChain RAG From Scratch](https://github.com/langchain-ai/rag-from-scratch) · [HF AI Agents Course](https://huggingface.co/learn/agents-course) · [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) |

> See [`RESOURCES.md`](./RESOURCES.md) for the complete, categorized link directory (marking both original video picks and enriched additions).

---

## Step-by-Step Progress Tracker

### Phase 1: Python (AI & Software Engineering)
> Details & starter project: [`01-python/README.md`](./01-python/README.md)

- [ ] Complete [Harvard CS50's Introduction to Programming with Python (CS50P)](https://cs50.harvard.edu/python/)
- [ ] Practice **Data Analysis** (NumPy, Pandas) with [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/)
- [ ] Learn core **Frameworks & Libraries** in the Python AI/ML ecosystem
- [ ] Learn **Web API / Backend** basics with the [FastAPI Official Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [ ] **Milestone:** Build a small Python REST API that processes input and returns structured JSON

### Phase 2: Engineering Workflow (Git & Docker)
> Details & starter project: [`02-git-and-docker/README.md`](./02-git-and-docker/README.md)

- [ ] Master **Git** for team collaboration — [Learn Git Branching](https://learngitbranching.js.org/) · [Pro Git](https://git-scm.com/book/en/v2)
- [ ] Master **Docker** (`Dockerfile`, images, containers, Compose) — [KodeKloud Docker Labs](https://kodekloud.com/) · [Docker Getting Started](https://docs.docker.com/get-started/)
- [ ] **Milestone:** Containerize your Phase 1 Python API with a `Dockerfile` and manage it with Git feature branches

### Phase 3: Math Foundations
> Details & starter project: [`03-math-foundations/README.md`](./03-math-foundations/README.md)

- [ ] Review **High-School Math** (algebra, functions, derivatives/gradients, basic probability)
- [ ] Watch [3Blue1Brown — *Essence of Linear Algebra*](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)
- [ ] Reference [Mathematics for Machine Learning](https://mml-book.com/) & [StatQuest](https://www.youtube.com/@statquest) as needed
- [ ] **Milestone:** Implement vector/matrix operations and cosine similarity from scratch in NumPy

### Phase 4: AI Overview & Core Machine Learning
> Details & starter project: [`04-ai-and-ml/README.md`](./04-ai-and-ml/README.md)

- [ ] Work through [Microsoft's *AI for Beginners*](https://github.com/microsoft/AI-For-Beginners) (broad AI concepts & terminology)
- [ ] Complete [Andrew Ng's *Machine Learning Specialization*](https://www.coursera.org/specializations/machine-learning-introduction)
- [ ] Understand the three core ML paradigms (with [Scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)):
  - [ ] **Supervised Learning** (regression, classification)
  - [ ] **Unsupervised Learning** (clustering, dimensionality reduction)
  - [ ] **Reinforcement Learning** (agents, environments, rewards, policies)
- [ ] **Milestone:** Train and evaluate at least two classical ML models on a real dataset with proper train/validation splits

### Phase 5: Deep Learning, Transformers & LLMs
> Details & starter project: [`05-deep-learning-and-llms/README.md`](./05-deep-learning-and-llms/README.md)

- [ ] Understand **Neural Networks** (forward pass, backprop, optimizers) — [PyTorch Tutorials](https://pytorch.org/tutorials/) · [Karpathy Zero to Hero](https://karpathy.ai/zero-to-hero.html)
- [ ] Understand **Attention & Transformers** — [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [ ] Understand **Large Language Models (LLMs)** — [Sebastian Raschka: LLMs from Scratch](https://github.com/rasbt/LLMs-from-scratch) · [Hugging Face LLM Course](https://github.com/huggingface/llm-course)
- [ ] **Milestone:** Implement a small neural network and a minimal self-attention block in PyTorch

### Phase 6: Applied LLM Engineering (RAG, Fine-Tuning & AI Agents)
> Details & starter project: [`06-rag-and-agents/README.md`](./06-rag-and-agents/README.md)

- [ ] Complete [LangChain — *RAG From Scratch* (GitHub)](https://github.com/langchain-ai/rag-from-scratch) & [YouTube Playlist](https://www.youtube.com/playlist?list=PLfaIDFEXuae2LXbO1_PKyVJiQ23ZztA0x)
- [ ] Complete [Hugging Face — *AI Agents Course*](https://huggingface.co/learn/agents-course) & read [Anthropic — *Building Effective Agents*](https://www.anthropic.com/research/building-effective-agents)
- [ ] Practice **Fine-Tuning & Post-Training** with [Hugging Face PEFT](https://huggingface.co/docs/peft/index), [TRL](https://huggingface.co/docs/trl/index), and [Unsloth](https://docs.unsloth.ai/)
- [ ] **Milestone:** Build a containerized RAG + tool-calling AI agent behind a FastAPI backend over your own documents

---

## Final Competency Checklist

By the end of this roadmap, you should be able to confidently do all of the following hands-on:

- [ ] **Train** a model ([PyTorch Tutorials](https://pytorch.org/tutorials/))
- [ ] **Fine-tune** a pre-trained model for a specific domain or task ([PEFT](https://huggingface.co/docs/peft/index) / [Unsloth](https://docs.unsloth.ai/))
- [ ] **Post-train** a model with SFT, DPO, or GRPO ([TRL](https://huggingface.co/docs/trl/index))
- [ ] **Build & deploy RAG** pipelines end-to-end ([RAG From Scratch](https://github.com/langchain-ai/rag-from-scratch))
- [ ] **Build AI Agents** with tool use and reasoning loops ([HF AI Agents Course](https://huggingface.co/learn/agents-course) / [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents))

---

## How to Use This Repo

1. **Work sequentially** from `01-python/` to `06-rag-and-agents/` (skip ahead only if you can already complete a phase's milestone comfortably).
2. **Store your work** (notes, `.ipynb` notebooks, code) inside the corresponding phase folder.
3. **Commit regularly** so your GitHub history doubles as a public portfolio of your AI Engineering journey.
