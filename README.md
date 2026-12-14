# med-extract-demo

Extract medications from medical-record PDFs (typed and scanned) into structured data, with a **page citation and a verbatim evidence quote for every fact**, and a check that the quote really is on that page.

> **All data in this repository is synthetic.** Every patient, prescriber, date and value is made up (names like "Testa Mockwell" and "Dr. Alan Placeholder"). No real patient data was used. This is a portfolio demo, not a medical device, and its output must not be used for clinical decisions.

## Problem

Medication lists are buried in PDFs: typed med lists, progress notes, tables, two-column layouts, and scans. Pulling them out by hand is slow, and automated extraction fails in ways that matter clinically: a dose picked up from a lab value, a discontinued drug reported as active, a start date that was never written. A model can also state a fact confidently with nothing in the record to support it.

This project extracts medications into a fixed schema and makes every fact checkable:

```json
{
  "medication": "lisinopril",
  "dose": "20 mg",
  "frequency": "once daily",
  "frequency_raw": "daily",
  "start_date": "2024-01-09",
  "prescriber": "Dr. Alan Placeholder",
  "status": "active",
  "page": 1,
  "evidence": "Lisinopril 20 mg PO daily - started 2024-01-09 - Prescriber: Dr. Alan Placeholder",
  "needs_review": false
}
```

## Approach

```
                  ┌────────────────────┐
  record.pdf ───► │  pdf_loader        │  text layer via PyMuPDF
                  │                    │  near-empty page? ──► OCR: Tesseract, or Claude vision
                  └─────────┬──────────┘
                            │ pages as text: <page n="1">…</page>
                  ┌─────────▼──────────┐
                  │  extractor         │  Claude + tool call ──► schema-shaped JSON
                  │                    │  rules: only what is written, null if missing
                  └─────────┬──────────┘
                            │ medications (page + evidence quote each)
                  ┌─────────▼──────────┐
                  │  normalize         │  frequency "q8h PRN" ──► "every 8 hours as needed"
                  │                    │  dates ──► YYYY-MM-DD, or null if invalid/ambiguous
                  └─────────┬──────────┘
                  ┌─────────▼──────────┐
                  │  grounding         │  is the quote really on the cited page?
                  │                    │  no ──► needs_review = true
                  └─────────┬──────────┘
                            ▼
              output/<case>.json   output/<case>.csv   (+ tokens, cost, latency)
```

`python -m medextract eval` then scores the outputs against ground-truth labels in `data/labels/`.

## Setup

Requires Python 3.11+.

```bash
python3.11 -m venv .venv          # any 3.11+ interpreter works
source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env              # then put your ANTHROPIC_API_KEY in .env (git-ignored)
```

**OCR for scanned pages** (optional). Install the Tesseract binary:

```bash
brew install tesseract            # macOS
sudo apt-get install tesseract-ocr   # Debian / Ubuntu
```

Without Tesseract, scanned pages are sent to Claude vision instead. Typed PDFs need neither.

## Run

```bash
# Regenerate the 3 synthetic cases and their labels (already committed)
python scripts/make_cases.py

# Extract one or more PDFs -> output/case1.json and output/case1.csv, and print the cost
python -m medextract run data/cases/case1.pdf
python -m medextract run data/cases/case2.pdf --ocr vision --model claude-haiku-5-5

# Score two models on every labelled case -> output/<model>/… and output/eval_report.md
python -m medextract eval --models claude-sonnet-5-5 claude-haiku-5-5
python -m medextract eval --reuse      # re-score saved outputs, no API calls
```

| Option | Meaning |
|---|---|
| `--ocr auto\|tesseract\|vision` | How scanned pages are read. `auto` uses Tesseract if installed, else Claude vision. |
| `--model` | Model ID. Defaults to the `MODEL` env var, then `claude-sonnet-5-5`. |
| `--out-dir` | Where outputs go (default `output/`). |

The CLI prints counts, tokens, cost and latency only. It never prints record text.

