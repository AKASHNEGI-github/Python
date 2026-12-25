# PYTHON

## Contents

1. Python Basics
2. Variables, Scope and Operators
3. Strings
4. Lists and Tuples
5. Sets and Dictionaries
6. Functions
7. Iterators, Generators and Decorators
8. Object Oriented Programming
9. Exception Handling and Context Managers
10. Files, Modules and Packages
11. Memory Management and Internals
12. Multithreading, Multiprocessing and Asyncio
13. Testing, Debugging and Logging
14. Libraries, Web and Databases
15. Modern Python Features
16. Output Based Questions
17. Coding Questions
18. Common Wrong Answers to Avoid
19. Questions for Experienced Developers

---

## 1. PYTHON BASICS

### What is Python

Python is a high-level, general-purpose, dynamically typed programming language. It was created by Guido van Rossum and first released in 1991. It is used in web development, data science, AI/ML, automation, scripting and testing.

### What are the key features of Python

- Simple and readable syntax, so programs are short and easy to maintain.
- Interpreted and dynamically typed, so no type declarations or separate build step are needed.
- Supports procedural, object oriented and functional programming.
- Automatic memory management.
- Large standard library ("batteries included") and many third-party packages on PyPI.
- Cross-platform and open source.

### What are the disadvantages of Python

- Slower than compiled languages like C++ for CPU-heavy work.
- Uses more memory because everything is an object.
- The GIL limits CPU-bound multithreading in the standard CPython build.
- Many type errors appear only at runtime.
- Not a common choice for native mobile apps.

### Is Python a compiled or an interpreted language

Both steps happen. In CPython (the standard implementation) the source code is first **compiled into bytecode**, and then the **Python Virtual Machine (PVM) interprets** that bytecode. We usually call Python interpreted because we never run a separate compile step.

```
source.py  ->  compiler  ->  bytecode (.pyc)  ->  PVM  ->  output
```

### What is the difference between .py and .pyc files

- `.py` contains the source code written by us.
- `.pyc` contains compiled bytecode. It is stored in the `__pycache__` folder when a module is **imported**, so that the next import loads faster.

A `.pyc` file makes **loading** faster, not the execution of the code.

### What are the different Python implementations

| Implementation | Description |
| --- | --- |
| CPython | Default and most used, written in C |
| PyPy | Has a JIT compiler, often much faster for long running pure Python code |
| Jython | Runs on the Java Virtual Machine |
| IronPython | Runs on .NET |
| MicroPython | Small version for microcontrollers |

### What is a dynamically typed language

The type belongs to the **object**, not to the variable name, and it is checked at runtime.

```python
x = 10
print(type(x).__name__)  # int
x = "Akash"
print(type(x).__name__)  # str
```

### Is Python strongly typed or weakly typed

Python is **strongly typed**. It does not silently convert unrelated types.

```python
try:
    "1" + 2
except TypeError as e:
    print("TypeError")  # TypeError

print("1" + str(2))  # 12
print(int("1") + 2)  # 3
```

So Python is both **dynamically** and **strongly** typed.

### What is PEP and PEP 8

PEP means Python Enhancement Proposal, a design document that describes a new feature or a guideline. **PEP 8** is the style guide for Python code:

- Use 4 spaces for indentation.
- `snake_case` for functions and variables, `PascalCase` for classes, `UPPER_CASE` for constants.
- Keep lines short (79 characters).
- Put imports at the top of the file.

### What is the Zen of Python

A set of design principles (PEP 20). Type `import this` to see it. Key ideas: readability counts, explicit is better than implicit, simple is better than complex.

### Why is indentation important in Python

Indentation defines a block of code, like `{}` in C or Java. Wrong indentation raises `IndentationError`.

### Is Python case sensitive

Yes. `name`, `Name` and `NAME` are three different identifiers.

### What are the rules for identifiers

- Can contain letters, digits and underscore.
- Cannot start with a digit.
- Cannot be a keyword such as `if`, `class` or `for`.

### What are keywords and soft keywords

Keywords are reserved words (`def`, `return`, `lambda`). Soft keywords are special only in certain places, such as `match`, `case`, `type` and `lazy`.

```python
import keyword
print(keyword.iskeyword("for"))    # True
print(keyword.iskeyword("match"))  # False
```

### What is a docstring and how is it different from a comment

A docstring is a string written as the first statement of a module, class or function. It is stored in `__doc__` and shown by `help()`. A comment (`#`) is ignored by Python.

```python
def add(a, b):
    """Return the sum of two numbers."""
    return a + b

print(add.__doc__)  # Return the sum of two numbers.
```

### What is the use of help() and dir()

- `help(obj)` shows documentation.
- `dir(obj)` lists the attributes and methods of an object.

### What does it mean that everything in Python is an object

Numbers, strings, functions, classes and modules are all objects. Each object has an identity (`id`), a type and a value, so it can be stored in a variable or passed to a function.

```python
def fun():
    pass

print(type(5).__name__)    # int
print(type(fun).__name__)  # function
print(type(int).__name__)  # type
```

---

## 2. VARIABLES, SCOPE AND OPERATORS

### What is a variable in Python

A variable is a **name bound to an object**. Assignment does not copy the object.

```python
a = [1, 2]
b = a          # same object, two names
b.append(3)
print(a)       # [1, 2, 3]
```

### What are the built-in data types

| Category | Types |
| --- | --- |
| Numeric | `int`, `float`, `complex` |
| Boolean | `bool` (subclass of `int`) |
| Sequence | `str`, `list`, `tuple`, `range` |
| Mapping | `dict`, `frozendict` (3.15+) |
| Set | `set`, `frozenset` |
| Binary | `bytes`, `bytearray`, `memoryview` |
| Null | `NoneType` (`None`) |

### What is the difference between mutable and immutable objects

A **mutable** object can be changed after creation. An **immutable** object cannot; any "change" creates a new object.

| Mutable | Immutable |
| --- | --- |
| list, dict, set, bytearray | int, float, bool, str, tuple, frozenset, bytes |

```python
nums = [1, 2]
before = id(nums)
nums.append(3)
print(id(nums) == before)  # True

text = "Hi"
before = id(text)
text += " Akash"
print(id(text) == before)  # False
```

### What is None

`None` means "no value". It is a single object, so compare with `is None`. A function without a `return` statement returns `None`.

### What are truthy and falsy values

These are **falsy**: `False`, `None`, `0`, `0.0`, `""`, `[]`, `()`, `{}`, `set()`, `range(0)`. Almost everything else is truthy.

```python
print(bool([]), bool([0]), bool("False"))  # False True True
```

### What is type casting

Converting one type to another. **Implicit** is done by Python (`1 + 2.0` gives `3.0`). **Explicit** is done by us using `int()`, `float()`, `str()`, `list()` and so on.

```python
print(1 + 2.0)        # 3.0
print(int(3.9))       # 3
print(list("abc"))    # ['a', 'b', 'c']
```

`input()` always returns a string, so convert it when you need a number.

### What is the difference between type() and isinstance()

`type()` gives the exact class. `isinstance()` also accepts parent classes, so it is preferred for checks.

```python
print(type(True) == int)      # False
print(isinstance(True, int))  # True
```

### What is the difference between == and is

- `==` compares **values**.
- `is` compares **identity** (whether both names point to the same object).

```python
a = [1, 2]
b = [1, 2]
c = a
print(a == b)  # True
print(a is b)  # False
print(a is c)  # True
```

Use `is` only for singletons such as `None`.

### What is integer and string interning

CPython reuses some objects to save memory, for example small integers from -5 to 256 and many identifier-like strings. Because of this, `is` may sometimes return `True` for equal values. It is an implementation detail, so never depend on it.

### What is the difference between / and // operators

`/` is true division and returns a float. `//` is floor division and rounds **down**.

```python
print(5 / 2)    # 2.5
print(5 // 2)   # 2
print(-5 // 2)  # -3
print(-5 % 2)   # 1
print(2 ** 3)   # 8
```

### Why is 0.1 + 0.2 not equal to 0.3

Floats are stored in binary and many decimals cannot be stored exactly. Use `math.isclose()`, or `decimal.Decimal` for money.

```python
import math
print(0.1 + 0.2 == 0.3)              # False
print(math.isclose(0.1 + 0.2, 0.3))  # True
```

### What is short circuit evaluation

`and` and `or` stop as soon as the result is known, and they return **one of the operands**, not always `True` or `False`.

```python
print(0 or "default")   # default
print(5 and 10)         # 10
print(0 and 1 / 0)      # 0
```

### What is operator chaining

```python
x = 5
print(1 < x < 10)  # True, same as (1 < x) and (x < 10)
```

### What are membership and identity operators

Membership: `in`, `not in`. Identity: `is`, `is not`.

### What is the ternary operator

```python
age = 20
status = "Adult" if age >= 18 else "Minor"
print(status)  # Adult
```

### What is the walrus operator

`:=` (Python 3.8+) assigns a value inside an expression.

```python
data = [1, 2, 3, 4]
if (n := len(data)) > 3:
    print(n)  # 4
```

### What is the scope of a variable and the LEGB rule

Scope is the part of the code where a name is visible. Python searches names in this order: **L**ocal, **E**nclosing, **G**lobal, **B**uilt-in.

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        x = "local"
        print(x)
    inner()

outer()  # local
```

`if`, `for` and `while` blocks do **not** create a new scope.

### What are global and nonlocal keywords

- `global` lets a function reassign a module-level variable.
- `nonlocal` lets an inner function reassign a variable of the enclosing function.

```python
count = 0

def increment():
    global count
    count += 1

increment()
print(count)  # 1

def outer():
    x = 10
    def inner():
        nonlocal x
        x += 5
    inner()
    print(x)

outer()  # 15
```

### Why do we get UnboundLocalError

If a function assigns to a name anywhere inside it, Python treats that name as local for the **whole** function.

```python
x = 10

def fun():
    try:
        print(x)
    except UnboundLocalError:
        print("UnboundLocalError")
    x = 20

fun()  # UnboundLocalError
```

### What is a namespace

A namespace is a mapping from names to objects. Types are **built-in**, **global** (one per module) and **local** (one per function call). It prevents name clashes. Scope is the region where a namespace can be accessed directly.

### What is the difference between break, continue and pass

- `break` exits the loop.
- `continue` skips to the next iteration.
- `pass` does nothing; it is a placeholder.

```python
for i in range(5):
    if i == 1:
        continue
    if i == 3:
        break
    print(i, end=" ")  # 0 2
print()
```

### What is the else clause in a loop

It runs only when the loop finishes **without** `break`.

```python
for i in [1, 3, 5]:
    if i % 2 == 0:
        break
