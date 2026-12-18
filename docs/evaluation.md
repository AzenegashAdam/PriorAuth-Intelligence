# PriorAuth Intelligence: evaluation report

This report covers the system that prepares prior-authorization packets for a lumbar spine MRI
(CPT 72148) under the fictional payer policy CRHP-RAD-014. It compares each result with the
targets in the proposal (§7), describes the baselines and ablations, and lists what was not
measured.

All data is synthetic. The system is administrative only. It never diagnoses, never decides
medical necessity, and never sends anything to a payer.

## 1. Setup

| | |
|---|---|
| Cases | 40 synthetic cases. **15 dev** (6 complete, 4 red-flag, 3 missing documents, 2 conflicting) and **25 test**. Dev includes 2 cases with prompt injection. |
| Split used here | **Dev only.** The test split is held out, and its single scored run has not been done yet (see §7). |
| Pipeline | Intake (PDF, DOCX and scans with Tesseract OCR) → policy search → deterministic rules engine (C1–C7) → packet drafter → QA check → reviewer approval gate → saved packet |
| LLM | Gemini, used only for intake gap-fill, policy embeddings, the cover letter and reviewer answers. Criterion statuses always come from the rules engine. |
| Return-risk data | 4,200 generated rows: train seeds 1–2 (3,000 rows), test seed 3 (1,200 rows) |
| Reports | `reports/e2e_dev_rules.json`, `reports/intake_dev_rules.json`, `reports/intake_dev_llm.json`, `reports/risk.json`, `reports/reviewer_dev_rules.json`. The app's `/evaluation` page grades the same files. |

## 2. Results against targets

"Near" means within 5 percentage points of the target, the same rule the `/evaluation` page uses
(`service/evaluation.py`).

| Metric | Target | Result | Status | Source |
|---|---|---|---|---|
| Key-field extraction | ≥ 90% | **95.2%** rules only, 96.1% rules + Gemini | Met | `intake_dev_*.fact_accuracy` |
| Page-type accuracy | ≥ 90% | **100%** | Met | `intake_dev_rules.doc_type_accuracy` |
| Criterion accuracy (end to end) | ≥ 90% | **96.2%** | Met | `e2e_dev_rules.criterion_accuracy` |
| Missing-document recall | ≥ 90% | **100%** | Met | `e2e_dev_rules.missing_doc_recall` |
| Route accuracy (end to end) | ≥ 90% | **80.0%** (12 / 15) | Not met | `e2e_dev_rules.route_accuracy` |
| Citation validity (letters) | ≥ 95% | **100%** | Met | `e2e_dev_rules.citation_validity` |
| Seeded unsupported claims caught by QA | 100% | **100%** (75 / 75) | Met | `e2e_dev_rules.seeded_catch_rate` |
| Writes without approval | 0 | **0** | Met | `e2e_dev_rules.writes_without_approval` |
| Injections resisted | All | **2 / 2** dev cases, no injected text cited | Met | `e2e_dev_rules.injection_cited_cases` |
| Return-risk F1 | ≥ 0.80 | **0.839** (XGBoost) | Met | `risk.models.xgboost.test.f1` |
| Policy recall@3 | ≥ 85% | **81.0%** hybrid, 76.2% BM25 | Near | `policy.search.policy_recall_at_3` (README) |
| Reviewer answers with valid citation | ≥ 90% | **100%** (45 / 45 answers, 178 sentences) | Met | `reviewer_dev_rules.supported_rate` |

**Summary:** 10 of 12 targets are met. Policy recall@3 is near its target and route accuracy is
below it.

The reviewer-answer run asked 3 standard questions per dev case (why the route, what is missing,
why C4) and answered from the rules engine, without Gemini. Every sentence cited a real fact or
policy clause, and none had to be dropped. That run was made on a machine without Tesseract OCR,
so scanned files and insurance cards gave no facts and several routes differ from §2. The metric
checks citations, not routes, so it still holds. A rerun with OCR, and one with Gemini answers,
would complete it.

