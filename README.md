# Python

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


    
    
    