else:
    print("No even number")  # No even number
```

### What is the difference between for and while loops

`for` iterates over an iterable. `while` repeats as long as a condition is true.

### What is range()

`range` is an immutable sequence that produces numbers on demand, so it uses very little memory. Python 2 had `xrange` for this; in Python 3, `range` does that job and `xrange` does not exist.

```python
print(list(range(1, 10, 3)))  # [1, 4, 7]
print(5 in range(10))         # True
```

### Does Python have a switch statement

Python 3.10 added `match-case` (structural pattern matching). It can also match the **shape** of data. A dictionary is another common alternative.

```python
def check(value):
    match value:
        case 0:
            return "zero"
        case [x, y]:
            return f"pair {x},{y}"
        case {"name": name}:
            return name
        case int() if value > 0:
            return "positive"
        case _:
            return "other"

print(check(0))                  # zero
print(check([1, 2]))             # pair 1,2
print(check({"name": "Akash"}))  # Akash
print(check(7))                  # positive
```

### How do you swap two variables

```python
a, b = 1, 2
a, b = b, a
print(a, b)  # 2 1
```

### What is unpacking

```python
first, *middle, last = [1, 2, 3, 4, 5]
print(first, middle, last)  # 1 [2, 3, 4] 5
```

### What is the use of underscore in Python

- `_` for a value we do not need: `for _ in range(3)`.
- `_name` means internal use (convention).
- `__name` causes name mangling inside a class.
- `__name__` is a special (dunder) name.
- `1_000_000` makes big numbers readable.
- In the interactive shell, `_` holds the last result.

---

## 3. STRINGS

### What is a string

An immutable sequence of Unicode characters.

```python
s = "Python"
print(s[0], s[-1], len(s))  # P n 6
```

### What is slicing

Taking a part of a sequence using `[start:stop:step]`. `stop` is not included.

```python
s = "Python"
print(s[0:3])   # Pyt
print(s[2:])    # thon
print(s[::2])   # Pto
print(s[::-1])  # nohtyP
print(s[10:])   # prints an empty line, no error
```

### What are negative indexes

They count from the end. `-1` is the last element.

### What are the common string methods

```python
s = "  hello world  "
print(s.strip())             # hello world
print(s.upper().strip())     # HELLO WORLD
print(s.split())             # ['hello', 'world']
print("-".join(["a", "b"]))  # a-b
print(s.replace("l", "L").strip())  # heLLo worLd
print(s.find("world"), s.count("o"))  # 8 2
print("abc123".isalnum(), "123".isdigit())  # True True
```

`find()` returns -1 if not found, while `index()` raises `ValueError`.

### What are split() and join()

`split()` breaks a string into a list. `join()` combines a list of strings into one string.

### What is the best way to concatenate many strings

Use `"".join(list_of_strings)`. Using `+` in a loop can create a new string every time, which may become O(n²). `+` is fine for two or three strings.

### What are the ways of string formatting

```python
name, marks = "Akash", 91.456
print("%s %.1f" % (name, marks))      # Akash 91.5
print("{} {:.2f}".format(name, marks))  # Akash 91.46
print(f"{name} {marks:.0f}")          # Akash 91
print(f"{marks=}")                    # marks=91.456
```

f-strings are preferred. Python 3.14 also added **t-strings** (`t"..."`), which return a `Template` object so a library can process the values safely before building the final text.

### What is a raw string

`r"..."` treats backslash as a normal character. It is useful for regular expressions and Windows paths.

```python
print(r"C:\new\test")  # C:\new\test
```

### What is the difference between str and bytes

`str` holds text (Unicode). `bytes` holds raw bytes. `encode()` converts str to bytes and `decode()` does the reverse.

```python
b = "é".encode("utf-8")
print(b)                  # b'\xc3\xa9'
print(b.decode("utf-8"))  # é
```

---

## 4. LISTS AND TUPLES

### What is a list

An ordered, mutable collection that can hold different types. Internally CPython uses a **dynamic array** of references.

### What are the important list methods

```python
a = [3, 1, 2]
a.append(4)        # add one item at end
a.extend([5, 6])   # add each item
a.insert(0, 0)     # add at index
print(a)           # [0, 3, 1, 2, 4, 5, 6]
a.remove(3)        # remove first matching value
print(a.pop())     # 6
del a[0]           # delete by index
a.sort()
a.reverse()
print(a)           # [5, 4, 2, 1]
print(a.index(4), a.count(2))  # 1 1
```

### What is the difference between append() and extend()

`append()` adds the object as **one** element. `extend()` adds **each element** of an iterable.

```python
a = [1, 2]
a.append([3, 4])
print(a)  # [1, 2, [3, 4]]

b = [1, 2]
b.extend([3, 4])
print(b)  # [1, 2, 3, 4]
```

### What is the difference between remove(), pop() and del

| Operation | Works by | Returns |
| --- | --- | --- |
| `remove(x)` | value (first match) | None |
| `pop(i)` | index (last by default) | removed item |
| `del a[i]` | index or slice | nothing |

### What is the difference between sort() and sorted()

| sort() | sorted() |
| --- | --- |
| List method only | Works on any iterable |
| Changes the original list | Returns a new list |
| Returns None | Returns the sorted list |

```python
students = [("A", 80), ("B", 95), ("C", 80)]
print(sorted(students, key=lambda s: s[1], reverse=True))
# [('B', 95), ('A', 80), ('C', 80)]
print(sorted(students, key=lambda s: (-s[1], s[0])))
# [('B', 95), ('A', 80), ('C', 80)]
```

### Which sorting algorithm does Python use

**Timsort**, a hybrid of merge sort and insertion sort (CPython 3.11+ uses the Powersort merge strategy). It is **stable** (equal items keep their order), O(n log n) in the worst case and O(n) for already sorted data.

### What is a tuple

An ordered, **immutable** collection. A one item tuple needs a comma.

```python
print(type((5)).__name__)   # int
print(type((5,)).__name__)  # tuple
t = 1, 2, 3                 # packing, brackets are optional
x, y, z = t                 # unpacking
print(x + y + z)            # 6
```

### What is the difference between list and tuple

| List | Tuple |
| --- | --- |
| Mutable | Immutable |
| `[1, 2]` | `(1, 2)` |
| Uses more memory (keeps spare space) | Uses less memory |
| Cannot be a dictionary key | Can be a key if all items are hashable |
| Used for data that changes | Used for fixed records |

### Can a tuple be changed if it contains a list

The tuple cannot point to different objects, but the list inside it can still change.

```python
t = (1, [2, 3])
t[1].append(4)
print(t)  # (1, [2, 3, 4])
```

### What is the difference between a list and an array

| List | array.array | NumPy array |
| --- | --- | --- |
| Any types | One basic type | One type |
| Built-in | Standard library | Third party |
| General purpose | Compact storage | Fast maths on whole array |

```python
from array import array
print(array("i", [1, 2, 3]))  # array('i', [1, 2, 3])
```

### What is list comprehension

A short way to build a list from an iterable.

```python
nums = [1, 2, 3, 4, 5]
print([n * n for n in nums])                 # [1, 4, 9, 16, 25]
print([n for n in nums if n % 2 == 0])       # [2, 4]
print(["E" if n % 2 == 0 else "O" for n in nums])  # ['O', 'E', 'O', 'E', 'O']
matrix = [[1, 2], [3, 4]]
print([x for row in matrix for x in row])    # [1, 2, 3, 4]
print([list(r) for r in zip(*matrix)])       # [[1, 3], [2, 4]]
```

It is usually a little faster than a loop with `append()`. Avoid it when it becomes hard to read.

### Is there a tuple comprehension

No. Round brackets give a **generator expression**. Use `tuple()` to build a tuple.

```python
print(tuple(i * 2 for i in range(3)))  # (0, 2, 4)
```

### What is the difference between shallow copy and deep copy

- **Assignment** (`=`) does not copy at all.
- **Shallow copy** creates a new outer object, but inner objects are shared.
- **Deep copy** copies everything recursively.

```python
import copy
a = [1, [2, 3]]
b = copy.copy(a)      # also a[:], a.copy(), list(a)
c = copy.deepcopy(a)
a[0] = 100
a[1].append(4)
print(b)  # [1, [2, 3, 4]]
print(c)  # [1, [2, 3]]
```

### What is the problem with [[0] * 3] * 3

It repeats the **same inner list** three times.

```python
bad = [[0] * 3] * 3
bad[0][0] = 1
print(bad)   # [[1, 0, 0], [1, 0, 0], [1, 0, 0]]

good = [[0] * 3 for _ in range(3)]
good[0][0] = 1
print(good)  # [[1, 0, 0], [0, 0, 0], [0, 0, 0]]
```

### What is the difference between a = a + [x] and a += [x]

`+=` changes the same list in place. `a + [x]` creates a new list.

```python
a = b = [1]
a += [2]
print(b)  # [1, 2]
a = a + [3]
print(b)  # [1, 2]
print(a)  # [1, 2, 3]
```

### Why should you not modify a list while looping over it

Indexes shift and items get skipped. Build a new list instead.

```python
a = [1, 2, 2, 3]
for x in a:
    if x == 2:
        a.remove(x)
print(a)  # [1, 2, 3]

a = [1, 2, 2, 3]
print([x for x in a if x != 2])  # [1, 3]
```

### What are the time complexities of common operations

| Operation | list | dict / set |
| --- | --- | --- |
| Access by index or key | O(1) | O(1) average |
| Search `x in` | O(n) | O(1) average |
| Append / add | O(1) amortized | O(1) average |
| Insert or delete at start | O(n) | not applicable |
| Delete by key | not applicable | O(1) average |
| Sort | O(n log n) | not applicable |

---

## 5. SETS AND DICTIONARIES

### What is a set

A mutable, unordered collection of **unique, hashable** items. `{}` creates an empty **dict**, so use `set()` for an empty set.

```python
a = {1, 2, 3}
b = {3, 4}
print(a | b)  # {1, 2, 3, 4}
print(a & b)  # {3}
print(a - b)  # {1, 2}
print(a ^ b)  # {1, 2, 4}
a.add(5)
a.discard(100)  # no error; remove() would raise KeyError
print(sorted(set([1, 1, 2, 2])))  # [1, 2]
```

### What is a frozenset

An immutable set. It is hashable, so it can be a dictionary key or an item of another set.

### What is a dictionary

A mutable collection of key-value pairs. Keys are unique and hashable. **Insertion order is preserved** (guaranteed from Python 3.7).

```python
d = {"name": "Akash", "course": "MCA"}
d["city"] = "Dehradun"
print(d.get("age"))        # None
print(d.get("age", 0))     # 0
print(list(d.keys()))      # ['name', 'course', 'city']
for key, value in d.items():
    print(key, value)
