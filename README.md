# The Comeback

<img src="static/phae_love.png" width="120" alt="The Sylveon, holding a heart">

This is a document directed to a person who really can do more than what they give themselves credit for, and still can't see it (but I do :3).

Seven levels of Python, one ship that needs fixing, and a puzzle that only assembles itself if you actually do the work.

## Start here

1. Read the **Preface** right below.
2. Do the **Requirements** section. Do not skip it, everything else assumes it.
3. Read **How the puzzle works** so you know what you are collecting.
4. Start at **Level 1** and go down.

## What is in this repository

| Path | What it is |
|---|---|
| `README.md` | This file. The story, the setup, and all seven levels. |
| `concepts/` | The handbook. One short document per concept, no answers inside. |
| `concepts/README.md` | Index of the handbook, with which levels need which document. |
| `index.html` | The page you will serve in Level 7. Do not open it early, it will only be confusing and it spoils the ending. |

You will make your own Python files as you go. Nothing here is code you have to run yet.

## Preface

Here you will find portrayed a document that states an exercise that allows you to scale in levels. Each level you reach rewards you with a specific piece of a puzzle.
Your goal is to complete this puzzle, join all the missing pieces and reveal the full thing for yourself.
I won't help you in giving you hints of the final answer... Because it is sneaky-peeky :3

## Requirements - Getting Started

You need three things: Python, a place to write code, and a folder to make a mess in.

### 1. Install Python

Grab Python 3.10 or newer.

