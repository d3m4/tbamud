# WarDome MVP: Skills (15 Total)

## Overview

The MVP includes **15 essential skills** covering combat, stealth, and utility. These skills demonstrate core skill mechanics: proficiency levels, energy costs, cooldowns, and skill improvement.

## Skill Proficiency System

- **Range**: 0-100 proficiency
- **Improvement**: Skills improve with successful use
- **Check**: `roll(1-100) <= skill_proficiency` for success
- **Energy Cost**: Skills consume energy/stamina
- **Cooldown**: Skills have reuse timers

## Skill Categories

- **Combat (6 skills)**: Offensive and defensive combat abilities
- **Stealth (4 skills)**: Sneaking and thievery
- **Utility (5 skills)**: Movement, weapon proficiency, misc

## Combat Skills (6 total)

### 1. Backstab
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
    # At 0 skill: 3.0x damage
    # At 50 skill: 4.0x damage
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

**Why include**: Classic thief skill, shows weapon requirements.

### 2. Bash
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

**Why include**: Shows status effects (knockdown, stun).

### 3. Kick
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

**Why include**: Simple bonus attack, easy to learn.

### 4. Rescue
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

**Why include**: Tank skill, shows ally targeting.

### 5. Parry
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
    # At 0 skill: 0% parry
    # At 75 skill: 50% parry
    # At 100 skill: 66% parry
messages:
  success_self: "You parry $N's attack!"
  success_room: "$n parries $N's attack!"
  success_attacker: "$N parries your attack!"
improvement:
  on_parry: 0.03
  max: 95
```

**Why include**: Passive skill, defense mechanic.

### 6. Dodge
```yaml
id: skill-dodge
name: Dodge
category: defensive
type: passive
effects:
  - type: avoid_attack
    chance: "(skill + dex_bonus) / 150"
    # At 0 skill, 10 DEX: 6.7% dodge
    # At 50 skill, 10 DEX: 40% dodge
    # At 100 skill, 10 DEX: 73% dodge
messages:
  success_self: "You dodge $N's attack!"
  success_room: "$n dodges $N's attack!"
  success_attacker: "$N dodges your attack!"
improvement:
  on_dodge: 0.03
  max: 95
```

**Why include**: Passive skill, uses DEX stat.

## Stealth Skills (4 total)

### 7. Hide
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

**Why include**: Core stealth mechanic.

### 8. Sneak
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

**Why include**: Toggle skill, movement-based improvement.

### 9. Steal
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
  - type: steal_gold
    success_chance: "(skill - target.perception) / 100"
    amount: "random(1, target.gold * 0.1)"
messages:
  success_self: "You steal $amount gold from $N!"
  fail_self: "You fail to steal from $N!"
  caught: "$n tried to steal from you!"
improvement:
  on_success: 0.03
  on_fail: 0.01
  max: 95
```

**Why include**: Shows opposed skill checks (vs perception).

### 10. Peek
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

**Why include**: Information gathering, paired with Steal.

## Utility Skills (5 total)

### 11. Track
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
    # At 0 skill: 5 rooms
    # At 100 skill: 10 rooms
messages:
  success: "You sense a trail leading $direction..."
  fail: "You cannot find a trail."
  already_here: "$N is right here!"
improvement:
  on_success: 0.02
  on_fail: 0.01
  max: 95
```

**Why include**: Essential for finding NPCs/players.

### 12. Pick Lock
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

**Why include**: Utility skill, bypasses doors.

### 13. Second Attack
```yaml
id: skill-second-attack
name: Second Attack
category: combat
type: passive
effects:
  - type: extra_attack
    chance: "skill / 100"
    # At 0 skill: 0% second attack
    # At 50 skill: 50% second attack
    # At 100 skill: 100% second attack (guaranteed)
improvement:
  on_combat: 0.01
  max: 95
```

**Why include**: Passive combat boost, shows attack frequency.

### 14. Slash (Weapon Proficiency)
```yaml
id: skill-slash
name: Slash
category: weapon
type: passive
applies_to: [sword, axe, scythe]
effects:
  - type: damage_bonus
    formula: "1 + (skill / 50)"
    # At 0 skill: +1 damage
    # At 50 skill: +2 damage
    # At 100 skill: +3 damage
  - type: hit_bonus
    formula: "skill / 20"
    # At 0 skill: +0 hitroll
    # At 100 skill: +5 hitroll
improvement:
  on_hit: 0.02
  max: 95
```

**Why include**: Weapon skill, shows proficiency benefits.

### 15. Pierce (Weapon Proficiency)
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

**Why include**: Weapon skill, required for backstab.

## Skill Summary Table

| # | Skill | Category | Type | Energy | Cooldown | Purpose |
|---|-------|----------|------|--------|----------|---------|
| 1 | Backstab | Combat | Active | 20 | 10s | High damage from behind |
| 2 | Bash | Combat | Active | 15 | 8s | Knockdown + stun |
| 3 | Kick | Combat | Active | 10 | 5s | Bonus damage |
| 4 | Rescue | Combat | Active | 20 | 10s | Protect ally |
| 5 | Parry | Defense | Passive | - | - | Avoid attacks |
| 6 | Dodge | Defense | Passive | - | - | Avoid attacks (DEX) |
| 7 | Hide | Stealth | Active | 10 | 5s | Become hidden |
| 8 | Sneak | Stealth | Toggle | 5/move | - | Move silently |
| 9 | Steal | Stealth | Active | 15 | 10s | Steal gold |
| 10 | Peek | Stealth | Active | 5 | 3s | View inventory |
| 11 | Track | Utility | Active | 15 | 10s | Find path to target |
| 12 | Pick Lock | Utility | Active | 10 | 5s | Unlock doors |
| 13 | Second Attack | Combat | Passive | - | - | Extra attack per round |
| 14 | Slash | Weapon | Passive | - | - | Bonus with swords/axes |
| 15 | Pierce | Weapon | Passive | - | - | Bonus with daggers/spears |

## Skill Mechanics

### Energy System
- Characters have energy pool (like mana for skills)
- Energy regenerates over time
- Skills cost energy to use
- Passive skills cost no energy

### Cooldown System
```typescript
interface SkillCooldown {
  skillId: string;
  readyAt: number; // timestamp
}

