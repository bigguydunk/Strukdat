# Health Insurance Policy Manager

![Insurance Policy Manager: C++17 with a hand-written linked list, queue and stack](docs/cover.jpg)

A C++17 console program that manages health insurance policies and claims. It was a team project for a Data Structures course at IPB University, and the core data structures are written by hand.

## What it does

- Adds policies, and sorts them by age or risk
- Queues claims and processes them in order
- Undoes and redoes changes
- Saves policies and claims to CSV files, with names obscured by a simple XOR cipher (a course exercise, not real encryption)

## Data structures

| Structure | Used for |
|---|---|
| Linked list | Policies, and the claims inside each policy |
| Queue | Claims waiting to be processed |
| Stack | Undo and redo |
| Hash map (`std::unordered_map`) | Finding a policy by its number |

## Run it

You need `g++` and `make` (on Windows, for example through MSYS2).

```bash
make
./main.exe
```

The menu is in Indonesian. Sample data is in `data/`.

## Team

[@bigguydunk](https://github.com/bigguydunk), [@haveagudweek](https://github.com/haveagudweek), [@Rama2615](https://github.com/Rama2615)
