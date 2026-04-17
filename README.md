# Git-centric

**Level up your engineering career.**

Gitcentric is an open-source "Developer RPG" that transforms your GitHub commit history into a high-fidelity skill tree. By analyzing code structure, complexity, and domain expertise, DevLeveler gamifies your technical growth, visualizes your architectural impact, and provides actionable insights into your 100-project roadmap.

---

## 🛠 The "Hacker-Architect" Stack

Gitcentric is built for high-performance and modularity:

* **Core CLI (The Engine):** Built in **Rust** for lightning-fast parsing of `git` logs and code metadata.
* **API/Backend (The Brain):** **FastAPI**-based orchestration for deep semantic analysis and agentic reasoning.
* **Dashboard (The Interface):** **Next.js** + Tailwind for a retro-terminal aesthetic, visualizing your growth in real-time.

---

## 🎯 The Philosophy: Quantified Growth

Most tools track "commits." We track **Maturity**. 

Gitcentric uses an AST (Abstract Syntax Tree) analyzer to look *inside* your code. It doesn't just see a line change; it recognizes:
- **Architectural Shifts:** Changes in core logic vs. superficial configs.
- **Domain Mastery:** Tracking your deep-dive progression in specific tech (e.g., *Agentic AI*, *Systems Security*, *Blockchain*).
- **Complexity Scoring:** Rewarding refactors and algorithm optimization over boilerplate.

---

## 🚀 Getting Started

### 1. Install the CLI
```bash
# Via Cargo
cargo install dev-leveler
2. Initialize your Project
Navigate to your repository and run:

Bash
dev-leveler init
This generates a .dev-leveler/config.yaml to tailor your skill weighting.

3. Sync
Bash
dev-leveler sync
🤝 Contribution Guidelines
This is an Open Source Movement. We want this to be the standard for developer growth.

How to Contribute
Add a Domain Plugin: Create a new domain.yaml in /plugins to define how we track and weight a new technology.

Improve the Analyzer: Submit a PR for new AST parsing logic in the Rust core.

Visualize: Build custom "Achievement" components for the Next.js dashboard.

See CONTRIBUTING.md for our coding standards and the "Laws of the Game" (Scoring Schema).

📜 The "Constitution" (Scoring Schema)
Every contribution is evaluated against a global standard of complexity:

Boilerplate / Docs: Multiplier 0.1x

Feature Logic: Multiplier 1.0x

Core Systems / Architecture: Multiplier 2.5x

Want to change the math? Submit a PR to spec.md to discuss the balance.

⚡ Built for the 100-Project Grind
Built by developers, for developers. Whether you are building an AI agent, a custom compiler, or a security SaaS, track your progress. Don't just work—Level Up.

Inspired by the pursuit of engineering excellence.