print(d.pop("city"))       # Dehradun
d.setdefault("skills", []).append("Python")
print(d["skills"])         # ['Python']
```

`d["age"]` raises `KeyError` for a missing key, but `d.get("age")` does not.

### How does a dictionary work internally

It uses a **hash table**. Python computes `hash(key)` to decide where to store the pair. If two keys land in the same place (collision), CPython probes for another free slot (**open addressing**). So lookup is O(1) on average and O(n) in the worst case.

### What is hashable and what can be a dictionary key

An object is hashable if its hash value never changes during its life and it can be compared with `==`. `int`, `str`, and tuples of hashable items work. `list`, `dict` and `set` do not.

```python
d = {(1, 2): "point"}
print(d[(1, 2)])  # point
try:
    d[[1]] = 0
except TypeError:
    print("unhashable")  # unhashable

print({1: "a", True: "b", 1.0: "c"})  # {1: 'c'}
```

The last line happens because `1 == True == 1.0` and their hashes are equal.

### What is dictionary comprehension

```python
print({x: x * x for x in range(4)})  # {0: 0, 1: 1, 2: 4, 3: 9}
keys, values = ["a", "b"], [1, 2]
print(dict(zip(keys, values)))       # {'a': 1, 'b': 2}
print({v: k for k, v in {"a": 1}.items()})  # {1: 'a'}
print({x % 3 for x in range(10)})    # set comprehension {0, 1, 2}
```

### How do you merge two dictionaries

```python
a = {"x": 1, "y": 2}
b = {"y": 3, "z": 4}
print(a | b)        # {'x': 1, 'y': 3, 'z': 4}  (3.9+)
print({**a, **b})   # {'x': 1, 'y': 3, 'z': 4}
a.update(b)         # changes a
```

For a repeated key, the right side wins.

### How do you sort a dictionary by value

```python
marks = {"A": 70, "B": 90, "C": 80}
print(dict(sorted(marks.items(), key=lambda item: item[1])))
# {'A': 70, 'C': 80, 'B': 90}
print(max(marks, key=marks.get))  # B
```

### What is frozendict

Added in **Python 3.15**: a built-in immutable dictionary. It is hashable when its keys and values are hashable.

### What is the collections module

| Class | Use |
| --- | --- |
| `Counter` | count items |
| `defaultdict` | dictionary with default value for missing keys |
| `deque` | fast add and remove at both ends |
| `namedtuple` | tuple with named fields |
| `OrderedDict` | order-aware dict with `move_to_end()` |
| `ChainMap` | view many dicts as one |

```python
from collections import Counter, defaultdict, deque, namedtuple

print(Counter("banana").most_common(2))  # [('a', 3), ('n', 2)]

groups = defaultdict(list)
for word in ["ant", "bat", "ape"]:
    groups[word[0]].append(word)
print(dict(groups))  # {'a': ['ant', 'ape'], 'b': ['bat']}

q = deque([1, 2, 3])
q.appendleft(0)
print(q.popleft(), q.pop())  # 0 3

Point = namedtuple("Point", "x y")
p = Point(1, 2)
print(p.x, p[1])  # 1 2
```

### How do you implement a stack and a queue

- Stack (LIFO): a list with `append()` and `pop()`.
- Queue (FIFO): `deque` with `append()` and `popleft()`. `list.pop(0)` is O(n).
- Thread-safe queue: `queue.Queue`.

### What are heapq and bisect

`heapq` gives a **min heap** (priority queue). `bisect` does binary search on a sorted list.

```python
import heapq, bisect

h = []
for n in [5, 1, 4]:
    heapq.heappush(h, n)
print(heapq.heappop(h))                  # 1
print(heapq.nlargest(2, [5, 1, 9, 3]))   # [9, 5]

a = [1, 3, 5, 7]
print(bisect.bisect_left(a, 5))  # 2
```

---

## 6. FUNCTIONS

### What is a function

A reusable block of code defined with `def`. If there is no `return`, it returns `None`. Returning many values actually returns one tuple.

```python
def calc(a, b):
    return a + b, a * b

total, product = calc(2, 3)
print(total, product)  # 5 6
```

### What is the difference between parameters and arguments

Parameters are the names in the function definition. Arguments are the values passed in the call.

### What are the types of arguments

```python
def student(name, age, course="MCA"):
    print(name, age, course)

student("Akash", 22)                # positional and default: Akash 22 MCA
student(age=23, name="Aman")        # keyword: Aman 23 MCA
```

### What are *args and **kwargs

- `*args` collects extra positional arguments into a **tuple**.
- `**kwargs` collects extra keyword arguments into a **dict**.

The names are only a convention; the `*` and `**` matter.

```python
def show(a, *args, **kwargs):
    print(a, args, kwargs)

show(1, 2, 3, x=4)        # 1 (2, 3) {'x': 4}
nums = [1, 2]
opts = {"x": 5}
show(*nums, **opts)       # 1 (2,) {'x': 5}
```

### What do / and * mean in a parameter list

Parameters before `/` are positional only. Parameters after `*` are keyword only.

```python
def fun(a, b, /, c, *, d):
    return a + b + c + d

print(fun(1, 2, 3, d=4))    # 10
print(fun(1, 2, c=3, d=4))  # 10
```

### Are arguments passed by value or by reference

Neither exactly. Python uses **pass by object reference** (also called pass by assignment). The parameter becomes a new name for the same object.

- If you **mutate** the object, the caller sees the change.
- If you **reassign** the name, the caller does not.

```python
def mutate(items):
    items.append(4)

def reassign(items):
    items = [100]

a = [1, 2, 3]
mutate(a)
print(a)  # [1, 2, 3, 4]
reassign(a)
print(a)  # [1, 2, 3, 4]
```

### What is the mutable default argument problem

Default values are created **only once**, when the function is defined. So a mutable default is shared between calls.

```python
def bad(item, box=[]):
    box.append(item)
    return box

print(bad(1))  # [1]
print(bad(2))  # [1, 2]

def good(item, box=None):
    if box is None:
        box = []
    box.append(item)
    return box

print(good(1))  # [1]
print(good(2))  # [2]
```

### What is a lambda function

A small anonymous function with a **single expression**. It is mostly used as a `key` or a short callback.

```python
square = lambda x: x * x
print(square(5))  # 25
print(sorted(["ccc", "a", "bb"], key=lambda s: len(s)))  # ['a', 'bb', 'ccc']
```

### What is the difference between def and lambda

| def | lambda |
| --- | --- |
| Has a name | Anonymous |
| Many statements | One expression |
| Uses `return` | Returns the expression automatically |
| Can have a docstring | Cannot |

### What are map(), filter() and reduce()

- `map()` applies a function to every item.
- `filter()` keeps items for which the function is true.
- `reduce()` combines all items into one value.

```python
from functools import reduce

nums = [1, 2, 3, 4]
print(list(map(lambda x: x * 2, nums)))          # [2, 4, 6, 8]
print(list(filter(lambda x: x % 2 == 0, nums)))  # [2, 4]
print(reduce(lambda a, b: a + b, nums, 0))       # 10
```

`map` and `filter` return lazy iterators, not lists.

### What are zip() and enumerate()

```python
names = ["A", "B", "C"]
marks = [90, 80]
print(list(zip(names, marks)))       # [('A', 90), ('B', 80)]
for i, name in enumerate(names, 1):
    print(i, name, end="; ")         # 1 A; 2 B; 3 C;
print()
```

`zip` stops at the shortest input. Use `strict=True` (3.10+) to raise an error on unequal lengths.

### What are any() and all()

```python
print(any([0, "", 3]))  # True
print(all([1, 2, 0]))   # False
print(all([]), any([])) # True False
```

### What are first class functions and higher order functions

**First class**: functions can be stored in variables, passed and returned like any value. **Higher order**: a function that takes or returns another function.

```python
def greet(name):
    return "Hello " + name

def apply(func, value):
    return func(value)

say = greet
print(apply(say, "Akash"))  # Hello Akash
```

### What is a closure

An inner function that **remembers variables of the outer function** even after the outer function has finished.

```python
def counter():
    count = 0
    def next_value():
        nonlocal count
        count += 1
        return count
    return next_value

c = counter()
print(c(), c(), c())  # 1 2 3
```

Three conditions: a nested function, it uses a variable of the outer function, and the outer function returns it.

### What is late binding in closures

A closure reads the variable when it is **called**, not when it is created.

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])  # [2, 2, 2]

funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])  # [0, 1, 2]
```

### What is recursion

A function calling itself. It needs a **base case**. Python limits the depth (1000 by default, see `sys.getrecursionlimit()`) and raises `RecursionError`. Python does not do tail call optimization.

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))  # 120
```

### What is memoization

Caching results so that repeated calls are not computed again.

```python
from functools import lru_cache

@lru_cache(maxsize=None)   # or functools.cache
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(50))  # 12586269025
```

### What is functools.partial

It creates a new function with some arguments already filled in.

```python
from functools import partial

def power(base, exp):
    return base ** exp

square = partial(power, exp=2)
print(square(6))  # 36
```

### What are function annotations and type hints

Hints about expected types. **Python does not enforce them** at runtime. Tools like mypy and Pyright, and libraries like Pydantic, use them.

```python
def add(a: int, b: int = 0) -> int:
    return a + b

print(add("x", "y"))  # xy
```

---

## 7. ITERATORS, GENERATORS AND DECORATORS

### What is the difference between an iterable and an iterator

| Iterable | Iterator |
| --- | --- |
| Can be looped over | Gives items one at a time |
| Has `__iter__()` (or `__getitem__`) | Has `__iter__()` and `__next__()` |
| list, str, dict | object returned by `iter()` |

```python
nums = [1, 2]
it = iter(nums)
print(next(it))        # 1
print(next(it))        # 2
print(next(it, "end")) # end
```

Without a default value, `next()` raises `StopIteration` when items are over.

### How does a for loop work internally

It calls `iter()` on the object, then calls `next()` again and again until `StopIteration` is raised.

### How do you create a custom iterator

```python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        self.current -= 1
        return self.current + 1

print(list(Countdown(3)))  # [3, 2, 1]
```

### What is a generator

A function that uses `yield`. It returns a generator object (an iterator) that produces values **lazily**, pausing after each `yield` and keeping its local state.

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

g = countdown(3)
print(next(g))  # 3
print(list(g))  # [2, 1]
print(list(g))  # []  (a generator can be used only once)
```

### What is the difference between yield and return

