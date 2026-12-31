# Python error handling — `try` / `except` without hiding bugs

Errors are normal: bad user input, a missing key, a zero divisor.
The goal is to handle the ones you expect and let the rest surface,
instead of crashing — or worse, silently doing the wrong thing.

## Catch the specific error, return a sensible fallback

```python
def parse_age(text):
    try:
        age = int(text)
    except ValueError:
        return None
    return age if age >= 0 else None

print(parse_age("21"))   # 21
print(parse_age("abc"))  # None
print(parse_age("-5"))   # None
```

`except ValueError` only catches a failed conversion. A bare `except:`
would also swallow typos and `KeyboardInterrupt`, which makes real
bugs almost impossible to find.

## `else` and `finally`

- `else` runs only when nothing raised — keep the success path there
  so the `try` block stays small.
- `finally` always runs — use it for cleanup (closing a file or a
  connection), or just use a `with` block for files.

## Raise early with a clear message

```python
def divide(a, b):
    if b == 0:
        raise ValueError("b must not be zero")
    return a / b

try:
    print(divide(10, 0))
except ValueError as e:
    print("caught:", e)   # caught: b must not be zero
```

Checking the precondition up front gives the caller a message that
says what to fix, instead of a bare `ZeroDivisionError` deep inside.

## Missing keys: catch `KeyError` or use `.get()`

```python
data = {"name": "Sahil"}
try:
    print(data["age"])
except KeyError:
    print("age missing, using default")
```

If a default is fine, `data.get("age", 0)` is simpler. Use `try` when
the missing key means something is actually wrong.

## Add context when re-raising

```python
def load_config(raw):
    try:
        return int(raw)
    except ValueError as e:
        raise RuntimeError("config value is not a number") from e
```

`from e` keeps the original error as `__cause__`, so the traceback
shows both what failed and why it matters.

## Rules of thumb

- Catch the narrowest exception you actually expect.
- Never use bare `except:` — it hides bugs.
- Don't catch an error you can't handle; let it propagate.
- Raise with a message that tells the caller how to fix it.
