# WarDome Skills: Complete Data

## Overview

WarDome has **84 skills** organized into 9 categories. Skills use a 0-100 proficiency system that improves with use and practice.

**Source**: Extracted from `wardome_reference/wdii/src/spells.h` and `handlers.c`

## Skill Categories

1. **Combat Skills** (23 skills): Offensive combat abilities
2. **Weapon Proficiencies** (9 skills): Weapon-specific expertise
3. **Defensive Skills** (4 skills): Dodge, parry, block
4. **Stealth Skills** (6 skills): Hide, sneak, steal
5. **Utility Skills** (11 skills): Track, swim, scan, first aid
6. **Combat Styles** (4 skills): Fighting style modifications
7. **Transformation Skills** (6 skills): Shape-changing abilities
8. **Crafting Skills** (3 skills): Item creation
9. **Special Skills** (18 skills): Unique advanced abilities

## Skill Proficiency System

- **Range**: 0-100 proficiency
- **Improvement**: Skills improve with successful use
- **Practice**: Can practice with trainers to raise skill
- **Base Chance**: `roll(1-100) <= skill_proficiency`
- **Success**: Grants experience and skill improvement
- **Failure**: Small chance of skill improvement

## Combat Skills (Detailed Examples)

### Backstab
```yaml
id: skill-backstab
name: Backstab
category: combat
type: offensive
energy_cost: 20
cooldown: 10
targeting:
  type: enemy
  must_be_behind: true
  not_fighting: true
  wielding_required: pierce_weapon
effects:
  - type: damage
    multiplier: "3.0 + (skill / 50)"
    # At 100 skill: 5.0x damage
requirements:
  wielding: pierce_weapon
messages:
  success_self: "You viciously BACKSTAB $N!"
  success_room: "$n viciously BACKSTABS $N!"
  success_target: "$n viciously BACKSTABS you!"
  fail_self: "You botch your backstab attempt!"
  fail_room: "$n botches a backstab attempt!"
  cant_backstab: "You can't backstab someone who is already fighting!"
  wrong_weapon: "You need a piercing weapon to backstab!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Bash
```yaml
id: skill-bash
name: Bash
category: combat
type: offensive
energy_cost: 15
cooldown: 8
targeting:
  type: enemy
  must_be_fighting: true
  wielding_required: shield
effects:
  - type: damage
    formula: "1d8 + (str_bonus / 2)"
  - type: knockdown
    duration: 2
    chance: "skill / 100"
  - type: stun
    duration: 1
    chance: "skill / 150"
requirements:
  wielding: shield
messages:
  success_self: "You BASH $N with your shield!"
  success_room: "$n BASHES $N with their shield!"
  success_target: "$n BASHES you with their shield!"
  knockdown: "$N falls to the ground!"
  fail_self: "Your bash misses $N!"
  fail_room: "$n's bash misses $N!"
  wrong_weapon: "You need a shield to bash!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Kick
```yaml
id: skill-kick
name: Kick
category: combat
type: offensive
energy_cost: 10
cooldown: 5
targeting:
  type: enemy
  must_be_fighting: true
effects:
  - type: damage
    formula: "1d6 + (str_bonus / 3)"
messages:
  success_self: "You kick $N!"
  success_room: "$n kicks $N!"
  success_target: "$n kicks you!"
  fail_self: "Your kick misses $N!"
  fail_room: "$n's kick misses $N!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Rescue
```yaml
id: skill-rescue
name: Rescue
category: combat
type: defensive
energy_cost: 20
cooldown: 10
targeting:
  type: ally
  must_be_fighting: true
effects:
  - type: switch_target
    from: target
    to: self
messages:
  success_self: "You heroically rescue $N!"
  success_room: "$n heroically rescues $N!"
  success_target: "$n heroically rescues you!"
  fail_self: "You fail to rescue $N!"
  fail_room: "$n fails to rescue $N!"
  not_fighting: "$N is not fighting!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Disarm
```yaml
id: skill-disarm
name: Disarm
category: combat
type: offensive
energy_cost: 25
cooldown: 12
targeting:
  type: enemy
  must_be_fighting: true
  must_be_wielding: true
effects:
  - type: disarm
    success_chance: "(skill - target.dex * 2) / 100"
    drops_to: room
messages:
  success_self: "You disarm $N!"
  success_room: "$n disarms $N!"
  success_target: "$n disarms you!"
  fail_self: "You fail to disarm $N!"
  fail_room: "$n fails to disarm $N!"
  not_wielding: "$N is not wielding a weapon!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Circle Around
```yaml
id: skill-circle-around
name: Circle Around
category: combat
type: offensive
energy_cost: 30
cooldown: 15
targeting:
  type: enemy
  must_be_fighting: true
  wielding_required: pierce_weapon
