# Lists and Matrices

> <img src="../static/sorbet_default.png" width="42" alt="Sorbet"> "the hold is just boxes inside boxes bro. it's lists all the way down." - Sorbet

Back to [The Comeback](../README.md)

## A list

An ordered pile of things, in square brackets, separated by commas.

```python
crates = [4, 9, 6]
crew = ["nebula", "sorbet", "deli", "polveon"]
```

They can hold anything, even a mix of types, though usually you keep them consistent.

## Getting things out

Positions start at **zero**. The first item is `[0]`, the second is `[1]`.

```python
crates[0]     # 4
crates[-1]    # 6, negative counts from the end
len(crates)   # 3, how many items there are
```

That means the last valid position is always `len(list) - 1`. Ask for one past it and Python throws an `IndexError` at you <img src="../static/phae_dizzy.png" width="22" alt="dizzy">, which is just it saying "there is nothing there".

## Changing them

Lists can be modified after you make them. This matters more than it sounds like right now.

```python
crates.append(11)     # add to the end
crates[0] = 5         # replace a position
crates.remove(9)      # delete by value
```

## A matrix is a list of lists

A grid is just a list where every item is another list, one per row.

```python
hold = [
    [4, 9, 6],
    [8, 12, 7],
    [10, 5, 11],
]
```

To reach one cell you index twice, row first, then column:

```python
hold[0]       # [4, 9, 6], the whole first row
hold[0][1]    # 9, first row, second column
hold[2][0]    # 10
```

Reading `hold[1][2]` as "row one, column two" makes this click fast. Both still count from zero.

## Try this

1. Build a list of five numbers and print the first, the last, and how many there are.
2. Build a 2x2 grid and print all four cells one by one.
3. Print an index that does not exist and read the error.

## Stuck? <img src="../static/phae_plead.png" width="28" alt="">

Ask puntero :3
