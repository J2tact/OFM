---
name: xlsx
description: "Use this skill any time a spreadsheet file is the primary input or output — opening, reading, editing, or creating .xlsx, .xlsm, .csv, or .tsv files. Triggers include: adding columns, computing formulas, formatting, charting, cleaning data, or converting tabular formats. The deliverable must be a spreadsheet file."
source: https://github.com/anthropics/skills/tree/main/skills/xlsx
author: Anthropic (official)
vetted: true
verdict: INSTALL - Official Anthropic skill, no API keys, uses pandas/openpyxl locally
---

# XLSX Skill

## Output Requirements

### All Excel Files
- Use professional fonts (Arial, Times New Roman) unless told otherwise
- **ZERO formula errors** — #REF!, #DIV/0!, #VALUE!, #N/A, #NAME? are unacceptable
- Preserve existing template styles exactly when modifying files

### Financial Models — Color Coding
- **Blue text** (0,0,255): Hardcoded inputs users will change
- **Black text** (0,0,0): ALL formulas and calculations
- **Green text** (0,128,0): Links from other worksheets
- **Red text** (255,0,0): External links to other files
- **Yellow background** (255,255,0): Key assumptions needing attention

### Number Formatting
- Years: format as text strings ("2024" not "2,024")
- Currency: $#,##0 — always specify units in headers ("Revenue ($mm)")
- Zeros: use "-" via number formatting
- Percentages: 0.0% format (one decimal)
- Negative numbers: parentheses (123) not minus -123

## CRITICAL: Always Use Formulas, Not Hardcoded Values

```python
# ❌ WRONG — hardcoding calculated values
total = df['Sales'].sum()
sheet['B10'] = total  # Don't do this

# ✅ CORRECT — use Excel formulas
sheet['B10'] = '=SUM(B2:B9)'
sheet['C5'] = '=(C4-C2)/C2'  # Growth rate
sheet['D20'] = '=AVERAGE(D2:D19)'
```

## Reading and Analyzing Data

```python
import pandas as pd

# Read Excel
df = pd.read_excel('file.xlsx')          # First sheet
all_sheets = pd.read_excel('file.xlsx', sheet_name=None)  # All sheets

# Analyze
df.head()       # Preview data
df.info()       # Column info and types
df.describe()   # Statistics

# Write back
df.to_excel('output.xlsx', index=False)
```

## Creating New Excel Files

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment

wb = Workbook()
sheet = wb.active

# Data and formulas
sheet['A1'] = 'Revenue'
sheet['B1'] = 1000
sheet['B10'] = '=SUM(B2:B9)'   # Always use formulas

# Formatting
sheet['A1'].font = Font(bold=True, color='FF0000')
sheet['A1'].fill = PatternFill('solid', start_color='FFFF00')
sheet['A1'].alignment = Alignment(horizontal='center')
sheet.column_dimensions['A'].width = 20

wb.save('output.xlsx')
```

## Editing Existing Files

```python
from openpyxl import load_workbook

wb = load_workbook('existing.xlsx')
sheet = wb.active  # or wb['SheetName']

# Modify
sheet['A1'] = 'New Value'
sheet.insert_rows(2)   # Insert row at position 2
sheet.delete_cols(3)   # Delete column 3

# Multiple sheets
for sheet_name in wb.sheetnames:
    sheet = wb[sheet_name]
    print(f"Processing: {sheet_name}")

wb.save('modified.xlsx')
```

## Workflow

1. **Choose tool**: pandas for data analysis, openpyxl for formulas/formatting
2. **Create/Load**: Create new or load existing file
3. **Modify**: Add data, formulas, formatting
4. **Save**: Write to file
5. **Recalculate** (MANDATORY when using formulas):
   ```bash
   python scripts/recalc.py output.xlsx
   ```
6. **Fix errors**: If `status` is `errors_found`, fix and recalculate again

## Formula Construction Rules

- Place ALL assumptions in separate assumption cells
- Use cell references: `=B5*(1+$B$6)` not `=B5*1.05`
- Verify all ranges are correct
- Test with edge cases (zeros, negatives)
- Document hardcoded values with source comments

## Common Use Cases for DRVN

```
Analyze my Shopify sales export (CSV) — show revenue by product, 
conversion rate trends, and top performing days
```

```
Create a financial model for DRVN store: 
- Inputs: ad spend, conversion rate, AOV, COGS
- Outputs: revenue, profit, ROAS by month
- Color code assumptions in blue, formulas in black
```

```
Clean up this supplier pricing spreadsheet — 
standardize the columns, calculate margins, flag items under 40% margin
```