effects:
  - type: damage
    multiplier: "2.0 + (skill / 100)"
    # Like backstab but during combat
messages:
  success_self: "You circle around and stab $N!"
  success_room: "$n circles around and stabs $N!"
  success_target: "$n circles around and stabs you!"
  fail_self: "You fail to circle around $N!"
  fail_room: "$n fails to circle around $N!"
  wrong_weapon: "You need a piercing weapon!"
requirements:
  wielding: pierce_weapon
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Second Stab
```yaml
id: skill-second-stab
name: Second Stab
category: combat
type: offensive
energy_cost: 25
cooldown: 12
targeting:
  type: enemy
  must_be_fighting: true
  wielding_required: pierce_weapon
effects:
  - type: damage
    multiplier: "2.5 + (skill / 100)"
messages:
  success_self: "You stab $N again!"
  success_room: "$n stabs $N again!"
  success_target: "$n stabs you again!"
  fail_self: "Your second stab misses!"
  fail_room: "$n's second stab misses!"
  wrong_weapon: "You need a piercing weapon!"
requirements:
  wielding: pierce_weapon
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Combo
```yaml
id: skill-combo
name: Combo
category: combat
type: offensive
energy_cost: 35
cooldown: 20
targeting:
  type: enemy
  must_be_fighting: true
effects:
  - type: multi_attack
    attacks: "2 + (skill / 50)"
    # At 100 skill: 4 attacks
    damage_per: 0.7
messages:
  success_self: "You unleash a COMBO on $N!"
  success_room: "$n unleashes a COMBO on $N!"
  success_target: "$n unleashes a COMBO on you!"
  fail_self: "Your combo fails!"
  fail_room: "$n's combo fails!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Headbash
```yaml
id: skill-headbash
name: Headbash
category: combat
type: offensive
energy_cost: 20
cooldown: 10
targeting:
  type: enemy
  must_be_fighting: true
effects:
  - type: damage
    formula: "2d6 + str_bonus"
  - type: stun
    duration: 2
    chance: "skill / 100"
messages:
  success_self: "You HEADBUTT $N!"
  success_room: "$n HEADBUTTS $N!"
  success_target: "$n HEADBUTTS you!"
  stun: "$N is stunned!"
  fail_self: "Your headbutt misses!"
  fail_room: "$n's headbutt misses!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Berzerk
```yaml
id: skill-berzerk
name: Berzerk
category: combat
type: buff
energy_cost: 40
cooldown: 60
duration: 10
targeting:
  type: self
effects:
  - type: apply_affect
    affect: berzerk
    duration: 10
    modifiers:
      hitroll: +3
      damroll: +5
      ac: -20
      str: +2
messages:
  activate: "You go BERZERK!"
  room: "$n goes BERZERK!"
  wear_off: "Your rage subsides."
improvement:
  on_success: 0.02
  on_fail: 0
  max: 95
```

### Whirlwind
```yaml
id: skill-whirlwind
name: Whirlwind
category: combat
type: offensive
energy_cost: 50
cooldown: 30
targeting:
  type: area
  must_be_fighting: true
effects:
  - type: attack_all_enemies
    damage_per: 0.6
    max_targets: "3 + (skill / 50)"
messages:
  activate: "You spin in a deadly WHIRLWIND!"
  room: "$n spins in a deadly WHIRLWIND!"
  hit_target: "$n's whirlwind hits you!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Multiple Attacks

#### Second Attack
```yaml
id: skill-second-attack
name: Second Attack
category: combat
type: passive
effects:
  - type: extra_attack
    chance: "skill / 100"
    # At 100 skill: guaranteed 2nd attack
improvement:
  on_combat: 0.01
  max: 95
```

#### Third Attack
```yaml
id: skill-third-attack
name: Third Attack
category: combat
type: passive
requirements:
  has_skill: second-attack
effects:
  - type: extra_attack
    chance: "skill / 120"
    # At 100 skill: 83% chance of 3rd attack
improvement:
  on_combat: 0.01
  max: 95
```

