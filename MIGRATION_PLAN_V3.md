# tbaMUD → Modern TypeScript MUD Engine V3
## Clean Slate Build with Content Creation Focus

## Executive Summary

Building a **brand new TypeScript MUD engine** from scratch, designed for:
- ✅ **TypeScript development teams** (no C knowledge needed)
- ✅ **Content-first architecture** (easy to create spells, skills, areas, races)
- ✅ **File-based storage** (YAML/JSON, no databases)
- ✅ **Remorting/prestige system** (character rebirth mechanics)
- ✅ **Hot-reload** (instant content updates during development)
- ✅ **Clean slate** (no legacy compatibility, no import tools)

**Timeline**: 4-6 months with AI agents
**Team Size**: 2-4 TypeScript developers + AI agents
**Risk**: LOW (modern stack, no legacy constraints)

---

## Why This Approach Works

### Your Situation
- ❌ Team doesn't know C
- ✅ Team knows TypeScript
- ❌ No active players
- ✅ Fresh start opportunity
- ✅ Content from another codebase (manual recreation)
- ✅ Need extensible systems

### Solution
Build a **content creation engine** where adding new spells, skills, races, and areas is:
1. **Simple** - Edit a YAML file
2. **Type-safe** - Schema validation catches errors
3. **Fast** - Hot-reload during development
4. **Testable** - Every spell/skill has tests
5. **Documented** - Auto-generated docs from code

---

## Content Creation Architecture

### The "Definition First" Approach

Everything is defined in **YAML files** that are:
- ✅ Version controlled (Git)
- ✅ Easy to edit (no code needed for basic content)
- ✅ Validated at load time
- ✅ Hot-reloadable in dev mode
- ✅ Type-safe (Zod schemas)

```
data/
├── spells/
│   ├── fireball.yaml
│   ├── heal.yaml
│   └── teleport.yaml
├── skills/
│   ├── bash.yaml
│   ├── backstab.yaml
│   └── parry.yaml
├── races/
│   ├── human.yaml
│   ├── elf.yaml
│   └── dwarf.yaml
├── classes/
│   ├── warrior.yaml
│   ├── mage.yaml
│   └── cleric.yaml
├── areas/
│   ├── newbie-zone/
│   │   ├── zone.yaml
│   │   ├── rooms.yaml
│   │   ├── npcs.yaml
│   │   └── items.yaml
│   └── midgaard/
└── remorting/
    └── prestige-paths.yaml
```

---

## Example: Content Definition Files

### Spell Definition

```yaml
# data/spells/fireball.yaml
id: spell-fireball
name: Fireball
type: offensive
school: evocation
element: fire

description: |
  A roiling ball of flame erupts from your hands, incinerating
  everything in its path.

mechanics:
  level: 15
  mana_cost: 35
  cast_time: 2.0  # seconds
  cooldown: 3.0
  target: enemy
  range: room

effects:
  - type: damage
    element: fire
    formula: "8d6 + level"
    save: reflex
    save_half: true

  - type: affect
    name: burning
    duration: 10
    tick_damage: "1d6"
    chance: 0.3

components:
  verbal: true
  somatic: true
  material: false

classes:
  - mage: 15
  - sorcerer: 14

messages:
  cast_self: "You hurl a massive fireball!"
  cast_room: "$n hurls a massive fireball!"
  hit_target: "The fireball ENGULFS you!"
  hit_room: "The fireball ENGULFS $N!"
  miss: "The fireball sails past $N harmlessly."

sound_effects:
  cast: "fireball_whoosh.mp3"
  hit: "fireball_impact.mp3"
```

### Skill Definition

```yaml
# data/skills/backstab.yaml
id: skill-backstab
name: Backstab
type: combat
category: stealth

description: |
  Strike from the shadows, dealing massive damage to an
  unsuspecting foe.

mechanics:
  level: 5
  energy_cost: 20
  cooldown: 8.0
  position_required: standing
  target: enemy

requirements:
  - condition: target_not_fighting
    message: "You can't backstab someone who's ready for you!"
  - condition: wielding_pierce_weapon
    message: "You need a piercing weapon to backstab!"
  - condition: behind_target
    message: "You must be behind your target!"

effects:
  - type: damage
    multiplier: 3.0  # 3x normal damage
    bonus_per_skill: 0.1
    critical_chance: 0.25
    critical_multiplier: 2.0

improvement:
  base_chance: 0.05
  max_skill: 95
  difficulty: medium
  practice_cost: 2

messages:
  success: "You viciously BACKSTAB $N!"
  room: "$n viciously BACKSTABS $N!"
  fail: "You botch your backstab attempt!"
  critical: "Your blade finds a VITAL ORGAN!"

classes:
  - thief: 5
  - assassin: 3
  - rogue: 5
```

### Race Definition

```yaml
# data/races/elf.yaml
id: race-elf
name: Elf
plural: Elves

description: |
  Elves are graceful, long-lived beings with an affinity for magic
  and nature. They possess keen senses and natural agility.

lore: |
  The elven people have dwelt in the ancient forests for millennia,
  perfecting their arts of magic and archery...

stats:
  strength: -1
  dexterity: +2
  constitution: -1
  intelligence: +1
  wisdom: +1
  charisma: +1

traits:
  - id: infravision
    name: Infravision
    description: "Can see in the dark"

  - id: resist_charm
    name: "Resistance to Charm"
    description: "+4 bonus vs charm and sleep"
    mechanics:
      save_bonus:
        charm: 4
        sleep: 4

  - id: keen_senses
    name: "Keen Senses"
    description: "+2 bonus to perception checks"
    mechanics:
      skill_bonus:
        perception: 2

size: medium
height_range: [5.0, 6.5]  # feet
weight_range: [90, 150]    # pounds
lifespan: 750              # years

movement:
  base_speed: 30
  swim_speed: 20
  climb_speed: 25

languages:
  - common
  - elvish

starting_equipment:
  - elven-cloak
  - longbow
  - quiver-arrows-20

class_restrictions:
  prohibited: []
  favored: [ranger, mage, cleric]

appearance:
  skin_tones: [pale, fair, bronze, copper]
  hair_colors: [blonde, silver, copper, black]
  eye_colors: [blue, green, gold, violet]
  distinctive: "Pointed ears, slender build"
```