| return | yield |
| --- | --- |
| Ends the function | Pauses the function |
| Gives one result | Can give many results |
| Local state is lost | Local state is kept |

### What is the difference between a list comprehension and a generator expression

```python
import sys
lst = [x for x in range(10000)]
gen = (x for x in range(10000))
print(sys.getsizeof(gen) < sys.getsizeof(lst))  # True
print(sum(x * x for x in range(4)))             # 14
```

A list stores all items. A generator creates one at a time, which is best for large data or streams.

### What are yield from and send()

`yield from` delegates to another iterable. `send()` passes a value into a paused generator.

```python
def chain():
    yield from [1, 2]
    yield from "ab"

print(list(chain()))  # [1, 2, 'a', 'b']

def echo():
    while True:
        value = yield
        print("Got", value)

g = echo()
next(g)        # move to first yield
g.send(10)     # Got 10
g.close()
```

### What is the itertools module

Fast tools for working with iterators.

```python
from itertools import chain, islice, count, permutations, combinations, groupby

print(list(chain([1], [2])))             # [1, 2]
print(list(islice(count(10), 3)))        # [10, 11, 12]
print(len(list(permutations("abc", 2))))  # 6
print(list(combinations("abc", 2)))
# [('a', 'b'), ('a', 'c'), ('b', 'c')]
print([(k, len(list(g))) for k, g in groupby("aaabcc")])
# [('a', 3), ('b', 1), ('c', 2)]
```

`groupby` groups only **neighbouring** equal items, so sort first if needed.

### What is a decorator

A function that takes a function and returns a new function with extra behaviour, **without changing the original code**. Common uses are logging, timing, authentication and caching.

`@decorator` above `def fun` is the same as `fun = decorator(fun)`.

```python
from functools import wraps

def log(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print("Calling", func.__name__)
        result = func(*args, **kwargs)
        print("Done")
        return result
    return wrapper

@log
def add(a, b):
    return a + b

print(add(2, 3))
# Calling add
# Done
# 5
```

### Why do we use functools.wraps

Without it, the decorated function loses its name and docstring and shows the wrapper's details.

### How do you write a decorator with arguments

Add one more level of function.

```python
from functools import wraps

def repeat(times):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def hello():
    print("Hello")

hello()  # prints Hello three times
```

### In what order are multiple decorators applied

They are applied **bottom to top**. The top one is the outermost when the function runs.

```python
def bold(f):
    return lambda: "<b>" + f() + "</b>"

def italic(f):
    return lambda: "<i>" + f() + "</i>"

@bold
@italic
def text():
    return "hi"

print(text())  # <b><i>hi</i></b>
```

### Can a class be used as a decorator

Yes, if its objects are callable.

```python
class CountCalls:
    def __init__(self, func):
        self.func = func
        self.calls = 0

    def __call__(self, *args):
        self.calls += 1
        return self.func(*args)

@CountCalls
def hi():
    return "hi"

hi()
hi()
print(hi.calls)  # 2
```

---

## 8. OBJECT ORIENTED PROGRAMMING

### What are a class and an object

A class is a blueprint. An object is an instance created from that blueprint.

```python
class Student:
    def __init__(self, name):
        self.name = name

    def greet(self):
        return "Hi " + self.name

s = Student("Akash")
print(s.greet())  # Hi Akash
```

### What are the four pillars of OOP

- **Encapsulation**: keeping data and methods together and controlling access.
- **Abstraction**: showing what an object does and hiding how.
- **Inheritance**: reusing the features of a parent class.
- **Polymorphism**: the same method name behaving differently.

### What is self

`self` is the current object. `s.greet()` is the same as `Student.greet(s)`. It is not a keyword, only a strong convention, and it must be the first parameter of instance methods.

### What is __init__

The **initializer**. It is called automatically after an object is created, to set its attributes. It does not create the object and must return `None`. People often call it the constructor.

### What is the difference between __new__ and __init__

| __new__ | __init__ |
| --- | --- |
| Creates and returns the object | Initializes the created object |
| Called first | Called second |
| Receives `cls` | Receives `self` |
| Rarely overridden (singleton, immutable types) | Very commonly used |

```python
class Demo:
    def __new__(cls):
        print("new")
        return super().__new__(cls)

    def __init__(self):
        print("init")

Demo()
# new
# init
```

### What is the difference between class variables and instance variables

A **class variable** is shared by all objects. An **instance variable** belongs to one object.

```python
class Car:
    wheels = 4                 # class variable

    def __init__(self, color):
        self.color = color     # instance variable

a, b = Car("red"), Car("blue")
a.wheels = 5                   # creates an instance variable on a only
print(a.wheels, b.wheels, Car.wheels)  # 5 4 4
```

### What is the trap with a mutable class variable

```python
class Dog:
    tricks = []

    def add(self, trick):
        self.tricks.append(trick)

a, b = Dog(), Dog()
a.add("roll")
print(b.tricks)  # ['roll']
```

Fix it by creating `self.tricks = []` inside `__init__`.

### What is the difference between instance, class and static methods

| Method | First parameter | Can access | Common use |
| --- | --- | --- | --- |
| Instance | `self` | object and class data | normal behaviour |
| Class (`@classmethod`) | `cls` | class data | alternative constructors |
| Static (`@staticmethod`) | none | only what is passed | helper functions |

```python
class Person:
    species = "Human"

    def __init__(self, name):
        self.name = name

    def show(self):
        return self.name

    @classmethod
    def from_string(cls, text):
        return cls(text.split("-")[0])

    @staticmethod
    def is_adult(age):
        return age >= 18

print(Person.from_string("Akash-22").show())  # Akash
print(Person.is_adult(20))                    # True
```

### Are there access modifiers in Python

There is no strict `private` or `protected`. We use naming conventions.

| Name | Meaning |
| --- | --- |
| `name` | public |
| `_name` | internal, "please do not touch" |
| `__name` | name mangled to `_ClassName__name` |

```python
class Account:
    def __init__(self):
        self._type = "savings"
        self.__balance = 100

a = Account()
print(a._type)             # savings
print(a._Account__balance) # 100
print(hasattr(a, "__balance"))  # False
```

The main purpose of name mangling is to avoid name clashes in subclasses, not security.

### What is encapsulation and the property decorator

`@property` lets us use a method like an attribute, so we can add validation without changing how the class is used.

```python
class Account:
    def __init__(self, balance):
        self.balance = balance      # uses the setter

    @property
    def balance(self):
        return self._balance

    @balance.setter
    def balance(self, value):
        if value < 0:
            raise ValueError("Negative balance")
        self._balance = value

a = Account(100)
a.balance = 200
print(a.balance)  # 200
try:
    a.balance = -1
except ValueError as e:
    print(e)      # Negative balance
```

### What is inheritance and what are its types

A child class reuses and extends a parent class.

- Single: one parent, one child.
- Multiple: one child, many parents.
- Multilevel: A to B to C.
- Hierarchical: one parent, many children.
- Hybrid: a mix of these.

```python
class Animal:
    def eat(self):
        return "eating"

class Dog(Animal):
    def bark(self):
        return "bark"

d = Dog()
print(d.eat(), d.bark())                # eating bark
print(isinstance(d, Animal))            # True
print(issubclass(Dog, Animal))          # True
```

### What is super()

It calls the next method in the **Method Resolution Order**, usually the parent's method.

```python
class Person:
    def __init__(self, name):
        self.name = name

class Student(Person):
    def __init__(self, name, roll):
        super().__init__(name)
        self.roll = roll

s = Student("Akash", 1)
print(s.name, s.roll)  # Akash 1
```

### What is MRO and the diamond problem

MRO is the order in which Python searches classes for an attribute. Python uses **C3 linearization**: a child comes before its parents, and parents keep the order written in the class definition. This solves the diamond problem.

```python
class A:
    def hello(self):
        return "A"

class B(A):
    pass

class C(A):
    def hello(self):
        return "C"

class D(B, C):
    pass

print(D().hello())                    # C
print([k.__name__ for k in D.__mro__])  # ['D', 'B', 'C', 'A', 'object']
```

### What is polymorphism and duck typing

The same operation works on different objects. **Duck typing** means Python cares about what an object can do, not its class: "if it walks like a duck and quacks like a duck, it is a duck".

```python
class Dog:
    def sound(self):
        return "Bark"

class Cat:
    def sound(self):
        return "Meow"

for animal in (Dog(), Cat()):
    print(animal.sound(), end=" ")  # Bark Meow
print()
print(len("abc"), len([1, 2]))      # 3 2
```

### Does Python support method overloading

Not the Java or C++ way. A second method with the same name **replaces** the first one. We get similar behaviour using default arguments, `*args`, or `functools.singledispatchmethod`.

```python
class Math:
    def add(self, a, b=0, c=0):
        return a + b + c

print(Math().add(1), Math().add(1, 2, 3))  # 1 6

from functools import singledispatch

@singledispatch
def describe(x):
    return "object"

@describe.register
def _(x: int):
    return "int"

print(describe(1), describe("a"))  # int object
```

`typing.overload` is only for type checkers.

### What is method overriding

A child class defines a method with the same name as the parent method, and the child's version is used.

### What are abstraction and abstract classes

An abstract class is a blueprint that cannot be instantiated until all abstract methods are implemented. Use the `abc` module.

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Square(Shape):
    def __init__(self, side):
        self.side = side

    def area(self):
        return self.side ** 2

print(Square(4).area())  # 16
try:
    Shape()
except TypeError:
    print("Cannot create")  # Cannot create
```

### Does Python have interfaces

There is no `interface` keyword. We use an abstract class with only abstract methods, or `typing.Protocol`, which matches by structure without inheritance.

```python
from typing import Protocol

class Flyer(Protocol):
    def fly(self) -> str: ...

class Bird:
    def fly(self) -> str:
        return "flap"

def start(f: Flyer) -> str:
    return f.fly()

print(start(Bird()))  # flap
```

### What are magic or dunder methods

Special methods with double underscores that Python calls automatically.

| Method | Called by |
| --- | --- |
| `__init__` | object creation |
| `__str__`, `__repr__` | `print()`, `repr()` |
| `__len__` | `len()` |
| `__getitem__` | `obj[key]` |
| `__iter__`, `__next__` | loops |
| `__eq__`, `__lt__`, `__hash__` | comparison and hashing |
| `__add__` | `+` |
| `__call__` | `obj()` |
| `__enter__`, `__exit__` | `with` |

### What is operator overloading

Defining how operators work for our own class.

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __eq__(self, other):
        return (self.x, self.y) == (other.x, other.y)

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

print(Vector(1, 2) + Vector(3, 4))     # Vector(4, 6)
print(Vector(1, 2) == Vector(1, 2))    # True
```

