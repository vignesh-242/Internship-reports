# JUNIOR DATA SCIENTIST INTERNSHIP - DAILY TECHNICAL REPORT

**Name:** Vigneshwaran M

**Department:** Department of Artificial Intelligence and Data Science

**Institution:** Paavai College of Engineering

**Date:** 31/12/2026 | **Day:** Thursday

**Topics Covered:** Pandas Fundamentals — DataFrame Creation (`pd.DataFrame`, `pd.Series`, `pd.read_csv`, `pd.read_excel`), Operations (`head`, `tail`, `info`, `describe`, `shape`, `columns`, `dtypes`), Selection (`iloc`, `loc`, `at`, `iat`, `query`), and Missing Data (`isnull`, `fillna`, `dropna`)

**Practice File:** `Practice_File_31-12-2026.ipynb`

**Overview:** This report covers all 19 core Pandas functions introduced across today's four topics—what each function does, why it matters in real-world Data Science workflows, and its concise syntax. Each function is practiced inside `Practice_File_31-12-2026.ipynb` with **2 simple examples** and **5 real-time / PrepInsta-style problems** (133 executed problem cells total, 0 errors).

## 1. Topic 1: DataFrame Creation

Creating structured tabular data is the entry point of every Pandas workflow—whether building tables from Python objects/NumPy arrays or ingesting external CSV and Excel files.

### 1.1 `pd.DataFrame()`
* **What it is:** Creates a 2D labeled table (rows × columns) from dictionaries, lists, tuples, or NumPy arrays.
* **Why it is used:** Core data structure for cleaning, aggregating, and analyzing structured datasets.
* **Syntax:** `pd.DataFrame(data, index=..., columns=...)`

### 1.2 `pd.Series()`
* **What it is:** Creates a 1D labeled array (similar to a single DataFrame column).
* **Why it is used:** Ideal for single-metric tracking, vectorized math, value counting, and boolean filtering.
* **Syntax:** `pd.Series(data, index=..., name=...)`

### 1.3 `pd.read_csv()`
* **What it is:** Loads comma- or custom-delimited text files (CSV/TSV) into a DataFrame.
* **Why it is used:** Most common way to ingest datasets; supports `usecols`, `nrows`, `index_col`, `sep`, and `na_values`.
* **Syntax:** `pd.read_csv('students_sample.csv', usecols=['name', 'marks'])`

### 1.4 `pd.read_excel()`
* **What it is:** Loads `.xlsx` spreadsheets into a DataFrame (requires `openpyxl`).
* **Why it is used:** Reads business reports, multi-sheet workbooks (`sheet_name=None`), and selected column ranges directly into Python.
* **Syntax:** `pd.read_excel('sales_sample.xlsx', sheet_name='Sales')`

## 2. Topic 2: Operations (Inspection & Profiling)

Before modifying or analyzing a dataset, Data Scientists inspect sample rows, dimensions, schemas, data types, and summary distributions.

### 2.1 `df.head(n)`
* **What it is:** Returns the first `n` rows (default `5`).
* **Why it is used:** Quick visual check after loading or sorting descending to inspect top records.

### 2.2 `df.tail(n)`
* **What it is:** Returns the last `n` rows (default `5`).
* **Why it is used:** Verifies trailing rows, recently appended entries, or bottom-ranked records.

### 2.3 `df.info()`
* **What it is:** Prints column names, non-null counts, data types, and memory usage.
* **Why it is used:** Fastest single-command schema audit to detect missing data and incorrect dtypes.

### 2.4 `df.describe()`
* **What it is:** Computes count, mean, std, min, quartiles (`25%`, `50%`, `75%`), and max for numeric columns (or frequency summaries with `include='object'` / `include='all'`).
* **Why it is used:** Spots outliers, skewed distributions, and unexpected ranges immediately.

### 2.5 `df.shape`
* **What it is:** Returns a `(rows, columns)` tuple.
* **Why it is used:** Confirms row loss during cleaning, feature count changes, and train/test split sizes.

