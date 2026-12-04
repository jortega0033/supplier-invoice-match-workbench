# Supplier Invoice Match Workbench

Phase 1 of [the program](https://github.com/jortega0033/supplier-invoice-match-workbench/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Tie an invoice to actual receipts | Find groups with matching supplier, day and cents | The 60 and 40 receipts match the 100-cent invoice |
| See when more than one match works | Show two best complete groups if tied | The main case gives two equally good results |
| Share evidence with a colleague | Save and export the match set and source references | The reopened totals match the download |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and saved results. Export includes the input revision and exact output.

Phase 1 uses up to 12 invoices and 22 receipts in one workspace. Candidate groups contain at most four receipts. Inputs use integer cents and stated day windows. A search cap yields an unfinished result.

### Core method

1. Group intact receipts by supplier key. Enumerate subsets of up to four receipts in the configured date window whose cents sum exactly to an invoice amount. Reject a receipt key repeated in one group. Calculate the group's penalty from its stated absolute day gaps.
2. Branch per invoice on each available group or leave the invoice open. Carry used receipt IDs. Maximize matched invoice cents, then minimize the summed day penalty. Upper-bound coverage with the unused invoices' total cents. Only prune strictly worse objective bounds so an equal-score solution can establish ambiguity.
3. Canonicalize solutions by sorted invoice and receipt keys. Keep two distinct optimum witnesses when present. A separate enumerator tries all small partitions and verifies every reported group for supplier, time and amount. A capped search exposes its best known solution and bound.

### Data contracts

- Invoice and receipt rows have unique IDs, supplier keys, invoice or receipt day, and positive whole cents. Match has invoice key, receipt group and day penalty.
- Run result has matched cents, penalty, uniqueness or unfinished status, and one or two independently checkable group sets.

### Local workflow and failure boundaries

Open the two-invoice ledger, compare the two valid match sets, remove one receipt and export the unique result. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Invoices of 100 and 70 cents have receipts of 60, 40, 70 and 100 cents from the same supplier on the same day. The best covered amount is 170 and penalty zero. Both the single-100 and 60-plus-40 groups are possible.
2. Remove the 100-cent receipt. The 60-plus-40 and 70 matches are now unique. A 100-cent receipt from another supplier is ineligible.
3. Two invoices competing for a single valid receipt can never both claim it.

Match the exact best coverage, penalty and ambiguity class on 250 exhaustively checked ledgers. The main example gives 170 cents with two solutions.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/supplier-invoice-match-workbench/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match the exact best coverage, penalty and ambiguity class on 250 exhaustively checked ledgers. The main example gives 170 cents with two solutions.
2. Independently verify receipt exclusivity and every group sum. A capped search reports an open bound before it claims uniqueness.
3. In offline Chrome, compare both matches, remove a receipt to make the answer unique, and reopen and export the revised set.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 IM-01 Define invoice and receipt inputs | The current scaffold | 13 |
| 2 | #3 IM-02 Build exact receipt groups | #2 IM-01 | 13 |
| 3 | #4 IM-03 Solve exclusive matching and ambiguity | #3 IM-02 | 16 |
| 4 | #5 IM-04 Compare with exhaustive match partitions | #2 IM-01 | 13 |
| 5 | #6 IM-05 Build invoice matching and review views | #4 IM-03 | 13 |
| 6 | #7 IM-06 Connect offline review and export | #5 IM-04, #6 IM-05 | 13 |

Freeze inputs in IM-01. The engine follows IM-02 and IM-03. Reference work in IM-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
