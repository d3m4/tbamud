# WarDome MVP: Spells (15 Total)

## Overview

The MVP includes **15 essential spells** covering damage, healing, buffs, and utility. These spells demonstrate all core spell mechanics without overwhelming players.

## Spell Categories

- **Damage (5 spells)**: Offensive magic for combat
- **Healing (5 spells)**: HP restoration and protective buffs
- **Utility (5 spells)**: Detection, movement, and convenience

## Damage Spells (5 total)

### 1. Magic Missile
```yaml
id: spell-magic-missile
name: Magic Missile
school: evocation
element: force
type: offensive
level: 1
mana_cost: 10
cast_time: 1.0
targeting:
  type: enemy
  range: room
  never_miss: true
effects:
  - type: damage
    element: force
    formula: "2d4 + (level / 2)"
    save: none
messages:
  cast_self: "Missiles of magic shoot from your fingers at $N!"
  cast_room: "$n shoots magic missiles at $N!"
  hit_target: "Magic missiles SLAM into you!"
  hit_room: "Magic missiles SLAM into $N!"
requirements:
  min_level: 1
restrictions:
  - nomagic_room
```

**Why include**: Never-miss starter spell, teaches basic casting.

### 2. Burning Hands
```yaml
id: spell-burning-hands
name: Burning Hands
school: evocation
element: fire
type: offensive
level: 3
mana_cost: 15
cast_time: 1.0
targeting:
  type: enemy
  range: touch
effects:
  - type: damage
    element: fire
    formula: "3d6 + level"
    save: reflex
    save_reduces: half
messages:
  cast_self: "Flames shoot from your hands at $N!"
  cast_room: "Flames shoot from $n's hands at $N!"
  hit_target: "Burning hands sear your flesh!"
  hit_room: "Burning hands sear $N!"
requirements:
  min_level: 3
restrictions:
  - nomagic_room
```

**Why include**: Touch-range spell, shows saving throws.

### 3. Chill Touch
```yaml
id: spell-chill-touch
name: Chill Touch
school: evocation
element: cold
type: offensive
level: 3
mana_cost: 15
cast_time: 1.0
targeting:
  type: enemy
  range: touch
effects:
  - type: damage
    element: cold
    formula: "3d6 + level"
    save: fortitude
    save_reduces: half
  - type: apply_affect
    affect: strength_drain
    duration: 5
    modifier: -1
messages:
  cast_self: "You touch $N with icy fingers!"
  cast_room: "$n touches $N with icy fingers!"
  hit_target: "Freezing cold saps your strength!"
  hit_room: "Freezing cold saps $N's strength!"
requirements:
  min_level: 3
restrictions:
  - nomagic_room
```

**Why include**: Shows spell effects beyond damage (STR drain).

### 4. Lightning Bolt
```yaml
id: spell-lightning-bolt
name: Lightning Bolt
school: evocation
element: lightning
type: offensive
level: 9
mana_cost: 25
cast_time: 1.5
targeting:
  type: enemy
  range: room
effects:
  - type: damage
    element: lightning
    formula: "6d6 + level"
    save: reflex
    save_reduces: half
messages:
  cast_self: "You channel a lightning bolt at $N!"
  cast_room: "$n channels a lightning bolt at $N!"
  hit_target: "Lightning STRIKES you!"
  hit_room: "Lightning STRIKES $N!"
requirements:
  min_level: 9
restrictions:
  - nomagic_room
```

**Why include**: Mid-level damage spell.

### 5. Fireball
```yaml
id: spell-fireball
name: Fireball
school: evocation
element: fire
type: offensive
level: 15
mana_cost: 35
cast_time: 2.0
targeting:
  type: enemy
  range: room
effects:
  - type: damage
    element: fire
    formula: "8d6 + level"
    save: reflex
    save_reduces: half
messages:
  cast_self: "You hurl a massive fireball at $N!"
  cast_room: "$n hurls a massive fireball at $N!"
  hit_target: "The fireball ENGULFS you!"
  hit_room: "The fireball ENGULFS $N!"
requirements:
  min_level: 15
  min_int: 14
restrictions:
  - nomagic_room
```

