# Python generators — produce values one at a time with `yield`

A normal function builds its whole result and returns it at once. A
generator function instead uses `yield` to hand back one value, pause,
and resume from exactly that line when the next value is asked for.
Nothing is computed until it is needed, so a generator can walk through
a huge (even endless) sequence while holding only one item in memory.

## The basic shape

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

print(list(countdown(3)))   # [3, 2, 1]
```

Calling `countdown(3)` does not run the body at all — it returns a
generator object. The body runs step by step as values are pulled from
it, by `list()`, a `for` loop, or `next()`.

## Why this is useful: chunking large input

When processing a big file or dataset, I often want fixed-size batches
without loading everything into a list first:

```python
def read_chunks(lines, size):
    chunk = []
    for line in lines:
        chunk.append(line)
        if len(chunk) == size:
            yield chunk
            chunk = []
    if chunk:
        yield chunk

print(list(read_chunks(range(7), 3)))
# [[0, 1, 2], [3, 4, 5], [6]]
```

The final `if chunk` matters: without it, the last partial batch (here
`[6]`) would be silently dropped.

## Generator expressions and exhaustion

A generator expression looks like a list comprehension with round
brackets, and it is lazy in the same way:

```python
squares = (x * x for x in range(5))
print(next(squares), next(squares))  # 0 1
print(list(squares))                 # [4, 9, 16]
print(list(squares))                 # []  <- already exhausted
```

That last line is the trap: a generator is single-use. Once it has been
fully consumed, iterating it again gives nothing — no error, just an
empty result. If I need the values twice, I either rebuild the
generator or convert it to a list on purpose.

## Rules of thumb

- Use `yield` when the sequence is large, streamed, or endless, and
  each item can be processed independently.
- Return a list instead when the caller needs `len()`, indexing, or
  multiple passes over the same data.
- A function containing `yield` anywhere is a generator function, even
  if it also has a plain `return` — that `return` just ends iteration.
- `yield from` delegates to another iterable:
  `yield from range(3)` yields 0, 1, 2 without a loop.
