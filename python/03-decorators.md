# Python decorators — wrapping a function without changing it

A decorator is just a function that takes a function and returns a new
function. The `@name` line above a function is shorthand for
`func = name(func)`. I use them when the same extra behaviour — timing,
logging, retrying, checking login — would otherwise be copy-pasted into
many functions.

## The basic shape

```python
import functools
import time

def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.perf_counter() - start:.4f}s")
        return result
    return wrapper

@timer
def total(n):
    return sum(range(n))

print(total(100000))
# total took 0.0018s
# 4999950000
```

Three parts to remember:

1. `wrapper(*args, **kwargs)` so the decorator works on any function,
   whatever arguments it takes.
2. `return result` — forgetting this silently turns the wrapped
   function's return value into `None`.
3. `@functools.wraps(func)` copies the original name and docstring onto
   the wrapper, so `total.__name__` stays `"total"` instead of becoming
   `"wrapper"`. This matters for debugging and for tools that read
   function metadata.

## Decorators that take arguments

When the decorator itself needs a setting, add one more layer: the outer
function takes the setting and returns the actual decorator.

```python
def repeat(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def greet(name):
    print(f"Hello, {name}")
    return name.upper()

print(greet("Mohd"))
# Hello, Mohd   (printed 3 times)
# MOHD
```

Note the brackets: `@repeat(3)` calls `repeat` first, while plain
`@timer` passes the function directly. Mixing these up is the most
common beginner mistake.

## Rules of thumb

- Decorate for cross-cutting behaviour (timing, caching, auth checks),
  not for core logic — hidden behaviour makes code hard to follow.
- Always use `functools.wraps`.
- Stacking works bottom-up: with `@a` above `@b`, `b` wraps the function
  first, then `a` wraps that result.
- For caching specifically, check `functools.lru_cache` before writing
  your own decorator.
