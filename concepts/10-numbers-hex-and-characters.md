# Numbers, Hex and Characters

> <img src="../static/nebula_sigh.png" width="42" alt="Nebula"> "everything in this boat is a number if you squint hard enough" - Nebula

Back to [The Comeback](../README.md)

This one is for the puzzle itself, not for any single level. No spoilers here, just the ideas.

## Counting in other bases

We count in tens because of fingers. Computers count in twos because of switches. Hexadecimal, or hex, counts in sixteens, because it lines up neatly with how bytes are stored and it is far easier to read than a wall of ones and zeroes.

Hex digits go `0 1 2 3 4 5 6 7 8 9 A B C D E F`. So `A` is 10, `F` is 15, and `10` in hex is 16 in decimal.

You will usually see hex written with a `0x` in front, like `0x1F`, so nobody confuses it with a normal number.

## Going back and forth in Python

```python
hex(255)          # '0xff'
int("ff", 16)     # 255
f"{255:02x}"      # 'ff', formatted to two digits, no prefix
```

The number itself never changes. `255`, `0xff` and `11111111` in binary are all the exact same value wearing different clothes.

## A byte

A byte is eight switches, which means it can hold 256 different values, 0 through 255. Two hex digits describe one byte perfectly, which is exactly why hex is used everywhere for this.

## Characters are numbers

Every character your keyboard makes is stored as a number. The old and still very much alive table that decided which number means which character is called ASCII, and modern Python uses Unicode, which starts with the same values and then keeps going.

Capital letters live in one small stretch of numbers. Lowercase letters live a bit further up. Digits and punctuation are scattered around the low end.

Python has two built in functions for crossing that bridge, one in each direction. Both names are three letters long, both are short for what they do, and one of them is hiding inside the word "character". Go find them <img src="../static/phae_love.png" width="22" alt="heart">. Once you have them, the whole puzzle is one line of code.

## Try this

1. Print `hex()` of a few numbers you like.
2. Take a hex string and turn it back into a number with `int(value, 16)`.
3. Find those two three letter functions and turn a letter into its number, then that number back into the letter.

## Stuck? <img src="../static/phae_plead.png" width="28" alt="">

Ask puntero :3
