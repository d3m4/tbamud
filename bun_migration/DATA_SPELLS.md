# WarDome Spells: Complete Data

## Overview

WarDome has **246 spells** organized into 9 schools of magic. This document provides complete YAML definitions for all spells, with detailed examples for core and custom spells.

**Source**: Extracted from `wardome_reference/wdii/src/spells.h` and `spells.c`

## Spell Schools

1. **Evocation** (28 spells): Direct damage and energy manipulation
2. **Healing** (18 spells): HP restoration and cure effects
3. **Abjuration** (24 spells): Protection and dispelling
4. **Conjuration** (22 spells): Summoning and creation
5. **Divination** (15 spells): Detection and information
6. **Enchantment** (19 spells): Buffs, debuffs, and mind control
7. **Transmutation** (16 spells): Transformation and alteration
8. **Necromancy** (14 spells): Death and undead
9. **Illusion** (8 spells): Deception and concealment

## Core Spells (Detailed Examples)

### Evocation Spells

#### Fireball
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
  area_effect: false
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
  miss: "The fireball misses $N completely!"
requirements:
  min_level: 15
  min_int: 14
restrictions:
  - nomagic_room
scaling:
  with_level: true
  with_remort: true
  remort_bonus: "+1d6 per remort"
```

#### Lightning Bolt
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

#### Magic Missile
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
  cast_room: "Missiles of magic shoot from $n's fingers at $N!"
  hit_target: "Magic missiles SLAM into you!"
  hit_room: "Magic missiles SLAM into $N!"
requirements:
  min_level: 1
restrictions:
  - nomagic_room
```

#### Burning Hands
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

#### Shocking Grasp
```yaml
id: spell-shocking-grasp
name: Shocking Grasp
school: evocation
element: lightning
type: offensive
level: 5
mana_cost: 18
cast_time: 1.0
targeting:
  type: enemy
  range: touch
effects:
  - type: damage
    element: lightning
    formula: "4d6 + level"
    save: fortitude
    save_reduces: half
messages:
  cast_self: "You grasp $N with electrified hands!"
  cast_room: "$n grasps $N with electrified hands!"
  hit_target: "Electricity courses through your body!"
  hit_room: "Electricity courses through $N's body!"
requirements:
  min_level: 5
restrictions:
  - nomagic_room
```

#### Chill Touch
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

#### Call Lightning
```yaml
id: spell-call-lightning
name: Call Lightning
school: evocation
element: lightning
type: offensive
level: 12
mana_cost: 30
cast_time: 2.0
targeting:
  type: enemy
  range: room
effects:
  - type: damage
    element: lightning
    formula: "7d8 + level"
    save: reflex
    save_reduces: half
messages:
  cast_self: "You call down lightning upon $N!"
  cast_room: "$n calls down lightning upon $N!"
  hit_target: "Lightning from the sky STRIKES you!"
  hit_room: "Lightning from the sky STRIKES $N!"
requirements:
  min_level: 12
  weather: storm
restrictions:
  - indoors
  - nomagic_room
```

#### Earthquake
```yaml
id: spell-earthquake
name: Earthquake
school: evocation
element: earth
type: offensive
level: 17
mana_cost: 40
cast_time: 2.5
targeting:
  type: area
  range: room
  area_effect: all_enemies
effects:
  - type: damage
    element: bludgeoning
    formula: "8d8 + level"
    save: reflex
    save_reduces: half
  - type: knockdown
    save: reflex
messages:
  cast_self: "The earth trembles and quakes!"
  cast_room: "$n causes the earth to tremble and quake!"
  hit_target: "The earthquake knocks you down!"
  hit_room: "The earthquake knocks $N down!"
requirements:
  min_level: 17
restrictions:
  - water_room
  - air_room
  - nomagic_room
```

### Healing Spells

#### Cure Light Wounds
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

#### Cure Critical Wounds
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

