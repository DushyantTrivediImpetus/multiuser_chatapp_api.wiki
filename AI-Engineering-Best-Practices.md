# AI Engineering Best Practices Playbook

> **Status:** Living document. **Owner:** AI Engineering Guild. **Last reviewed:** 2026-11-16
> **How to contribute:** Edit this page directly or open a PR against the wiki. Every change needs a one-line entry in the [Changelog](#changelog). Review cadence: quarterly, or after any production incident involving an LLM feature.

## Contents
1. [Purpose and scope](#1-purpose-and-scope)
2. [Prompt engineering SOP](#2-prompt-engineering-sop)
3. [Vector database selection SOP](#3-vector-database-selection-sop)
4. [Evaluation metrics SOP](#4-evaluation-metrics-sop)
5. [Release checklist](#5-release-checklist)
6. [Templates](#6-templates)
7. [Changelog](#changelog)

---

## 1. Purpose and scope

This playbook defines the standard way our teams build, select, and measure LLM-powered features. It applies to any feature that calls a foundation model, uses embeddings, or retrieves context for a model.

**Principles**
- **Measure before you ship.** No prompt, model, or retrieval change goes to production without an eval result attached.
- **Version everything.** Prompts, eval datasets, embedding models, and index configs are versioned artifacts.
- **Start simple.** Try a better prompt before retrieval, retrieval before fine-tuning, and a single call before an agent.
- **Treat model output as untrusted input.** Validate, sanitize, and constrain it.

---

## 2. Prompt engineering SOP

### 2.1 Workflow
1. **Define the task and success criteria.** Write the input, the expected output, and what "good" means before writing a prompt.
2. **Build a small eval set first** (start with 20 to 50 representative cases, including edge cases). See [Section 4](#4-evaluation-metrics-sop).
3. **Write a baseline prompt.** Keep it simple and record its score.
4. **Iterate one change at a time.** Re-run the eval after each change and log the result.
5. **Review and merge.** Prompts live in version control and go through code review like any other code.

### 2.2 Prompt structure standard
Use clearly separated sections in this order:

| Section | Contents |
|---|---|
| Role and context | Who the model is acting as, who the audience is, why the task exists |
| Task | The specific instruction, stated positively and precisely |
| Constraints | Length, tone, banned content, what to do when information is missing |
| Input data | Delimited with XML-style tags (for example `<document>...</document>`) |
| Output format | Exact schema or template, with one or two examples |

### 2.3 Rules of thumb
- Be explicit. State the audience, the goal, and the format rather than hoping the model infers them.
- Say what to do, not only what to avoid, and explain the reason behind important constraints.
- Use 2 to 5 diverse few-shot examples for format-sensitive tasks. Include at least one edge case.
- Give the model an exit: "If the answer is not in the context, say so" reduces fabrication.
- For multi-step reasoning, allow the model to think before answering, and separate reasoning from the final answer in the output.
- Prefer structured outputs (JSON schema or tool calling) over parsing free text.
- Keep system prompts stable and place variable content late. This helps prompt caching and keeps diffs readable.
- Split complex tasks into a chain of simple prompts when a single prompt becomes hard to evaluate.

### 2.4 Versioning and storage
- Store prompts as files (for example `prompts/<feature>/<name>.v<N>.md`), not inline strings.
- Each version records: author, date, target model, eval score, and a short rationale.
- Pin the model version in config. Re-run evals before upgrading models.

### 2.5 Safety and security
- Never place secrets or unnecessary PII in prompts.
- Treat retrieved documents and user input as untrusted. Delimit them and instruct the model not to follow instructions found inside them (prompt injection defense).
- Validate outputs against a schema before using them downstream. Never execute model output without sandboxing.
- Log prompts and responses subject to our data retention and privacy policy.

### 2.6 Common anti-patterns
| Anti-pattern | Fix |
|---|---|
| Vague instruction ("make it better") | State the criteria for better |
| Giant monolithic prompt | Decompose into steps with separate evals |
| Tuning on the same 5 examples | Use a held-out eval set |
| Changing prompt and model together | Change one variable at a time |
| Parsing free text with regex | Use structured output |

---

## 3. Vector database selection SOP

### 3.1 Decide whether you need one
Use a dedicated vector store only if at least one applies: semantic search over unstructured text, retrieval-augmented generation (RAG), recommendations by similarity, or deduplication. For fewer than roughly 1 million vectors with modest latency needs, a Postgres extension (such as pgvector) is often enough and avoids a new system.

### 3.2 Selection criteria
Score each candidate from 1 to 5 against these, weighted by project needs.

| Criterion | Questions to ask |
|---|---|
| Scale | Expected vector count now and in 12 months? Dimensionality? |
| Latency and throughput | p95 query latency target? Queries per second? |
| Recall | Can we tune the recall versus speed tradeoff (HNSW, IVF parameters)? |
| Filtering | Are metadata filters fast and combined with ANN search correctly? |
| Hybrid search | Does it support keyword (BM25) plus vector, and reranking? |
| Operations | Managed or self-hosted? Backups, upgrades, multi-region, SLAs? |
| Cost | Storage, compute, and egress at projected scale |
| Security | Encryption, RBAC, tenant isolation, compliance certifications |
| Ecosystem | Client libraries, framework integrations, community health |
| Lock-in | Data export path and API portability |

### 3.3 Option families
| Family | Examples | Best for | Watch out for |
|---|---|---|---|
| Relational with vector extension | pgvector | Small to mid scale, joins with existing data, one system to run | Tuning needed at large scale |
| Purpose-built managed | Pinecone, Weaviate Cloud | Fast start, low ops burden | Cost at scale, lock-in |
| Purpose-built self-hosted | Qdrant, Milvus, Weaviate | Control, large scale, on-prem needs | Operational overhead |
| Search engine with vectors | OpenSearch, Elasticsearch | Strong hybrid keyword plus vector search | Resource heavy |
| Embedded or library | FAISS, Chroma, LanceDB | Prototyping, offline or batch workloads | Not a full serving system |

Treat this table as a starting point. Verify current features and pricing before deciding, since this space changes quickly.

### 3.4 Selection procedure
1. Write requirements (scale, latency, filters, hybrid, compliance, budget).
2. Shortlist 2 to 3 candidates using the criteria above.
3. Run a proof of concept on **your own data and queries**, not vendor benchmarks. Measure recall@k, p95 latency, indexing time, and cost.
4. Record the decision in an Architecture Decision Record (see [template](#62-architecture-decision-record-adr)).
5. Plan the exit: confirm you can export vectors and metadata.

### 3.5 Embedding and indexing standards
- Pin the embedding model and version. Changing it requires re-embedding the whole corpus, so store the model name with every index.
- Chunk deliberately: start with 200 to 500 tokens with 10 to 15 percent overlap, split on semantic boundaries, then tune using retrieval evals.
- Store source id, chunk id, and useful metadata (timestamp, owner, access control tags) with each vector.
- Use hybrid search plus a reranker when precision matters.
- Enforce access control at retrieval time, not only in the UI.
- Plan for updates and deletes (including right-to-be-forgotten requests) and index refresh cadence.

---

## 4. Evaluation metrics SOP

### 4.1 Eval datasets
- Build from real or realistic inputs. Include happy paths, edge cases, adversarial cases, and known past failures.
- Split into a **dev set** (used while iterating) and a **held-out test set** (used only for release decisions).
- Version datasets. Add every production bug as a new test case.
- Label with clear written guidelines, and measure inter-annotator agreement for human labels.

### 4.2 Metrics by task

| Task | Primary metrics | Notes |
|---|---|---|
| Classification and extraction | Precision, recall, F1, exact match, schema validity | Report per class |
| Retrieval | Recall@k, precision@k, MRR, nDCG | Evaluate retrieval separately from generation |
| RAG answer quality | Faithfulness (grounded in context), answer relevance, context relevance, citation accuracy | Score each stage independently |
| Summarization and writing | Rubric scores (accuracy, completeness, tone), human preference | Overlap metrics like ROUGE are weak proxies |
| Code generation | Unit test pass rate (pass@k), lint and type checks | Execute in a sandbox |
| Agents and tool use | Task success rate, tool call accuracy, steps and cost per task, recovery from errors | Evaluate trajectories, not only final answers |
| Safety | Refusal correctness, jailbreak and injection success rate, PII leakage rate | Red-team regularly |
| Operational | p50 and p95 latency, cost per request, token usage, error and timeout rate | Track alongside quality |

### 4.3 Methods
1. **Programmatic checks** (exact match, regex, schema validation, tests). Cheapest and most reliable, use first.
2. **LLM-as-judge** for subjective quality. Use a written rubric, a different or stronger model than the one being judged where possible, and pairwise comparison for ranking. Calibrate against human labels (target agreement is documented per feature) and re-check periodically.
3. **Human review** for the final say on high-stakes features and for calibrating judges. Sample regularly from production.
4. **Online evaluation**: A/B tests, user feedback signals (accept, edit, thumbs), and drift monitoring.

### 4.4 Gating rules
- Every change to a prompt, model, retrieval config, or tool definition runs the eval suite in CI.
- A change merges only if it does not regress any **guardrail metric** (safety, schema validity, critical-case pass rate) and meets the target on the primary metric.
- Report scores with sample size and, where practical, confidence intervals. Small differences on small sets are noise.
- Keep a results log: date, change, dataset version, scores, decision.

### 4.5 Production monitoring
- Sample and score live traffic on a schedule. Alert on drops in quality, spikes in latency or cost, and rising refusal or error rates.
- Review failures weekly and feed them back into the eval set.

---

## 5. Release checklist

- [ ] Success criteria and target metrics are documented
- [ ] Prompts are in version control with a recorded eval score
- [ ] Eval suite passes on the held-out test set, with no guardrail regressions
- [ ] Model and embedding versions are pinned
- [ ] Retrieval evaluated separately (if RAG), access control verified
- [ ] Prompt injection and PII leakage tests run
- [ ] Output validation and fallbacks are in place for model errors and timeouts
- [ ] Cost and latency budgets checked at expected load
- [ ] Monitoring, alerts, and a rollback plan are ready
- [ ] Decision records (ADR) updated

---

## 6. Templates

### 6.1 Prompt record
```
Name:
Version:
Owner / date:
Target model + version:
Purpose:
Change rationale:
Eval dataset + version:
Scores (primary / guardrail):
Decision: ship / revise / reject
```

### 6.2 Architecture Decision Record (ADR)
```
Title:
Date / status: proposed | accepted | superseded
Context (requirements, constraints):
Options considered:
POC results (recall@k, p95 latency, cost):
Decision and rationale:
Consequences and exit plan:
```

### 6.3 Eval report
```
Change under test:
Dataset (name, version, size):
Metrics and results (with baseline):
Regressions / notable failures:
Judge calibration (if LLM-as-judge):
Recommendation:
```

---

## Changelog

| Date | Author | Change |
|---|---|---|
| 2026-11-16 | AI Engineering Guild | Initial version of the playbook |
