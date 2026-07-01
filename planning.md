# Provenance Guard: Planning Document

> Written before any implementation code.
> Updated before starting the Ensemble Detection stretch feature.

---

## Architecture Narrative

A piece of text enters the system via a POST /submit request carrying a `text` field and a
`creator_id`. The submission endpoint immediately generates a unique `content_id`, then passes
the raw text to two independent detection signals running in sequence. Signal 1 (LLM-based)
sends the text to Groq's llama-3.3-70b-versatile model with a structured prompt that asks it to
assess AI authorship probability; it returns a float 0–1. Signal 2 (stylometric heuristics)
computes three measurable properties of the text in pure Python — sentence-length variance,
type-token ratio, and punctuation density — and normalizes them into a single 0–1 score. The
confidence scorer combines both signal outputs into a single weighted score, which is then mapped
to one of three transparency label variants. The full result — content ID, attribution, confidence,
label text, and both raw signal scores — is written to the audit log and returned in the JSON
response.

An appeal enters via POST /appeal with a `content_id` and `creator_reasoning`. The endpoint looks
up the existing log entry for that content ID, appends the appeal reasoning, updates the status to
"under_review," and returns a confirmation. The appeal is not re-classified automatically — it is
queued for human review.

---

## Architecture

```
SUBMISSION FLOW
───────────────
POST /submit
  │
  ├─▶ generate content_id (UUID)
  │
  ├─▶ [Signal 1] LLM classification
  │     Groq llama-3.3-70b-versatile
  │     Input: raw text
  │     Output: llm_score (0.0–1.0)
  │
  ├─▶ [Signal 2] Stylometric heuristics
  │     sentence_length_variance
  │     type_token_ratio
  │     punctuation_density
  │     Input: raw text
  │     Output: style_score (0.0–1.0)
  │
  ├─▶ Confidence scorer
  │     combined = 0.6 * llm_score + 0.4 * style_score
  │     Output: confidence (0.0–1.0)
  │
  ├─▶ Label generator
  │     confidence > 0.65  →  "Likely AI-generated"  label
  │     confidence < 0.35  →  "Likely human-written"  label
  │     else               →  "Uncertain authorship"  label
  │
  ├─▶ Audit log (append entry)
  │
  └─▶ JSON response
        {content_id, attribution, confidence, label, llm_score, style_score}


APPEAL FLOW
───────────
POST /appeal
  │
  ├─▶ look up content_id in audit log
  ├─▶ update status → "under_review"
  ├─▶ append appeal_reasoning to log entry
  └─▶ JSON response  {content_id, status, message}
```

---

## Detection Signals

### Signal 1 — LLM Classification (Groq)

**What it measures:** Holistic semantic and stylistic coherence as perceived by a large language
model. The model has seen enormous amounts of both human and AI text and can recognize patterns
in argumentation structure, hedging language, vocabulary selection, and narrative flow that
differ between the two.

**Output format:** A JSON object from the model containing a single float `ai_probability` in
[0.0, 1.0], where 1.0 means "highly confident this is AI-generated."

**Why it differs between human and AI writing:** LLMs tend to produce text with consistent
formality, smooth transitions, and balanced sentence cadence. Human writing varies more in tone,
makes unexpected leaps, uses colloquialisms unevenly, and often contains minor errors or
idiosyncrasy. The LLM classifier catches these holistic differences.

**Blind spot:** A human who writes formally (academic, technical, non-native English speaker
using careful grammar) can score high. A conversational AI prompted to "write casually" can
score low. The signal cannot distinguish intent.

---

### Signal 2 — Stylometric Heuristics (Pure Python)

**What it measures:** Three structural statistics computed directly on the text:

1. **Sentence-length variance** — standard deviation of word counts per sentence, normalized to
   [0, 1]. AI text tends to produce sentences of similar length (low variance). High human
   variance → lower AI score. Formula: `1 - min(stdev / 20, 1)` where stdev is the raw SD.

