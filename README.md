# Supplier Invoice Match Workbench

Small wholesaler receiving and invoice matching. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8852/ in Chrome.

    python -m supplier_invoice_match_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline matching solver from exact invoice-to-receipt groups, ambiguity proofs and checked exports. Extend it to partial invoice lines, credits, pinned matches and incremental reconciliations.

**Score.** Count wrong optimal coverage, penalty, ambiguity classifications and invalid match sets on independent fixtures. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Find exact receipt groups and prove ambiguous matches. Match the exact best coverage, penalty and ambiguity class on 250 exhaustively checked ledgers. The main example gives 170 cents with two solutions. | 81 | [#1](https://github.com/jortega0033/supplier-invoice-match-workbench/issues/1) |
| 2 | Partial invoice lines. Sixty line-split examples reconcile exact values. | 88 | [#9](https://github.com/jortega0033/supplier-invoice-match-workbench/issues/9) |
| 3 | Credit and cancellation cases. Fifty signed histories preserve the ledger totals. | 87 | [#10](https://github.com/jortega0033/supplier-invoice-match-workbench/issues/10) |
| 4 | Pinned and excluded matches. Seventy partial-lock cases match exhaustive solutions. | 89 | [#11](https://github.com/jortega0033/supplier-invoice-match-workbench/issues/11) |
| 5 | Incremental reconciliation. One hundred added receipts agree with a full rebuild. | 87 | [#12](https://github.com/jortega0033/supplier-invoice-match-workbench/issues/12) |
| 6 | Exported dispute evidence. Thirty backdated revisions replay each match and disagreement. | 91 | [#13](https://github.com/jortega0033/supplier-invoice-match-workbench/issues/13) |

Phase 1 is estimated at 81 engineer hours. The full program is estimated at 523 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/supplier-invoice-match-workbench/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
