# Python

### What are comments in Python
In Python, comments are lines ignored by the interpreter, used to explain code, improve readability, or temporarily disable execution.

- Single-line comments
```py
# This is a single-line comment
```

- Multi-line comments
```py
"""
This is a multi-line comment
using triple quotes
"""
```

### What are Functions in Python
Python functions are reusable blocks of code used to perform a specific task. They help organize programs into smaller sections and execute the same logic whenever needed by calling the function.
```py
def fun():
    print("Hello World!")
    
fun() # Hello World!
```

### What are Pass Statement in Python
The pass statement in Python is a placeholder that does nothing when executed.

- It is used to keep code blocks valid where a statement is required but no logic is needed yet.
- Examples situations where pass is used are empty functions, classes, loops or conditional blocks.

Use Cases
- In Functions: The pass keyword in a function is used when we define a function but don't want to implement its logic immediately. It allows the function to be syntactically valid, even though it doesn't perform any actions yet.
```py
def fun():
    pass

fun()
```

- In Conditional Statements: In conditional statements, when no action is needed but a block is still required, pass statement acts as a placeholder to keep the code syntactically valid.
```py
x = 10

if x > 5:
    pass  
else:
    print("x is 5 or less")
```

- In Loops: In loops, pass acts as a placeholder when a code block is required syntactically, but you don't want to write any logic for it yet.
```py
for i in range(5):
    if i == 3:
        pass  
    else:
        print(i)
```

- In Classes: The pass statement allows defining empty classes or methods that act as placeholders until actual functionality is added later.
```py
class EmptyClass:
    pass  

class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def greet(self):
        pass 

p = Person("Emily", 30)
```

### What are `*args` and `**kwargs` in Python
`*args` and `**kwargs` are used to allow functions to accept an arbitrary number of arguments. These features provide great flexibility when designing functions that need to handle a varying number of inputs.

`*args` or `**kwargs` are used when the number of arguments to be passed to a function is not known in advance.

- Non-Keyword Arguments (`*args`)

`*args` syntax allows a function to accept any number of positional arguments. All passed values are collected into a tuple, which can then be accessed or iterated inside the function. This is useful when the number of arguments is not known beforehand.
```py
def myFun(*args):
    for arg in args:
        print(f"Welcome, {arg}")

myFun('Java', 'Python', 'Rust')

# Welcome, Java
# Welcome, Python
# Welcome, Rust
```

- Keyword Arguments (`**kwargs`)

`**kwargs` syntax allows a function to accept any number of keyword arguments. All arguments are collected into a dictionary, where the argument names become keys and their corresponding values become dictionary values.
```py
def introduce(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}:{value}")

introduce(Name="Alice", Age=25, City="New York")

# Name:Alice
# Age:25
# City:New York
```

- Using both `*args` and `**kwargs`

We can also combine `*args` and `**kwargs` in the same function. This way, the function can accept both positional and keyword arguments at once.
```py
def student_info(*args, **kwargs):
    print("Subjects:", args)        # Positional arguments
    print("Details:", kwargs)       # Keyword arguments

# Passing subjects as *args and details as **kwargs
student_info("Math", "Science", "English", Name="Alice", Age=20, City="New York")

# Subjects: ('Math', 'Science', 'English')
# Details: {'Name': 'Alice', 'Age': 20, 'City': 'New York'}
```

### What are First Class functions in Python
In Python, functions are treated as first-class objects. This means they can be used just like numbers, strings, or any other variable. You can:
- Assign functions to variables.
- Pass them as arguments to other functions.
- Return them from functions.
- Store them in data structures such as lists or dictionaries.

Characteristics of First-Class Functions
- Assigning Functions to Variables
```py
def msg(name):
    return f"Hello, {name}!"

# Assigning the function to a variable
f = msg

# Calling the function using the variable
print(f("Emma")) # Hello, Emma!
```

- Passing Functions as Arguments
```py
def msg(name):
    return f"Hello, {name}!"

def fun1(fun2, name):
    return fun2(name)

# Passing the msg function as an argument
print(fun1(msg, "Alex")) # Hello, Alex!
```

- Returning Functions from Other Functions
```py
def fun1(msg):
    def fun2():
        return f"Message: {msg}"
    return fun2

# Getting the inner function
func = fun1("Hello, World!")
print(func()) # Message: Hello, World!
```

- Storing Functions in Data Structures
```py
def add(x, y):
    return x + y

def subtract(x, y):
    return x - y

# Storing functions in a dictionary
d = {
    "add": add,
    "subtract": subtract
}

# Calling functions from the dictionary
print(d["add"](5, 3)) # 8
print(d["subtract"](5, 3)) # 2
```

### What are Lambda Functions in Python
Lambda functions are small anonymous functions, meaning they do not have a defined name. These are small, short-lived functions used to pass simple logic to another function.
- Contain only one expression.
- Result of that expression is returned automatically (no return keyword needed).
- Example: A lambda function is defined to convert a string to its upper case using upper().
```py
a = 'akash'
upper = lambda x: x.upper()  
print(upper(a)) # AKASH
```

Syntax
```py
a = lambda x:x**2
```
- Function name (a) stores the lambda function so it can be reused later.
- Lambda keyword (lambda) defines an anonymous (inline) function.
- Argument (x) is the input passed to the lambda function.
- Expression (x**2) squares the argument and returns the result.

Use Cases
- Condition Checking: Can use conditional expressions (if-else) to return different results based on a condition.
```py
check = lambda x: "Positive" if x > 0 else "Negative" if x < 0 else "Zero"
print(check(5)) # Positive
```
The lambda function takes x as input and uses chained conditional expressions (ternary operators) to return "Positive", "Negative", or "Zero".

