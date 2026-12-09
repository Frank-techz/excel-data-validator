
# Excel Data Validator

A reusable skill for checking and cleaning Excel spreadsheets before reporting or further analysis.

## What it does

- Removes duplicate records and unnecessary spaces.
- Identifies missing values and conflicting IDs.
- Corrects numeric and date formats.
- Preserves identifiers with leading zeros.
- Flags questionable records for review.
- Produces a cleaned workbook with a change log.

## Example

The following is an excerpt from an invoice test.

### Input

| Invoice ID | Amount |
|---|---:|
| 00101 | "125.50" |
| 00102 | -40 |
| 00103 | 0 |
| 00104 | " 89.25 " |
| 00105 | 50 |

### Validated records

| Invoice ID | Amount |
|---|---:|
| 00101 | 125.50 |
| 00104 | 89.25 |
| 00105 | 50.00 |

### Exceptions

| Invoice ID | Reason |
|---|---|
| 00102 | Negative amount |
| 00103 | Zero amount |

Both exception records were preserved for review.

## Initial testing

The first version was tested on three separate workbooks containing fictional customer, order and invoice records.

| Dataset | Input | Validated | Exceptions | Removed |
|---|---:|---:|---:|---:|
| Customers | 5 | 2 | 2 | 1 |
| Orders | 5 | 2 | 3 | 0 |
| Invoices | 5 | 3 | 2 | 0 |
| Total | 15 | 7 | 7 | 1 |

All 15 records were accounted for.

## Changes after testing

The initial tests revealed unclear rules for required fields, conflicting IDs, date formats and zero amounts.

The instructions were revised to define these cases, protect numeric identifiers, document assumptions and require a final validation pass.

## Installation and use

Download the excel-data-validator folder from this repository.

For Codex, place the folder inside .agents/skills/ in your project and start a new session.

For manual use in other AI tools, provide SKILL.md and upload the Excel workbook.

Example request:

"Check this Excel workbook for duplicates, missing values and invalid formats. Return a cleaned workbook and validation report."

The tool must support reading and writing Excel files.

## Final verification

The revised skill was installed in Codex and tested without explicitly naming it in the prompt.

- Automatic skill discovery: Passed
- Skill execution: Passed
- Record reconciliation: Passed
- Identifier preservation: Passed
- All four required worksheets generated: Passed

The skill can be downloaded from this repository and used independently in Codex.

## Limitations

Business-specific validation rules may require additional information. Complex formulas and workbook structures should be reviewed manually.

## License

MIT