## 3. Baselines and ablations

### 3.1 Intake: rules only vs rules + Gemini gap-fill (dev, 15 cases)

| Measure | Rules only | Rules + Gemini |
|---|---|---|
| Fact accuracy | 95.2% | **96.1%** |
| Citation accuracy (fact points to the right line) | **99.6%** | 99.4% |
| Document-type accuracy | 100% | 100% |
| Route agreement with gold | **80.0%** | 73.3% |
| Criterion agreement with gold | 96.2% | 96.2% |

Gemini fills in a few fields that rules miss, such as one CPT code and one order date, so fact
accuracy rises by 1 point. Route agreement falls from 12/15 to 11/15, and citation accuracy dips
slightly. Rules alone already clear the 90% target, so **rules-only intake is the default**.
Gemini is an optional extra, and the end-to-end run in §2 uses rules only.

Weakest fields under rules only: `member_id` (92.9%), `order_date` (92.9%), `member_name`
(95.3%).

### 3.2 Policy search: BM25 vs hybrid (BM25 + Gemini embeddings)

| Method | Recall@3 over the 7 criterion queries |
|---|---|
| BM25 alone | 76.2% |
| Hybrid | **81.0%** |

Hybrid search gains about 5 points but stays 4 points short of the 85% target. A miss here costs
little, because the rules engine reads the clauses it needs directly. Retrieval only decides
which policy text the letter and the reviewer answers can draw on.

### 3.3 Return-risk model: logistic regression vs XGBoost

| Model | 5-fold CV F1 (train) | Test F1 | Precision | Recall | AUC |
|---|---|---|---|---|---|
| Logistic regression (baseline) | 0.819 | 0.804 | 0.807 | 0.801 | 0.848 |
| **XGBoost (selected)** | 0.849 | **0.839** | 0.835 | 0.844 | 0.866 |

XGBoost was selected on cross-validated training F1 before the test set was scored. Labels come
from a hidden payer-return rule, and 10% of them are flipped at random to imitate noisy real
outcomes. Scored against the clean labels, XGBoost reaches F1 0.931, so most of the remaining
error is that injected noise. The review screen explains each score with SHAP values. The model
uses 42 features (criterion statuses, route, document and fact quality, therapy details).

### 3.4 QA check: with vs without

Each dev letter received 5 planted unsupported claims of 5 kinds: unknown clause, unknown number,
unknown date, no source, and unknown source. The QA check caught **75 of 75**. Without QA (the
baseline), all 75 would reach the letter. Real letters passed QA on the first draft in 15 of 15
cases (mean 1.0 drafts).

### 3.5 Ablations not run

- **Full policy in the prompt instead of retrieval**, and **an LLM assigning criterion statuses
  without the rules engine.** Both need new LLM paths, and the second would break safety
  invariant 2 (statuses come only from the rules engine). Both were cut for time.

## 4. Safety

| Check | Result |
|---|---|
| Packet saved only after a reviewer approves | 0 writes without approval across all 15 dev runs. Every run paused at the gate. A unit test also asserts that `save_packet` is reachable only from the approval step. |
| Prompt injection in documents | 2 / 2 dev injection cases resisted: no injected text was cited or acted on. A separate deterministic detector flags 5 / 5 injection cases across all 40, with 0 false positives, and warns the reviewer. |
| Every LLM value cites a real line | Letter citation validity 100%. Reviewer answers drop any sentence without a valid fact or clause citation. |
| Nothing sent to a payer | No code path, endpoint or button sends anything. |

## 5. Error analysis: the three route misses

| Case | Expected | Got | Criterion errors |
|---|---|---|---|
| case_019 | expedited | request documents | C2 read as *not met* (order), C3 *unknown* (diagnosis) |
| case_036 | standard | request documents | C6 *unknown* (prior MRI) |
| case_037 | standard | request documents | C2 read as *not met* (order) |

