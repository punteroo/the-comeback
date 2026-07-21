# Logic and Conditions

> <img src="../static/nebula_plead.png" width="42" alt="Nebula"> "the engine is either ready or it's not, gang. no vibes-based sailing." - Nebula

Back to [The Comeback](../README.md)

## Booleans

There are exactly two: `True` and `False`. Everything in this document ends up as one of those two.

## Comparing things

```python
fuel_left > 50      # bigger than
fuel_left >= 50     # bigger or equal
fuel_left == 50     # equal to
fuel_left != 50     # not equal to
```

The classic trap <img src="../static/phae_surprised.png" width="22" alt="surprised">: `=` assigns a value, `==` compares two. One equals sign means "make this so", two means "is this so".

## and, or, not

These glue conditions together.

- `and` is only `True` when **both** sides are `True`. It is the picky one.
- `or` is `True` when **at least one** side is `True`. It is the generous one.
- `not` flips whatever it touches.

```python
ready = fuel_left > 50 and pump_a
any_pump = pump_a or pump_b
broken = not pump_b
```

Read them out loud in plain english. `fuel_left > 50 and pump_a` is literally "there is more than fifty liters left and pump a works". If it reads fine in english, it is probably right.

## Deciding things

```python
if ready:
    print("engine ready")
elif any_pump:
    print("one pump only, go slow")
else:
    print("we are not going anywhere")
```

The indentation is not decoration. Those four spaces are what tells Python which lines belong inside the `if`. Lose them and everything breaks.

`elif` is optional, `else` is optional, `if` is not.

## Try this

1. Write two booleans and print every combination of `and`, `or` and `not` between them.
2. Change one of them to `False` and see which lines flip.
3. Write an `if` that checks two conditions at once, then break it on purpose by using `or` where you meant `and`.

## Stuck? <img src="../static/phae_plead.png" width="28" alt="">

Ask puntero :3
