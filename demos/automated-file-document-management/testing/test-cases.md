# Planned Test Cases

**Execution status: Not run in Power Automate Desktop.** Use disposable working copies of the seven fixtures. Start the baseline with empty organized and review folders. Verify actual results against the supplied manifest, summary and reference SHA-256 checksums.

| ID | Scenario | Expected outcome | Status |
| --- | --- | --- | --- |
| FILE-01 | Valid invoice fixture | Move to organized/invoices/2026/12/INV-1001_2026-12-01.pdf | Not run |
| FILE-02 | Valid contract fixture | Move to organized/contracts/2026/12/CTR-2001_2026-12-02.txt | Not run |
| FILE-03 | Valid report fixture | Move to organized/reports/2026/12/RPT-3001_2026-12-03.csv | Not run |
| FILE-04 | Invoice copy1 with identical bytes | DUPLICATE_CONTENT; route to review without overwrite | Not run |
| FILE-05 | Invoice copy2 with different bytes | NAME_COLLISION; route to review without overwrite | Not run |
| FILE-06 | notes.txt | UNRECOGNIZED_FILENAME; review | Not run |
| FILE-07 | Report date 2026-02-30 | INVALID_DATE; review | Not run |
| FILE-08 | Category and extension mismatch in separate copy | CLASSIFICATION_MISMATCH; review | Not run |
| FILE-09 | Locked source file | Up to two transient retries; retain unresolved source if failure persists | Not run |
| FILE-10 | Review destination already exists | Preserve existing file; choose unique safe destination | Not run |
| FILE-11 | Source hash unavailable | No move based on unverified hash; log unresolved error | Not run |
| FILE-12 | Simulate restart after move before journal completion | Reconcile paths and hashes; do not duplicate or overwrite | Not run |
| FILE-13 | Input item points outside configured root via link | Exclude and log; never follow or move external target | Not run |
| FILE-14 | Log directory not writable | Stop before further file mutation | Not run |
| FILE-15 | Complete baseline batch | 7 identified, 3 organized, 4 review, no unresolved; all destination hashes match originals | Not run |

## Acceptance criteria

Every fixture has a traceable outcome, expected destination and unchanged file hash. No file is overwritten or deleted as a duplicate. Organized and review counts reconcile to the input count and unresolved errors are explicitly reported. Record actual results only after execution in the target PAD environment.