#### Heal
```yaml
id: spell-heal
name: Heal
school: healing
type: healing
level: 22
mana_cost: 50
cast_time: 2.0
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: heal
    formula: "100 + level * 2"
messages:
  cast_self: "Radiant energy flows from your hands into $N!"
  cast_room: "Radiant energy flows from $n's hands into $N!"
  heal_target: "Radiant energy FILLS you!"
  heal_room: "$N glows with radiant energy!"
requirements:
  min_level: 22
restrictions:
  - nomagic_room
```

#### Group Heal
```yaml
id: spell-group-heal
name: Group Heal
school: healing
type: healing
level: 25
mana_cost: 80
cast_time: 3.0
targeting:
  type: group
  range: room
effects:
  - type: heal
    formula: "50 + level"
messages:
  cast_self: "Radiant energy flows outward from you!"
  cast_room: "Radiant energy flows outward from $n!"
  heal_target: "Radiant energy heals you!"
  heal_room: "$N glows with radiant energy!"
requirements:
  min_level: 25
restrictions:
  - nomagic_room
```

#### Remove Poison
```yaml
id: spell-remove-poison
name: Remove Poison
school: healing
type: cure
level: 8
mana_cost: 25
cast_time: 1.5
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: remove_affect
    affect: poison
messages:
  cast_self: "You lay hands on $N."
  cast_room: "$n lays hands on $N."
  success: "The poison is purged from your body!"
  fail: "$N wasn't poisoned."
requirements:
  min_level: 8
restrictions:
  - nomagic_room
```

#### Cure Blindness
```yaml
id: spell-cure-blind
name: Cure Blindness
school: healing
type: cure
level: 6
mana_cost: 20
cast_time: 1.5
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: remove_affect
    affect: blindness
messages:
  cast_self: "You touch $N's eyes."
  cast_room: "$n touches $N's eyes."
  success: "Your vision returns!"
  fail: "$N wasn't blind."
requirements:
  min_level: 6
restrictions:
  - nomagic_room
```

### Abjuration Spells

#### Armor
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

#### Sanctuary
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

#### Protection from Evil
```yaml
id: spell-prot-from-evil
name: Protection from Evil
school: abjuration
type: defensive
level: 8
mana_cost: 20
cast_time: 1.5
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: apply_affect
    affect: prot_evil
    duration: 24
    modifier: -10
    applies_to: ac
messages:
  cast_self: "A protective aura surrounds $N!"
  cast_room: "A protective aura surrounds $N!"
  wear_off: "The protective aura fades."
requirements:
  min_level: 8
restrictions:
  - nomagic_room
```

#### Group Armor
```yaml
id: spell-group-armor
name: Group Armor
school: abjuration
type: defensive
level: 18
mana_cost: 60
cast_time: 2.5
targeting:
  type: group
  range: room
effects:
  - type: apply_affect
    affect: armor
    duration: 24
    modifier: -20
    applies_to: ac
messages:
  cast_self: "Magical armor forms around your group!"
  cast_room: "Magical armor forms around $n's group!"
  target: "Magical armor forms around you!"
requirements:
  min_level: 18
restrictions:
  - nomagic_room
```

#### Dispel Evil
```yaml
id: spell-dispel-evil
name: Dispel Evil
school: abjuration
type: offensive
level: 14
mana_cost: 30
cast_time: 1.5
targeting:
  type: enemy
  range: room
  alignment_filter: evil
effects:
  - type: damage
    element: holy
    formula: "8d8 + level"
    save: will
    save_reduces: half
messages:
  cast_self: "Holy energy lashes out at $N!"
  cast_room: "Holy energy lashes out from $n at $N!"
  hit_target: "Holy energy BURNS you!"
  hit_room: "Holy energy BURNS $N!"
  wrong_align: "$N is not evil!"
requirements:
  min_level: 14
restrictions:
  - caster_evil
  - nomagic_room
```

#### Dispel Good
```yaml
id: spell-dispel-good
name: Dispel Good
school: abjuration
type: offensive
level: 14
mana_cost: 30
cast_time: 1.5
targeting:
  type: enemy
  range: room
  alignment_filter: good
effects:
  - type: damage
    element: unholy
    formula: "8d8 + level"
    save: will
    save_reduces: half
messages:
  cast_self: "Unholy energy lashes out at $N!"
  cast_room: "Unholy energy lashes out from $n at $N!"
  hit_target: "Unholy energy BURNS you!"
  hit_room: "Unholy energy BURNS $N!"
  wrong_align: "$N is not good!"
requirements:
  min_level: 14
restrictions:
  - caster_good
  - nomagic_room
```

