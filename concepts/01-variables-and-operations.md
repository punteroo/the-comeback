# Variables and Operations

> <img src="../static/nebula_fabulous.png" width="42" alt="Nebula"> "bro a variable is just a sticky note with a name on it. that's it. that's the whole thing." - Nebula

Back to [The Comeback](../README.md)

## What a variable is

A name that points at a value. You write the name, Python gives you back the value.

```python
tank_total = 260
ship_name = "the chad"
is_docked = True
```

No need to declare a type. Python looks at what you put on the right side and figures it out. You can also point the same name at something else later, and the old value is just gone.

## The types you will meet here

- **int**: whole numbers. `260`, `-4`, `0`
- **float**: numbers with a decimal point. `1.5`, `260.0`
- **str**: text, in quotes. `"nebula"`, `'sorbet'`
- **bool**: `True` or `False`. Capital letter, always.

If you ever want to know what something is, ask:

```python
print(type(tank_total))
```

## Operations

The usual suspects work how you expect:

| Operator | Does |
|---|---|
| `+` `-` `*` | add, subtract, multiply |
| `/` | divide, always gives a float |
| `//` | divide and throw away the decimals |
| `%` | the remainder of a division |
| `**` | power |

That `/` detail bites people <img src="../static/phae_surprised.png" width="22" alt="surprised">. `10 / 2` is `5.0`, not `5`. If you want a clean whole number, `10 // 2` gives you `5`.

## Mixing text and numbers

You cannot add a string to a number. Python will stop you. What you want is an f-string, which is a normal string with an `f` glued to the front and your variables in curly braces:

```python
print(f"fuel left: {fuel_left} liters")
```

## Try this

1. Make two number variables and print all six operations on them.
2. Print the type of each one of your variables.
3. Try `print("2" + 2)` and read the error out loud. Errors are just Python telling you what it expected.

## Stuck? <img src="../static/phae_plead.png" width="28" alt="">

Ask puntero :3
