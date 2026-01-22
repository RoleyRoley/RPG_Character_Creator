# RPG Character Creator

A simple Python-based RPG character builder that creates character sheets with customizable stats.

## Description

This project provides a function to generate RPG character sheets with a visual stat distribution system. Characters are created with a name and three core attributes (Strength, Intelligence, and Charisma), displayed with a clean dot-based visualization.

## Features

- **Character Creation**: Build characters with custom names and stat distributions
- **Visual Stat Display**: Uses filled (●) and empty (○) dots to represent stat levels
- **Input Validation**: Ensures valid character names and balanced stat distribution
- **Point-Buy System**: Characters start with 7 total points to distribute across three stats

## Stats

Characters have three core attributes:
- **STR (Strength)**: Physical power and combat ability
- **INT (Intelligence)**: Mental capacity and magical aptitude
- **CHA (Charisma)**: Social skills and leadership

## Rules

- Character names must be strings, 1-10 characters, with no spaces
- Each stat must be an integer between 1 and 4
- Total stat points must equal 7

## Usage

```python
from build_an_rpg_character import create_character

# Create a character named 'ren' with STR:4, INT:2, CHA:1
character = create_character('ren', 4, 2, 1)
print(character)
```

**Output:**
```
ren
STR ●●●●○○○○○○
INT ●●○○○○○○○○
CHA ●○○○○○○○○○
```

## Example Characters

```python
# Warrior build
create_character('Thor', 4, 1, 2)

# Mage build
create_character('Merlin', 1, 4, 2)

# Diplomat build
create_character('Eloquent', 1, 2, 4)
```

## Installation

No external dependencies required. Just Python 3.x.

```bash
git clone https://github.com/RoleyRoley/RPG_Character_Creator.git
cd RPG_Character_Creator
python build-an-rpg-character.py
```

## License

Open source - feel free to use and modify!
