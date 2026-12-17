# 120 Days of AI/ML Preparation

Following the **AI/ML Engineer Roadmap** (37 Levels · 203 Sections · 1,505 Topics) — from Python fundamentals to production-grade LLM, RAG, and agentic AI systems.

---

## Day 1 — Python Foundations (Concepts: `0.1` – `0.5`)

**Date:** December 17, 2026  
**Phase:** Foundations (`Level 0 | Python`)  
**Scope Completed:** Concept walkthroughs & notes from **Python Fundamentals** through **Tuples** (`0.1` – `0.5`)  
**Practice Problems Status:** Pending *(focused on concepts today; problem sets queued next)*

### Progress Snapshot
- **Level 0 Sections Covered:** `5 / 20` (`0.1` – `0.5`)
- **Roadmap Topics Covered:** `48 / 1,505`
- **Notebook Concept Sections Studied:** `48` sections across `5` notebooks
- **Practice Questions Queued:** `173` total across notebooks `01`–`05`

### Modules Covered Today

| Roadmap Section | Topic | Notebook | Concept Sections | Status |
| :--- | :--- | :--- | :---: | :--- |
| `0.1` | Python Fundamentals | [01_Python_Fundamentals.ipynb](https://github.com/rohith-g027/120-days-aiml/blob/main/01-python-git-linux-apis/Python/01_Python_Fundamentals.ipynb) | 9 | Concepts Done · Problems Pending |
| `0.2` | Python Data Types | [02_Python_Data_Types.ipynb](https://github.com/rohith-g027/120-days-aiml/blob/main/01-python-git-linux-apis/Python/02_Python_Data_Types.ipynb) | 11 | Concepts Done · Problems Pending |
| `0.3` | Strings | [03_Strings.ipynb](https://github.com/rohith-g027/120-days-aiml/blob/main/01-python-git-linux-apis/Python/03_Strings.ipynb) | 10 | Concepts Done · Problems Pending |
| `0.4` | Lists | [04_Lists.ipynb](https://github.com/rohith-g027/120-days-aiml/blob/main/01-python-git-linux-apis/Python/04_Lists.ipynb) | 11 | Concepts Done · Problems Pending |
| `0.5` | Tuples | [05_Tuples.ipynb](https://github.com/rohith-g027/120-days-aiml/blob/main/01-python-git-linux-apis/Python/05_Tuples.ipynb) | 7 | Concepts Done · Problems Pending |

---

### Detailed Concept Summary

#### `0.1` Python Fundamentals
- **Interpreter & Execution:** Python installation, 2-stage execution pipeline (source → bytecode → PVM), syntax rules, indentation, and line continuation.
- **Code Structure & Naming:** Comments (`#`) vs. docstrings, reserved keywords, identifiers, PEP 8 naming conventions, constants, and built-in shadowing traps.
- **Variables & Typing:** Reference-binding model, chained assignment trap, Python data model (`id()`, `type()`, mutability, interning), `type()` vs. `isinstance()` (and the `bool` subclass trap), dynamic/strong/duck typing, type conversion, console I/O (`print`, `input`), and `del`.

#### `0.2` Python Data Types
- **Numeric & Logical Types:** Arbitrary-precision `int` & number bases, IEEE-754 `float` precision / Banker's rounding / `Decimal`, `complex`, `bool` & `None` identity checks, and truth value testing (falsy vs. truthy rules).
- **Containers, Sequences & Binary Types:** Comparison of `str`, `list`, `tuple`, `set`, `frozenset`, `dict`; `bytes` & `bytearray` with UTF-8 encoding/decoding; lazy `range` and exact `Fraction`.
- **Under the Hood:** Implicit widening vs. explicit casting, hashability (`hash()`, `__hash__`, `__eq__`, why keys must be immutable), and CPython memory allocation (`PyObject`, reference counting, garbage collection, and why immutables cannot be mutated in-place).

#### `0.3` Strings
- **Core Mechanics:** String creation, quotes, Unicode (`ord()`, `chr()`), string interning, immutability, and the $O(n^2)$ loop concatenation trap.
- **Indexing, Slicing & Formatting:** Positive/negative indexing, step slicing, f-strings (debugging `=`, number styling, alignment, escaping braces), escape sequences, raw strings (`r'...'`), and Regular Expressions (`re` module).
- **Built-ins & Methods:** All 18 standalone built-in functions used with strings and all 47 `str` methods (case conversion, alignment/padding, searching/affixes, cleaning/replacing/translating/encoding, splitting/partitioning/joining, and classification checks).

#### `0.4` Lists
- **Internals & Complexity:** Dynamic array pointer layout, over-allocation, Big-O complexity, list unpacking (`*rest`), and built-in helpers (`len`, `sum`, `min`, `max`, `any`, `all`, `enumerate`, `zip`).
- **Indexing, Slicing & Mutation:** Indexing/slicing edge cases, in-place slice assignment, `del`, and all 11 `list` methods (`append`, `extend`, `insert`, `remove`, `pop`, `clear`, `index`, `count`, `sort`, `reverse`, `copy`).
- **Patterns & Pitfalls:** `.sort()` vs. `sorted()` (`key=`, multi-key sorting, Timsort stability), list comprehensions, nested lists & the `[[0] * 3] * 3` aliasing bug, `=` vs. shallow copy vs. deep copy, and mutating a list while iterating.

#### `0.5` Tuples
- **Creation & Memory Layout:** Trailing-comma rule (`(42)` vs. `(42,)`), tuple packing, single-block `PyTupleObject` allocation (`40 + 8*n` bytes vs. 2-block `PyListObject`), empty-tuple singleton, and constant folding.
- **Operations & Traps:** Copying (`t[:]`, `tuple(t)`, `copy.copy` identity vs. `deepcopy`), indexing/slicing, `+`/`+=` rebinding, `([0],) * 3` repetition aliasing, starred unpacking (`*rest`) & loop unpacking, the mutable-inside-tuple `t[1] += [4]` trap, and hashability rules.
- **Structured Tuples:** Tuple methods (`count`, `index`), `collections.namedtuple`, `typing.NamedTuple`, and `@dataclass(frozen=True)`.

---

### Next Up
- Solve the practice problem sets in `01_Python_Fundamentals.ipynb` through `05_Tuples.ipynb`.
- Continue **Level 0** concepts with `0.6 Sets` → `0.10 Functions` (`06_Sets.ipynb` – `10_Functions.ipynb`).
