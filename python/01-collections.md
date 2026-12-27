# Python Collections — When to Use Which

Quick decision guide I keep coming back to.

| Type | Ordered | Mutable | Duplicates | Best for |
|------|---------|---------|------------|----------|
| `list` | ✅ | ✅ | ✅ | A sequence that changes (cart items, scores) |
| `tuple` | ✅ | ❌ | ✅ | Fixed data (coordinates, RGB, DB rows) |
| `set` | ❌ | ✅ | ❌ | Unique values, fast membership checks |
| `dict` | ✅ (insertion) | ✅ | keys ❌ | Key → value lookups (user profiles, counts) |

## Examples

```python
# list — order matters, will change
cart = ["pen", "notebook"]
cart.append("eraser")

# tuple — fixed, hashable, can be a dict key
point = (28.61, 77.20)          # Delhi lat/lng
places = {point: "Delhi"}

# set — dedupe + O(1) lookup
seen_ids = {101, 102, 103}
if 102 in seen_ids:             # much faster than scanning a list
    print("already processed")

# dict — counting pattern
from collections import Counter
words = "ai ml ai python ml ai".split()
print(Counter(words))           # {'ai': 3, 'ml': 2, 'python': 1}
```

## Rules of thumb

1. Need to check "is X present?" often → `set`, not `list`.
2. Data should never change after creation → `tuple`.
3. Looking things up by a name/id → `dict`.
4. Everything else, in order → `list`.

## Gotcha I hit

```python
a = [1, 2, 3]
b = a            # same list, not a copy!
b.append(4)
print(a)         # [1, 2, 3, 4]  😅
c = a.copy()     # real copy
```

Assignment copies the reference, not the data. Use `.copy()` (or `list(a)`) when you need an independent list.
