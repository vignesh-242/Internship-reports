# JUNIOR DATA SCIENTIST INTERNSHIP - DAILY TECHNICAL REPORT

**Name:** Vigneshwaran M  
**Department:** Department of Artificial Intelligence and Data Science  
**Institution:** Paavai College of Engineering  
**Date:** 28/12/2026 | **Day:** (DAY-08) Monday  
**Topics Covered:** NumPy Linear Algebra — Dot Product & Matrix Multiplication, Transpose & Trace, Determinant, Inverse & Pseudoinverse, Identity/Diagonal/Triangular Matrices, Matrix Rank, Norms, Solving Linear Equations, Eigenvalues & Eigenvectors, Singular Value Decomposition (SVD)  
**Practice File:** `Practice_File_28-12-2026.ipynb`  
**Overview:** This report summarizes the core Linear Algebra operations in NumPy (`numpy.linalg`), explaining what each function does, why it matters in Data Science and Machine Learning, its syntax, and a concise example. All 50 practice problems are implemented and executed in `Practice_File_28-12-2026.ipynb`.

---

## 1. What Is Linear Algebra & Why It Matters in Data Science

**Linear Algebra** is the branch of mathematics dealing with **vectors**, **matrices**, and **linear transformations**. Every dataset, image, embedding, and model weight in Machine Learning is represented as a vector or matrix—making `numpy.linalg` essential for:

- **Prediction:** Linear Regression (`X @ w + b`) and Neural Network layers.
- **Similarity & Distance:** Cosine similarity, KNN, K-Means, and recommender systems.
- **Regularization:** L1 (Lasso) and L2 (Ridge) penalties using vector norms.
- **Dimensionality Reduction:** PCA (Eigenvalues) and SVD (image compression, topic modeling).

---

## 2. Core NumPy Linear Algebra Functions

### 2.1 Dot Product & Matrix Multiplication (`np.dot`, `@`, `np.matmul`)
- **What it is:** Computes the sum of element-wise products for vectors, or row-by-column products for matrices (`(m, k) @ (k, n) -> (m, n)`).
- **Why it is used:** Core engine for weighted averages, billing totals, Linear Regression predictions, and Neural Network forward passes.
- **Syntax & Example:**
  ```python
  import numpy as np
  A = np.array([[1, 2], [3, 4]])
  B = np.array([[5, 6], [7, 8]])
  print(A @ B)  # [[19 22], [43 50]]
  ```

### 2.2 Transpose & Trace (`.T`, `np.transpose`, `np.trace`)
- **What it is:** Transpose swaps rows and columns; Trace sums the main diagonal elements of a square matrix.
- **Why it is used:** Aligning matrix shapes, computing Gram/covariance matrices (`X.T @ X`), and checking symmetry.
- **Syntax & Example:**
  ```python
  M = np.array([[1, 2], [3, 4]])
  print(M.T)           # [[1 3], [2 4]]
  print(np.trace(M))   # 5
  ```

### 2.3 Determinant (`np.linalg.det`)
- **What it is:** A single scalar computed from a square matrix measuring scaling factor and invertibility.
- **Why it is used:** If `det == 0`, the matrix is **singular** (no inverse) and its rows/columns are linearly dependent.
- **Syntax & Example:**
  ```python
  print(round(np.linalg.det(np.array([[4, 6], [3, 8]])), 2))  # 14.0
  ```

### 2.4 Inverse & Pseudoinverse (`np.linalg.inv`, `np.linalg.pinv`)
- **What it is:** The inverse satisfies `A @ inv(A) = I` for square invertible matrices; `pinv` generalizes this to rectangular or singular matrices.
- **Why it is used:** Solving linear equations and fitting exact OLS Linear Regression (Normal Equation).
- **Syntax & Example:**
  ```python
  A = np.array([[4, 7], [2, 6]])
  print(np.round(np.linalg.inv(A), 2))
  ```

### 2.5 Identity, Diagonal & Triangular Matrices (`np.eye`, `np.diag`, `np.triu`, `np.tril`)
- **What it is:** Structured matrices containing `1`s on the diagonal (`eye`), values only on the diagonal (`diag`), or upper/lower halves (`triu`/`tril`).
- **Why it is used:** Matrix initialization, checking identity results, and causal masking in deep learning models.
- **Syntax & Example:**
  ```python
  print(np.eye(3))
  print(np.diag([5, 3, 1]))
  ```

