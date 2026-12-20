# JUNIOR DATA SCIENTIST INTERNSHIP - DAILY TECHNICAL REPORT

**Name:** Vigneshwaran M  
**Department:** Department of Artificial Intelligence and Data Science  
**Institution:** Paavai College of Engineering  
**Date:** 16/12/2026 | **Day:** (DAY-03) Wednesday  
**Topics Covered:** File Handling, Exception Handling, Modules & Libraries, OOP (Classes & Objects, Constructor & self, Instance vs Class Variables, Inheritance, Multilevel & Multiple Inheritance, Polymorphism, Encapsulation, Abstraction, Class & Static Methods, Magic Methods), Iterators, Generators, Closures, Decorators, Decorators with Arguments  
**Practice File:** `Problem with Solutions.ipynb`  
**Overview:** This report documents the concepts, syntax, and practical use cases covered during 16/12/2026 of the Data Science internship. All code examples have been tested and executed in the accompanying Jupyter Notebook.

---

## 1. File Handling

- **Definition:** Reading from and writing to files on disk (`.txt`, `.csv`, `.json`) safely.
- **Important Keywords:** `open()`, `with` context manager, modes (`"r"`, `"w"`, `"a"`), `.read()`, `.readlines()`, `.write()`.
- **Syntax & Explanation:** `with open("path", "mode") as f:` opens a file and guarantees it closes automatically when done.
- **Example 1 (Write & Read):**
  ```python
  with open("report.txt", "w") as f:
      f.write("Day 03 Completed\n")
  with open("report.txt", "r") as f:
      print(f.read().strip())
  ```
  **Output:**
  ```text
  Day 03 Completed
  ```
- **Example 2 (Append & Read Lines):**
  ```python
  with open("report.txt", "a") as f:
      f.write("OOP Practiced\n")
  with open("report.txt", "r") as f:
      print([line.strip() for line in f.readlines()])
  ```
  **Output:**
  ```text
  ['Day 03 Completed', 'OOP Practiced']
  ```
- **Use Cases:** Writing application logs, saving scraped data, and reading config/CSV files.

## 2. Exception Handling

- **Definition:** Catching and handling runtime errors gracefully so programs recover instead of crashing.
- **Important Keywords:** `try`, `except`, `else`, `finally`, `raise`, `ValueError`, `ZeroDivisionError`, `FileNotFoundError`.
- **Syntax & Explanation:** `try:` wraps risky code; `except Err:` handles the error; `finally:` always runs for cleanup.
- **Example 1 (`try` / `except` / `finally`):**
  ```python
  try:
      x = int("abc")
  except ValueError:
      print("Invalid number format")
  finally:
      print("Validation finished")
  ```
  **Output:**
  ```text
  Invalid number format
  Validation finished
  ```
- **Example 2 (`raise` Custom Validation):**
  ```python
  def set_day(d):
      if d < 1:
          raise ValueError("Day must be >= 1")
      return d

  try:
      set_day(0)
  except ValueError as e:
      print("Error:", e)
  ```
  **Output:**
  ```text
  Error: Day must be >= 1
  ```
- **Use Cases:** Input validation, handling missing files, and catching API/network timeouts.

## 3. Modules & Libraries

- **Definition:** A module is a single `.py` file; a library/package is a collection of modules you import to reuse code.
- **Important Keywords:** `import`, `from ... import ...`, `as`, `__name__ == "__main__"`, `pip`, standard library.
- **Syntax & Explanation:** `import mod` loads the module; `from mod import func` imports a specific item directly.
- **Example 1 (Standard Library `math` & `random`):**
  ```python
  import math as m
  from random import choice
  print(m.ceil(4.2), choice(["Python", "SQL"]))
  ```
  **Output:**
  ```text
  5 Python
  ```
- **Example 2 (`datetime` Module):**
  ```python
  from datetime import date
  today = date(2026, 12, 16)
  print(today.strftime("%d-%b-%Y"))
  ```
  **Output:**
  ```text
  16-Dec-2026
  ```
- **Use Cases:** Date formatting, math/stats, OS file operations, and importing `pandas`/`numpy`.

