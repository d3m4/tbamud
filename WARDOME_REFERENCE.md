# WarDome MUD - Reference Analysis

**Source**: https://github.com/d3m4/wardome
**Local Clone**: `../wardome_reference/`
**Status**: Analyzed for Migration to TypeScript

---

## Overview

WarDome is a CircleMUD derivative with extensive customizations. This document extracts key content that will be recreated in the new TypeScript MUD engine.

---

## Races (24 Total)

### Starter Races (12)
| ID | Name | Abbr | STR | DEX | CON | INT | WIS | CHA | Description |
|----|------|------|-----|-----|-----|-----|-----|-----|-------------|
| 0  | Human | Hum | 9 | 9 | 9 | 9 | 9 | 10 | Balanced, no bonuses |
| 1  | Drow | Dro | 8 | 13 | 8 | 10 | 13 | 8 | Agile dark elves |
| 2  | Dwarf | Dwa | 9 | 7 | 11 | 9 | 9 | 10 | Hardy mountain folk |
| 3  | Elf | Elf | 9 | 13 | 8 | 10 | 10 | 12 | Graceful forest dwellers |
| 4  | Ogre | Ogr | 12 | 9 | 9 | 6 | 9 | 10 | Brute strength |
| 5  | Orc | Orc | 13 | 11 | 13 | 6 | 9 | 8 | Savage warriors |
| 6  | Troll | Tro | 11 | 11 | 13 | 7 | 7 | 8 | Regenerating beasts |
| 7  | Gith | Git | 9 | 9 | 7 | 12 | 9 | 8 | Psionic race |
| 8  | Gnome | Gno | 9 | 9 | 9 | 12 | 9 | 10 | Clever tinkerers |
| 9  | Lizardman | Liz | 12 | 12 | 10 | 7 | 8 | 8 | Reptilian warriors |
| 10 | Sea Elf | Sea | 9 | 9 | 8 | 11 | 12 | 14 | Aquatic elves |
| 11 | Gorak | Gor | 13 | 9 | 9 | 8 | 8 | 10 | Strong humanoids |

### Remort Races (12)
*Unlocked after remorting*

| ID | Name | Abbr | STR | DEX | CON | INT | WIS | CHA | Description |
|----|------|------|-----|-----|-----|-----|-----|-----|-------------|
| 12 | Dunedain | Dun | 11 | 9 | 9 | 9 | 11 | 10 | Noble humans |
| 13 | Ancient Drow | Anc | 8 | 15 | 8 | 10 | 15 | 8 | Superior drow |
| 14 | Naugrim | Nau | 11 | 7 | 13 | 9 | 9 | 10 | Ancient dwarves |
| 15 | High Elf | Hig | 9 | 14 | 8 | 10 | 12 | 14 | Noble elves |
| 16 | Hill Ogre | Hil | 14 | 10 | 10 | 6 | 9 | 10 | Massive ogres |
| 17 | BugBear | Bug | 14 | 13 | 14 | 6 | 9 | 8 | Goblin warriors |
| 18 | Cave Troll | Cav | 12 | 12 | 15 | 7 | 7 | 8 | Underground trolls |
| 19 | Lich | Lic | 9 | 9 | 9 | 14 | 9 | 8 | Undead spellcasters |
| 20 | Tinker | Tin | 9 | 9 | 11 | 12 | 11 | 10 | Master craftsmen |
| 21 | Draconian | Dra | 14 | 12 | 10 | 7 | 8 | 12 | Dragon-descended |
| 22 | High Sea Elf | Hse | 11 | 9 | 8 | 13 | 12 | 14 | Superior sea elves |
| 23 | Archons | Arc | 13 | 11 | 9 | 10 | 8 | 10 | Celestial beings |

### Race System Features
- **Starter Races**: Available at character creation
- **Remort Races**: Unlocked after first remort
- **Stat Bonuses**: Each race has unique stat distribution
- **Racial Traits**: System supports traits (not fully implemented in code)

---

## Spells (~150+ Total)

