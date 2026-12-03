# Multi-Agent Consulting System

A multi-agent RAG system that produces cited business recommendations from case documents and financial statements. It also compares **fixed** and **dynamic (LLM-planned)** orchestration.

Built as a 4-person team project for *Problem Solving with Unstructured Data & GenAI* (MS in Business Technology and AI, UT Austin, Fall 2026).

---

## The Problem

A consulting case asks whether a retail company (ABC International) should pursue an opportunity involving a personalized styling business (XYZ). Answering it means combining qualitative case material with multi-year financial statements. A single LLM tends to blur those sources, and it may make up numbers.

This system splits the work across specialist agents. Every claim has to cite its evidence, and financial figures come from computed metrics, not from model arithmetic.

## Architecture

```
            Question
               │
          Orchestrator  ── fixed workflow or dynamic LLM planner
               │
   ┌───────────┼────────────┐
Strategy    Finance    Operations     ← specialists (run in parallel in fixed mode)
   └───────────┼────────────┘
               │      tools: document RAG · financial metrics · knowledge graph
           Synthesis                  ← combines findings, resolves conflicts
               │
            Reviewer                  ← code checks + LLM critique
               │
     Approved recommendation (or targeted revision)
```

- **Shared blackboard.** Agents never call each other directly. They read from and post to shared state, and every hand-off is logged.
- **Specialist agents** (Strategy, Finance, Operations). Each one retrieves its own evidence and returns structured JSON with its stance, findings (each citing evidence IDs), unknowns and follow-up requests.
- **Synthesis agent.** Combines the specialist outputs and must explicitly resolve any disagreements between them.
- **Reviewer.** Code checks plus an LLM critique. A run is approved only if neither raises a high-severity issue. Otherwise, only the agents the reviewer flagged are re-run.

### Orchestration Strategies

| Mode | How it works |
|---|---|
| **Fixed** | Specialists run in parallel → Synthesis → Review → one targeted revision round if needed |
| **Dynamic** | A planner LLM picks the next action at each step, based on a compact view of the current state. Guardrails in code: it can only finish after an approved review, there are hard caps on steps and LLM calls, and repeated identical actions count as no progress |
| **Baseline** | A single LLM call with the full case text and raw statements, and no tools |

### Design Principles

- **The model doesn't do arithmetic.** A structured data layer loads the financial statements, checks accounting identities (for example, Assets = Liabilities + Equity), and computes a registry of metrics. Agents cite metric IDs instead of calculating.
- **Every claim is cited.** A citation audit flags any claim without a valid evidence ID.
- **Data issues surface as evidence.** When a source-data check fails, the failure is passed to the Finance agent as evidence it has to address, so it doesn't get hidden.
- **Safeguards on API spending.** Each run has a call budget, and the system doesn't retry errors that can't succeed (such as exhausted credits or quota). When the provider fails, the run stops cleanly.

## Results

The team evaluated four configurations on six test tasks using predefined rubrics. Example from task T1 (factual retrieval):

| Configuration | Score | Runtime | Est. cost |
|---|---|---|---|
| Multi-agent + RAG + GraphRAG, **fixed** | 8/8 | 52.1 s | $0.051 |
| Multi-agent + RAG + GraphRAG, **dynamic** | 8/8 | 33.7 s | $0.018 |

On this task, dynamic orchestration matched fixed accuracy at about 35% of the cost.

> **Note:** These are single-run comparisons, scored with LLM assistance pending human review. They describe what happened in these runs, not statistically reliable effects.

## Tech Stack

Python · Gemini API · TF-IDF document retrieval (with optional embedding / hybrid search) · NetworkX knowledge graph · pandas · scikit-learn · Google Colab

## My Role

I designed the system architecture and the agent framework: the specialist, synthesis and reviewer roles, the blackboard communication model, the fixed and dynamic orchestration strategies, and the rule that agents cite precomputed metrics. My teammates implemented the components, built the GraphRAG knowledge graph, and ran the evaluation experiments.

## Team

Aneri Shah · Devanshi Patel · Nathan Palomera · Ranya El-Shinawy

## Running the Notebook

1. Open the notebook in Google Colab and run the `pip install` cell and Section 1 (Configuration).
2. Load the case data files into `DATA_DIR`.
3. Run Sections 2–9 in order to define the system.
4. To review results **without paid API calls**, use the offline demo cell, which replays saved runs.

Live runs need a `GEMINI_API_KEY` stored in Colab Secrets. The case data files are course materials and are not included in this repo.