### 2.6 `df.columns`
* **What it is:** Returns the column label index.
* **Why it is used:** Standardizes headers (trim/lowercase/underscore), validates schemas, and reorders features.

### 2.7 `df.dtypes`
* **What it is:** Lists the storage type of each column (`int64`, `float64`, `object`, `datetime64`, `category`).
* **Why it is used:** Catches numeric-as-text bugs and enables memory optimization via type casting.

## 3. Topic 3: Selection & Filtering

Precise row/column slicing and conditional filtering allow targeted lookups, cohort analysis, and safe in-place updates.

### 3.1 `df.iloc[]` (Position-Based)
* **What it is:** Selects rows and columns strictly by integer positions (`0`-based).
* **Why it is used:** Pagination, reverse slicing, positional sampling, and ML `X`/`y` feature-target splits.

### 3.2 `df.loc[]` (Label & Boolean-Based)
* **What it is:** Selects rows and columns by index/column labels or boolean masks (inclusive slicing).
* **Why it is used:** Safe conditional filtering, ID lookups, and targeted value assignment (`tmp.loc[mask, 'salary'] = ...`).

### 3.3 `df.at[]` (Fast Scalar by Label)
* **What it is:** Reads or updates a single cell using row and column labels.
* **Why it is used:** Faster than `loc` when reading or fixing one specific scalar value.

### 3.4 `df.iat[]` (Fast Scalar by Position)
* **What it is:** Reads or updates a single cell using integer positions.
* **Why it is used:** Fastest single-cell positional access for tight loops and grid lookups.

### 3.5 `df.query()` (Readable Filter Expressions)
* **What it is:** Filters rows using clean SQL-like string expressions (supports `@variable` injection).
* **Why it is used:** Makes multi-condition business filters much easier to read than nested bracket masks.

## 4. Topic 4: Missing Data Handling

Real-world datasets frequently contain `NaN` values from logger glitches, skipped entries, or joins. Detecting and handling them intentionally preserves analytical accuracy.

### 4.1 `df.isnull()`
* **What it is:** Returns a boolean mask marking missing (`NaN`/`None`) cells as `True`.
* **Why it is used:** Combines with `.sum()` or `.any()` to measure missing counts, percentages, and incomplete rows.

### 4.2 `df.fillna()`
* **What it is:** Replaces missing values with constants, medians, means, modes, group-wise statistics, or forward-fill (`ffill`).
* **Why it is used:** Preserves valid rows when imputation is domain-appropriate (e.g., filling missing discounts with `0` or prices with category medians).

### 4.3 `df.dropna()`
* **What it is:** Removes rows or columns containing missing values using `subset`, `how='all'`, `thresh`, or `axis=1`.
* **Why it is used:** Drops unusable records safely (such as rows missing a required key column) while tracking data retention rate.

## 5. Quick Reference Summary

| Topic | Functions Covered | Count | Practice Examples in Notebook |
| :--- | :--- | :---: | :---: |
| **DataFrame Creation** | `pd.DataFrame()`, `pd.Series()`, `pd.read_csv()`, `pd.read_excel()` | 4 | 4 × (2 simple + 5 real-time) = **28** |
| **Operations** | `head()`, `tail()`, `info()`, `describe()`, `shape`, `columns`, `dtypes` | 7 | 7 × (2 simple + 5 real-time) = **49** |
| **Selection** | `iloc[]`, `loc[]`, `at[]`, `iat[]`, `query()` | 5 | 5 × (2 simple + 5 real-time) = **35** |
| **Missing Data** | `isnull()`, `fillna()`, `dropna()` | 3 | 3 × (2 simple + 5 real-time) = **21** |
| **Total** | **19 core Pandas functions** | **19** | **133 executed cells (0 errors)** |

## 6. Mini-Project Applied Today

Alongside today's practice notebook, these same four Pandas topics were combined with NumPy in the standalone mini-project **Solar Microgrid & Energy Load Analyzer** (`https://github.com/vignesh-242/solar-microgrid-analyzer`), organized around five operational questions rather than isolated function calls.
