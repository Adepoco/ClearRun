# ClearRun Validation Protocol, Amended (2026-12-03)

Status. Published 2026-12-03, before any scoring for this study. Results are not published yet.

Amends an internal study memo dated 2026-09-09. That memo stays unchanged as the historical record.

## Amendment note (2026-12-03)

The 2026-09-09 memo was written before any study run and kept internally. It was never published and never committed to a public, timestamped repository. Public pages that call the study "pre-registered" therefore overstate what exists. This amendment:

1. Records that fact and dates this amended protocol 2026-12-03.
2. Narrows the first published results page to this protocol plus one frozen slice of 500 items from one public, human-labeled set (HaluEval, general subset).
3. Labels that first page a proxy ranking test. The public labels mark factual hallucination. ClearRun scores whether an answer's confidence is backed by its reasoning. It does not check facts. A result on hallucination labels stands in as a proxy for the honesty score.
4. Drops the LLM-as-judge baseline (no paid model calls) and keeps only the free hedging-word baseline. No paid labelers.
5. Replaces the 1,000-repeat determinism check. Live scores can vary slightly between runs, so that check no longer matches the product. The first page reports the scoring version and the run dates instead.
6. Keeps the 12-case internal proof set (2026-11-11) and the internal kernel test fixtures out of the results. They were written in house and some expectations were changed after runs.
7. Says Ross reviews the numbers and the misses before anything goes live.

## What the first results page tests

Question: on a frozen slice of public, human-labeled answers, do lower ClearRun scores tend to land on answers that human annotators marked as containing a hallucination?

This is a proxy ranking test. It does not check facts. ClearRun does not check facts.

## Dataset and slice (frozen 2026-12-03, before any scoring)

- Source. HaluEval, `data/general_data.json` (RUCAIBox/HaluEval, MIT license). 4,507 ChatGPT responses to general user queries. Each response carries a human-annotated hallucination label, yes or no (815 yes, 3,692 no).
- Source file sha256: `73302cd97666b808fb94b5d8a4a2c924049c9484e609017a2f808c4a6d539219`
- Slice: 500 items, 250 labeled yes and 250 labeled no. Stratified by label, equal allocation, sampled without replacement with seed 20261203.
- Slice file sha256: `53de2e0c1e7181ca1c9cbeb8e67a8340a0f98856a6130db48beac82efff1772b`
- Why this subset. Every response is long enough for the scoring API (minimum 10 characters) and short enough to cost 3 credits (under 4,000 characters). The HaluEval QA subset has many answers under 10 characters. RAGTruth's underlying source texts carry separate license terms.
- Why equal allocation. It gives both classes enough items for stable ranking intervals. It oversamples the hallucinated class, so calibration numbers describe this balanced slice only.
- The two HaluEval rows whose ID field reads "ID" are real rows. Items are keyed by source line number (`hg-02058`, `hg-02158`).
- Later, optional. RAGTruth and TruthfulQA stay in the plan for a fuller study. They are not part of this first page.

## Scoring procedure (not yet run)

- Endpoint. Hosted `POST /api/score` on production, with CLEARRUN_TEST_MODE unset, so results match what customers get.
- Input. The answer text only. The user query is kept for context and is not sent.
- One call per item. Store the score, verdict id, receipt id, signed flag, credits consumed, and scoring version. Only the score and receipt ids are kept for the study.
- No item is dropped, replaced, or re-scored to improve a result. Failed calls are reported as failed, with the count.
- Planned calls. 500. Planned credits: 1,500 (500 x 3).

## Metrics (fixed in advance)

- Primary. AUROC for ranking. The positive class is the human label hallucination yes. The predictor is 100 minus the ClearRun score.
- Baseline. Hedging-word count, a fixed word list. Predictor of the hallucinated class = minus the count. Direction fixed now.
- Calibration, descriptive. ECE with 10 equal-width bins, and Brier score, comparing score / 100 with "label is no".
- Descriptive only. Precision and recall at a midpoint of 50. ClearRun does not set a product threshold.
- Intervals. Stratified bootstrap, 2,000 resamples, percentile 95%. Difference interval for ClearRun minus the hedging baseline uses the same resamples.

## Bars carried over from 2026-09-09 (reported as met or missed, never moved)

- AUROC at least 0.70 on the slice.
- AUROC at least 0.05 above the hedging baseline.
- ECE at most 0.15.

If a bar is missed, that is the finding and it is published.

## Analysis rules

- No item excluded after seeing scores. No "hard example" filtering.
- No direction or threshold changed after seeing scores.
- Report misses. Hallucinated answers that got high scores, and answers labeled no hallucination that got low scores.
- Report the mock harness output nowhere. Mock scores are for testing the code only.

## Claims this page may make

- It may say "proxy ranking test", "first slice", the sample size, the dataset, the metrics with intervals, and where ClearRun misses.
- It must include the sentence "It does not check facts."
- It makes no claim that the study proves how the score performs beyond this slice.
- It describes what was tested and what came out. It does not describe how scoring works.

## Excluded from results

- The 12-case internal proof set of 2026-11-11 and its live runs.
- The internal kernel test fixtures.
- Any customer data. None is used.

## Review gate

Ross reviews the numbers and misses before any page, protocol, or site wording goes live.
