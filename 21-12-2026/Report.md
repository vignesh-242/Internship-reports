# JUNIOR DATA SCIENTIST INTERNSHIP - DAILY TECHNICAL REPORT

**Name:** Vigneshwaran M

**Department:** Department of Artificial Intelligence and Data Science

**Institution:** Paavai College of Engineering

**Date:** 21/12/2026 | **Day:** (DAY-05) Monday

**Topics Covered:** NumPy Fundamentals, Why NumPy is Fast, Python Virtual Environments (`venv`), Array Creation (1D, 2D, 3D), Attributes & Dtypes, Indexing & Slicing, Copy vs View, Repeating & Duplicates, Reshaping & Stacking, Vectorized Math & Axis, Broadcasting, Feature Scaling, Missing Values (`np.nan`), Sorting, Random Sampling, Linear Algebra & File I/O

**Practice File:** `NumPy_Practice.ipynb`

**Overview:** This report documents the concepts, environment setup, syntax, and Data Science use cases for **NumPy** covered on 21/12/2026. All code examples and real-world exercises have been tested and executed in `NumPy_Practice.ipynb`.

## 1. What We Learned & Importance of NumPy

**NumPy** (*Numerical Python*) is the core scientific computing library in Python. It introduces the **`ndarray`** (N-dimensional array)—a single fixed-type container that holds numbers compactly and runs mathematical operations in compiled C code.

### Why NumPy Matters in Data Science

* **The `ndarray`:** Stores homogeneous (single-type) 1D, 2D, 3D, or N-dimensional numerical data cleanly.

* **Vectorized Speed:** Runs math inside compiled C loops instead of slow Python `for` loops.

* **Foundation of the Ecosystem:** Libraries you use every day as a Data Scientist—**pandas**, **SciPy**, **scikit-learn**, and **Matplotlib**—are all built on top of NumPy.

### Why NumPy is Fast

| Operation (1 Million Numbers) | Python List | NumPy Array | 
| ----- | ----- | ----- | 
| Sum 1M numbers | 8.0 ms | 0.5 ms | 
| Square 1M numbers | 60.0 ms | 1.2 ms | 
| Add two 1M lists | 70.0 ms | 1.5 ms | 

*Note: Illustrative timings; exact results vary by machine.*

Three reasons for this speed advantage:

1. **Contiguous Memory:** Values sit side by side in memory, so the CPU reads them quickly.

2. **Compiled C Loops:** Operations execute outside the Python interpreter loop.

3. **One Data Type:** No per-item type checks are needed, unlike mixed Python lists.

## 2. Python Virtual Environments (`venv`)

A **virtual environment** is an isolated Python folder created for a specific project so its packages and versions do not conflict with other projects or your system Python.

### Why Data Scientists Use Virtual Environments

* Avoids version clashes between projects (e.g., Project A needs NumPy 1.x while Project B needs NumPy 2.x).

* Keeps your global Python installation clean.

* Makes projects reproducible via `requirements.txt` when sharing on GitHub.

### Hands-On Virtual Environment Setup (Windows PowerShell)

To practice NumPy inside an isolated workspace, I set up and activated a project-level virtual environment (`venv`) before installing NumPy and running the Jupyter notebook:

```
# 1. Verify Python installation
python --version

# 2. Create a virtual environment folder named "venv"
python -m venv venv

# 3. Activate the virtual environment (Windows PowerShell)
.\venv\Scripts\activate
# (macOS/Linux alternative: source venv/bin/activate)

# 4. Install NumPy (and ipykernel for VS Code Jupyter notebooks)
pip install numpy ipykernel

# 5. Save installed packages to requirements.txt (optional, good practice)
pip freeze > requirements.txt

# 6. Deactivate when finished
deactivate

```

*Tip: After activating, your terminal prompt shows `(venv)` at the start. Inside `venv/`, Python automatically creates `Include`, `Lib\site-packages`, `Scripts`, `.gitignore`, and `pyvenv.cfg`.*

### Verify NumPy Installation

```
import numpy as np
print(np.__version__)

```

## 3. NumPy Functions & Concepts Reference for Data Science

### 3.1 Array Creation (1D, 2D, 3D & Utility Builders)

* **Definition:** Functions to construct arrays from Python lists or generate structured numerical grids automatically.

* **Syntax:** `np.array(seq)`, `np.zeros(shape)`, `np.ones(shape)`, `np.full(shape, val)`, `np.arange(start, stop, step)`, `np.linspace(start, stop, num)`, `np.eye(n)`

