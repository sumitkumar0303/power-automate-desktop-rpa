# Browser Automation Workflow Design

## Local fixture preparation

The input files are self-contained HTML documents with no external network dependencies. Download both pages into the same local directory. For a future browser automation implementation, optionally serve that directory using:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/catalog-page-1.html`. The command is optional, requires Python and exposes files in the selected directory only on localhost. Stop the server when finished. GitHub source preview is not a substitute for the local rendered catalog. There is no requirement to scrape any third-party website.

## Proposed flow stages

| Stage | Action family | Design details |
| --- | --- | --- |
| Start | Variables, files, browser | Set permitted origin, page limit, run ID and writable log. Launch owned browser session. |
| Extract | Browser web data extraction | Wait for #product-catalog; extract rows from the body, map five column headings explicitly. |
| Validate | Text, conditions | Trim IDs, normalize case, parse price as decimal; reject empty or invalid fields and unexpected availability. |
| Deduplicate | Collection, conditions | Keep the first valid ID, log duplicate and flag conflicting values; maintain a run-scoped set. |
| Navigate | Browser actions | Inspect #next-page or #end-of-catalog. Only follow allowlisted origin; wait for content change, track visited pages and cap at ten. |
| Report | Excel automation | After confirmed completion, write accepted rows to Products and metrics to Summary, with numeric prices and literal-text IDs. Verify headers, row counts and save. |
| Finish | File handling, logging | Publish run-specific report without overwrite; record rejected rows and status; safely close owned sessions. |

## Exceptions and safety

Use up to two retries after the initial attempt for transient page loading or file access failures. A malformed row receives no retry and is recorded with source page, product ID and reason. Unexpected schema, repeated navigation or unauthorized origin stops the run as incomplete. Keep the previous complete report intact. Never silently publish a partial report as complete. On ambiguous workbook save, reopen and verify before any retry. Do not retain credentials or unnecessary data in logs. Write untrusted strings as literal text, not Excel formulas.

## Planned baseline

Start with empty staging data and process page 1 followed by page 2. The expected register, exception and summary CSV files are manually authored target snapshots. Actual Excel formatting and workbook generation require implementation in PAD. They are not execution evidence.