#### Fourth Attack
```yaml
id: skill-fourth-attack
name: Fourth Attack
category: combat
type: passive
requirements:
  has_skill: third-attack
effects:
  - type: extra_attack
    chance: "skill / 150"
    # At 100 skill: 66% chance of 4th attack
improvement:
  on_combat: 0.01
  max: 95
```

## Weapon Proficiency Skills

### Slash
```yaml
id: skill-slash
name: Slash
category: weapon
type: passive
applies_to: [sword, axe, scythe]
effects:
  - type: damage_bonus
    formula: "1 + (skill / 50)"
    # At 100 skill: +3 damage
  - type: hit_bonus
    formula: "skill / 20"
    # At 100 skill: +5 hitroll
improvement:
  on_hit: 0.02
  max: 95
```

### Slash (Expert)
```yaml
id: skill-slash-expert
name: Slash (Expert)
category: weapon
type: passive
applies_to: [sword, axe, scythe]
requirements:
  has_skill: slash
  slash_skill: 80
effects:
  - type: damage_bonus
    formula: "3 + (skill / 33)"
    # At 100 skill: +6 damage
  - type: hit_bonus
    formula: "skill / 15"
    # At 100 skill: +6 hitroll
  - type: critical_chance
    bonus: "skill / 200"
    # At 100 skill: +0.5% crit
improvement:
  on_hit: 0.02
  max: 95
```

### Pierce
```yaml
id: skill-pierce
name: Pierce
category: weapon
type: passive
applies_to: [dagger, spear, rapier]
effects:
  - type: damage_bonus
    formula: "1 + (skill / 50)"
  - type: hit_bonus
    formula: "skill / 20"
improvement:
  on_hit: 0.02
  max: 95
```

### Pierce (Expert)
```yaml
id: skill-pierce-expert
name: Pierce (Expert)
category: weapon
type: passive
applies_to: [dagger, spear, rapier]
requirements:
  has_skill: pierce
  pierce_skill: 80
effects:
  - type: damage_bonus
    formula: "3 + (skill / 33)"
  - type: hit_bonus
    formula: "skill / 15"
  - type: critical_chance
    bonus: "skill / 200"
improvement:
  on_hit: 0.02
  max: 95
```

### Bludgeon
```yaml
id: skill-bludgeon
name: Bludgeon
category: weapon
type: passive
applies_to: [mace, hammer, club, staff]
effects:
  - type: damage_bonus
    formula: "1 + (skill / 50)"
  - type: hit_bonus
    formula: "skill / 20"
improvement:
  on_hit: 0.02
  max: 95
```

### Bludgeon (Expert)
```yaml
id: skill-bludgeon-expert
name: Bludgeon (Expert)
category: weapon
type: passive
applies_to: [mace, hammer, club, staff]
requirements:
  has_skill: bludgeon
  bludgeon_skill: 80
effects:
  - type: damage_bonus
    formula: "3 + (skill / 33)"
  - type: hit_bonus
    formula: "skill / 15"
  - type: critical_chance
    bonus: "skill / 200"
improvement:
  on_hit: 0.02
  max: 95
```

### Hand Damage (Unarmed)
```yaml
id: skill-hand-damage
name: Hand Damage
category: weapon
type: passive
applies_to: unarmed
effects:
  - type: damage_bonus
    formula: "1 + (skill / 50)"
    # At 100 skill: +3 damage
  - type: unarmed_damage_dice
    formula: "2d(4 + skill / 25)"
    # At 100 skill: 2d8
improvement:
  on_hit: 0.02
  max: 95
```

### Sabre
```yaml
id: skill-sabre
name: Sabre
category: weapon
type: passive
applies_to: [sabre, cutlass]
effects:
  - type: damage_bonus
    formula: "1 + (skill / 50)"
  - type: hit_bonus
    formula: "skill / 20"
  - type: parry_bonus
    bonus: "skill / 100"
improvement:
  on_hit: 0.02
  max: 95
```

### Dual Wield
```yaml
id: skill-dual-wield
name: Dual Wield
category: weapon
type: passive
requirements:
  wielding: two_weapons
effects:
  - type: offhand_attack
    chance: "skill / 100"
    # At 100 skill: guaranteed offhand attack
    damage_multiplier: 0.75
improvement:
  on_combat: 0.02
  max: 95
```

## Defensive Skills

