
---
name: excel-data-validator
description: Validates and cleans Excel spreadsheets. Use when checking data quality, finding duplicates, correcting formats, or preparing spreadsheets for reporting.
---

# Excel Data Validator

## Validation rules

1. Preserve the original spreadsheet.
2. Remove leading and trailing spaces from text values.
3. Remove exact duplicate rows, keeping the first occurrence.
4. Flag duplicate IDs with conflicting records for manual review.
5. Flag missing values in required columns. Never invent missing data.
6. Convert numbers stored as text into numeric values, except identifiers with leading zeros.
7. Standardize unambiguous dates to YYYY-MM-DD. Flag ambiguous dates.
8. Flag negative amounts in columns that require positive values.
9. Preserve formulas and existing valid records.
10. Record every correction and unresolved issue.

## Output

Produce a cleaned spreadsheet containing:

- Cleaned Data: Validated records.
- Exceptions: Records requiring manual review.
- Change Log: Original values, corrected values and reasons.
- Summary: Total records, duplicates removed, errors corrected and unresolved issues.

## Final checks

Reconcile the original and final row counts.
Never silently discard conflicting records.
Report any validation rules that could not be applied.

