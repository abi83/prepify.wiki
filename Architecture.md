# Architecture

## Stack

| Concern | Solution |
|---|---|
| Frontend | React 18 + Vite (TypeScript, SPA) |
| Auth | Supabase (Google OAuth) |
| Database | Supabase Postgres + Row Level Security |
| OCR | Tesseract.js (WASM, runs entirely in-browser) |
| LLM | OpenAI API — BYOK (key stored in localStorage) |
| Styling | CSS Modules |

---

## Agent Pipeline

Every upload triggers a multi-stage pipeline. All LLM calls go directly from the browser to OpenAI using the user's API key.

### Stage 1 — Concept extraction

Raw OCR text is split into overlapping chunks (`CHUNK_SIZE = 15 000` chars, `CHUNK_OVERLAP = 1 000`).
Each chunk is sent to **ConceptExtractor** in parallel — one LLM call per chunk.

If there is more than one chunk, **ConceptMerger** runs a single follow-up call to deduplicate and merge the concept lists across chunks. Single-chunk runs skip this step.

### Stage 2 — Question generation (concurrent)

**PrepNamer** fires in parallel with question generation — it names the prep from the concept list and saves the title as soon as it finishes, even if the pipeline is later cancelled.

For each question slot, a **Builder** runs followed immediately by a **QuestionReviewer** — no synchronization barrier between slots. Up to 5 slots run concurrently (`CONCURRENCY = 5`).

Five builder types:
- `FlashcardBuilder`
- `SingleChoiceBuilder`
- `MultipleChoiceBuilder`
- `FillTheGapBuilder`
- `SortingBuilder`

If the reviewer rejects a question, the builder retries once. A second failure leaves the slot empty; it is skipped on final assembly but retried on the next run (see crash recovery below).

### Pipeline diagram

```
raw text
   │
   ├─ chunk 1 ──► ConceptExtractor ─┐
   ├─ chunk 2 ──► ConceptExtractor ─┤
   └─ chunk N ──► ConceptExtractor ─┘
                                    │
                             ConceptMerger  (skipped on single chunk)
                                    │
                    ┌───────────────┴──────────────┐
                    ▼                               ▼
              PrepNamer                  QuestionBuilders × N
           (fires in parallel)          (5 types, concurrent)
                    │                               │
                 title saved                 QuestionReviewer
                                      (retries once on rejection)
                                               │
                                          Supabase
                                  (questions + title persisted)
```

---

## Crash Recovery

Pipeline state is checkpointed to Supabase after each completed step:
- Concepts saved after Stage 1
- Each question slot saved as it completes

On resume, completed slots are loaded from the database and skipped — only missing slots are re-generated. The run record is deleted only once all slots are filled.

This means a network drop or browser close mid-pipeline does not lose work.

---

## Data Model

### preps
| column | type | notes |
|---|---|---|
| id | uuid | PK |
| user_id | uuid | FK → auth.users |
| title | text | LLM-named |
| raw_text | text | OCR output |
| created_at | timestamptz | |

### questions
| column | type | notes |
|---|---|---|
| id | uuid | PK |
| prep_id | uuid | FK → preps |
| type | text | `flashcard` · `single_choice` · `multiple_choice` · `fill_the_gap` · `sorting` |
| content | jsonb | shape varies by type (see below) |
| created_at | timestamptz | |

Content shapes:
```jsonc
// flashcard
{ "front": "...", "back": "..." }

// single_choice / multiple_choice
{ "question": "...", "options": ["A", "B", "C", "D"], "answer": ["B"] }

// fill_the_gap
{ "sentence": "The ___ is ...", "answer": "term" }

// sorting
{ "prompt": "Order these steps:", "items": ["step 1", "step 2", "step 3"] }
```

### attempts
| column | type | notes |
|---|---|---|
| id | uuid | PK |
| prep_id | uuid | FK → preps |
| user_id | uuid | FK → auth.users |
| mode | text | `quiz` · `test` |
| score | int | correct answers |
| total | int | total questions |
| created_at | timestamptz | |

All tables are protected by Row Level Security — users can only access their own rows.

---

## Key Routing

```
Browser → OpenAI API  (user's key, stored in localStorage)
```

The key never touches any server. There is no backend proxy.

---

## Text Limits

| Limit | Value | Behaviour |
|---|---|---|
| `BYOK_TEXT_HARD_LIMIT` | 100 000 chars | UI prompts confirmation before truncating |
| `CHUNK_SIZE` | 15 000 chars | ConceptExtractor input per chunk |
| `CHUNK_OVERLAP` | 1 000 chars | Overlap to avoid splitting concepts at boundaries |