If you define `__eq__` without `__hash__`, the objects become unhashable.

### What is the difference between __str__ and __repr__

`__str__` is a readable text for users. `__repr__` is a detailed text for developers, ideally showing how to recreate the object. If `__str__` is missing, `__repr__` is used.

```python
import datetime
d = datetime.date(2026, 1, 5)
print(str(d))   # 2026-01-05
print(repr(d))  # datetime.date(2026, 1, 5)
```

### What is a dataclass

`@dataclass` generates `__init__`, `__repr__` and `__eq__` for classes that mainly hold data.

```python
from dataclasses import dataclass, field

@dataclass
class Item:
    name: str
    price: float = 0
    tags: list = field(default_factory=list)

print(Item("Pen", 10))  # Item(name='Pen', price=10, tags=[])
```

`@dataclass(frozen=True)` makes objects read only.

### What is __slots__

It fixes the allowed attributes and removes the per-object `__dict__`, which saves memory when there are many objects.

```python
class Point:
    __slots__ = ("x", "y")

p = Point()
p.x = 1
try:
    p.z = 3
except AttributeError:
    print("Not allowed")  # Not allowed
```

### What is the difference between composition and inheritance

Inheritance is an **is-a** relation (Dog is an Animal). Composition is a **has-a** relation (Car has an Engine). Composition is usually more flexible.

```python
class Engine:
    def start(self):
        return "vroom"

class Car:
    def __init__(self):
        self.engine = Engine()

print(Car().engine.start())  # vroom
```

### How do you create a Singleton class

A singleton allows only one object, for example one configuration object. In Python, a module is already a natural singleton.

```python
class Singleton:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

print(Singleton() is Singleton())  # True
```

This simple version is not thread safe; add a lock if threads can create it.

### What is the factory pattern

A function or method that decides which class to create.

```python
class Circle:
    name = "circle"

class Square:
    name = "square"

def shape_factory(kind):
    return {"circle": Circle, "square": Square}[kind]()

print(shape_factory("circle").name)  # circle
```

### What is a metaclass

A class of a class. A class creates objects; a metaclass creates classes. The default metaclass is `type`. Frameworks such as ORMs use them.

```python
class Meta(type):
    def __new__(mcs, name, bases, attrs):
        attrs["created_by"] = "Meta"
        return super().__new__(mcs, name, bases, attrs)

class Demo(metaclass=Meta):
    pass

print(Demo.created_by)  # Meta

Car = type("Car", (), {"wheels": 4})  # class created at runtime
print(Car().wheels)     # 4
```

For most needs, `__init_subclass__` or a class decorator is simpler.

### How do you prevent a class from being inherited

`typing.final` tells type checkers. To enforce it at runtime, use `__init_subclass__`.

```python
class Sealed:
    def __init_subclass__(cls, **kwargs):
        raise TypeError("Cannot inherit")

try:
    class Child(Sealed):
        pass
except TypeError as e:
    print(e)  # Cannot inherit
```

### What is monkey patching

Changing a class or module **at runtime**. It is useful in testing, but it can make code confusing.

```python
class Greet:
    def hello(self):
        return "Hello"

Greet.hello = lambda self: "Patched"
print(Greet().hello())  # Patched
```

### What are getattr, setattr and hasattr

They work with attributes using a string name.

```python
class User:
    pass

u = User()
setattr(u, "name", "Akash")
print(getattr(u, "name"))       # Akash
print(getattr(u, "age", 0))     # 0
print(hasattr(u, "name"))       # True
print(u.__dict__)               # {'name': 'Akash'}
```

### What is the difference between __getattr__ and __getattribute__

`__getattribute__` runs for **every** attribute access. `__getattr__` runs only when normal lookup **fails**.

### What is a descriptor

An object that defines `__get__`, `__set__` or `__delete__` and controls access to a class attribute. `property`, methods, `classmethod` and `staticmethod` are built on descriptors.

```python
class Positive:
    def __set_name__(self, owner, name):
        self.name = "_" + name

    def __get__(self, obj, owner):
        return getattr(obj, self.name)

    def __set__(self, obj, value):
        if value <= 0:
            raise ValueError("Must be positive")
        setattr(obj, self.name, value)

class Product:
    price = Positive()

p = Product()
p.price = 50
print(p.price)  # 50
```

### What are SOLID principles

- **S**ingle Responsibility: one class, one job.
- **O**pen/Closed: open for extension, closed for modification.
- **L**iskov Substitution: a child should work wherever the parent works.
- **I**nterface Segregation: prefer small interfaces.
- **D**ependency Inversion: depend on abstractions, not concrete classes.

---

## 9. EXCEPTION HANDLING AND CONTEXT MANAGERS

### What is the difference between a syntax error and an exception

A **syntax error** is found before the code runs. An **exception** happens while the code is running.

### How do you handle exceptions

```python
def divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("Cannot divide by zero")
    except (TypeError, ValueError) as e:
        print("Bad input:", e)
    else:
        print("Result:", result)   # runs only if no exception
    finally:
        print("Done")              # always runs

divide(4, 2)
# Result: 2.0
# Done
divide(1, 0)
# Cannot divide by zero
# Done
```

### What happens if both try and finally return a value

The value from `finally` wins. This is a bad practice, and Python 3.14 shows a warning for it.

```python
def fun():
    try:
        return "try"
    finally:
        return "finally"

print(fun())  # finally
```

### How do you raise an exception and create a custom one

```python
class InsufficientBalance(Exception):
    def __init__(self, amount):
        super().__init__(f"Short by {amount}")
        self.amount = amount

try:
    raise InsufficientBalance(50)
except InsufficientBalance as e:
    print(e)  # Short by 50
```

Inherit from `Exception`, not from `BaseException`.

### What is exception chaining

`raise NewError from original` keeps the original cause.

```python
try:
    try:
        int("abc")
    except ValueError as e:
        raise RuntimeError("Invalid config") from e
except RuntimeError as err:
    print(type(err.__cause__).__name__)  # ValueError
```

A bare `raise` inside `except` re-raises the same exception.

### What is the exception hierarchy and why does except order matter

`BaseException` is the root. `Exception` is the parent of normal errors. `KeyboardInterrupt` and `SystemExit` are not under `Exception`. Python uses the **first matching** `except`, so write specific exceptions before general ones.

### Why should you avoid a bare except

`except:` also catches `KeyboardInterrupt` and `SystemExit`, and hides bugs. Catch specific exceptions.

### What are the common built-in exceptions

| Exception | When it happens |
| --- | --- |
| `TypeError` | wrong type |
| `ValueError` | right type, wrong value |
| `IndexError` | list index out of range |
| `KeyError` | missing dictionary key |
| `AttributeError` | missing attribute |
| `NameError` | name not defined |
| `ZeroDivisionError` | divide by zero |
| `FileNotFoundError` | file missing |
| `ImportError` | import failed |
| `StopIteration` | iterator finished |
| `RecursionError` | recursion too deep |

### What is EAFP and LBYL

- **EAFP**: "Easier to Ask Forgiveness than Permission", try and catch the error. This is common in Python.
- **LBYL**: "Look Before You Leap", check first with `if`.

### What is assert

It checks a condition and raises `AssertionError` if false. Use it for debugging and tests only, **not for validating user input**, because `python -O` removes assertions.

```python
try:
    assert 2 + 2 == 5, "Wrong math"
except AssertionError as e:
    print(e)  # Wrong math
```

### What are exception groups and except*

Python 3.11 added `ExceptionGroup` to raise several exceptions together, mostly in concurrent code. `except*` handles them by type.

```python
try:
    raise ExceptionGroup("many", [ValueError("v"), TypeError("t")])
except* ValueError:
    print("ValueError handled")  # ValueError handled
except* TypeError:
    print("TypeError handled")   # TypeError handled
```

### What is a context manager and the with statement

A context manager performs **setup and cleanup** automatically, even if an error occurs. It implements `__enter__` and `__exit__`.

```python
class Resource:
    def __enter__(self):
        print("open")
        return self

    def __exit__(self, exc_type, exc, tb):
        print("close")
        return False     # True would suppress the exception

with Resource():
    print("working")
# open
# working
# close
```

You can also write one using `contextlib`.

```python
from contextlib import contextmanager, suppress

@contextmanager
def resource():
    print("open")
    try:
        yield "data"
    finally:
        print("close")

with resource() as r:
    print(r)

with suppress(FileNotFoundError):
    open("missing.txt")
```

---

## 10. FILES, MODULES AND PACKAGES

### How do you read and write a file

```python
with open("demo.txt", "w", encoding="utf-8") as f:
    f.write("line 1\nline 2\n")

with open("demo.txt", "a", encoding="utf-8") as f:
    f.write("line 3\n")

with open("demo.txt", encoding="utf-8") as f:
    for line in f:
        print(line.strip())
```

`with` closes the file automatically.

### What are the file modes

| Mode | Meaning |
| --- | --- |
| `r` | read (default), error if missing |
| `w` | write, erases old content |
| `a` | append |
| `x` | create, error if it exists |
| `b` | binary |
| `+` | read and write |

### What is the difference between read(), readline() and readlines()

`read()` returns the whole file as one string, `readline()` returns one line, `readlines()` returns a list of all lines. `seek()` moves the file cursor and `tell()` shows its position.

### How do you read a very large file

Do not load it all at once. Loop line by line, read in chunks, or use `pandas.read_csv(..., chunksize=...)`.

```python
def read_chunks(path, size=1024):
    with open(path, "rb") as f:
        while chunk := f.read(size):
            yield chunk
```

### How do you delete or check a file

```python
from pathlib import Path

p = Path("temp.txt")
p.write_text("hi")
print(p.exists())        # True
p.unlink()               # same as os.remove
print(p.exists())        # False
```

### How do you work with CSV and JSON

```python
import csv, json

with open("s.csv", "w", newline="") as f:
    w = csv.DictWriter(f, fieldnames=["name", "marks"])
    w.writeheader()
    w.writerow({"name": "Akash", "marks": 90})

with open("s.csv", newline="") as f:
    print(list(csv.DictReader(f)))  # [{'name': 'Akash', 'marks': '90'}]

text = json.dumps({"ok": True, "v": None})
print(text)              # {"ok": true, "v": null}
print(json.loads(text))  # {'ok': True, 'v': None}
```

`dumps`/`loads` work with strings; `dump`/`load` work with files.

### What is pickling and unpickling

Converting a Python object into a byte stream (pickling) and back (unpickling).

```python
import pickle

data = pickle.dumps({"a": [1, 2]})
print(pickle.loads(data))  # {'a': [1, 2]}
```

