# WarDome Races: Complete Data

## Overview

WarDome has **24 playable races**, each with unique stat distributions. All races are available from the start (remort_required: 0 for all).

**Source**: Extracted from `wardome_reference/wdii/src/race.c`

## Stat Distribution System

Each race has 6 base stats that affect gameplay:
- **STR** (Strength): Physical damage, carrying capacity
- **DEX** (Dexterity): Hit chance, armor class, dodge
- **CON** (Constitution): Hit points, stamina
- **INT** (Intelligence): Mana pool, magic power
- **WIS** (Wisdom): Mana regeneration, save bonuses
- **CHA** (Charisma): Shop prices, NPC reactions

**Total stat points per race**: 54-55 (balanced across all races)

## Complete Race List

### Race 1: Human (Hum)
```yaml
id: race-human
name: Human
abbr: Hum
description: |
  Humans are the most versatile and adaptable race. They have balanced
  stats across all attributes, making them suitable for any class.
stats:
  strength: 9
  dexterity: 9
  constitution: 9
  intelligence: 9
  wisdom: 9
  charisma: 10
size: medium
movement_speed: 30
remort_required: 0
special_abilities: []
```

### Race 2: Drow (Dro)
```yaml
id: race-drow
name: Drow
abbr: Dro
description: |
  Dark elves from the underdark, Drow excel in dexterity and wisdom
  but are physically weaker. Natural spellcasters and rogues.
stats:
  strength: 8
  dexterity: 13
  constitution: 8
  intelligence: 10
  wisdom: 13
  charisma: 8
size: medium
movement_speed: 30
remort_required: 0
special_abilities:
  - darkvision
```

### Race 3: Dwarf (Dwa)
```yaml
id: race-dwarf
name: Dwarf
abbr: Dwa
description: |
  Stout mountain folk with exceptional constitution. Natural warriors
  and craftsmen, dwarves are tough and resilient.
stats:
  strength: 9
  dexterity: 7
  constitution: 11
  intelligence: 9
  wisdom: 9
  charisma: 10
size: medium
movement_speed: 25
remort_required: 0
special_abilities:
  - poison_resist
```

### Race 4: Elf (Elf)
```yaml
id: race-elf
name: Elf
abbr: Elf
description: |
  Graceful forest dwellers with high dexterity and intelligence.
  Natural magic users and archers.
stats:
  strength: 7
  dexterity: 11
  constitution: 8
  intelligence: 11
  wisdom: 10
  charisma: 8
size: medium
movement_speed: 30
remort_required: 0
special_abilities:
  - low_light_vision
```

### Race 5: Gnome (Gno)
```yaml
id: race-gnome
name: Gnome
abbr: Gno
description: |
  Small, clever inventors with high intelligence and dexterity.
  Excellent illusionists and tinkerers.
stats:
  strength: 6
  dexterity: 11
  constitution: 9
  intelligence: 12
  wisdom: 9
  charisma: 8
size: small
movement_speed: 25
remort_required: 0
special_abilities:
  - small_size
```

### Race 6: Half-Elf (Hef)
```yaml
id: race-half-elf
name: Half-Elf
abbr: Hef
description: |
  Blend of human and elf heritage. Balanced stats with slight
  advantages in charisma and adaptability.
stats:
  strength: 8
  dexterity: 10
  constitution: 9
  intelligence: 10
  wisdom: 9
  charisma: 9
size: medium
movement_speed: 30
remort_required: 0
special_abilities: []
```

### Race 7: Halfling (Hal)
```yaml
id: race-halfling
name: Halfling
abbr: Hal
description: |
  Small, nimble folk with exceptional dexterity and luck.
  Natural rogues and scouts.
stats:
  strength: 6
  dexterity: 13
  constitution: 10
  intelligence: 9
  wisdom: 8
  charisma: 9
size: small
movement_speed: 25
remort_required: 0
special_abilities:
  - lucky
  - small_size
```