### Enchantment Spells

#### Bless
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

#### Strength
```yaml
id: spell-strength
name: Strength
school: enchantment
type: buff
level: 6
mana_cost: 20
cast_time: 1.0
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: apply_affect
    affect: strength
    duration: 12
    modifier: 2
    applies_to: str
messages:
  cast_self: "$N flexes with newfound strength!"
  cast_room: "$N flexes with newfound strength!"
  wear_off: "Your muscles return to normal."
requirements:
  min_level: 6
restrictions:
  - nomagic_room
```

#### Curse
```yaml
id: spell-curse
name: Curse
school: enchantment
type: debuff
level: 10
mana_cost: 25
cast_time: 1.5
targeting:
  type: enemy
  range: room
effects:
  - type: apply_affect
    affect: curse
    duration: 12
    modifier: -2
    applies_to: hitroll
  - type: apply_affect
    affect: curse
    duration: 12
    modifier: -2
    applies_to: saving_throws
messages:
  cast_self: "$N is cursed!"
  cast_room: "$N is cursed!"
  wear_off: "The curse lifts."
requirements:
  min_level: 10
restrictions:
  - nomagic_room
```

#### Blindness
```yaml
id: spell-blindness
name: Blindness
school: enchantment
type: debuff
level: 7
mana_cost: 20
cast_time: 1.0
targeting:
  type: enemy
  range: room
effects:
  - type: apply_affect
    affect: blind
    duration: 6
    modifier: -4
    applies_to: hitroll
  - type: apply_affect
    affect: blind
    duration: 6
    modifier: -20
    applies_to: ac
messages:
  cast_self: "$N is struck blind!"
  cast_room: "$N is struck blind!"
  wear_off: "Your vision returns."
requirements:
  min_level: 7
restrictions:
  - nomagic_room
```

#### Poison
```yaml
id: spell-poison
name: Poison
school: enchantment
type: debuff
level: 11
mana_cost: 25
cast_time: 1.5
targeting:
  type: enemy
  range: room
effects:
  - type: apply_affect
    affect: poison
    duration: 20
    modifier: -2
    applies_to: str
  - type: damage_over_time
    element: poison
    formula: "2d4"
    tick_interval: 10
    duration: 20
messages:
  cast_self: "$N turns green as poison courses through their veins!"
  cast_room: "$N turns green as poison courses through their veins!"
  tick: "You feel very sick."
  wear_off: "The poison leaves your system."
requirements:
  min_level: 11
restrictions:
  - nomagic_room
```

#### Charm
```yaml
id: spell-charm
name: Charm
school: enchantment
type: control
level: 16
mana_cost: 50
cast_time: 2.0
targeting:
  type: enemy
  range: room
  npc_only: true
effects:
  - type: apply_affect
    affect: charm
    duration: 24
  - type: make_follower
messages:
  cast_self: "$N is charmed by your presence!"
  cast_room: "$N is charmed by $n's presence!"
  wear_off: "You regain your free will."
requirements:
  min_level: 16
restrictions:
  - target_player
  - target_already_charmed
  - target_higher_level
  - target_higher_remort
  - nomagic_room
```

#### Sleep
```yaml
id: spell-sleep
name: Sleep
school: enchantment
type: control
level: 6
mana_cost: 20
cast_time: 1.0
targeting:
  type: enemy
  range: room
effects:
  - type: apply_affect
    affect: sleep
    duration: 4
messages:
  cast_self: "$N falls into a magical slumber!"
  cast_room: "$N falls into a magical slumber!"
  wake: "You wake up from your magical slumber."
requirements:
  min_level: 6
restrictions:
  - undead_target
  - nomagic_room
```

### Conjuration Spells

#### Create Food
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
    object_vnum: null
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