**Never unpickle data from an untrusted source**; it can run malicious code.

### What is the difference between pickle and JSON

| pickle | JSON |
| --- | --- |
| Binary | Text |
| Python only | Language independent |
| Most Python objects | Basic types only |
| Unsafe with untrusted data | Safe to parse |

### What is a module and a package

- **Module**: a single `.py` file.
- **Package**: a folder of modules. It usually has `__init__.py`. Folders without it can work as "namespace packages".
- **Library**: an informal word for a collection of packages and modules.

```
shop/
    __init__.py
    cart.py
    payment/
        __init__.py
        card.py
```

```
import math
import datetime as dt
from shop.payment import card
from . import cart          # relative import inside a package
```

### What is __name__ == "__main__"

`__name__` is `"__main__"` when the file is run directly, and the module name when it is imported. The check stops some code from running on import.

```python
def main():
    print("Running")

if __name__ == "__main__":
    main()  # Running
```

### How does Python find a module

It checks `sys.modules` (already imported modules), then built-in modules, then the folders in `sys.path` (script folder, `PYTHONPATH`, standard library, `site-packages`).

### What is PYTHONPATH

An environment variable that adds extra folders to the module search path.

### Is a module executed every time it is imported

No. It runs once and is cached in `sys.modules`. Use `importlib.reload()` to run it again.

### What is a circular import and how do you fix it

Two modules import each other. Fix it by moving shared code to a third module, importing inside the function, or redesigning the dependency.

### What is a lazy import

In **Python 3.15**, `lazy import json` delays loading the module until it is first used, which makes startup faster. It is allowed only at module level.

### What is a virtual environment

A separate Python environment for one project, so that different projects can use different package versions.

```
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install requests
pip freeze > requirements.txt
pip install -r requirements.txt
deactivate
```

### What is PIP

The standard package installer for Python. It installs packages from PyPI. Modern projects list their details and dependencies in `pyproject.toml`; tools like Poetry and uv are also popular.

### What are the os and sys modules

`os` talks to the operating system (folders, environment variables). `sys` talks to the interpreter (`sys.argv`, `sys.path`, `sys.exit`).

```python
import os, sys

print(os.path.join("a", "b"))  # a/b  (a\b on Windows)
home = os.environ.get("HOME", "not set")
print(sys.version_info.major)  # 3
```

### How do you make a Python script executable on Unix

Add `#!/usr/bin/env python3` as the first line and run `chmod +x script.py`.

---

## 11. MEMORY MANAGEMENT AND INTERNALS

### How is memory managed in Python

- All objects live in a **private heap** managed by Python.
- CPython's allocator (**pymalloc**) handles small objects efficiently.
- **Reference counting** frees most objects immediately.
- A **cyclic garbage collector** cleans reference cycles.

### What is reference counting

Each object keeps a count of references to it. When the count becomes zero, the memory is freed.

```python
import sys
a = []
before = sys.getrefcount(a)
b = a
print(sys.getrefcount(a) - before)  # 1
del b
print(sys.getrefcount(a) - before)  # 0
```

`del` removes a **name**, not necessarily the object.

### What is garbage collection and a reference cycle

If two objects refer to each other, their count never becomes zero. The `gc` module finds and removes such cycles. It is **generational**: new objects are checked more often than old ones.

```python
import gc

class Node:
    pass

a, b = Node(), Node()
a.other, b.other = b, a
del a, b
print(gc.collect() > 0)  # True
```

### What is a weak reference

A reference that does not increase the reference count, useful for caches.

```python
import weakref

class Big:
    pass

obj = Big()
ref = weakref.ref(obj)
del obj
print(ref())  # None
```

### Can there be memory leaks in Python

Yes, for example from caches or global lists that keep growing, or references that are never released. `tracemalloc` helps to find them.

### What is __del__

A finalizer called just before an object is destroyed. Its timing is not guaranteed, so use context managers for cleanup.

### What is the GIL

The **Global Interpreter Lock** is a lock in standard CPython that lets only **one thread execute Python bytecode at a time**. It keeps memory management (reference counting) simple and safe.

- **CPU-bound** threads do not run in parallel.
- **I/O-bound** threads still help, because the GIL is released while waiting.
- Use `multiprocessing` for CPU-bound work. Libraries like NumPy can release the GIL inside C code.

### Can Python run without the GIL

Yes. A **free-threaded build** was added as experimental in Python 3.13 and became officially supported in Python 3.14. It is a separate build (often named `python3.14t`), so the GIL still exists in the standard build.

### Does the GIL make my code thread safe

No. An operation like `count += 1` has several steps, so another thread can interrupt it. Use a `Lock`.

### How do you optimize a Python program

1. **Measure first** using `cProfile` or `timeit`.
2. Choose a better algorithm and data structure (set or dict for lookups).
3. Use built-ins, comprehensions and `join()`.
4. Cache repeated work with `lru_cache`.
5. Use generators to save memory.
6. Use multiprocessing or asyncio where suitable.
7. Use NumPy, Cython or PyPy for heavy computation.

```python
import timeit
t = timeit.timeit("sum(range(100))", number=1000)
print(t > 0)  # True
```

---

## 12. MULTITHREADING, MULTIPROCESSING AND ASYNCIO

### What is the difference between concurrency and parallelism

**Concurrency**: many tasks make progress by taking turns. **Parallelism**: many tasks run at the same time on different cores.

### What is the difference between a process and a thread

| Process | Thread |
| --- | --- |
| Own memory space | Shares memory of its process |
| Heavier to create | Lighter |
| Communicates using queues, pipes | Shares variables directly |
| A crash is isolated | Can affect the whole process |

### What is multithreading

Running several threads inside one process. Best for **I/O-bound** tasks such as network calls and file operations.

```python
import threading
import time

def task(name):
    time.sleep(0.1)
    print("Done", name)

threads = [threading.Thread(target=task, args=(i,)) for i in range(2)]
for t in threads:
    t.start()
for t in threads:
    t.join()      # wait for completion
print("All finished")
```

### What is a race condition and how do you prevent it

The result depends on the timing of threads changing shared data. Protect the data with a lock.

```python
import threading

count = 0
lock = threading.Lock()

def work():
    global count
    for _ in range(10000):
        with lock:
            count += 1

threads = [threading.Thread(target=work) for _ in range(4)]
for t in threads:
    t.start()
for t in threads:
    t.join()
print(count)  # 40000
```

### What is a deadlock

Two threads wait for each other's lock forever. Avoid it by always taking locks in the same order or using timeouts.

### What are RLock, Semaphore, Event and daemon threads

- `RLock`: the same thread can lock it again.
- `Semaphore`: allows a limited number of threads.
- `Event`: one thread signals others.
- **Daemon thread**: stops automatically when the main program ends.

### What is multiprocessing

Running several processes, each with its own interpreter and memory. Best for **CPU-bound** tasks.

```python
from multiprocessing import Pool

def square(n):
    return n * n

if __name__ == "__main__":
    with Pool(2) as pool:
        print(pool.map(square, [1, 2, 3]))  # [1, 4, 9]
```

### What are ThreadPoolExecutor and ProcessPoolExecutor

A simple high-level way to run tasks in a pool.

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=3) as ex:
    print(list(ex.map(lambda x: x * 2, [1, 2, 3])))  # [2, 4, 6]
```

### What is asyncio, async and await

`asyncio` runs many I/O tasks in a **single thread** using an **event loop**. A function declared with `async def` is a **coroutine**. `await` pauses it so other coroutines can run.

```python
import asyncio

async def fetch(name, delay):
    await asyncio.sleep(delay)
    return name

async def main():
    results = await asyncio.gather(fetch("A", 0.2), fetch("B", 0.1))
    print(results)  # ['A', 'B']

asyncio.run(main())
```

The total time is about 0.2 seconds, not 0.3. `gather` keeps the input order.

### What is a TaskGroup

Added in 3.11. It waits for all tasks, and cancels the others if one fails.

```python
import asyncio

async def double(x):
    await asyncio.sleep(0)
    return x * 2

async def main():
    async with asyncio.TaskGroup() as tg:
        a = tg.create_task(double(1))
        b = tg.create_task(double(2))
    print(a.result(), b.result())  # 2 4

asyncio.run(main())
```

### What happens if you use time.sleep() inside async code

It blocks the whole event loop. Use `await asyncio.sleep()`, or `await asyncio.to_thread(func)` for blocking functions.

### What is the difference between a coroutine and a thread

A thread is switched by the operating system at any time. A coroutine gives up control only at `await`, and it is much lighter.

### When should you use threading, multiprocessing or asyncio

| Situation | Choose |
| --- | --- |
| CPU heavy (image processing, calculations) | multiprocessing |
| I/O work with blocking libraries | threading |
| Thousands of network connections with async libraries | asyncio |

---

## 13. TESTING, DEBUGGING AND LOGGING

### What is unit testing

Testing the smallest parts of code, such as one function, in isolation. Python has the built-in `unittest` module.

```python
import unittest

def add(a, b):
    return a + b

class TestAdd(unittest.TestCase):
    def setUp(self):              # runs before every test
        self.a = 2

    def test_add(self):
        self.assertEqual(add(self.a, 3), 5)

unittest.main(argv=["x"], exit=False, verbosity=0)
```

### What is pytest

A popular third-party testing tool. It uses plain `assert`, has **fixtures** for setup and supports **parametrize**.

```
import pytest

@pytest.fixture
def numbers():
    return [1, 2, 3]

def test_sum(numbers):
    assert sum(numbers) == 6

@pytest.mark.parametrize("a, b, out", [(1, 2, 3), (2, 2, 4)])
def test_add(a, b, out):
    assert a + b == out
```

### What is mocking

Replacing a real dependency (API, database) with a fake object, so the test is fast and predictable.

```python
from unittest.mock import Mock

api = Mock()
api.get_user.return_value = {"name": "Akash"}

def get_name(client):
    return client.get_user(1)["name"]

print(get_name(api))  # Akash
api.get_user.assert_called_once_with(1)
```

`patch()` temporarily replaces an object by its import path.

### How do you debug a Python program

- Call `breakpoint()` to start the `pdb` debugger.
- Common commands: `n` next, `s` step into, `c` continue, `p x` print, `l` list, `q` quit.
- Use IDE debuggers and logging.

### Why use logging instead of print

Logging has levels, timestamps and can write to files. Levels are DEBUG, INFO, WARNING, ERROR, CRITICAL. The default level is WARNING.

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")
logging.info("Server started")
try:
    1 / 0
except ZeroDivisionError:
    logging.exception("Failed")   # includes the traceback
```

### How do you read a traceback

