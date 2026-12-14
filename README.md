# AI Engineering Roadmap

A structured, hands-on **AI Engineering Roadmap** based on the Senior AI Engineer roadmap video by **`IG: metti.tech`** (shared via [`@FreeePegasus` on X](https://x.com/FreeePegasus/status/2132145224554086741)).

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
    P6["Phase 6: Applied LLM Engineering<br/>RAG • AI Agents"]
    GOAL["Core Competencies<br/>Train • Fine-tune • Post-train • RAG • Agents"]

    P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> GOAL
```

---

## Quick Navigation

| Phase | Folder | Focus | Core Resource(s) |
| :---: | :--- | :--- | :--- |
| **01** | [`01-python/`](./01-python/) | Python for AI & Backend | [Harvard CS50P](https://cs50.harvard.edu/python/) |
| **02** | [`02-git-and-docker/`](./02-git-and-docker/) | Git & Docker | [Learn Git Branching](https://learngitbranching.js.org/) · [KodeKloud Docker Labs](https://kodekloud.com/) |
| **03** | [`03-math-foundations/`](./03-math-foundations/) | High-School Math & Linear Algebra | [3Blue1Brown: Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) |
| **04** | [`04-ai-and-ml/`](./04-ai-and-ml/) | AI Concepts & Core ML | [Microsoft AI for Beginners](https://github.com/microsoft/AI-For-Beginners) · [Andrew Ng ML Specialization](https://www.coursera.org/specializations/machine-learning-introduction) |
| **05** | [`05-deep-learning-and-llms/`](./05-deep-learning-and-llms/) | Neural Networks, Attention, Transformers, LLMs | Deep Learning & Transformer fundamentals |
| **06** | [`06-rag-and-agents/`](./06-rag-and-agents/) | RAG & AI Agents | [LangChain RAG From Scratch](https://github.com/langchain-ai/rag-from-scratch) · [Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course) |

> See [`RESOURCES.md`](./RESOURCES.md) for the complete, categorized link directory.

---

## Step-by-Step Progress Tracker

### Phase 1: Python (AI & Software Engineering)
> Details & starter project: [`01-python/README.md`](./01-python/README.md)

- [ ] Complete [Harvard CS50's Introduction to Programming with Python (CS50P)](https://cs50.harvard.edu/python/)
- [ ] Practice **Data Analysis** (NumPy, Pandas, data cleaning & exploration)
- [ ] Learn core **Frameworks & Libraries** in the Python AI/ML ecosystem
- [ ] Learn **Web API / Backend** basics (e.g., FastAPI) to serve models as real software
- [ ] **Milestone:** Build a small Python REST API that processes input and returns structured JSON

### Phase 2: Engineering Workflow (Git & Docker)
> Details & starter project: [`02-git-and-docker/README.md`](./02-git-and-docker/README.md)

- [ ] Master **Git** for team collaboration (branching, merging, PRs, rebasing) — [Learn Git Branching](https://learngitbranching.js.org/) / [KodeKloud Git](https://kodekloud.com/)
- [ ] Master **Docker** (images, containers, `Dockerfile`, Docker Compose) — [KodeKloud Docker Hands-on Labs](https://kodekloud.com/)
- [ ] **Milestone:** Containerize your Phase 1 Python API with a `Dockerfile` and manage it with Git feature branches

### Phase 3: Math Foundations
> Details & starter project: [`03-math-foundations/README.md`](./03-math-foundations/README.md)

- [ ] Review **High-School Math** (algebra, functions, derivatives/gradients, basic probability)
- [ ] Watch [3Blue1Brown — *Essence of Linear Algebra*](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) (vectors, matrices, linear transformations, eigenvalues)
- [ ] **Milestone:** Implement vector/matrix operations and cosine similarity from scratch in NumPy

### Phase 4: AI Overview & Core Machine Learning
> Details & starter project: [`04-ai-and-ml/README.md`](./04-ai-and-ml/README.md)

- [ ] Work through [Microsoft's *AI for Beginners*](https://github.com/microsoft/AI-For-Beginners) (broad AI concepts & terminology)
- [ ] Complete [Andrew Ng's *Machine Learning Specialization*](https://www.coursera.org/specializations/machine-learning-introduction)
- [ ] Understand the three core ML paradigms:
  - [ ] **Supervised Learning** (regression, classification)
  - [ ] **Unsupervised Learning** (clustering, dimensionality reduction)
  - [ ] **Reinforcement Learning** (agents, environments, rewards, policies)
- [ ] **Milestone:** Train and evaluate at least two classical ML models on a real dataset with proper train/validation splits

### Phase 5: Deep Learning, Transformers & LLMs
> Details & starter project: [`05-deep-learning-and-llms/README.md`](./05-deep-learning-and-llms/README.md)

- [ ] Understand **Neural Networks** (forward pass, backpropagation, loss functions, optimizers)
- [ ] Understand the **Attention Mechanism** (self-attention, scaled dot-product attention, multi-head attention)
- [ ] Understand the **Transformer Architecture** (tokenization, embeddings, positional encoding, encoder/decoder blocks)
- [ ] Understand **Large Language Models (LLMs)** (pre-training, fine-tuning, post-training/alignment, inference)
- [ ] **Milestone:** Implement a small neural network and a minimal self-attention block in PyTorch

### Phase 6: Applied LLM Engineering (RAG & AI Agents)
> Details & starter project: [`06-rag-and-agents/README.md`](./06-rag-and-agents/README.md)

- [ ] Complete [LangChain — *RAG From Scratch* (GitHub)](https://github.com/langchain-ai/rag-from-scratch) & [YouTube Playlist](https://www.youtube.com/playlist?list=PLfaIDFEXuae2LXbO1_PKyVJiQ23ZztA0x)
- [ ] Complete [Hugging Face — *AI Agents Course*](https://huggingface.co/learn/agents-course)
- [ ] **Milestone:** Build a containerized RAG + tool-calling AI agent behind a FastAPI backend over your own documents

---

## Final Competency Checklist

By the end of this roadmap, you should be able to confidently do all of the following hands-on:

- [ ] **Train** a model
- [ ] **Fine-tune** a pre-trained model for a specific domain or task
- [ ] **Post-train** a model (e.g., instruction tuning / preference alignment)
- [ ] **Build & deploy RAG** pipelines end-to-end
- [ ] **Build AI Agents** with tool use and reasoning loops

---

## How to Use This Repo

1. **Work sequentially** from `01-python/` to `06-rag-and-agents/` (skip ahead only if you can already complete a phase's milestone comfortably).
2. **Store your work** (notes, `.ipynb` notebooks, code) inside the corresponding phase folder.
3. **Commit regularly** so your GitHub history doubles as a public portfolio of your AI Engineering journey.
