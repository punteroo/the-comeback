# Dictionaries

> <img src="../static/polveon_sigh.png" width="42" alt="Polveon"> "A list tells you the order of things. A dictionary tells you the name of things. I require the latter." - Polveon

Back to [The Comeback](../README.md)

## The idea

A list is a row of numbered lockers. To get something out you have to know it is locker number 3.

A dictionary is a wall of **labeled** drawers. You do not care what order they are in, you just read the label and open that one.

```python
expenses = {
    "fuel": 420,
    "engine parts": 260,
    "food supplies": 175,
}
```

Curly braces. Each entry is `label: value`, separated by commas. The label is called the **key**, the thing behind it is the **value**.

Compare the two ways of storing the exact same information:

```python
# as a list, you have to remember what position 0 meant
expenses = [420, 260, 175]
expenses[0]

# as a dictionary, the code says what it means
expenses = {"fuel": 420, "engine parts": 260, "food supplies": 175}
expenses["fuel"]
```

The second one is still readable in three weeks. That is the entire reason dictionaries exist.

## When to use which

- Order matters, items are all the same kind of thing, you will loop over all of them: **list**.
- Each item has a name, you will look things up by that name: **dictionary**.

A shopping list is a list. A price tag catalogue is a dictionary.

## Reading and writing

```python
expenses["fuel"]              # 420, look one up
expenses["rope"] = 76         # key does not exist yet, so this ADDS it
expenses["fuel"] = 400        # key exists, so this OVERWRITES it
len(expenses)                 # 4, how many pairs there are
```

Same square brackets as a list, except you put a label inside instead of a number.

Note that adding and overwriting are the same line of code. Python does not ask you which one you meant, it just checks whether the key is already there.

## Starting empty and filling it up

Very common shape, especially with a loop:

```python
tally = {}
tally["fuel"] = 420
tally["rope"] = 76
```

`{}` is an empty dictionary, ready to be filled.

## Asking without crashing

```python
expenses["rope"]              # KeyError if "rope" is not there
```

A `KeyError` means "you asked for a drawer that does not exist". Two ways to avoid it:

```python
"rope" in expenses            # True or False, safe to check
expenses.get("rope", 0)       # gives you 0 instead of exploding
```

`.get()` is the polite version of the square brackets. Use it whenever a missing key is a normal thing rather than a bug.

## Removing

```python
del expenses["rope"]          # delete it
cost = expenses.pop("rope")   # delete it AND hand you the value
```

## Looping over one

This is where dictionaries really pay off. There are three loops and you will use all of them.

```python
for name in expenses:
    print(name)                    # fuel, engine parts, food supplies
```

Looping over a dictionary directly gives you the **keys**, not the values. Surprises people every time <img src="../static/phae_surprised.png" width="22" alt="surprised">.

```python
for cost in expenses.values():
    print(cost)                    # 420, 260, 175
```

```python
for name, cost in expenses.items():
    print(f"{name}: {cost}")       # fuel: 420
```

`.items()` is the one you want most of the time, because it hands you both halves at once and you catch them in two names.

## Totalling things up

Since `.values()` is just a pile of numbers, both of these work:

```python
total = sum(expenses.values())

total = 0
for cost in expenses.values():
    total += cost
```

The first is shorter. The second is the accumulator you already know from loops. Neither is more correct.

## Counting with a dictionary

Worth seeing once, because it shows up everywhere later:

```python
counts = {}
for word in ["asado", "asado", "fernet"]:
    counts[word] = counts.get(word, 0) + 1
# {'asado': 2, 'fernet': 1}
```

Read the middle line as "whatever this word was on before, or zero if it is new, plus one".

## Questions everybody asks

**Can two keys be the same?**
No. Write the same key twice and the second one quietly wins.

**Can values repeat?**
Yes, freely. Only keys have to be unique.

**Can a key be a number?**
Yes. Strings and numbers both work. Lists cannot be keys, because keys have to be things that never change.

**Can a value be another dictionary?**
Yes, and a list too. `crew["deli"]["role"]` is a dictionary inside a dictionary. Handy, and easy to overdo.

**Are they in order?**
Modern Python keeps them in the order you inserted them. Do not lean on it too hard, but it will not shuffle on you.

**How do I sort one?**
`sorted(expenses.items())` sorts by key. Sorting by value needs a bit more, look it up when you actually need it.

**`KeyError` again?** <img src="../static/polveon_cry.png" width="22" alt="Polveon, distressed">
Check your spelling, then check for a stray space in the key, then use `.get()`.

## Try this

1. Build a dictionary of four crew members and their job, then print every pair with `.items()`.
2. Add one, overwrite one, delete one, and print `len()` after each.
3. Ask for a key that does not exist, read the error, then do it again with `.get()`.
4. Total up a dictionary of numbers both ways, with `sum()` and with a loop.

## Stuck? <img src="../static/phae_plead.png" width="28" alt="">

Ask puntero :3