Read from the **bottom**: the last line gives the error type and message, and the lines above show the chain of calls that led there.

### What are linters and formatters

Pylint, Flake8 and Ruff find problems without running the code. Black and Ruff format code. mypy and Pyright check types.

---

## 14. LIBRARIES, WEB AND DATABASES

### What are regular expressions

Patterns used to search and replace text, using the `re` module.

```python
import re

text = "Mail: akash@test.com, Date: 2026-01-05"
print(re.search(r"\w+@\w+\.\w+", text).group())  # akash@test.com
print(re.findall(r"\d+", text))                  # ['2026', '01', '05']
print(re.sub(r"(\d{4})-(\d{2})-(\d{2})", r"\3-\2-\1", "2026-01-05"))
# 05-01-2026
pattern = re.compile(r"ab{2,4}")
print(bool(pattern.fullmatch("abbb")))           # True
```

- `match` checks at the start, `search` anywhere, `fullmatch` the whole string.
- `.` any character, `\d` digit, `\w` word character, `\s` space, `^` start, `$` end.
- `*` zero or more, `+` one or more, `?` optional. Add `?` after them for non-greedy matching.

### What is NumPy and why is it faster than lists

A library for numerical arrays. It stores values of **one type in contiguous memory** and runs loops in C (**vectorization**).

```
import numpy as np

a = np.array([1, 2, 3])
print(a * 2)          # [2 4 6]
m = np.arange(6).reshape(2, 3)
print(m.shape)        # (2, 3)
print(m.sum(axis=0))  # [3 5 7]
print(a[a > 1])       # [2 3]
```

**Broadcasting** lets NumPy work with arrays of different but compatible shapes, such as array plus a single number.

### What is pandas

A library for data analysis. **Series** is one dimensional, **DataFrame** is a two dimensional table.

```
import pandas as pd

df = pd.DataFrame({"city": ["D", "M", "D"], "sales": [10, 20, None]})
df.head()
df.isna().sum()                              # count missing values
df["sales"] = df["sales"].fillna(0)          # fill missing values
df[df["sales"] > 5]                          # filter rows
df.groupby("city")["sales"].sum()            # aggregate
df.drop_duplicates()
df.loc[0, "city"]                            # by label
df.iloc[0, 0]                                # by position
pd.merge(df1, df2, on="id", how="left")      # like SQL join
pd.concat([df1, df2])                        # stack rows
```

`DataFrame.append()` was removed in pandas 2.0, so use `pd.concat()`.

### What are the steps to train a machine learning model

1. Collect and clean the data.
2. Split into training and test sets.
3. Preprocess (scaling, encoding).
4. Train the model.
5. Evaluate, for example with cross-validation.
6. Tune and save the model.

```
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.linear_model import LogisticRegression

X, y = load_iris(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=1)
model = LogisticRegression(max_iter=500).fit(X_train, y_train)
print(model.score(X_test, y_test))
print(cross_val_score(model, X, y, cv=5).mean())
```

### What is the difference between Django, Flask and FastAPI

| Django | Flask | FastAPI |
| --- | --- | --- |
| Full featured (ORM, admin, auth) | Minimal, add what you need | Built for APIs |
| Large applications | Small to medium apps | High performance APIs |
| MVT pattern | Flexible | Type hints, validation, automatic docs |

```
# Flask
from flask import Flask, jsonify, request

app = Flask(__name__)
users = []

@app.get("/users")
def list_users():
    return jsonify(users)

@app.post("/users")
def add_user():
    users.append(request.get_json())
    return jsonify(users[-1]), 201
```

### What are WSGI and ASGI

Standard interfaces between a web server and a Python application. **WSGI** is synchronous. **ASGI** supports async and WebSockets.

### What is the MVT pattern in Django

**Model** (data), **View** (logic), **Template** (presentation). A new project is created with `django-admin startproject mysite`, and apps with `python manage.py startapp blog`.

### What is middleware

Code that runs before and after a request is handled, for example logging or authentication.

### What is a REST API and what are the HTTP methods

An API that works with resources over HTTP. `GET` read, `POST` create, `PUT` replace, `PATCH` partial update, `DELETE` remove. Common status codes: 200, 201, 400, 401, 403, 404, 500.

### How do you make an HTTP request

```
import requests

r = requests.get("https://api.example.com/users", params={"page": 1}, timeout=5)
r.raise_for_status()
print(r.json())
```

Always set a `timeout`.

### What is an ORM

Object Relational Mapping lets us work with database tables as Python classes. Examples: Django ORM and SQLAlchemy. A common problem is the **N+1 query** problem, solved in Django with `select_related` or `prefetch_related`.

### How do you connect to a SQL database

Connect, create a cursor, execute, commit and close. Use **parameterized queries** to prevent SQL injection.

```python
import sqlite3

con = sqlite3.connect(":memory:")
cur = con.cursor()
cur.execute("CREATE TABLE student (name TEXT, marks INT)")
cur.execute("INSERT INTO student VALUES (?, ?)", ("Akash", 90))
con.commit()
cur.execute("SELECT * FROM student WHERE name = ?", ("Akash",))
print(cur.fetchall())  # [('Akash', 90)]
con.close()
```

### How do you work with a NoSQL database

Use a driver, for example `pymongo` for MongoDB or `redis` for Redis. NoSQL databases store documents or key-value data instead of fixed tables.

### What is socket programming

Low level network communication using the `socket` module. A server does `bind`, `listen`, `accept`; a client does `connect`; both use `send` and `recv`.

### How can Python automate tasks

- Files and system: `pathlib`, `shutil`, `subprocess`.
- Command line arguments: `argparse`.
- Web browser: Selenium or Playwright.
- Web scraping: `requests` with BeautifulSoup, or Scrapy.
- Scheduling: cron, APScheduler or Celery.

### How do you use Docker with a Python app

```
FROM python:3.14-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

### How do you work with date, time and random numbers

```python
from datetime import datetime, timedelta
import random, secrets

d = datetime.strptime("2026-01-05", "%Y-%m-%d")
print(d.strftime("%d-%m-%Y"))                 # 05-01-2026
print((d + timedelta(days=30)).date())        # 2026-02-04

random.seed(1)
print(1 <= random.randint(1, 6) <= 6)         # True
print(len(secrets.token_hex(8)))              # 16
```

Use `secrets`, not `random`, for passwords and tokens.

---

## 15. MODERN PYTHON FEATURES

### What are the important features added in recent Python versions

| Version | Important features |
| --- | --- |
| 3.6 | f-strings |
| 3.7 | `dataclasses`, guaranteed dict order |
| 3.8 | walrus `:=`, positional only `/` |
| 3.9 | dict `\|` merge, `list[int]` hints |
| 3.10 | `match-case`, `int \| str` hints |
| 3.11 | faster CPython, exception groups, `TaskGroup` |
| 3.12 | new generic syntax `def f[T]()`, `type` aliases, freer f-strings |
| 3.13 | new interactive shell, experimental free-threading and JIT |
| 3.14 | supported free-threading, t-strings, deferred annotations, `concurrent.interpreters` |
| 3.15 | `lazy import`, `frozendict`, `sentinel`, UTF-8 default encoding, unpacking in comprehensions |

### What is the difference between Python 2 and Python 3

| Python 2 | Python 3 |
| --- | --- |
| `print "hi"` | `print("hi")` |
| `5/2` gives 2 | `5/2` gives 2.5 |
| `range` and `xrange` | only `range` |
| ASCII strings by default | Unicode strings |

Python 2 support ended in 2020.

---

## 16. OUTPUT BASED QUESTIONS

Try to guess the output before reading the comment.

### Output of repeating a list of lists

```python
a = [[]] * 3
a[0].append(1)
print(a)  # [[1], [1], [1]]
```

### Output of += on a list inside a tuple

```python
t = ([1],)
try:
    t[0] += [2]
except TypeError:
    print("TypeError")  # TypeError
print(t)                # ([1, 2],)
```

The list is changed first, and then assigning it back into the tuple fails.

### Output of slicing a mixed tuple

```python
print((0, 1, 2, 3, (4, 5, 6), 7, 8)[::3])  # (0, 3, 8)
```

### Output of string multiplication and boolean addition

```python
print("2" * 3)       # 222
print(True + True)   # 2
```

### Output of chained comparison

```python
print(False == False in [False])  # True
```

It means `(False == False) and (False in [False])`.

### Output of a list copy

```python
a = [1, 2, 3]
b = a
c = a[:]
a[0] = 9
print(b)  # [9, 2, 3]
print(c)  # [1, 2, 3]
```

### Output of name mangling with inheritance

```python
class X:
    def __init__(self):
        self.__n = 5
        self.m = 2

    def show(self):
        print(self.__n, self.m)

class Y(X):
    def __init__(self):
        super().__init__()
        self.__n = 1
        self.m = 6

Y().show()  # 5 6
```

`X` uses `_X__n` and `Y` uses `_Y__n`, so they are different attributes.

### Output of a generator used twice

```python
g = (x for x in range(3))
print(sum(g), sum(g))  # 3 0
```

### Output of round()

```python
print(round(2.5), round(3.5))  # 2 4
```

Python rounds halves to the nearest **even** number.

### Output of dictionary keys

```python
d = {}
d[1] = "a"
d[1.0] = "b"
d["1"] = "c"
print(d)  # {1: 'b', '1': 'c'}
```

---

## 17. CODING QUESTIONS

### Reverse a string and check palindrome

```python
def is_palindrome(text):
    s = [c.lower() for c in text if c.isalnum()]
    return s == s[::-1]

print("Python"[::-1])                          # nohtyP
print(is_palindrome("A man, a plan, a canal: Panama"))  # True
```

### Factorial and Fibonacci

```python
def factorial(n):
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result

def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

print(factorial(5))        # 120
print(list(fibonacci(7)))  # [0, 1, 1, 2, 3, 5, 8]
```

### Check a prime number

```python
def is_prime(n):
    if n < 2:
        return False
    return all(n % i for i in range(2, int(n ** 0.5) + 1))

print([n for n in range(20) if is_prime(n)])  # [2, 3, 5, 7, 11, 13, 17, 19]
```

### FizzBuzz

```python
def fizzbuzz(n):
    return "Fizz" * (n % 3 == 0) + "Buzz" * (n % 5 == 0) or str(n)

print([fizzbuzz(i) for i in [3, 5, 15, 7]])  # ['Fizz', 'Buzz', 'FizzBuzz', '7']
```

### Count frequency and find the first non-repeating character

```python
from collections import Counter

def first_unique(s):
    count = Counter(s)
    return next((c for c in s if count[c] == 1), None)