### Parry
```yaml
id: skill-parry
name: Parry
category: defensive
type: passive
requirements:
  wielding: weapon
effects:
  - type: avoid_attack
    chance: "skill / 150"
    # At 100 skill: 66% parry chance
messages:
  success_self: "You parry $N's attack!"
  success_room: "$n parries $N's attack!"
  success_attacker: "$N parries your attack!"
improvement:
  on_parry: 0.03
  max: 95
```

### Dodge
```yaml
id: skill-dodge
name: Dodge
category: defensive
type: passive
effects:
  - type: avoid_attack
    chance: "(skill + dex_bonus) / 150"
    # At 100 skill + 20 dex: 80% dodge chance
messages:
  success_self: "You dodge $N's attack!"
  success_room: "$n dodges $N's attack!"
  success_attacker: "$N dodges your attack!"
improvement:
  on_dodge: 0.03
  max: 95
```

### Tumble
```yaml
id: skill-tumble
name: Tumble
category: defensive
type: passive
effects:
  - type: avoid_attack
    chance: "(skill + dex_bonus * 2) / 200"
    # At 100 skill + 20 dex: 70% tumble chance
  - type: avoid_area_effect
    chance: "skill / 150"
messages:
  success_self: "You tumble away from $N's attack!"
  success_room: "$n tumbles away from $N's attack!"
  success_attacker: "$N tumbles away from your attack!"
improvement:
  on_tumble: 0.03
  max: 95
```

### Shield Block
```yaml
id: skill-shield-block
name: Shield Block
category: defensive
type: passive
requirements:
  wielding: shield
effects:
  - type: block_attack
    chance: "skill / 120"
    # At 100 skill: 83% block chance
    damage_reduction: 0.5
messages:
  success_self: "You block $N's attack with your shield!"
  success_room: "$n blocks $N's attack with their shield!"
  success_attacker: "$N blocks your attack with their shield!"
improvement:
  on_block: 0.03
  max: 95
```

## Stealth Skills

### Hide
```yaml
id: skill-hide
name: Hide
category: stealth
type: active
energy_cost: 10
cooldown: 5
targeting:
  type: self
effects:
  - type: apply_affect
    affect: hidden
    duration: -1
    # Lasts until movement or action
messages:
  success: "You attempt to hide yourself."
  fail: "You try to hide but fail."
  revealed: "You step out of the shadows."
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
detection:
  chance: "target.perception / (skill + 50)"
```

### Sneak
```yaml
id: skill-sneak
name: Sneak
category: stealth
type: toggle
energy_cost: 5
per_move: true
targeting:
  type: self
effects:
  - type: apply_affect
    affect: sneaking
    duration: -1
messages:
  activate: "You start sneaking."
  deactivate: "You stop sneaking."
  detected: "$n tries to sneak past you."
improvement:
  on_move: 0.02
  max: 95
detection:
  chance: "target.perception / (skill + 30)"
```

### Steal
```yaml
id: skill-steal
name: Steal
category: stealth
type: active
energy_cost: 15
cooldown: 10
targeting:
  type: target
  range: room
effects:
  - type: steal_item
    success_chance: "(skill - target.perception) / 100"
  - type: steal_gold
    success_chance: "(skill - target.perception) / 100"
messages:
  success_self: "You steal $p from $N!"
  fail_self: "You fail to steal from $N!"
  caught: "$n tried to steal from you!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Peek
```yaml
id: skill-peek
name: Peek
category: stealth
type: active
energy_cost: 5
cooldown: 3
targeting:
  type: target
  range: room
effects:
  - type: view_inventory
    success_chance: "(skill - target.perception) / 100"
  - type: view_equipment
    success_chance: "(skill - target.perception) / 100"
messages:
  success_self: "You peek at $N's belongings..."
  fail_self: "You can't seem to peek at $N."
  caught: "$n tried to peek at your belongings!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Spy
```yaml
id: skill-spy
name: Spy
category: stealth
type: active
energy_cost: 20
cooldown: 15
duration: 10
targeting:
  type: target
  range: room
effects:
  - type: see_communication
    duration: 10
    success_chance: "(skill - target.perception) / 100"
messages:
  success_self: "You start spying on $N..."
  fail_self: "You fail to spy on $N."
  caught: "$n is spying on you!"
  wear_off: "You stop spying on $N."
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Escape
```yaml
id: skill-escape
name: Escape
category: stealth
type: active
energy_cost: 30
cooldown: 20
targeting:
  type: self
effects:
  - type: flee_combat
    success_chance: "skill / 100"
    guaranteed_escape: true