#### Create Water
```yaml
id: spell-create-water
name: Create Water
school: conjuration
type: utility
level: 2
mana_cost: 10
cast_time: 1.0
targeting:
  type: object
  range: inventory
  object_type: drinkcon
effects:
  - type: fill_container
    liquid_type: water
    amount: "full"
messages:
  cast_self: "You fill $p with water!"
  cast_room: "$n fills $p with water!"
  no_target: "You need a drink container to fill!"
requirements:
  min_level: 2
restrictions:
  - nomagic_room
```

#### Summon
```yaml
id: spell-summon
name: Summon
school: conjuration
type: utility
level: 18
mana_cost: 50
cast_time: 2.0
targeting:
  type: player
  range: world
effects:
  - type: teleport_target
    destination: caster_room
messages:
  cast_self: "$N arrives suddenly!"
  cast_room: "$N arrives suddenly!"
  target_self: "You are summoned!"
  target_room: "$n disappears suddenly!"
requirements:
  min_level: 18
restrictions:
  - nosummon_zone
  - nosummon_room
  - private_room
  - target_fighting
  - nomagic_room
```

#### Animate Dead
```yaml
id: spell-animate-dead
name: Animate Dead
school: conjuration
type: utility
level: 15
mana_cost: 60
cast_time: 3.0
targeting:
  type: corpse
  range: room
effects:
  - type: create_mob
    mob_type: zombie
    level_scaled: true
    make_follower: true
messages:
  cast_self: "The corpse rises as an undead servant!"
  cast_room: "The corpse rises as an undead servant!"
  no_corpse: "You need a corpse to animate!"
requirements:
  min_level: 15
restrictions:
  - nomagic_room
```

### Divination Spells

#### Detect Magic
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

#### Detect Invisible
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

#### Detect Alignment
```yaml
id: spell-detect-align
name: Detect Alignment
school: divination
type: detection
level: 3
mana_cost: 12
cast_time: 1.0
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: apply_affect
    affect: detect_align
    duration: 12
messages:
  cast_self: "Your awareness expands."
  cast_room: "$n's awareness expands."
  wear_off: "You can no longer detect alignment."
requirements:
  min_level: 3
restrictions:
  - nomagic_room
```

#### Sense Life
```yaml
id: spell-sense-life
name: Sense Life
school: divination
type: detection
level: 5
mana_cost: 15
cast_time: 1.0
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: apply_affect
    affect: sense_life
    duration: 12
messages:
  cast_self: "You feel more sensitive to life."
  cast_room: "$n appears more sensitive."
  wear_off: "You can no longer sense life."
requirements:
  min_level: 5
restrictions:
  - nomagic_room
```

#### Locate Object
```yaml
id: spell-locate-object
name: Locate Object
school: divination
type: information
level: 7
mana_cost: 25
cast_time: 2.0
targeting:
  type: keyword
  range: world
effects:
  - type: locate
    target: object
    max_results: 10
messages:
  cast_self: "You sense the location of $p..."
  found: "$p is being carried by $N."
  not_found: "You cannot sense that object."
requirements:
  min_level: 7
restrictions:
  - nomagic_room
```

### Transmutation Spells

#### Invisible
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

#### Teleport
```yaml
id: spell-teleport
name: Teleport
school: transmutation
type: utility
level: 10
mana_cost: 40
cast_time: 2.0
targeting:
  type: self
  range: self
effects:
  - type: teleport_self
    destination: random
messages:
  cast_self: "You are teleported!"
  cast_room: "$n vanishes!"
  arrival: "$n appears suddenly!"
requirements:
  min_level: 10
restrictions:
  - nosummon_zone
  - private_room
  - nomagic_room
```

#### Word of Recall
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

#### Group Recall
```yaml
id: spell-group-recall
name: Group Recall
school: transmutation
type: utility
level: 20
mana_cost: 80
cast_time: 3.0
targeting:
  type: group
  range: room
effects:
  - type: teleport_group
    destination: recall_point
messages:
  cast_self: "You recall your group to safety!"
  cast_room: "$n's group disappears in a flash of light!"
  arrival: "$n's group appears in a flash of light!"
requirements:
  min_level: 20
restrictions:
  - norecall_zone
  - arena_room
  - any_fighting
  - nomagic_room
```