### Core Spells (First 50)
| ID | Spell Name | Type | Description |
|----|------------|------|-------------|
| 0 | RESERVED | - | Skill zero reserved |
| 1 | Armor | Defensive | Increases AC |
| 2 | Teleport | Utility | Random teleport |
| 3 | Bless | Buff | Blessing bonus |
| 4 | Blindness | Debuff | Blinds target |
| 5 | Burning Hands | Offensive | Fire damage |
| 6 | Call Lightning | Offensive | Lightning damage |
| 7 | Charm | Control | Charms NPC |
| 8 | Chill Touch | Offensive | Cold damage |
| 9 | Clone | Utility | Creates clone |
| 10 | Color Spray | Offensive | Confusion |
| 11 | Control Weather | Utility | Changes weather |
| 12 | Create Food | Utility | Creates food |
| 13 | Create Water | Utility | Fills containers |
| 14 | Cure Blind | Healing | Removes blindness |
| 15 | Cure Critic | Healing | Major healing |
| 16 | Cure Light | Healing | Minor healing |
| 17 | Curse | Debuff | Curses target |
| 18 | Detect Align | Detection | See alignment |
| 19 | Detect Invis | Detection | See invisible |
| 20 | Detect Magic | Detection | See magical auras |
| 21 | Detect Poison | Detection | Detect poison |
| 22 | Dispel Evil | Offensive | Damages evil |
| 23 | Earthquake | Offensive | Area damage |
| 24 | Enchant Weapon | Utility | Enchants weapons |
| 25 | Energy Drain | Offensive | Drains energy |
| 26 | Fireball | Offensive | Fire explosion |
| 27 | Harm | Offensive | Major damage |
| 28 | Heal | Healing | Major healing |
| 29 | Invisible | Utility | Turns invisible |
| 30 | Lightning Bolt | Offensive | Lightning strike |
| 31 | Locate Object | Utility | Finds objects |
| 32 | Magic Missile | Offensive | Magic damage |
| 33 | Poison | Debuff | Poisons target |
| 34 | Prot From Evil | Defensive | Protection |
| 35 | Remove Curse | Utility | Removes curse |
| 36 | Sanctuary | Defensive | Strong protection |
| 37 | Shocking Grasp | Offensive | Electric touch |
| 38 | Sleep | Control | Puts to sleep |
| 39 | Strength | Buff | Increases STR |
| 40 | Summon | Utility | Summons player |
| 41 | Ventriloquate | Utility | Throws voice |
| 42 | Word of Recall | Utility | Recalls to temple |
| 43 | Remove Poison | Healing | Cures poison |
| 44 | Sense Life | Detection | Senses living |
| 45 | Animate Dead | Utility | Creates undead |
| 46 | Dispel Good | Offensive | Damages good |
| 47 | Group Armor | Buff | Group AC buff |
| 48 | Group Heal | Healing | Group healing |
| 49 | Group Recall | Utility | Group recall |

### Custom WarDome Spells (Examples)
- **Death Scythe**: Summons magical weapon (level-scaled damage)
- **Simulacrum**: Creates a weaker copy of caster
- **Peace**: Stops all combat in room
- **Mana Sword**: Converts staff to sword
- **Call Night**: Changes time to night
- **Call Daylight**: Changes time to day
- **Storm Sky**: Creates storm weather
- **Fear**: Area fear effect, causes flee
- **Astral Projection**: Teleport to another player
- **Farsight**: See what another player sees
- **Oghma**: Enhanced identify with damage calc
- **Rigid Thinking**: Mass charm spell

### Spell System Mechanics
- **Mana Cost**: Based on spell level and caster level
- **Saving Throws**: PARA, SPELL, ROD, BREATH, PETRI
- **Spell Levels**: 1-50+
- **Remort Scaling**: Damage scales with remorts
- **Affects**: Temporary buffs/debuffs with duration
- **Zone Restrictions**: NORECALL, NOSUMMON, CLOSED zones
- **Room Restrictions**: ARENA, PRIVATE, DEATH, NOMAGIC rooms

---

## Skills (~90+ Total)