messages:
  success_self: "You skillfully escape from combat!"
  success_room: "$n skillfully escapes from combat!"
  fail_self: "You fail to escape!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

## Utility Skills

### Track
```yaml
id: skill-track
name: Track
category: utility
type: active
energy_cost: 15
cooldown: 10
targeting:
  type: keyword
  range: zone
effects:
  - type: find_path
    success_chance: "skill / 100"
    max_distance: "5 + (skill / 20)"
messages:
  success: "You sense a trail leading $direction..."
  fail: "You cannot find a trail."
  already_here: "$N is right here!"
improvement:
  on_success: 0.02
  on_fail: 0.01
  max: 95
```

### Scan
```yaml
id: skill-scan
name: Scan
category: utility
type: active
energy_cost: 5
cooldown: 3
targeting:
  type: self
effects:
  - type: view_adjacent_rooms
    distance: "1 + (skill / 50)"
    # At 100 skill: 3 rooms away
messages:
  activate: "You scan the area..."
improvement:
  on_use: 0.02
  max: 95
```

### Pick Lock
```yaml
id: skill-pick-lock
name: Pick Lock
category: utility
type: active
energy_cost: 10
cooldown: 5
targeting:
  type: door
  range: room
effects:
  - type: unlock_door
    success_chance: "(skill - lock_difficulty) / 100"
messages:
  success_self: "*Click* You pick the lock!"
  success_room: "*Click* $n picks the lock!"
  fail_self: "You failed to pick the lock."
  fail_room: "$n struggles with the lock."
  not_locked: "It's not locked."
  no_lock: "There's no lock to pick."
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Swim
```yaml
id: skill-swim
name: Swim
category: utility
type: passive
effects:
  - type: water_movement
    stamina_cost_reduction: "skill / 100"
    # At 100 skill: free water movement
  - type: avoid_drowning
    chance: "skill / 100"
improvement:
  on_water_move: 0.02
  max: 95
```

### First Aid
```yaml
id: skill-first-aid
name: First Aid
category: utility
type: active
energy_cost: 20
cooldown: 30
targeting:
  type: friendly
  range: touch
  self_cast: true
effects:
  - type: heal
    formula: "2d8 + (skill / 10)"
    # At 100 skill: 2d8+10
messages:
  success_self: "You bandage $N's wounds."
  success_room: "$n bandages $N's wounds."
  success_target: "$n bandages your wounds."
  fail_self: "You fail to properly bandage $N."
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Vitalize Health
```yaml
id: skill-vitalize-health
name: Vitalize Health
category: utility
type: passive
effects:
  - type: hp_regen_bonus
    formula: "skill / 50"
    # At 100 skill: +2 HP/tick
improvement:
  on_regen: 0.01
  max: 95
```

### Vitalize Mana
```yaml
id: skill-vitalize-mana
name: Vitalize Mana
category: utility
type: passive
effects:
  - type: mana_regen_bonus
    formula: "skill / 50"
    # At 100 skill: +2 mana/tick
improvement:
  on_regen: 0.01
  max: 95
```

### Meditate
```yaml
id: skill-meditate
name: Meditate
category: utility
type: active
energy_cost: 0
cooldown: 60
duration: 10
targeting:
  type: self
requirements:
  not_fighting: true
effects:
  - type: mana_regen_multiplier
    multiplier: "2.0 + (skill / 50)"
    # At 100 skill: 4x mana regen
    duration: 10
messages:
  activate: "You sit and meditate."
  room: "$n sits and meditates."
  wear_off: "You finish meditating."
  interrupted: "Your meditation is interrupted!"
improvement:
  on_use: 0.02
  max: 95
```

### Listen
```yaml
id: skill-listen
name: Listen
category: utility
type: passive
effects:
  - type: hear_distance
    distance: "1 + (skill / 50)"
    # At 100 skill: hear 3 rooms away
  - type: detect_hidden
    bonus: "skill / 100"
improvement:
  on_detection: 0.02
  max: 95
```

### Levitate
```yaml
id: skill-levitate
name: Levitate
category: utility
type: active
energy_cost: 30
cooldown: 60
duration: 20
targeting:
  type: self
effects:
  - type: apply_affect
    affect: flying
    duration: 20
messages:
  activate: "You begin to levitate!"
  room: "$n begins to levitate!"
  wear_off: "You float back to the ground."
improvement:
  on_use: 0.02
  max: 95
```