2. **Type-token ratio (TTR)** — unique words / total words, normalized. AI text clusters in
   the 0.55–0.75 band (not too repetitive, not too varied). Human text is more bimodal — short
   texts hit very high TTR, long texts drift lower. We score distance from the AI sweet spot:
   a TTR far from 0.65 (in either direction) nudges the score toward human.
   Formula: `1 - min(abs(ttr - 0.65) / 0.35, 1)` — capped at 1.

3. **Punctuation density** — (commas + semicolons + em-dashes) / total words. AI text tends to
   have moderate, consistent punctuation. We flag the extremes as less likely AI.

**Combined style_score:** Simple average of the three sub-scores.

**Output format:** A single float `style_score` in [0.0, 1.0], where 1.0 means "structural
statistics resemble AI text."

**Blind spot:** This signal is easily fooled by content type. Listicles (short uniform bullets)
look structurally like AI. Stream-of-consciousness human prose looks structurally human. A
technical document formatted as numbered steps will always score high regardless of origin.

---

## Uncertainty Representation

**What a score of 0.6 means:** The system leans toward AI-generated but is not confident enough
to assert it. The user sees the "Uncertain authorship" label, which explicitly acknowledges the
system's indecision and invites appeal.

**Mapping raw signal outputs to a calibrated score:**

```
combined = 0.6 * llm_score + 0.4 * style_score
```

The LLM signal gets more weight (60%) because it captures semantic properties the stylometric
signal misses. The stylometric signal provides an independent check that can override a confident
LLM when the structural statistics strongly disagree.

**Label thresholds:**

| Score range    | Attribution   | Label variant          |
|----------------|---------------|------------------------|
| 0.0 – 0.34     | likely_human  | High-confidence human  |
| 0.35 – 0.65    | uncertain     | Uncertain authorship   |
| 0.66 – 1.0     | likely_ai     | High-confidence AI     |

These thresholds reflect the asymmetry noted in the spec: a false positive (labeling a human's
work as AI) is worse than a false negative. The uncertain band is intentionally wide (0.35–0.65)
so the system only asserts AI/human attribution when it has real signal.

---

## Transparency Label Design

All three variants must communicate the result in plain language to a non-technical reader.

**High-confidence AI** (score > 0.65):

> "Our system found strong indicators that this content was generated by an AI tool, based on
> analysis of writing style and structure (confidence: {score}%). If you are the creator of this
> work and believe this is incorrect, you can submit an appeal below."

**High-confidence Human** (score < 0.35):

> "Our analysis found strong indicators that this content was written by a person, not an AI tool
> (confidence: {score}%). Attribution: human author."

**Uncertain** (score 0.35–0.65):

> "Our system could not determine with confidence whether this content was written by a human or
> an AI tool (confidence score: {score}%). Authorship is unclear. If you are the creator, you may
> submit an appeal to provide context that could help resolve the classification."

In all three variants, `{score}` is the percentage representation of the human-confidence (i.e.,
`(1 - combined_score) * 100` for human, `combined_score * 100` for AI, or the closer end for
uncertain).

---

## Appeals Workflow

**Who can submit:** Any `creator_id` that received a `content_id` from a prior /submit response.

**What they provide:**
- `content_id`: the ID from the original submission
- `creator_reasoning`: free-text explanation (required, 10–1000 characters)

**What the system does on appeal:**
1. Looks up the original audit log entry by `content_id`.
2. Updates the entry's `status` field from `"classified"` to `"under_review"`.
3. Appends `appeal_reasoning` and `appeal_timestamp` to the log entry.
4. Returns a confirmation JSON with the updated status.

**What a human reviewer would see in the appeal queue:**
A GET /log query showing entries with `status: "under_review"`, each containing the original
attribution, confidence score, both signal scores, the creator's reasoning, and the timestamp
of the appeal. No automated re-classification is performed.