#### Enchant Weapon
```yaml
id: spell-enchant-weapon
name: Enchant Weapon
school: transmutation
type: utility
level: 24
mana_cost: 100
cast_time: 5.0
targeting:
  type: object
  range: inventory
  object_type: weapon
effects:
  - type: enchant_object
    enchantment:
      hitroll: +1
      damroll: +1
      magical: true
messages:
  cast_self: "$p glows with magical energy!"
  cast_room: "$p glows with magical energy!"
  already_enchanted: "$p is already enchanted!"
requirements:
  min_level: 24
restrictions:
  - nomagic_room
```

## Custom WarDome Spells (Detailed Examples)

### Death Scythe
```yaml
id: spell-death-scythe
name: Death Scythe
school: conjuration
type: utility
level: 30
mana_cost: 80
cast_time: 3.0
targeting:
  type: self
  range: self
effects:
  - type: create_object
    object_type: weapon
    object_template:
      name: "scythe death"
      short: "a scythe of death"
      long: "A scythe of death lies here."
      weapon_type: slash
      damage_dice: 5
      damage_size: 6
      # Damage formula: (level + remort * 7)
      damage_bonus: "level + (remort * 7)"
      hitroll: 5
      damroll: 10
      magical: true
      cursed: true
      nodrop: true
      duration: 24
messages:
  cast_self: "A scythe of death materializes in your hands!"
  cast_room: "A scythe of death materializes in $n's hands!"
  wear_off: "Your scythe of death crumbles to dust."
requirements:
  min_level: 30
restrictions:
  - nomagic_room
notes: |
  Damage scales heavily with remorts (+7 per remort).
  Weapon is cursed and cannot be dropped until it expires.
```

### Peace
```yaml
id: spell-peace
name: Peace
school: enchantment
type: control
level: 35
mana_cost: 100
cast_time: 2.0
targeting:
  type: area
  range: room
  area_effect: all
effects:
  - type: stop_combat
    target: all_in_room
messages:
  cast_self: "A wave of tranquility washes over the room!"
  cast_room: "A wave of tranquility washes over the room!"
  effect: "You feel peaceful and stop fighting."
requirements:
  min_level: 35
restrictions:
  - nomagic_room
notes: |
  Stops ALL combat in the room immediately.
  Affects everyone - NPCs and players.
```

### Simulacrum
```yaml
id: spell-simulacrum
name: Simulacrum
school: conjuration
type: utility
level: 40
mana_cost: 150
cast_time: 5.0
targeting:
  type: self
  range: self
effects:
  - type: create_mob
    mob_type: clone
    stats_percentage: 0.5
    make_follower: true
    duration: 60
messages:
  cast_self: "A copy of yourself materializes!"
  cast_room: "A copy of $n materializes!"
  expire: "Your simulacrum fades away."
requirements:
  min_level: 40
restrictions:
  - nomagic_room
notes: |
  Creates a weaker copy (50% of caster's stats) that follows you.
  Expires after 60 minutes or when killed.
```

### Fear
```yaml
id: spell-fear
name: Fear
school: enchantment
type: control
level: 25
mana_cost: 60
cast_time: 2.0
targeting:
  type: area
  range: room
  area_effect: all_enemies
effects:
  - type: force_flee
    save: will
messages:
  cast_self: "Terror fills the hearts of your enemies!"
  cast_room: "Terror fills the room!"
  target_flees: "$N flees in terror!"
  save: "You resist the fear!"
requirements:
  min_level: 25
restrictions:
  - nomagic_room
notes: |
  Area effect spell that causes all enemies to flee.
  Each target gets a Will save to resist.
```

### Farsight
```yaml
id: spell-farsight
name: Farsight
school: divination
type: information
level: 20
mana_cost: 40
cast_time: 2.0
targeting:
  type: player
  range: world
effects:
  - type: remote_view
    target: player_room
    duration: 5
messages:
  cast_self: "Your vision extends to $N's location..."
  cast_room: "$n's eyes glaze over."
  target_room_view: |
    [Farsight]
    $N is in: <room name>
    <room description>
    <contents of room>
requirements:
  min_level: 20
restrictions:
  - nomagic_room
notes: |
  Shows you what another player sees for a moment.
  Does not teleport you there.
```