### Agility
```yaml
id: skill-agility
name: Agility
category: utility
type: passive
effects:
  - type: dex_bonus
    formula: "skill / 50"
    # At 100 skill: +2 DEX
improvement:
  on_dodge: 0.01
  max: 95
```

## Combat Styles

### Style: Savage
```yaml
id: skill-style-savage
name: Style: Savage
category: style
type: toggle
energy_cost: 10
targeting:
  type: self
effects:
  - type: combat_modifiers
    hitroll: +3
    damroll: +5
    ac: -20
    damage_multiplier: 1.2
messages:
  activate: "You adopt a savage fighting style!"
  deactivate: "You abandon your savage style."
notes: |
  Aggressive style: more damage, less defense
```

### Style: Aiming
```yaml
id: skill-style-aiming
name: Style: Aiming
category: style
type: toggle
energy_cost: 10
targeting:
  type: self
effects:
  - type: combat_modifiers
    hitroll: +5
    critical_chance: +0.1
    attack_speed: 0.9
messages:
  activate: "You carefully aim your attacks!"
  deactivate: "You stop aiming carefully."
notes: |
  Precision style: more accuracy, slower attacks
```

### Style: Battlecasting
```yaml
id: skill-style-battlecasting
name: Style: Battlecasting
category: style
type: toggle
energy_cost: 10
targeting:
  type: self
effects:
  - type: combat_modifiers
    spell_cast_time: 0.75
    spell_interrupt_resist: +0.3
    melee_damage: 0.8
messages:
  activate: "You prepare to cast spells in combat!"
  deactivate: "You abandon battlecasting."
notes: |
  Spellcaster style: faster casting, less melee damage
```

### Style: Pro
```yaml
id: skill-style-pro
name: Style: Pro
category: style
type: toggle
energy_cost: 10
targeting:
  type: self
requirements:
  min_level: 40
effects:
  - type: combat_modifiers
    hitroll: +2
    damroll: +2
    ac: +10
    parry_chance: +0.1
    dodge_chance: +0.1
messages:
  activate: "You adopt a professional fighting stance!"
  deactivate: "You abandon your professional style."
notes: |
  Balanced style: slight bonuses to everything
```

## Transformation Skills

### Werewolf
```yaml
id: skill-werewolf
name: Werewolf
category: transformation
type: active
energy_cost: 50
cooldown: 300
duration: 60
targeting:
  type: self
effects:
  - type: shapeshift
    form: werewolf
    duration: 60
    modifiers:
      str: +5
      dex: +3
      con: +4
      hp: +100
      damage_multiplier: 1.5
      ac: -30
messages:
  activate: "You transform into a WEREWOLF!"
  room: "$n transforms into a WEREWOLF!"
  wear_off: "You transform back to your normal form."
improvement:
  on_use: 0.01
  max: 95
```

### Sprite
```yaml
id: skill-sprite
name: Sprite
category: transformation
type: active
energy_cost: 50
cooldown: 300
duration: 60
targeting:
  type: self
effects:
  - type: shapeshift
    form: sprite
    duration: 60
    modifiers:
      dex: +8
      int: +3
      size: tiny
      ac: +40
      damage_taken: 1.5
messages:
  activate: "You transform into a sprite!"
  room: "$n transforms into a sprite!"
  wear_off: "You transform back to your normal form."
improvement:
  on_use: 0.01
  max: 95
```

### Sucubus
```yaml
id: skill-sucubus
name: Sucubus
category: transformation
type: active
energy_cost: 50
cooldown: 300
duration: 60
targeting:
  type: self
effects:
  - type: shapeshift
    form: sucubus
    duration: 60
    modifiers:
      cha: +8
      int: +4
      wis: +3
      mana: +200
      spell_power: 1.3
messages:
  activate: "You transform into a sucubus!"
  room: "$n transforms into a sucubus!"
  wear_off: "You transform back to your normal form."
improvement:
  on_use: 0.01
  max: 95
```

### Behemoth
```yaml
id: skill-behemoth
name: Behemoth
category: transformation
type: active
energy_cost: 50
cooldown: 300
duration: 60
targeting:
  type: self
effects:
  - type: shapeshift
    form: behemoth
    duration: 60
    modifiers:
      str: +8
      con: +6
      size: huge
      hp: +300
      damage_multiplier: 2.0
      movement_speed: 0.5
messages:
  activate: "You transform into a BEHEMOTH!"
  room: "$n transforms into a BEHEMOTH!"
  wear_off: "You transform back to your normal form."
improvement:
  on_use: 0.01
  max: 95
```

