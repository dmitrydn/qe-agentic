# Corrections

**Date:** 23 December 2026. **Based on:** a review of this repository in October 2026 ([`docs/review/`](docs/review/)).

Some numbers published here and in the LinkedIn posts of July 2026 do not hold up. The original documents are kept as they were written, with a note at the top. Where they differ from this page, this page is right.

| Published claim | Status | Why |
|---|---|---|
| "The true false-positive rate is about 2–3%" | **Withdrawn** | It came from the author reading the AI judge's own explanations, not from confirming each bug independently. At least 3 of the roughly 11 "real bugs" look like a fault in the test runner: it sent a literal `:username` in the URL. The true rate is unknown. What was measured: 24 of 132 tests (18.2%) failed on the unmodified app, and 15 of 123 (12.2%) with the grounding gate, on 41 instead of 44 requirements |
| "Triage accuracy 100% (12/12)" | **Withdrawn** | The prompt and two test cases were changed on the same 12 cases that were then scored, and 8 of the 12 carry a hint of the answer in their own name or title |
| "Nobody told it to check balances" | **Withdrawn** | A hint written for that requirement described the balance check. The demo itself ran as shown |
| "Defect catch rate 90% (9/10)" | **Restated** | It is 9 of 10 seeded defects from a single run, and the defects were written after the tests existed. The 95% range is 60–98%. It does not show how many unknown defects would be found |
| "Testability check 100% (16/16)" | **Withdrawn** | Three expected answers were changed after the tool had given its result |

## What still stands

- The loop works end to end: it generates a test, runs it, detects an injected defect and reports it.
- The knowledge-graph experiment showed no detectable improvement.
- The project's own acceptance gate (`verify.sh`) was red when last recorded, and this was reported at the time.

## Details

- Every recomputed number and its range: [`docs/review/C-evidence.md`](docs/review/C-evidence.md)
- Cross-check of the review itself: [`docs/review/E-crosscheck.md`](docs/review/E-crosscheck.md)
- The original record: [`agentic-qe-sandbox/VERIFICATION.md`](agentic-qe-sandbox/VERIFICATION.md)