### Combat Skills
| ID | Skill Name | Type | Description |
|----|------------|------|-------------|
| 301 | Backstab | Combat | Surprise attack from behind |
| 302 | Bash | Combat | Shield bash to stun |
| 304 | Kick | Combat | Kick attack |
| 306 | Stroke | Combat | Precise strike |
| 307 | Rescue | Combat | Take hits for ally |
| 311 | Combo | Combat | Multi-hit attack |
| 312 | Shield Block | Defensive | Block with shield |
| 317 | Critical Attack | Combat | Critical hit chance |
| 318 | Second Attack | Combat | 2nd attack per round |
| 319 | Third Attack | Combat | 3rd attack per round |
| 320 | Fourth Attack | Combat | 4th attack per round |
| 323 | Hand Damage | Combat | Unarmed combat |
| 326 | Circle Around | Combat | Flanking attack |
| 327 | Second Stab | Combat | 2nd backstab |
| 328 | Parry | Defensive | Parry attacks |
| 329 | Dodge | Defensive | Dodge attacks |
| 330 | Tumble | Defensive | Acrobatic dodge |
| 341 | Thrash | Combat | Wild attack |
| 343 | Blast | Combat | Explosive strike |
| 346 | Disarm | Combat | Disarm opponent |
| 347 | Berzerk | Combat | Berserk rage |
| 349 | Headbash | Combat | Headbutt attack |
| 350 | Escape | Utility | Escape combat |

### Stealth Skills
| ID | Skill Name | Type | Description |
|----|------------|------|-------------|
| 303 | Hide | Stealth | Hide from view |
| 308 | Sneak | Stealth | Move silently |
| 309 | Steal | Stealth | Steal items |
| 316 | Spy | Stealth | Spy on others |
| 337 | Peek | Stealth | Peek at inventory |

### Utility Skills
| ID | Skill Name | Type | Description |
|----|------------|------|-------------|
| 305 | Pick Lock | Utility | Open locked doors |
| 310 | Track | Utility | Track players |
| 313 | Swim | Utility | Swim in water |
| 314 | Vitalize Health | Utility | HP regeneration |
| 315 | Vitalize Mana | Utility | Mana regeneration |
| 321 | Scan | Utility | Scan adjacent rooms |
| 348 | First Aid | Utility | Heal wounds |

### Weapon Expertise Skills
| ID | Skill Name | Type | Description |
|----|------------|------|-------------|
| 322 | Sabre | Weapon | Sabre expertise |
| 331 | Hit | Weapon | Basic hit |
| 332 | Bludgeon (Expert) | Weapon | Expert bludgeoning |
| 333 | Slash (Expert) | Weapon | Expert slashing |
| 334 | Slash | Weapon | Slashing weapons |
| 335 | Pierce (Expert) | Weapon | Expert piercing |
| 336 | Bludgeon | Weapon | Bludgeoning weapons |
| 342 | Pierce | Weapon | Piercing weapons |
| 344 | Punch | Weapon | Punching |
| 345 | Stab | Weapon | Stabbing |

### Combat Styles
| ID | Skill Name | Type | Description |
|----|------------|------|-------------|
| 338 | Style: Savage | Style | Aggressive fighting |
| 339 | Style: Aiming | Style | Precise targeting |
| 340 | Style: Battlecasting | Style | Combat spellcasting |

### Skill System Mechanics
- **Skill Levels**: 0-100 proficiency
- **Improvement**: Skills improve with use
- **Practice**: Can practice with trainers
- **Class Restrictions**: Some skills are class-specific
- **Multiple Attacks**: 2nd, 3rd, 4th attack skills
- **Remort Bonuses**: Some skills scale with remorts

---

## Remorting System

### Key Mechanics (From Code Analysis)