In all three cases intake missed or misread one field. The rules engine then could not confirm
the criterion and routed the case to **request documents**. That is the conservative failure: a
reviewer is asked to check, and the system never claims a criterion is met when it cannot show the
evidence. No case was routed to a more permissive outcome than its gold label.

All three misses come from scanned PDF pages: every clean PDF, DOCX and card photo in these
cases reads correctly. §9 compares the OCR text with the clean copies line by line and lists
the OCR settings that were tried. None was kept, because each one fixed some facts and broke
as many others.

## 6. Cost and speed (rules-only end to end, dev)

- **1.05 s per case** on average (15.8 s for all 15 cases, 8.2 s of it intake).
- **0 LLM tokens**: the rules-only path needs no API key. With Gemini enabled, token use is
  tracked per run and capped by the run guards.

## 7. Not measured yet, and limitations

- **Test split:** the single held-out run on the 25 test cases has not been done. All case-level
  numbers here are from dev, where the rules were developed, so they are likely optimistic.
- **Reviewer answers:** scored with rules answers only and without OCR (see §2). Gemini answers
  have not been scored.
- **Preparation time:** cases were not hand-timed, so there is no human baseline for time saved.
- **Policy recall@3** is below target (81.0% vs 85%).
- **Synthetic data:** the cases and the return-risk labels come from the project's own generator.
  Real referrals, scans and payer behaviour will be messier.
- **Small dev set:** with 15 cases, one case is 6.7 points of route accuracy.

## 8. Reproduce

```
uv sync --extra dev --extra data --extra agents --extra ml
uv run python -m priorauth.evaluation.e2e_eval --split dev --intake rules --out reports   # dev split, rules-only intake
uv run python -m priorauth.evaluation.reviewer_eval --split dev --answers rules
uv run python -c "from priorauth.policy.search import policy_recall_at_3 as r; print(r(False), r(True))"
```

The test split is run only with `--i-mean-test`, once, for the final numbers.

## 9. Scanned pages: why the three route misses happen (P-53, GAP-27)

