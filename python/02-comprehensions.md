# Python comprehensions — list, dict, set and generator

A comprehension builds a collection in one readable line. It replaces the
common pattern of creating an empty list, looping, and appending.

## List comprehension

```python
squares = [n * n for n in range(1, 6)]
print(squares)  # [1, 4, 9, 16, 25]
```

Read it left to right: "give me `n * n`, for each `n` in the range".

## Filtering with `if`

Put the condition at the end to keep only some items:

```python
evens = [n for n in range(10) if n % 2 == 0]
print(evens)  # [0, 2, 4, 6, 8]
```

## Cleaning data in one pass

This is where comprehensions earn their keep in real code — transform every
item the same way:

```python
names = ["  aarav ", "Meera", "  KABIR"]
clean = [name.strip().title() for name in names]
print(clean)  # ['Aarav', 'Meera', 'Kabir']
```

## Choosing a value with `if / else`

When every item stays but the value depends on a condition, the `if / else`
goes at the front, before the `for`:

```python
labels = ["even" if n % 2 == 0 else "odd" for n in range(5)]
print(labels)  # ['even', 'odd', 'even', 'odd', 'even']
```

Mixing these two up is the most common comprehension mistake:
`if` at the end filters items out, `if / else` at the front picks a value.

## Dict comprehension

Same idea with `key: value` pairs:

```python
prices = {"pen": 20, "notebook": 80, "bag": 999}
with_tax = {item: round(price * 1.18, 2) for item, price in prices.items()}
print(with_tax)  # {'pen': 23.6, 'notebook': 94.4, 'bag': 1178.82}
```

## Set comprehension

Curly braces without a colon give a set, so duplicates disappear:

```python
words = ["python", "ai", "python", "ml", "ai"]
unique_lengths = {len(w) for w in words}
print(sorted(unique_lengths))  # [2, 6]
```

## Generator expression — when you do not need the list

Use round brackets when the result is only fed into something like `sum()`,
`max()` or `any()`. Values are produced one at a time instead of building a
whole list in memory:

```python
total = sum(n * n for n in range(1, 6))
print(total)  # 55
```

## Nested loops

Two `for` clauses flatten nested data; they run in the same order as
ordinary nested loops:

```python
matrix = [[1, 2], [3, 4]]
flat = [x for row in matrix for x in row]
print(flat)  # [1, 2, 3, 4]
```

## My rules of thumb

- One transformation or one filter: comprehension is clearer than a loop.
- Two or more conditions, or logic that needs a comment: use a normal loop.
- Only need the final total/max/any: generator expression, not a list.
- If I have to read it twice to understand it, it is too clever — rewrite it.
