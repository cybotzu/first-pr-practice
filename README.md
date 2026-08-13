# first-pr-practice

A tiny Python utility library, used to practice the GitHub pull request workflow.

## What's here

`greetings.py` has two small functions:

- `greet(name)` - returns a friendly greeting
- `add(a, b)` - adds two numbers

## Usage

```python
from greetings import greet, add

print(greet("World"))  # Hello, World!
print(add(2, 3))       # 5
```

## Development

This project has no external dependencies. To receive test results, run:

```bash
python -m unittest discover
```
