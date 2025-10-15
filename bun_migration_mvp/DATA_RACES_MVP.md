# WarDome MVP: Races (3 Total)

## Overview

The MVP includes **3 starter races** from WarDome: Human, Elf, and Dwarf. These represent different playstyles and give players meaningful choice without overwhelming them.

## Race Stats

All races have 6 base stats:
- **STR** (Strength): Physical damage, carrying capacity
- **DEX** (Dexterity): Hit chance, armor class, dodge
- **CON** (Constitution): Hit points, stamina
- **INT** (Intelligence): Mana pool, magic power
- **WIS** (Wisdom): Mana regeneration, save bonuses
- **CHA** (Charisma): Shop prices, NPC reactions

**Total stat points per race**: 54-55 (balanced)

## Race #1: Human

```yaml
id: race-human
name: Human
abbr: Hum
description: |
  Humans are the most versatile and adaptable race. They have balanced
  stats across all attributes, making them suitable for any class or
  playstyle. Ideal for new players learning the game.
stats:
  strength: 9
  dexterity: 9
  constitution: 9
  intelligence: 9
  wisdom: 9
  charisma: 10
size: medium
movement_speed: 30
special_abilities: []
recommended_for:
  - New players
  - Versatile builds
  - Any class
```

**Playstyle**: Jack-of-all-trades, good at everything but not exceptional at anything.

## Race #2: Elf

```yaml
id: race-elf
name: Elf
abbr: Elf
description: |
  Graceful forest dwellers with high dexterity and intelligence.
  Natural magic users and archers. Elves excel at spellcasting and
  ranged combat but are physically weaker than other races.
stats:
  strength: 7
  dexterity: 11
  constitution: 8
  intelligence: 11
  wisdom: 10
  charisma: 8
size: medium
movement_speed: 30
special_abilities:
  - low_light_vision
recommended_for:
  - Magic users
  - Agile fighters
  - Spell-heavy playstyle
```

**Playstyle**: High DEX and INT make elves ideal for spellcasters and agile melee fighters. Lower STR and CON mean they're fragile but deadly.

## Race #3: Dwarf

```yaml
id: race-dwarf
name: Dwarf
abbr: Dwa
description: |
  Stout mountain folk with exceptional constitution. Natural warriors
  and craftsmen, dwarves are tough and resilient. They can take more
  punishment than other races but are slower and less agile.
stats:
  strength: 9
  dexterity: 7
  constitution: 11
  intelligence: 9
  wisdom: 9
  charisma: 10
size: medium
movement_speed: 25
special_abilities:
  - poison_resist
recommended_for:
  - Tanks
  - Melee fighters
  - High HP builds
```

**Playstyle**: High CON gives dwarves more HP, making them excellent tanks. Lower DEX means they get hit more often, but they can take it.

## Race Comparison Table

| Race | STR | DEX | CON | INT | WIS | CHA | Total | Speed | Best For |
|------|-----|-----|-----|-----|-----|-----|-------|-------|----------|
| Human | 9 | 9 | 9 | 9 | 9 | 10 | 55 | 30 | Balanced |
| Elf | 7 | 11 | 8 | 11 | 10 | 8 | 55 | 30 | Magic/Agile |
| Dwarf | 9 | 7 | 11 | 9 | 9 | 10 | 55 | 25 | Tank/Melee |

## Implementation Notes

### HP Calculation
```typescript
const baseHP = 20;
const hpPerLevel = 10;
const hpPerCon = 5;

const totalHP = baseHP + (level * hpPerLevel) + (constitution * hpPerCon);

// Examples at level 1:
// Human (CON 9): 20 + 10 + 45 = 75 HP
// Elf (CON 8):   20 + 10 + 40 = 70 HP
// Dwarf (CON 11): 20 + 10 + 55 = 85 HP
```

### Mana Calculation
```typescript
const baseMana = 20;
const manaPerLevel = 10;
const manaPerInt = 5;

const totalMana = baseMana + (level * manaPerLevel) + (intelligence * manaPerInt);

// Examples at level 1:
// Human (INT 9): 20 + 10 + 45 = 75 Mana
// Elf (INT 11):  20 + 10 + 55 = 85 Mana
// Dwarf (INT 9): 20 + 10 + 45 = 75 Mana
```

### Movement Speed
- **30**: Normal speed (Human, Elf)
- **25**: Slower (Dwarf - short legs)
- Affects movement delay between rooms

### Special Abilities (MVP)
For MVP, special abilities are **flavor only**:
- `low_light_vision`: Described in lore, no mechanical effect
- `poison_resist`: Described in lore, no mechanical effect

These can be implemented later if time permits.

## File Format

All races stored in `data/races/*.race.yaml`:

```yaml
id: race-{race-name}
name: {Display Name}
abbr: {3-letter code}
description: |
  Multi-line description
  of the race's lore
stats:
  strength: {number}
  dexterity: {number}
  constitution: {number}
  intelligence: {number}
  wisdom: {number}
  charisma: {number}
size: {medium}
movement_speed: {number}
special_abilities:
  - {ability1}
  - {ability2}
recommended_for:
  - {playstyle1}
  - {playstyle2}
```

## Zod Schema

```typescript
import { z } from 'zod';

const RaceSchema = z.object({
  id: z.string().regex(/^race-[a-z]+$/),
  name: z.string().min(1),
  abbr: z.string().length(3),
  description: z.string(),
  stats: z.object({
    strength: z.number().min(1).max(20),
    dexterity: z.number().min(1).max(20),
    constitution: z.number().min(1).max(20),
    intelligence: z.number().min(1).max(20),
    wisdom: z.number().min(1).max(20),
    charisma: z.number().min(1).max(20),
  }),
  size: z.enum(['medium']),
  movement_speed: z.number().min(1),
  special_abilities: z.array(z.string()),
  recommended_for: z.array(z.string()).optional(),
});

export type RaceDefinition = z.infer<typeof RaceSchema>;
```

## Character Creation Flow

When a new player connects:

```
Welcome to WarDome MUD!

Please choose a race:

1) Human  - Balanced stats, good for beginners
2) Elf    - High DEX/INT, ideal for magic users
3) Dwarf  - High CON, great for tanks

Your choice: _
```

Player types `1`, `2`, or `3`.

System creates character with selected race's base stats.

## Why These 3 Races?

### Human
- **Classic** - Every MUD has humans
- **Beginner-friendly** - No weaknesses
- **Flexible** - Can try any playstyle

### Elf
- **Magic focus** - Shows spellcasting archetype
- **Agile** - Shows DEX-based playstyle
- **Different** - Contrasts with Human

### Dwarf
- **Tank focus** - Shows high-HP archetype
- **Melee** - Contrasts with Elf magic
- **Unique** - Slower movement adds variety

Together, these 3 races cover the main playstyles:
- Balanced (Human)
- Magic/Agile (Elf)
- Tank/Melee (Dwarf)

## Expansion Plan (After MVP)

When adding more races later:
1. Half-Elf (hybrid of Human/Elf)
2. Half-Orc (STR focus)
3. Gnome (INT focus)
4. Halfling (DEX focus)

But for MVP, 3 is enough to prove the system works.

---

**Total Races**: 3
**Files to Create**: 3 YAML files
**Estimated Time**: 30 minutes
**Status**: Ready for implementation