### Remorting Path

```yaml
# data/remorting/prestige-paths.yaml
prestige_classes:
  - id: archmage
    name: Archmage
    description: "Master of the arcane arts"

    requirements:
      base_class: mage
      min_level: 50
      min_remorts: 0
      quests_required:
        - ancient-tome-quest
        - elemental-mastery-quest

    benefits:
      stat_bonus:
        intelligence: +3
        wisdom: +2

      spell_power: +20%  # 20% more spell damage
      mana_pool: +30%
      spell_slots: +2

      new_spells:
        - meteor-swarm
        - time-stop
        - wish

      passive_abilities:
        - spell-reflection
        - mana-regeneration-improved

    drawbacks:
      hp_penalty: -10%

  - id: weapon-master
    name: Weapon Master
    description: "Legendary warrior, master of all weapons"

    requirements:
      base_class: warrior
      min_level: 50
      min_remorts: 1
      skills_required:
        sword: 95
        axe: 95
        polearm: 95
        exotic: 90

    benefits:
      stat_bonus:
        strength: +3
        dexterity: +2

      extra_attacks: +1
      critical_chance: +15%
      weapon_proficiency: master_all

      new_skills:
        - whirlwind-attack
        - death-blow
        - weapon-throw

      passive_abilities:
        - dual-wield-penalty-removed
        - armor-mastery

    drawbacks:
      mana_pool: -50%

remort_mechanics:
  base_level_after_remort: 1
  stat_retention: 0.1  # Keep 10% of old stats
  skill_retention: 0.2  # Keep 20% of old skills

  bonus_per_remort:
    hp: +50
    mana: +25
    moves: +25
    stat_points: +3

  max_remorts: 10

  titles:
    1: "the Reborn"
    2: "the Twice-Born"
    3: "the Thrice-Born"
    5: "the Immortal"
    10: "the Eternal"
```

### Area Definition

```yaml
# data/areas/newbie-zone/zone.yaml
id: newbie-zone
name: "Newbie Training Grounds"
author: "YourName"
level_range: [1, 10]

description: |
  A safe training area for new adventurers to learn the basics
  of combat, magic, and exploration.

metadata:
  version: 1.0
  created: 2025-01-15
  last_modified: 2025-10-15
  status: active

settings:
  safe_zone: true          # No PvP
  no_death: false          # Can die
  reset_time: 600          # 10 minutes
  max_players: 50

flags:
  - newbie_only            # Only players under level 10
  - no_recall              # Can't recall out
  - no_summon              # Can't summon into

starting_room: newbie-001-entrance

respawn_points:
  - room: newbie-001-entrance
    conditions: [death, login]

connections:
  north: midgaard-south-gate
  south: null

weather:
  climate: temperate
  indoor_percentage: 0.6

shops:
  - id: newbie-armory
    keeper: trainer-smith
    room: newbie-001-armory

quests:
  - id: newbie-orientation
    file: ./quests/orientation.yaml
```

---

## Project Structure (Revised for Content Creation)