## 4. OOP 1: Classes & Objects

- **Definition:** A Class is a blueprint defining data and behavior; an Object is a concrete instance built from that blueprint.
- **Important Keywords:** `class`, object, instance, attribute, method, PascalCase.
- **Syntax & Explanation:** `class Name:` defines the template; `obj = Name()` creates an instance.
- **Example 1 (Basic Class & Object):**
  ```python
  class Laptop:
      brand = "Dell"

  l1 = Laptop()
  print(l1.brand)
  ```
  **Output:**
  ```text
  Dell
  ```
- **Example 2 (Class with Method):**
  ```python
  class Greeter:
      def say_hi(self):
          return "Welcome Intern!"

  g = Greeter()
  print(g.say_hi())
  ```
  **Output:**
  ```text
  Welcome Intern!
  ```
- **Use Cases:** Modeling users, products, orders, and ML pipelines.

## 5. OOP 2: Constructor & `self`

- **Definition:** `__init__` is the constructor method that runs automatically on object creation; `self` represents the current instance.
- **Important Keywords:** `__init__`, `self`, instance initialization, attributes.
- **Syntax & Explanation:** `def __init__(self, param): self.param = param` stores per-object data at creation time.
- **Example 1 (Initializing Attributes):**
  ```python
  class Intern:
      def __init__(self, name, day):
          self.name = name
          self.day = day

  i = Intern("Vignesh", 3)
  print(i.name, i.day)
  ```
  **Output:**
  ```text
  Vignesh 3
  ```
- **Example 2 (Default Constructor Values):**
  ```python
  class Task:
      def __init__(self, title, done=False):
          self.title = title
          self.done = done

  t = Task("Upload GitHub")
  print(t.title, t.done)
  ```
  **Output:**
  ```text
  Upload GitHub False
  ```
- **Use Cases:** Setting required initial fields (IDs, timestamps, starting balances) when creating objects.

## 6. OOP 3: Instance vs Class Variables

- **Definition:** Instance variables (`self.x`) are unique to each object; Class variables are shared by all instances of the class.
- **Important Keywords:** Shared state, `self.var`, `ClassName.var`.
- **Syntax & Explanation:** Declare class variables directly under `class`; declare instance variables inside `__init__` with `self`.
- **Example 1 (Shared Class Variable):**
  ```python
  class Trainee:
      program = "Python 2026"
      def __init__(self, name):
          self.name = name

  t1, t2 = Trainee("Arun"), Trainee("Bala")
  print(t1.program, t1.name, "|", t2.program, t2.name)
  ```
  **Output:**
  ```text
  Python 2026 Arun | Python 2026 Bala
  ```
- **Example 2 (Counting Instances):**
  ```python
  class Counter:
      total = 0
      def __init__(self):
          Counter.total += 1

  c1, c2 = Counter(), Counter()
  print(Counter.total)
  ```
  **Output:**
  ```text
  2
  ```
- **Use Cases:** Tracking total active connections, shared tax rates, or organization-wide defaults.

## 7. OOP 4: Inheritance

- **Definition:** A child class inherits attributes and methods from a parent class, promoting code reuse and extension.
- **Important Keywords:** Base/Parent class, Derived/Child class, `super()`, method overriding.
- **Syntax & Explanation:** `class Child(Parent):` — Call `super().__init__(...)` to reuse the parent's setup.
- **Example 1 (Basic Inheritance):**
  ```python
  class User:
      def login(self):
          return "Logged in"

  class Intern(User):
      pass

  print(Intern().login())
  ```
  **Output:**
  ```text
  Logged in
  ```
- **Example 2 (Using `super()` & Overriding):**
  ```python
  class Person:
      def __init__(self, name):
          self.name = name

  class Intern(Person):
      def __init__(self, name, day):
          super().__init__(name)
          self.day = day

  i = Intern("Vignesh", 3)
  print(i.name, i.day)
  ```
  **Output:**
  ```text
  Vignesh 3
  ```
- **Use Cases:** Role hierarchies (`Employee -> Manager/Intern`), custom exceptions, and GUI widgets.