- **Windows**: download it from [python.org/downloads](https://www.python.org/downloads/). During the installer, tick the box that says **"Add python.exe to PATH"**. This matters, do not skip it.
- **macOS**: `brew install python` if you have Homebrew, or the installer from python.org.
- **Linux**: `sudo apt install python3 python3-venv python3-pip` (or your distro's equivalent).

### 2. Install an editor

[VS Code](https://code.visualstudio.com/) is the easy pick. Install it, then install the **Python** extension from Microsoft inside it.

### 3. Make your workspace

Open a terminal (PowerShell on Windows, Terminal anywhere else) and run:

```bash
mkdir the-comeback
cd the-comeback
```

Then create a virtual environment. This is just a private little box where your Python stuff lives, so you never dirty your system.

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

If it worked, your terminal line now starts with `(venv)`. That means you are inside the box. You will need to activate it every time you open a new terminal.

### 4. Check you are ready

Inside your `the-comeback` folder, create a file called `check.py` with this:

```python
import sys

print("python version:", sys.version)
print("you are ready, sylveon")
```

Run it:

```bash
python check.py
```

If you see a version starting with `3.10`, `3.11`, `3.12` or higher and the message below it, you are good. If the terminal yells at you, do not panic <img src="static/phae_dizzy.png" width="22" alt="dizzy">, yelling terminals are a normal Tuesday. Ask puntero.

## How the puzzle works

Seven levels. Each one ends with a **number**.

That number is a byte. A byte can be written in hex, and hex can be read as a character. Seven levels, seven numbers, seven characters, one word.

You will need to figure out how to go from a number to its character. Python can do that in one line, and finding that line is part of the fun. Write each piece down as you go, you will need all of them at the end.

If bases and bytes sound like a foreign language right now, read [Numbers, Hex and Characters](concepts/10-numbers-hex-and-characters.md). No answers in there, just the ideas.

## The Handbook

This repository has a `concepts` folder. It holds one short document per concept, written for exactly this trip: what the thing is, why you care, and a couple of small experiments to run. None of them solve a level for you.

Every level links the ones it needs, and the full list lives in [the handbook index](concepts/README.md). Reading them is not cheating, it is the actual job.

Rules of the house:

- Google is allowed. Docs are allowed. Reading is a skill, not cheating.
- Asking an AI to write the whole thing for you is not allowed. You are here for you, not for the file.
- If you get stuck for more than a while and it stops being fun, **ask puntero**. That is what I am for :3 <img src="static/phae_love.png" width="22" alt="heart">

## The Story <img src="static/phae_surprised.png" width="28" alt="">

You wake up to the sound of an engine that should not be making that sound.

You are on a boat. A big one. You do not remember boarding it and honestly that is the fourth most confusing thing happening right now, because standing over the open engine hatch with a wrench in his mouth is a Sylveon with dragon horns, scales down his ribbons, and grease up to the elbows.

He spits out the wrench.

<img src="static/nebula_fabulous.png" width="42" alt="Nebula, extremely pleased with himself"> "yooo you're finally up. sup. name's nebula, chief engineer, best in the fleet, no cap." He points the wrench at you. "listen gang i can rebuild this whole boat with my eyes closed but the previous crew left every single system running on **python** and i do not know a single thing about python. like zero. bruh." <img src="static/nebula_plead.png" width="22" alt="unimpressed">

He wipes his hands on a rag and grins.

"you look like someone who can figure it out. wanna help me save this ship, sylveon?"

You do not get to answer. He already walked off.

---

## Level 1 - The Fuel That Wasn't There <img src="static/nebula_sigh.png" width="28" alt="">

Nebula slides down the ladder into the engine room.

<img src="static/nebula_sigh.png" width="42" alt="Nebula, tired"> "okay first thing first. the tank gauge is busted so we been guessing. i need actual numbers before we hit open water or we're gonna be paddling this chad of a boat by hand."

Here is what he knows: the tank holds **260** liters. The trip so far burned **180**. The two pumps can each be online or not, and the engine only counts as ready when there is more than **50** liters left **and** at least one pump is online.

**Your mission**

Write `level1.py` that:

1. Stores the tank total and the burned amount in variables, and calculates the fuel left.
2. Stores the state of both pumps as booleans (one of them is dead, you pick which).
3. Uses `and` / `or` to decide if the engine is ready, and prints a clear message either way.
4. Prints the fuel left at the end.

**Head-start**

```python
tank_total = 260
burned = 180
pump_a = True
pump_b = False
```

**Concepts for this level**

- [Variables and Operations](concepts/01-variables-and-operations.md)
- [Logic and Conditions](concepts/02-logic-and-conditions.md)

**Your reward**

The amount of fuel left is your first number. Write it down.

---

## Level 2 - Sorbet and the Cargo Hold <img src="static/sorbet_default.png" width="28" alt="">

You find the cargo hold occupied by a green Sylveon doing something that is legally a dance move, on top of a crate, with headphones on.

<img src="static/sorbet_default.png" width="42" alt="Sorbet, wearing a sticky note"> "OH. hey. i'm sorbet." He hops down without missing the beat. "nebula said someone new was fixing stuff. bro this hold is a disaster, the manifest is just vibes at this point."

The crates sit in a 3x3 grid. Each cell has a number of boxes in it.

**Your mission**

Write `level2.py` that:

1. Stores the grid below as a list of lists (a matrix).
2. Prints the total number of boxes in the whole hold.
3. Prints the total per row.
4. Prints how many individual cells hold more than 8 boxes.

Use loops. You will want `for`. Sorbet believes in you, he is just not going to stop dancing about it.

**Head-start**

```python
hold = [
    [4, 9, 6],
    [8, 12, 7],
    [10, 5, 11],
]
```

**Concepts for this level**

- [Lists and Matrices](concepts/03-lists-and-matrices.md)
- [Loops](concepts/04-loops.md)

**Your reward**

The total number of boxes in the hold is your second number.

---

## Level 3 - Deli and the Sacred Grill <img src="static/deli_plead.png" width="28" alt="">

There is smoke coming from the stern. Not the bad kind.

A shiny Sylveon in a black hoodie is standing over a grill, staring at it like it personally insulted his family.

<img src="static/deli_plead.png" width="42" alt="Deli, big pleading eyes"> "che, boludo, finally. i'm deli." He does not look up. "the grill controller is cooked, and not in the good way. i need the coals right or the asado is ruined, and if the asado is ruined then what are we even doing out here, eh?"

The grill starts at **20** degrees of heat. Each handful of coals adds heat. Deli needs it to land exactly on the perfect asado number, and he insists the pile of coals itself has to actually change, not a copy of it.

**Your mission**

Write `level3.py` with two functions:

1. `heat_up(temp, delta)` that takes the current temperature and how much to add, and **returns** the new temperature. Notice the original variable does not change unless you reassign it.
2. `add_coals(coals, amount)` that takes a **list** of coals and adds to it in place, returning nothing. Notice the original list changes anyway.

Then use them: start at 20, heat up by 45, print the result. Print the coal list before and after, and think about why one of them mutated and the other did not. That difference is the whole lesson of this level.

**Head-start**

```python
def heat_up(temp, delta):
    ...

def add_coals(coals, amount):
    ...
```

**Concepts for this level**

- [Functions and Parameters](concepts/05-functions.md)

**Your reward**

The final grill temperature is your third number. Deli nods <img src="static/deli_heart.png" width="22" alt="approval">. That is high praise.

---

## Level 4 - Polveon Wants a Report <img src="static/polveon_sigh.png" width="28" alt="">

The door to the office cabin opens before you knock.

<img src="static/polveon_sigh.png" width="42" alt="Polveon, exasperated"> "Good afternoon. Polveon. I handle the finances of this vessel, which is to say I handle the consequences of everyone else's decisions." He gestures to a chair. "I require a written expense report. Written. As in, a file that exists on the disk. Verbal accounting is how ships sink."

The voyage budget was **1000**. Here is what got spent:

| Item | Cost |
|---|---|
| fuel | 420 |
| engine parts | 260 |
| food supplies | 175 |
| rope and spares | 76 |

**Your mission**

Write `level4.py` that:

1. Stores those expenses in a dictionary.
2. Calculates the total spent and how much is left from the budget.
3. Creates a folder called `reports` if it does not already exist.
4. Writes `reports/expenses.txt` containing one line per expense, plus the total and the remaining budget at the bottom.
5. Opens the file afterwards and prints its contents to the terminal, to prove it is really there.

You will want `os.makedirs` and the `with open(...) as f:` pattern. Look them up, they are worth knowing forever.

**Concepts for this level**

- [Dictionaries](concepts/06-dictionaries.md)
- [Files and Folders](concepts/07-files-and-folders.md)

**Your reward**

The remaining budget is your fourth number. Polveon adjusts his glasses. He does not smile, but he does write something approving down <img src="static/polveon_cry.png" width="22" alt="quietly moved">.

---

## Level 5 - Sorbet's Music Folder <img src="static/sorbet_dizzy.png" width="28" alt="">

<img src="static/sorbet_dizzy.png" width="42" alt="Sorbet, upside down and dizzy"> "hey hey hey, since you're the file wizard now." Sorbet appears upside down from a hammock. "my track folder is COOKED. everything's named like `track1.mp3`, `track2.mp3`, i can't find anything, gang. can you sort it??"

He has **19** tracks. They need to go into **4** folders, one per genre.

**Your mission**

Write `level5.py` that:

1. Creates a folder called `music` and generates 19 empty files inside it named `track1.txt` through `track19.txt`. Use a loop, not 19 lines.
2. Creates 4 subfolders inside `music`: `chill`, `bangers`, `sad`, `unlabeled`.
3. Renames every track from `trackN.txt` to `sorbet_trackN.txt`.
4. Moves each track into one of the 4 folders, your call how you split them.
5. Prints, for each folder, how many tracks ended up in it.

`os.listdir`, `os.rename`, `os.path.join` and `shutil.move` are your friends here. Do not hardcode paths with backslashes, use `os.path.join` and it works everywhere.

**Concepts for this level**

- [Files and Folders](concepts/07-files-and-folders.md)
- [Loops](concepts/04-loops.md)

**Your reward**

Multiply the number of tracks by the number of folders you sorted them into. That is your fifth number. Sorbet is already dancing to it <img src="static/sorbet_happy.png" width="22" alt="delighted">.

---

## Level 6 - The Parts Inventory <img src="static/nebula_plead.png" width="28" alt="">

Nebula finds you on the deck, covered in more grease than before, somehow happier about it.

<img src="static/nebula_plead.png" width="42" alt="Nebula, deadpan"> "okay real talk, this is the big one." He drops a clipboard on the crate next to you. "i need to know what we're actually replacing before we hit port, because if i order the wrong thing again polveon is gonna have my ribbons. anything with 9 or more units busted is a replace, anything under that i can patch myself, no cap."

Here is the clipboard:

| Part | Broken units |
|---|---|
| bilge pump | 12 |
| ballast valve | 9 |
| radar fuse | 25 |
| rope coil | 7 |
| hull bolt | 27 |
| deck lamp | 3 |

**Your mission**

Write `level6.py` that:

1. Writes that table to a real file, `data/parts.csv`, with a header row. Create the `data` folder from code.
2. Reads that file back (do not reuse the variable in memory, read the file).
3. Splits the parts into two lists: replace (9 or more) and patch (under 9).
4. Writes `reports/replacement_order.txt` with only the parts that need replacing.
5. Prints the total number of broken units across the parts that need replacing.

The `csv` module exists and it is nicer than splitting strings by hand. Your call.

**Concepts for this level**

- [CSV and Structured Data](concepts/08-csv-and-data.md)
- [Files and Folders](concepts/07-files-and-folders.md)

**Your reward**

That total of broken units is your sixth number.

---

## Level 7 - The Bridge <img src="static/nebula_fabulous.png" width="28" alt="">

The last thing on the ship that does not work is the bridge terminal. Nebula is already there, arms crossed, looking at a dead screen.

<img src="static/nebula_fabulous.png" width="42" alt="Nebula, proud"> "this is it gang. the crew dashboard. it's just one html page and it lives on the ship's local server, but the server is gone. no server, no page." He looks at you. "you got this far. serve it."

There is a file in this repository called `index.html`, sitting next to this README. That is the page.

**Your mission**

1. Create a folder called `bridge` and put `index.html` inside it.
2. Write `server.py` that serves that folder over HTTP on port **8078**.
3. Run it, open `http://localhost:8078` in your browser, and see what the crew left you.

The standard library already has everything you need for this. Look at `http.server` and `socketserver`, this is about ten lines of code total. Do not install anything.

**Head-start**

```python
import http.server
import socketserver

PORT = 8078
```

**Concepts for this level**

- [Modules and a Tiny Web Server](concepts/09-modules-and-servers.md)

**Your reward**

The last two digits of the port number are your seventh and final number.

---

## The Final Door <img src="static/phae_love.png" width="28" alt="">

If the page is up, it is asking you for something.

Seven numbers. Turn each one into hex, turn each hex into its character, and you have seven letters in the order you earned them. Type them in, one per slot, and press the button.

Nebula leans on the doorframe of the bridge, absolutely filthy, absolutely thrilled.

<img src="static/nebula_fabulous.png" width="42" alt="Nebula, thrilled"> "told you you could do it, sylveon. you never actually forgot any of this. you just needed a boat."

## Stuck? <img src="static/phae_plead.png" width="28" alt="">

Ask puntero. Any hour, any level, any question, including "what even is a variable again". There is no version of this where asking is losing :3

<img src="static/phae_love.png" width="90" alt="The Sylveon, holding a heart">