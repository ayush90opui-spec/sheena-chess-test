# sheena-chess-test
# Sheena (`Sheena.exe`)

A lightweight, human-playable C++ UCI chess engine designed to play actively for a win. This repository currently distributes the **binary-only prototype release** (`Sheena.exe`) without public source code, with an `Issues` tracker for collecting test games and feedback.

## Overview

- **Engine Name:** Sheena
- **Binary:** `Sheena.exe` (uploaded under **Releases**)
- **Protocol:** UCI (Universal Chess Interface)
- **Estimated Strength:** ~1700 Elo at full strength (engine scale)
- **Playstyle:** Human-playable, active from move one, aiming to win rather than merely draw
- **Release Status:** Binary-only prototype (source code is not currently public)

## Full-Strength Settings

When running `Sheena.exe` in a UCI GUI (such as Arena or BanksiaGUI) or CLI runner (such as `cutechess-cli`):

- **Max / Full-Strength Elo Setting:** Set strength limits to **1700** if your runner requires a numeric cap, or leave strength limits **off** so full search runs.
- **Recommended Time Controls:** Fast blitz or increment controls for batch testing (for example, `10s + 0.1s`, `30s + 0.2s`, or `3+0` / `3+2`).
- **Memory / Threads:** Keep hash and thread counts modest on low-RAM machines (for example, 1 thread and small hash allocations).

## Project Architecture & Roadmap

Sheena is structured around separating the shared search/evaluation core from distinct behavioral variants:

```text
+-------------------------------------------------------+
|                   Shared Base Core                    |
|  Board representation, legal move generation, search  |
|  (Planned: Quiescence Search, Zobrist Hashing, TT)    |
+---------------------------+---------------------------+
                            |
           +----------------+----------------+
           v                                 v
+---------------------+           +---------------------+
|  Grandmaster Hunter |           |    Bot Terminator   |
|  Active, human-like |           |  Tactical, unrated, |
|  ~1700 Elo target   |           |  high-accuracy line |
+---------------------+           +---------------------+