### Race 8: Half-Orc (Hor)
```yaml
id: race-half-orc
name: Half-Orc
abbr: Hor
description: |
  Powerful warriors with orcish blood. Exceptional strength and
  constitution, but lower intelligence.
stats:
  strength: 12
  dexterity: 9
  constitution: 11
  intelligence: 7
  wisdom: 8
  charisma: 8
size: medium
movement_speed: 30
remort_required: 0
special_abilities:
  - darkvision
```

### Race 9: Half-Ogre (Hog)
```yaml
id: race-half-ogre
name: Half-Ogre
abbr: Hog
description: |
  Massive and powerful, half-ogres are the strongest race but
  lack mental acuity. Devastating warriors.
stats:
  strength: 14
  dexterity: 7
  constitution: 12
  intelligence: 6
  wisdom: 7
  charisma: 6
size: large
movement_speed: 30
remort_required: 0
special_abilities:
  - large_size
```

### Race 10: Half-Giant (Hgi)
```yaml
id: race-half-giant
name: Half-Giant
abbr: Hgi
description: |
  Towering warriors with incredible strength and constitution.
  Natural tanks and bruisers.
stats:
  strength: 13
  dexterity: 7
  constitution: 13
  intelligence: 7
  wisdom: 8
  charisma: 7
size: large
movement_speed: 35
remort_required: 0
special_abilities:
  - large_size
```

### Race 11: Half-Troll (Htr)
```yaml
id: race-half-troll
name: Half-Troll
abbr: Htr
description: |
  Regenerative hybrids with troll blood. High constitution and
  natural healing abilities.
stats:
  strength: 11
  dexterity: 8
  constitution: 13
  intelligence: 7
  wisdom: 8
  charisma: 7
size: large
movement_speed: 30
remort_required: 0
special_abilities:
  - regeneration
```

### Race 12: Minotaur (Min)
```yaml
id: race-minotaur
name: Minotaur
abbr: Min
description: |
  Bull-headed warriors with exceptional strength. Natural maze
  navigation and charging abilities.
stats:
  strength: 13
  dexterity: 8
  constitution: 11
  intelligence: 7
  wisdom: 8
  charisma: 7
size: large
movement_speed: 30
remort_required: 0
special_abilities:
  - charge
  - maze_sense
```

### Race 13: Troll (Tro)
```yaml
id: race-troll
name: Troll
abbr: Tro
description: |
  Full-blooded trolls with incredible regeneration and constitution.
  Savage fighters with high health pools.
stats:
  strength: 12
  dexterity: 8
  constitution: 14
  intelligence: 6
  wisdom: 7
  charisma: 6
size: large
movement_speed: 30
remort_required: 0
special_abilities:
  - fast_regeneration
```

### Race 14: Ogre (Ogr)
```yaml
id: race-ogre
name: Ogre
abbr: Ogr
description: |
  Brutal giants with overwhelming strength. Dim-witted but
  devastating in combat.
stats:
  strength: 15
  dexterity: 6
  constitution: 12
  intelligence: 5
  wisdom: 6
  charisma: 5
size: large
movement_speed: 30
remort_required: 0
special_abilities:
  - large_size
  - crush
```

### Race 15: Orc (Orc)
```yaml
id: race-orc
name: Orc
abbr: Orc
description: |
  Savage warriors bred for battle. High strength and constitution,
  aggressive fighters.
stats:
  strength: 13
  dexterity: 9
  constitution: 11
  intelligence: 7
  wisdom: 7
  charisma: 7
size: medium
movement_speed: 30
remort_required: 0
special_abilities:
  - darkvision
  - rage
```

### Race 16: Goblin (Gob)
```yaml
id: race-goblin
name: Goblin
abbr: Gob
description: |
  Small, cunning creatures with high dexterity. Excellent scouts
  and ambushers.
stats:
  strength: 7
  dexterity: 13
  constitution: 9
  intelligence: 9
  wisdom: 7
  charisma: 6
size: small
movement_speed: 30
remort_required: 0
special_abilities:
  - small_size
  - darkvision
```

