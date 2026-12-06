# Sahulat customer data cleaning (Data track)

Run: `python clean_customers.py data/customers_messy.csv output` then `python test_cleaning.py`

## Cleaning steps and before/after counts (customers_messy.csv)
| Step | Before | After |
|---|---|---|
| 1. Standardise area names (distinct values: spaces, CAPS, "Gulshan e Iqbal") | 30 | 12 |
| 2. Standardise city (KHI -> Karachi), distinct values | 2 | 1 |
| 3. Parse dates to YYYY-MM-DD (invalid dates) | 0 | 0 |
| 4. Validate phones as 03XX-XXXXXXX (invalid) | 0 | 0 |
| 5. Missing emails: kept blank, flagged in `email_missing` (not invented) | 42 | 42 flagged (40 after dedupe) |
| 6. Standardise gender / language (unmapped) | 0 | 0 |
| 7. Remove duplicate rows | 1225 | 1200 |

This file has no price or amount columns, so those cleaning types do not apply; the date and phone parsers are still in place for the other Sahulat files.

## Charts (insights)
1. chart1_customers_by_area.png: Korangi has the most customers (115), Nazimabad the fewest (86).
2. chart2_signups_by_month.png: Signups peaked in 2025-02 with 81 new customers.
3. chart3_language.png: Urdu is the most common language (35% of customers).

## Error handling
Missing file, empty file, wrong columns, unwritable output: friendly message, exit code 1, no crash. Bad dates/phones/emails become blank instead of raising.

## Test cases
| # | Type | Input | Expected | Actual |
|---|---|---|---|---|
| 1 | Normal | " Clifton ", "Gulshan e Iqbal", "KHI", "03325943781", "18/06/2026" | Clifton, Gulshan-e-Iqbal, Karachi, 0332-5943781, 2026-06-18 | Pass |
| 2 | Invalid | "not a date", "12345", "abc@", "Atlantis" | All return blank (None), no crash | Pass |
| 3 | Edge | Same customer twice, differing only by spaces/case/KHI; empty email | 1 row kept; email blank and flagged | Pass |
| 4 | File errors | Missing, empty and wrong-column files | Friendly ValueError message | Pass |

## Flowchart
See output/flowchart.png