```
mud-engine/
├── src/
│   ├── main.ts
│   ├── server.ts
│   │
│   ├── core/
│   │   ├── game-loop.ts
│   │   ├── config.ts
│   │   ├── hot-reload.ts           # Dev hot-reload system
│   │   └── plugin-loader.ts        # Load custom plugins
│   │
│   ├── content/
│   │   ├── spell-engine.ts         # Load & execute spells
│   │   ├── skill-engine.ts         # Load & execute skills
│   │   ├── race-engine.ts          # Load race definitions
│   │   ├── class-engine.ts         # Load class definitions
│   │   ├── area-engine.ts          # Load area definitions
│   │   ├── remorting-engine.ts     # Remort/prestige system
│   │   ├── validators/
│   │   │   ├── spell.validator.ts
│   │   │   ├── skill.validator.ts
│   │   │   ├── race.validator.ts
│   │   │   └── area.validator.ts
│   │   └── generators/
│   │       ├── spell-docs.ts       # Auto-generate docs
│   │       └── content-templates.ts # CLI templates
│   │
│   ├── entities/
│   │   ├── character.ts
│   │   ├── player.ts
│   │   ├── npc.ts
│   │   ├── item.ts
│   │   ├── room.ts
│   │   ├── spell-effect.ts         # Runtime spell effects
│   │   └── skill-effect.ts         # Runtime skill effects
│   │
│   ├── systems/
│   │   ├── combat/
│   │   ├── movement/
│   │   ├── magic/
│   │   │   ├── spell-caster.ts
│   │   │   ├── effect-manager.ts
│   │   │   └── spell-registry.ts
│   │   ├── skills/
│   │   │   ├── skill-checker.ts
│   │   │   ├── skill-improver.ts
│   │   │   └── skill-registry.ts
│   │   ├── progression/
│   │   │   ├── experience.ts
│   │   │   ├── leveling.ts
│   │   │   └── remorting.ts
│   │   └── crafting/
│   │       └── recipe-system.ts
│   │
│   ├── commands/
│   │   ├── player/
│   │   │   ├── cast.command.ts
│   │   │   ├── practice.command.ts
│   │   │   ├── remort.command.ts
│   │   │   └── skills.command.ts
│   │   └── builder/
│   │       ├── rcreate.command.ts   # Create room
│   │       ├── mcreate.command.ts   # Create mob
│   │       ├── ocreate.command.ts   # Create object
│   │       └── validate.command.ts  # Validate content
│   │
│   ├── data/
│   │   ├── loaders/
│   │   │   ├── yaml-loader.ts
│   │   │   ├── spell-loader.ts
│   │   │   ├── skill-loader.ts
│   │   │   ├── race-loader.ts
│   │   │   ├── class-loader.ts
│   │   │   └── area-loader.ts
│   │   ├── savers/
│   │   │   ├── player-saver.ts
│   │   │   └── world-state-saver.ts
│   │   └── schemas/
│   │       ├── spell.schema.ts
│   │       ├── skill.schema.ts
│   │       ├── race.schema.ts
│   │       └── area.schema.ts
│   │
│   ├── tools/
│   │   ├── content-validator.ts    # Validate all content
│   │   ├── content-generator.ts    # Generate templates
│   │   ├── docs-generator.ts       # Generate docs
│   │   └── test-generator.ts       # Generate tests
│   │
│   └── cli/
│       ├── content-cli.ts          # Content creation CLI
│       ├── server-cli.ts           # Server management
│       └── dev-cli.ts              # Dev tools
│
├── data/                           # ALL CONTENT HERE
│   ├── spells/
│   │   ├── evocation/
│   │   │   ├── fireball.yaml
│   │   │   ├── lightning-bolt.yaml
│   │   │   └── meteor-swarm.yaml
│   │   ├── healing/
│   │   │   ├── cure-light.yaml
│   │   │   ├── cure-serious.yaml
│   │   │   └── regeneration.yaml
│   │   └── utility/
│   │       ├── teleport.yaml
│   │       ├── fly.yaml
│   │       └── invisibility.yaml
│   │
│   ├── skills/
│   │   ├── combat/
│   │   │   ├── bash.yaml
│   │   │   ├── kick.yaml
│   │   │   └── disarm.yaml
│   │   ├── stealth/
│   │   │   ├── backstab.yaml
│   │   │   ├── hide.yaml
│   │   │   └── sneak.yaml
│   │   └── utility/
│   │       ├── tracking.yaml
│   │       ├── bandage.yaml
│   │       └── forage.yaml
│   │
│   ├── races/
│   │   ├── common/
│   │   │   ├── human.yaml
│   │   │   ├── elf.yaml
│   │   │   ├── dwarf.yaml
│   │   │   └── halfling.yaml
│   │   ├── exotic/
│   │   │   ├── drow.yaml
│   │   │   ├── tiefling.yaml
│   │   │   └── dragonborn.yaml
│   │   └── monster/
│   │       ├── orc.yaml
│   │       └── goblin.yaml
│   │
│   ├── classes/
│   │   ├── base/
│   │   │   ├── warrior.yaml
│   │   │   ├── mage.yaml
│   │   │   ├── cleric.yaml
│   │   │   └── thief.yaml
│   │   └── prestige/
│   │       ├── archmage.yaml
│   │       ├── weapon-master.yaml
│   │       └── assassin.yaml
│   │
│   ├── areas/
│   │   ├── newbie-zone/
│   │   │   ├── zone.yaml
│   │   │   ├── rooms.yaml
│   │   │   ├── npcs.yaml
│   │   │   ├── items.yaml
│   │   │   └── quests/
│   │   ├── midgaard/
│   │   ├── dark-forest/
│   │   └── dragon-mountain/
│   │
│   ├── items/
│   │   ├── weapons/
│   │   │   ├── swords.yaml
│   │   │   ├── axes.yaml
│   │   │   └── staffs.yaml
│   │   ├── armor/
│   │   │   ├── light.yaml
│   │   │   ├── medium.yaml
│   │   │   └── heavy.yaml
│   │   └── consumables/
│   │       ├── potions.yaml
│   │       └── scrolls.yaml
│   │
│   ├── remorting/
│   │   ├── prestige-paths.yaml
│   │   ├── remort-benefits.yaml
│   │   └── remort-quests.yaml
│   │
│   ├── config/
│   │   ├── game.yaml
│   │   ├── progression.yaml
│   │   ├── combat.yaml
│   │   └── magic.yaml
│   │
│   └── players/
│       ├── a/
│       ├── b/
│       └── ...
│
├── plugins/                        # Custom TypeScript plugins
│   ├── custom-spells/
│   │   ├── index.ts
│   │   └── chain-lightning.ts
│   └── custom-skills/
│       └── index.ts
│
├── tests/
│   ├── content/
│   │   ├── spells/
│   │   │   ├── fireball.test.ts
│   │   │   └── heal.test.ts
│   │   ├── skills/
│   │   └── races/
│   ├── systems/
│   └── integration/
│
├── scripts/
│   ├── create-spell.ts             # Generate spell template
│   ├── create-skill.ts             # Generate skill template
│   ├── create-race.ts              # Generate race template
│   ├── create-area.ts              # Generate area template
│   ├── validate-all-content.ts    # Validate everything
│   └── generate-docs.ts            # Generate documentation
│
├── docs/
│   ├── content-creation/
│   │   ├── creating-spells.md
│   │   ├── creating-skills.md
│   │   ├── creating-races.md
│   │   ├── creating-areas.md
│   │   └── remorting-system.md
│   ├── api/
│   └── architecture/
│
├── package.json
├── tsconfig.json
└── README.md
```

---

## Content Creation Workflow

### Creating a New Spell

```bash
# 1. Generate template
bun run create:spell lightning-bolt

# Creates: data/spells/lightning-bolt.yaml with template

# 2. Edit the YAML file
vim data/spells/lightning-bolt.yaml

# 3. Validate
bun run validate:spell lightning-bolt

# 4. Test (auto-generated test file)
bun test tests/content/spells/lightning-bolt.test.ts

# 5. Hot-reload (if server running in dev mode)
# Server automatically detects change and reloads

# 6. Generate documentation
bun run docs:spells
# Creates: docs/spells/lightning-bolt.md
```