**Cost.** Token counts are recorded per case, and prices per million tokens live in [config/pricing.yaml](config/pricing.yaml). **Verify those prices on the [official pricing page](https://platform.claude.com/docs/en/about-claude/pricing) before relying on them.** A model with no entry is still run, and its cost shows as `n/a`.

## Review screen

A small Streamlit app for checking extractions against the source page:

```bash
python -m streamlit run review_app.py      # reads output/ (or $MEDEXTRACT_OUTPUT_DIR)
```

- **Pick a case** in the sidebar (for example `claude-haiku-5-5 / case2`). The PDF page is on the left and the extracted fields are on the right.
- **Click a row** to jump to its cited page. The evidence quote is highlighted on the page image, with a magnified close-up of it above, and the page stays in view while you scroll the rows. A quote that fails the grounding check is *not* highlighted on a similar-looking line; the screen tells you it wasn't found.
- **Edit any field** except the evidence quote, which stays verbatim and read-only. Invalid values (for example a date that isn't `YYYY-MM-DD`) are refused with a message.
- **Accept or Reject** each row. Rejected rows stay in the export, marked as rejected, so nothing silently disappears.
- **Export** the corrected JSON (every row with its decision, who decided, and whether it was edited) and an **audit log** of every edit and decision: who, what changed (old → new) and when (UTC).
- Scanned pages are highlighted using Tesseract word positions, so Tesseract must be installed for that. Without it the page still shows, just without a highlight.

For example, in the scanned case the tramadol row reads `g6h PRN` and `as needed`. Click it and the close-up of the quote on the page image shows what a person would see: the scan says `q6h`. They can fix it, and the correction goes in the audit log.

**Demo video** (78 s, with captions): [docs/demo.mp4](docs/demo.mp4) walks through exactly that flow: open the scanned case, click the flagged tramadol row, see the close-up, correct the frequency, accept it, try an invalid date, and read the audit log.

[![Click a row: the page jumps to it and the quote is highlighted, with a close-up showing the scan says q6h](docs/screenshots/02-scanned-closeup.png)](docs/demo.mp4)

| Typed record: the quote highlighted on its page | Invalid values are refused |
|---|---|
| ![Review screen on a typed record](docs/screenshots/01-review-overview.png) | ![An ambiguous date is refused](docs/screenshots/03-invalid-edit-refused.png) |

![Audit log: who changed what, old to new, and when](docs/screenshots/04-audit-log.png)

The screenshots and video were recorded from the real app on the committed synthetic outputs. To regenerate them, install the two extra recording tools (they are not needed to use the app) and run the script:

```bash
pip install playwright imageio-ffmpeg && python -m playwright install ffmpeg   # needs Chrome installed
python scripts/record_demo.py       # rewrites docs/screenshots/*.png and docs/demo.mp4
```

**Limits of the screen.** The reviewer name is typed in, not authenticated, so the audit log shows who *claimed* to make each change. Review state lives in the browser session and is lost on refresh, so download the exports when you are done. It is a single-user local tool, not a multi-user service.

## Tests

```bash
python -m pytest
```

192 tests, all offline: **no API key and no network needed**. They cover frequency normalization, date parsing, the grounding check, schema validation, eval scoring, the request sent for each model type, the PDF loader, cost maths, the CLI, an end-to-end run on a mocked LLM response (`tests/fixtures/case1_llm_response.json`, hand-written with four deliberate flaws the pipeline must handle), and the review screen (its logic, plus the real Streamlit script run headlessly with Streamlit's `AppTest`). A few tests run real Tesseract on the scanned case and are skipped if Tesseract isn't installed.

## Results

Both models were run **once** on the 3 synthetic cases (20 labelled medications). Full tables: [output/eval_report.md](output/eval_report.md). Raw outputs: `output/<model>/`.

| Model | Precision | Recall | F1 | Mean field accuracy | Flagged | Silent errors | Total cost | Total latency |
|---|---|---|---|---|---|---|---|---|
| claude-sonnet-5-5 | 100% | 100% | 100% | 99% | 0 | 1 | $0.0461 | 19.8s |
| claude-haiku-5-5 | 100% | 100% | 100% | 99% | 1 | 0 | $0.0032 | 20.7s |

Per case (cost / latency):

| Case | Kind | claude-sonnet-5-5 | claude-haiku-5-5 | Frequency accuracy (both) |
|---|---|---|---|---|
| case1 | typed | $0.0168 / 5.8s | $0.0008 / 4.0s | 100% |
| case2 | scanned (Tesseract) | $0.0145 / 8.5s | $0.0011 / 9.3s | 83% |
| case3 | two columns, table, narrative | $0.0148 / 5.4s | $0.0013 / 7.3s | 100% |

**What the numbers say**

- On this set both models found all 20 medications and got every field right except one: the tramadol frequency in the scanned case. Haiku cost about 14× less here, with similar latency.
- That one miss is an OCR error, not a model error. Tesseract read `q6h` as `g6h`. Both models refused to guess "every 6 hours" and returned `as needed`, which is the no-guessing rule working. Haiku flagged the entry for review (its quote matched the OCR text, so this was the model's own `needs_review`). Sonnet did not flag it, so it counts as a **silent error**.
- In an ad-hoc single run (Haiku, case2, `--ocr vision`, not in the table above) all 6 medications were correct including `q6h`. It used 17,288 input tokens and cost $0.0027, versus $0.0011 with Tesseract.

**Honest caveats**

- 20 medications from 3 synthetic documents, one run per model, with labels I wrote alongside the documents. This is a demo, not a benchmark. Matching scores do not show the models are equivalent, and they will not carry over to real records.
- Claude 5.5 models don't accept `temperature` (see below), so runs are not deterministic and results can change between runs.
- **The eval was changed after I saw the first results.** The first scoring gave F1 of 95% for both models because they returned `Albuterol inhaler` as written, while the label said `albuterol`. I made name matching ignore dose-form words ("inhaler", "tablet", ...) and re-scored the same saved outputs, with no re-run. The tramadol miss was deliberately left in.
- In these live runs no model quote failed the grounding check, so the check's behaviour is demonstrated by tests (including tampered quotes), not by a real failure.

## Design choices

**Page citations and evidence quotes.** Every medication carries the page it was found on and a verbatim quote from that page. A reviewer can jump straight to the source instead of trusting the extraction. Page text is sent to the model as `<page n="X">…</page>` so it can cite page numbers.

**Grounding check** ([medextract/grounding.py](medextract/grounding.py)). Models can misquote, cite the wrong page, or invent a plausible line, so each quote is checked against the text of the page it cites:

1. Normalize both sides (case, whitespace, line breaks, curly quotes and dashes). An exact substring match passes.
2. Otherwise, a fuzzy match (`rapidfuzz`, similarity ≥ 0.85) tolerates OCR noise, such as `Prescrlber`.
3. **A fuzzy match must still contain every number in the quote.** A quote that says `20 mg` against a page that says `10 mg` is over 90% similar, so plain fuzzy matching would accept it. The number check rejects it.
4. If a check fails, the entry gets `needs_review = true`. Quotes under 8 characters and citations of a page that doesn't exist also fail. A flag already set is never cleared.

**Human review flag.** `needs_review` is set when grounding fails, when a date is unparseable or ambiguous, or when the model itself says the text is unclear. The eval reports how many wrong entries were flagged and how many were **silent errors** (wrong and not flagged), because those are the ones a reviewer would never see.

**No guessing.** Every field except `needs_review` is required, so a missing value must be an explicit `null`. The prompt says to extract only what is written. All-numeric dates such as `03/04/2023` are ambiguous between US and European order, so they become `null` and the entry is flagged. A frequency the normalizer doesn't recognise is left as written, not mapped to something plausible. The eval counts a value predicted where the label says `null` as wrong.

**Deterministic normalization.** `frequency` is derived from `frequency_raw` in code ([medextract/normalize.py](medextract/normalize.py): BID → twice daily, `q4h PRN` → every 4 hours as needed, QHS → at bedtime), so equal input always gives equal output and the rules can be unit tested. The model's own value is kept only when the abbreviation isn't recognised.

**Model-specific requests.** Claude 5.5 models return HTTP 400 for `temperature` and for forced `tool_choice`. They are sent `tool_choice: auto` with a strict tool schema instead. Other models get `temperature: 0` and a forced tool call. An unlisted model that gets a 400 is retried once in the restricted mode.

## Decisions where the brief was ambiguous

I chose the simpler option each time:

- **Vision OCR** transcribes each scanned page to text with Claude, then runs the same pipeline as every other page. Grounding then compares quotes to that transcription, so it catches inconsistencies between the OCR step and the extraction step. It cannot catch an error in the transcription itself.
- **Brand vs generic.** When both are written ("Coumadin (warfarin)") the generic name is used. When only a brand is written ("Lasix"), it is kept as written. The eval maps the four brands in the synthetic data to generics.
- **One request per document.** Records are small here. Longer ones would need chunking.
- **Table evidence** is the row's cells joined by spaces, because PDF extraction returns cells that way.
- **Review screen.** The evidence quote is read-only so it always shows what the record says, every other field is editable, and rejected rows are kept in the export rather than dropped. The review "who" is a typed name.
- **Model IDs** (`claude-sonnet-5-5`, `claude-haiku-5-5`) were checked against the official model list.
- **Eval layout.** `run` writes to `output/`. `eval` writes `output/<model>/` so two models don't overwrite each other.
- **Python.** The code needs 3.11+. I developed on 3.12.

## Limitations

- **Tiny, synthetic, single-run evaluation** (see caveats above).
- **Layout handling is basic.** Text comes from PyMuPDF in the PDF's own order. Tables arrive one cell per line and two-column pages depend on how the PDF was built. There is no table- or column-aware parsing.
- **OCR errors lose information silently.** Tesseract misreading `q6h` was the only miss here. Vision OCR read it correctly but cost about 2.5× more on Haiku in one run, and no OCR is tried on handwriting.
- **Grounding checks the quote, not the claim.** It proves the quote is on the page. It does not check that the extracted dose or frequency actually appears in that quote.
- **Whole document in one request**, with no cross-page de-duplication other than the prompt's instruction.
- **Evaluation matching is simple.** Brand names come from a four-entry map. Real use would need a drug vocabulary such as RxNorm.
- **English, typed or scanned print only.** Dates must be convertible to a single unambiguous day.
- **Not clinically validated.** Status, prescriber and start date depend on how the model reads the text.

## What I would add for production with real PHI

This demo only ever touches synthetic data. Handling real patient records would need at least:

- **Legal and vendor:** a signed BAA with the model provider, and an API account configured for no training on inputs and minimal or zero data retention. Review sub-processors.
- **Encryption** in transit (TLS everywhere) and at rest (the source PDFs, extracted outputs, rendered page images and caches), with managed keys. This demo writes outputs as plain files.
- **Role-based access** with least privilege, so people see only the records they are authorised for. Reviewers, administrators and the service itself get separate roles.
- **Audit logs:** who viewed or changed which record and when, including every reviewer edit and accept/reject, stored append-only. The demo's review screen already logs edits and decisions, but the reviewer is a typed name held in the browser session, so production needs real authentication and server-side, tamper-evident storage.
- **PHI never in logs.** The CLI here prints only counts, tokens and cost, and errors avoid echoing record text (a test checks this). Production also needs the same discipline in tracing, error reporting and any third-party monitoring.
- **Secrets management** instead of a `.env` file, plus retention and deletion policies for stored records.
- **Mandatory human review** before data enters a clinical system, along with ongoing accuracy monitoring on real data and a measured error budget, since 100% on this demo says nothing about production.

## Project layout

```
medextract/
  pdf_loader.py   per-page text; OCR for scanned pages (Tesseract or Claude vision)
  extractor.py    Claude tool call, prompt, request handling, post-processing
  grounding.py    evidence-vs-page check
  normalize.py    frequency and date normalization
  schema.py       pydantic models
  eval.py         scoring and the markdown report
  review.py       review-screen logic: edits, audit log, export, finding a quote on the page
  cost.py         token usage and cost
  pipeline.py     run one PDF and write JSON/CSV
  cli.py          python -m medextract run | eval
review_app.py         Streamlit review screen
config/pricing.yaml   prices per million tokens (verify them!)
data/cases/           3 synthetic PDFs
data/labels/          ground truth for each case
scripts/make_cases.py generates the cases and labels
scripts/record_demo.py records the screenshots and demo video of the review screen
docs/                 screenshots and demo.mp4 (synthetic data only)
output/               sample outputs and eval_report.md (synthetic data only)
tests/                offline tests
```