## 8. OOP 5: Multilevel & Multiple Inheritance

- **Definition:** Multilevel forms a chain (`A -> B -> C`); Multiple lets one class inherit from two or more parents (`class C(A, B)`).
- **Important Keywords:** MRO (Method Resolution Order), `.mro()`, diamond problem, `super()`.
- **Syntax & Explanation:** `class C(A, B):` searches parents left-to-right following Python's MRO.
- **Example 1 (Multilevel Inheritance):**
  ```python
  class A:
      def a(self): return "A"
  class B(A):
      def b(self): return "B"
  class C(B):
      pass

  obj = C()
  print(obj.a(), obj.b())
  ```
  **Output:**
  ```text
  A B
  ```
- **Example 2 (Multiple Inheritance & MRO):**
  ```python
  class Writer:
      def skill(self): return "Docs"
  class Coder:
      def skill(self): return "Python"
  class Intern(Coder, Writer):
      pass

  print(Intern().skill())
  ```
  **Output:**
  ```text
  Python
  ```
- **Use Cases:** Mixin classes (e.g., `JSONMixin + LoggingMixin + BaseModel`).

## 9. OOP 6: Polymorphism

- **Definition:** Different classes providing different implementations for the same method name or interface.
- **Important Keywords:** Method overriding, duck typing, common interface, operator overloading.
- **Syntax & Explanation:** Define identical method names across classes and call them through a shared loop or function.
- **Example 1 (Polymorphic Methods):**
  ```python
  class WordFile:
      def save(self): return "Saved .docx"
  class Notebook:
      def save(self): return "Saved .ipynb"

  for f in [WordFile(), Notebook()]:
      print(f.save())
  ```
  **Output:**
  ```text
  Saved .docx
  Saved .ipynb
  ```
- **Example 2 (Duck Typing in a Function):**
  ```python
  def run_export(exporter):
      print(exporter.save())

  run_export(WordFile())
  run_export(Notebook())
  ```
  **Output:**
  ```text
  Saved .docx
  Saved .ipynb
  ```
- **Use Cases:** Payment processors (`UPI.pay()`, `Card.pay()`), file converters, and notification services.

## 10. OOP 7: Encapsulation

- **Definition:** Bundling data and methods together while restricting direct access to internal attributes.
- **Important Keywords:** Public (`x`), Protected (`_x`), Private (`__x`), name mangling, `@property`.
- **Syntax & Explanation:** Prefix sensitive attributes with `__` and expose safe getter/setter methods or `@property`.
- **Example 1 (Private Attribute & Getter):**
  ```python
  class Account:
      def __init__(self, bal):
          self.__bal = bal
      def get_balance(self):
          return self.__bal

  acc = Account(1000)
  print(acc.get_balance())
  ```
  **Output:**
  ```text
  1000
  ```
- **Example 2 (`@property` with Validation):**
  ```python
  class Score:
      def __init__(self, val):
          self._val = val
      @property
      def val(self):
          return self._val
      @val.setter
      def val(self, new_val):
          if 0 <= new_val <= 100:
              self._val = new_val

  s = Score(80)
  s.val = 95
  print(s.val)
  ```
  **Output:**
  ```text
  95
  ```
- **Use Cases:** Protecting bank balances, passwords, and enforcing valid ranges on object fields.

## 11. OOP 8: Abstraction

- **Definition:** Hiding implementation details and enforcing a mandatory method contract for subclasses using Abstract Base Classes.
- **Important Keywords:** `abc`, `ABC`, `@abstractmethod`, cannot instantiate abstract class.
- **Syntax & Explanation:** Inherit from `ABC` and decorate required methods with `@abstractmethod`.
- **Example 1 (Abstract Shape Class):**
  ```python
  from abc import ABC, abstractmethod
  class Shape(ABC):
      @abstractmethod
      def area(self): pass

  class Rect(Shape):
      def area(self): return 5 * 3

  print(Rect().area())
  ```
  **Output:**
  ```text
  15
  ```
