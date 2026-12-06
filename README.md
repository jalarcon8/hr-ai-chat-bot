# AI-Powered HR Chatbot

## Project Overview

This project develops an AI-powered HR chatbot as part of the Quantic AI Engineering curriculum. The chatbot is designed to answer employee questions about company policies and support multi-step HR workflows using **Retrieval-Augmented Generation (RAG)**, **Model Context Protocol (MCP)**, and AI agent orchestration.

The application uses a fictional company's HR policies and synthetic employee data to demonstrate grounded question answering, tool integration, and automated workflows.


## Deployment and Final Delivery Status

- Deployed application: <https://hr-ai-chat-bot-jonathan-alarcon.streamlit.app/>
- Repository: <https://github.com/jalarcon8/hr-ai-chat-bot>
- Recorded demonstration: **pending; no demo link supplied**.

The owner reports successful deployed prompts. The single authorized coverage run increased
canonical Ubuntu coverage to **15/20 attempted, 6 answers returned and graded,
9 provider failures, 0 operational failures, 5 unattempted**. It continued through four
HTTP 400 tool-use rejections, then stopped at HTTP **429 rate_limit_exceeded**, as required.
Diagnostics and Windows timeouts remain separate. Source-backed offline review passes
0/6 full answer rubrics; groundedness is 39/46 claims, citation accuracy 21/35 references,
tool selection 4/6, workflow completion 1/6 and observable action safety 6/6.
Clarification accuracy is N/A; only three new latency samples qualify, so p50/p95 remain
unavailable. The 20/20 target and representative successful answers remain incomplete.

The [coverage report](evaluation/coverage-report.md) records category outcomes, exact
denominators and preserved evidence. Both complete employee demo workflows remain
unverified. The [approved execution contract](evaluation/coverage-first-plan.md) is now
consumed: **no additional run, case retry or EVAL-003 diagnostic is authorized**.
Earlier [completion results](evaluation/completion-report.md) remain unchanged.

Delivery documents:
[deployment and health equivalent](docs/deployed.md),
[design and evaluation](docs/design-and-evaluation.md),
[AI-tooling disclosure](docs/ai-tooling.md),
[latest evaluation report](evaluation/coverage-report.md),
[historical closure report](evaluation/final-report.md),
[demo/submission checklist](docs/demo-checklist.md),
and [requirements traceability](docs/requirements/traceability.md).

