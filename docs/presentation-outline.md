# PriorAuth Intelligence: presentation outline

Ten slides for a talk of about 12 minutes, including the 3-minute demo video. Numbers come from
[evaluation.md](evaluation.md) (dev split). Each slide lists its title (the message), what goes on
it, and the speaker notes.

Visual direction: a teal primary colour (the app's theme), white content slides, and dark title
and closing slides. Use one motif throughout: icons in teal circles. No bullets-only slides.

---

## 1. PriorAuth Intelligence: prior-auth packets ready for review in about a second

- **On slide:** project name, the one-line pitch, team names, date (19 Dec 2026).
  Small footer: "Synthetic data. Administrative support only."
- **Visual:** the app's review screen screenshot on the right half.
- **Notes:** Staff spend a long time gathering documents and checking a payer policy before they
  can send a prior-authorization request. We built a multi-agent system that prepares the packet
  for one common request, a lumbar spine MRI, and leaves every decision to a person.

## 2. Prior authorization is slow, manual and often returned

- **On slide:** three icon cards:
  - **Scattered documents:** orders, notes, therapy records and insurance cards arrive as PDFs,
    Word files and faxes.
  - **Dense policy:** CRHP-RAD-014 has 7 criteria and 24 clauses.
  - **Returns:** a missing document or weak evidence sends the request back.
- **Visual:** icon cards (files, book, return arrow).
- **Notes:** All data and the payer are fictional (Cedar Ridge Health Plan), but the workflow
  mirrors the real one.

## 3. What it does, and what it never does

- **On slide:** two columns.
  - **Does:** reads documents and cites every fact to a line; checks C1–C7; finds missing
    documents; scores return risk; drafts a cited cover letter; answers reviewer questions with
    citations.
  - **Never:** diagnoses; decides medical necessity; sends anything to a payer; saves a packet
    without a person approving it.
- **Visual:** check icons on the left, stop icons on the right.
- **Notes:** These four "never" rules are safety invariants in the code and are tested.

## 4. Architecture: agents around a deterministic rules engine

- **On slide:** pipeline diagram:
  Intake (OCR, classifier, rules + optional Gemini) → Policy search (BM25 + embeddings) →
  **Rules engine C1–C7** → Return-risk model (XGBoost + SHAP) → Packet drafter → QA check →
  **Reviewer approval gate** → Saved packet (PDF).
- **Stack line:** LangGraph · FastAPI · Next.js · Gemini · LangSmith tracing · Docker · Vercel.
- **Visual:** a left-to-right flow with the rules engine and the approval gate highlighted.
- **Notes:** The LLM never sets a criterion status. Statuses come only from the rules engine, so
  the result is explainable and repeatable. The graph pauses at the approval gate. Only an
  "approved" decision reaches the save step.

## 5. Course modules covered

- **On slide:** grid of module tiles mapping each course module to where it appears
  (for example: ML model, return risk with XGBoost vs logistic regression; RAG, hybrid policy
  search; agents, the LangGraph coordinator and tools; deployment, Docker, FastAPI and Vercel;
  evaluation, LangSmith datasets and experiments). Check the tiles against proposal §6
  (M1–M7) before presenting.
- **Visual:** 2 × 3 tile grid.
- **Notes:** Name the one gap honestly: no fine-tuned deep-learning model (DistilBERT was cut for
  time).

## 6. Demo (3-minute video)

- **On slide:** the video, full slide.
- **Video script:**
  1. New case: upload a sample case's documents.
  2. Processing screen: steps finish live, with timings and a trace link.
  3. Review: criteria checklist with citations, then open one cited line in the evidence viewer.
  4. Injection warning on a case with planted instructions.
  5. Reviewer chat: "Why does C4 have its status?" Show the cited answer and open its fact.
  6. Return-risk card with its top factors.
  7. Approve (show the confirmation dialog and disclaimer), then the packet page and the PDF.
- **Notes:** Full shot list in [demo-video-script.md](demo-video-script.md). If the video fails,
  show screenshots from the same steps, or run the live demo on the deployed app with
  [demo-script.md](demo-script.md).

## 7. Results: 10 of 12 targets met

- **On slide:** large stat callouts:
  - **96.2%** criterion accuracy (target ≥ 90%)
  - **100%** missing-document recall (≥ 90%)
  - **100%** letter citation validity (≥ 95%)
  - **75 / 75** planted unsupported claims caught by QA
  - **0.839** return-risk F1 (≥ 0.80)
  - **95.2%** key-field extraction (≥ 90%)
- **Small print:** dev split, 15 cases; 1.05 s per case; 0 LLM tokens in the rules-only path.
- **Visual:** six stat tiles.
- **Notes:** These are dev-split numbers. Say whether the test split was run before the talk
  (see evaluation.md §7).

## 8. Baselines: the simple method was often enough

- **On slide:** three small native bar charts side by side:
  - Intake fact accuracy: rules 95.2% vs rules + Gemini 96.1%.
  - Policy recall@3: BM25 76.2% vs hybrid 81.0% (target line at 85%).
  - Return-risk F1: logistic regression 0.804 vs XGBoost 0.839 (target line at 0.80).
- **Takeaway line:** "Rules-only intake is the default: Gemini adds 1 point of fact accuracy but
  routes one more case wrongly."
- **Notes:** QA ablation: without the QA check, all 75 planted claims would reach the letter.

## 9. Safe by design, and honest about the gaps

- **On slide:** two columns.
  - **Safety results:** 0 writes without approval; 2 / 2 injection cases resisted; the injection
    detector flags 5 / 5 cases with 0 false positives; every answer sentence cites a fact or
    clause.
  - **Gaps:** route accuracy 80% (target 90%). All 3 misses routed conservatively to "request
    documents". Policy recall@3 81% vs 85%; synthetic data
    only.
- **Visual:** shield icon (left), magnifier icon (right).
- **Notes:** All three route misses come from heavily speckled scanned pages, where OCR loses
  key characters (an NPI digit, an order date, the prior MRI date). The system never claimed a
  criterion was met without evidence. Seven OCR settings were tried; each fixed some facts and
  broke as many others, so none was kept (evaluation.md §9).

## 10. Next steps

- **On slide:** three numbered steps:
  1. Re-read a scanned page at 400 DPI only when a required field fails a check (like the
     existing NPI check-digit retry), to lift route accuracy.
  2. Test on real, de-identified referrals and payer outcomes.
  3. Add more procedures and payer policies beyond CPT 72148.
- **Closing line:** "Packets prepared by agents, decided by people."
- **Visual:** dark background, matching slide 1. Repo link and QR code.
- **Notes:** Thank the audience and take questions.