### Creating a New Area

```bash
# 1. Generate area structure
bun run create:area dark-forest

# Creates:
#   data/areas/dark-forest/
#     - zone.yaml
#     - rooms.yaml (template)
#     - npcs.yaml (template)
#     - items.yaml (template)
#     - quests/ (folder)

# 2. Edit files
# Fill in the templates

# 3. Validate entire area
bun run validate:area dark-forest

# 4. Load in test mode
bun run dev --load-area dark-forest

# 5. Test in-game
# Connect and explore
```

### Adding a Custom Spell (TypeScript Plugin)

```typescript
// plugins/custom-spells/chain-lightning.ts
import { Spell, SpellEffect, Character } from '@mud/core';

export class ChainLightning extends Spell {
  id = 'spell-chain-lightning';
  name = 'Chain Lightning';
  level = 25;
  manaCost = 50;

  async cast(caster: Character, targets: Character[]): Promise<SpellEffect[]> {
    const effects: SpellEffect[] = [];
    const maxTargets = 3;

    // Find up to 3 enemies in room
    const enemies = this.findEnemiesInRoom(caster, maxTargets);

    for (let i = 0; i < enemies.length; i++) {
      const target = enemies[i];
      const damage = this.calculateDamage(caster, target, i);

      effects.push({
        type: 'damage',
        target,
        amount: damage,
        element: 'lightning',
        message: `A bolt of lightning arcs to ${target.name}!`
      });
    }

    return effects;
  }

  private calculateDamage(
    caster: Character,
    target: Character,
    chainIndex: number
  ): number {
    // Each subsequent chain does 75% damage
    const baseDamage = this.rollDice(8, 6) + caster.level;
    const multiplier = Math.pow(0.75, chainIndex);
    return Math.floor(baseDamage * multiplier);
  }
}

// Register the spell
export default ChainLightning;
```

---

## Key Systems Deep Dive

### 1. Spell System

```typescript
// src/content/spell-engine.ts
interface SpellDefinition {
  id: string;
  name: string;
  type: 'offensive' | 'defensive' | 'utility' | 'healing';
  school: string;
  mechanics: SpellMechanics;
  effects: SpellEffect[];
  requirements?: SpellRequirement[];
  messages: SpellMessages;
}

interface SpellMechanics {
  level: number;
  manaCost: number | string;  // "10 + level * 2"
  castTime: number;
  cooldown?: number;
  target: 'self' | 'enemy' | 'ally' | 'area' | 'room';
  range?: 'room' | 'adjacent' | 'zone';
}

interface SpellEffect {
  type: 'damage' | 'heal' | 'affect' | 'summon' | 'teleport' | 'buff' | 'debuff';
  formula?: string;  // "8d6 + level"
  duration?: number;
  save?: 'fortitude' | 'reflex' | 'will';
  saveHalf?: boolean;
}

class SpellEngine {
  private spells = new Map<string, SpellDefinition>();
  private spellExecutors = new Map<string, SpellExecutor>();

  async loadSpells(directory: string): Promise<void> {
    const files = await this.findYamlFiles(directory);

    for (const file of files) {
      const definition = await this.parseSpellYaml(file);
      await this.validateSpell(definition);
      this.spells.set(definition.id, definition);
      this.spellExecutors.set(definition.id, new SpellExecutor(definition));
    }
  }

  async castSpell(
    caster: Character,
    spellId: string,
    target?: Character
  ): Promise<SpellResult> {
    const spell = this.spells.get(spellId);
    if (!spell) throw new Error(`Spell not found: ${spellId}`);

    // Check requirements
    if (!this.checkRequirements(caster, spell)) {
      return { success: false, reason: 'Requirements not met' };
    }

    // Deduct mana
    const manaCost = this.calculateManaCost(caster, spell);
    if (caster.mana < manaCost) {
      return { success: false, reason: 'Not enough mana' };
    }
    caster.mana -= manaCost;

    // Execute spell
    const executor = this.spellExecutors.get(spellId)!;
    const result = await executor.execute(caster, target, spell.effects);

    // Send messages
    this.sendSpellMessages(caster, target, spell.messages);

    return result;
  }
}
```

### 2. Skill System

```typescript
// src/content/skill-engine.ts
interface SkillDefinition {
  id: string;
  name: string;
  type: 'combat' | 'magic' | 'utility' | 'stealth' | 'social';
  mechanics: SkillMechanics;
  effects: SkillEffect[];
  improvement: SkillImprovement;
}

interface SkillMechanics {
  level: number;
  energyCost?: number;
  cooldown?: number;
  positionRequired?: Position;
  target?: 'self' | 'enemy' | 'ally' | 'object';
}

interface SkillImprovement {
  baseChance: number;      // 5% per use
  maxSkill: number;         // Cap at 95%
  difficulty: 'easy' | 'medium' | 'hard' | 'expert';
  practiceCost: number;     // Practice sessions needed
}

class SkillEngine {
  private skills = new Map<string, SkillDefinition>();

  async useSkill(
    character: Character,
    skillId: string,
    target?: Character | Item
  ): Promise<SkillResult> {
    const skill = this.skills.get(skillId);
    const skillLevel = character.getSkillLevel(skillId);

    // Skill check
    const roll = this.rollD100();
    const success = roll <= skillLevel;

    if (success) {
      // Execute skill effects
      const result = await this.executeSkillEffects(
        character,
        target,
        skill.effects
      );

      // Improve skill
      if (this.shouldImprove(skillLevel, skill.improvement)) {
        character.improveSkill(skillId, this.calculateImprovement(skill));
      }

      return { success: true, result };
    } else {
      return { success: false, reason: 'Skill check failed' };
    }
  }

  private shouldImprove(
    currentLevel: number,
    improvement: SkillImprovement
  ): boolean {
    if (currentLevel >= improvement.maxSkill) return false;
    return Math.random() < improvement.baseChance;
  }
}
```

