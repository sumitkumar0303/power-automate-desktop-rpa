
# Microsoft Power Automate Desktop & RPA

![Power Automate Desktop and RPA Architecture](assets/power-automate-desktop-rpa-architecture.png)

## Overview

This repository presents a technical portfolio focused on Microsoft Power Automate Desktop and Robotic Process Automation (RPA).

It explores practical approaches to automating repetitive business processes through desktop flows, browser automation, PDF data extraction, Excel reporting, and document management.

The portfolio includes three documented automation demonstrations, supported by solution architecture, workflow specifications, sample data, expected outputs, and planned test cases.

## Portfolio Demonstrations

| Project | Key Capabilities | Documentation |
| --- | --- | --- |
| Invoice Data Extraction & Processing | PDF text extraction, data validation, duplicate detection, Excel automation | [View Project](demos/invoice-data-extraction-processing/) |
| Web Data Extraction & Reporting | Browser automation, pagination, data extraction, Excel reporting | [View Project](demos/web-data-extraction-reporting/) |
| Automated File & Document Management | File classification, renaming, folder organization, duplicate handling | [View Project](demos/automated-file-document-management/) |

### 1. Invoice Data Extraction & Processing

A proposed desktop automation workflow that extracts invoice information from text-based PDF documents, validates financial values, identifies duplicate records, and organizes invoice information in an Excel register.

[Explore Invoice Processing Demo](demos/invoice-data-extraction-processing/)

### 2. Web Data Extraction & Reporting

A proposed browser automation workflow that collects structured information from a fictional paginated web catalog, validates extracted records, removes duplicate entries from the report, and prepares Excel-based business reporting.

[Explore Web Data Extraction Demo](demos/web-data-extraction-reporting/)

### 3. Automated File & Document Management

A proposed desktop automation workflow that classifies, renames, and organizes documents using predefined filename rules, date validation, file integrity checks, and controlled exception handling.

[Explore Document Management Demo](demos/automated-file-document-management/)

## Technologies & Capabilities

| Technology / Capability | Purpose |
| --- | --- |
| Microsoft Power Automate Desktop | Desktop flow orchestration |
| Robotic Process Automation (RPA) | Rule-based business process automation |
| UI Automation | Desktop application interaction |
| Browser Automation | Web navigation and structured data extraction |
| PDF Processing | Invoice text and field extraction |
| Microsoft Excel | Structured records and reporting |
| File & Folder Automation | Document classification and organization |
| JSON | Technical workflow specifications |
| SHA-256 | File integrity verification |
| Error Handling | Controlled retries, logging, and manual review |

## Solution Architecture

The proposed solutions follow a common automation lifecycle:

1. Receive input from PDF documents, web applications, or local files.
2. Process inputs through Microsoft Power Automate Desktop.
3. Execute predefined extraction or classification rules.
4. Validate processed information and identify exceptions.
5. Generate structured business outputs.
6. Record processing outcomes and route exceptions for manual review.

The architecture illustration represents a conceptual solution design rather than a deployed production environment.

## Repository Structure

```text
power-automate-desktop-rpa/
├── assets/
│   └── power-automate-desktop-rpa-architecture.png
├── demos/
│   ├── invoice-data-extraction-processing/
│   ├── web-data-extraction-reporting/
│   └── automated-file-document-management/
└── README.md
```

Each demonstration includes:

- Business scenario and project objectives
- Detailed project README
- Desktop flow specification in JSON
- Workflow design documentation
- Illustrative input data
- Expected business outputs
- Exception handling and recovery considerations
- Planned test cases
- Implementation limitations

## Sample Data & Testing

| Demonstration | Sample Inputs | Planned Test Cases |
| --- | --- | ---: |
| Invoice Processing | 5 fictional PDF invoices | 15 |
| Web Data Extraction | 2 local HTML catalog pages | 15 |
| Document Management | 7 fictional PDF, TXT, and CSV files | 15 |
| **Total** | **14 sample input files** | **45** |

The sample data supports scenarios involving successful processing, invalid inputs, duplicate records, filename collisions, and technical failures.

All test cases describe planned acceptance criteria. They do not represent completed Power Automate Desktop test execution.

## Automation Design Principles

- Modular and maintainable workflow design
- Structured data extraction and validation
- Controlled and recoverable retries
- Duplicate record prevention
- File integrity and overwrite prevention
- Traceable exception handling
- Human review for unresolved cases
- Responsible handling of business data

## Business Applications

The documented automation concepts are relevant to:

- Finance and invoice processing
- Administrative operations
- Web-based data collection
- Business reporting
- Document and records management
- Repetitive back-office processes

## Implementation Considerations

Actual implementation would require a compatible Windows environment, Microsoft Power Automate Desktop, relevant application access, appropriate permissions, and environment-specific configuration.

Desktop and browser automation may require adjustments to selectors, UI elements, application versions, and execution settings.

Web automation must respect applicable access permissions, website terms, and data privacy requirements.

Additional licensing or services may be required depending on deployment architecture and execution mode.

## Project Status & Disclaimer

This repository is an independent technical portfolio developed for learning, solution design, and automation demonstration purposes.

- Portfolio documentation and illustrative sample data are available.
- Workflows represent proposed solution designs, not verified production deployments.
- JSON specifications are manually authored technical documentation, not executable Microsoft-exported desktop flows.
- Sample data is fictional, and expected outputs do not represent actual automation execution.
- Planned test cases have not been executed in Power Automate Desktop.
- No live client implementation, measured performance improvement, or verified cost savings are claimed.

This portfolio is not affiliated with or endorsed by Microsoft.

## Author

**Sumit Kumar**

Microsoft Power Automate | Copilot Studio | AI Agents | Workflow Automation | RPA

GitHub: [sumitkumar0303](https://github.com/sumitkumar0303)

## Official Resources

- [Microsoft Power Automate Documentation](https://learn.microsoft.com/en-us/power-automate/)
- [Power Automate Desktop Documentation](https://learn.microsoft.com/en-us/power-automate/desktop-flows/)
- [Microsoft Power Platform Documentation](https://learn.microsoft.com/en-us/power-platform/)