```c
// From spells.c - spell_identify function
sprintf(buf + strlen(buf), "Level: %d, Remort: %d, Hit: %d, Mana: %d, Move: %d\r\n",
        GET_LEVEL(victim), GET_REMORT(victim), GET_HIT(victim), GET_MANA(victim), GET_MOVE(victim));

// From spells.c - death_scythe spell
GET_OBJ_VAL(obj, 2) = (GET_LEVEL(ch) + (GET_REMORT(ch) * 7));

// From spells.c - charm spell check
else if (AFF_FLAGGED(victim, AFF_CHARM) || level < GET_LEVEL(victim) || GET_REMORT(ch) < GET_REMORT(victim))
    send_to_char("You fail.\r\n", ch);
```

### Observed Patterns
1. **Remort Count**: Players have `GET_REMORT(ch)` value
2. **Power Scaling**: Remorts add to damage (e.g., +7 per remort for Death Scythe)
3. **Charm Resistance**: Higher remort = harder to charm
4. **Level System**: Appears to be level 1-50 per remort cycle
5. **Object Level**: Items can have remort requirements

### Recommended TypeScript Implementation

```typescript
interface RemortBenefits {
  // Per remort bonuses
  hp: number;              // +100 HP per remort
  mana: number;            // +50 mana per remort
  moves: number;           // +50 moves per remort

  stats: {
    strength: number;      // +2 per remort
    dexterity: number;     // +2 per remort
    constitution: number;  // +2 per remort
    intelligence: number;  // +2 per remort
    wisdom: number;        // +2 per remort
    charisma: number;      // +2 per remort
  };

  combat: {
    damageBonus: number;   // +5% damage per remort
    hitBonus: number;      // +1 hit per remort
    hpRegen: number;       // +2% regen per remort
  };

  magic: {
    spellPower: number;    // +3% spell damage per remort
    manaRegen: number;     // +2% regen per remort
  };
}

// Unlimited remorts
maxRemorts: null  // No limit!
```

---

## World/Area Format

### Room File Format (.wld)
```
#<vnum>
<room name>~
<room description>~
<zone> <room flags> <sector type>
[D<direction>
<door description>~
<keywords>~
<door flags> <key vnum> <to room>]
S
```

### Example Room (from 0.wld)
```
#0
The Void~
   You don't think that you are not floating in nothing.  You can see
a strange portal located above you.
~
0 d 1
D4
The Temple of Midgaard floats above you.
~
~
0 -1 3001
S
```

### Room Components
- **Vnum**: Unique room number
- **Zone**: Zone number (0-999+)
- **Flags**: Room flags (d = dark, j = ?, etc.)
- **Sector**: Terrain type (0 = inside, 1 = city, etc.)
- **Exits**: Up to 10 directions (N, E, S, W, UP, DOWN, NW, NE, SE, SW)
- **Doors**: Optional doors with locks/keys

### Zone Files Found
```bash
$ ls ../wardome_reference/wdii/lib/world/wld | wc -l
```
Multiple zone files (0.wld, 12.wld, 15.wld, etc.)

---

## Combat System

### Damage Calculation (from spells.c - spell_oghma)
```c
dam = GET_DAMROLL(victim) * 0.8;

if (wielded && GET_OBJ_TYPE(wielded) == ITEM_WEAPON) {
  dam += ((dice(GET_OBJ_VAL(wielded, 1), GET_OBJ_VAL(wielded, 2))*GET_OBJ_COND(wielded))/100);
} else {
  if (IS_NPC(victim)) {
    dam += victim->mob_specials.damnodice *
    (victim->mob_specials.damsizedice+1) * 0.5 ;
  } else {
    dam += number(GET_LEVEL(victim) / 40, GET_LEVEL(victim) / 20);
  }
}

if(!IS_NPC(victim)){
   if (!wielded && GET_SKILL(victim, SKILL_HAND_DAMAGE)){
      dam += 1 + (SKILL_HAND_DAMAGE / 50);
   }
}

dam = dam * (1+ ((float)GET_STR(ch) /100)) ;
```

### Combat Features
- **Base Damage**: DAMROLL * 0.8
- **Weapon Damage**: XdY dice from weapon
- **Weapon Condition**: Affects damage (0-100%)
- **Unarmed Combat**: Hand Damage skill adds damage
- **Strength Bonus**: STR adds damage multiplier
- **Multiple Attacks**: 2nd, 3rd, 4th attack skills
- **Attack Types**: Backstab, Circle, Combo, etc.