### 3. Remorting System

```typescript
// src/systems/progression/remorting.ts
interface RemortPath {
  id: string;
  name: string;
  requirements: RemortRequirements;
  benefits: RemortBenefits;
  drawbacks?: RemortDrawbacks;
}

interface RemortRequirements {
  baseClass: string;
  minLevel: number;
  minRemorts: number;
  questsRequired?: string[];
  skillsRequired?: Record<string, number>;
}

interface RemortBenefits {
  statBonus?: Record<string, number>;
  hpBonus?: number | string;  // "+100" or "+10%"
  manaBonus?: number | string;
  newSpells?: string[];
  newSkills?: string[];
  passiveAbilities?: string[];
}

class RemortingSystem {
  async canRemort(player: Player, pathId: string): Promise<boolean> {
    const path = await this.getRemortPath(pathId);

    // Check level
    if (player.level < path.requirements.minLevel) {
      return false;
    }

    // Check remort count
    if (player.remorts < path.requirements.minRemorts) {
      return false;
    }

    // Check quests
    if (path.requirements.questsRequired) {
      for (const questId of path.requirements.questsRequired) {
        if (!player.hasCompletedQuest(questId)) {
          return false;
        }
      }
    }

    // Check skills
    if (path.requirements.skillsRequired) {
      for (const [skillId, minLevel] of Object.entries(path.requirements.skillsRequired)) {
        if (player.getSkillLevel(skillId) < minLevel) {
          return false;
        }
      }
    }

    return true;
  }

  async remort(player: Player, pathId: string): Promise<void> {
    const path = await this.getRemortPath(pathId);

    // Store current stats
    const oldStats = { ...player.stats };
    const oldLevel = player.level;

    // Reset to level 1
    player.level = 1;
    player.experience = 0;

    // Retain percentage of old stats
    const retention = 0.1; // Keep 10%
    for (const [stat, value] of Object.entries(oldStats)) {
      player.stats[stat] = Math.floor(value * retention);
    }

    // Apply remort benefits
    this.applyRemortBenefits(player, path.benefits);

    // Increment remort counter
    player.remorts++;
    player.remortPath = pathId;

    // Grant new abilities
    if (path.benefits.newSpells) {
      for (const spellId of path.benefits.newSpells) {
        player.learnSpell(spellId);
      }
    }

    if (path.benefits.newSkills) {
      for (const skillId of path.benefits.newSkills) {
        player.learnSkill(skillId);
      }
    }

    // Save
    await this.savePlayer(player);

    // Notify
    this.sendRemortMessage(player, path);
  }
}
```

### 4. Area System

```typescript
// src/content/area-engine.ts
interface AreaDefinition {
  id: string;
  name: string;
  levelRange: [number, number];
  rooms: RoomDefinition[];
  npcs: NpcDefinition[];
  items: ItemDefinition[];
  quests?: QuestDefinition[];
}

class AreaEngine {
  private areas = new Map<string, AreaDefinition>();
  private loadedAreas = new Map<string, Area>();

  async loadArea(areaId: string): Promise<Area> {
    // Load from YAML
    const definition = await this.loadAreaDefinition(areaId);

    // Validate
    await this.validateArea(definition);

    // Build area
    const area = new Area(definition.id, definition.name);

    // Create rooms
    for (const roomDef of definition.rooms) {
      const room = this.createRoom(roomDef);
      area.addRoom(room);
    }

    // Connect exits
    this.connectExits(area, definition.rooms);

    // Spawn NPCs
    for (const npcDef of definition.npcs) {
      const npc = this.createNpc(npcDef);
      const room = area.getRoom(npcDef.startRoom);
      room?.addCharacter(npc);
    }

    // Spawn items
    for (const itemDef of definition.items) {
      const item = this.createItem(itemDef);
      const room = area.getRoom(itemDef.spawnRoom);
      room?.addItem(item);
    }

    // Cache
    this.loadedAreas.set(areaId, area);

    return area;
  }

  async reloadArea(areaId: string): Promise<void> {
    // Remove old area
    const oldArea = this.loadedAreas.get(areaId);
    if (oldArea) {
      this.unloadArea(oldArea);
    }

    // Load new version
    await this.loadArea(areaId);

    console.log(`✅ Reloaded area: ${areaId}`);
  }
}
```

---

## Development Workflow

### Hot-Reload System

```typescript
// src/core/hot-reload.ts
import { watch } from 'fs/promises';

class HotReloadManager {
  private watchers = new Map<string, AbortController>();

  async startWatching(contentDir: string): Promise<void> {
    const abortController = new AbortController();

    try {
      for await (const event of watch(contentDir, {
        recursive: true,
        signal: abortController.signal
      })) {
        if (event.filename?.endsWith('.yaml')) {
          await this.handleFileChange(event.filename);
        }
      }
    } catch (err) {
      if (err.name === 'AbortError') return;
      throw err;
    }
  }

  private async handleFileChange(filename: string): Promise<void> {
    console.log(`📝 File changed: ${filename}`);

    if (filename.startsWith('spells/')) {
      await this.reloadSpell(filename);
    } else if (filename.startsWith('skills/')) {
      await this.reloadSkill(filename);
    } else if (filename.startsWith('areas/')) {
      await this.reloadArea(filename);
    }

    console.log(`✅ Hot-reloaded: ${filename}`);
  }

  private async reloadSpell(filename: string): Promise<void> {
    const spellId = this.extractId(filename);
    await gameServer.spellEngine.reloadSpell(spellId);

    // Notify connected admins
    gameServer.broadcast({
      type: 'content-reload',
      category: 'spell',
      id: spellId
    }, { adminOnly: true });
  }
}
```

