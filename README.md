# PM-04-PS08 — Invoice Extraction & Processing Automation

> **Platform:** UiPath Studio (Windows, .NET)  
> **Type:** Process (Unattended)  
> **Version:** 1.0.0  
> **Expression Language:** Visual Basic  

---

## Overview

This automation processes a batch of PDF invoices located in a designated input folder. For each PDF, it:

1. Detects and handles unsupported files (password-protected or corrupted PDFs)
2. Extracts three key fields — **Invoice Number**, **Supplier Name**, and **Invoice Total** — using regular expressions
3. Validates the extracted data against business rules
4. Logs successfully processed invoices to `Invoice_Log.xlsx`
5. Logs all failures to `Error_Log.xlsx` with a categorised error type and message

A key design principle is **resilience**: a single bad file never stops the batch. Each PDF is processed inside its own `Try/Catch`, so the robot always continues to the next file after a failure.

---

## Folder Structure

```
PM-04-PS08/
├── Main.xaml                          # Entry point — orchestrates the batch loop
├── Workflows/
│   ├── ProcessInvoice.xaml            # Handles one PDF end-to-end
│   ├── ExtractInvoiceFields.xaml      # Regex-based field extraction
│   ├── ValidateInvoiceData.xaml       # Business-rule validation
│   ├── AppendInvoiceLog.xaml          # Writes a success row to Invoice_Log.xlsx
│   └── AppendErrorLog.xaml            # Writes a failure row to Error_Log.xlsx
├── Data/
│   ├── Input/
│   │   └── invoices/                  # Drop PDF invoices here before running
│   └── Output/
│       ├── Invoice_Log.xlsx           # Successful invoice records
│       └── Error_Log.xlsx             # Failed invoice records
└── project.json
```

---

## How It Works

### 1. `Main.xaml` — Orchestrator

The entry point. It performs the following steps:

| Step | Activity | Description |
|------|----------|-------------|
| 1 | Assign | Captures the project's current working directory (`strProjectFolder`) so no paths are hardcoded |
| 2 | Assign | Builds `strInputFolder` → `Data\Input\invoices` |
| 3 | Assign | Builds `strInvoiceLogPath` → `Data\Output\Invoice_Log.xlsx` |
| 4 | Assign | Builds `strErrorLogPath` → `Data\Output\Error_Log.xlsx` |
| 5 | Log | Logs run start with the input folder path |
| 6 | For Each File | Iterates over all `*.pdf` files in the input folder (ascending name order) |
| 6.1 | Try | Calls `ProcessInvoice.xaml` for the current file; increments `intProcessed` on success |
| 6.2 | Catch | Classifies the exception into an error type; calls `AppendErrorLog.xaml`; increments `intFailed` |
| 7 | Log | Logs final summary: `"Run complete. Processed: X \| Failed: Y"` |

**Main.xaml Variables**

| Variable | Type | Description |
|----------|------|-------------|
| `strProjectFolder` | String | Absolute path to the project root |
| `strInputFolder` | String | Path to the PDF input folder |
| `strInvoiceLogPath` | String | Full path to `Invoice_Log.xlsx` |
| `strErrorLogPath` | String | Full path to `Error_Log.xlsx` |
| `intProcessed` | Int32 | Running count of successfully processed invoices |
| `intFailed` | Int32 | Running count of failed invoices |
| `strErrorType` | String | Categorised error type for the current failure |

---

### 2. `ProcessInvoice.xaml` — Per-File Orchestrator

Called by `Main.xaml` once per PDF. Deliberately throws rather than handling its own exceptions — `Main.xaml` owns all error handling.

**Arguments**

| Name | Direction | Type | Description |
|------|-----------|------|-------------|
| `in_strPdfPath` | In | String | Full path to the PDF file |
| `in_strInvoiceLogPath` | In | String | Path to `Invoice_Log.xlsx` (passed through to `AppendInvoiceLog`) |

**Processing Steps**

1. **Get filename** — strips the folder path for clean log messages
2. **Build `.meta` path** — checks for a sibling sentinel file (`<pdfname>.meta`)
3. **Password-protected check** — if the `.meta` file exists and contains `PASSWORD_PROTECTED`, throws immediately without reading the PDF
4. **Read PDF Text** — extracts all plain text from the PDF (no OCR)
5. **Empty text check** — if the PDF returns no text, throws a `Corrupted PDF` exception
6. **Extract fields** — invokes `ExtractInvoiceFields.xaml`
7. **Validate fields** — invokes `ValidateInvoiceData.xaml`
8. **Append to log** — invokes `AppendInvoiceLog.xaml`

---

### 3. `ExtractInvoiceFields.xaml` — Regex Field Extraction

Extracts three fields from the raw PDF text using regular expressions. Throws a descriptive `Missing Field:` exception if any field cannot be found.

**Arguments**

| Name | Direction | Type | Description |
|------|-----------|------|-------------|
| `in_strPdfText` | In | String | Raw text extracted from the PDF |
| `out_strInvoiceNumber` | Out | String | Extracted invoice number (e.g. `INV-2025-2824`) |
| `out_strSupplierName` | Out | String | Extracted supplier name |
| `out_dblInvoiceTotal` | Out | Double | Extracted invoice total as a numeric value |

**Regex Patterns**

| Field | Pattern Notes |
|-------|---------------|
| Invoice Number | Matches `INV-YYYY-NNNN` after the label `Invoice Number:` (case-insensitive) |
| Supplier Name | Captures everything after `Supplier:` on the same line |
| Invoice Total | Covers four label variants (`Total:`, `Invoice Total:`, `Amount Due:`) and bare `R X.XX` amounts on their own line |

---

