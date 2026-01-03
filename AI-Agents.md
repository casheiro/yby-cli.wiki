# 🤖 AI-Native Infrastructure
**Yby CLI** is designed to be "AI-Native". This means it doesn't just generate files for humans to read, but creates a semantic layer (**Synapstor**) optimized for Large Language Models (LLMs) and AI Agents embedded in IDEs (like Cursor, VSCode Copilot, Gemini).

## How it Works
When you run `yby init`, the CLI acts as a "Virtual Architect" by connecting to your preferred AI Provider. It prioritizes local privacy but supports cloud power:

| Priority | Provider | Requirement |
|:---:|:---|:---|
| **1** | **Ollama (Local)** | Checks `localhost`, `OLLAMA_HOST`, and **WSL Host (172.x.x.x)** |
| **2** | **Google Gemini** | Env Var `GEMINI_API_KEY` |
| **3** | **OpenAI / Anthropic** | Env Var `OPENAI_API_KEY` |

**Manual Override**: You can force a specific provider using:
```bash
yby init --ai-provider gemini --description "..."
```

1.  **Inference**: It analyzes your `project-name` and selected options to infer your **Business Domain** (e.g., Fintech, E-Commerce) and **Risk Profile**.
2.  **Context Injection**: It generates a rich `.synapstor` directory containing:
    *   **ADRs (Architecture Decision Records)**: Explaining *why* the infrastructure is set up this way.
    *   **Agent Skills**: A prompt-engineered file (`UKI_AGENT_SKILLS.md`) teaching the AI how to operate *this specific project*.
    *   **Personas**: Virtual roles (like SRE Bot) to guide interaction.

## Generated Context
| File | Purpose | AI Consumption |
|------|---------|----------------|
| `00_PROJECT_OVERVIEW.md` | General Identity | "Who am I working for?" |
| `01_ARCHITECTURE_DECISIONS.md` | Decision Log | "Why is this Gitflow?" |
| `.uki/UKI_AGENT_SKILLS.md` | **System Prompt** | "How do I deploy? Where are the secrets?" |
| `.personas/SRE_BOT.md` | Interaction Style | "Adopt a security-first mindset." |

## Beneftis
- **Zero-Shot Onboarding**: An AI Agent opening the project for the first time knows exactly how to verify health (`yby doctor`), where logs are, and what the branching strategy is.
- **Contextual Awareness**: The AI wont suggest "installing Postgres" if it sees an ADR stating "Use Managed RDS".