function canUseSkill(character: Character, skillId: string): boolean {
  const cooldown = character.cooldowns.get(skillId);
  if (!cooldown) return true;
  return Date.now() >= cooldown.readyAt;
}
```

### Proficiency Improvement
```typescript
function improveSkill(
  character: Character,
  skillId: string,
  success: boolean
) {
  const skill = character.skills.get(skillId);
  if (!skill) return;

  const currentProf = skill.proficiency;
  const improveDef = skillDefs.get(skillId);

  const improveChance = success
    ? improveDef.improvement.on_success
    : improveDef.improvement.on_fail;

  if (Math.random() < improveChance && currentProf < improveDef.improvement.max) {
    skill.proficiency += 1;
    character.send("Your skill in ${skillId} improves!");
  }
}
```

### Skill Checks
```typescript
function performSkillCheck(character: Character, skillId: string): boolean {
  const skill = character.skills.get(skillId);
  if (!skill) return false;

  const roll = Math.floor(Math.random() * 100) + 1;
  return roll <= skill.proficiency;
}
```

## File Format

All skills in `data/skills/*.skill.yaml`:

```yaml
id: skill-{skill-name}
name: {Display Name}
category: {combat|stealth|utility|weapon|defensive}
type: {active|passive|toggle}
energy_cost: {number}
cooldown: {number}
targeting:
  type: {self|enemy|ally|target|door}
  range: {room|zone}
  must_be_fighting: {boolean}
  not_fighting: {boolean}
  wielding_required: {weapon_type}
requirements:
  wielding: {weapon_type}
  has_skill: {skill_id}
effects:
  - type: {damage|knockdown|avoid_attack|etc}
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
  max: {number}
```

## Zod Schema

```typescript
import { z } from 'zod';

const SkillEffectSchema = z.discriminatedUnion('type', [
  z.object({
    type: z.literal('damage'),
    formula: z.string().optional(),
    multiplier: z.string().optional(),
  }),
  z.object({
    type: z.literal('knockdown'),
    duration: z.number(),
    chance: z.string(),
  }),
  z.object({
    type: z.literal('avoid_attack'),
    chance: z.string(),
  }),
  // ... other effect types
]);

const SkillSchema = z.object({
  id: z.string().regex(/^skill-[a-z-]+$/),
  name: z.string(),
  category: z.enum(['combat', 'stealth', 'utility', 'weapon', 'defensive']),
  type: z.enum(['active', 'passive', 'toggle']),
  energy_cost: z.number().min(0).optional(),
  cooldown: z.number().min(0).optional(),
  targeting: z.object({
    type: z.enum(['self', 'enemy', 'ally', 'target', 'door', 'keyword']),
    range: z.enum(['room', 'zone']).optional(),
    must_be_fighting: z.boolean().optional(),
    not_fighting: z.boolean().optional(),
    wielding_required: z.string().optional(),
  }).optional(),
  requirements: z.object({
    wielding: z.string().optional(),
    has_skill: z.string().optional(),
  }).optional(),
  effects: z.array(SkillEffectSchema),
  messages: z.record(z.string()),
  improvement: z.object({
    on_success: z.number().optional(),
    on_fail: z.number().optional(),
    on_use: z.number().optional(),
    on_combat: z.number().optional(),
    on_hit: z.number().optional(),
    on_move: z.number().optional(),
    on_parry: z.number().optional(),
    on_dodge: z.number().optional(),
    max: z.number(),
  }),
});

export type SkillDefinition = z.infer<typeof SkillSchema>;
```

## Why These 15 Skills?

### Coverage
- ✅ Offensive combat (backstab, bash, kick)
- ✅ Defensive combat (rescue, parry, dodge)
- ✅ Stealth mechanics (hide, sneak, steal, peek)
- ✅ Utility (track, pick lock)
- ✅ Combat scaling (second attack)
- ✅ Weapon proficiency (slash, pierce)

### Teaching
- ✅ Active vs passive skills
- ✅ Energy costs and cooldowns
- ✅ Proficiency improvement
- ✅ Opposed checks (steal vs perception)
- ✅ Equipment requirements (backstab needs dagger)
- ✅ Status effects (knockdown, stun)

### Balance
- ✅ Skills for all playstyles (combat, stealth, utility)
- ✅ Low-energy frequent use (kick)
- ✅ High-energy powerful use (backstab)
- ✅ Passive always-on (parry, dodge)

## Expansion Plan (After MVP)

Next skills to add:
1. Disarm (remove opponent's weapon)
2. Circle Around (backstab during combat)
3. Dual Wield (wield 2 weapons)
4. Bludgeon (weapon proficiency)
5. First Aid (non-magical healing)

---

**Total Skills**: 15
**Files to Create**: 15 YAML files
**Estimated Time**: 2 hours
**Status**: Ready for implementation
