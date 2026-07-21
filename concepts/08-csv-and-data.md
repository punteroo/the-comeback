# CSV and Structured Data

> <img src="../static/nebula_plead.png" width="42" alt="Nebula"> "if the inventory isn't in a file it isn't real, no cap" - Nebula

Back to [The Comeback](../README.md)

## What a CSV actually is

Comma Separated Values. A plain text file where each line is a row and commas split the columns. That is the entire format. There is no magic in it, you can open one in Notepad and read it with your eyes:

```
part,broken
bilge pump,12
ballast valve,9
radar fuse,25
```

First line is the **header**, naming the columns. Every line after that is a record.

Excel and Google Sheets both open these, which is why the format refuses to die. It is the least fancy way for two programs to agree on a table.

## Why not just write it yourself

You could absolutely do this with the `open()` you already know:

```python
f.write("bilge pump,12\n")
```

And it works, right up until a value contains a comma, or a quote, or a line break. Then your file has an extra column and nothing lines up. The `csv` module already knows all those rules. Use it and stop thinking about it.

## Writing one

```python
import csv
import os

os.makedirs("data", exist_ok=True)

with open("data/parts.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["part", "broken"])        # the header
    writer.writerow(["bilge pump", 12])        # one row
    writer.writerow(["ballast valve", 9])
```

Line by line:

- `os.makedirs` because `open()` will not invent a missing folder for you.
- `"w"` wipes the file and starts fresh, same as any other file.
- `csv.writer(f)` wraps the file in something that knows about commas.
- `writerow` takes a **list**, one item per column. You do not type the commas and you do not type the line break, it handles both.

Got a list of lists? Do the lot in one go:

```python
rows = [
    ["bilge pump", 12],
    ["ballast valve", 9],
]
writer.writerows(rows)        # note the s
```

### That `newline=""` thing

It is not decoration. Without it, on Windows you get a blank line between every single row. Nobody remembers why, everybody just types it. Now you are one of us.

## Reading one back

```python
import csv

with open("data/parts.csv", newline="") as f:
    reader = csv.reader(f)
    header = next(reader)          # pull the header line off
    for row in reader:
        print(row)                 # ['bilge pump', '12']
```

`csv.reader` hands you one row at a time, each one a **list of strings**. `next(reader)` grabs just the first line so the header does not end up mixed into your data. If you skip that line, "part" and "broken" show up as if they were a real record and your totals go weird.

## The single biggest gotcha <img src="../static/phae_surprised.png" width="28" alt="">

**Everything you read out of a file is a string.** Always. Look:

```python
row = ['bilge pump', '12']
row[1]                # '12', with quotes, it is text
row[1] + 5            # TypeError
row[1] + "5"          # '125', which is worse, because it does not crash
```

That last one is the dangerous case. It runs, it looks fine, and your report is nonsense <img src="../static/nebula_sigh.png" width="22" alt="Nebula, unamused">.

Convert the moment you read:

```python
broken = int(row[1])
```

`int()` for whole numbers, `float()` for decimals. If the text is not a number, `int()` raises a `ValueError`, which is exactly what you want to hear.

## DictReader, the nicer way

Instead of remembering that column 1 is the broken count, let the header do it for you:

```python
with open("data/parts.csv", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["part"], int(row["broken"]))
```

`DictReader` reads the header by itself, so no `next()` needed, and every row arrives as a dictionary. `row["broken"]` instead of `row[1]`. Still strings, still needs converting.

Use whichever you find easier to read. `DictReader` ages better on files with many columns.

## Putting it together

The shape of almost every small data job you will ever write:

```python
total = 0
with open("data/parts.csv", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        broken = int(row["broken"])
        if broken >= 9:
            total += broken
print(total)
```

Read a row, convert what needs converting, check a condition, accumulate. That is it. That is data processing.

## Adding rows to an existing file

Same as any file, swap the mode. `"a"` appends instead of wiping:

```python
with open("data/parts.csv", "a", newline="") as f:
    csv.writer(f).writerow(["deck lamp", 3])
```

Just do not write the header again when appending.

## Questions everybody asks

**`FileNotFoundError`?**
The path is relative to the folder you ran the script from, not the folder the script is in. Check where your terminal is sitting.

**My file has blank lines between rows.**
Missing `newline=""` on the `open()`.

**My numbers are behaving like text.**
Because they are. `int()` them right after reading.

**My totals are off by one row.**
The header is being counted as data. `next(reader)`, or use `DictReader`.

**Does it have to be commas?**
No. `csv.writer(f, delimiter=";")` works, and Spanish speaking Excel often prefers semicolons. Whatever you write with, read with.

**What if a value contains a comma?**
The module wraps it in quotes on the way out and unwraps it on the way in. Nothing for you to do, which is the whole point of using it.

**Can I read the whole thing into a list at once?**
`rows = list(reader)`. Fine for small files, and every file you will meet here is small.

**Should I use pandas?**
Not for six rows. It is a great library and it is a whole other mountain to climb. The standard library is enough today.

## Try this

1. Write a four row CSV, then open the file in a text editor and look at what you made.
2. Read it back with `csv.reader` and print `type(row[1])` before converting anything.
3. Read it again, convert, and total a column.
4. Do the same read with `DictReader` and see which version you prefer.
5. Delete the `next(reader)` line on purpose and watch what the header does to your loop.

## Stuck? <img src="../static/phae_plead.png" width="28" alt="">

Ask puntero :3