### Content Validation

```typescript
// src/tools/content-validator.ts
class ContentValidator {
  async validateAll(): Promise<ValidationReport> {
    const report: ValidationReport = {
      spells: await this.validateSpells(),
      skills: await this.validateSkills(),
      races: await this.validateRaces(),
      classes: await this.validateClasses(),
      areas: await this.validateAreas(),
    };

    return report;
  }

  async validateSpells(): Promise<ValidationResult[]> {
    const results: ValidationResult[] = [];
    const spellFiles = await this.findYamlFiles('data/spells');

    for (const file of spellFiles) {
      try {
        const spell = await this.loadYaml(file);

        // Schema validation
        const parsed = SpellSchema.parse(spell);

        // Business logic validation
        await this.validateSpellLogic(parsed);

        results.push({
          file,
          valid: true,
          id: parsed.id
        });
      } catch (error) {
        results.push({
          file,
          valid: false,
          errors: [error.message]
        });
      }
    }

    return results;
  }

  private async validateSpellLogic(spell: SpellDefinition): Promise<void> {
    // Check references
    if (spell.mechanics.target === 'area' && !spell.mechanics.range) {
      throw new Error('Area spells must specify range');
    }

    // Check formulas
    if (spell.effects) {
      for (const effect of spell.effects) {
        if (effect.formula) {
          this.validateFormula(effect.formula);
        }
      }
    }

    // Check class availability
    if (spell.classes) {
      for (const [className, level] of Object.entries(spell.classes)) {
        if (!await this.classExists(className)) {
          throw new Error(`Unknown class: ${className}`);
        }
      }
    }
  }

  private validateFormula(formula: string): void {
    // Validate dice notation: "8d6 + level"
    const regex = /^(\d+)d(\d+)(\s*[\+\-]\s*\w+)?$/;
    if (!regex.test(formula.trim())) {
      throw new Error(`Invalid formula: ${formula}`);
    }
  }
}
```

---

## CLI Tools

### Content Creation CLI

```typescript
// src/cli/content-cli.ts
import { Command } from 'commander';

const program = new Command();

program
  .name('mud-content')
  .description('MUD content creation tools')
  .version('1.0.0');

program
  .command('create:spell <name>')
  .description('Create a new spell from template')
  .option('-t, --type <type>', 'Spell type (offensive, healing, utility)', 'offensive')
  .option('-l, --level <level>', 'Spell level', '10')
  .action(async (name, options) => {
    const template = getSpellTemplate(name, options);
    const filename = `data/spells/${slugify(name)}.yaml`;

    await writeFile(filename, template);
    console.log(`✅ Created spell: ${filename}`);
    console.log(`📝 Edit the file and run: bun run validate:spell ${slugify(name)}`);
  });

program
  .command('create:area <name>')
  .description('Create a new area with template files')
  .option('-l, --level-range <range>', 'Level range (e.g., 1-10)', '1-10')
  .option('-r, --rooms <count>', 'Number of template rooms', '5')
  .action(async (name, options) => {
    const areaId = slugify(name);
    const dir = `data/areas/${areaId}`;

    await mkdir(dir, { recursive: true });
    await mkdir(`${dir}/quests`, { recursive: true });

    // Create zone.yaml
    await writeFile(
      `${dir}/zone.yaml`,
      getZoneTemplate(name, options)
    );

    // Create rooms.yaml
    await writeFile(
      `${dir}/rooms.yaml`,
      getRoomsTemplate(options.rooms)
    );

    // Create npcs.yaml
    await writeFile(
      `${dir}/npcs.yaml`,
      getNpcsTemplate()
    );

    // Create items.yaml
    await writeFile(
      `${dir}/items.yaml`,
      getItemsTemplate()
    );

    console.log(`✅ Created area: ${dir}`);
  });

program
  .command('validate')
  .description('Validate all content files')
  .option('-t, --type <type>', 'Content type (spell, skill, race, area, all)', 'all')
  .action(async (options) => {
    const validator = new ContentValidator();
    const report = await validator.validateAll();

    console.log('📊 Validation Report:');
    console.log(`Spells: ${report.spells.filter(r => r.valid).length}/${report.spells.length}`);
    console.log(`Skills: ${report.skills.filter(r => r.valid).length}/${report.skills.length}`);
    console.log(`Races: ${report.races.filter(r => r.valid).length}/${report.races.length}`);
    console.log(`Areas: ${report.areas.filter(r => r.valid).length}/${report.areas.length}`);

    // Show errors
    const allResults = [
      ...report.spells,
      ...report.skills,
      ...report.races,
      ...report.areas
    ];

    const errors = allResults.filter(r => !r.valid);
    if (errors.length > 0) {
      console.log('\n❌ Errors:');
      for (const error of errors) {
        console.log(`  ${error.file}:`);
        for (const msg of error.errors) {
          console.log(`    - ${msg}`);
        }
      }
      process.exit(1);
    } else {
      console.log('\n✅ All content valid!');
    }
  });

program
  .command('docs')
  .description('Generate documentation from content')
  .option('-o, --output <dir>', 'Output directory', 'docs/content')
  .action(async (options) => {
    const generator = new DocsGenerator();
    await generator.generateAll(options.output);
    console.log(`✅ Documentation generated in: ${options.output}`);
  });

program.parse();
```

---

## AI Agent Task Breakdown

### Phase 1: Foundation (Week 1-2) 🤖

**Focus**: Core infrastructure for content loading

