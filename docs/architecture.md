# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `supplier_invoice_match_workbench/server.py` | IM-01 | Loopback entry point and static resource allowlist. |
| `supplier_invoice_match_workbench/contracts.py` | IM-01 | Define invoice and receipt inputs. |
| `supplier_invoice_match_workbench/candidates.py` | IM-02 | Build exact receipt groups. |
| `supplier_invoice_match_workbench/assignment.py` | IM-03 | Solve exclusive matching and ambiguity. |
| `supplier_invoice_match_workbench/oracle.py` | IM-04 | Compare with exhaustive match partitions. |
| `supplier_invoice_match_workbench/browser.py` | IM-05 | Build invoice matching and review views. |
| `supplier_invoice_match_workbench/verification.py` | IM-06 | Connect offline review and export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
