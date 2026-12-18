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
evidence. No case was routed to a more permissive outcome than its gold label. Improving order
and prior-imaging extraction is the most direct way to raise route accuracy.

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