### Race 17: Hobgoblin (Hob)
```yaml
id: race-hobgoblin
name: Hobgoblin
abbr: Hob
description: |
  Disciplined warrior race, larger and smarter than goblins.
  Tactical fighters with balanced combat stats.
stats:
  strength: 11
  dexterity: 10
  constitution: 10
  intelligence: 9
  wisdom: 8
  charisma: 7
size: medium
movement_speed: 30
remort_required: 0
special_abilities:
  - darkvision
```

### Race 18: Giant (Gia)
```yaml
id: race-giant
name: Giant
abbr: Gia
description: |
  True giants of immense size and strength. The largest playable
  race with devastating physical power.
stats:
  strength: 16
  dexterity: 6
  constitution: 14
  intelligence: 6
  wisdom: 7
  charisma: 5
size: huge
movement_speed: 35
remort_required: 0
special_abilities:
  - huge_size
  - boulder_throw
```

### Race 19: Draconian (Dra)
```yaml
id: race-draconian
name: Draconian
abbr: Dra
description: |
  Dragon-blooded humanoids with balanced stats and innate magic.
  Breath weapons and scales provide natural armor.
stats:
  strength: 10
  dexterity: 9
  constitution: 10
  intelligence: 10
  wisdom: 10
  charisma: 9
size: medium
movement_speed: 30
remort_required: 0
special_abilities:
  - breath_weapon
  - natural_armor
```

### Race 20: Tiefling (Tie)
```yaml
id: race-tiefling
name: Tiefling
abbr: Tie
description: |
  Infernal bloodline grants intelligence and charisma. Natural
  sorcerers with demonic heritage.
stats:
  strength: 8
  dexterity: 9
  constitution: 8
  intelligence: 11
  wisdom: 9
  charisma: 11
size: medium
movement_speed: 30
remort_required: 0
special_abilities:
  - darkvision
  - fire_resist
```

### Race 21: Aasimar (Aas)
```yaml
id: race-aasimar
name: Aasimar
abbr: Aas
description: |
  Celestial bloodline with high wisdom and charisma. Natural
  clerics and paladins with divine heritage.
stats:
  strength: 9
  dexterity: 9
  constitution: 9
  intelligence: 9
  wisdom: 11
  charisma: 11
size: medium
movement_speed: 30
remort_required: 0
special_abilities:
  - light
  - damage_resist
```

### Race 22: Pixie (Pix)
```yaml
id: race-pixie
name: Pixie
abbr: Pix
description: |
  Tiny fey creatures with high dexterity and charisma. Natural
  illusionists and tricksters.
stats:
  strength: 4
  dexterity: 15
  constitution: 7
  intelligence: 10
  wisdom: 9
  charisma: 11
size: tiny
movement_speed: 20
remort_required: 0
special_abilities:
  - fly
  - tiny_size
  - invisibility
```

### Race 23: Centaur (Cen)
```yaml
id: race-centaur
name: Centaur
abbr: Cen
description: |
  Half-human, half-horse with high strength and constitution.
  Natural archers and cavalry.
stats:
  strength: 12
  dexterity: 9
  constitution: 11
  intelligence: 8
  wisdom: 9
  charisma: 7
size: large
movement_speed: 40
remort_required: 0
special_abilities:
  - fast_movement
  - trample
```

### Race 24: Duergar (Due)
```yaml
id: race-duergar
name: Duergar
abbr: Due
description: |
  Gray dwarves from the underdark with mental discipline. Balanced
  dwarven traits with psionic abilities.
stats:
  strength: 10
  dexterity: 8
  constitution: 11
  intelligence: 10
  wisdom: 10
  charisma: 7
size: medium
movement_speed: 25
remort_required: 0
special_abilities:
  - darkvision
  - enlarge
  - invisibility
```

## Race Stat Summary Table

