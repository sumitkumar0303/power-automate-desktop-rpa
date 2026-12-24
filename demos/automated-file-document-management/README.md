# Automated File & Document Management
![Automated File & Document Management Architecture](../../assets/automated-file-document-management-architecture.png)
## Overview

This portfolio demonstration documents a proposed Microsoft Power Automate Desktop workflow for automatically classifying, renaming and organizing documents using predefined business rules. The design includes filename validation, controlled file moves, duplicate detection, collision handling and traceable exception management.

## Business scenario

Administrative and operations teams often receive documents with inconsistent filenames and store them in shared folders. Repeated manual sorting can lead to unclear categories, misplaced documents and accidental overwrites. A rule-based automation can help standardize document organization while preserving files that require human review.

## Objectives

- Identify documents from a configured input folder.
- Validate filename patterns, document identifiers, dates and extensions.
- Classify invoices, contracts and reports.
- Generate consistent filenames and year/month folder structures.
- Detect duplicate content and conflicting destination names.
- Preserve files and record successful moves or exceptions.

## Technologies and capabilities

| Capability | Proposed purpose |
| --- | --- |
| Microsoft Power Automate Desktop | Desktop flow orchestration |
| File and folder automation | Enumeration, folder creation and controlled moves |
| Text and regular expression processing | Filename parsing and normalization |
| Date and conditional logic | Calendar validation and classification |
| SHA-256 file integrity checks | Compare source and destination file content |
| Logging and error handling | Recovery, traceability and manual review |

## Classification rules

| Category | Document ID prefix | Extension | Destination category |
| --- | --- | --- | --- |
| Invoice | INV | .pdf | invoices |
| Contract | CTR | .txt | contracts |
| Report | RPT | .csv | reports |

The initial naming convention is `category_DOCUMENT-ID_YYYY-MM-DD.ext`. An optional `_copyN` suffix is accepted and removed during canonical naming. The document date determines the year and month folders. The initial scope uses filename rules only; it does not extract document content or validate the business meaning of a document.

Example:

`invoice_INV-1001_2026-12-01.pdf` becomes `organized/invoices/2026/12/INV-1001_2026-12-01.pdf`.

## Proposed workflow

1. Verify local directories, permissions, runner exclusivity and journal availability.
2. Enumerate regular files in the input folder in deterministic filename order.
3. Parse and validate the document category, identifier, date and extension.
4. Build a safe, normalized destination path within the organized directory.
5. If the destination exists, compare SHA-256 hashes. Equal hashes indicate duplicate content at that destination; different hashes indicate a filename collision.
6. Move valid documents without overwriting existing files. Route unsupported, invalid, duplicate and conflicting files to a review folder.
7. Verify the destination and record processing outcomes. Preserve unresolved files for manual review.

The duplicate rule is scoped to a matching canonical destination, not a global search across all documents.

## Sample scenario

Seven fictional documents cover valid classification, duplicate content, name collision, unrecognized filename and invalid date. The expected result is three organized files and four review files. These are designed sample outcomes, not completed execution results.

## Repository contents

- [Desktop flow specification](configuration/desktop-flow-specification.json)
- [Workflow design](workflow/workflow-design.md)
- [Sample input documents](sample-data/input/)
- [Expected file manifest](sample-data/expected-output/expected-file-manifest.csv)
- [Expected summary](sample-data/expected-output/expected-summary.csv)
- [Sample file checksums](sample-data/expected-output/sample-sha256-checksums.csv)
- [Planned test cases](testing/test-cases.md)

## Implementation considerations

An actual implementation requires a compatible Windows environment, Microsoft Power Automate Desktop, appropriate filesystem permissions and an approved SHA-256 verification method. The proposed demonstration is limited to one runner, one dedicated local working volume and a nonrecursive input folder. It should not operate directly on production or shared data without separate approval and safeguards. Untrusted file types should not be opened or executed.

## Limitations

- Classification depends on the agreed naming convention; unexpected formats require manual review or further rules.
- The workflow does not inspect document content, apply OCR or infer categories with AI.
- Cross-volume moves, network shares, symbolic links and concurrent use require additional design.
- File integrity checks do not establish the authenticity or validity of business documents.
- Potential time savings and operational benefits are not measured.

## Project status and disclaimer

This independent technical portfolio demonstration represents a proposed solution. The configuration JSON is manually authored documentation, not a Microsoft-exported executable desktop flow. All documents are fictional fixtures. CSV manifests represent intended results; the checksums identify the supplied fixture bytes, not a PAD execution. Planned test cases have not been run in PAD. No live client implementation, production deployment or measured performance improvement is claimed.

**Author:** Sumit Kumar  
GitHub: [sumitkumar0303](https://github.com/sumitkumar0303)