### 2.6 Matrix Rank (`np.linalg.matrix_rank`)
- **What it is:** Number of linearly independent rows or columns in a matrix.
- **Why it is used:** Detecting redundant features and **multicollinearity** before training regression models.
- **Syntax & Example:**
  ```python
  print(np.linalg.matrix_rank(np.array([[1, 2], [2, 4]])))  # 1
  ```

### 2.7 Vector & Matrix Norms (`np.linalg.norm`)
- **What it is:** Measures the length/magnitude of a vector or matrix (default L2 Euclidean norm; `ord=1` for L1 Manhattan).
- **Why it is used:** Normalization (unit vectors), Euclidean distance, cosine similarity, and L1/L2 regularization.
- **Syntax & Example:**
  ```python
  print(np.linalg.norm([3, 4]))         # 5.0 (L2)
  print(np.linalg.norm([3, 4], ord=1))  # 7.0 (L1)
  ```

### 2.8 Solving Linear Equations (`np.linalg.solve`, `np.linalg.lstsq`)
- **What it is:** Solves `A @ x = b` directly (faster and more accurate than `inv(A) @ b`); `lstsq` handles overdetermined systems.
- **Why it is used:** Finding exact parameters for systems of equations, word problems, and least-squares regression fitting.
- **Syntax & Example:**
  ```python
  A = np.array([[2, 1], [1, 3]])
  b = np.array([5, 10])
  print(np.linalg.solve(A, b))  # [1. 3.]
  ```

### 2.9 Eigenvalues & Eigenvectors (`np.linalg.eig`, `np.linalg.eigh`)
- **What it is:** Finds directions (`v`) that only scale (`λ`) under transformation `A`: `A @ v = λ * v`.
- **Why it is used:** **PCA (Principal Component Analysis)** uses eigenvectors of the covariance matrix to find principal directions of maximum variance.
- **Syntax & Example:**
  ```python
  vals, vecs = np.linalg.eig(np.array([[4, 2], [1, 3]]))
  print(vals)  # [5. 2.]
  ```

### 2.10 Singular Value Decomposition — SVD (`np.linalg.svd`)
- **What it is:** Factors any matrix `A` (even rectangular) into `U @ diag(S) @ Vt`.
- **Why it is used:** Image compression, recommender systems, Latent Semantic Analysis (NLP), and numerically stable PCA.
- **Syntax & Example:**
  ```python
  U, S, Vt = np.linalg.svd(np.array([[1, 2], [3, 4], [5, 6]]), full_matrices=False)
  print(np.round(S, 2))
  ```

---

## 3. Quick Summary Table

| Function | Purpose | Primary ML / DS Use Case |
| :--- | :--- | :--- |
| `A @ B` / `np.dot()` | Matrix / dot product | Linear Regression, Neural Networks |
| `.T` / `np.trace()` | Flip axes / diagonal sum | Covariance & symmetry checks |
| `np.linalg.det()` | Determinant | Invertibility / singularity check |
| `np.linalg.inv()` / `pinv()` | Matrix inverse / pseudoinverse | Normal Equation, linear systems |
| `np.linalg.matrix_rank()` | Linearly independent count | Detecting redundant features |
| `np.linalg.norm()` | Vector / matrix magnitude | Distance, cosine similarity, Ridge/Lasso |
| `np.linalg.solve()` | Solve `Ax = b` | Direct equation solving |
| `np.linalg.eig()` / `eigh()` | Eigenvalues & eigenvectors | PCA & variance analysis |
| `np.linalg.svd()` | Singular Value Decomposition | Compression, recommenders, NLP |

---

## 4. Key Takeaways from 28-12-2026

- Prefer **`@`** for matrix multiplication and **`np.linalg.solve(A, b)`** over `inv(A) @ b` for better speed and numerical stability.
- Always check `det(A)` or `matrix_rank(A)` before inverting a matrix to catch singular matrices and redundant features early.
- Eigenvalues/eigenvectors and SVD bridge basic NumPy arrays directly to core ML techniques like **PCA**, **recommendation systems**, and **dimensionality reduction**.