* **Example:**

  ```
  import numpy as np
  
  a = np.array([1, 2, 3])          # 1D array, shape (3,)
  b = np.zeros((2, 3))             # 2D zeros, shape (2, 3)
  c = np.arange(0, 10, 2)          # Every 2nd number below 10
  d = np.linspace(0, 1, 5)         # 5 evenly spaced points from 0 to 1
  z3d = np.zeros((2, 3, 4))        # 3D array (blocks, rows, cols)
  
  ```

* **Output:**

  ```
  a -> [1 2 3] (shape (3,))
  c -> [0 2 4 6 8]
  d -> [0.   0.25 0.5  0.75 1.  ]
  z3d.shape -> (2, 3, 4)
  
  ```

* **Data Science Use Case:** Initializing model weights, creating time/axis grids for plotting, or storing multi-dimensional data like images `(height, width, channels)`.

### 3.2 Array Inspection & Attributes

* **Definition:** Properties that describe an array's structure and memory footprint.

* **Common Attributes:** `.ndim`, `.shape`, `.size`, `.dtype`, `.itemsize`, `.nbytes`, `type(arr)`

* **Example:**

  ```
  arr = np.array([[10, 20, 30], [40, 50, 60]])
  print(arr.ndim, arr.shape, arr.size, arr.dtype)
  
  ```

* **Output:**

  ```
  2 (2, 3) 6 int64
  
  ```

* **Data Science Use Case:** Quickly verifying dataset dimensions (`rows x features`) before feeding data into a machine learning model.

### 3.3 Data Types & Casting (`dtype`, `astype`)

* **Definition:** Controlling the numeric precision stored in an array.

* **Syntax:** `np.array(..., dtype=np.float32)` | `arr.astype(new_type)`

* **Example:**

  ```
  prices = np.array([199.9, 349.5]).astype(int)
  print(prices, prices.dtype)
  
  ```

* **Output:**

  ```
  [199 349] int64
  
  ```

* **Data Science Use Case:** Converting float64 features to float32 to cut memory usage in half for large ML datasets.

### 3.4 Indexing, Slicing & Boolean Masking

* **Definition:** Selecting specific elements, rows, columns, or subsets that match a condition.

* **Syntax:** `arr[row, col]`, `arr[start:stop:step]`, `arr[condition]`, `np.where(cond, x, y)`

* **Example:**

  ```
  scores = np.array([[72, 85], [90, 88], [55, 62]])
  high = scores[scores[:, 1] >= 80]       # Filter rows where col 1 >= 80
  capped = np.where(scores < 60, 60, scores)
  
  ```

* **Data Science Use Case:** Filtering records (like SQL `WHERE`), separating features `X = data[:, :-1]` and target `y = data[:, -1]`, and applying conditional rules.

### 3.5 View vs Copy, Repeating & Duplicates

* **Definition:** Managing memory sharing (`view` vs `copy`), duplicating patterns (`repeat`, `tile`), and identifying unique or duplicate values (`unique`).

* **Syntax:** `arr.copy()`, `arr.view()`, `np.repeat(arr, n)`, `np.tile(arr, reps)`, `np.unique(arr, return_counts=True)`

* **Example:**

  ```
  p = np.array([1, 2, 3])
  print(np.repeat(p, 2))               # [1 1 2 2 3 3]
  print(np.tile(p, 2))                 # [1 2 3 1 2 3]
  vals, cnt = np.unique([10, 20, 10], return_counts=True)
  
  ```

* **Data Science Use Case:** Preventing accidental mutation with `.copy()`, duplicating templates/augmentation with `tile`/`repeat`, and detecting duplicate IDs or class counts with `np.unique()`.

### 3.6 Reshaping, Flattening, Transposing & Stacking

* **Definition:** Rearranging array dimensions and combining or splitting multiple datasets.

* **Syntax:** `arr.reshape(r, c)`, `arr.T`, `arr.flatten()`, `np.vstack()`, `np.hstack()`, `np.concatenate()`, `np.split()`

* **Example:**

  ```
  mat = np.arange(1, 7).reshape(2, 3)
  print(mat.T.shape)      # (3, 2)
  print(mat.flatten())    # [1 2 3 4 5 6]
  
  ```

* **Data Science Use Case:** Turning 1D features into `(n_samples, 1)` columns for scikit-learn, adding new feature columns (`hstack`), or merging data batches (`vstack`).

### 3.7 Vectorized Math, Aggregations & `axis`

