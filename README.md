# VIDHI — Multi-Agent Regulatory Intelligence Workflow (n8n)

![Workflow Overview](./Screenshot%202026-12-18%20131040.png)

## Overview

**VIDHI** is an n8n multi-agent regulatory compliance workflow that ingests RBI regulatory circulars (via PDF upload or raw JSON/text over webhook) and orchestrates a 6-agent LLM pipeline to assess applicability, extract legal obligations, map gaps against existing bank policies, author executable compliance rules, validate them with boundary tests, and estimate operational impact—stopping at a mandatory human-in-the-loop approval gate.

---

## Workflow Architecture

### Intake & Normalization
- **`Circular Intake`** (`POST /vidhi-circular-intake`): Webhook trigger accepting a PDF file (`file`) and/or JSON payload (`circular_id`, `circular_text`, `bank_profile`, `policies`, `existing_rules`).
- **`Extract from File`**: Extracts text from uploaded PDF circulars.
- **`Normalize Circular`** (`Code`): Normalizes circular text and parses `bank_profile`, `policies`, and `existing_rules` into a unified JSON structure.

### Multi-Agent Pipeline
1. **`Agent 1 - Applicability`** (`openai/gpt-oss-120b`): Evaluates whether the circular applies to the given `bank_profile` and outputs `summary`, `applicable_entities`, `effective_date`, `scope`, and `uncertainties`.
2. **`If` Gate**: Short-circuits non-applicable circulars to **`Return Not Applicable`** (`REJECTED_NOT_APPLICABLE`).
3. **`Agent 2 - Obligation Extraction`** (`openai/gpt-oss-120b`): Extracts exact `MUST`, `MUST NOT`, `MAY`, and `SHOULD` obligations with `clause_ref`, `evidence_span`, `obligation_text`, `modality`, `applicability`, `deadline`, and `confidence`.
4. **`Wait1` (8s)** → **`Agent 3 - Policy Mapping`** (`openai/gpt-oss-20b`, retry on fail): Matches extracted obligations against the bank's existing policies and rules without inventing references.
5. **`Wait`** → **`Agent 4 - Rule Authoring`** (`openai/gpt-oss-20b`, retry on fail): Generates executable compliance rules (`CREATE`, `UPDATE`, `DEPRECATE_AND_REPLACE`) directly derived from extracted clauses and policy gaps.
6. **`Agent 5 - Validation`** (`openai/gpt-oss-120b`, retry on fail): Validates authored rules for syntax clarity, clause coverage, and prohibition compliance, and generates targeted boundary test cases.
7. **`Agent 6 - Impact Analysis`** (`openai/gpt-oss-20b`, retry on fail): Estimates transaction and customer segment impact, risk level, data gaps, and recommended tests.

### Compilation & Human Approval Gate
- **`Conductor - Compile Result`** (`Code`): Parses and aggregates outputs from all six agents, enforces `approval_required: true` and `deployment_status: "WAITING_FOR_HUMAN_APPROVAL"`, and attaches a non-legal-advice disclaimer.
- **`Return Analysis`**: Returns the complete JSON compliance package to the webhook caller.

---

## Files

- `VIDHI - Multi Agent Regulatory Intelligence.json` — Exported n8n workflow definition.
- `Screenshot 2026-12-18 131040.png` — Visual snapshot of the n8n workflow canvas.

## Setup

1. Import `VIDHI - Multi Agent Regulatory Intelligence.json` into your n8n instance.
2. Configure the OpenAI-compatible API credentials used by the LangChain Chat Model nodes.
3. Activate the workflow and send a `POST` request to `/webhook/vidhi-circular-intake` with either a PDF (`file`) or JSON body containing `circular_text`, `bank_profile`, `policies`, and `existing_rules`.