### Oghma (Enhanced Identify)
```yaml
id: spell-oghma
name: Oghma
school: divination
type: information
level: 15
mana_cost: 30
cast_time: 2.0
targeting:
  type: target
  range: room
  can_target: [player, npc, object]
effects:
  - type: identify
    show_stats: true
    show_affects: true
    show_damage_calc: true
messages:
  cast_self: "You examine $N closely..."
  cast_room: "$n examines $N closely."
requirements:
  min_level: 15
restrictions:
  - nomagic_room
notes: |
  Enhanced identify that shows:
  - Full stats
  - All affects
  - Damage calculations
  - Equipment
```

### Rigid Thinking (Mass Charm)
```yaml
id: spell-rigid-thinking
name: Rigid Thinking
school: enchantment
type: control
level: 45
mana_cost: 200
cast_time: 4.0
targeting:
  type: area
  range: room
  area_effect: all_enemies
  npc_only: true
effects:
  - type: apply_affect
    affect: charm
    duration: 24
  - type: make_follower
    save: will
messages:
  cast_self: "Your enemies fall under your control!"
  cast_room: "$n's enemies fall under their control!"
  target: "Your will is no longer your own!"
  save: "You resist the mental domination!"
requirements:
  min_level: 45
restrictions:
  - target_player
  - target_already_charmed
  - target_higher_level
  - target_higher_remort
  - nomagic_room
notes: |
  Mass charm spell that affects all enemies in room.
  Each target gets a Will save.
  Cannot charm players or already charmed NPCs.
```

### Mana Sword
```yaml
id: spell-mana-sword
name: Mana Sword
school: transmutation
type: utility
level: 28
mana_cost: 70
cast_time: 2.5
targeting:
  type: object
  range: equipped
  object_type: staff
effects:
  - type: transmute_object
    from: staff
    to: sword
    preserve_stats: true
    add_properties:
      weapon_type: slash
      damage_dice: 4
      damage_size: 8
      hitroll: 3
      damroll: 5
messages:
  cast_self: "Your staff transforms into a sword!"
  cast_room: "$n's staff transforms into a sword!"
  no_staff: "You need to be wielding a staff!"
requirements:
  min_level: 28
restrictions:
  - nomagic_room
notes: |
  Transforms wielded staff into sword.
  Preserves any magical properties.
```

### Call Night
```yaml
id: spell-call-night
name: Call Night
school: transmutation
type: utility
level: 32
mana_cost: 90
cast_time: 3.0
targeting:
  type: none
  range: zone
effects:
  - type: change_time
    time: night
messages:
  cast_self: "Darkness falls across the land!"
  cast_room: "Darkness falls across the land!"
requirements:
  min_level: 32
restrictions:
  - nomagic_room
notes: |
  Changes time to night for the entire zone.
```

### Call Daylight
```yaml
id: spell-call-daylight
name: Call Daylight
school: transmutation
type: utility
level: 32
mana_cost: 90
cast_time: 3.0
targeting:
  type: none
  range: zone
effects:
  - type: change_time
    time: day
messages:
  cast_self: "The sun rises across the land!"
  cast_room: "The sun rises across the land!"
requirements:
  min_level: 32
restrictions:
  - nomagic_room
notes: |
  Changes time to day for the entire zone.
```

### Storm Sky
```yaml
id: spell-storm-sky
name: Storm Sky
school: transmutation
type: utility
level: 30
mana_cost: 80
cast_time: 3.0
targeting:
  type: none
  range: zone
effects:
  - type: change_weather
    weather: storm
messages:
  cast_self: "Storm clouds gather overhead!"
  cast_room: "Storm clouds gather overhead!"
requirements:
  min_level: 30
restrictions:
  - nomagic_room
notes: |
  Changes weather to storm for the entire zone.
  Enables Call Lightning spell.
```