- **Example 2 (Enforcing Database Interface):**
  ```python
  from abc import ABC, abstractmethod
  class DB(ABC):
      @abstractmethod
      def connect(self): pass

  class Postgres(DB):
      def connect(self): return "Connected to Postgres"

  print(Postgres().connect())
  ```
  **Output:**
  ```text
  Connected to Postgres
  ```
- **Use Cases:** Standardizing ML model APIs (`fit()`, `predict()`), payment drivers, and plugin systems.

## 12. OOP 9: Class & Static Methods

- **Definition:** `@classmethod` takes `cls` and works with the class itself; `@staticmethod` is a utility function inside a class with no `self` or `cls`.
- **Important Keywords:** `@classmethod`, `cls`, `@staticmethod`, factory method.
- **Syntax & Explanation:** Add `@classmethod` or `@staticmethod` decorator directly above the method definition.
- **Example 1 (`@classmethod` Factory):**
  ```python
  class User:
      def __init__(self, name):
          self.name = name
      @classmethod
      def from_string(cls, text):
          return cls(text.strip().title())

  u = User.from_string("  vignesh ")
  print(u.name)
  ```
  **Output:**
  ```text
  Vignesh
  ```
- **Example 2 (`@staticmethod` Utility):**
  ```python
  class Validator:
      @staticmethod
      def is_valid_day(day):
          return 1 <= day <= 90

  print(Validator.is_valid_day(3), Validator.is_valid_day(100))
  ```
  **Output:**
  ```text
  True False
  ```
- **Use Cases:** Alternative constructors (`from_json`, `from_csv`) and helper validators grouped inside a class.

## 13. OOP 10: Magic (Dunder) Methods

- **Definition:** Double-underscore methods (`__method__`) that customize how objects behave with built-in functions and operators.
- **Important Keywords:** `__str__`, `__repr__`, `__len__`, `__add__`, `__eq__`, operator overloading.
- **Syntax & Explanation:** Define `__str__` for `print()`, `__len__` for `len()`, or `__add__` for `+`.
- **Example 1 (`__str__` & `__len__`):**
  ```python
  class Folder:
      def __init__(self, name, files):
          self.name, self.files = name, files
      def __str__(self):
          return f"Folder({self.name})"
      def __len__(self):
          return len(self.files)

  f = Folder("Day 03", ["a.docx", "b.ipynb"])
  print(f, len(f))
  ```
  **Output:**
  ```text
  Folder(Day 03) 2
  ```
- **Example 2 (`__add__` Operator Overloading):**
  ```python
  class Points:
      def __init__(self, val):
          self.val = val
      def __add__(self, other):
          return Points(self.val + other.val)

  p = Points(10) + Points(15)
  print(p.val)
  ```
  **Output:**
  ```text
  25
  ```
- **Use Cases:** Clean debug printing, custom math/vector classes, and natural object comparisons.

## 14. Adv 1: Iterators

- **Definition:** An object that yields one element at a time using `__iter__()` and `__next__()`.
- **Important Keywords:** `iter()`, `next()`, `__iter__`, `__next__`, `StopIteration`.
- **Syntax & Explanation:** `it = iter(seq)` creates an iterator; `next(it)` fetches the next element until `StopIteration`.
- **Example 1 (Built-in `iter` & `next`):**
  ```python
  it = iter(["Day 01", "Day 02"])
  print(next(it))
  print(next(it))
  ```
  **Output:**
  ```text
  Day 01
  Day 02
  ```
- **Example 2 (Custom Iterator Class):**
  ```python
  class CountTwo:
      def __init__(self): self.n = 1
      def __iter__(self): return self
      def __next__(self):
          if self.n > 2: raise StopIteration
          val = self.n
          self.n += 1
          return val

  print(list(CountTwo()))
  ```
  **Output:**
  ```text
  [1, 2]
  ```
- **Use Cases:** Streaming large files or paginated API results without loading everything into memory.

## 15. Adv 2: Generators

