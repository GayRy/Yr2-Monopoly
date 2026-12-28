# Property Tycoon — Python Board Game (Year 2 Group Project)

A Monopoly-style property trading board game built in **Python** as a Year 2 university group project at the University of Sussex, developed in sprints with design, AI and GUI reports included.

## What it does

- Up to 8 players (human and AI bots) choose tokens (Horse, Car, Boot, Duck, Ship, T-Rex, Cat, Hat) and start with £1,500
- Dice movement around a defined game board with property cards, stations and utilities
- Buying properties, rent, bank transactions and bankruptcy handling
- Chance-style cards: Opportunity Knocks and Pot Luck, plus special card functions
- AI opponents that roll, move, handle doubles/jail, and decide whether to buy property using probability weighting based on colour-set completion
- Graphical interface assets: board, buttons, tokens, property cards and pop-ups

## Tech & skills shown

- **Python** — modular design across focused files rather than one script
- Game logic: turn flow, player state, card effects, banking
- Basic game AI with probabilistic decision-making (NumPy)
- GUI asset integration and resource organisation
- Team development in sprints, with design/risk/AI/GUI documentation

## Project structure

```
Yr2 Monopoly/
├── PropertyTycoon/
│   ├── Game.py                  # Entry point: player/bot setup and game start
│   ├── GameAgent.py             # Main game agent / GUI flow
│   ├── BoardDefinition.py       # Board squares and layout
│   ├── PlayerFunctions.py       # Player state and actions
│   ├── CardFunctions.py         # Property card logic
│   ├── SpecialCards.py          # Opportunity Knocks / Pot Luck cards
│   ├── SpecialCardFunctions.py  # Special card effects
│   ├── AI.py                    # AI movement and buying decisions
│   ├── Bank.py                  # Money handling
│   ├── Button.py / PopUp.py     # UI helpers
│   ├── Token.py / TokenPiece.py  # Player tokens
│   └── resources/               # Board, card, button and token artwork
└── report/                      # Design report, risk assessment, sprint reports
```

## How to run

Requires Python 3.9+ (the committed bytecode is CPython 3.9) and NumPy.

```bash
pip install numpy
cd "Yr2 Monopoly/PropertyTycoon"
python Game.py
```

> Note: this is preserved university coursework. It was developed and tested as a student project, so expect student-project rough edges rather than a polished commercial release.

## What I learned

Breaking a large rule set into modules with clear responsibilities, modelling game state (money, cards, jail, bankruptcy) without it collapsing into spaghetti, and making AI decisions feel varied using probability instead of fixed rules. Working in sprints with written design and risk documents also taught me to plan before coding.

## Context

Year 2 group coursework, University of Sussex. Reports in `report/` document the design, AI and GUI sprints. See my [profile](https://github.com/GayRy) for my other projects.
