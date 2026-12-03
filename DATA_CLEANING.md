# Data Cleaning Log: NBFC Loan Dataset

This document lists every cleaning step applied to the raw NBFC loan dataset, with the problem found, the fix, and the reason for it.

**Raw file:** `nbfc_loan_capstone_dataset.csv` (10,000 rows x 26 columns)
**Cleaned file:** `nbfc_clean.csv` (9,960 rows x 28 columns)

> The dataset is synthetic, so findings describe this dataset and not real customers.

---

## Summary

| Step | Problem found | Fix | Result |
|------|---------------|-----|--------|
| 1 | Duplicate loan records | Dropped exact duplicates | 40 rows removed |
| 2 | Inconsistent city names | Trimmed, title-cased, mapped aliases | 93 to 24 unique values |
| 3 | Inconsistent gender labels | Trimmed, lower-cased, mapped | 8 to 2 unique values |
| 4 | Inconsistent employment labels | Trimmed, lower-cased, mapped | 25 to 5 unique values |
| 5 | Impossible ages | Set to blank | 10 values fixed |
| 6 | Income entered 10x too large | Corrected using FOIR | 15 values fixed |
| 7 | Credit score of -1 | Flagged, then set to blank | 226 placeholders fixed |
| 8 | Blank card utilisation | Filled with 0 and added a flag | 2,774 blanks handled |
| 9 | Blank education | Filled with "Unknown" | 400 blanks handled |
| 10 | FOIR affected by wrong income | Recalculated | Consistent with corrected income |

---

## Step-by-step

### 1. Duplicate rows
- **Problem:** 40 rows were exact duplicates (the same 40 application IDs appeared twice).
- **Fix:** Dropped duplicates and kept the first copy.
- **Why:** The same loan counted twice would bias default rates, averages and model training.

### 2. City names
- **Problem:** The `city` column had 93 unique values because of extra spaces, mixed capitalisation and alternate names (Hyd, Bangalore, Calcutta, New Delhi).
- **Fix:** Removed spaces, applied title case, and mapped `Hyd` to `Hyderabad`, `Bangalore` to `Bengaluru`, `Calcutta` to `Kolkata`, and `New Delhi` to `Delhi`.
- **Result:** 24 unique cities.
- **Why:** One city written several ways would be counted as several cities in any group-by analysis.

### 3. Gender labels
- **Problem:** 8 spellings of two values (`F`, `Female`, `Female `, `female`, `M`, `MALE`, `Male`, `male`).
- **Fix:** Trimmed spaces, lower-cased, and mapped `m` to `male` and `f` to `female`.
- **Result:** 2 unique values.
- **Why:** Consistent labels give correct group counts and correct encoding for models.

### 4. Employment type labels
- **Problem:** 25 spellings of 5 categories (extra spaces and mixed capitalisation).
- **Fix:** Trimmed, lower-cased, then mapped to the standard names: Salaried Private, Salaried Government, Self Employed Business, Self Employed Professional, Gig or Informal.
- **Result:** 5 unique values.
- **Why:** Employment type is one of the strongest default signals, so it must be clean.

### 5. Impossible ages
- **Problem:** 10 ages outside 18 to 75 (values such as 0, 3, 4, 5, 118, 150, 200, 250).
- **Fix:** Set these to blank (NaN) instead of guessing.
- **Why:** A borrower cannot be 3 or 250 years old. Blanks are filled with the median later, inside the model pipeline.

### 6. Income typing errors (10x too large)
- **Problem:** Some incomes looked far too high (the maximum was 12,15,000 per month).
- **Check:** FOIR = (existing EMI + proposed EMI) / income x 100, so income can be recalculated from FOIR. 15 rows disagreed with this by more than 5%, and in all 15 the recorded income was exactly 10 times the implied income.
- **Fix:** Replaced the 15 wrong incomes with the income implied by FOIR (rounded to the nearest 1,000). The maximum income after the fix is 5,92,500.
- **Why:** The error pattern was a consistent extra zero, so it could be corrected with evidence from another column rather than removed or guessed.

### 7. Credit score of -1
- **Problem:** 226 rows had a credit score of -1, which is a placeholder and not a real score. About 343 more rows were blank.
- **Fix:**
  1. Created a flag column `credit_score_missing` (1 if blank or below 300) so the information is not lost.
  2. Converted -1 to blank (NaN).
- **Check:** The default rate for customers with a missing score was 9.1% against 12% overall, so missing scores do not signal higher risk.
- **Why:** Leaving -1 would be treated as a real (very low) score and distort averages and models. Remaining blanks are filled with the median after the train/test split, so test data never influences the fill value.

### 8. Credit card utilisation blanks
- **Problem:** 2,774 rows (27.7%) were blank.
- **Check:** Customers with a blank had a clearly lower average credit score (about 631 vs 683), so the blanks were not random. They most likely represent customers with no credit card.
- **Fix:** Filled blanks with 0 (no card means no usage) and created a flag column `has_credit_card` (1 if a value existed, 0 if not).
- **Why:** Filling with 0 is logical for "no card", and the flag lets the model still tell these customers apart.

### 9. Education blanks
- **Problem:** 400 blanks.
- **Fix:** Filled with the label `Unknown`.
- **Why:** Treating "not provided" as its own category avoids inventing a value.

### 10. FOIR recalculation
- **Problem:** FOIR depended on income, and some incomes were wrong.
- **Fix:** Recalculated `foir_pct` = (existing EMI + proposed EMI) / monthly income x 100, using the corrected income.
- **Why:** Keeps FOIR consistent with the corrected income values.

---

## Blanks left on purpose

Some values stay blank after cleaning. They are not filled here, because filling them before the train/test split would let information from the test data leak into training. They are filled with the median inside the model pipeline instead.

| Column | Blanks remaining |
|--------|------------------|
| age | 10 |
| dependents | 99 |
| years_in_current_work | 298 |
| monthly_income_inr | 199 |
| credit_score | 567 |
| foir_pct | 199 |

Income and FOIR are blank in the same rows, so a missing income cannot be recovered from FOIR. These rows get the median.

## New columns added

| Column | Meaning |
|--------|---------|
| `credit_score_missing` | 1 if the credit score was blank or -1 |
| `has_credit_card` | 1 if the customer had a card utilisation value, 0 otherwise |

## Before and after

| | Raw | Cleaned |
|---|-----|---------|
| Rows | 10,000 | 9,960 |
| Columns | 26 | 28 |
| Duplicate rows | 40 | 0 |
| Unique cities | 93 | 24 |
| Unique gender values | 8 | 2 |
| Unique employment types | 25 | 5 |
| Ages outside 18 to 75 | 10 | 0 |
| Maximum monthly income | 12,15,000 | 5,92,500 |

## Tools
Python, Pandas, NumPy (Jupyter Notebook)