---

## Anticipated Edge Cases

1. **Formal academic or legal writing by a human:** Dense, uniform sentence structure and
   elevated vocabulary will push the stylometric signal high, and the LLM may also assess it
   as AI-like due to formal register. A professor's grant proposal could score 0.7+ and receive
   an "AI-generated" label despite being entirely human-written. The appeals workflow is the
   primary mitigation.

2. **Very short texts (under 30 words):** Both signals degrade on short inputs. The stylometric
   signal's sentence-length variance is undefined or meaningless with 1–2 sentences. The LLM
   has insufficient context. Short poems, single-sentence captions, and titles will likely land
   in the uncertain band regardless of origin.

3. **Non-native English writers:** Careful, grammatically consistent writing by a non-native
   speaker (using standard grammar to compensate for uncertainty) resembles AI-generated text
   structurally. This is the false-positive case the spec explicitly flags. Our uncertain band
   helps, but a highly confident false positive is possible.

---

## AI Tool Plan

**M3 (Submission endpoint + first signal):**
- Sections to provide: Detection signals (Signal 1) + Architecture diagram
- What to ask for: Flask app skeleton with POST /submit route stub + the `classify_with_llm()`
  function that calls Groq and returns `llm_score`
- How to verify: Call `classify_with_llm()` directly with the 4 test inputs from M4. Confirm
  the score is a float in [0, 1] and that AI-generated inputs score noticeably higher than
  the human-written input.

**M4 (Second signal + confidence scoring):**
- Sections to provide: Detection signals (Signal 2) + Uncertainty representation + Architecture
- What to ask for: `compute_style_score()` function + `combine_scores()` function matching the
  60/40 weighting spec
- What to check: Run all 4 test inputs. Do scores span the full range (not all clustered near
  0.5)? Do the two signals agree on the obvious AI/human cases?

**M5 (Production layer):**
- Sections to provide: Transparency label variants + Appeals workflow + Architecture
- What to ask for: `generate_label()` function + POST /appeal endpoint
- How to verify: Manually craft submissions that produce each of the 3 score ranges. Confirm
  all three label variants are reachable. Submit an appeal with a known content_id and verify
  GET /log shows status "under_review".

---

## Stretch: Ensemble Detection

**What:** Add a third detection signal — AI phrase frequency — and update the confidence
scoring to a documented 3-signal weighted ensemble.

**Signal 3 — AI Phrase Frequency:**
Count occurrences of phrases disproportionately common in LLM outputs (e.g., "it is important
to note," "furthermore," "stakeholders," "transformative," "paradigm shift"). Normalize by
word count: ≥3 hits per 100 words → score of 1.0. Pure Python, no external libraries.

**Why it's a distinct third signal:**
- Signal 1 (LLM) captures semantics holistically.
- Signal 2 (stylometric) captures structural uniformity statistically.
- Signal 3 (phrase) captures lexical tells — specific vocabulary choices, not holistic style
  or sentence structure. A text can have high sentence-length variance (human-like structure)
  and low LLM confidence while still being littered with AI-associated vocabulary patterns.

**Updated ensemble weighting:**
```
confidence = 0.55 × llm_score + 0.25 × style_score + 0.20 × phrase_score
```

**Conflict resolution approach:** Weight-based. The LLM retains majority influence. When
Signal 3 strongly disagrees with Signals 1 and 2, its 20% weight pulls the score slightly
toward the center but cannot override the other two. This prevents the phrase list from
false-positiving on legitimate corporate or academic writing where a few hedging phrases
appear naturally.

**What to verify before implementing:** Run the 4 test inputs through the phrase scorer
standalone. Confirm: (a) the AI-generated paragraph hits several phrases, (b) the casual
human text hits zero, (c) the borderline formal writing hits at most 1–2 but not enough to
push an otherwise uncertain score over the threshold on its own.