- List Comprehension: Can be combined with list comprehensions to apply the same operation to multiple values in a compact way.
```py
func = [lambda arg=x: arg * 10 for x in range(1, 5)]
for i in func:
    print(i())
```
lambda function multiplies each element by 10. List comprehension iterates through range(1, 5) and applies the lambda to each value.

- Returning Multiple Results: Although a lambda can contain only one expression, it can still return multiple results by combining them into a tuple.
```py
calc = lambda x, y: (x + y, x * y)
res = calc(3, 4)
print(res) # (7, 12)
```
lambda function performs both addition and multiplication and returns a tuple with both results.

- filter(): This function uses a lambda expression to select elements from a list that satisfy a given condition, such as keeping only even numbers.
```py
c = [1, 2, 3, 4, 5, 6]
even = filter(lambda x: x % 2 == 0, c)
print(list(even)) # [2, 4, 6]
```
lambda function checks if a number is even (x % 2 == 0) and filter() applies this condition to each element in the list c.

- map(): This function applies a lambda expression to each element and returns a map object. It can be converted to a list using list().
```py
a = [1, 2, 3, 4]
double = map(lambda x: x * 2, a)
print(list(double)) # [2, 4, 6, 8]
```
Lambda function doubles each number and map() iterates through a and applies the transformation.

- reduce(): This function repeatedly applies a lambda expression to elements of a list to combine them into a single result.
```py
from functools import reduce

a = [1, 2, 3, 4]
mul = reduce(lambda x, y: x * y, a)
print(mul) # 24
```
Lambda multiplies two numbers at a time and reduce() applies this operation across the list.

### What is Closure in Python

### What is Decorator in Python

A decorator is essentially a function that takes another function as an argument and returns a new function with enhanced functionality.

They are often used in scenarios such as logging, authentication and memoization, allowing us to add additional functionality to existing functions or methods in a clean, reusable way.

```python
def decorator(func):
    def wrapper():
        print("Before calling the function.")
        func()
        print("After calling the function.")
    return wrapper

@decorator
def greet():
    print("Hello, World!")

greet()

# Before calling the function.
# Hello, World!
# After calling the function.
```

- Write a decorator that measures the time a function take.
```python
import time

# Decorator Method
def timer(fun):
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = fun(*args, **kwargs)
        end_time = time.time()
        print(f"Time taken by {fun.__name__} is {end_time - start_time} seconds.")
        return result
    return wrapper
    
@timer # Decorator
def example_fun(n):
    time.sleep(n)
    
example_fun(5) 
# Time taken by example_fun is 5.000471830368042 seconds.
```

- Write a decorator that prints the function name & the value of the arguments every time the function in called.
```python
def decorator_function(fun):
    def wrapper_function(*args, **kwargs):
        args_value = ', '.join(str(arg) for arg in args)
        kwargs_value = ', '.join(f"{key}:{value}" for key, value in kwargs.items())
        print(f"Calling Function: {fun.__name__} with Args: {args_value} & KWargs: {kwargs_value}")
        result = fun(*args, **kwargs)
        return result
    return wrapper_function
    
@decorator_function
def greet(name, greeting="Welcome"):
    print(f"{greeting}, {name}")
    
greet("Akash", greeting="Hello")
# Calling Function: greet with Args: Akash & KWargs: greeting:Hello
# Hello, Akash
```

- Write a decorator that caches the return values of function, so that when the function is called with the same arguments, the cached value is returned instead of re-executing the function.
```python
def cache(fun):
    cache_items = {}
    print(f"Cache: {cache_items}")
    
    def wrapper(*args):
        if(args in cache_items):
            result = cache_items[args]
            print(f"Result from cache: {result}")
            return result
        result = fun(*args)
        cache_items[args] = result
        print(f"Result by Calculating: {result}")
        return result
    
    return wrapper
    
@cache
def addition(num1, num2):
    sum = num1 + num2
    return sum
    
addition(5, 9)
# Cache: {}
# Result by Calculating: 14

addition(5, 9)
# Result from cache: 14
```



### What is `__init__` in Python
`__init__()` method is a constructor which is automatically called when a new object of a class is created. Its main purpose is to initialize the object’s attributes and set up its initial state. When an object is created, memory is allocated for it and `__init__` helps organize that memory by assigning values to attributes.

- `__init__()` with Parameters
```py
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

a = Person("Akash", 25)

print(a.name, a.age) # Akash 25
```
- self: refers to the current object (always the first parameter).
- name and age: parameters passed when creating the object.
- self.name and self.age: object attributes that store these values.
    
- Default Parameters in `__init__()`
```py
class Dog:
    def __init__(self, name, breed="Mixed", age=1):
        self.name = name
        self.breed = breed
        self.age = age

a = Dog("Buddy")
b = Dog("Max", "Golden Retriever", 5)

print(a.name, a.breed, a.age) # Buddy Mixed 1
print(b.name, b.breed, b.age) # Max Golden Retriever 5
```
- breed="Mixed" and age=1 are default values.
- When creating Dog("Buddy"), Python uses the defaults, breed = "Mixed", age = 1.
- When creating Dog ("Max", "Golden Retriever", 5), the defaults are overwritten by the provided values.


- `__init__()` Method with Inheritance
```py
class A:
    def __init__(self):
        print("A init called")

class B(A):
    def __init__(self):
        super().__init__()   # Call parent __init__
        print("B init called")

obj = B()

# A init called
# B init called
```
- When obj = B() is created, Python first calls B.`__init__()`. Inside B.`__init__`, the line super().`__init__()` calls the parent’s (A) constructor.
- As a result, "A init called" is printed first.
- After the parent class initialization completes, remaining code in B.`__init__()` executes and "B init called" is printed.