**Why include**: Iconic high-damage spell.

## Healing Spells (5 total)

### 6. Cure Light Wounds
```yaml
id: spell-cure-light
name: Cure Light Wounds
school: healing
type: healing
level: 1
mana_cost: 10
cast_time: 1.0
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: heal
    formula: "1d8 + level"
messages:
  cast_self: "You lay hands on $N."
  cast_room: "$n lays hands on $N."
  heal_target: "You feel better!"
  heal_room: "$N looks healthier."
requirements:
  min_level: 1
restrictions:
  - nomagic_room
```

**Why include**: Essential starter healing spell.

### 7. Cure Critical Wounds
```yaml
id: spell-cure-critic
name: Cure Critical Wounds
school: healing
type: healing
level: 12
mana_cost: 30
cast_time: 1.5
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: heal
    formula: "4d8 + level"
messages:
  cast_self: "You lay hands on $N."
  cast_room: "$n lays hands on $N."
  heal_target: "You feel much better!"
  heal_room: "$N looks much healthier."
requirements:
  min_level: 12
restrictions:
  - nomagic_room
```

**Why include**: Stronger healing for mid-level players.

### 8. Armor
```yaml
id: spell-armor
name: Armor
school: abjuration
type: defensive
level: 1
mana_cost: 10
cast_time: 1.0
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: apply_affect
    affect: armor
    duration: 24
    modifier: -20
    applies_to: ac
messages:
  cast_self: "Magical armor forms around $N!"
  cast_room: "Magical armor forms around $N!"
  wear_off: "Your magical armor fades."
requirements:
  min_level: 1
restrictions:
  - nomagic_room
```

**Why include**: Essential AC buff, shows duration-based effects.

### 9. Bless
```yaml
id: spell-bless
name: Bless
school: enchantment
type: buff
level: 3
mana_cost: 15
cast_time: 1.0
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: apply_affect
    affect: bless
    duration: 24
    modifier: 1
    applies_to: hitroll
  - type: apply_affect
    affect: bless
    duration: 24
    modifier: 1
    applies_to: saving_throws
messages:
  cast_self: "$N is blessed!"
  cast_room: "$N is blessed!"
  wear_off: "You feel less righteous."
requirements:
  min_level: 3
restrictions:
  - nomagic_room
```

**Why include**: Multi-stat buff, common in MUDs.

### 10. Sanctuary
```yaml
id: spell-sanctuary
name: Sanctuary
school: abjuration
type: defensive
level: 18
mana_cost: 60
cast_time: 2.0
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: apply_affect
    affect: sanctuary
    duration: 12
    modifier: 0.5
    applies_to: damage_taken
messages:
  cast_self: "A white aura surrounds $N!"
  cast_room: "A white aura surrounds $N!"
  wear_off: "The white aura around you fades."
requirements:
  min_level: 18
restrictions:
  - nomagic_room
```

**Why include**: Powerful defensive buff (50% damage reduction).

## Utility Spells (5 total)

### 11. Detect Magic
```yaml
id: spell-detect-magic
name: Detect Magic
school: divination
type: detection
level: 2
mana_cost: 10
cast_time: 1.0
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: apply_affect
    affect: detect_magic
    duration: 12
messages:
  cast_self: "Your eyes glow briefly."
  cast_room: "$n's eyes glow briefly."
  wear_off: "You can no longer detect magic."
requirements:
  min_level: 2
restrictions:
  - nomagic_room
```

**Why include**: Detection spell, useful for finding magic items.

### 12. Detect Invisible
```yaml
id: spell-detect-invis
name: Detect Invisible
school: divination
type: detection
level: 4
mana_cost: 15
cast_time: 1.0
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: apply_affect
    affect: detect_invis
    duration: 12
messages:
  cast_self: "Your eyes tingle."
  cast_room: "$n's eyes tingle."
  wear_off: "You can no longer see invisible."
requirements:
  min_level: 4
restrictions:
  - nomagic_room
```