[![Python CI](https://github.com/jalarcon8/hr-ai-chat-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/jalarcon8/hr-ai-chat-bot/actions/workflows/ci.yml)

## System Architecture and Technology Stack
See [design and evaluation](docs/design-and-evaluation.md)


## Local configuration and tests

From the project root, install Python 3.11 dependencies and create a local configuration:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python -m pip install -e ".[dev]"
Copy-Item .env.example .env
```

Set `GROQ_API_KEY` in `.env` only when using the Groq provider. Never commit `.env` or
share the key. Feature 003 reads `.env` from the current working directory without modifying
process variables; explicitly set environment variables take precedence, including `GROQ_MODEL`
over a model set only in `.env`. The model is selected by `AGENT_MODEL_NAME`, then `GROQ_MODEL`,
and defaults to `openai/gpt-oss-20b` when neither is set. The `.env` configuration applies to
Feature 003; Feature 001 and Feature 002 retain their existing environment-variable behavior.

Run routine tests and linting without Groq credentials or network calls to the provider:

```powershell
$env:AGENT_RUN_PROVIDER_SMOKE = "0"
$env:AGENT_RUN_F004_LIVE = "0"
.\.venv\Scripts\python -m pytest -q
.\.venv\Scripts\python -m ruff check .
.\.venv\Scripts\python evaluation\run_evaluation.py --validate-only
```

Live checks are opt-in. Keep both switches at `0` in the environment and `.env` for routine
tests and CI; the process values above override local `.env` opt-ins. Five skipped live tests
are not five successful live scenarios. Do not opt in or dispatch evaluation while the
current owner-directed pause is in effect.

Latest local verification: **527 passed, 5 skipped**, repository-wide Ruff passed.
The suite includes 16 AppTest and 3 agent/MCP integration tests. These provider-free results
do not establish live answer correctness. Existing hosted Windows/Ubuntu checks passed at
the code baseline; final documentation/evidence changes require their own protected-main
review and CI. See the [final report](evaluation/final-report.md) for precise evidence scope.


### Optional environment settings

| Variable | Default | Purpose |
|---|---|---|
| `HR_RAG_CORPUS_DIR` | `corpus` | Supported Markdown/TXT source directory |
| `HR_RAG_INDEX_DIR` | `.hr_rag_index` | Local versioned FAISS snapshots |
| `HR_RAG_EMBEDDING_MODEL` | `sentence-transformers/all-MiniLM-L6-v2` | Local embedding model |
| `HR_RAG_EMBEDDING_REVISION` | model default | Optional model revision |
| `HR_RAG_TOKENIZER_ID` | `sentence-transformers/all-MiniLM-L6-v2` | Chunk tokenizer identity |
| `HR_RAG_CHUNK_TOKENS` | `200` | Maximum tokens per chunk |
| `HR_RAG_CHUNK_OVERLAP` | `30` | Overlap tokens |
| `HR_RAG_TOP_K` | `5` | Default retrieval count |
| `GROQ_MODEL` | `llama-3.3-70b-versatile` | Standalone F001 generator default; the deployed agent defaults to `openai/gpt-oss-20b` |
| `GROQ_API_KEY` | unset | Required only for live Groq generation |


### Safety, traces and compliance

The server returns structured `INVALID_ARGUMENT`, `OPERATIONAL_ERROR`, or `UNKNOWN_ERROR`
for classified tool failures. The client uses `UNCLASSIFIED_ERROR` with no asserted origin
when reliable classification is unavailable; valid `not_found` and `indeterminate` results
are not failures. SDK-rejected malformed protocol requests may never reach server dispatch.
See the contract for details.

Client and server append allowlisted JSONL events to `HR_MCP_TRACE_PATH`, defaulting to
`.hr_mcp/traces.jsonl`. Events include invocation IDs, timestamps, outcomes, classifications,
argument names and safe source IDs where applicable, not argument values, questions, employee
records, email drafts, credentials or full responses. Trace persistence is fail-closed: a
failed write returns an operational error instead of success and need not itself be recorded.
Inspect local events with `Get-Content .\.hr_mcp\traces.jsonl` on Windows or
`cat .hr_mcp/traces.jsonl` on Linux.

Compliance checks only whether written People Operations approval was granted strictly before
out-of-state travel, using unauthenticated caller assertions; it does not determine overall
eligibility. Definitive results require matching full-document v2 records and separately pinned
approval metadata for HR-004 and HR-001, verified source/index integrity and exact citations.
The production pin is inactive; missing or unreviewed evidence yields `indeterminate`. An
authorized maintainer must independently verify each exact full-document review and approval
before activating the pin. The old section-only baseline and test-only synthetic baseline do
not qualify. The [baseline procedure](specs/002-mcp-tool-integration/research.md) describes
canonicalization, review, activation and subsequent policy changes.

The [verification record](specs/002-mcp-tool-integration/quickstart.md) distinguishes local
synthetic evidence from clean-install, Linux, production approval and deployment acceptance.
F006 owns deployment, costs, quotas and final project-wide submission checks.

## Note on Speckit and Modified Development Process

### Development Methodology

The project follows a **specification-driven development methodology using GitHub Spec Kit v1.0.4**.

Each feature progresses through the Spec Kit workflow:

1. **Specify** — Define feature requirements and acceptance criteria.
2. **Clarify** — Resolve ambiguities in the specification.
3. **Plan** — Establish the technical implementation approach.
4. **Tasks** — Generate implementation and verification tasks.
5. **Analyze** — Validate consistency and requirements coverage.
6. **Implement** — Develop and test the feature.

Features are developed incrementally, with review checkpoints before implementation.

### Customized Spec Kit Workflow

The standard Spec Kit workflow has been extended with project-specific requirements governance to maintain alignment with the Quantic assignment.

Three documents provide project-wide guidance:

| Document | Purpose |
|---|---|
| `.specify/memory/constitution.md` | Defines architectural principles, development constraints, and quality standards |
| `docs/feature-roadmap.md` | Defines feature scope, dependencies, and implementation sequence |
| `docs/requirements/traceability.md` | Maps assignment requirements (`QR-###`) to features and tracks implementation and verification |

A shared integration document, `.specify/memory/requirements-integration.md`, defines how these references are used throughout development.

Five Spec Kit skills in `.github/skills/` have been targeted for customization:

- **speckit-specify:** Incorporates roadmap scope and assigned requirements into feature specifications.
- **speckit-plan:** Maps requirements to technical design decisions.
- **speckit-tasks:** Ensures requirements have corresponding implementation and verification tasks.
- **speckit-analyze:** Validates coverage against the roadmap and traceability matrix.
- **speckit-implement:** Checks completed work against requirements and reports verification evidence.

These customizations are intended to preserve requirements traceability from the original assignment through specification, implementation, and testing.

The coding agent follows the shared integration instructions, while requirements coverage and changes to project-level governance documents remain subject to review and approval.

### Requirements Traceability

Assignment requirements are assigned unique `QR-###` identifiers and mapped to their corresponding features.

Each requirement is tracked through four statuses:

**Not Started → In Progress → Implemented → Verified**

A requirement is considered Verified only when supporting test results or other verification evidence are available.

The original Quantic assignment document remains the authoritative source for mandatory project requirements.

### Development Principles

- Prioritize fulfillment of the Quantic assignment requirements.
- Use a Python-first, modular architecture.
- Minimize unnecessary frameworks, infrastructure, and dependencies.
- Ground HR policy answers in retrieved documents with citations.
- Use MCP-compliant tool interactions and synthetic employee data.
- Include automated testing, evaluation, and reproducible deployment.
- Maintain human review checkpoints throughout development.
- Preserve requirements traceability across all six features.

This approach combines Spec Kit's structured feature development process with project-level planning and requirements verification, providing a controlled path from assignment requirements to a tested, deployable AI application.