### Tyrael
```yaml
id: skill-tyrael
name: Tyrael
category: transformation
type: active
energy_cost: 50
cooldown: 300
duration: 60
targeting:
  type: self
effects:
  - type: shapeshift
    form: tyrael
    duration: 60
    modifiers:
      all_stats: +3
      hp: +150
      mana: +150
      damage_multiplier: 1.3
      spell_power: 1.3
messages:
  activate: "You transform into Tyrael!"
  room: "$n transforms into Tyrael!"
  wear_off: "You transform back to your normal form."
improvement:
  on_use: 0.01
  max: 95
```

### Slayer
```yaml
id: skill-slayer
name: Slayer
category: transformation
type: active
energy_cost: 50
cooldown: 300
duration: 60
targeting:
  type: self
effects:
  - type: shapeshift
    form: slayer
    duration: 60
    modifiers:
      str: +4
      dex: +6
      con: +3
      critical_chance: +0.2
      damage_multiplier: 1.4
messages:
  activate: "You transform into a slayer!"
  room: "$n transforms into a slayer!"
  wear_off: "You transform back to your normal form."
improvement:
  on_use: 0.01
  max: 95
```

## Crafting Skills

### Brew
```yaml
id: skill-brew
name: Brew
category: crafting
type: active
energy_cost: 30
cooldown: 60
targeting:
  type: recipe
requirements:
  has_ingredients: true
effects:
  - type: create_potion
    success_chance: "skill / 100"
    quality: "skill / 20"
messages:
  success: "You successfully brew $p!"
  fail: "Your potion bubbles and fizzles out."
  no_ingredients: "You don't have the right ingredients."
improvement:
  on_success: 0.02
  on_fail: 0.01
  max: 95
```

### Craft
```yaml
id: skill-craft
name: Craft
category: crafting
type: active
energy_cost: 30
cooldown: 60
targeting:
  type: recipe
requirements:
  has_ingredients: true
effects:
  - type: create_item
    success_chance: "skill / 100"
    quality: "skill / 20"
messages:
  success: "You successfully craft $p!"
  fail: "Your crafting attempt fails."
  no_ingredients: "You don't have the right materials."
improvement:
  on_success: 0.02
  on_fail: 0.01
  max: 95
```

### Make Traps
```yaml
id: skill-make-traps
name: Make Traps
category: crafting
type: active
energy_cost: 40
cooldown: 120
targeting:
  type: room
requirements:
  has_materials: true
effects:
  - type: create_trap
    success_chance: "skill / 100"
    trap_damage: "5d6 + (skill / 10)"
    trap_detection_dc: "10 + (skill / 10)"
messages:
  success: "You set a trap!"
  fail: "Your trap fails to set properly."
  no_materials: "You don't have trap materials."
improvement:
  on_success: 0.02
  on_fail: 0.01
  max: 95
```

## Special Skills

### Blood Ritual
```yaml
id: skill-blood-ritual
name: Blood Ritual
category: special
type: active
energy_cost: 0
hp_cost: 50
cooldown: 300
targeting:
  type: self
effects:
  - type: hp_to_mana
    ratio: 2.0
    # 50 HP = 100 mana
messages:
  activate: "You perform a blood ritual, converting health to mana!"
  room: "$n performs a blood ritual!"
improvement:
  on_use: 0.01
  max: 95
```

### Warshout
```yaml
id: skill-warshout
name: Warshout
category: special
type: active
energy_cost: 40
cooldown: 60
targeting:
  type: area
effects:
  - type: fear
    success_chance: "skill / 120"
    duration: 3
  - type: damage
    formula: "2d6"
messages:
  activate: "You unleash a terrifying WARSHOUT!"
  room: "$n unleashes a terrifying WARSHOUT!"
  fear: "You are terrified and flee!"
improvement:
  on_success: 0.02
  on_fail: 0.01
  max: 95
```

### Knockout
```yaml
id: skill-knockout
name: Knockout
category: special
type: active
energy_cost: 30
cooldown: 45
targeting:
  type: enemy
  must_be_fighting: true
effects:
  - type: stun
    success_chance: "skill / 150"
    duration: 5
messages:
  success_self: "You KNOCKOUT $N!"
  success_room: "$n KNOCKS OUT $N!"
  success_target: "$n KNOCKS you OUT!"
  fail: "Your knockout attempt fails!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

### Throw
```yaml
id: skill-throw
name: Throw
category: special
type: active
energy_cost: 25
cooldown: 15
targeting:
  type: enemy
  range: room
  wielding_required: throwable
