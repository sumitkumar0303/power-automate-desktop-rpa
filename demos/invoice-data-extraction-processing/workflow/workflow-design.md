# Desktop Flow Design

This is a proposed implementation guide, not an exported Power Automate Desktop flow.

## Setup and execution

Use one attended desktop flow with exclusive access to the invoice register. Configure local, distinct input, archive, exceptions and log directories; do not process repository fixtures in place. Copy the sample PDFs into a separate working input folder. Prepare an Excel workbook with the column headers shown in the expected invoice register and an empty data area. Configure a writable processing journal before modifying files.

| Stage | Proposed PAD action family | Intended result |
| --- | --- | --- |
| Initialize | File/folder, Excel, variables | Validate paths and register schema; list PDFs by filename ascending |
| Extract | PDF text, text processing | Read the supported text template and parse labeled fields |
| Validate | Conditions, text and numeric processing | Enforce required fields, ISO dates, USD currency and subtotal + tax reconciliation |
| Deduplicate | Excel, conditions | Compare trimmed, case-normalized vendor and invoice number |
| Record | Excel | Append one valid row; confirm save before moving the source |
| Archive | File/folder | Move the source without overwriting a destination |
| Exceptions | Error handling, file/folder | Record reason; route rejected inputs to manual review |
| Summary | Variables, logging | Record totals and close workbook safely |

## Recovery and data integrity

Before any write, record an intent containing the run ID, source file identity and duplicate key. After the save, confirm the row exists, then record a pending archive state. Move the file only after a confirmed save. On restart, reconcile any pending intent against the register and both source and destination. If the saved row is confirmed for that same file, finish the move without appending another row. If the state is ambiguous, stop that item for manual review. Do not treat a pending archive as an ordinary duplicate.

Use two retries after the initial attempt for transient failures only, with a five-second delay. Do not retry invalid data or blindly retry a write with an uncertain outcome. Preserve source files and never overwrite existing files. Separate the processing journal from the final summary log. If logging cannot be maintained, stop safely. Store invoice identifiers as text and amounts as numeric values in the Excel register; avoid formula interpretation of untrusted text.

## Sample batch

The five synthetic PDFs use one predictable label-based template. The two expected-output CSV files show illustrative target register and log values; they are not an executed flow result. The register uses a fixed example UTC timestamp. A real execution would generate its own timestamp. Start with an empty register and empty working destinations, then process in filename order.

Expected batch outcome: five input files, two saved and archived, one duplicate routed to exceptions, and two validation failures routed to exceptions. Inspect the actual register, folders and journal independently when the workflow is implemented.

## Boundaries

This design supports text-based PDFs only. OCR, variable vendor layouts, complex tax rules and concurrent runs require additional design and validation. Action families in this document are conceptual; actual action settings and error handling must be configured in the target PAD environment.
