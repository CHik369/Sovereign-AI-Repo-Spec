# 📜 Sovereign-AI-Repo-Spec (V18.5)

> **"Governance is Code; Sovereignty is Physics."**

This repository contains the physical implementation of the **AI-Native Repository System**, powered by the **HDS (Hassabis-Dean-Steinberger) Trinity Protocol**. 

It is designed to increase the engineering success rate of AI Agents in complex codebases from ~40% to **85-90%** by enforcing rigid context layers and physical gatekeepers.

---

## 🏛️ 1. Core Architecture

The system operates on three distinct layers:

### A. Global Governance (`global/`)
Enforced at the OS user level (`~/.gemini/antigravity/`). These files define the fundamental "DNA" of the AI's behavior across all projects.
- **Core Prompt**: Hierarchical instruction set.
- **Engineering Rules**: Global redlines (e.g., Decimal Sovereignty, 1.5ms RTT).
- **Workflows**: Standard logic loops (Dev, Debug, Verification).

### B. Automation Toolchain (`tools/`)
Stored in `~/.gemini/tools/`. These scripts turn a static repository into a "Living Intel Layer".
- `repo-scan`: Generates physical maps/trees of the repo.
- `repo-intelligence`: Precise indexing of classes/functions for Python/TS/JS.
- `repo-compress`: Optimizes massive repo states for AI context windows.

### C. Project Context Matrix (`project-template/`)
Files deployed into the root of each project to anchor the AI's understanding.
- `AI_CONTEXT.md`: The initial handshake.
- `PROJECT_BOOTSTRAP.md`: Mandatory reading order.
- `ARCHITECTURE.md`: High-level mental map.
- `PROJECT_RULES.md`: Localized constraints.

---

## 🚀 2. Installation (Setup)

To deploy this specification into your environment:

### Step 1: Initialize Global Folders
```bash
mkdir -p ~/.gemini/antigravity/{core,rules,workflows,memory}
mkdir -p ~/.gemini/tools
```

### Step 2: Sync Governance Assets
```bash
cp global/core/* ~/.gemini/antigravity/core/
cp global/rules/* ~/.gemini/antigravity/rules/
cp global/workflows/* ~/.gemini/antigravity/workflows/
cp tools/* ~/.gemini/tools/
chmod +x ~/.gemini/tools/*
```

### Step 3: Deploy Project Matrix
Copy the contents of `project-template/` to your project root and update them to reflect your specific architecture.

---

## ⚖️ 3. The Trinity Principle (HDS)

1.  **[H] Hassabis (Intelligence)**: Decision-making is pure mathematics. Reject hallucinations, embrace sovereignty.
2.  **[D] Dean (Engineering)**: Physical reconciliation. On-disk artifacts (ADR, Logs) are the sole criteria for evaluating completion.
3.  **[S] Steinberger (Evolution)**: Pain is the seed of wisdom. Every significant error must be inscribed into `.agent/memory/Institutional_Memory.md`.

---
_Status: ACTIVE | Spec Version: 18.5_
