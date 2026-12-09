---
name: excel-data-validator
description: Use this skill whenever a user asks to check, clean, validate or audit an Excel spreadsheet or XLSX workbook for data quality issues. Detect duplicates, missing values, conflicting IDs, incorrect dates, invalid amounts and formatting errors. Return a cleaned workbook and validation report.
---


# Excel Data Validator

## Before cleaning

- Keep the original workbook unchanged.
- Process each data worksheet separately.
- Use any validation rules supplied by the user first.
- If required fields are not specified, treat named data columns as required and document this assumption.
- Treat columns named ID or ending in ID as candidate identifiers. Check uniqueness only when a unique key is specified or reasonably inferred. Report inferred keys.

## Validation rules

1. Trim leading and trailing spaces from text values.
2. Remove identical rows after trimming, keeping the first occurrence. Use case-sensitive comparison.
3. Flag all records with conflicting values under the same unique ID.
4. Flag blank required fields. Never invent missing information.
5. Convert plain numeric text in numeric columns to numbers. Preserve IDs, ZIP codes, phone numbers and account numbers as text.
6. Store unambiguous dates as Excel dates displayed as YYYY-MM-DD. Flag ambiguous dates unless the user specifies the date convention.
7. Flag amounts less than or equal to zero in invoice and order amount columns unless the user specifies otherwise. Allow documented refunds and credit notes.
8. Preserve formulas. If removing or moving rows would break formula references, flag those rows instead.
9. Move unresolved records to Exceptions. Do not include them in Cleaned Data.
10. Record every correction, removed duplicate and unresolved issue with its original worksheet and row number.

## Output

Create a new Excel workbook with four worksheets:

- Cleaned Data: Records that pass validation.
- Exceptions: Unresolved records, original row numbers and reasons.
- Change Log: Original value, updated value, location and action taken.
- Summary: Original row count, validated rows, corrected rows, corrected cells, removed duplicates, exception rows and assumptions.

Include the source worksheet name when processing multiple sheets. Keep different column layouts separate within the output worksheets.

Count each affected row once per summary category. Count each corrected cell once, even if several operations were needed.

## Final checks

Run validation again on the cleaned data.

Confirm that:

Original rows = Validated rows + Exception rows + Removed duplicates

Check that identifiers, leading zeros and formulas have been preserved.

Report any rules that could not be applied and any remaining issues. Never claim that a workbook is fully validated when checks remain unresolved.