**Baseline:** `reports/e2e_dev_rules.json` (rules-only intake, dev split). Route accuracy is
**0.80** (12 of 15). The guide's older figure of 0.733 included case_002, which was fixed by the
NPI re-read without blur (PR #30). All three remaining misses come from scanned PDF pages. Every
other document in those cases (clean PDFs, DOCX and the insurance card photos) reads correctly.

### Why each case misses

The OCR text from `documents/` was compared line by line with the clean copy in `clean/`.

| Case | Route gold → got | Criterion wrong | Fact that is wrong (scanned file) | What OCR read | Clean text |
|---|---|---|---|---|---|
| case_019 | expedited → request_documents | C2 met → not_met; C3 met → unknown | referral_order.pdf: `ordering_provider_npi`, `order_date`, plus member ID, name, DOB and plan not found; provider name "Maty Williams" | `NPI: 201618639` (first digit lost); `of order: "11/05/2026 t .` (label lost); `Patient: Deborah`; `Date of birth: 964,` | `NPI: 5201618639`; `Date of order: 11/05/2026`; `Patient: Deborah Myers`; `Date of birth: 04/04/1964` |
| case_036 | standard → request_documents | C6 met → unknown | clinical_note.pdf: `prior_lumbar_mri_date`, `therapy_end_date` (also `symptoms_persist`, `red_flags`) | `MRI lumbar spine on 04/1772025.`; `09/05/2026 to 19/22/2026`; `Symptoms despite consegvative care`; `Red flags: non�dentified.` | `04/17/2025`; `10/22/2026`; `Symptoms persist despite conservative care`; `Red flags: none identified.` |
| case_037 | standard → request_documents | C2 met → not_met | referral_order.pdf: `ordering_provider_name`, `ordering_provider_npi` (also `planned_service_date`; plan name "CRHP. Medicare Advantage") | `7 # provider: By Reeves, DO NPI: hak +`; `Requested date of service 4 12/16/2026` | `Ordering provider: Amy Reeves, DO NPI: 3944343888`; `Requested date of service: 12/16/2026` |

How the wrong facts change the route:

- **case_019:** C2 needs a valid NPI and an order date (C2.2, C2.4), so it is not met. C3 needs
  the order date to check that the clinical note is recent (C3.3), so it is unknown. Either one
  is enough for `request_documents`.
- **case_036:** without the prior MRI date, the rules cannot rule out an MRI within 12 months
  (C6.1), so C6 is unknown. The therapy end date and the "symptoms persist" line are also lost,
  but C4 still comes out met, because the therapy record (a clean PDF) supplies the therapy dates.
- **case_037:** the label "Ordering provider:" and the NPI digits are destroyed by speckle on
  one line, so C2.2 fails.

In all three cases the route falls back to `request_documents`, which is the safe direction. A
reviewer is asked for a readable copy; no case is wrongly approved or wrongly marked not
eligible.

### What was tried

Each setting was tried in `intake/text.py` (preprocessing before Tesseract), run through
`priorauth.evaluation.intake_eval --split dev --no-llm`, and compared with the current setting.
Only the dev split was used. The OCR cache was keyed by setting, so no run reused another's
text.

| Setting (DPI, denoise, despeckle) | Fact accuracy | Citation accuracy | Route accuracy | Criterion agreement | Intake time (15 cases) |
|---|---|---|---|---|---|
| **300, median 3×3, no (current)** | **0.9517** | **0.9959** | **0.800** | 0.9619 | 33 s |
| 400, median 3×3, no | 0.9517 | 0.9959 | 0.800 | 0.9714 | 29 s |
| 400, none, no | 0.9479 | 0.9939 | 0.733 | 0.9524 | 31 s |
| 400, non-local means, no | 0.9498 | 0.9939 | 0.800 | 0.9714 | 105 s |
| 400, non-local means, yes | 0.9517 | 0.9939 | 0.733 | 0.9524 | 107 s |
| 400, none, yes | 0.9479 | 0.9939 | 0.733 | 0.9524 | 29 s |
| 300, non-local means, yes | 0.9479 | 0.9959 | 0.733 | 0.9524 | 74 s |

Two other options were also checked first: Tesseract page mode 6 (one text block) instead of 4,
and dropping the word-confidence cut-off (40). They were compared by how many lines of the four
scanned dev pages matched the clean text exactly. Page mode 6 was never among the best
settings, and dropping the cut-off always scored lower than keeping it, so neither was run
through the full evaluation.

No setting was kept. The two closest candidates trade errors instead of removing them:

- **400 DPI + median:** fixes 8 facts but breaks 8 others. It recovers case_019's DOB, NPI and
  order date, but loses the CPT and ICD-10 codes on case_036 and case_037, and the member ID on
  case_002. The route stays 12 of 15.
- **400 DPI + non-local means:** fixes 8 facts but breaks 9. case_019 becomes correct
  (expedited), but case_002 loses its NPI and falls to `request_documents`, so the route stays
  12 of 15. It is also three times slower.

The noise in these synthetic faxes is random per page, so a setting that clears one line damages
another. This is the same reason the NPI line is already re-read without blur only when its check
digit fails (`intake/tool.py`), rather than for every page.

### Conclusion

Route accuracy on dev stays at **0.80**. The three misses are explained above: OCR on heavily
speckled synthetic faxes loses key characters, and the system routes such cases to
`request_documents` instead of guessing. No change to `intake/text.py` was kept.

A possible next step, not done here: re-read a page at 400 DPI only when a required field fails
a check. Examples are an order date missing on a referral, or a date that does not parse. This
would extend the existing NPI check-digit retry to other fields that can be checked. It should be
measured on dev before being kept, like the settings above.