### 4. `ValidateInvoiceData.xaml` — Business Rule Validation

A final sanity check after extraction. Guards against edge cases that the regex might let through (e.g. a regex that technically matches but captures only whitespace). Throws a `Validation Failed:` exception on any breach.

**Arguments**

| Name | Direction | Type | Description |
|------|-----------|------|-------------|
| `in_strInvoiceNumber` | In | String | Extracted invoice number |
| `in_strSupplierName` | In | String | Extracted supplier name |
| `in_dblInvoiceTotal` | In | Double | Extracted invoice total |

**Validation Rules**

| Rule | Condition Checked |
|------|-------------------|
| Invoice Number format | Must not be empty/whitespace and must start with `INV-` |
| Supplier Name present | Must not be null or whitespace |
| Total is positive | Must be greater than `0.00` |

---

### 5. `AppendInvoiceLog.xaml` — Success Logger

Appends one row to `Invoice_Log.xlsx` for every successfully processed invoice.

**Arguments**

| Name | Direction | Type | Description |
|------|-----------|------|-------------|
| `in_strInvoiceLogPath` | In | String | Full path to `Invoice_Log.xlsx` |
| `in_strInvoiceNumber` | In | String | Invoice number |
| `in_strSupplierName` | In | String | Supplier name |
| `in_dblInvoiceTotal` | In | Double | Invoice total |
| `in_strSourceFile` | In | String | PDF filename (without path) |

**Output Schema — `Invoice_Log.xlsx`**

| Column | Description |
|--------|-------------|
| Source File | PDF filename (e.g. `INV-2025-2824.pdf`) |
| Invoice Number | Extracted invoice number |
| Supplier Name | Extracted supplier name |
| Invoice Total | Numeric total (e.g. `1775.12`) |
| Timestamp | `yyyy-MM-dd HH:mm:ss` |

---

### 6. `AppendErrorLog.xaml` — Failure Logger

Appends one row to `Error_Log.xlsx` for every failed invoice. Never throws its own exceptions.

**Arguments**

| Name | Direction | Type | Description |
|------|-----------|------|-------------|
| `in_strErrorLogPath` | In | String | Full path to `Error_Log.xlsx` |
| `in_strSourceFile` | In | String | PDF filename that failed |
| `in_strErrorType` | In | String | Categorised error type |
| `in_strErrorMessage` | In | String | Exception message detail |

**Output Schema — `Error_Log.xlsx`**

| Column | Description |
|--------|-------------|
| Source File | PDF filename |
| Error Type | One of the categories below |
| Error Message | Detail from the exception |
| Timestamp | `yyyy-MM-dd HH:mm:ss` |

---

## Error Categories

All exceptions thrown by the sub-workflows use a standardised message prefix. `Main.xaml` inspects the exception message to assign one of the following categories:

| Category | Trigger |
|----------|---------|
| `Password Protected` | A `.meta` sentinel file is found and contains `PASSWORD_PROTECTED` |
| `Corrupted PDF` | The PDF reader throws natively, returns empty text, or produces an unexpected structure |
| `Missing Field` | A regex in `ExtractInvoiceFields` fails to match Invoice Number, Supplier, or Total |
| `Validation Failed` | A business-rule check in `ValidateInvoiceData` fails |
| `Unhandled Error` | Any exception that does not match the above prefixes |

---

## Dependencies

| Package | Version |
|---------|---------|
| `UiPath.Excel.Activities` | 3.5.0-preview |
| `UiPath.PDF.Activities` | 4.1.0-preview |
| `UiPath.System.Activities` | 26.2.4 |
| `UiPath.UIAutomation.Activities` | 26.4.0-preview |

---

## Input Data

PDF invoices must be placed in:

```
Data\Input\invoices\
```

The robot processes all `*.pdf` files in that folder in ascending filename order. Sub-directories are **not** scanned.

**Special Files in the Sample Dataset**

| File | Behaviour |
|------|-----------|
| `INV-2025-0001-PASSWORD_PROTECTED.pdf` | Has a sibling `.meta` file; classified as `Password Protected` |
| `INV-2025-0000-CORRUPT.pdf` | Returns empty/unreadable text; classified as `Corrupted PDF` |
| All other `INV-*.pdf` files | Processed normally |

---

## Running the Automation

1. Ensure all PDF invoices are placed in `Data\Input\invoices\`
2. Ensure `Data\Output\Invoice_Log.xlsx` and `Data\Output\Error_Log.xlsx` exist with the correct headers (they ship with the project)
3. Open `Main.xaml` in UiPath Studio and click **Run** (or publish and run via Orchestrator)
4. At the end of the run, check the Output panel for the summary line:
   ```
   Run complete. Processed: X | Failed: Y
   ```
5. Review `Data\Output\Invoice_Log.xlsx` for successful records and `Data\Output\Error_Log.xlsx` for failures

---

## Design Decisions

- **No hardcoded paths** — all paths are built at runtime from `System.IO.Directory.GetCurrentDirectory()` using `Path.Combine`, so the project runs from any location
- **Try/Catch inside the loop** — placing the exception handler inside the `For Each File` loop (not around it) is what allows the batch to continue after a single failure
- **Separation of concerns** — extraction, validation, and logging are each in their own workflow, making them individually testable and the orchestrator easy to read
- **Standardised exception messages** — every `Throw` activity uses a consistent prefix (`Missing Field:`, `Validation Failed:`, etc.) so `Main.xaml`'s classifier can route errors without fragile string parsing
- **Password-protected simulation** — a sibling `.meta` file containing `PASSWORD_PROTECTED` is the dataset's convention for simulating locked PDFs, avoiding the need to actually encrypt test files

---

*Author: Estian Visagie*