* **Definition:** Fast element-wise arithmetic and statistical summaries across the whole array or along a specific axis.

* **Axis Rule:**

  * `axis=0` → down rows (one result per **column** / feature)

  * `axis=1` → across columns (one result per **row** / record)

* **Key Functions:** `np.sum`, `np.mean`, `np.median`, `np.std`, `np.var`, `np.min`, `np.max`, `np.argmin`, `np.argmax`, `np.cumsum`

* **Data Science Use Case:** Computing feature means/standard deviations, store/customer totals, and finding the highest/lowest performing record.

### 3.8 Broadcasting & Feature Scaling

* **Definition:** Broadcasting automatically aligns arrays of different shapes during arithmetic without copying data in memory.

* **Common ML Scaling Formulas:**

  * **Min-Max Scaling:** `(x - x.min(axis=0)) / (x.max(axis=0) - x.min(axis=0))`

  * **Z-Score Standardization:** `(x - x.mean(axis=0)) / x.std(axis=0)`

* **Data Science Use Case:** Centering and scaling columns so features with large units (like salary) do not dominate smaller features (like age).

### 3.9 Handling Missing Values (`np.nan`)

* **Definition:** Detecting and imputing missing numeric entries safely.

* **Key Functions:** `np.nan`, `np.isnan(arr)`, `np.nanmean(arr)`, `np.nansum(arr)`, `np.nanmedian(arr)`

* **Example:**

  ```
  ages = np.array([22.0, np.nan, 28.0])
  ages[np.isnan(ages)] = np.nanmean(ages)  # Replace NaN with 25.0
  
  ```

* **Data Science Use Case:** Cleaning incomplete real-world CSV columns before model training.

### 3.10 Sorting, Ranking & Searching

* **Key Functions:** `np.sort(arr)`, `np.argsort(arr)` (returns indices that sort the array), `np.searchsorted()`

* **Data Science Use Case:** Finding Top-K products, highest-salary employees, or ranking predicted probabilities.

### 3.11 Random Sampling (`default_rng`)

* **Definition:** Reproducible random number generation for simulations and ML experiments.

* **Syntax:** `rng = np.random.default_rng(seed=42)` → `rng.integers()`, `rng.normal()`, `rng.choice()`, `rng.shuffle()`

* **Data Science Use Case:** Shuffling datasets, reproducible train/test splits, and Monte Carlo simulations.

### 3.12 Linear Algebra Essentials

* **Key Functions:** `A @ B` or `np.dot(A, B)`, `np.linalg.norm(v)`, `np.linalg.det(M)`, `np.linalg.inv(M)`, `np.linalg.eig(M)`

* **Data Science Use Case:** Linear regression predictions (`X @ weights + bias`), neural network layers, distance metrics (L2 norm), and PCA.

### 3.13 Saving & Loading Datasets

* **Key Functions:** `np.save("file.npy", arr)`, `np.load("file.npy")`, `np.savetxt("file.csv", arr, delimiter=",")`, `np.loadtxt("file.csv", delimiter=",", skiprows=1)`

* **Data Science Use Case:** Saving cleaned numeric datasets or preprocessed feature matrices to disk for reuse.

## 4. Python List vs NumPy Array Summary

| Feature | Python List | NumPy Array (`ndarray`) | 
| ----- | ----- | ----- | 
| **Data Types** | Can mix types (`int`, `str`, `float`) | Single fixed type (`dtype`) | 
| **Memory Layout** | Pointers scattered in memory | Contiguous block of memory | 
| **Math Operations** | Requires explicit `for` loop | Built-in vectorized math | 
| **Speed on Large Data** | Slower (interpreter overhead) | Much faster (compiled C loops) | 
| **Multi-Dimensional Support** | Nested lists (clumsy) | Native 1D, 2D, 3D, N-D support | 

## 5. Key Takeaways from 21-12-2026

* NumPy is the core engine behind Python's Data Science stack (`pandas`, `SciPy`, `scikit-learn`, `Matplotlib`).

* Always work inside a dedicated **virtual environment (`venv`)** so project dependencies stay isolated and reproducible.

* Mastering `shape`, `ndim`, `dtype`, `axis`, slicing, broadcasting, `nan` handling, `unique`, and matrix multiplication (`@`) covers the majority of everyday NumPy work in Data Science.

* All hands-on examples—progressing from 1D, 2D, and 3D basics to a complete dataset cleaning/saving workflow—are executed and documented in `NumPy_Practice.ipynb`.