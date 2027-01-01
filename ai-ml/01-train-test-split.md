# AI/ML: train-test split — why the test set stays untouched

If you judge a model on the same data it trained on, the score is
meaningless — the model may just be memorising. So before training,
hold back part of the data and only use it at the very end to estimate
how the model does on data it has never seen.

## The basic split

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

- `test_size=0.2` keeps 20% of the rows for testing, 80% for training.
- `random_state=42` fixes the shuffle, so every run splits the same
  way and results stay comparable. Any integer works — 42 is just a
  convention.
- Always split `X` and `y` together in one call, so a row and its
  label never end up in different sets.

## Keep class proportions with `stratify`

With imbalanced labels (say 80% class 0, 20% class 1), a plain random
split can put almost all of the rare class on one side. `stratify=y`
splits each class in the same 80/20 ratio:

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
# 100 rows (80 of class 0, 20 of class 1) ->
# train: 64 + 16 = 80 rows, test: 16 + 4 = 20 rows
```

Use it for classification whenever classes are uneven. It does not
apply to regression targets.

## Data leakage: the quiet score-inflater

Leakage is when information from the test set sneaks into training.
The classic example is scaling or filling missing values using the
whole dataset *before* splitting — the training data then carries
statistics (mean, median) computed partly from test rows.

The safe order is:

1. Split first.
2. Fit preprocessing (scaler, imputer) on the training set only.
3. Apply that fitted preprocessing to the test set.

A scikit-learn `Pipeline` does this ordering for you, which is why it
is worth learning early.

## When not to shuffle

For time-series data (prices, sensor readings over time), a random
split lets the model train on the future and test on the past — the
opposite of real use. Split by time instead: train on earlier rows,
test on later rows, and pass `shuffle=False` if you use
`train_test_split` at all.

## Rules of thumb

- Split before any preprocessing that learns from data.
- Set `random_state` so experiments are reproducible.
- `stratify=y` for imbalanced classification.
- Never tune decisions on the test set repeatedly — that turns it
  into training data. Use a validation split or cross-validation
  for tuning, and touch the test set once at the end.
