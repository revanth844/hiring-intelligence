# Hiring Intelligence — Capstone 2 submission

*An n8n multi-agent assistant that answers an engineering manager's hiring questions with a recommendation, the
evidence behind it, a confidence score, an alternative, and what the answer cost.*

- **Brief:** Capstone 2, *AI-Powered Hiring Intelligence System*.
- **Stack:** n8n 2.47 (Docker), OpenAI (`gpt-4o`, `gpt-4.1-mini`, `text-embedding-3-small`), n8n's built-in vector
  store, a CSV of synthetic hiring data.
- **Product write-up:** [hiring-intelligence-prfaq.md](hiring-intelligence-prfaq.md)
- **Demo video:** [demo/demo.mp4](demo/demo.mp4) (9.5 min walkthrough)

## Contents

1. [What it does](#1-what-it-does)
2. [Architecture](#2-architecture)
3. [How one question flows](#3-how-one-question-flows)
4. [The agents](#4-the-agents)
5. [The shared output contract](#5-the-shared-output-contract)
6. [Grounding with RAG](#6-grounding-with-rag)
7. [Evaluation](#7-evaluation)
8. [Cost, latency and two optimization levers](#8-cost-latency-and-two-optimization-levers)
9. [Error handling and observability](#9-error-handling-and-observability)
10. [Dashboard](#10-dashboard)
11. [Setup](#11-setup)
12. [Design decisions](#12-design-decisions)
13. [Limitations](#13-limitations)

## 1. What it does

A hiring manager types a question such as *"Why are we losing candidates at the offer stage?"*. The system:

1. loads and cleans the hiring data (candidates, stages, rejections, offers, interviewers) and computes metrics;
2. **routes** the question to one of five specialist agents and chooses a small or large model;
3. **retrieves** the most relevant hiring guidelines (RAG);
4. has the specialist answer in a **shared JSON contract**;
5. has an **LLM judge** review the answer for grounding, actionability and specificity;
6. **logs** the run with the cost and latency of every step, and replies.

A second workflow runs a **golden set** of 10 questions, and a third serves a **dashboard**.

## 2. Architecture

```mermaid
flowchart LR
    EM([Engineering manager]) -->|question| CH[n8n Chat / Webhook]
    subgraph ASK[Workflow 1 · Ask]
        CH --> IN[Input check]
        IN --> DATA[Load + clean data<br/>compute metrics]
        DATA --> RT{Router agent<br/>picks specialist + model}
        RT --> SP[Specialist agent<br/>1 of 5]
        KB[(Guidelines<br/>vector store)] -.->|top 3 notes| SP
        SP --> JD{LLM judge}
        JD --> LOG[Log run<br/>cost · latency]
    end
    CSV[/hiring.csv/] --> DATA
    LOG --> RUNS[(runs.jsonl)]
    LOG -->|answer| EM
    subgraph EVAL[Workflow 2 · Evaluate]
        GS[/golden-set.json/] --> LOOP[Ask each question<br/>under 3 settings] --> SC[Score] --> REP[(eval-summary.json)]
    end
    LOOP -->|webhook| CH
    subgraph DASH[Workflow 3 · Dashboard]
        PAGE[One HTML page]
    end
    RUNS --> PAGE
    REP --> PAGE
    CSV --> PAGE
    PAGE --> EM
```

| Layer (from the brief) | Where it lives |
| --- | --- |
| Insight agents | Router + five specialists (one parameterised agent, one role per specialist) |
| Knowledge / RAG | `hiring-guidelines.md` → embeddings → n8n Simple Vector Store |
| Evaluation & observability | LLM judge on every answer; golden-set workflow; run log with per-step cost and latency |
| Optimization & cost control | Model routing and compact input, measured before/after on the golden set |

The *Ask* workflow as built in n8n:

![Ask workflow](images/01-ask-workflow.png)

## 3. How one question flows

```mermaid
sequenceDiagram
    actor EM as Manager
    participant A as Ask workflow
    participant R as Router (small model)
    participant V as Vector store
    participant S as Specialist (small or large model)
    participant J as Judge (small model)
    participant L as Run log
    EM->>A: "Why are we losing candidates at the offer stage?"
    A->>A: check input, load CSV, compute metrics
    A->>R: question
    R-->>A: offer_insights, complex
    A->>V: question
    V-->>A: G06, G07, G09
    A->>S: role + contract + offer metrics + guidelines
    S-->>A: recommendation, evidence, confidence, alternative
    A->>J: same data + the answer
    J-->>A: grounded 5, actionable 5, specific 5 → PASS
    A->>L: record with cost and latency per step
    A-->>EM: answer card
```

Example answer (from a real run):

> **Recommendation:** Review the salary band for the Backend role to ensure it aligns with market expectations.
> **Evidence:** Backend has a 50% acceptance rate with 4 offers declined (data) · the average compensation gap is 13.3%
> for declined offers vs 1.8% for accepted (data) · most declines are compensation (3) and competing offers (2) (data) ·
> G06 (guideline).
> **Alternative:** Discuss compensation expectations at the first recruiter call.
> **Confidence** 0.80 · **Quality check** PASS (5/5/5) · gpt-4o · $0.0037 · 4.6 s

## 4. The agents

| Agent | One job | Model |
| --- | --- | --- |
| **Router** | Picks the specialist and rates the question simple or complex | small |
| **Pipeline Health** | Time in process, stage counts, how long requisitions have been open | routed |
| **Rejection Patterns** | Where and why candidates are rejected; JD vs screen vs interview | routed |
| **Sourcing Quality** | Hire rate by channel; where to invest or cut | routed |
| **Panel Load** | Interviewer load vs team average; how to rebalance | routed |
| **Offer Insights** | Acceptance by role; why offers are declined | routed |
| **Judge (evaluation)** | Scores each answer 1–5 on grounded, actionable, specific; PASS or REVIEW | small |
| **Optimization** | Measured offline: the evaluation workflow compares settings and reports cost and latency | — |

The five specialists share one prompt template (contract + data + guidelines) and differ only in their role
description and the slice of metrics they see. This keeps one place to change the contract.

## 5. The shared output contract

Every answer has the same shape:

| Field | Meaning |
| --- | --- |
| `recommendation` | One specific action, naming the role, channel, stage or person |
| `evidence[]` | 2–4 `{fact, source}` items; `source` is `data` or a guideline id (`G04`) |
| `confidence_score` | 0–1; lower when the sample is small or the data is mixed |
| `alternative` | A different option the manager could take |
| `cost_usd` | Total cost of the run, summed from each step |
| `quality` | Judge scores, PASS / REVIEW / ERROR, and a one-line reason |
| `steps[]` | Per step: model, tokens in/out, cost, latency, ok |

An answer missing a required field is marked **ERROR** rather than shown as a normal answer.

## 6. Grounding with RAG

- **Corpus:** 10 short hiring-practice notes ([data/guidelines/hiring-guidelines.md](data/guidelines/hiring-guidelines.md)),
  one note per chunk, each with an id (`G01`–`G10`).
- **Index:** `text-embedding-3-small` into n8n's Simple Vector Store, loaded once per n8n start.
- **Retrieval:** top 3 notes by similarity to the question.
- **Use:** the specialist must cite guideline ids in its evidence; the judge sees the same notes and checks the
  citation supports the claim.
- **Data grounding:** the specialist only sees computed metrics (and, in the full setting, the raw rows); the judge
  checks numbers against the same data.

## 7. Evaluation

The golden set ([data/golden-set.json](data/golden-set.json)) has 10 questions, two per specialist. For each, it
gives the expected specialist and facts the answer must mention (for example `backend` and `compensation` for the
offer question). A case **passes** when:

1. it went to the expected specialist,
2. it mentions every expected fact, and
3. the LLM judge passed it.

**Result (2026-12-06):** 30 of 30 cases passed, 10 for each of the three settings in §8.

![Evaluate workflow](images/02-evaluate-workflow.png)

## 8. Cost, latency and two optimization levers

Cost is computed from the token counts OpenAI returns and the list prices (gpt-4o $2.50 / $10 per million input /
output tokens; gpt-4.1-mini $0.40 / $1.60). Latency is measured around each call.

| Setting | What changes | Passed | Avg cost / answer | Median time |
| --- | --- | --- | --- | --- |
| **baseline** | gpt-4o for every step; specialist and judge get all metrics + all 86 rows | 10/10 | $0.0341 | 4.7 s |
| **routing** | **Lever 1:** router and judge on gpt-4.1-mini; specialist on gpt-4o only for complex questions (4 of 10) | 10/10 | $0.0113 (−67%) | 5.9 s |
| **optimized** | Lever 1 + **Lever 2:** the specialist and judge get only their own metrics, no raw rows | 10/10 | $0.0020 (−83% vs routing, −94% vs baseline) | 5.1 s |

- **Lever 1, model routing**, cut cost by two thirds at the same quality, but was *slower* in this run: the small
  model was slower than gpt-4o on the large (≈6,200-token) prompt.
- **Lever 2, compact input**, cut the specialist's prompt from about 6,170 to 590 tokens (−90%). It brought both cost
  and latency down, with no loss in pass rate or confidence (0.88 → 0.87 on average).

The optimized setting is the default for the chat.

## 9. Error handling and observability

- **Bad input** (empty or over 500 characters) is answered politely without calling a model, and logged as REJECTED.
- **Data cleaning** drops rows without an id, role, status or a numeric day count, and reports how many were dropped.
- **Model calls** retry once; if a call still fails the run continues:
  - a failed router falls back to the Pipeline Health specialist;
  - a failed specialist yields an ERROR answer;
  - a failed judge yields REVIEW.
  A failure in one step never drops the run silently.
- **No guidelines loaded** is stated in the prompt, so the answer can't pretend to cite one.
- **Run log:** every run is one JSON line in `runs/runs.jsonl`, with the question, specialist, models, answer, judge
  scores, and tokens, cost and latency for each step. n8n's execution list keeps the full trace of each run.

## 10. Dashboard

`GET http://localhost:5678/webhook/hi-dashboard` returns one page with:
- the funnel and outcomes;
- headline numbers (offer acceptance, average days in the pipeline, quality-pass rate, average cost and median time
  per answer);
- the latest insights;
- cost and latency by step and by specialist;
- the latest evaluation.

![Dashboard workflow](images/03-dashboard-workflow.png)

![Dashboard](images/04-dashboard.png)

## 11. Setup

Prerequisites: Docker and an OpenAI API key with access to `gpt-4o`, `gpt-4.1-mini` and `text-embedding-3-small`.

```bash
cd hiring-intelligence-submission
mkdir -p runs
docker run -d --name n8n-hi-sub -p 5678:5678 \
  -e "N8N_RESTRICT_FILE_ACCESS_TO=/data;/runs" \
  -v n8n_data:/home/node/.n8n -v "$PWD/data":/data:ro -v "$PWD/runs":/runs \
  docker.n8n.io/n8nio/n8n
```

1. Open http://localhost:5678, create an **OpenAI** credential, and import `workflows/01-ask.json`,
   `02-evaluate.json` and `03-dashboard.json`. Select your credential on the five OpenAI nodes of *Ask*
   (Router, Insight agent, LLM judge and the two Embeddings nodes).
2. Publish **Ask** and **Dashboard**.
3. Load the guidelines (after every n8n restart): open *Ask* and run **Load guidelines**, or
   `curl -X POST http://localhost:5678/webhook/hi-load-guidelines`.
4. Ask a question in the *Ask* workflow's chat, or:
   ```bash
   curl -s -X POST http://localhost:5678/webhook/hi-ask -H 'content-type: application/json' \
     -d '{"question": "Which interviewers are overloaded right now?"}'
   ```
   Add `"variant": "baseline"` or `"routing"` to try the other settings.
5. Run **Evaluate** (manual trigger); the report lands in `runs/eval-summary.json`.
6. Open http://localhost:5678/webhook/hi-dashboard.

## 12. Design decisions

- **n8n over a Python orchestrator.** The flow is linear with one branch, and n8n shows every step's input and
  output, which makes it easy to debug and to demo. The logic that matters (metrics, prompts, scoring) is in small
  code nodes.
- **One parameterised specialist instead of five copied branches.** Same contract, one place to change it; adding a
  sixth specialist means adding one role description and one metrics slice.
- **Metrics computed in code, not by the model.** Models are good at explaining numbers and bad at counting rows.
  Computing the numbers first makes answers reproducible and gives the judge something to check against.
- **A router plus a judge, both on the small model.** Classification and review are easy tasks; the large model is
  kept for complex diagnoses only. The evaluation showed no quality loss.
- **Built-in vector store.** Ten notes don't need a hosted vector database. The trade-off is a reload after each
  restart.
- **Human in the loop by design.** The system recommends; it never changes records or contacts anyone.

## 13. Limitations

- **Synthetic data.** 86 made-up candidates; no real candidate data has been used.
- **Small golden set.** Ten questions with simple keyword checks; a larger set with paraphrased questions would test
  the router harder.
- **Judge on the same model family.** It can share the specialist's blind spots.
- **Prices hard-coded.** They follow OpenAI's list prices on 2026-12-06.
- **One question, one specialist.** Questions that span two areas (offers *and* sourcing) get one view.
- **Latency is about 5 s per answer**, dominated by three sequential model calls.
