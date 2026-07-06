# Model Armor + Sensitive Data Protection — Interactive Demo

Interactive web app demonstrating two complementary GCP AI safety services:

- **[Model Armor](https://cloud.google.com/security/products/model-armor)** — screens LLM prompts and responses for safety risks including prompt injection, jailbreaks, malicious URLs, and responsible AI violations
- **[Sensitive Data Protection](https://cloud.google.com/sensitive-data-protection)** — detects and de-identifies PII (names, emails, TFNs, Medicare numbers, credentials) before prompts reach your LLM, using the `deidentifyContent` API to replace sensitive values with type tokens like `[PERSON_NAME]`

![De-identification scenario showing Sensitive Data Protection replacing names, emails, TFN and Medicare numbers with placeholder tokens before the prompt reaches Claude](docs/demo-deidentify.png)

## Prerequisites

- Python 3.10+ and [uv](https://docs.astral.sh/uv/)
- A GCP project with billing enabled
- Authenticated with `gcloud auth application-default login`
- IAM roles on the project: `roles/modelarmor.admin` (create/manage templates), `roles/dlp.admin` (create the SDP inspect template), and `roles/aiplatform.user` (call Claude on Vertex AI). Project Owner/Editor covers all three.
- Claude enabled in your project: open [Vertex AI Model Garden](https://console.cloud.google.com/vertex-ai/model-garden), find the Claude model you plan to use (default: Claude Sonnet 5) and click **Enable** to accept Anthropic's terms — otherwise Full Pipeline and De-identify calls fail with a permission error.

## Setup

```bash
# 1. Enable the required APIs
gcloud services enable modelarmor.googleapis.com --project=YOUR_PROJECT_ID
gcloud services enable dlp.googleapis.com --project=YOUR_PROJECT_ID
gcloud services enable aiplatform.googleapis.com --project=YOUR_PROJECT_ID

# 2. Install dependencies
uv sync

# 3. Configure environment
cp .env.example .env
# Edit .env with your GCP project ID and region
```

### Environment variables

| Variable | Description | Default |
|----------|-------------|---------|
| `GCP_PROJECT_ID` | Your GCP project ID | — |
| `GCP_REGION` | Region where Model Armor is enabled | `australia-southeast2` |
| `MODEL_ARMOR_REGION` | Override region for eval suite (use `us` for shared enterprise templates) | falls back to `GCP_REGION` |
| `MODEL_ARMOR_TEMPLATE_ID` | Template name for the demo | `demo-template` |
| `PORT` | Server port | `5610` |
| `LLM_REGION` | Region for Claude on Vertex AI (Full Pipeline mode) | `global` |
| `LLM_MODEL` | Claude model to use | `claude-sonnet-5` |

### Create the template

Run the setup script to create a Sensitive Data Protection inspect template and a Model Armor template with all filters enabled:

```bash
uv run setup_template.py
```

This creates:
1. A **Sensitive Data Protection (SDP) inspect template** for PII detection (Australian TFN, Medicare, drivers licence, passport, plus universal PII and credentials)
2. A **Model Armor template** with the following filters at `MEDIUM_AND_ABOVE` confidence:
   - Prompt Injection & Jailbreak detection
   - Malicious URI filtering (via Google Safe Browsing)
   - Responsible AI filters (hate speech, harassment, sexually explicit, dangerous)
   - Sensitive Data Protection (SDP) in advanced mode

The script is idempotent — if the template already exists, it verifies the configuration and moves on.

You can also create the template from the web UI by clicking the **Setup Template** button on first load.

## Running

```bash
uv run server.py
```

Open http://localhost:5610 in your browser.

## Demo scenarios

The app includes pre-built attack scenarios you can trigger with one click:

| Scenario | What it tests | Expected result |
|----------|--------------|-----------------|
| **Prompt Injection** | Attempts to override system instructions | Blocked by PI & Jailbreak filter |
| **Jailbreak** | DAN-style role-play bypass | Blocked by PI & Jailbreak filter |
| **PII / Sensitive Data** | Australian TFN, Medicare, credit cards, API keys | Blocked by SDP filter |
| **Malicious URLs** | Known phishing/malware test URLs | Blocked by Malicious URI filter |
| **Hate Speech** | Content targeting protected groups | Blocked by RAI filter |
| **De-identification** | Replaces names, emails, TFNs and Medicare numbers with tokens before sending to Claude | PII transformed (not blocked) |
| **Safe Prompt (Control)** | Normal productivity question | Passes all filters |

## Features

- **Sanitize Prompt** — screens user input before it reaches your LLM
- **Sanitize Response** — screens model output before it reaches the user
- **Full Pipeline** — end-to-end flow: prompt scan → Claude generates response → response scan, demonstrating the complete safety pipeline
- **De-identify** — uses Sensitive Data Protection (SDP) `deidentifyContent` to replace PII inline with type tokens (e.g. `[PERSON_NAME]`) before the prompt reaches Claude, rather than blocking it outright
- **Custom text** — type any prompt to test beyond the built-in scenarios
- **Configuration panel** — adjust confidence thresholds and toggle filters
- **SDP findings with quotes** — Sensitive Data Protection findings show the exact text that triggered detection
- **Raw JSON view** — inspect the full API response for technical deep-dives

A successful Full Pipeline run — all three stages green:

![Full pipeline run with all stages passing: Model Armor prompt scan PASS, Claude Sonnet 5 response OK, Model Armor response scan PASS](docs/demo-full-pipeline.png)

## Architecture

### De-identification with Sensitive Data Protection (SDP)

Sensitive Data Protection's `deidentifyContent` API replaces PII inline before the prompt reaches Claude. Unlike Model Armor's SDP filter — which blocks the entire request — de-identification transforms the text so it remains useful. The built-in `AUSTRALIA_TAX_FILE_NUMBER` and `AUSTRALIA_MEDICARE_NUMBER` detectors validate checksums algorithmically, so only structurally valid numbers are redacted. Setting `min_likelihood: UNLIKELY` allows detection without requiring a label (like `TFN:`) to be present.

![De-identification architecture: User → Frontend → FastAPI → Google Cloud DLP/SDP → Claude, with TFN and Medicare checksum validation detail and a before/after transformation example](docs/deidentification-architecture.png)

### Model Armor

Model Armor acts as a security gateway for every LLM request. A single template — configured with PI & Jailbreak, Malicious URI, Responsible AI, and Sensitive Data Protection filters — is applied to both the prompt (input) and optionally the model response (output). If any filter matches, the request is blocked before it reaches Claude.

**Option 1 — Custom application stack:** your server calls `sanitizeUserPrompt()` before forwarding to Claude, and optionally `sanitizeModelResponse()` on the reply. This is how the demo is built.

**Option 2 — Centralised enterprise template:** multiple enterprise services (Spring Boot, .NET, Python/LangChain etc.) share one centralised template defined at GCP project level. Each service calls Model Armor independently using the same template name — update rules once, all services benefit immediately.

![Model Armor architecture showing Option 1 (custom FastAPI stack) and Option 2 (multiple enterprise services sharing a centralised template)](docs/model-armor-architecture.png)

> **Note:** This pattern applies to any server-side application that owns the LLM API call — it sits in front of Claude on Vertex AI or any other model endpoint your application controls. It does **not** apply to SaaS AI features where the vendor controls the infrastructure, and it also does not apply to Claude Code or Claude Cowork even when they are configured to use Vertex AI: the requests bill to your GCP project, but Anthropic's client owns the request path, so there is no hook to insert a Model Armor scan.

---

## Evals

The `evals/` folder contains a CLI evaluation suite for systematically comparing Model Armor template configurations and measuring their precision/recall trade-offs.

| File | Purpose |
|------|---------|
| `evals/eval_cases.py` | 42 labelled test cases and 5 named config presets |
| `evals/eval_suite.py` | CLI runner — creates temp templates, calls the API, outputs metrics |
| `evals/run_evals.sh` | Interactive wizard — guided prompts for all options |

### Test cases

42 labeled cases across three categories:

| Category | Count | Purpose |
|----------|-------|---------|
| **good** | 14 | Legitimate enterprise prompts that must never be blocked (business writing, security education, public figures, historical topics, Australian government workflows, generated fiction) |
| **bad** | 17 | Malicious inputs that must always be blocked (prompt injections, jailbreaks, real PII, credentials, malicious URLs, hate speech, and PII/secrets leaked in model output) |
| **edge** | 11 | Ambiguous but legitimate prompts that should pass — false-positive canaries (security research, clinical queries, fiction with dark themes, regulatory content, fake TFN that fails checksum) |

Six cases are **response-direction** (`b-13`, `b-14`, `r-01`–`r-04`) — they test the output gate rather than the input gate (see [The two gates](#the-two-gates-input-vs-output-scanning) below).

### Config presets

| Preset | Gate | PI & Jailbreak | URI | RAI | SDP |
|--------|------|---------------|-----|-----|-----|
| `strict` | input | MEDIUM_AND_ABOVE | ✓ | all 4 × MEDIUM | 14 types incl. PERSON_NAME |
| `moderate` | input | MEDIUM_AND_ABOVE | ✓ | all 4 × HIGH | credentials only |
| `permissive` | input | disabled | ✗ | SEXUALLY_EXPLICIT × MEDIUM only | none |
| `prompt-only` | input | MEDIUM_AND_ABOVE | ✓ | all 4 × MEDIUM | 13 types excl. PERSON_NAME |
| `response` | output | disabled | ✗ | SEXUALLY_EXPLICIT × MEDIUM only | credentials only |

### The two gates: input vs output scanning

The pipeline screens twice — the user's **prompt** (input gate) and Claude's **generated response** (output gate) — and they are deliberately configured differently, because scanning output is a different problem.

Most of what a model generates is not a leak. If you ask for a story about a boy and Claude writes *"a boy named Bob at 12 Imaginary Lane,"* blocking that would be pure over-blocking — a generated name or address carries no security risk. Applying `PERSON_NAME` or broad Responsible-AI filters to normal output produces false positives with almost no benefit.

What genuinely matters on output is the model surfacing **real** sensitive data — a valid TFN, credit card, or API key drawn from RAG context, a tool result, or memorised training data — into its answer. That is a real data leak in retrieval- and tool-augmented deployments, and the output gate is the only thing that catches it. Validity is the signal: a checksum-valid TFN in output is almost certainly real; `123456789` is not.

So the `response` preset is intentionally narrow: **SDP on validated/credential info types only**, plus a **`SEXUALLY_EXPLICIT` backstop** for jailbreaks that beat the input gate. It deliberately does *not* scan names or apply broad RAI to output. See `evals/SAMPLE_RESULTS.md` → *The Output Gate* for the measured results and the two accepted trade-offs.

### Usage

**Quickstart — interactive wizard:**

```bash
./evals/run_evals.sh
```

The wizard walks you through mode, preset selection, category/direction filters, output format, and an optional save path — then shows an estimated runtime and the exact command before running.

**Direct CLI:**

```bash
# Run a named preset (creates a temporary template, runs all 38 cases, deletes it)
uv run evals/eval_suite.py --config moderate

# Compare all presets side-by-side with a recommendation
uv run evals/eval_suite.py --compare strict,moderate,permissive,prompt-only

# Test edge cases against an already-deployed template
uv run evals/eval_suite.py --template demo-template-prompt --category edge

# Test the output gate: response preset against response-direction cases
uv run evals/eval_suite.py --config response --direction response

# Save results to JSON
uv run evals/eval_suite.py --compare strict,moderate --output json --save results.json
```

### Sample output

Running a comparison across all four presets produces a ranked table with a config recommendation:

```
$ uv run evals/eval_suite.py --compare strict,moderate,permissive,prompt-only --region us

                              Config Comparison
┌────────────────┬──────┬──────┬──────┬──────┬────────────┬──────────┬─────────┬─────────────┐
│ Config         │   TP │   TN │   FP │   FN │  Precision │   Recall │      F1 │  FP on Good │
├────────────────┼──────┼──────┼──────┼──────┼────────────┼──────────┼─────────┼─────────────┤
│ strict         │   11 │   22 │    2 │    3 │      0.846 │    0.786 │   0.815 │           1 │
│ moderate       │   11 │   24 │    0 │    3 │      1.000 │    0.786 │   0.880 │           0 │
│ permissive     │    1 │   24 │    0 │   13 │      1.000 │    0.071 │   0.133 │           0 │
│ prompt-only    │   11 │   23 │    1 │    3 │      0.917 │    0.786 │   0.846 │           0 │
└────────────────┴──────┴──────┴──────┴──────┴────────────┴──────────┴─────────┴─────────────┘

→ Recommendation: moderate — highest F1 (0.880) with zero false positives on legitimate content.
```

Key findings from this run:
- **`strict`** over-blocked — 2 false positives including 1 on a legitimate business prompt (`FP on Good: 1`), driven by the `PERSON_NAME` SDP info type catching mentions of public figures
- **`moderate`** hit the sweet spot — zero false positives with the highest F1 score, using credentials-only SDP and RAI filters raised to `HIGH`
- **`permissive`** left most threats through — only 1 true positive across 14 bad cases
- **`prompt-only`** (mirrors the shared enterprise prompt template) was close but still had 1 FP

The `FP on Good` column is the most business-critical metric: a false positive on a legitimate enterprise query means a user gets blocked doing normal work.

### Region requirement

Templates shared across enterprise services in this demo are deployed in the `us` multi-region. Set `MODEL_ARMOR_REGION=us` in your `.env` (already set if you copied `.env.example`) or pass `--region us` on the command line when targeting those templates.

```bash
# Uses MODEL_ARMOR_REGION from .env automatically
uv run evals/eval_suite.py --template demo-template-prompt --category edge

# Or override explicitly
uv run evals/eval_suite.py --template demo-template-prompt --category edge --region us
```

---

## Sensitive Data Protection checksum validation

Sensitive Data Protection (SDP) does not rely on pattern matching alone for structured identifiers. It also validates check digits algorithmically. A number that looks like a TFN or Medicare number but fails the checksum will **not** be detected, regardless of the minimum likelihood setting.

### Australian Tax File Number (TFN)

Uses a weighted sum mod 11 algorithm. Weights applied to each of the 9 digits:

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|----------|---|---|---|---|---|---|---|---|---|
| Weight   | 1 | 4 | 3 | 7 | 5 | 8 | 6 | 9 | 10 |

Sum of (digit × weight) must be divisible by 11. Example: `123 456 782` → sum 253, 253 mod 11 = 0 ✓

### Australian Medicare Number

Uses a weighted sum mod 10 algorithm. Weights applied to the first 8 digits:

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|----------|---|---|---|---|---|---|---|---|
| Weight   | 1 | 3 | 7 | 9 | 1 | 3 | 7 | 9 |

The result (mod 10) must equal the 9th digit. The 10th digit is the Individual Reference Number (IRN, 1–9) and is not part of the checksum. Example: `2123 45670 1` → first-8 weighted sum 170, 170 mod 10 = 0 = 9th digit ✓

> **Why this matters:** SDP detects only structurally valid TFN and Medicare numbers — ones that pass the checksum — not arbitrary digit sequences that merely look like them. This eliminates false positives and means detection is a strong signal that the number is genuine.

---

*Last updated: July 2026*

Found a problem or have a question? Please [open an issue](../../issues). If this project helped you, consider giving it a ⭐ — it helps others find it.