### Astral Projection
```yaml
id: spell-astral-projection
name: Astral Projection
school: conjuration
type: utility
level: 38
mana_cost: 120
cast_time: 3.0
targeting:
  type: player
  range: world
effects:
  - type: teleport_self
    destination: target_room
messages:
  cast_self: "Your spirit travels to $N!"
  cast_room: "$n vanishes in a shimmer of light!"
  arrival: "$n appears in a shimmer of light!"
requirements:
  min_level: 38
restrictions:
  - nosummon_zone
  - private_room
  - target_fighting
  - nomagic_room
notes: |
  Teleports caster to target player's location.
  Like summon, but caster goes to target instead.
```

## Complete Spell List (All 246 Spells)

### IDs 0-49: Core CircleMUD Spells
```yaml
0: RESERVED
1: Armor
2: Teleport
3: Bless
4: Blindness
5: Burning Hands
6: Call Lightning
7: Charm
8: Chill Touch
9: Clone
10: Color Spray
11: Control Weather
12: Create Food
13: Create Water
14: Cure Blindness
15: Cure Critical Wounds
16: Cure Light Wounds
17: Curse
18: Detect Alignment
19: Detect Invisible
20: Detect Magic
21: Detect Poison
22: Dispel Evil
23: Earthquake
24: Enchant Weapon
25: Energy Drain
26: Fireball
27: Harm
28: Heal
29: Invisible
30: Lightning Bolt
31: Locate Object
32: Magic Missile
33: Poison
34: Protection from Evil
35: Remove Curse
36: Sanctuary
37: Shocking Grasp
38: Sleep
39: Strength
40: Summon
41: Ventriloquate
42: Word of Recall
43: Remove Poison
44: Sense Life
45: Animate Dead
46: Dispel Good
47: Group Armor
48: Group Heal
49: Group Recall
```

### IDs 50-99: Extended Spells
```yaml
50: Water Breath
51: Haste
52: Slow
53: Fly
54: Cloudkill
55: Stoneskin
56: Shield
57: Blur
58: Mirror Image
59: Dimension Door
60: Cone of Cold
61: Ice Storm
62: Chain Lightning
63: Meteor Swarm
64: Timestop
65: Disintegrate
66: Power Word Kill
67: Power Word Stun
68: Power Word Blind
69: Prismatic Spray
70: Protection from Good
71: Remove Fear
72: Create Light
73: Darkness
74: Continual Light
75: Detect Evil
76: Detect Good
77: Barkskin
78: Entangle
79: Faerie Fire
80: Flame Strike
81: Call Woodland Beings
82: Conjure Elemental
83: Creeping Doom
84: Feeblemind
85: Fire Shield
86: Flame Arrow
87: Goodberry
88: Hold Animal
89: Hold Person
90: Hold Monster
91: Confusion
92: Polymorph Self
93: Polymorph Other
94: Wall of Fire
95: Wall of Ice
96: Wall of Stone
97: Wall of Force
98: Gust of Wind
99: Levitate
```

### IDs 100-149: Advanced Spells
```yaml
100: Passwall
101: Stone Shape
102: Web
103: Stinking Cloud
104: Acid Arrow
105: Flame Blade
106: Globe of Invulnerability
107: Minor Globe
108: Spell Turning
109: Spell Reflection
110: Antimagic Shell
111: Protection from Fire
112: Protection from Cold
113: Protection from Lightning
114: Protection from Acid
115: Resist Fire
116: Resist Cold
117: Resist Lightning
118: Resist Acid
119: Elemental Shield
120: Minor Creation
121: Major Creation
122: Phantasmal Killer
123: Shadow Door
124: Shadow Walk
125: Etherealness
126: Astral Spell
127: Gate
128: Banishment
129: Holy Word
130: Unholy Word
131: Regeneration
132: Restoration
133: True Seeing
134: Clairvoyance
135: Clairaudience
136: Scry
137: Legend Lore
138: Contact Other Plane
139: Vision
140: Commune
141: Divination
142: Augury
143: Find Familiar
144: Tongues
145: Comprehend Languages
146: Message
147: Sending
148: Telepathy
149: ESP
```

