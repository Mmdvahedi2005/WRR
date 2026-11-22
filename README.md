# Exercise 1 — WRR Algorithm Introduction

## Problem / Goal
Complete introduction to Weighted Round Robin scheduling with flowchart, pseudocode, figures, and bilingual explanations.

## Scientific Explanation
WRR extends Round Robin by assigning weights; each process receives up to its weight in quanta per round. Interleaved WRR reduces low-weight response time.

## Algorithm / Methodology
Discrete-time simulator, 4 scenarios (S1–S4), metrics: makespan, wait, response, Jain fairness.

## Implementation
Python `wrr_scheduler.py` with Classical and Interleaved WRR modes.

## Figures
Figure assets listed in earlier drafts are not currently verified at those paths in this branch. They will be added after being generated from reproducible simulator outputs.

## Usage Guide
Run `python3 src/wrr_scheduler.py` to see scenario output.

## Sample I/O
S1 Baseline Classic: makespan=12, avg_wait=6.0, avg_resp=2.67, Jain=0.990
S1 Baseline Interleaved: makespan=12, avg_wait=7.0, avg_resp=1.00, Jain=0.968

## Test Commands
```
python3 -m unittest tests/test_wrr_scheduler.py -v
```

## Academic Reports

Two independent content drafts are available:
- [Persian report (Markdown)](report_EX1_fa.md)
- [English report (Markdown)](report_EX1_en.md)

**Deliverable status:** The Markdown drafts are committed. DOCX/PDF layout, figure assets in this branch, and verification that each language exceeds 40 pages are still pending. Do not treat the page-count requirement as completed until the exported PDFs are counted and checked.

## Directory Tree
src/wrr_scheduler.py
tests/test_wrr_scheduler.py
report_EX1_en.md
report_EX1_fa.md

## Conclusion
WRR provides weighted CPU allocation. Interleaved mode cuts response time for low-weight processes.

---

**Reports:** `report_EX1_en.{md,docx,pdf}` and `report_EX1_fa.{md,docx,pdf}`
**Branch:** `Exercise-1-WRR` | **Preserves:** `WRR.py` and `exercise5_wrr.py` where applicable


## Academic Reports (Exercise 1)

- [Persian report — Markdown](report_EX1_fa.md)
- [English report — Markdown](report_EX1_en.md)
- Source implementation: [src/wrr_scheduler.py](src/wrr_scheduler.py)
- Unit tests: [tests/test_wrr_scheduler.py](tests/test_wrr_scheduler.py)

**Report status:** The independent Persian and English Markdown content drafts have been added. The required DOCX and PDF editions (each exceeding 40 pages) are not yet generated or page-count verified; they must not be treated as complete until those files are produced and checked.
