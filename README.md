# Game Character

A Python class that models a game character with health, mana, and level attributes. Health and mana are constrained by setter methods, and leveling up restores both resources.

## Features
- Initialise a character at level 1 with full health and mana.
- Read character name, health, mana, and level through properties.
- Keep health within the range 0–100.
- Keep mana within the range 0–50.
- Increase the character's level.
- Restore health and mana when the character levels up.
- Display character details in a readable format.

## Concepts demonstrated
- Classes and instance attributes
- Properties and setter methods
- Attribute bounds and validation
- Encapsulation
- String formatting and __str__
- Methods that update object state

## Requirements
- Python 3.8 or later
- No third-party packages

## Run
```bash
python game_character.py
```

## Project structure
```text
game_character/
├── game_character.py
└── README.md
```

## Note
The level property is read-only; level progression is performed through level_up().
