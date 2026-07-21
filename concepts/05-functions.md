# Functions and Parameters

> <img src="../static/deli_heart.png" width="42" alt="Deli"> "che, a function is a recipe. you write it once and then you just call it, boludo." - Deli

Back to [The Comeback](../README.md)

## The idea

A function is a chunk of code you gave a name to, so you can run it later without writing it out again.

Deli's asado recipe does not change. He does not reinvent it every Sunday, he just follows it. Sometimes with more meat, sometimes with less, but the same steps. The steps are the function, the amount of meat is the argument.

## Anatomy

```python
def heat_up(temp, delta):
    return temp + delta
```

- `def` means "I am defining a recipe".
- `heat_up` is the name you chose.
- `temp` and `delta` are the **parameters**, the blanks to be filled in when someone calls it.
- The colon and the indented block are the body, same rules as loops.
- `return` hands a value back to whoever called it.

Defining a function runs nothing. It just teaches Python the recipe. Nothing happens until you call it.

## Calling it

```python
new_temp = heat_up(20, 45)      # new_temp is now 65
```

The values you pass in are the **arguments**. Inside the function they are known by the parameter names. So during that call, `temp` is 20 and `delta` is 45.

Two rules that catch people:

- The parentheses are what actually runs it. `heat_up` on its own is the recipe card, `heat_up(20, 45)` is cooking.
- Order matters. `heat_up(45, 20)` gives the same answer here by luck, but with subtraction it would not.

You can also name the arguments when you call, which makes long calls readable:

```python
heat_up(temp=20, delta=45)
```

## return is not print, and this one matters

This is the number one source of "my code is broken" when nothing is broken <img src="../static/phae_surprised.png" width="22" alt="surprised">.

```python
def heat_up_print(temp, delta):
    print(temp + delta)          # shows it on screen, hands back nothing

def heat_up_return(temp, delta):
    return temp + delta          # hands back a value, shows nothing
```

Watch what happens:

```python
a = heat_up_print(20, 45)     # screen shows 65
print(a)                      # None

b = heat_up_return(20, 45)    # screen shows nothing
print(b)                      # 65
```

`print` talks to the human. `return` talks to the rest of your program. A function that only prints is a dead end, you can never use its result for anything.

`None` is Python's way of saying "there is nothing here". Every function that does not `return` something gives you `None`, quietly.

## return also stops the function

The moment a `return` runs, the function is over. Any lines after it are never reached.

```python
def check(temp):
    if temp > 60:
        return "ready"
    return "not yet"        # only reached when the if did not fire
```

## Returning more than one thing

```python
def stats(crates):
    return min(crates), max(crates)

low, high = stats([4, 9, 6])
```

Comma separated on the way out, comma separated on the way in.

## Scope, or why your variable "disappeared"

Names created **inside** a function only exist inside it. When the function ends, they are gone.

```python
def add_coals(amount):
    coals = amount * 2       # lives only in here
    return coals

add_coals(3)
print(coals)                 # NameError, no such thing out here
```

The reverse is different: a function **can** read variables from outside. It just should not, most of the time. Pass things in as parameters instead, so the function is self contained and you can read it without hunting around the file.

## The by value / by reference thing

This is the one that trips everybody. Take it slow, it is worth ten minutes <img src="../static/deli_plead.png" width="22" alt="Deli, pleading">.

Python always hands the function the same object the caller has. What changes is whether that object **can be modified at all**.

### Immutable things: numbers, strings, booleans, tuples

These cannot be changed. Ever. When you write `temp = temp + 5`, you are not editing the number 20, you are making a brand new number 25 and pointing the local name at it. The caller's name still points at the old one.

```python
def heat_up(temp, delta):
    temp = temp + delta      # local name now points somewhere else
    return temp

t = 20
heat_up(t, 45)
print(t)                     # still 20
```

Think of it like a sticky note with a number written on it. You cannot edit the number, you can only throw the note away and write a new one. Your copy of the note gets replaced, the original is untouched.

### Mutable things: lists, dictionaries

These can be changed in place. There is one actual list, and both names point at it, so a change made through one name is visible through the other.

```python
def add_coals(coals, amount):
    coals.append(amount)     # modifies the real list

pile = [3, 3]
add_coals(pile, 5)
print(pile)                  # [3, 3, 5]
```

This one is a whiteboard, not a sticky note. Both of you are looking at the same board. Somebody writes on it, everybody sees it.

### The trap inside the trap <img src="../static/phae_dizzy.png" width="28" alt="">

Inside `add_coals`, doing this would **not** affect the caller:

```python
def add_coals(coals, amount):
    coals = [1, 2, 3]        # rebinds the local name, original untouched
```

Assigning with `=` always just repoints the local name. Modifying means `.append()`, `.remove()`, `coals[0] = x`, `.sort()`, that family. Sticking a value into an existing object is a change. Pointing a name at a different object is not.

So the real question is never "was it passed by reference". It is **"is this type modifiable, and did I modify it or rebind it"**.

## Default values

```python
def heat_up(temp, delta=10):
    return temp + delta

heat_up(20)          # 30, uses the default
heat_up(20, 45)      # 65, your value wins
```

Parameters with defaults have to come after the ones without.

One warning for later: never use a list or dictionary as a default value. It is a famous Python gotcha and it will confuse you. Use `None` and build it inside.

## Docstrings

A string on the first line of the body is documentation. Free, and future you will thank you.

```python
def heat_up(temp, delta):
    """Return the temperature after adding delta."""
    return temp + delta
```

## Questions everybody asks

**Why does my function return `None`?**
It has no `return`, or it has one that never runs because of an `if`.

**Nothing happens when I run my file.**
You defined the function and never called it. Defining is not doing.

**`TypeError: missing 1 required positional argument`?**
You called it with fewer arguments than it has parameters.

**Does a function need parameters?**
No. `def greet():` is perfectly fine, with empty parentheses on both the definition and the call.

**Does it need a return?**
No. Plenty of functions exist to do something rather than to calculate something.

**Where do I put my functions?**
Above the code that calls them, near the top of the file. Python has to have read the `def` before the call runs.

**How big should a function be?**
One job each. If you cannot name it without saying "and", it is two functions.

## Try this

1. Write the same function twice, one printing and one returning, then try to store both results in a variable and print them.
2. Do the number experiment and confirm the original does not change.
3. Do the list experiment and confirm it does. Then swap the `.append()` for `coals = [1, 2, 3]` and watch it stop working.
4. Write a function with a default value and call it both ways.
5. Make a variable inside a function and try to print it from outside. Read the error.

## Stuck? <img src="../static/phae_plead.png" width="28" alt="">

Ask puntero :3