effects:
  - type: ranged_damage
    formula: "weapon_damage * 1.5"
  - type: consume_item
    item: wielded_weapon
messages:
  success_self: "You throw $p at $N!"
  success_room: "$n throws $p at $N!"
  success_target: "$n throws $p at you!"
  miss: "Your throw misses!"
  no_weapon: "You need to wield a throwable weapon!"
improvement:
  on_success: 0.02
  on_fail: 0.01
  max: 95
```

### Shuriken
```yaml
id: skill-shuriken
name: Shuriken
category: special
type: active
energy_cost: 20
cooldown: 10
targeting:
  type: enemy
  range: room
requirements:
  has_item: shuriken
effects:
  - type: ranged_damage
    formula: "3d6 + dex_bonus"
  - type: multi_target
    max_targets: "1 + (skill / 50)"
    # At 100 skill: hits 3 targets
  - type: consume_item
    item: shuriken
messages:
  success_self: "You throw shuriken at $N!"
  success_room: "$n throws shuriken at $N!"
  hit: "A shuriken hits you!"
  no_shuriken: "You don't have any shuriken!"
improvement:
  on_success: 0.02
  on_fail: 0.01
  max: 95
```

## Complete Skill List (All 84 Skills)

### IDs 301-350: Core Skills
```
301: Backstab
302: Bash
303: Hide
304: Kick
305: Pick Lock
306: Stroke
307: Rescue
308: Sneak
309: Steal
310: Track
311: Combo
312: Shield Block
313: Swim
314: Vitalize Health
315: Vitalize Mana
316: Spy
317: Critical Attack
318: Second Attack
319: Third Attack
320: Fourth Attack
321: Scan
322: Sabre
323: Hand Damage
324: White Gas
325: Suicide
326: Circle Around
327: Second Stab
328: Parry
329: Dodge
330: Tumble
331: Hit
332: Bludgeon (Expert)
333: Slash (Expert)
334: Slash
335: Pierce (Expert)
336: Bludgeon
337: Peek
338: Style: Savage
339: Style: Aiming
340: Style: Battlecasting
341: Thrash
342: Pierce
343: Blast
344: Punch
345: Stab
346: Disarm
347: Berzerk
348: First Aid
349: Headbash
350: Escape
```

### IDs 351-384: Advanced Skills
```
351: Dual Wield
352: Meditate
353: Levitate
354: Listen
355: Agility
356: Kaiser
357: Warshout
358: Knockout
359: Throw
360: Gut
361: Drown
362: Chop
363: Kickflip
364: Whirlwind
365: Blood Ritual
366: Style: Pro
367: Sprite
368: Werewolf
369: Sucubus
370: Behemoth
371: Tyrael
372: Slayer
373: Improved Berzerk
374: Power Kick
375: Brew
376: Craft
377: Forest Walk
378: Forest Agility
379: Forest Wilderness
380: Howl
381: Silent Spell
382: Snake Fight
383: Make Traps
384: Shuriken
```

## File Format

All skills should be stored in `data/skills/*.skill.yaml`:

```yaml
id: skill-{skill-name}
name: {Display Name}
category: {combat|weapon|defensive|stealth|utility|style|transformation|crafting|special}
type: {active|passive|toggle}
energy_cost: {number}
cooldown: {number}
duration: {number}
targeting:
  type: {self|friendly|enemy|ally|target|area|none}
  range: {touch|room|zone|world}
  must_be_fighting: {boolean}
  not_fighting: {boolean}
  wielding_required: {weapon_type}
requirements:
  wielding: {weapon_type}
  has_skill: {skill_id}
  min_level: {number}
  has_item: {item_type}
effects:
  - type: {damage|heal|apply_affect|etc}
    # Effect-specific properties
messages:
  success_self: string
  success_room: string
  fail_self: string
  # etc
improvement:
  on_success: {number 0-1}
  on_fail: {number 0-1}
  on_use: {number 0-1}
  max: {number usually 95}
notes: |
  Implementation notes
```

## Zod Schema

See SYSTEM_SKILL.md for complete TypeScript implementation.

---

**Total Skills**: 84
**Source**: `wardome_reference/wdii/src/spells.h`
**Status**: Ready for implementation
