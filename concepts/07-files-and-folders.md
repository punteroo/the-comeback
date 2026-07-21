# Files and Folders

> <img src="../static/polveon_cry.png" width="42" alt="Polveon"> "verbal accounting is how ships sink. Write it down. On the disk." - Polveon

Back to [The Comeback](../README.md)

## Where you are

Your script runs from a folder, and every plain filename you use is relative to that folder. `"reports/expenses.txt"` means "inside the reports folder, next to me".

Build paths with `os.path.join` instead of typing slashes yourself, and they will work on Windows, macOS and Linux without changing a thing.

```python
import os

path = os.path.join("reports", "expenses.txt")
```

## Making folders

```python
os.makedirs("reports", exist_ok=True)
```

Without `exist_ok=True` this explodes the second time you run your script, because the folder is already there. With it, it just shrugs and moves on.

## Writing a file

```python
with open("reports/expenses.txt", "w") as f:
    f.write("fuel: 420\n")
    f.write("total: 931\n")
```

The `with` block closes the file for you when it ends, even if something goes wrong. Use it always.

The mode is that second argument:

- `"w"` write. **Wipes the file completely** and starts fresh <img src="../static/phae_surprised.png" width="22" alt="surprised">.
- `"a"` append. Adds to the end of what is already there.
- `"r"` read. The default.

`f.write` does not add line breaks. If you want one, you put `\n` at the end yourself.

## Reading a file

```python
with open("reports/expenses.txt", "r") as f:
    content = f.read()
print(content)
```

`f.read()` gives you the whole thing as one string. Looping over the file directly gives you one line at a time instead, which is usually nicer:

```python
with open("reports/expenses.txt") as f:
    for line in f:
        print(line.strip())
```

`.strip()` shaves off the invisible line break at the end.

## Moving things around

```python
import os
import shutil

os.path.exists(path)             # True or False
os.listdir("music")              # list of names inside a folder
os.rename(old_path, new_path)    # rename, also moves within the same disk
shutil.move(src, dst)            # move a file into another folder
os.remove(path)                  # delete a file
```

`os.listdir` gives you plain names, not full paths. If you want to do anything with them, join them back onto the folder first. This is the number one reason file scripts mysteriously find nothing <img src="../static/phae_dizzy.png" width="22" alt="dizzy">.

## Try this

1. Write a file, run the script twice, and see that `"w"` wiped it. Then switch to `"a"` and run twice again.
2. Create a folder from code, drop three files in it with a loop, and list them.
3. Rename one of them and confirm with `os.listdir`.

## Stuck? <img src="../static/phae_plead.png" width="28" alt="">

Ask puntero :3
