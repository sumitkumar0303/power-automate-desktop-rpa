# Web Data Extraction & Reporting
![Web Data Extraction & Reporting Architecture](../../assets/web-data-extraction-reporting-architecture.png)
## Overview

This portfolio demonstration documents a proposed Microsoft Power Automate Desktop workflow for collecting structured records from a permitted web source, validating the extracted information, and producing an Excel report. A fictional two-page product catalog is included as a reproducible local input fixture rather than relying on a live third-party website.

## Business scenario

Operations teams may need to collect product, inventory or service information repeatedly from authorized web applications. Manual copying into spreadsheets can introduce duplicates, inconsistent formats and missing records. This design explores a controlled browser workflow that separates extraction, validation and reporting.

## Objectives

- Navigate a paginated web catalog using browser automation.
- Extract structured records using stable table and navigation elements.
- Validate data types, normalize text and identify duplicates.
- Generate a structured Excel product report and processing summary.
- Record exceptions and handle recoverable browser or file errors.

## Technologies and capabilities

| Capability | Proposed purpose |
| --- | --- |
| Microsoft Power Automate Desktop | Desktop flow orchestration |
| Browser automation | Navigation, element capture and page extraction |
| Text and conditional processing | Normalization and validation |
| Excel automation | Report creation, saving and verification |
| Logging and error handling | Traceability and bounded retries |

## Workflow

1. Configure the authorized start URL, permitted origin, output directory and run limits.
2. Open the catalog and wait for the table and navigation elements.
3. Extract each page's product rows into a temporary collection.
4. Normalize identifiers, validate prices and availability, and reject duplicate product IDs.
5. Follow the next-page link until the explicit end marker is reached.
6. Create a fresh Excel workbook only after successful traversal.
7. Save the product report and summary, record exceptions, and close owned sessions.

If a page fails to load, the proposed flow retries recoverable errors up to twice. Schema changes, unexpected navigation or repeated pages stop the run rather than producing a misleading complete report.

## Data fields

| Field | Description |
| --- | --- |
| Product ID | Normalized unique identifier |
| Product Name | Displayed product name |
| Category | Catalog grouping |
| Price (USD) | Nonnegative numeric price; zero is accepted |
| Availability | In Stock or Out of Stock |
| Source Page | Page number used for traceability |

## Sample scenario

The supplied offline catalog includes two HTML pages containing seven rows. One price is intentionally invalid and one product appears twice. The expected result is five valid unique products, four in stock and one out of stock. These are planned fixture outcomes, not measurements from an executed desktop flow.

## Repository contents

- [Desktop flow specification](configuration/desktop-flow-specification.json)
- [Workflow design and local fixture setup](workflow/workflow-design.md)
- [Sample catalog page 1](sample-data/input/catalog-page-1.html)
- [Sample catalog page 2](sample-data/input/catalog-page-2.html)
- [Expected product report](sample-data/expected-output/expected-product-report.csv)
- [Expected exception records](sample-data/expected-output/expected-exceptions.csv)
- [Expected summary](sample-data/expected-output/expected-summary.csv)
- [Planned test cases](testing/test-cases.md)

## Implementation requirements

A compatible Windows environment, Microsoft Power Automate Desktop, a supported browser and its required automation configuration, Microsoft Excel desktop application, and appropriate access permissions would be needed. Browser selectors must be captured or adjusted in the target environment. The supplied HTML pages are static demonstration fixtures; a local HTTP server can serve them during future implementation.

## Limitations and responsible use

- The design assumes a stable tabular layout and explicit pagination.
- Dynamic JavaScript interfaces, authentication, CAPTCHA and changing selectors may require additional design.
- Access controls must never be bypassed. Use only authorized sources and follow their usage restrictions and data privacy requirements.
- Excel is suitable for the small demonstration dataset; larger volumes may require a database or alternative integration.
- Potential efficiency benefits are not measured results.

## Project status and disclaimer

This independent portfolio demonstration presents a proposed solution. The JSON specification is manually authored documentation, not a Microsoft-exported or executable desktop flow. Sample data is fictional, and expected CSV files represent target outputs rather than actual run results. Planned test cases have not been executed in Power Automate Desktop. No production deployment, client implementation, certification or performance improvement is claimed.

**Author:** Sumit Kumar  
GitHub: [sumitkumar0303](https://github.com/sumitkumar0303)