| Task | Hours | Complexity | Agent |
|------|-------|------------|-------|
| P1T1: Project setup | 2 | Low | Foundation-1 |
| P1T2: Type system | 4 | Low | Foundation-1 |
| P1T3: YAML parser + validation | 6 | Medium | Data-1 |
| P1T4: File watcher (hot-reload) | 4 | Medium | Dev-1 |
| P1T5: Content validator base | 5 | Medium | Data-1 |
| P1T6: CLI framework | 3 | Low | Dev-1 |
| P1T7: Logger + dev tools | 3 | Low | Foundation-1 |
| P1T8: Utilities (dice, strings, etc.) | 4 | Low | Foundation-2 |

**Deliverables**:
- ✅ Bun project initialized
- ✅ YAML files can be loaded
- ✅ Hot-reload works
- ✅ CLI tools functional

---

### Phase 2: Content Systems (Week 3-5) 🤖

**Focus**: Spell, skill, race, class systems

| Task | Hours | Complexity | Agent |
|------|-------|------------|-------|
| P2T1: Spell schema + validator | 6 | Medium | Content-1 |
| P2T2: Spell loader + engine | 8 | High | Content-1 |
| P2T3: Spell executor | 10 | High | Content-1 |
| P2T4: Skill schema + validator | 5 | Medium | Content-2 |
| P2T5: Skill loader + engine | 7 | High | Content-2 |
| P2T6: Skill improvement system | 6 | Medium | Content-2 |
| P2T7: Race schema + loader | 5 | Medium | Content-3 |
| P2T8: Class schema + loader | 5 | Medium | Content-3 |
| P2T9: Character creation flow | 8 | Medium | Content-3 |

**Deliverables**:
- ✅ Spells load from YAML
- ✅ Skills load from YAML
- ✅ Races/classes configurable
- ✅ All validators working

---

### Phase 3: World & Areas (Week 6-7) 🤖

**Focus**: Area loading, rooms, NPCs

| Task | Hours | Complexity | Agent |
|------|-------|------------|-------|
| P3T1: Room entity + schema | 6 | Medium | World-1 |
| P3T2: Area loader | 8 | High | World-1 |
| P3T3: Exit connections | 4 | Medium | World-1 |
| P3T4: NPC entity + schema | 6 | Medium | World-2 |
| P3T5: NPC spawning | 5 | Medium | World-2 |
| P3T6: Item entity + schema | 6 | Medium | World-2 |
| P3T7: Item spawning | 4 | Medium | World-2 |
| P3T8: Area reset system | 6 | Medium | World-1 |

**Deliverables**:
- ✅ Areas load from YAML
- ✅ Rooms connected properly
- ✅ NPCs spawn correctly
- ✅ Items spawn correctly

---

### Phase 4: Game Loop & Network (Week 8-9) 🤖

**Focus**: Player connections, game loop

| Task | Hours | Complexity | Agent |
|------|-------|------------|-------|
| P4T1: Game loop core | 6 | Medium | Core-1 |
| P4T2: Event system | 5 | Medium | Core-1 |
| P4T3: Telnet server | 8 | High | Network-1 |
| P4T4: WebSocket server | 6 | Medium | Network-1 |
| P4T5: Session management | 5 | Medium | Network-1 |
| P4T6: Login flow | 6 | Medium | Network-1 |
| P4T7: Player loader/saver | 8 | Medium | Data-2 |

**Deliverables**:
- ✅ Game loop running
- ✅ Players can connect
- ✅ Login works
- ✅ Player files save/load

---

### Phase 5: Combat & Magic (Week 10-11) 🤖

**Focus**: Combat engine, spell casting

| Task | Hours | Complexity | Agent |
|------|-------|------------|-------|
| P5T1: Combat manager | 8 | High | Combat-1 |
| P5T2: Hit/damage calculation | 6 | Medium | Combat-1 |
| P5T3: Combat round | 6 | Medium | Combat-1 |
| P5T4: Death/corpses | 5 | Medium | Combat-1 |
| P5T5: Spell casting system | 8 | High | Magic-1 |
| P5T6: Effect manager | 7 | High | Magic-1 |
| P5T7: Spell effects (damage, heal, buff) | 10 | High | Magic-1 |
| P5T8: Skill execution | 6 | Medium | Combat-2 |

**Deliverables**:
- ✅ Combat fully functional
- ✅ Spells cast correctly
- ✅ Effects apply properly
- ✅ Skills work

---

### Phase 6: Progression (Week 12) 🤖

**Focus**: Leveling, experience, remorting

| Task | Hours | Complexity | Agent |
|------|-------|------------|-------|
| P6T1: Experience system | 5 | Medium | Progress-1 |
| P6T2: Leveling system | 6 | Medium | Progress-1 |
| P6T3: Remort requirements checker | 5 | Medium | Progress-1 |
| P6T4: Remort execution | 8 | High | Progress-1 |
| P6T5: Prestige paths loader | 4 | Medium | Progress-1 |

**Deliverables**:
- ✅ XP and leveling work
- ✅ Remorting functional
- ✅ Prestige paths configurable

---

### Phase 7: Commands (Week 13-14) 🤖

**Focus**: All player/admin commands

| Task | Hours | Complexity | Agent |
|------|-------|------------|-------|
| P7T1: Command parser | 6 | Medium | Commands-1 |
| P7T2: Movement commands | 4 | Low | Commands-1 |
| P7T3: Info commands | 6 | Medium | Commands-1 |
| P7T4: Item commands | 8 | Medium | Commands-2 |
| P7T5: Combat commands | 5 | Medium | Commands-2 |
| P7T6: Magic commands | 5 | Medium | Commands-2 |
| P7T7: Social commands | 4 | Low | Commands-3 |
| P7T8: Admin commands | 10 | High | Commands-3 |