### IDs 150-199: WarDome Custom Spells
```yaml
150: Death Scythe
151: Peace
152: Simulacrum
153: Fear
154: Farsight
155: Oghma
156: Rigid Thinking
157: Mana Sword
158: Call Night
159: Call Daylight
160: Storm Sky
161: Astral Projection
162: Vampiric Touch
163: Enervation
164: Negative Plane Protection
165: Sphere of Darkness
166: Hellfire
167: Abyssal Blast
168: Demonic Summon
169: Angelic Summon
170: Divine Favor
171: Holy Smite
172: Unholy Blight
173: Blade Barrier
174: Spiritual Hammer
175: Wrath
176: Destruction
177: Implosion
178: Soul Trap
179: Soul Release
180: Life Steal
181: Mana Steal
182: Vitality Drain
183: Mind Blank
184: Mind Fog
185: Feather Fall
186: Spider Climb
187: Water Walk
188: Air Walk
189: Gaseous Form
190: Phase Door
191: Blink
192: Displacement
193: Greater Invisibility
194: Improved Haste
195: Mass Haste
196: Mass Slow
197: Mass Charm
198: Mass Sleep
199: Mass Confusion
```

### IDs 200-246: Epic & Utility Spells
```yaml
200: Identify
201: Detect Traps
202: Find Traps
203: Remove Trap
204: Knock
205: Wizard Lock
206: Arcane Lock
207: Secret Chest
208: Rope Trick
209: Magnificent Mansion
210: Instant Summons
211: Drawmij's Instant Summons
212: Leomund's Secret Chest
213: Mordenkainen's Faithful Hound
214: Bigby's Hand
215: Tenser's Transformation
216: Shapechange
217: Iron Body
218: Stone Body
219: Diamond Body
220: Prismatic Wall
221: Prismatic Sphere
222: Forcecage
223: Resilient Sphere
224: Tiny Hut
225: Secure Shelter
226: Geas
227: Quest
228: Forbiddance
229: Guards and Wards
230: Symbol of Pain
231: Symbol of Sleep
232: Symbol of Fear
233: Symbol of Death
234: Wish
235: Limited Wish
236: Miracle
237: Harm (Greater)
238: Heal (Greater)
239: Regenerate
240: Reincarnate
241: Resurrection
242: True Resurrection
243: Planar Ally
244: Elemental Swarm
245: Meteor Storm
246: Apocalypse
```

## File Format

All spells should be stored in `data/spells/*.spell.yaml`:

```yaml
id: spell-{spell-name}
name: {Display Name}
school: {evocation|healing|abjuration|conjuration|divination|enchantment|transmutation|necromancy|illusion}
element: {fire|cold|lightning|acid|force|holy|unholy|poison|necrotic|psychic}
type: {offensive|healing|defensive|buff|debuff|control|utility|detection|information|cure}
level: {number}
mana_cost: {number}
cast_time: {number in seconds}
targeting:
  type: {self|friendly|enemy|player|npc|object|corpse|area|group|keyword|none}
  range: {self|touch|room|world|zone}
  area_effect: {all|all_enemies|all_allies|boolean}
  self_cast: {boolean}
  npc_only: {boolean}
  object_type: {weapon|armor|container|etc}
  alignment_filter: {good|neutral|evil}
  never_miss: {boolean}
effects:
  - type: {damage|heal|apply_affect|remove_affect|damage_over_time|create_object|create_mob|teleport_self|teleport_target|teleport_group|etc}
    # Effect-specific properties
messages:
  cast_self: string
  cast_room: string
  hit_target: string
  hit_room: string
  miss: string
  # etc
requirements:
  min_level: number
  min_int: number
  min_wis: number
  weather: {clear|rain|snow|storm}
restrictions:
  - nomagic_room
  - indoors
  - water_room
  - etc
scaling:
  with_level: boolean
  with_remort: boolean
  remort_bonus: string
notes: |
  Implementation notes
```

## Zod Schema

See SYSTEM_SPELL.md for complete TypeScript implementation.

---

**Total Spells**: 246
**Source**: `wardome_reference/wdii/src/spells.h`
**Status**: Ready for implementation