- **Definition:** Functions that pause and yield values one at a time using `yield`, saving memory via lazy evaluation.
- **Important Keywords:** `yield`, generator expression `(x for x in ...)`, lazy evaluation, `next()`.
- **Syntax & Explanation:** Replace `return` with `yield`; Python remembers the function's state between calls.
- **Example 1 (Generator Function):**
  ```python
  def day_gen(n):
      for i in range(1, n + 1):
          yield f"Day {i:02d}"

  print(list(day_gen(3)))
  ```
  **Output:**
  ```text
  ['Day 01', 'Day 02', 'Day 03']
  ```
- **Example 2 (Generator Expression):**
  ```python
  squares = (x * x for x in range(1, 4))
  print(next(squares), next(squares), next(squares))
  ```
  **Output:**
  ```text
  1 4 9
  ```
- **Use Cases:** Processing huge log files, data pipelines, and batching training data in ML.

## 16. Adv 3: Closures

- **Definition:** An inner function that remembers variables from its enclosing outer function even after the outer function finishes.
- **Important Keywords:** Nested function, enclosing scope, `nonlocal`, state retention.
- **Syntax & Explanation:** Define an inner `def` inside an outer `def` and return the inner function object.
- **Example 1 (Multiplier Factory):**
  ```python
  def make_multiplier(n):
      def multiply(x):
          return x * n
      return multiply

  times3 = make_multiplier(3)
  print(times3(10))
  ```
  **Output:**
  ```text
  30
  ```
- **Example 2 (Stateful Counter with `nonlocal`):**
  ```python
  def counter():
      count = 0
      def inc():
          nonlocal count
          count += 1
          return count
      return inc

  c = counter()
  print(c(), c())
  ```
  **Output:**
  ```text
  1 2
  ```
- **Use Cases:** Building decorators, lightweight stateful callbacks, and function factories.

## 17. Adv 4: Decorators

- **Definition:** A function that wraps another function to add extra behavior without modifying the original function's code.
- **Important Keywords:** `@decorator`, wrapper, `*args`, `**kwargs`, `functools.wraps`.
- **Syntax & Explanation:** `@dec` above `def func():` is shorthand for `func = dec(func)`.
- **Example 1 (Simple Logging Decorator):**
  ```python
  def log_call(func):
      def wrapper(*args, **kwargs):
          print(f"Calling {func.__name__}")
          return func(*args, **kwargs)
      return wrapper

  @log_call
  def submit():
      print("Report submitted")

  submit()
  ```
  **Output:**
  ```text
  Calling submit
  Report submitted
  ```
- **Example 2 (Uppercase Result Decorator):**
  ```python
  def shout(func):
      def wrapper(*args, **kwargs):
          return func(*args, **kwargs).upper()
      return wrapper

  @shout
  def greet(name):
      return f"hi {name}"

  print(greet("vignesh"))
  ```
  **Output:**
  ```text
  HI VIGNESH
  ```
- **Use Cases:** Logging, authentication checks in web frameworks, timing functions, and caching.

## 18. Adv 5: Decorators with Arguments

- **Definition:** A three-level nested function (decorator factory) that accepts configuration arguments before wrapping a function.
- **Important Keywords:** Decorator factory, 3 nested `def`s, parameterized `@dec(arg)`.
- **Syntax & Explanation:** `outer(arg)` returns `decorator(func)`, which returns `wrapper(*args, **kwargs)`.
- **Example 1 (Repeat Execution `n` Times):**
  ```python
  def repeat(n):
      def decorator(func):
          def wrapper(*args, **kwargs):
              for _ in range(n):
                  func(*args, **kwargs)
          return wrapper
      return decorator

  @repeat(2)
  def ping():
      print("Ping")

  ping()
  ```
  **Output:**
  ```text
  Ping
  Ping
  ```
- **Example 2 (Prefix Tag Decorator):**
  ```python
  def tag(label):
      def decorator(func):
          def wrapper(*args, **kwargs):
              return f"[{label}] {func(*args, **kwargs)}"
          return wrapper
      return decorator

  @tag("INFO")
  def msg():
      return "Day 03 uploaded"

  print(msg())
  ```
  **Output:**
  ```text
  [INFO] Day 03 uploaded
  ```
- **Use Cases:** Retry limits (`@retry(3)`), rate limiting, and role-based access (`@role("admin")`).