print(first_unique("swiss"))  # w
```

### Find duplicates in a list

```python
def duplicates(items):
    seen, dup = set(), set()
    for x in items:
        (dup if x in seen else seen).add(x)
    return sorted(dup)

print(duplicates([1, 3, 2, 3, 1]))  # [1, 3]
```

### Remove duplicates but keep order

```python
print(list(dict.fromkeys([3, 1, 3, 2, 1])))  # [3, 1, 2]
```

### Check anagram

```python
from collections import Counter

def is_anagram(a, b):
    return Counter(a) == Counter(b)

print(is_anagram("listen", "silent"))  # True
```

### Two Sum

```python
def two_sum(nums, target):
    seen = {}
    for i, n in enumerate(nums):
        if target - n in seen:
            return [seen[target - n], i]
        seen[n] = i
    return []

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```

Time O(n), space O(n).

### Second largest number

```python
def second_largest(nums):
    unique = sorted(set(nums), reverse=True)
    return unique[1] if len(unique) > 1 else None

print(second_largest([10, 20, 20, 5]))  # 10
```

### Missing number from 0 to n

```python
def missing(nums):
    n = len(nums)
    return n * (n + 1) // 2 - sum(nums)

print(missing([0, 1, 3]))  # 2
```

### Binary search

```python
def binary_search(a, target):
    low, high = 0, len(a) - 1
    while low <= high:
        mid = (low + high) // 2
        if a[mid] == target:
            return mid
        if a[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1

print(binary_search([1, 3, 5, 7, 9], 7))  # 3
```

### Bubble sort

```python
def bubble_sort(a):
    for end in range(len(a) - 1, 0, -1):
        swapped = False
        for i in range(end):
            if a[i] > a[i + 1]:
                a[i], a[i + 1] = a[i + 1], a[i]
                swapped = True
        if not swapped:
            break
    return a

print(bubble_sort([5, 2, 4, 1]))  # [1, 2, 4, 5]
```

### Merge sort

```python
def merge_sort(a):
    if len(a) <= 1:
        return a
    mid = len(a) // 2
    left, right = merge_sort(a[:mid]), merge_sort(a[mid:])
    result, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    return result + left[i:] + right[j:]

print(merge_sort([5, 2, 4, 1]))  # [1, 2, 4, 5]
```

### Valid parentheses

```python
def is_valid(s):
    pairs = {")": "(", "]": "[", "}": "{"}
    stack = []
    for c in s:
        if c in pairs.values():
            stack.append(c)
        elif c in pairs:
            if not stack or stack.pop() != pairs[c]:
                return False
    return not stack

print(is_valid("{[()]}"), is_valid("(]"))  # True False
```

### Flatten a nested list

```python
def flatten(items):
    for x in items:
        if isinstance(x, list):
            yield from flatten(x)
        else:
            yield x

print(list(flatten([1, [2, [3, 4]], 5])))  # [1, 2, 3, 4, 5]
```

### Flatten a nested dictionary

```python
def flat_dict(d, prefix=""):
    out = {}
    for k, v in d.items():
        key = f"{prefix}.{k}" if prefix else k
        if isinstance(v, dict):
            out.update(flat_dict(v, key))
        else:
            out[key] = v
    return out

print(flat_dict({"a": 1, "b": {"c": 2}}))  # {'a': 1, 'b.c': 2}
```

### Group anagrams

```python
from collections import defaultdict

def group_anagrams(words):
    groups = defaultdict(list)
    for w in words:
        groups["".join(sorted(w))].append(w)
    return list(groups.values())

print(group_anagrams(["eat", "tea", "bat"]))  # [['eat', 'tea'], ['bat']]
```

### Longest substring without repeating characters

```python
def longest_unique(s):
    last, start, best = {}, 0, 0
    for i, c in enumerate(s):
        if c in last and last[c] >= start:
            start = last[c] + 1
        last[c] = i
        best = max(best, i - start + 1)
    return best

print(longest_unique("abcabcbb"))  # 3
```

### Reverse a linked list

```python
class Node:
    def __init__(self, value, nxt=None):
        self.value, self.next = value, nxt

def reverse(head):
    prev = None
    while head:
        head.next, prev, head = prev, head, head.next
    return prev

node = reverse(Node(1, Node(2, Node(3))))
while node:
    print(node.value, end=" ")  # 3 2 1
    node = node.next
print()
```

### LRU Cache

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, size):
        self.size = size
        self.data = OrderedDict()

    def get(self, key):
        if key not in self.data:
            return -1
        self.data.move_to_end(key)
        return self.data[key]

    def put(self, key, value):
        self.data[key] = value
        self.data.move_to_end(key)
        if len(self.data) > self.size:
            self.data.popitem(last=False)

c = LRUCache(2)
c.put(1, 1)
c.put(2, 2)
c.get(1)
c.put(3, 3)
print(c.get(2), c.get(1))  # -1 1
```

### Timer decorator

```python
import time
from functools import wraps

def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__}: {time.perf_counter() - start:.4f}s")
    return wrapper

@timer
def work():
    return sum(range(1000))

work()
```

### Retry decorator

```python
from functools import wraps

def retry(times):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except ConnectionError:
                    if attempt == times:
                        raise
        return wrapper
    return decorator

calls = []

@retry(3)
def flaky():
    calls.append(1)
    if len(calls) < 3:
        raise ConnectionError
    return "ok"

print(flaky())  # ok
```

---

## 18. COMMON WRONG ANSWERS TO AVOID

Some popular websites state these loosely or wrongly.

| Often said | Better answer |
| --- | --- |
| Arguments are passed by reference | Pass by object reference: mutation is visible, reassignment is not |
| `__init__` allocates memory | `__new__` creates the object, `__init__` initializes it |
| Python is only interpreted | CPython compiles to bytecode, then interprets it |
| `__name` is truly private | It is only name mangled |
| PIP means Python Installer Package | It is commonly expanded as "Pip Installs Packages" |
| The GIL makes multithreading useless | Threads still help I/O-bound work, and free-threaded builds exist |
| The GIL avoids deadlocks | It protects interpreter internals; your code can still deadlock |
| Use `+` to join many strings | Use `join()` |
| Dictionaries are unordered | Insertion order is guaranteed from 3.7 |
| Python has no switch | `match-case` exists from 3.10 |

---

## 19. QUESTIONS FOR EXPERIENCED DEVELOPERS

### How does the asyncio event loop work

It keeps a queue of ready tasks and runs one until it reaches an `await` that has to wait. It then runs another, and resumes the first when its I/O or timer is ready. So one slow blocking call stops every task.

### How do you limit concurrency and set timeouts in asyncio

Use a `Semaphore` to limit how many run together, and `asyncio.timeout()` (3.11+) to stop slow ones.

```python
import asyncio

async def job(i, limit):
    async with limit:
        await asyncio.sleep(0.01)
        return i

async def main():
    limit = asyncio.Semaphore(2)
    async with asyncio.timeout(1):
        print(await asyncio.gather(*(job(i, limit) for i in range(4))))  # [0, 1, 2, 3]

asyncio.run(main())
```

### How do you handle task cancellation

A cancelled task receives `CancelledError` at its `await`. Clean up in `finally`, and do not swallow the error.

### What is an async generator and async context manager

An async generator uses `yield` inside `async def` and is read with `async for`. An async context manager defines `__aenter__` and `__aexit__` and is used with `async with`.

### What are generics, TypeVar and Protocol used for

Generics keep type information, so a checker knows the output type matches the input type. `Protocol` checks by structure.

```python
from typing import TypeVar

T = TypeVar("T")

def first(items: list[T]) -> T:
    return items[0]

print(first([1, 2]))  # 1
```

### How do you find a performance problem in production

1. Check logs and metrics to find the slow part.
2. Decide whether it is CPU, I/O, memory or database.
3. Profile with `cProfile`, or a sampling profiler such as py-spy.
4. Fix the biggest cost first and measure again.

### How do you find a memory leak

Compare memory snapshots using `tracemalloc` and look for lines that keep growing.

```python
import tracemalloc

tracemalloc.start()
data = [str(i) for i in range(10000)]
top = tracemalloc.take_snapshot().statistics("lineno")[0]
print(top.size > 0)  # True
```

### What are common security mistakes in Python

- Using `eval()` or `exec()` on user input.
- Unpickling untrusted data, or using `yaml.load` instead of `yaml.safe_load`.
- Building SQL with string formatting.
- Using `shell=True` in `subprocess` with user input.
- Storing secrets in code, or plain text passwords. Use environment variables and a password hashing algorithm such as bcrypt or Argon2.

### What are database indexes and transactions

An **index** makes reads faster but costs storage and slower writes. A **transaction** is a group of operations that all succeed or all fail, following **ACID**: Atomicity, Consistency, Isolation, Durability.

### What is connection pooling

Reusing open database connections instead of creating one for every request.

### What is caching and where would you use it

Storing results of expensive work: in the process (`lru_cache`) or shared between servers (Redis). Decide how entries expire, because stale data is the main risk.

### What is idempotency

Repeating a request has the same effect as doing it once. `GET`, `PUT` and `DELETE` should be idempotent. For `POST` payments, use an idempotency key.

### How do authentication and authorization differ

Authentication checks **who you are**. Authorization checks **what you may do**. Common methods are sessions, JWT and OAuth 2.0. A JWT is signed, not encrypted by default.

### When would you use a task queue

For slow work that should not block a request, such as sending emails. Celery or RQ with Redis or RabbitMQ are common. Make tasks safe to retry.

### How do you scale a Python web application

Run several worker processes (Gunicorn or Uvicorn), add servers behind a load balancer, keep them stateless, add caching and queues, and then tune the database.

### Which design patterns are useful in Python

- **Strategy**: pass different functions for different behaviour.
- **Observer**: notify subscribers when something happens.
- **Adapter**: make one interface fit another.
- **Dependency injection**: pass dependencies in, which makes testing easy.

```python
def checkout(amount, discount):   # strategy passed in
    return discount(amount)

print(checkout(100, lambda a: a - 10))  # 90
```

### How do you keep code quality high in a team

Code reviews, type hints, linting and formatting, tests, and a CI pipeline that runs them on every change.

### What project questions should you prepare

Be ready to explain one project: its design, why you chose each tool, the hardest bug, how you tested it, and what you would change now.

---

## LAST MINUTE REVISION

Be ready to explain these without looking: mutable vs immutable, list vs tuple, `is` vs `==`, shallow vs deep copy, `*args` and `**kwargs`, mutable default argument, LEGB, closures, decorators, generators vs iterators, `__new__` vs `__init__`, class vs static method, MRO, GIL, threading vs multiprocessing vs asyncio, memory management, context managers and exception handling.
