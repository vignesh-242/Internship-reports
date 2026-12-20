# JUNIOR DATA SCIENTIST INTERNSHIP - DAILY TECHNICAL REPORT

**Name:** Vigneshwaran M  
**Department:** Department of Artificial Intelligence and Data Science  
**Institution:** Paavai College of Engineering  
**Date:** 15/12/2026 | **Day:** (DAY-02) Tuesday  
**Topics Covered:** Conditional Statements, Loops, Functions, Comprehensions  
**Practice Files:** `Practice file.ipynb`, `Problem with Solutions.ipynb`  
**Overview:** This report documents the concepts, syntax, and practical use cases covered during 15/12/2026 of the Data Science internship. All code examples have been tested and executed in the accompanying Jupyter Notebooks.

---

## 1. Conditional Statements

- **Definition:** Control-flow statements (`if`, `elif`, `else`) that run code blocks based on whether conditions evaluate to `True` or `False`.
- **Important Keywords:** `if`, `elif`, `else`, indentation, truthy/falsy values, ternary expression (`a if cond else b`).
- **Syntax & Explanation:** `if cond:` runs when true; `elif` checks secondary conditions; `else:` handles all remaining cases.
- **Example 1 (Multi-Branch Check):**
  ```python
  score = 82
  if score >= 90:
      print("Grade A")
  elif score >= 75:
      print("Grade B")
  else:
      print("Grade C")
  ```
  **Output:**
  ```text
  Grade B
  ```
- **Example 2 (Ternary One-Liner):**
  ```python
  tasks_done = 5
  status = "On Track" if tasks_done >= 5 else "Pending"
  print(status)
  ```
  **Output:**
  ```text
  On Track
  ```
- **Use Cases:** Form validation, discount tiers, authentication checks, and decision logic.

## 2. Loops

- **Definition:** Constructs that repeat a block of code — `for` iterates over sequences, `while` repeats as long as a condition remains `True`.
- **Important Keywords:** `for`, `while`, `range()`, `break`, `continue`, `enumerate()`, `zip()`.
- **Syntax & Explanation:** `for item in iterable:` visits each item; `break` exits early; `continue` skips the current iteration.
- **Example 1 (`for` Loop with `enumerate` & `continue`):**
  ```python
  for idx, day in enumerate(["D1", "D2", "D3"], start=1):
      if day == "D2":
          continue
      print(idx, day)
  ```
  **Output:**
  ```text
  1 D1
  3 D3
  ```
- **Example 2 (`while` Loop with `break`):**
  ```python
  count = 1
  while count <= 5:
      if count == 3:
          break
      print(count, end=" ")
      count += 1
  ```
  **Output:**
  ```text
  1 2
  ```
- **Use Cases:** Batch-processing files, retrying API calls, and iterating through dataset rows.

## 3. Functions

- **Definition:** A reusable, named block of code defined with `def` that accepts inputs (parameters) and optionally returns a value.
- **Important Keywords:** `def`, `return`, default arguments, `*args`, `**kwargs`, `lambda`, docstring.
- **Syntax & Explanation:** `def name(param=default):` defines the function; `return` sends the computed result back to the caller.
- **Example 1 (Default Parameter & Return):**
  ```python
  def format_day(day, prefix="Day"):
      return f"{prefix} {day:02d}"

  print(format_day(2), format_day(12, "Session"))
  ```
  **Output:**
  ```text
  Day 02 Session 12
  ```
- **Example 2 (`*args` and `lambda`):**
  ```python
  def total(*nums):
      return sum(nums)

  square = lambda x: x * x
  print(total(10, 20, 30), square(6))
  ```
  **Output:**
  ```text
  60 36
  ```
- **Use Cases:** Modularizing business logic, avoiding duplicate code (DRY), and passing quick callbacks.

## 4. Comprehensions

- **Definition:** Compact one-line syntax to build lists, dictionaries, or sets from existing iterables with optional filtering.
- **Important Keywords:** List comprehension `[...]`, Dict comprehension `{k: v ...}`, Set comprehension `{...}`, inline `if` filter.
- **Syntax & Explanation:** `[expr for x in iterable if cond]` — Cleaner and faster than manual `.append()` loops.
- **Example 1 (List Comprehension with Filter):**
  ```python
  nums = [1, 2, 3, 4, 5, 6]
  evens_sq = [n ** 2 for n in nums if n % 2 == 0]
  print(evens_sq)
  ```
  **Output:**
  ```text
  [4, 16, 36]
  ```
- **Example 2 (Dictionary Comprehension):**
  ```python
  names = ["Day1", "Day2"]
  lengths = {name: len(name) for name in names}
  print(lengths)
  ```
  **Output:**
  ```text
  {'Day1': 4, 'Day2': 4}
  ```
- **Use Cases:** Data cleaning, filtering API records, and creating quick lookup tables.
