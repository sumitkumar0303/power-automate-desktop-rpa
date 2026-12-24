# Planned Test Cases

**Execution status: Not run.** These cases define expected behavior for a future Power Automate Desktop implementation. No production deployment or runtime test execution is claimed.

## Test prerequisites

- Configure a disposable local working directory, accessible Excel register and writable logs.
- Copy the sample PDFs into the working input folder; keep the original fixtures unchanged.
- Start the baseline batch with an empty register and empty destinations; process files in ascending filename order.
- For other cases, reset state or explicitly establish the prerequisite. Inspect the actual workbook, destination folders and log.

| ID | Scenario / setup | Expected outcome | Status |
| --- | --- | --- | --- |
| INV-01 | 01-invoice-1001.pdf; empty register | One row, total USD 550.00; archive after save | Not run |
| INV-02 | 02-invoice-2001.pdf; continue baseline | One additional row; zero tax and blank PO accepted; archive | Not run |
| INV-03 | 03-duplicate-1001.pdf; INV-1001 already registered | No added row; DUPLICATE_KEY; exception folder | Not run |
| INV-04 | 04-invalid-total.pdf | No row; subtotal + tax = 330.00 but total = 350.00; TOTAL_MISMATCH; exception folder | Not run |
| INV-05 | 05-missing-invoice-number.pdf | No row; MISSING_INVOICE_NUMBER; exception folder | Not run |
| INV-06 | Image-only or unreadable PDF (prepare separately) | No row; extraction failure logged; preserve source if move fails | Not run |
| INV-07 | Modify a copy to contain invalid date or unsupported currency | Reject and log specific validation reason without retry | Not run |
| INV-08 | Modify a copy so total differs by exactly 0.01, then by 0.02 | First passes reconciliation; second fails, assuming all other fields valid and unique | Not run |
| INV-09 | Lock workbook temporarily | At most two retries after initial attempt; if access never recovers, log technical error and retain source | Not run |
| INV-10 | Simulate archive failure after confirmed save | Source preserved; pending archive logged; no duplicate write on restart | Not run |
| INV-11 | Simulate ambiguous workbook save outcome | Reopen and reconcile before retry; stop for manual review if uncertain | Not run |
| INV-12 | Pre-create archive file with the same filename | Never overwrite; unique destination or manual review | Not run |
| INV-13 | Empty input directory | No writes or moves; summary indicates zero files | Not run |
| INV-14 | Deny access to processing journal | Stop without further mutation; report technical problem | Not run |
| INV-15 | Run the complete baseline batch | Two register rows, two archived PDFs, three exception PDFs, five terminal log outcomes | Not run |

## Acceptance criteria

- The two accepted records match the expected invoice register CSV except the processing timestamp, which must be a valid UTC timestamp from the actual run.
- The baseline terminal outcomes, reason codes, destinations and row increments match the expected processing log CSV.
- No source file is deleted or overwritten. No rejected record is appended.
- Every identified input has a traceable outcome. Pending technical failures are distinguished from validation failures.
- Record actual outcomes, execution date, environment and evidence only after an implemented flow has been run.