**Why include**: Essential for seeing invisible NPCs/players.

### 13. Invisible
```yaml
id: spell-invisible
name: Invisibility
school: transmutation
type: utility
level: 6
mana_cost: 25
cast_time: 1.5
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: apply_affect
    affect: invisible
    duration: 12
messages:
  cast_self: "$N vanishes!"
  cast_room: "$N vanishes!"
  wear_off: "You fade back into visibility."
requirements:
  min_level: 6
restrictions:
  - nomagic_room
```

**Why include**: Stealth via magic, pairs with Detect Invisible.

### 14. Create Food
```yaml
id: spell-create-food
name: Create Food
school: conjuration
type: utility
level: 2
mana_cost: 10
cast_time: 1.0
targeting:
  type: none
  range: self
effects:
  - type: create_object
    object_type: food
    object_template:
      name: "mushroom"
      short: "a magic mushroom"
      long: "A magic mushroom is here."
      nutrition: 24
messages:
  cast_self: "A magic mushroom suddenly appears!"
  cast_room: "A magic mushroom suddenly appears!"
requirements:
  min_level: 2
restrictions:
  - nomagic_room
```

**Why include**: Shows object creation, useful for survival.

### 15. Word of Recall
```yaml
id: spell-word-of-recall
name: Word of Recall
school: transmutation
type: utility
level: 8
mana_cost: 30
cast_time: 1.5
targeting:
  type: self
  range: self
effects:
  - type: teleport_self
    destination: recall_point
messages:
  cast_self: "You recall to safety!"
  cast_room: "$n disappears in a flash of light!"
  arrival: "$n appears in a flash of light!"
requirements:
  min_level: 8
restrictions:
  - norecall_zone
  - arena_room
  - fighting
  - nomagic_room
```

**Why include**: Emergency escape, teaches teleport mechanics.

## Spell Summary Table

| # | Spell | Level | Mana | Type | Purpose |
|---|-------|-------|------|------|---------|
| 1 | Magic Missile | 1 | 10 | Damage | Never-miss starter |
| 2 | Burning Hands | 3 | 15 | Damage | Touch-range fire |
| 3 | Chill Touch | 3 | 15 | Damage | Cold + STR drain |
| 4 | Lightning Bolt | 9 | 25 | Damage | Mid-level damage |
| 5 | Fireball | 15 | 35 | Damage | High-level damage |
| 6 | Cure Light | 1 | 10 | Healing | Starter heal |
| 7 | Cure Critical | 12 | 30 | Healing | Strong heal |
| 8 | Armor | 1 | 10 | Buff | AC bonus |
| 9 | Bless | 3 | 15 | Buff | Hitroll bonus |
| 10 | Sanctuary | 18 | 60 | Buff | Damage reduction |
| 11 | Detect Magic | 2 | 10 | Detection | See magic |
| 12 | Detect Invisible | 4 | 15 | Detection | See invisible |
| 13 | Invisible | 6 | 25 | Utility | Become invisible |
| 14 | Create Food | 2 | 10 | Utility | Create food |
| 15 | Word of Recall | 8 | 30 | Utility | Teleport to safety |

## Spell Mechanics

### Spell Levels
- **1-5**: Low-level (accessible early)
- **6-12**: Mid-level (requires some progression)
- **13-20**: High-level (powerful spells)

### Mana Costs
- **10-15**: Low cost (can cast frequently)
- **25-35**: Medium cost (need to manage mana)
- **60+**: High cost (use sparingly)

### Cast Times
- **1.0s**: Instant (fast spells)
- **1.5-2.0s**: Normal (most spells)
- **3.0s+**: Slow (powerful spells - not in MVP)

### Damage Formula
```typescript
// Example: Fireball = "8d6 + level"
function calculateSpellDamage(formula: string, level: number): number {
  // Parse "8d6 + level"
  const damage = rollDice(8, 6) + level;
  return damage;
}
```

