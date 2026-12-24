# Planned Test Cases

**Execution status: Not run in Power Automate Desktop.** The following cases are proposed acceptance tests. Use disposable copies of the fixture and a fresh output directory. Record actual results and evidence only after implementation.

| ID | Scenario | Expected outcome | Status |
| --- | --- | --- | --- |
| WEB-01 | Open page 1 of local catalog | Required table and next-page link detected | Not run |
| WEB-02 | Extract page 1 | Four raw rows; three accepted, one invalid price | Not run |
| WEB-03 | Navigate to page 2 | Three raw rows extracted; end marker detected | Not run |
| WEB-04 | Product PRD-104 has price N/A | Excluded and logged as INVALID_PRICE | Not run |
| WEB-05 | Product PRD-102 appears on both pages | First accepted record retained; duplicate logged | Not run |
| WEB-06 | Product PRD-106 has zero price | Valid record retained with numeric zero | Not run |
| WEB-07 | Remove mandatory field in a copy | Invalid row excluded and logged | Not run |
| WEB-08 | Change table header in a copy | Schema error; no complete report published | Not run |
| WEB-09 | Next link points to same page | Loop detected; run incomplete | Not run |
| WEB-10 | Next link points outside permitted origin | Navigation blocked; run incomplete | Not run |
| WEB-11 | Simulate temporary load failure | At most two retries after initial attempt | Not run |
| WEB-12 | Simulate workbook save failure | Preserve earlier report; log failure; no falsely complete output | Not run |
| WEB-13 | Run baseline catalog end to end | 2 pages, 7 rows, 5 unique valid products, 2 excluded rows; expected CSV values match | Not run |
| WEB-14 | Rerun baseline | New run-specific output; no duplicate accumulation in prior report | Not run |
| WEB-15 | Add formula-like text in a permitted field | Treat field as literal text, not an Excel formula | Not run |

## Acceptance criteria

Compare the actual report and logs against all three expected-output CSV files. Verify numeric price typing, one row per unique product ID, page-level traceability, and summary reconciliation (7 extracted = 5 accepted + 1 invalid + 1 duplicate). Confirm the prior report is not overwritten and incomplete runs are clearly identified.
