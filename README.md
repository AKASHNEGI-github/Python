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

### What are Lambda Functions in Python
Lambda functions are small anonymous functions, meaning they do not have a defined name. These are small, short-lived functions used to pass simple logic to another function.
- Contain only one expression.
- Result of that expression is returned automatically (no return keyword needed).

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


    
    
    