**Deliverables**:
- ✅ 50+ commands functional
- ✅ Admin tools working
- ✅ Help system complete

---

### Phase 8: Polish & Testing (Week 15-16) 🤖

**Focus**: Testing, docs, deployment

| Task | Hours | Complexity | Agent |
|------|-------|------------|-------|
| P8T1: Unit tests (80% coverage) | 20 | High | QA-1 |
| P8T2: Integration tests | 12 | Medium | QA-2 |
| P8T3: E2E tests | 10 | Medium | QA-2 |
| P8T4: Performance optimization | 8 | Medium | Core-2 |
| P8T5: Documentation | 12 | Medium | Docs-1 |
| P8T6: Deployment scripts | 6 | Medium | DevOps-1 |

**Deliverables**:
- ✅ Tests passing
- ✅ Documentation complete
- ✅ Ready for production

---

## Timeline Summary

| Phase | Duration | Agents | Focus |
|-------|----------|--------|-------|
| 1. Foundation | 2 weeks | 2 | Core infrastructure |
| 2. Content Systems | 3 weeks | 3 | Spells, skills, races |
| 3. World & Areas | 2 weeks | 2 | Area loading, NPCs |
| 4. Game Loop | 2 weeks | 2 | Network, login |
| 5. Combat & Magic | 2 weeks | 2 | Combat engine |
| 6. Progression | 1 week | 1 | Leveling, remorting |
| 7. Commands | 2 weeks | 3 | All commands |
| 8. Polish | 2 weeks | 3 | Testing, docs |
| **TOTAL** | **16 weeks** | **3-4 concurrent** | **4 months** |

---

## Success Metrics

### Functional Requirements
- ✅ Load 100+ spells from YAML
- ✅ Load 50+ skills from YAML
- ✅ Load 10+ races from YAML
- ✅ Load 5+ areas from YAML
- ✅ Support 3+ remort paths
- ✅ 50+ player commands
- ✅ 20+ admin commands

### Performance Requirements
- ✅ Command response: <50ms
- ✅ Spell casting: <100ms
- ✅ Area loading: <2 seconds
- ✅ Player save: <200ms
- ✅ Hot-reload: <1 second
- ✅ 100+ concurrent players

### Developer Experience
- ✅ Create new spell: 10 minutes
- ✅ Create new area: 30 minutes
- ✅ Add new skill: 15 minutes
- ✅ Hot-reload works instantly
- ✅ Validation catches all errors
- ✅ Documentation is auto-generated

---

## Content Migration Strategy

Since you're migrating content from another codebase **manually**, here's the recommended approach:

### Step 1: Create Content Templates

Start with small, working examples:

```
data/
├── spells/
│   ├── _template.yaml      # Copy this for new spells
│   ├── fireball.yaml       # Working example
│   └── heal.yaml           # Working example
├── skills/
│   ├── _template.yaml
│   └── bash.yaml
└── races/
    ├── _template.yaml
    └── human.yaml
```

### Step 2: Migrate Incrementally

Week-by-week migration plan:

**Week 1**: Core spells (5-10 essential spells)
**Week 2**: Core skills (5-10 essential skills)
**Week 3**: All races (however many you need)
**Week 4**: Starter area + newbie zone
**Week 5**: More spells (20+ total)
**Week 6**: More skills (20+ total)
**Week 7**: Mid-level areas
**Week 8**: High-level areas
**Week 9**: Remorting content
**Week 10**: Polish & balance

### Step 3: Validation Workflow

```bash
# 1. Create spell from template
cp data/spells/_template.yaml data/spells/fireball.yaml

# 2. Edit in your favorite editor
code data/spells/fireball.yaml

# 3. Validate
bun run validate:spell fireball

# 4. Test in-game
bun run dev
# Connect and type: cast fireball

# 5. Iterate until perfect
```

---

## File Organization Best Practices

### Spell Organization

```
data/spells/
├── _template.yaml
├── evocation/
│   ├── fireball.yaml
│   ├── lightning-bolt.yaml
│   └── meteor-swarm.yaml
├── healing/
│   ├── cure-light.yaml
│   ├── cure-serious.yaml
│   └── regeneration.yaml
├── utility/
│   ├── teleport.yaml
│   ├── fly.yaml
│   └── invisibility.yaml
└── README.md              # Spell creation guide
```

### Area Organization

```
data/areas/
├── newbie-zone/
│   ├── zone.yaml          # Zone metadata
│   ├── rooms.yaml         # All rooms
│   ├── npcs.yaml          # All NPCs
│   ├── items.yaml         # All items
│   ├── quests/
│   │   └── orientation.yaml
│   └── README.md          # Area notes
└── midgaard/
    └── ...
```

---

## Next Steps

### Immediate Actions

1. **Approve V3 Plan** ✅
2. **Set up Git repository**
3. **Define first 5 spells to migrate**
4. **Define first 3 skills to migrate**
5. **Define all races**
6. **Start Phase 1 with AI agents**

### First Sprint (Week 1-2)

**Human Tasks**:
- Create initial spell definitions (5 spells)
- Create initial skill definitions (3 skills)
- Create race definitions (all races)
- Review AI agent output

**AI Agent Tasks**:
- Set up project structure
- Implement YAML loaders
- Implement validators
- Implement hot-reload
- Create CLI tools

**Deliverable**: Working engine that loads your first 5 spells from YAML

---

## Questions?

1. **How many spells/skills are you migrating?**
2. **How many races?**
3. **How many areas initially?**
4. **What remorting mechanics do you want?** (levels? stat bonuses? new classes?)
5. **Ready to start with Phase 1?**

---

**This is the plan.** Clean slate, content-focused, TypeScript-native, AI agent-friendly.

**Ready to build?** 🚀
