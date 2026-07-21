# Loops

> <img src="../static/sorbet_happy.png" width="42" alt="Sorbet"> "why would you write it nineteen times when the computer likes doing it more than you do" - Sorbet

Back to [The Comeback](../README.md)

## The idea

You have a pile of things. You want to do the same thing to every one of them. Instead of writing the same line over and over, you write it once and tell Python "do this for each".

Counting crates by hand looks like this:

```python
print(crates[0])
print(crates[1])
print(crates[2])
```

Which is fine until there are nineteen of them, or until you do not know how many there are. A loop does not care how many there are.

## Anatomy of a for loop

```python
for crate in crates:
    print(crate)
```

Read it right to left. `crates` is the pile. `crate` is a name **you invent** for "whichever one we are holding right now". The indented lines run once for each item, with that name pointing at a different item each time.

The name is yours to pick. All of these do the same thing:

```python
for x in crates: ...
for box in crates: ...
for whatever_bro in crates: ...
```

Pick something readable. Singular name for the item, plural for the list, is the habit most people land on.

Two things Python is strict about:

- The colon at the end of the `for` line.
- The indentation of the block under it. Four spaces. Every line that should repeat has to be indented, and every line that should not, must not be.

```python
for crate in crates:
    print(crate)        # runs once per crate
print("done")           # runs once, at the end
```

If the list is empty, the block simply never runs. No error, nothing happens.

## range, for when you want numbers

Sometimes you do not have a list, you just want to do something N times.

```python
for i in range(5):
    print(i)
```

Prints 0, 1, 2, 3, 4. Five numbers, starting at zero, **stopping before** the number you gave it. That is the single most confusing thing about `range` <img src="../static/phae_dizzy.png" width="22" alt="dizzy"> and it only confuses you once.

Three ways to call it:

```python
range(5)          # 0 1 2 3 4
range(1, 6)       # 1 2 3 4 5      start at 1, stop before 6
range(0, 10, 2)   # 0 2 4 6 8      count by twos
```

So if you want files named `track1` through `track19`, you want `range(1, 20)`. The 20 never shows up, it is just where the counting stops.

## The four patterns you will actually use

Almost everything you do with a loop is one of these four. Learn the shapes and you are done.

### 1. Add everything up (the accumulator)

Start at zero **outside** the loop, add inside, use it after.

```python
total = 0
for crate in crates:
    total += crate
print(total)
```

`total += crate` is short for `total = total + crate`. If you put `total = 0` inside the loop by accident, it resets on every pass and your answer is always the last item. Classic <img src="../static/phae_surprised.png" width="22" alt="surprised">.

### 2. Count only the ones that match

Same shape, but you only add 1, and only when a condition is true.

```python
heavy = 0
for crate in crates:
    if crate > 8:
        heavy += 1
print(heavy)
```

### 3. Find the biggest one

Hold onto the best you have seen so far, replace it when you see better.

```python
biggest = crates[0]
for crate in crates:
    if crate > biggest:
        biggest = crate
```

### 4. Build a new list out of an old one

Start with an empty list, append as you go.

```python
doubled = []
for crate in crates:
    doubled.append(crate * 2)
```

## Loops inside loops

A grid needs two loops. The outer one walks the rows, the inner one walks the cells of the row it is currently holding.

```python
hold = [
    [4, 9, 6],
    [8, 12, 7],
]

for row in hold:
    for cell in row:
        print(cell)
```

That prints 4, 9, 6, 8, 12, 7. The inner loop finishes **completely** before the outer one takes the next row. Say it out loud while you read the code: "take row one, now go through all of it, ok, take row two, now go through all of it".

If you want a total per row, the accumulator goes at the top of the outer loop, so it resets once per row:

```python
for row in hold:
    row_total = 0            # fresh for each row
    for cell in row:
        row_total += cell
    print(row_total)         # 19, then 27
```

And if you want the grand total instead, that accumulator goes outside both loops. Where you put the `= 0` line is the whole difference. That is not a detail, that is the lesson <img src="../static/sorbet_happy.png" width="22" alt="Sorbet approves">.

## enumerate, when you need the position too

Sometimes you want to know **where** you are, not just what you are holding.

```python
for position, crate in enumerate(crates):
    print(f"crate number {position} holds {crate}")
```

`enumerate` hands you two things per pass, so you catch them in two names. It starts counting at 0, and `enumerate(crates, 1)` starts at 1 if that reads better.

## while, the other loop

`for` repeats once per item. `while` repeats as long as something stays true.

```python
fuel = 100
while fuel > 0:
    fuel -= 25
```

You will barely need it in this trip. The danger is that if the condition never becomes false, it runs forever and you have to hit `Ctrl+C`. When you know how many times you are looping, `for` is the safer tool.

## break and continue

- `break` leaves the loop immediately.
- `continue` skips the rest of this pass and jumps to the next item.

```python
for crate in crates:
    if crate == 0:
        continue         # ignore empty crates
    if crate > 100:
        break            # something is very wrong, stop
    print(crate)
```

## Questions everybody asks

**Do I have to call it `i`?**
No. `i` is just a very old habit for "index". Use a real name when you have one.

**Why is my total wrong?**
Nine times out of ten the `total = 0` is inside the loop instead of above it.

**Why does my code only run once?**
Your indentation. Only the indented lines repeat, so a line that lost its indent is now running after the loop instead of inside it.

**`IndentationError: expected an indented block`?**
You wrote the `for` line and its colon, then did not indent the next line.

**Can I loop over text?**
Yes, and you get one character at a time. `for letter in "nebula"` works exactly how it looks.

**Can I change the list while looping over it?**
You can, and it will misbehave in ways that take an hour to debug. Build a new list instead.

**How do I loop over two lists at once?**
`zip(a, b)` pairs them up. Not needed here, but it exists and it is lovely.

## Try this

1. Sum a list with an accumulator, then check yourself against the built in `sum()`.
2. Print the numbers 1 to 10 with `range`, then only the even ones.
3. Take a grid and print a total per row, then move one line and make it print the grand total instead.
4. Loop over your own name and print each letter.

## Stuck? <img src="../static/phae_plead.png" width="28" alt="">

Ask puntero :3
