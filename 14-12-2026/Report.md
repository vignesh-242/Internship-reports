# JUNIOR DATA SCIENTIST INTERNSHIP - DAILY TECHNICAL REPORT

**Name:** Vigneshwaran M  
**Department:** Department of Artificial Intelligence and Data Science  
**Institution:** Paavai College of Engineering  
**Date:** 14-12-2026 | **Day:** (DAY-01) Monday  
**Topics Covered:** Variables & Data Types, Operators, Strings, Lists, Tuples & Sets, Dictionaries  
**Practice Files:** `Practice file.ipynb`, `Problem with solutions.ipynb`  
**Overview:** This report documents the concepts, syntax, and practical use cases covered on 14-12-2026 of the Data Science internship. All code examples have been tested and executed in the accompanying Jupyter Notebooks.

---

## 1. Variables & Data Types

- **Definition:** A variable is a named memory container for storing data. Data types define the kind of value (`int`, `float`, `str`, `bool`, etc.) and the operations allowed on it.
- **Important Keywords:** `int`, `float`, `str`, `bool`, `None`, `type()`, dynamic typing, case-sensitive.
- **Syntax & Explanation:** `variable_name = value` — Python automatically detects the data type from the assigned value.
- **Example 1 (Basic Types):**
  ```python
  name = "Vignesh"
  days = 5
  gpa = 8.9
  print(type(name), type(days), type(gpa))
  ```
  **Output:**
  ```text
  <class 'str'> <class 'int'> <class 'float'>
  ```
- **Example 2 (Dynamic Reassignment & None):**
  ```python
  status = None
  print(status, type(status))
  status = True
  print(status, type(status))
  ```
  **Output:**
  ```text
  None <class 'NoneType'>
  True <class 'bool'>
  ```
- **Use Cases:** Storing user details, configuration flags, sensor values, and database fields.

## 2. Operators

- **Definition:** Symbols or keywords that perform arithmetic, comparison, logical, assignment, or membership operations on values.
- **Important Keywords:** `+`, `-`, `*`, `/`, `//`, `%`, `**`, `==`, `!=`, `and`, `or`, `not`, `in`, `is`.
- **Syntax & Explanation:** `operand1 operator operand2` — Evaluates operands and returns a value or boolean.
- **Example 1 (Arithmetic & Floor/Modulus):**
  ```python
  a, b = 17, 5
  print(a / b, a // b, a % b, 2 ** 4)
  ```
  **Output:**
  ```text
  3.4 3 2 16
  ```
- **Example 2 (Logical & Membership):**
  ```python
  skills = ["Python", "SQL"]
  print("Python" in skills and len(skills) == 2)
  print("Java" not in skills)
  ```
  **Output:**
  ```text
  True
  True
  ```
- **Use Cases:** Billing calculations, even/odd checks (`n % 2 == 0`), and access/eligibility rules.

## 3. Strings

- **Definition:** An immutable sequence of characters enclosed in `'...'`, `"..."`, or `'''...'''`.
- **Important Keywords:** Immutable, slicing (`[start:stop]`), `f-string`, `.strip()`, `.split()`, `.join()`, `.replace()`, `.lower()`.
- **Syntax & Explanation:** `s = "text"` and `f"Hello {var}"` — String methods always return a new string without altering the original.
- **Example 1 (Cleaning & Formatting):**
  ```python
  raw = "  data science intern  "
  print(raw.strip().title())
  print(f"Role: {raw.strip().upper()}")
  ```
  **Output:**
  ```text
  Data Science Intern
  Role: DATA SCIENCE INTERN
  ```
- **Example 2 (Slicing, Split & Join):**
  ```python
  code = "PY-2026-DAY01"
  parts = code.split("-")
  print(parts[0], "|".join(parts))
  ```
  **Output:**
  ```text
  PY PY|2026|DAY01
  ```
- **Use Cases:** Cleaning user input, parsing CSV/log lines, and formatting automated emails/reports.

## 4. Lists

- **Definition:** An ordered, mutable collection enclosed in `[]` that allows duplicate elements and mixed data types.
- **Important Keywords:** Mutable, ordered, `.append()`, `.extend()`, `.insert()`, `.pop()`, `.remove()`, `.sort()`, slicing.
- **Syntax & Explanation:** `items = [a, b, c]` — Elements are accessed by zero-based index (`items[0]`) and can be modified in place.
- **Example 1 (Adding & Modifying):**
  ```python
  days = ["Day 1", "Day 2"]
  days.append("Day 3")
  days[1] = "Day 02"
  print(days)
  ```
  **Output:**
  ```text
  ['Day 1', 'Day 02', 'Day 3']
  ```
- **Example 2 (Sorting & Popping):**
  ```python
  scores = [78, 92, 85]
  scores.sort(reverse=True)
  top = scores.pop(0)
  print(top, scores)
  ```
  **Output:**
  ```text
  92 [85, 78]
  ```
- **Use Cases:** Managing task queues, storing dataset rows, and tracking shopping cart items.

## 5. Tuples & Sets

- **Definition:** A Tuple (`()`) is an ordered, immutable sequence. A Set (`{}`) is an unordered collection of unique elements.
- **Important Keywords:** Tuple (immutable, unpacking, faster), Set (unique, `.add()`, `.union()`, `.intersection()`, `.difference()`).
- **Syntax & Explanation:** `t = (x, y)` locks values; `s = {a, b}` automatically removes duplicates.
- **Example 1 (Tuple Unpacking):**
  ```python
  point = (13.08, 80.27)
  lat, lon = point
  print(f"Lat: {lat}, Lon: {lon}")
  ```
  **Output:**
  ```text
  Lat: 13.08, Lon: 80.27
  ```
- **Example 2 (Set Operations):**
  ```python
  a = {1, 2, 3, 3}
  b = {3, 4}
  print(a, a.intersection(b), a.union(b))
  ```
  **Output:**
  ```text
  {1, 2, 3} {3} {1, 2, 3, 4}
  ```
- **Use Cases:** Tuples for fixed coordinates/DB records; Sets for removing duplicate IDs and comparing tags.

## 6. Dictionaries

- **Definition:** A mutable, insertion-ordered collection of `key: value` pairs where keys are unique.
- **Important Keywords:** `key: value`, `{}`, `.get()`, `.keys()`, `.values()`, `.items()`, `.update()`, `O(1)` lookup.
- **Syntax & Explanation:** `d = {"k": "v"}` — Use `d.get("k", default)` for safe lookups without `KeyError`.
- **Example 1 (Read, Add & Safe Lookup):**
  ```python
  intern = {"name": "Vignesh", "day": 1}
  intern["track"] = "Data Science"
  print(intern.get("name"), intern.get("city", "Chennai"))
  ```
  **Output:**
  ```text
  Vignesh Chennai
  ```
- **Example 2 (Looping Items):**
  ```python
  marks = {"Math": 90, "Python": 95}
  for sub, val in marks.items():
      print(f"{sub}: {val}")
  ```
  **Output:**
  ```text
  Math: 90
  Python: 95
  ```
- **Use Cases:** Parsing JSON API responses, counting word frequencies, and storing configuration settings.