| Race | STR | DEX | CON | INT | WIS | CHA | Total | Size |
|------|-----|-----|-----|-----|-----|-----|-------|------|
| Human | 9 | 9 | 9 | 9 | 9 | 10 | 55 | Medium |
| Drow | 8 | 13 | 8 | 10 | 13 | 8 | 60 | Medium |
| Dwarf | 9 | 7 | 11 | 9 | 9 | 10 | 55 | Medium |
| Elf | 7 | 11 | 8 | 11 | 10 | 8 | 55 | Medium |
| Gnome | 6 | 11 | 9 | 12 | 9 | 8 | 55 | Small |
| Half-Elf | 8 | 10 | 9 | 10 | 9 | 9 | 55 | Medium |
| Halfling | 6 | 13 | 10 | 9 | 8 | 9 | 55 | Small |
| Half-Orc | 12 | 9 | 11 | 7 | 8 | 8 | 55 | Medium |
| Half-Ogre | 14 | 7 | 12 | 6 | 7 | 6 | 52 | Large |
| Half-Giant | 13 | 7 | 13 | 7 | 8 | 7 | 55 | Large |
| Half-Troll | 11 | 8 | 13 | 7 | 8 | 7 | 54 | Large |
| Minotaur | 13 | 8 | 11 | 7 | 8 | 7 | 54 | Large |
| Troll | 12 | 8 | 14 | 6 | 7 | 6 | 53 | Large |
| Ogre | 15 | 6 | 12 | 5 | 6 | 5 | 49 | Large |
| Orc | 13 | 9 | 11 | 7 | 7 | 7 | 54 | Medium |
| Goblin | 7 | 13 | 9 | 9 | 7 | 6 | 51 | Small |
| Hobgoblin | 11 | 10 | 10 | 9 | 8 | 7 | 55 | Medium |
| Giant | 16 | 6 | 14 | 6 | 7 | 5 | 54 | Huge |
| Draconian | 10 | 9 | 10 | 10 | 10 | 9 | 58 | Medium |
| Tiefling | 8 | 9 | 8 | 11 | 9 | 11 | 56 | Medium |
| Aasimar | 9 | 9 | 9 | 9 | 11 | 11 | 58 | Medium |
| Pixie | 4 | 15 | 7 | 10 | 9 | 11 | 56 | Tiny |
| Centaur | 12 | 9 | 11 | 8 | 9 | 7 | 56 | Large |
| Duergar | 10 | 8 | 11 | 10 | 10 | 7 | 56 | Medium |

## Implementation Notes

### Remort Bonuses
All races gain +2 to all stats per remort (see SYSTEM_REMORT.md):
```typescript
const finalStats = {
  strength: race.stats.strength + (player.remorts * 2),
  dexterity: race.stats.dexterity + (player.remorts * 2),
  constitution: race.stats.constitution + (player.remorts * 2),
  intelligence: race.stats.intelligence + (player.remorts * 2),
  wisdom: race.stats.wisdom + (player.remorts * 2),
  charisma: race.stats.charisma + (player.remorts * 2),
};
```

### Size Categories
- **Tiny**: Pixie (extreme bonuses to AC, penalties to melee)
- **Small**: Gnome, Halfling, Goblin (bonuses to AC, penalties to reach)
- **Medium**: Most races (standard)
- **Large**: Half-Ogre, Half-Giant, Half-Troll, Minotaur, Troll, Ogre, Centaur (bonuses to damage, penalties to AC)
- **Huge**: Giant (massive bonuses to HP/damage, penalties to AC/dodge)

### Special Abilities
These are flavor/lore for now. Implementation can be added later:
- **darkvision**: See in darkness
- **regeneration**: Faster HP recovery
- **natural_armor**: AC bonus
- **breath_weapon**: Area damage ability
- **fly**: Movement in air rooms
- **etc**: See individual race definitions

## File Format

All races should be stored in `data/races/*.race.yaml` with this structure:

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
size: {tiny|small|medium|large|huge}
movement_speed: {number}
remort_required: 0
special_abilities:
  - {ability1}
  - {ability2}
```

## Zod Schema

See SYSTEM_RACE.md for the complete TypeScript implementation.

---

**Total Races**: 24
**Source**: `wardome_reference/wdii/src/race.c`
**Status**: Ready for implementation