### Saving Throws
- **Reflex**: Dodge-based (DEX)
- **Fortitude**: Endurance-based (CON)
- **Will**: Mental-based (WIS)

If save succeeds and `save_reduces: half`, damage is halved.

### Duration
- **12**: 12 ticks = ~6 minutes (detection spells)
- **24**: 24 ticks = ~12 minutes (buffs)
- **-1**: Permanent until removed

## File Format

All spells in `data/spells/*.spell.yaml`:

```yaml
id: spell-{spell-name}
name: {Display Name}
school: {evocation|healing|abjuration|etc}
element: {fire|cold|force|etc}
type: {offensive|healing|defensive|buff|detection|utility}
level: {number}
mana_cost: {number}
cast_time: {number}
targeting:
  type: {self|friendly|enemy|none}
  range: {self|touch|room}
  self_cast: {boolean}
effects:
  - type: {damage|heal|apply_affect|create_object|teleport_self}
    # Effect-specific properties
messages:
  cast_self: string
  cast_room: string
  hit_target: string
  hit_room: string
requirements:
  min_level: number
  min_int: number
restrictions:
  - nomagic_room
  - fighting
  - etc
```

## Zod Schema

```typescript
import { z } from 'zod';

const SpellEffectSchema = z.discriminatedUnion('type', [
  z.object({
    type: z.literal('damage'),
    element: z.string(),
    formula: z.string(),
    save: z.enum(['none', 'reflex', 'fortitude', 'will']).optional(),
    save_reduces: z.enum(['none', 'half', 'negate']).optional(),
  }),
  z.object({
    type: z.literal('heal'),
    formula: z.string(),
  }),
  z.object({
    type: z.literal('apply_affect'),
    affect: z.string(),
    duration: z.number(),
    modifier: z.number().optional(),
    applies_to: z.string().optional(),
  }),
  // ... other effect types
]);

const SpellSchema = z.object({
  id: z.string().regex(/^spell-[a-z-]+$/),
  name: z.string(),
  school: z.string(),
  type: z.string(),
  level: z.number().min(1).max(50),
  mana_cost: z.number().min(0),
  cast_time: z.number().min(0),
  targeting: z.object({
    type: z.enum(['self', 'friendly', 'enemy', 'none']),
    range: z.enum(['self', 'touch', 'room']),
    self_cast: z.boolean().optional(),
  }),
  effects: z.array(SpellEffectSchema),
  messages: z.object({
    cast_self: z.string(),
    cast_room: z.string(),
    hit_target: z.string().optional(),
    hit_room: z.string().optional(),
  }),
  requirements: z.object({
    min_level: z.number(),
    min_int: z.number().optional(),
  }).optional(),
  restrictions: z.array(z.string()).optional(),
});

export type SpellDefinition = z.infer<typeof SpellSchema>;
```

## Why These 15 Spells?

### Coverage
- ✅ Damage spells (multiple elements)
- ✅ Healing spells (weak and strong)
- ✅ Buffs (AC, hitroll, damage reduction)
- ✅ Detection spells
- ✅ Utility spells (food, teleport, invisibility)

### Teaching
- ✅ Never-miss mechanics (Magic Missile)
- ✅ Saving throws (Fireball, Lightning Bolt)
- ✅ Touch vs room range
- ✅ Duration-based effects
- ✅ Multi-stat affects (Bless)
- ✅ Object creation (Create Food)
- ✅ Teleportation (Word of Recall)

### Balance
- ✅ Level 1 spells for new players
- ✅ Level 3-9 for progression
- ✅ Level 12-18 for endgame
- ✅ Mana costs scale with power

## Expansion Plan (After MVP)

Next spells to add:
1. Strength (buff STR)
2. Detect Alignment (see good/evil)
3. Curse (debuff)
4. Blindness (debuff)
5. Dispel Magic (remove buffs)

---

**Total Spells**: 15
**Files to Create**: 15 YAML files
**Estimated Time**: 2 hours
**Status**: Ready for implementation