---

## Key Systems to Implement

### 1. Race System
✅ **24 races total**
- 12 starter races
- 12 remort races
- Stat bonuses per race
- Future: Racial abilities/traits

### 2. Spell System
✅ **150+ spells**
- Offensive, defensive, utility, healing
- Mana costs
- Saving throws
- Area effects
- Remort scaling
- Custom WarDome spells

### 3. Skill System
✅ **90+ skills**
- Combat skills (backstab, bash, kick, etc.)
- Weapon expertise (slash, pierce, bludgeon)
- Stealth skills (hide, sneak, steal)
- Utility skills (track, swim, first aid)
- Combat styles
- 0-100 proficiency system

### 4. Remorting
✅ **Unlimited remorts**
- Stats scale per remort (+2 each)
- HP/Mana/Moves increase
- Damage bonus per remort
- Unlock remort races
- No hard cap

### 5. Combat System
✅ **Complex combat**
- Damage calculation with multiple factors
- Multiple attacks per round
- Weapon expertise
- Critical hits
- Combat styles

### 6. World/Areas
✅ **Zone-based world**
- .wld room files
- .mob NPC files
- .obj item files
- .zon zone reset files
- Zone flags (NORECALL, NOSUMMON, etc.)

---

## Migration Strategy

### Phase 1: Core Content (Weeks 1-4)
1. **Define all 24 races** in YAML
2. **Define 50 core spells** in YAML (most common)
3. **Define 30 core skills** in YAML (most used)
4. **Create 1 starter zone** in YAML

### Phase 2: Extended Content (Weeks 5-8)
1. **Add remaining spells** (~100 more)
2. **Add remaining skills** (~60 more)
3. **Add 3-5 more zones**
4. **Implement remorting mechanics**

### Phase 3: Advanced Features (Weeks 9-12)
1. **Custom WarDome spells** (Death Scythe, Peace, etc.)
2. **Combat styles**
3. **Multiple attack system**
4. **Zone restrictions**

---

## Content Creation Templates

### Race Template (YAML)
```yaml
id: race-human
name: Human
abbr: Hum
stats:
  strength: 9
  dexterity: 9
  constitution: 9
  intelligence: 9
  wisdom: 9
  charisma: 10
size: medium
remort_required: false
traits: []
```

### Spell Template (YAML)
```yaml
id: spell-fireball
name: Fireball
type: offensive
level: 15
mana_cost: 35
cast_time: 2.0
target: enemy
damage_formula: "8d6 + level"
saving_throw: reflex
save_reduces: half
messages:
  cast_self: "You hurl a massive fireball!"
  cast_room: "$n hurls a massive fireball!"
  hit: "The fireball ENGULFS $N!"
```

### Skill Template (YAML)
```yaml
id: skill-backstab
name: Backstab
type: combat
energy_cost: 20
target: enemy
damage_multiplier: 3.0
requirements:
  - wielding_pierce_weapon
  - target_not_fighting
  - behind_target
improvement:
  base_chance: 0.05
  max: 95
messages:
  success: "You viciously BACKSTAB $N!"
  fail: "You botch your backstab!"
```

---

## Next Steps

1. ✅ **Reference cloned** - `../wardome_reference/`
2. **Review this document** - Confirm content accuracy
3. **Prioritize content** - Which spells/skills/races first?
4. **Start YAML definitions** - Begin creating content files
5. **Build system to load them** - TypeScript loaders

---

## Questions for Content Migration

1. **Spells**: Start with 50 core spells or all 150+?
2. **Skills**: Which skills are most critical for gameplay?
3. **Races**: All 24 races from day 1, or add remort races later?
4. **Custom Spells**: Keep WarDome-specific spells (Death Scythe, Peace, etc.)?
5. **Combat System**: Exact damage formula or simplified?
6. **Remorting**: Confirm unlimited remorts with +2 stats per remort?

---

**Status**: Reference document complete. Ready for V3 plan finalization.
