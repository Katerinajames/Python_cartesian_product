---

# tshirts.py

A Python program that builds every color and size combination for t-shirts, the Cartesian product of two lists.

### How It Works

The list comprehension `[(color, size) for color in colors for size in sizes]` pairs each color with each size, giving 2 × 3 = 6 tuples. Then a `for` loop unpacks each tuple and prints it.

### Features

- List comprehension with two `for` clauses
- Cartesian product of two lists
- Tuple unpacking in a `for` loop

### How to Run

```bash
python tshirts.py
```

### Example

```
black S
black M
black L
white S
white M
white L
```
