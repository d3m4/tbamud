# WarDome → TypeScript MUD Engine V4
## Complete Migration Plan with Real Content Data

## Executive Summary

**Clean slate TypeScript MUD** based on WarDome content, designed for AI agent development.

### Actual Content Scale (From WarDome Analysis)
- ✅ **246 Spells** (extracted from spells.h)
- ✅ **84 Skills** (extracted from spells.h)
- ✅ **24 Races** (extracted from race.c with exact stats)
- ✅ **31+ Zones** (found in lib/world/wld)
- ✅ **Unlimited Remorting** (confirmed from code)

### Architecture Decisions
- ❌ **No DG Scripts** - TypeScript game logic
- ❌ **No OLC** - Modern builder tools (CLI/web)
- ✅ **File-based storage** - YAML/JSON only
- ✅ **Hot-reload** - Instant content updates
- ✅ **TypeScript team** - Built for TS developers
- 🤖 **AI agent driven** - Clear, testable tasks

### Timeline
**6 months** (24 weeks) with 3-4 concurrent AI agents

---

## Table of Contents

1. [Race System (24 Races)](#race-system)
2. [Spell System (246 Spells)](#spell-system)
3. [Skill System (84 Skills)](#skill-system)
4. [Remort System (Unlimited)](#remort-system)
5. [Combat System](#combat-system)
6. [World System](#world-system)
7. [Project Structure](#project-structure)
8. [AI Agent Tasks](#ai-agent-tasks)
9. [Timeline](#timeline)

---

## Race System

### All 24 Races (Exact WarDome Stats)

#### Starter Races (Available at Creation)

```yaml
# data/races/starter/human.yaml
id: race-human
name: Human
abbr: Hum
description: |
  Humans are the most adaptable and diverse race, with no particular
  strengths or weaknesses. Their versatility makes them suitable for
  any class or playstyle.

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

traits:
  - id: versatile
    name: Versatile
    description: "Humans can learn any skill or spell"

equipment_restrictions: []
class_affinity: []  # All classes equally viable
```

```yaml
# data/races/starter/drow.yaml
id: race-drow
name: Drow
abbr: Dro
description: |
  Dark elves from the Underdark, known for their agility and magical
  aptitude. They excel in stealth and dark magic.

stats:
  strength: 8
  dexterity: 13   # +4 DEX
  constitution: 8
  intelligence: 10
  wisdom: 13      # +4 WIS
  charisma: 8

size: medium
movement_speed: 30
remort_required: 0

traits:
  - id: infravision
    name: Infravision
    description: "Can see in the dark"
    mechanics:
      darkvision_range: 60

  - id: drow_magic
    name: Drow Magic
    description: "+5% to darkness-based spells"
    mechanics:
      spell_power_bonus:
        darkness: 0.05

equipment_restrictions: []
class_affinity: [mage, cleric]
```

```yaml
# data/races/starter/dwarf.yaml
id: race-dwarf
name: Dwarf
abbr: Dwa
description: |
  Hardy mountain folk known for their resilience and craftsmanship.
  Natural warriors and smiths.

stats:
  strength: 9
  dexterity: 7
  constitution: 11   # +2 CON
  intelligence: 9
  wisdom: 9
  charisma: 10

size: medium
movement_speed: 25  # Slower but steady

remort_required: 0

traits:
  - id: stout
    name: Stout
    description: "Resistant to poison and disease"
    mechanics:
      save_bonus:
        poison: 4
        disease: 4

  - id: stone_sense
    name: Stone Sense
    description: "Detect secret doors in stone"
    mechanics:
      detection_bonus:
        secret_doors: 0.3

equipment_restrictions: []
class_affinity: [warrior, cleric]
```

```yaml
# data/races/starter/elf.yaml
id: race-elf
name: Elf
abbr: Elf
description: |
  Graceful forest dwellers with affinity for magic and nature.
  Excellent archers and mages.

stats:
  strength: 9
  dexterity: 13      # +4 DEX
  constitution: 8
  intelligence: 10
  wisdom: 10
  charisma: 12       # +2 CHA

size: medium
movement_speed: 30
remort_required: 0

traits:
  - id: keen_senses
    name: Keen Senses
    description: "+2 to perception"
    mechanics:
      perception_bonus: 2

  - id: forest_stride
    name: Forest Stride
    description: "Move through forest terrain without penalty"

equipment_restrictions: []
class_affinity: [ranger, mage]
```

```yaml
# data/races/starter/ogre.yaml
id: race-ogre
name: Ogre
abbr: Ogr
description: |
  Massive brutish creatures of immense strength but limited intellect.
  Natural warriors and berserkers.

stats:
  strength: 12       # +3 STR
  dexterity: 9
  constitution: 9
  intelligence: 6    # -3 INT
  wisdom: 9
  charisma: 10

size: large
movement_speed: 30
remort_required: 0

traits:
  - id: powerful_build
    name: Powerful Build
    description: "Counts as Large for carrying capacity"
    mechanics:
      carry_capacity_multiplier: 1.5

  - id: thick_skin
    name: Thick Skin
    description: "Natural armor bonus"
    mechanics:
      ac_bonus: 2

equipment_restrictions:
  - small_armor  # Too big for small armor

class_affinity: [warrior, barbarian]
```

```yaml
# data/races/starter/orc.yaml
id: race-orc
name: Orc
abbr: Orc
description: |
  Savage tribal warriors known for their ferocity and endurance.
  Born for battle.

stats:
  strength: 13       # +4 STR
  dexterity: 11      # +2 DEX
  constitution: 13   # +4 CON
  intelligence: 6    # -3 INT
  wisdom: 9
  charisma: 8

size: medium
movement_speed: 30
remort_required: 0

traits:
  - id: savage_attacks
    name: Savage Attacks
    description: "Critical hits deal extra damage"
    mechanics:
      critical_damage_bonus: 1.5

  - id: relentless_endurance
    name: Relentless Endurance
    description: "Once per day, survive lethal damage at 1 HP"
    mechanics:
      death_save_once: true

equipment_restrictions: []
class_affinity: [warrior, barbarian]
```

```yaml
# data/races/starter/troll.yaml
id: race-troll
name: Troll
abbr: Tro
description: |
  Regenerating beasts with incredible vitality. Their wounds heal
  rapidly, making them nearly unstoppable.

stats:
  strength: 11
  dexterity: 11
  constitution: 13    # +4 CON
  intelligence: 7
  wisdom: 7
  charisma: 8

size: large
movement_speed: 30
remort_required: 0

traits:
  - id: regeneration
    name: Regeneration
    description: "Regenerate 2% HP per round"
    mechanics:
      hp_regen_bonus: 0.02

  - id: fire_weakness
    name: Fire Weakness
    description: "Take 50% more damage from fire"
    mechanics:
      damage_multiplier:
        fire: 1.5

equipment_restrictions: []
class_affinity: [warrior, barbarian]
```

```yaml
# data/races/starter/gith.yaml
id: race-gith
name: Gith
abbr: Git
description: |
  Psionic race from the Astral Plane. Masters of mind over matter
  with natural telepathic abilities.

stats:
  strength: 9
  dexterity: 9
  constitution: 7
  intelligence: 12    # +3 INT
  wisdom: 9
  charisma: 8

size: medium
movement_speed: 30
remort_required: 0

traits:
  - id: psionic
    name: Psionic
    description: "Natural telepathy and telekinesis"
    mechanics:
      mana_bonus: 50

  - id: astral_knowledge
    name: Astral Knowledge
    description: "+10% to INT-based skills"
    mechanics:
      skill_bonus:
        intelligence: 0.1

equipment_restrictions: []
class_affinity: [mage, psion]
```

```yaml
# data/races/starter/gnome.yaml
id: race-gnome
name: Gnome
abbr: Gno
description: |
  Small clever folk with natural curiosity and inventive minds.
  Excellent tinkerers and illusionists.

stats:
  strength: 9
  dexterity: 9
  constitution: 9
  intelligence: 12    # +3 INT
  wisdom: 9
  charisma: 10

size: small
movement_speed: 25
remort_required: 0

traits:
  - id: tinker
    name: Tinker
    description: "Can craft enhanced items"
    mechanics:
      crafting_bonus: 0.2

  - id: gnome_cunning
    name: Gnome Cunning
    description: "Advantage on INT/WIS saves"
    mechanics:
      save_bonus:
        intelligence: 2
        wisdom: 2

equipment_restrictions:
  - large_weapons

class_affinity: [mage, tinker]
```

```yaml
# data/races/starter/lizardman.yaml
id: race-lizardman
name: Lizardman
abbr: Liz
description: |
  Reptilian warriors from the swamps. Natural swimmers with
  thick scales providing protection.

stats:
  strength: 12       # +3 STR
  dexterity: 12      # +3 DEX
  constitution: 10
  intelligence: 7
  wisdom: 8
  charisma: 8

size: medium
movement_speed: 30
swim_speed: 40
remort_required: 0

traits:
  - id: natural_armor
    name: Natural Armor
    description: "Scaly skin provides AC bonus"
    mechanics:
      ac_bonus: 3

  - id: amphibious
    name: Amphibious
    description: "Can breathe underwater"

  - id: bite_attack
    name: Bite Attack
    description: "Natural bite attack (1d6 damage)"
    mechanics:
      natural_weapon:
        damage: "1d6"
        type: pierce

equipment_restrictions: []
class_affinity: [warrior, ranger]
```

```yaml
# data/races/starter/sea-elf.yaml
id: race-sea-elf
name: Sea Elf
abbr: Sea
description: |
  Aquatic elves from the depths. Masters of water magic with
  natural swimming ability.

stats:
  strength: 9
  dexterity: 9
  constitution: 8
  intelligence: 11
  wisdom: 12         # +3 WIS
  charisma: 14       # +4 CHA

size: medium
movement_speed: 30
swim_speed: 40
remort_required: 0

traits:
  - id: amphibious
    name: Amphibious
    description: "Can breathe underwater"

  - id: water_magic
    name: Water Magic
    description: "+10% to water-based spells"
    mechanics:
      spell_power_bonus:
        water: 0.1

  - id: friend_of_the_sea
    name: Friend of the Sea
    description: "Can communicate with aquatic creatures"

equipment_restrictions: []
class_affinity: [mage, cleric, druid]
```

```yaml
# data/races/starter/gorak.yaml
id: race-gorak
name: Gorak
abbr: Gor
description: |
  Strong tribal humanoids with fierce warrior culture.
  Honor-bound fighters.

stats:
  strength: 13       # +4 STR
  dexterity: 9
  constitution: 9
  intelligence: 8
  wisdom: 8
  charisma: 10

size: medium
movement_speed: 30
remort_required: 0

traits:
  - id: warrior_spirit
    name: Warrior Spirit
    description: "+5% damage in melee combat"
    mechanics:
      melee_damage_bonus: 0.05

  - id: honor_bound
    name: Honor Bound
    description: "Cannot flee from 1v1 combat"
    mechanics:
      flee_restriction: duel

equipment_restrictions: []
class_affinity: [warrior]
```

#### Remort Races (Unlock After First Remort)

```yaml
# data/races/remort/dunedain.yaml
id: race-dunedain
name: Dunedain
abbr: Dun
description: |
  Noble humans descended from ancient bloodlines. Enhanced humans
  with superior training and lineage.

stats:
  strength: 11       # +2 vs Human
  dexterity: 9
  constitution: 9
  intelligence: 9
  wisdom: 11         # +2 vs Human
  charisma: 10

size: medium
movement_speed: 30
remort_required: 1

traits:
  - id: noble_blood
    name: Noble Blood
    description: "Immune to fear effects"
    mechanics:
      immunity: [fear]

  - id: leadership
    name: Leadership
    description: "Party members gain +1 to all stats"
    mechanics:
      aura:
        radius: room
        effect:
          stat_bonus_all: 1

equipment_restrictions: []
class_affinity: [warrior, paladin]
```

```yaml
# data/races/remort/ancient-drow.yaml
id: race-ancient-drow
name: Ancient Drow
abbr: Anc
description: |
  Superior dark elves with centuries of magical knowledge.
  The pinnacle of drow evolution.

stats:
  strength: 8
  dexterity: 15      # +6 DEX (superior)
  constitution: 8
  intelligence: 10
  wisdom: 15         # +6 WIS (superior)
  charisma: 8

size: medium
movement_speed: 35  # Faster
remort_required: 1

traits:
  - id: superior_infravision
    name: Superior Infravision
    description: "Enhanced darkvision"
    mechanics:
      darkvision_range: 120

  - id: ancient_magic
    name: Ancient Magic
    description: "+15% to all spell damage"
    mechanics:
      spell_power_bonus:
        all: 0.15

  - id: spell_resistance
    name: Spell Resistance
    description: "+5 to all saving throws vs magic"
    mechanics:
      save_bonus:
        spell: 5

equipment_restrictions: []
class_affinity: [mage, cleric, sorcerer]
```

```yaml
# data/races/remort/naugrim.yaml
id: race-naugrim
name: Naugrim
abbr: Nau
description: |
  Ancient dwarves with legendary crafting skills and enhanced
  constitution. Masters of stone and metal.

stats:
  strength: 11       # +2 vs Dwarf
  dexterity: 7
  constitution: 13   # +4 CON (superior)
  intelligence: 9
  wisdom: 9
  charisma: 10

size: medium
movement_speed: 25
remort_required: 1

traits:
  - id: master_smith
    name: Master Smith
    description: "Can craft legendary items"
    mechanics:
      crafting_bonus: 0.5
      craft_legendary: true

  - id: mountain_resilience
    name: Mountain Resilience
    description: "Resistant to all physical damage"
    mechanics:
      damage_reduction:
        physical: 0.1

  - id: stone_skin
    name: Stone Skin
    description: "+5 natural AC"
    mechanics:
      ac_bonus: 5

equipment_restrictions: []
class_affinity: [warrior, blacksmith]
```

```yaml
# data/races/remort/high-elf.yaml
id: race-high-elf
name: High Elf
abbr: Hig
description: |
  Noble elves with superior magical and physical abilities.
  The aristocracy of elvenkind.

stats:
  strength: 9
  dexterity: 14      # +5 DEX
  constitution: 8
  intelligence: 10
  wisdom: 12         # +3 WIS
  charisma: 14       # +4 CHA

size: medium
movement_speed: 35
remort_required: 1

traits:
  - id: elven_accuracy
    name: Elven Accuracy
    description: "Reroll missed attacks once per round"
    mechanics:
      attack_reroll: true

  - id: high_magic
    name: High Magic
    description: "+10% to all magic"
    mechanics:
      spell_power_bonus:
        all: 0.1
      mana_bonus: 100

  - id: grace
    name: Grace
    description: "Cannot be knocked prone"
    mechanics:
      immunity: [prone]

equipment_restrictions: []
class_affinity: [mage, paladin, bard]
```

```yaml
# data/races/remort/hill-ogre.yaml
id: race-hill-ogre
name: Hill Ogre
abbr: Hil
description: |
  Massive ogres of enormous strength and size.
  The largest and strongest of ogrekin.

stats:
  strength: 14       # +5 STR (massive)
  dexterity: 10
  constitution: 10
  intelligence: 6
  wisdom: 9
  charisma: 10

size: large
movement_speed: 30
remort_required: 1

traits:
  - id: giant_strength
    name: Giant Strength
    description: "Deal double damage with 2-handed weapons"
    mechanics:
      weapon_damage_bonus:
        two_handed: 2.0

  - id: massive_frame
    name: Massive Frame
    description: "+200 HP"
    mechanics:
      hp_bonus: 200

  - id: unstoppable
    name: Unstoppable
    description: "Cannot be stunned or knocked back"
    mechanics:
      immunity: [stun, knockback]

equipment_restrictions:
  - small_armor
  - medium_armor

class_affinity: [warrior, barbarian]
```

```yaml
# data/races/remort/bugbear.yaml
id: race-bugbear
name: BugBear
abbr: Bug
description: |
  Elite goblinoid warriors with exceptional physical abilities.
  Stealthy despite their size.

stats:
  strength: 14       # +5 STR
  dexterity: 13      # +4 DEX
  constitution: 14   # +5 CON
  intelligence: 6
  wisdom: 9
  charisma: 8

size: medium
movement_speed: 30
remort_required: 1

traits:
  - id: brute
    name: Brute
    description: "Extra damage die on melee attacks"
    mechanics:
      melee_damage_bonus_dice: "1d6"

  - id: sneaky
    name: Sneaky
    description: "Can hide despite size"
    mechanics:
      stealth_bonus: 5

  - id: savage
    name: Savage
    description: "+10% critical hit chance"
    mechanics:
      critical_chance_bonus: 0.1

equipment_restrictions: []
class_affinity: [warrior, assassin]
```

```yaml
# data/races/remort/cave-troll.yaml
id: race-cave-troll
name: Cave Troll
abbr: Cav
description: |
  Underground trolls with enhanced regeneration and toughness.
  Nearly indestructible.

stats:
  strength: 12
  dexterity: 12
  constitution: 15   # +6 CON (incredible)
  intelligence: 7
  wisdom: 7
  charisma: 8

size: large
movement_speed: 30
remort_required: 1

traits:
  - id: superior_regeneration
    name: Superior Regeneration
    description: "Regenerate 5% HP per round"
    mechanics:
      hp_regen_bonus: 0.05

  - id: thick_hide
    name: Thick Hide
    description: "+10 natural AC"
    mechanics:
      ac_bonus: 10

  - id: fire_vulnerability
    name: Fire Vulnerability
    description: "Take 100% more damage from fire"
    mechanics:
      damage_multiplier:
        fire: 2.0

  - id: darkvision
    name: Darkvision
    description: "Perfect vision in darkness"
    mechanics:
      darkvision_range: 120

equipment_restrictions: []
class_affinity: [warrior, berserker]
```

```yaml
# data/races/remort/lich.yaml
id: race-lich
name: Lich
abbr: Lic
description: |
  Undead spellcasters who have transcended mortality.
  Masters of necromancy and dark magic.

stats:
  strength: 9
  dexterity: 9
  constitution: 9
  intelligence: 14   # +5 INT
  wisdom: 9
  charisma: 8

size: medium
movement_speed: 30
remort_required: 1

traits:
  - id: undead
    name: Undead
    description: "Immune to poison, disease, charm, sleep"
    mechanics:
      immunity: [poison, disease, charm, sleep]
      undead: true

  - id: necromantic_power
    name: Necromantic Power
    description: "+25% to necromancy spells"
    mechanics:
      spell_power_bonus:
        necromancy: 0.25

  - id: life_drain
    name: Life Drain
    description: "Heal for 10% of damage dealt"
    mechanics:
      lifesteal: 0.1

  - id: sunlight_weakness
    name: Sunlight Weakness
    description: "-50% stats in daylight"
    mechanics:
      daylight_penalty:
        all_stats: 0.5

equipment_restrictions: []
class_affinity: [necromancer, dark-mage]
```

```yaml
# data/races/remort/tinker.yaml
id: race-tinker
name: Tinker
abbr: Tin
description: |
  Master craftsmen gnomes with legendary invention skills.
  Can create mechanical wonders.

stats:
  strength: 9
  dexterity: 9
  constitution: 11
  intelligence: 12
  wisdom: 11
  charisma: 10

size: small
movement_speed: 25
remort_required: 1

traits:
  - id: master_inventor
    name: Master Inventor
    description: "Can craft unique mechanical items"
    mechanics:
      crafting_bonus: 1.0
      craft_unique: true

  - id: gadgeteer
    name: Gadgeteer
    description: "Summon mechanical pets"
    mechanics:
      summon_mechanical: true

  - id: explosive_expert
    name: Explosive Expert
    description: "+20% to explosive damage"
    mechanics:
      damage_bonus:
        explosive: 0.2

equipment_restrictions:
  - large_weapons
  - large_armor

class_affinity: [engineer, inventor]
```

```yaml
# data/races/remort/draconian.yaml
id: race-draconian
name: Draconian
abbr: Dra
description: |
  Dragon-descended warriors with draconic power.
  Possess breath weapons and tough scales.

stats:
  strength: 14       # +5 STR
  dexterity: 12      # +3 DEX
  constitution: 10
  intelligence: 7
  wisdom: 8
  charisma: 12       # +2 CHA

size: medium
movement_speed: 30
fly_speed: 60
remort_required: 1

traits:
  - id: dragon_scales
    name: Dragon Scales
    description: "+5 natural AC"
    mechanics:
      ac_bonus: 5

  - id: breath_weapon
    name: Breath Weapon
    description: "Fire breath attack (3d10 damage, 3 round cooldown)"
    mechanics:
      breath_weapon:
        damage: "3d10"
        element: fire
        cooldown: 3
        range: cone

  - id: wings
    name: Wings
    description: "Can fly"
    mechanics:
      flight: true

  - id: draconic_presence
    name: Draconic Presence
    description: "Enemies in range have -2 to hit"
    mechanics:
      aura:
        radius: 10
        effect:
          enemy_hit_penalty: 2

equipment_restrictions: []
class_affinity: [warrior, dragon-knight]
```

```yaml
# data/races/remort/high-sea-elf.yaml
id: race-high-sea-elf
name: High Sea Elf
abbr: Hse
description: |
  Superior aquatic elves with mastery over water and magic.
  Legendary among sea-folk.

stats:
  strength: 11
  dexterity: 9
  constitution: 8
  intelligence: 13   # +4 INT
  wisdom: 12         # +3 WIS
  charisma: 14       # +4 CHA

size: medium
movement_speed: 30
swim_speed: 60     # Superior
remort_required: 1

traits:
  - id: water_mastery
    name: Water Mastery
    description: "+25% to water spells"
    mechanics:
      spell_power_bonus:
        water: 0.25

  - id: oceanic_form
    name: Oceanic Form
    description: "Can transform into water (1/day)"
    mechanics:
      transform:
        type: water_elemental
        duration: 300  # 5 minutes
        cooldown: 86400  # 1 day

  - id: tsunami
    name: Tsunami
    description: "Summon tidal wave (1/day)"
    mechanics:
      special_ability:
        name: tsunami
        damage: "10d10"
        area: room
        cooldown: 86400

equipment_restrictions: []
class_affinity: [mage, cleric, sea-priest]
```

```yaml
# data/races/remort/archons.yaml
id: race-archons
name: Archons
abbr: Arc
description: |
  Celestial beings of law and good. Blessed with divine power
  and righteous might.

stats:
  strength: 13       # +4 STR
  dexterity: 11      # +2 DEX
  constitution: 9
  intelligence: 10
  wisdom: 8
  charisma: 10

size: medium
movement_speed: 30
fly_speed: 60
remort_required: 1

traits:
  - id: celestial
    name: Celestial
    description: "Immune to charm and fear"
    mechanics:
      immunity: [charm, fear]

  - id: divine_aura
    name: Divine Aura
    description: "Party members gain +3 to saves"
    mechanics:
      aura:
        radius: room
        effect:
          save_bonus: 3

  - id: smite_evil
    name: Smite Evil
    description: "Deal double damage to evil creatures"
    mechanics:
      damage_multiplier:
        vs_evil: 2.0

  - id: light_bearer
    name: Light Bearer
    description: "Emit light in 20ft radius"
    mechanics:
      light_radius: 20

  - id: wings
    name: Wings
    description: "Can fly"
    mechanics:
      flight: true

equipment_restrictions: []
class_affinity: [paladin, cleric, holy-warrior]
```

### Race System Implementation

```typescript
// src/entities/race.ts
interface RaceDefinition {
  id: string;
  name: string;
  abbr: string;
  description: string;

  stats: {
    strength: number;
    dexterity: number;
    constitution: number;
    intelligence: number;
    wisdom: number;
    charisma: number;
  };

  size: 'small' | 'medium' | 'large';
  movement_speed: number;
  swim_speed?: number;
  fly_speed?: number;

  remort_required: number;  // 0 = starter, 1+ = remort only

  traits: RaceTrait[];
  equipment_restrictions: string[];
  class_affinity: string[];
}

interface RaceTrait {
  id: string;
  name: string;
  description: string;
  mechanics?: RaceTraitMechanics;
}

interface RaceTraitMechanics {
  // Combat bonuses
  ac_bonus?: number;
  hp_bonus?: number;
  mana_bonus?: number;
  hp_regen_bonus?: number;

  // Damage modifiers
  damage_multiplier?: Record<string, number>;
  damage_bonus?: Record<string, number>;
  melee_damage_bonus?: number;
  spell_power_bonus?: Record<string, number>;

  // Saving throws
  save_bonus?: Record<string, number>;

  // Special abilities
  immunity?: string[];
  darkvision_range?: number;
  flight?: boolean;

  // Auras (affect party members)
  aura?: {
    radius: string | number;
    effect: Record<string, any>;
  };
}

// src/content/race-engine.ts
class RaceEngine {
  private races = new Map<string, RaceDefinition>();

  async loadRaces(directory: string): Promise<void> {
    // Load all YAML files from data/races/
    const starterRaces = await this.loadDirectory(`${directory}/starter`);
    const remortRaces = await this.loadDirectory(`${directory}/remort`);

    for (const race of [...starterRaces, ...remortRaces]) {
      await this.validateRace(race);
      this.races.set(race.id, race);
    }

    console.log(`✅ Loaded ${this.races.size} races`);
  }

  getAvailableRaces(remortLevel: number): RaceDefinition[] {
    return Array.from(this.races.values())
      .filter(race => race.remort_required <= remortLevel)
      .sort((a, b) => a.name.localeCompare(b.name));
  }

  applyRaceStats(character: Character, race: RaceDefinition): void {
    // Apply base stats from race
    character.baseStats = { ...race.stats };

    // Apply traits
    for (const trait of race.traits) {
      if (trait.mechanics) {
        this.applyTraitMechanics(character, trait.mechanics);
      }
    }

    // Set size and movement
    character.size = race.size;
    character.movementSpeed = race.movement_speed;
    if (race.swim_speed) character.swimSpeed = race.swim_speed;
    if (race.fly_speed) character.flySpeed = race.fly_speed;
  }
}
```

---

## Spell System

### Spell Categories & Distribution

**Total**: 246 spells across multiple schools

#### Core Spells (50 Essential)

These are the **most frequently used** spells that should be implemented first:

```yaml
# data/spells/offensive/fireball.yaml
id: spell-fireball
name: Fireball
school: evocation
element: fire
type: offensive

description: |
  A roiling ball of flame erupts from your hands, incinerating
  everything in its path.

level: 15
mana_cost: 35
cast_time: 2.0  # seconds
cooldown: 0     # No cooldown

targeting:
  type: enemy
  range: room
  max_targets: 1

effects:
  - type: damage
    element: fire
    formula: "8d6 + level"
    save: reflex
    save_reduces: half  # Half damage on save

classes:
  mage: 15
  sorcerer: 14
  pyromancer: 12

messages:
  cast_self: "&RYou hurl a massive &Yfireball&R!&n"
  cast_room: "&R$n hurls a massive &Yfireball&R!&n"
  hit_target: "&RThe fireball &YENGULFS&R you!&n"
  hit_room: "&RThe fireball &YENGULFS&R $N!&n"
  miss: "The fireball sails past $N harmlessly."

sound_effects:
  cast: "fireball_whoosh.wav"
  hit: "fireball_impact.wav"
```

```yaml
# data/spells/healing/cure-critic.yaml
id: spell-cure-critic
name: Cure Critical Wounds
school: healing
type: healing

description: |
  Channel divine energy to heal severe wounds.

level: 15
mana_cost: 30
cast_time: 1.5
cooldown: 0

targeting:
  type: ally_or_self
  range: touch
  max_targets: 1

effects:
  - type: heal
    formula: "5d8 + level"

classes:
  cleric: 15
  paladin: 18
  druid: 16

messages:
  cast_self: "You channel divine healing energy!"
  cast_room: "$n channels divine healing energy!"
  hit_target: "You feel &Gmuch better&n!"
  hit_other: "$N looks &Gmuch better&n!"

sound_effects:
  cast: "heal_major.wav"
```

```yaml
# data/spells/utility/teleport.yaml
id: spell-teleport
name: Teleport
school: conjuration
type: utility

description: |
  Instantly transport yourself to a random location.

level: 20
mana_cost: 50
cast_time: 3.0
cooldown: 10.0  # 10 second cooldown

targeting:
  type: self
  range: self
  max_targets: 1

effects:
  - type: teleport
    destination: random
    restrictions:
      - no_teleport_rooms
      - no_private_rooms
      - no_death_rooms
      - open_zones_only

classes:
  mage: 20
  sorcerer: 18

messages:
  cast_self: "You slowly fade out of existence..."
  cast_room: "$n slowly fades out of existence and is gone."
  arrive_room: "$n slowly fades into existence."

sound_effects:
  cast: "teleport_out.wav"
  arrive: "teleport_in.wav"
```

#### Custom WarDome Spells

These are unique to WarDome and should be preserved:

```yaml
# data/spells/custom/death-scythe.yaml
id: spell-death-scythe
name: Death Scythe
school: necromancy
type: summoning

description: |
  Death itself sends its scythe to aid you in battle. The weapon
  grows more powerful with your experience and remorts.

level: 30
mana_cost: 100
cast_time: 2.0
cooldown: 0
duration: null  # Permanent until removed

targeting:
  type: self
  range: self

requirements:
  - condition: not_wielding
    message: "You cannot cast this spell while wielding something."

effects:
  - type: summon_weapon
    item_vnum: 99  # Death Scythe template
    slot: wield
    properties:
      damage_dice: 2
      damage_sides: "level + (remorts * 7)"
      weight: 1
      level_requirement: "caster_level"
      flags: [magic, !rent, !drop]

scaling:
  remort_bonus: 7  # +7 damage sides per remort

classes:
  necromancer: 30
  dark-knight: 35

messages:
  cast_self: "&KDeath sends its scythe to help you.&n"
  cast_room: "&KA dark scythe materializes in $n's hands.&n"
  fade: "&KThe scythe dissolves into shadow.&n"

sound_effects:
  cast: "death_whisper.wav"
```

```yaml
# data/spells/custom/peace.yaml
id: spell-peace
name: Peace
school: enchantment
type: control

description: |
  Calm the hearts of all combatants, ending violence in the area.
  Evil beings find this spell much harder to master.

level: 25
mana_cost: 75
cast_time: 1.0
cooldown: 30.0

targeting:
  type: room
  range: room
  max_targets: all

requirements:
  - condition: not_evil
    message: "You are too much evil."

effects:
  - type: stop_combat
    targets: all_in_room
    save: will
    dc: "10 + caster_level"

restrictions:
  - nocharm_mobs  # Some NPCs can't be calmed
  - lower_level_only  # Only affects creatures <= caster level

alignment_bonus:
  good: 0      # Always works
  neutral: 50  # 50% chance to fail
  evil: 100    # Cannot cast

classes:
  cleric: 25
  paladin: 28
  priest: 22

messages:
  cast_self: "You try to stop the fight."
  cast_room: "$n tries to stop the fight."
  success_target: "You stop fighting."
  success_room: "$n stops fighting."
  fail: "You fail to calm the violence."

sound_effects:
  cast: "peace_chime.wav"
```

```yaml
# data/spells/custom/simulacrum.yaml
id: spell-simulacrum
name: Simulacrum
school: illusion
type: summoning

description: |
  Create a weaker copy of yourself to fight alongside you.
  The simulacrum has half your stats and will follow your commands.

level: 35
mana_cost: 150
cast_time: 4.0
cooldown: 60.0
duration: null  # Until dismissed or killed

targeting:
  type: self
  range: self

requirements:
  - condition: can_have_follower
    max_followers: 3
    message: "You can't have any more followers."

effects:
  - type: summon_clone
    template: mob_simulacrum  # vnum 29
    stats:
      hp: "caster_hp * 0.5"
      hitroll: "caster_hitroll * 0.5"
      damroll: "caster_damroll * 0.5"
      ac: "caster_ac"
      level: "caster_level"
      damage: "level d 1"  # level d1 damage

    properties:
      name: "caster_name"
      short_desc: "caster_name"
      sex: "caster_sex"
      charmed: true
      loyalty: 100

failure_chance: 25  # 25% chance to fail

classes:
  illusionist: 35
  mage: 40

messages:
  cast_self: "You make a copy of yourself."
  cast_room: "A copy of $n materializes!"
  fail: "You failed to create the simulacrum."

sound_effects:
  cast: "summon_clone.wav"
```

```yaml
# data/spells/custom/fear.yaml
id: spell-fear
name: Fear
school: enchantment
type: control

description: |
  Radiate an aura of terror, causing all enemies in the room to flee.
  Creatures flee a number of rooms based on spell level.

level: 28
mana_cost: 80
cast_time: 2.0
cooldown: 20.0

targeting:
  type: room
  range: room
  max_targets: all_enemies

effects:
  - type: fear
    flee_rooms: "level / 60"  # 1 room per 60 levels
    save: will
    dc: "10 + caster_level"

restrictions:
  - int_check: "caster_int > target_dex"  # Caster INT vs target DEX
  - level_check: "caster_level >= target_level"
  - no_immortals

on_save:
  message_target: "$n is unaffected by the fear!"
  message_caster: "Your victim is not afraid of the likes of you!"
  side_effect: aggro_on_fail  # NPCs will attack on successful save

on_fail:
  message_target: "You flee in terror!"
  message_room: "$n flees in terror!"

classes:
  illusionist: 28
  necromancer: 25
  dark-mage: 26

messages:
  cast_self: "You radiate an aura of fear into the room!"
  cast_room: "$n is surrounded by an aura of fear!"

sound_effects:
  cast: "scream.wav"
```

```yaml
# data/spells/custom/farsight.yaml
id: spell-farsight
name: Farsight
school: divination
type: utility

description: |
  See through the eyes of another player, viewing their location
  and surroundings as if you were there.

level: 22
mana_cost: 40
cast_time: 2.0
cooldown: 10.0

targeting:
  type: player
  range: unlimited
  max_targets: 1

restrictions:
  - level_check: "target_level <= caster_level + 3"
  - not_dead
  - same_dimension  # Cannot cross zone boundaries with NOSUMMON

effects:
  - type: remote_vision
    duration: instant
    show_room: true
    show_contents: true
    show_characters: true
    show_exits: false

classes:
  mage: 22
  cleric: 25
  seer: 18

messages:
  cast_self: "&CYou concentrate and see the world with other eyes...&n"
  fail_dimension: "You failed because $N is in another dimension."
  fail_level: "You failed because $N is too powerful."

sound_effects:
  cast: "vision.wav"
```

```yaml
# data/spells/custom/mana-sword.yaml
id: spell-mana-sword
name: Mana Sword
school: evocation
type: transmutation

description: |
  Transform a magical staff into a powerful sword infused with
  your mana. The sword's power scales with your level.

level: 25
mana_cost: 60
cast_time: 2.5
cooldown: 0
duration: null  # Permanent

targeting:
  type: object
  range: inventory
  max_targets: 1

requirements:
  - condition: object_is_staff
    message: "You cannot turn this equipment into a mana sword."
  - condition: object_is_magic
    message: "The staff must be magical."

effects:
  - type: transform_object
    from: staff
    to: sword
    template: item_mana_sword  # vnum 11
    properties:
      name: "mana sword {caster_name}"
      short_desc: "The mana sword of {caster_name}"
      long_desc: "A sword made with {caster_name}'s magic powers is lying here."

      damage_dice: 1
      damage_sides: "level * 1.4"

      bonuses:
        hitroll: "2 + (level >= 18 ? 1 : 0)"
        damroll: "2 + (level >= 20 ? 1 : 0)"

      level_requirement: "caster_level"
      flags: [magic]

alignment_color:
  good: blue
  evil: red
  neutral: yellow

classes:
  mage: 25
  battlemage: 20
  spellsword: 18

messages:
  cast_self: "You create $p."
  cast_room: "$n creates $p."
  color_good: "$p glows blue."
  color_evil: "$p glows red."
  color_neutral: "$p glows yellow."

sound_effects:
  cast: "transmute.wav"
```

```yaml
# data/spells/custom/call-night.yaml
id: spell-call-night
name: Call Night
school: transmutation
type: utility

description: |
  Draw a dark mantle across the sky, turning day into night.
  Affects the entire world.

level: 35
mana_cost: 100
cast_time: 3.0
cooldown: 300.0  # 5 minute cooldown

targeting:
  type: world
  range: global

requirements:
  - condition: not_night
    message: "You cannot cast this spell at night."

effects:
  - type: change_time
    time: night
    scope: global

classes:
  necromancer: 35
  dark-mage: 38
  vampire-lord: 30

messages:
  cast_self: "You call forth the darkness!"
  broadcast: "&bA &Kdark&b mantle covers the &nsky&b.&n"

sound_effects:
  cast: "darkness_falls.wav"
```

```yaml
# data/spells/custom/call-daylight.yaml
id: spell-call-daylight
name: Call Daylight
school: evocation
type: utility

description: |
  Call forth the sun, turning night into day.
  Affects the entire world.

level: 35
mana_cost: 100
cast_time: 3.0
cooldown: 300.0

targeting:
  type: world
  range: global

requirements:
  - condition: not_day
    message: "You cannot cast this spell during the day."

effects:
  - type: change_time
    time: day
    scope: global

classes:
  cleric: 35
  paladin: 38
  sun-priest: 30

messages:
  cast_self: "You call forth the daylight!"
  broadcast: "&YA shining &nlight &Ycovers the &Csky&Y.&n"

sound_effects:
  cast: "daybreak.wav"
```

```yaml
# data/spells/custom/storm-sky.yaml
id: spell-storm-sky
name: Storm Sky
school: evocation
type: utility

description: |
  Summon a massive storm across the world, bringing lightning
  and thunder.

level: 32
mana_cost: 80
cast_time: 3.0
cooldown: 300.0

targeting:
  type: world
  range: global

requirements:
  - condition: not_storm
    message: "You cannot cast this spell during the storm."

effects:
  - type: change_weather
    weather: storm
    scope: global

classes:
  mage: 32
  druid: 28
  storm-caller: 25

messages:
  cast_self: "You summon a great storm!"
  broadcast: "&CA big &Bstorm &Cappears upon the skies.&n"

sound_effects:
  cast: "thunder_crash.wav"
  broadcast: "thunder7.wav"
```

```yaml
# data/spells/custom/astral-projection.yaml
id: spell-astral-projection
name: Astral Projection
school: conjuration
type: utility

description: |
  Project your consciousness across the astral plane to appear
  at another player's location.

level: 30
mana_cost: 75
cast_time: 2.5
cooldown: 15.0

targeting:
  type: player
  range: unlimited

restrictions:
  - not_teleportable_room
  - not_arena
  - not_different_dimension
  - target_exists

effects:
  - type: teleport_to_player
    remove_rooted: true  # Remove ROOTED affect

classes:
  mage: 30
  psion: 25
  astral-walker: 22

messages:
  cast_self: "You project your consciousness across the planes..."
  cast_room: "$n slowly fades out of existence and is gone."
  arrive_room: "$n slowly fades into existence."
  target_room: "$n appears before you!"
  fail: "You cannot go there."

sound_effects:
  cast: "astral_out.wav"
  arrive: "astral_in.wav"
```

```yaml
# data/spells/custom/oghma.yaml
id: spell-oghma
name: Oghma's Knowledge
school: divination
type: utility

description: |
  The ultimate identify spell. Reveals detailed information about
  a target including estimated damage output, attack rates, and
  hidden statistics.

level: 40
mana_cost: 50
cast_time: 2.0
cooldown: 5.0

targeting:
  type: object_or_character
  range: room

effects:
  - type: identify_enhanced
    show_all: true
    show_hidden_stats: true
    calculate_damage: true
    show_gold: true  # For characters
    show_experience: true
    show_attack_rates: true

classes:
  mage: 40
  sage: 35

messages:
  cast_self: "You feel deeply informed..."

output:
  object: |
    Object: {name}
    Type: {type}
    Weight: {weight}kg, Value: {value}, Level: {level}, Remorts: {remorts}
    AC: {ac}
    Damage: {damage_dice}d{damage_sides} (avg: {avg_damage})
    Affects: {affects_list}

  character: |
    Name: {name}
    Level: {level}, Remort: {remorts}
    HP: {hp}/{max_hp}, Mana: {mana}/{max_mana}, Moves: {moves}/{max_moves}
    AC: {ac}, Hitroll: {hitroll}, Damroll: {damroll}
    Gold: {gold}, Experience: {experience}
    ATT2: {second_attack}%, ATT3: {third_attack}%, ATT4: {fourth_attack}%
    Estimated Damage: {estimated_damage}/round
```

#### All 246 Spells (by Category)

**Offensive** (60 spells):
1. Burning Hands (5)
2. Magic Missile (32)
3. Shocking Grasp (37)
4. Chill Touch (8)
5. Color Spray (10)
6. Lightning Bolt (30)
7. Fireball (26)
8. Call Lightning (6)
9. Harm (27)
10. Dispel Evil (22)
11. Dispel Good (46)
12. Earthquake (23)
13. Energy Drain (25)
14. Fear (custom)
15. ... (46 more)

**Healing** (25 spells):
1. Cure Light (16)
2. Cure Critic (15)
3. Heal (28)
4. Group Heal (48)
5. Remove Poison (43)
6. ... (20 more)

**Defensive** (30 spells):
1. Armor (1)
2. Bless (3)
3. Sanctuary (36)
4. Prot From Evil (34)
5. ... (26 more)

**Utility** (80 spells):
1. Teleport (2)
2. Word of Recall (42)
3. Summon (40)
4. Locate Object (31)
5. Create Food (12)
6. Create Water (13)
7. Control Weather (11)
8. Enchant Weapon (24)
9. Identify (custom)
10. Farsight (custom)
11. Call Night (custom)
12. Call Daylight (custom)
13. Storm Sky (custom)
14. ... (67 more)

**Control** (25 spells):
1. Charm (7)
2. Sleep (38)
3. Blindness (4)
4. Curse (17)
5. Peace (custom)
6. ... (20 more)

**Summoning** (16 spells):
1. Animate Dead (45)
2. Clone (9)
3. Simulacrum (custom)
4. Death Scythe (custom)
5. Mana Sword (custom)
6. ... (11 more)

**Detection** (10 spells):
1. Detect Align (18)
2. Detect Invis (19)
3. Detect Magic (20)
4. Detect Poison (21)
5. Sense Life (44)
6. ... (5 more)

### Spell System Implementation

```typescript
// src/content/spell-engine.ts
interface SpellDefinition {
  id: string;
  name: string;
  school: SpellSchool;
  element?: Element;
  type: SpellType;
  description: string;

  level: number;
  mana_cost: number | string;  // "20 + level * 2" for scaling
  cast_time: number;           // seconds
  cooldown: number;            // seconds
  duration?: number | null;    // seconds, null = permanent

  targeting: SpellTargeting;
  requirements?: SpellRequirement[];
  restrictions?: SpellRestriction[];
  effects: SpellEffect[];

  scaling?: SpellScaling;

  classes: Record<string, number>;  // class: min_level

  messages: SpellMessages;
  sound_effects?: Record<string, string>;
}

type SpellSchool =
  | 'evocation' | 'conjuration' | 'transmutation' | 'illusion'
  | 'enchantment' | 'divination' | 'necromancy' | 'healing';

type Element =
  | 'fire' | 'cold' | 'lightning' | 'acid' | 'poison'
  | 'holy' | 'shadow' | 'nature' | 'arcane';

type SpellType =
  | 'offensive' | 'healing' | 'defensive' | 'utility'
  | 'control' | 'summoning' | 'detection' | 'transmutation';

interface SpellTargeting {
  type: 'self' | 'ally' | 'enemy' | 'ally_or_self'
        | 'object' | 'room' | 'world' | 'player';
  range: 'self' | 'touch' | 'room' | 'adjacent'
         | 'zone' | 'unlimited' | 'global';
  max_targets?: number | 'all' | 'all_enemies' | 'all_allies';
}

interface SpellEffect {
  type: 'damage' | 'heal' | 'affect' | 'summon' | 'teleport'
        | 'transform' | 'dispel' | 'buff' | 'debuff'
        | 'fear' | 'charm' | 'stun' | 'blind' | 'poison';

  formula?: string;     // "8d6 + level"
  element?: Element;
  duration?: number;

  save?: SavingThrow;
  save_reduces?: 'half' | 'negates' | 'none';
  dc?: string | number;  // "10 + caster_level"
}

type SavingThrow = 'fortitude' | 'reflex' | 'will' | 'spell' | 'para';

interface SpellScaling {
  remort_bonus?: number;      // Bonus per remort
  level_scaling?: string;      // Formula: "level * 1.5"
  damage_per_level?: string;   // "+1d6 per 5 levels"
}

interface SpellMessages {
  cast_self: string;
  cast_room?: string;
  hit_target?: string;
  hit_room?: string;
  hit_other?: string;
  miss?: string;
  fail?: string;
  save?: string;
  [key: string]: string | undefined;
}

class SpellEngine {
  private spells = new Map<string, SpellDefinition>();
  private cooldowns = new Map<string, Map<string, number>>();  // player -> spell -> timestamp

  async loadSpells(directory: string): Promise<void> {
    const categories = [
      'offensive', 'healing', 'defensive', 'utility',
      'control', 'summoning', 'detection', 'custom'
    ];

    let totalLoaded = 0;

    for (const category of categories) {
      const files = await this.findYamlFiles(`${directory}/${category}`);

      for (const file of files) {
        const spell = await this.parseSpellYaml(file);
        await this.validateSpell(spell);
        this.spells.set(spell.id, spell);
        totalLoaded++;
      }
    }

    console.log(`✅ Loaded ${totalLoaded} spells`);
  }

  async castSpell(
    caster: Character,
    spellId: string,
    target?: Character | GameObject,
    targetRoom?: Room
  ): Promise<SpellResult> {
    const spell = this.spells.get(spellId);
    if (!spell) {
      return { success: false, reason: 'Spell not found' };
    }

    // Check requirements
    if (!this.checkRequirements(caster, spell, target)) {
      return { success: false, reason: 'Requirements not met' };
    }

    // Check cooldown
    if (this.isOnCooldown(caster, spellId)) {
      const remaining = this.getCooldownRemaining(caster, spellId);
      return { success: false, reason: `Spell on cooldown (${remaining}s remaining)` };
    }

    // Check mana
    const manaCost = this.calculateManaCost(caster, spell);
    if (caster.mana < manaCost) {
      return { success: false, reason: 'Not enough mana' };
    }

    // Deduct mana
    caster.mana -= manaCost;

    // Add cast time (async)
    await this.delay(spell.cast_time * 1000);

    // Execute spell effects
    const results: EffectResult[] = [];
    for (const effect of spell.effects) {
      const result = await this.executeEffect(caster, target, effect, spell);
      results.push(result);
    }

    // Set cooldown
    if (spell.cooldown > 0) {
      this.setCooldown(caster, spellId, spell.cooldown);
    }

    // Send messages
    this.sendSpellMessages(caster, target, spell, results);

    // Play sound effects
    if (spell.sound_effects) {
      this.playSoundEffects(caster, spell.sound_effects);
    }

    return {
      success: true,
      results,
      manaCost,
    };
  }

  private calculateManaCost(caster: Character, spell: SpellDefinition): number {
    if (typeof spell.mana_cost === 'number') {
      return spell.mana_cost;
    }

    // Evaluate formula: "20 + level * 2"
    const context = {
      level: caster.level,
      remorts: caster.remorts,
      intelligence: caster.stats.intelligence,
    };

    return this.evaluateFormula(spell.mana_cost, context);
  }

  private async executeEffect(
    caster: Character,
    target: Character | GameObject | undefined,
    effect: SpellEffect,
    spell: SpellDefinition
  ): Promise<EffectResult> {
    switch (effect.type) {
      case 'damage':
        return this.executeDamageEffect(caster, target as Character, effect, spell);

      case 'heal':
        return this.executeHealEffect(caster, target as Character, effect, spell);

      case 'teleport':
        return this.executeTeleportEffect(caster, effect, spell);

      case 'summon':
        return this.executeSummonEffect(caster, effect, spell);

      case 'affect':
        return this.executeAffectEffect(caster, target as Character, effect, spell);

      default:
        throw new Error(`Unknown effect type: ${effect.type}`);
    }
  }

  private executeDamageEffect(
    caster: Character,
    target: Character,
    effect: SpellEffect,
    spell: SpellDefinition
  ): EffectResult {
    if (!target) {
      return { success: false, reason: 'No target' };
    }

    // Calculate base damage from formula
    let damage = this.rollDamage(effect.formula!, caster);

    // Apply scaling
    if (spell.scaling?.remort_bonus) {
      damage += caster.remorts * spell.scaling.remort_bonus;
    }

    // Apply element modifiers
    if (effect.element) {
      damage = this.applyElementalModifiers(damage, effect.element, target);
    }

    // Saving throw
    if (effect.save) {
      const saved = this.makeSavingThrow(target, effect.save, effect.dc, caster);

      if (saved) {
        if (effect.save_reduces === 'half') {
          damage = Math.floor(damage / 2);
        } else if (effect.save_reduces === 'negates') {
          damage = 0;
        }
      }
    }

    // Apply damage
    target.hp -= damage;

    return {
      success: true,
      damage,
      target: target.name,
      saved: effect.save ? this.makeSavingThrow(target, effect.save, effect.dc, caster) : false,
    };
  }

  private rollDamage(formula: string, caster: Character): number {
    // Parse formula: "8d6 + level"
    // Returns rolled damage

    const match = formula.match(/(\d+)d(\d+)(?:\s*\+\s*(.+))?/);
    if (!match) return 0;

    const [, numDice, diceSize, bonus] = match;

    let damage = 0;
    for (let i = 0; i < parseInt(numDice); i++) {
      damage += this.rollDice(1, parseInt(diceSize));
    }

    if (bonus) {
      const context = { level: caster.level, remorts: caster.remorts };
      damage += this.evaluateFormula(bonus, context);
    }

    return damage;
  }
}
```

### Spell Loading & Hot Reload

```typescript
// src/core/hot-reload.ts
class SpellHotReloader {
  private watcher: FSWatcher;

  async startWatching(spellDir: string): Promise<void> {
    for await (const event of watch(spellDir, { recursive: true })) {
      if (event.filename?.endsWith('.yaml')) {
        await this.handleSpellChange(event.filename);
      }
    }
  }

  private async handleSpellChange(filename: string): Promise<void> {
    console.log(`🔄 Spell file changed: ${filename}`);

    try {
      const spell = await gameServer.spellEngine.reloadSpell(filename);

      console.log(`✅ Reloaded spell: ${spell.name}`);

      // Notify online admins
      gameServer.broadcast({
        type: 'spell-reload',
        spell: spell.id,
        name: spell.name,
      }, { adminOnly: true });

    } catch (error) {
      console.error(`❌ Failed to reload spell: ${error.message}`);
    }
  }
}
```

---

## Skill System

### All 84 Skills (Organized by Type)

#### Combat Skills (23 skills)

```yaml
# data/skills/combat/backstab.yaml
id: skill-backstab
name: Backstab
type: combat
category: stealth-attack

description: |
  Strike from the shadows, dealing massive damage to an unsuspecting foe.
  Must be behind target and wielding a piercing weapon.

mechanics:
  level: 5
  energy_cost: 20
  cooldown: 8.0
  position_required: standing
  target: enemy

requirements:
  - condition: wielding_pierce_weapon
    message: "You need a piercing weapon to backstab!"

  - condition: target_not_fighting
    message: "You can't backstab someone who's ready for you!"

  - condition: behind_target
    message: "You must be behind your target!"

effects:
  - type: damage
    multiplier: 3.0          # 3x normal damage
    bonus_per_skill: 0.1     # +0.1x per 10 skill points
    critical_chance: 0.25    # 25% chance for critical
    critical_multiplier: 2.0 # 2x on critical

skill_check:
  difficulty: medium
  stat: dexterity

improvement:
  base_chance: 0.05  # 5% chance to improve on use
  max_skill: 95
  difficulty: medium
  practice_cost: 2   # Practice sessions needed

messages:
  success: "&RYou viciously BACKSTAB $N!&n"
  room: "&R$n viciously BACKSTABS $N!&n"
  fail: "You botch your backstab attempt!"
  critical: "&RYour blade finds a VITAL ORGAN!&n"
  no_weapon: "You need a piercing weapon!"

classes:
  thief: 5
  assassin: 3
  rogue: 5

sound_effects:
  success: "backstab.wav"
  critical: "critical_stab.wav"
```

```yaml
# data/skills/combat/bash.yaml
id: skill-bash
name: Bash
type: combat
category: warrior

description: |
  Smash your opponent with your shield, stunning them briefly
  and dealing moderate damage.

mechanics:
  level: 8
  energy_cost: 15
  cooldown: 6.0
  position_required: standing
  target: enemy

requirements:
  - condition: wielding_shield
    message: "You need a shield to bash!"

effects:
  - type: damage
    multiplier: 1.5

  - type: stun
    duration: 2.0     # 2 second stun
    chance: 0.7       # 70% chance

  - type: knockdown
    chance: 0.3       # 30% chance to knock prone

skill_check:
  difficulty: medium
  stat: strength
  vs_stat: dexterity  # Target's DEX for defense

improvement:
  base_chance: 0.05
  max_skill: 95
  difficulty: easy
  practice_cost: 1

messages:
  success: "You send $N sprawling with a powerful bash!"
  room: "$n sends $N sprawling with a powerful bash!"
  stun: "$N is STUNNED!"
  fail: "$N dodges your bash!"
  no_shield: "You need a shield to bash!"

classes:
  warrior: 8
  paladin: 10
  knight: 8

sound_effects:
  success: "shield_bash.wav"
  stun: "stun.wav"
```

```yaml
# data/skills/combat/kick.yaml
id: skill-kick
name: Kick
type: combat
category: warrior

description: |
  A swift kick to deal extra damage in combat.

mechanics:
  level: 1
  energy_cost: 10
  cooldown: 3.0
  position_required: standing
  target: enemy

effects:
  - type: damage
    formula: "1d8 + (skill / 10)"
    bonus_stat: strength

skill_check:
  difficulty: easy
  stat: dexterity

improvement:
  base_chance: 0.08  # Easy to improve
  max_skill: 95
  difficulty: easy
  practice_cost: 1

messages:
  success: "You kick $N in the solar plexus!"
  room: "$n kicks $N in the solar plexus!"
  fail: "Your kick misses $N!"

classes:
  warrior: 1
  monk: 1
  all: 10  # Everyone can learn, but at higher level

sound_effects:
  success: "kick.wav"
```

```yaml
# data/skills/combat/disarm.yaml
id: skill-disarm
name: Disarm
type: combat
category: warrior

description: |
  Knock the weapon from your opponent's hands.

mechanics:
  level: 15
  energy_cost: 20
  cooldown: 10.0
  position_required: standing
  target: enemy

requirements:
  - condition: target_wielding_weapon
    message: "Your opponent isn't wielding a weapon!"

effects:
  - type: disarm
    chance: "0.5 + (skill / 200)"  # 50-95% chance

skill_check:
  difficulty: hard
  stat: dexterity
  vs_stat: strength

improvement:
  base_chance: 0.03
  max_skill: 95
  difficulty: hard
  practice_cost: 3

messages:
  success: "You disarm $N, sending $S weapon flying!"
  room: "$n disarms $N!"
  victim: "Your weapon is knocked from your hands!"
  fail: "You fail to disarm $N!"

classes:
  warrior: 15
  weaponmaster: 10

sound_effects:
  success: "disarm.wav"
```

```yaml
# data/skills/combat/berzerk.yaml
id: skill-berzerk
name: Berzerk
type: combat
category: barbarian

description: |
  Enter a berserker rage, increasing damage but reducing AC.

mechanics:
  level: 20
  energy_cost: 50
  cooldown: 60.0
  duration: 30.0
  position_required: standing
  target: self

effects:
  - type: buff
    duration: 30.0
    bonuses:
      damage: +50%
      hitroll: +5
      ac: -10  # Worse AC
      immunity: [fear, charm]

  - type: debuff
    duration: 30.0
    drawbacks:
      cannot_flee: true
      cannot_cast: true

skill_check:
  difficulty: medium
  stat: constitution

improvement:
  base_chance: 0.04
  max_skill: 90
  difficulty: medium
  practice_cost: 3

messages:
  activate: "&RYou fly into a BERSERKER RAGE!&n"
  room: "&R$n flies into a BERSERKER RAGE!&n"
  end: "Your rage subsides."

classes:
  barbarian: 20
  berserker: 15

sound_effects:
  activate: "rage_start.wav"
  end: "rage_end.wav"
```

**More Combat Skills** (continued with same YAML pattern):
- Rescue (307) - Take hits for ally
- Combo (311) - Multi-hit combo
- Shield Block (312) - Block with shield
- Critical Attack (317) - Critical hit skill
- Circle Around (326) - Flanking attack
- Second Stab (327) - Second backstab
- Thrash (341) - Wild attack
- Blast (343) - Explosive strike
- Headbash (349) - Headbutt
- Escape (350) - Combat escape

#### Multiple Attack Skills

```yaml
# data/skills/combat/second-attack.yaml
id: skill-second-attack
name: Second Attack
type: combat
category: attacks

description: |
  Train to make a second attack each combat round.

mechanics:
  level: 10
  passive: true  # Always active when learned

effects:
  - type: extra_attack
    chance: "skill / 100"  # 0-95% chance based on skill
    number: 1

skill_check:
  difficulty: medium

improvement:
  base_chance: 0.05
  max_skill: 95
  difficulty: medium
  practice_cost: 2

classes:
  warrior: 10
  ranger: 12
  monk: 8

messages:
  learn: "You learn to attack twice per round!"
```

```yaml
# data/skills/combat/third-attack.yaml
id: skill-third-attack
name: Third Attack
type: combat
category: attacks

description: |
  Master combat to make three attacks per round.

mechanics:
  level: 25
  passive: true
  requires: skill-second-attack

effects:
  - type: extra_attack
    chance: "skill / 100"
    number: 2

improvement:
  base_chance: 0.04
  max_skill: 90
  difficulty: hard
  practice_cost: 3

classes:
  warrior: 25
  weaponmaster: 20

messages:
  learn: "You master the art of triple strikes!"
```

```yaml
# data/skills/combat/fourth-attack.yaml
id: skill-fourth-attack
name: Fourth Attack
type: combat
category: attacks

description: |
  Legendary combat mastery allows four attacks per round.

mechanics:
  level: 40
  passive: true
  requires: skill-third-attack

effects:
  - type: extra_attack
    chance: "skill / 100"
    number: 3

improvement:
  base_chance: 0.03
  max_skill: 85
  difficulty: expert
  practice_cost: 5

classes:
  warrior: 40
  weaponmaster: 35
  blademaster: 30

messages:
  learn: "You achieve legendary combat speed!"
```

#### Stealth Skills

```yaml
# data/skills/stealth/hide.yaml
id: skill-hide
name: Hide
type: utility
category: stealth

description: |
  Conceal yourself in shadows, becoming invisible to others.

mechanics:
  level: 5
  energy_cost: 0
  cooldown: 0
  position_required: standing

effects:
  - type: stealth
    duration: until_detected
    detection_difficulty: "skill / 100"

skill_check:
  difficulty: medium
  stat: dexterity
  modifiers:
    darkness: +20
    light: -20
    indoors: +10

improvement:
  base_chance: 0.06
  max_skill: 95
  difficulty: easy
  practice_cost: 1

messages:
  success: "You attempt to hide yourself."
  fail: "You fail to conceal yourself."
  detected: "You are discovered!"

classes:
  thief: 5
  ranger: 8
  assassin: 3

sound_effects:
  success: "stealth.wav"
```

```yaml
# data/skills/stealth/sneak.yaml
id: skill-sneak
name: Sneak
type: utility
category: stealth

description: |
  Move silently without being detected.

mechanics:
  level: 5
  energy_cost: 0
  cooldown: 0
  passive: true
  position_required: standing

effects:
  - type: silent_movement
    detection_difficulty: "skill / 100"

skill_check:
  difficulty: medium
  stat: dexterity

improvement:
  base_chance: 0.06
  max_skill: 95
  difficulty: easy
  practice_cost: 1

messages:
  activate: "You start moving silently."
  deactivate: "You stop sneaking."
  detected: "Your movements alert $N!"

classes:
  thief: 5
  ranger: 8
  assassin: 3
```

```yaml
# data/skills/stealth/steal.yaml
id: skill-steal
name: Steal
type: utility
category: stealth

description: |
  Pickpocket items or gold from another character.

mechanics:
  level: 8
  energy_cost: 15
  cooldown: 5.0
  target: character

requirements:
  - condition: target_not_fighting
    message: "You can't steal from someone in combat!"

effects:
  - type: steal
    target_type: [gold, item]
    detection_chance: "1.0 - (skill / 100)"

skill_check:
  difficulty: hard
  stat: dexterity
  vs_stat: perception

improvement:
  base_chance: 0.04
  max_skill: 95
  difficulty: hard
  practice_cost: 2

messages:
  success: "You successfully steal from $N!"
  fail: "You fail to steal from $N!"
  detected: "$n tried to steal from you!"

consequences:
  detected: mark_as_thief  # Flagged as thief

classes:
  thief: 8
  rogue: 10

sound_effects:
  success: "coins.wav"
```

```yaml
# data/skills/stealth/spy.yaml
id: skill-spy
name: Spy
type: utility
category: stealth

description: |
  Spy on conversations in adjacent rooms.

mechanics:
  level: 15
  energy_cost: 10
  cooldown: 0
  duration: 60  # 1 minute
  position_required: standing

effects:
  - type: eavesdrop
    range: adjacent
    hear_says: true
    hear_tells: false
    hear_whispers: true

skill_check:
  difficulty: medium
  stat: wisdom

improvement:
  base_chance: 0.05
  max_skill: 90
  difficulty: medium
  practice_cost: 2

messages:
  activate: "You start spying on nearby rooms."
  deactivate: "You stop spying."
  hear: "[SPY] $n says: $t"

classes:
  thief: 15
  spy: 10
  assassin: 12
```

```yaml
# data/skills/stealth/peek.yaml
id: skill-peek
name: Peek
type: utility
category: stealth

description: |
  Peek at another character's inventory and equipment.

mechanics:
  level: 10
  energy_cost: 10
  cooldown: 3.0
  target: character

effects:
  - type: reveal_inventory
    detection_chance: "0.5 - (skill / 200)"

skill_check:
  difficulty: medium
  stat: dexterity
  vs_stat: wisdom

improvement:
  base_chance: 0.05
  max_skill: 95
  difficulty: medium
  practice_cost: 2

messages:
  success: "You peek at $N's belongings..."
  fail: "You can't quite see what $N has."
  detected: "$n is peeking at your inventory!"

classes:
  thief: 10
  rogue: 12
```

#### Defensive Skills

```yaml
# data/skills/defensive/parry.yaml
id: skill-parry
name: Parry
type: combat
category: defensive

description: |
  Deflect incoming attacks with your weapon.

mechanics:
  level: 10
  passive: true
  chance: "skill / 100"

effects:
  - type: block_attack
    chance: "skill / 100"
    max_per_round: 2

requirements:
  - condition: wielding_weapon
    message: "You need a weapon to parry!"

skill_check:
  difficulty: medium
  stat: dexterity

improvement:
  base_chance: 0.05
  max_skill: 95
  difficulty: medium
  practice_cost: 2

messages:
  success: "You parry $N's attack!"
  room: "$n parries $N's attack!"

classes:
  warrior: 10
  paladin: 12
  duelist: 5

sound_effects:
  success: "sword_clash.wav"
```

```yaml
# data/skills/defensive/dodge.yaml
id: skill-dodge
name: Dodge
type: combat
category: defensive

description: |
  Dodge out of the way of incoming attacks.

mechanics:
  level: 8
  passive: true

effects:
  - type: avoid_attack
    chance: "skill / 100"
    ac_bonus: "skill / 10"  # Up to +9 AC

skill_check:
  difficulty: medium
  stat: dexterity

improvement:
  base_chance: 0.05
  max_skill: 95
  difficulty: medium
  practice_cost: 2

messages:
  success: "You dodge $N's attack!"
  room: "$n dodges out of the way!"

classes:
  thief: 8
  monk: 5
  ranger: 10

sound_effects:
  success: "whoosh.wav"
```

```yaml
# data/skills/defensive/tumble.yaml
id: skill-tumble
name: Tumble
type: utility
category: defensive

description: |
  Perform acrobatic rolls to avoid attacks and move quickly.

mechanics:
  level: 15
  passive: true

effects:
  - type: avoid_attack
    chance: "skill / 200"  # Additional dodge chance

  - type: avoid_trip
    immunity: [knockdown, prone]
    chance: "skill / 100"

skill_check:
  difficulty: hard
  stat: dexterity

improvement:
  base_chance: 0.04
  max_skill: 90
  difficulty: hard
  practice_cost: 3

messages:
  success: "You tumble away from danger!"
  room: "$n tumbles acrobatically!"

classes:
  monk: 15
  acrobat: 10
  thief: 18

sound_effects:
  success: "roll.wav"
```

#### Weapon Expertise Skills

```yaml
# data/skills/weapons/slash.yaml
id: skill-slash
name: Slashing Weapons
type: combat
category: weapon-expertise

description: |
  Proficiency with slashing weapons (swords, axes).

mechanics:
  level: 1
  passive: true

effects:
  - type: weapon_proficiency
    weapon_types: [sword, axe, scimitar]
    hit_bonus: "skill / 20"    # Up to +4 hit
    damage_bonus: "skill / 25"  # Up to +3 damage

improvement:
  base_chance: 0.05
  max_skill: 95
  difficulty: easy
  practice_cost: 1
  improve_on_hit: true

classes:
  warrior: 1
  all: 5

messages:
  improve: "You improve your slashing technique!"
```

**More Weapon Skills** (same pattern):
- Pierce (342) - Piercing weapons
- Bludgeon (336) - Bludgeoning weapons
- Slash Expert (333) - Expert slashing
- Pierce Expert (335) - Expert piercing
- Bludgeon Expert (332) - Expert bludgeoning
- Sabre (322) - Sabre expertise
- Stab (345) - Stabbing
- Punch (344) - Punching
- Hit (331) - Basic attacks

#### Combat Styles

```yaml
# data/skills/styles/savage.yaml
id: skill-style-savage
name: Savage Fighting Style
type: combat
category: style

description: |
  An aggressive fighting style that maximizes damage at the
  cost of defense.

mechanics:
  level: 20
  stance: true  # Only one style active at a time
  toggle: true

effects:
  - type: buff
    bonuses:
      damage: +25%
      critical_chance: +10%

  - type: debuff
    penalties:
      ac: -5
      defense: -15%

skill_check:
  difficulty: medium

improvement:
  base_chance: 0.04
  max_skill: 90
  difficulty: medium
  practice_cost: 3

messages:
  activate: "&RYou adopt a savage fighting stance!&n"
  deactivate: "You relax your stance."

classes:
  barbarian: 20
  berserker: 15
  warrior: 25

sound_effects:
  activate: "stance_savage.wav"
```

```yaml
# data/skills/styles/aiming.yaml
id: skill-style-aiming
name: Aiming Fighting Style
type: combat
category: style

description: |
  A precise fighting style focused on accuracy and critical hits.

mechanics:
  level: 20
  stance: true
  toggle: true

effects:
  - type: buff
    bonuses:
      hitroll: +5
      critical_chance: +15%
      critical_multiplier: +0.5

skill_check:
  difficulty: medium

improvement:
  base_chance: 0.04
  max_skill: 90
  difficulty: medium
  practice_cost: 3

messages:
  activate: "&YYou focus on precise strikes!&n"
  deactivate: "You stop focusing."

classes:
  ranger: 20
  duelist: 15
  warrior: 25

sound_effects:
  activate: "stance_focus.wav"
```

```yaml
# data/skills/styles/battlecasting.yaml
id: skill-style-battlecasting
name: Battlecasting Style
type: combat
category: style

description: |
  A hybrid fighting style that allows casting spells while
  engaged in melee combat.

mechanics:
  level: 25
  stance: true
  toggle: true

effects:
  - type: ability
    allow_casting_in_combat: true
    cast_time_reduction: 25%

  - type: debuff
    penalties:
      spell_power: -10%  # Slightly weaker spells
      melee_damage: -10%  # Slightly weaker attacks

skill_check:
  difficulty: hard

improvement:
  base_chance: 0.03
  max_skill: 85
  difficulty: hard
  practice_cost: 4

messages:
  activate: "&MYou harmonize magic and melee!&n"
  deactivate: "You stop battlecasting."

classes:
  battlemage: 25
  spellsword: 20
  eldritch-knight: 22

sound_effects:
  activate: "stance_magic.wav"
```

#### Utility Skills

```yaml
# data/skills/utility/track.yaml
id: skill-track
name: Track
type: utility
category: survival

description: |
  Follow the trail of another player or NPC.

mechanics:
  level: 10
  energy_cost: 20
  cooldown: 5.0
  target: name

effects:
  - type: pathfinding
    show_direction: true
    max_range: "skill / 10"  # Up to 9 rooms

skill_check:
  difficulty: medium
  stat: wisdom
  modifiers:
    outdoors: +10
    city: -10

improvement:
  base_chance: 0.05
  max_skill: 95
  difficulty: medium
  practice_cost: 2

messages:
  success: "You sense a trail leading $T..."
  fail: "You can't pick up the trail."
  lost: "You lose the trail."

classes:
  ranger: 10
  druid: 12
  hunter: 5

sound_effects:
  success: "track.wav"
```

```yaml
# data/skills/utility/scan.yaml
id: skill-scan
name: Scan
type: utility
category: perception

description: |
  Look into adjacent rooms to see what's there.

mechanics:
  level: 10
  energy_cost: 5
  cooldown: 3.0

effects:
  - type: remote_vision
    range: adjacent
    show_characters: true
    show_objects: false
    detail_level: "skill / 100"

skill_check:
  difficulty: easy
  stat: wisdom

improvement:
  base_chance: 0.06
  max_skill: 95
  difficulty: easy
  practice_cost: 1

messages:
  start: "You scan the area..."

classes:
  ranger: 10
  scout: 5
  all: 15

sound_effects:
  use: "scan.wav"
```

```yaml
# data/skills/utility/first-aid.yaml
id: skill-first-aid
name: First Aid
type: utility
category: healing

description: |
  Apply bandages to heal minor wounds outside of combat.

mechanics:
  level: 5
  energy_cost: 10
  cooldown: 30.0
  target: ally_or_self
  position_required: resting

requirements:
  - condition: not_in_combat
    message: "You can't apply first aid in combat!"

effects:
  - type: heal
    formula: "2d6 + (skill / 10)"
    over_time: false

skill_check:
  difficulty: easy
  stat: wisdom

improvement:
  base_chance: 0.06
  max_skill: 95
  difficulty: easy
  practice_cost: 1

messages:
  success: "You apply bandages to $N's wounds."
  target: "$n applies bandages to your wounds."
  fail: "Your first aid attempt fails."

classes:
  all: 5

sound_effects:
  success: "bandage.wav"
```

```yaml
# data/skills/utility/swim.yaml
id: skill-swim
name: Swimming
type: utility
category: survival

description: |
  Swim through water rooms without drowning.

mechanics:
  level: 1
  passive: true

effects:
  - type: water_movement
    move_cost_reduction: "skill / 100"
    drown_resistance: "skill / 100"

skill_check:
  difficulty: easy
  stat: constitution

improvement:
  base_chance: 0.05
  max_skill: 95
  difficulty: easy
  practice_cost: 1
  improve_on_use: true

messages:
  improve: "You're getting better at swimming!"

classes:
  all: 1
```

```yaml
# data/skills/utility/vitalize-health.yaml
id: skill-vitalize-health
name: Vitalize Health
type: utility
category: regeneration

description: |
  Increase your natural HP regeneration.

mechanics:
  level: 15
  passive: true

effects:
  - type: hp_regen
    bonus: "skill / 200"  # Up to +47.5% regen

improvement:
  base_chance: 0.04
  max_skill: 95
  difficulty: medium
  practice_cost: 3

messages:
  learn: "Your body regenerates health more quickly!"

classes:
  monk: 15
  warrior: 20
  cleric: 18
```

```yaml
# data/skills/utility/vitalize-mana.yaml
id: skill-vitalize-mana
name: Vitalize Mana
type: utility
category: regeneration

description: |
  Increase your natural mana regeneration.

mechanics:
  level: 15
  passive: true

effects:
  - type: mana_regen
    bonus: "skill / 200"  # Up to +47.5% regen

improvement:
  base_chance: 0.04
  max_skill: 95
  difficulty: medium
  practice_cost: 3

messages:
  learn: "Your mana regenerates more quickly!"

classes:
  mage: 15
  cleric: 18
  sorcerer: 12
```

```yaml
# data/skills/utility/pick-lock.yaml
id: skill-pick-lock
name: Pick Lock
type: utility
category: stealth

description: |
  Pick locked doors and containers.

mechanics:
  level: 5
  energy_cost: 15
  cooldown: 5.0
  target: door_or_container

effects:
  - type: unlock
    chance: "skill / 100"
    difficulty_modifier: true  # Lock difficulty affects chance

requirements:
  - condition: has_lockpicks
    message: "You need lockpicks!"

skill_check:
  difficulty: hard
  stat: dexterity

improvement:
  base_chance: 0.04
  max_skill: 95
  difficulty: hard
  practice_cost: 2

messages:
  success: "*click* You pick the lock!"
  fail: "You fail to pick the lock."
  no_lock: "There's nothing to pick!"

classes:
  thief: 5
  rogue: 5

sound_effects:
  success: "lock_click.wav"
  fail: "lock_rattle.wav"
```

```yaml
# data/skills/utility/hand-damage.yaml
id: skill-hand-damage
name: Hand to Hand Combat
type: combat
category: unarmed

description: |
  Deal increased damage when fighting unarmed.

mechanics:
  level: 10
  passive: true

effects:
  - type: unarmed_damage
    bonus: "1 + (skill / 50)"  # +1 to +19 damage

requirements:
  - condition: not_wielding
    auto_check: true

improvement:
  base_chance: 0.05
  max_skill: 95
  difficulty: medium
  practice_cost: 2
  improve_on_hit: true

messages:
  improve: "Your unarmed strikes become more deadly!"

classes:
  monk: 10
  brawler: 5
  all: 20

sound_effects:
  hit: "punch.wav"
```

**More Utility Skills**:
- Suicide (325) - Self-destruct (removes from game)
- Stroke (306) - Precise strike
- White Gas (324) - Smoke screen

---

## Remort System

### Unlimited Remorting with Scaling

```yaml
# data/config/remorting.yaml
remort_system:
  enabled: true
  max_remorts: null  # Unlimited!

  requirements:
    min_level: 50     # Must be max level
    quests: []        # No quest requirements

  reset_on_remort:
    level: 1
    experience: 0
    skills: true      # Reset skill levels
    spells: true      # Reset spell knowledge

  retention:
    stats: 0          # Don't keep old stats
    skills: 0         # Don't keep skill levels
    equipment: true   # Keep equipment (if meets new requirements)

  bonuses_per_remort:
    # Stats
    stats:
      strength: 2
      dexterity: 2
      constitution: 2
      intelligence: 2
      wisdom: 2
      charisma: 2

    # Vitals
    hp: 100
    mana: 50
    moves: 50

    # Combat
    hitroll: 1
    damroll: 1
    damage_percent: 5    # +5% damage
    ac: -2               # -2 AC (better)

    # Magic
    spell_power: 3       # +3% spell damage
    mana_regen: 2        # +2% mana regen
    hp_regen: 2          # +2% HP regen

    # Experience
    exp_needed_increase: 10  # +10% XP needed per remort

  # Unlock systems
  unlocks:
    remort_1:
      - remort_races    # Access to 12 remort races
      - remort_title    # Special titles

    remort_5:
      - prestige_skills # Advanced skills

    remort_10:
      - legendary_items # Can use legendary items

    remort_20:
      - epic_spells     # Epic-level spells

  # Titles by remort count
  titles:
    1: "the Reborn"
    2: "the Twice-Born"
    3: "the Thrice-Born"
    5: "the Immortal"
    10: "the Eternal"
    15: "the Legendary"
    20: "the Mythic"
    25: "the Ascended"
    30: "the Transcendent"
    50: "the Godlike"
    100: "the Avatar"
```

### Remort Implementation

```typescript
// src/systems/progression/remorting.ts
interface RemortConfig {
  enabled: boolean;
  max_remorts: number | null;
  requirements: RemortRequirements;
  reset_on_remort: RemortReset;
  retention: RemortRetention;
  bonuses_per_remort: RemortBonuses;
  unlocks: Record<number, string[]>;
  titles: Record<number, string>;
}

interface RemortBonuses {
  stats: {
    strength: number;
    dexterity: number;
    constitution: number;
    intelligence: number;
    wisdom: number;
    charisma: number;
  };

  hp: number;
  mana: number;
  moves: number;

  hitroll: number;
  damroll: number;
  damage_percent: number;
  ac: number;

  spell_power: number;
  mana_regen: number;
  hp_regen: number;

  exp_needed_increase: number;
}

class RemortingSystem {
  private config: RemortConfig;

  async canRemort(player: Player): Promise<{ can: boolean; reason?: string }> {
    // Check level
    if (player.level < this.config.requirements.min_level) {
      return {
        can: false,
        reason: `You must be level ${this.config.requirements.min_level} to remort.`
      };
    }

    // Check max remorts (if any)
    if (this.config.max_remorts !== null &&
        player.remorts >= this.config.max_remorts) {
      return {
        can: false,
        reason: `You have reached the maximum remort count.`
      };
    }

    return { can: true };
  }

  async remort(player: Player): Promise<void> {
    const canRemort = await this.canRemort(player);
    if (!canRemort.can) {
      throw new Error(canRemort.reason);
    }

    // Store current state for confirmation
    const oldLevel = player.level;
    const oldRemorts = player.remorts;
    const oldRace = player.race;

    // Reset level and XP
    player.level = 1;
    player.experience = 0;

    // Increment remort count
    player.remorts++;

    // Apply bonuses
    this.applyRemortBonuses(player);

    // Reset skills if configured
    if (this.config.reset_on_remort.skills) {
      player.skills = {};
    }

    // Reset spells if configured
    if (this.config.reset_on_remort.spells) {
      player.spells = {};
    }

    // Check equipment validity
    if (this.config.retention.equipment) {
      await this.validateEquipment(player);
    }

    // Apply unlock
    if (this.config.unlocks[player.remorts]) {
      this.applyUnlocks(player, player.remorts);
    }

    // Update title
    if (this.config.titles[player.remorts]) {
      player.title = this.config.titles[player.remorts];
    }

    // Save player
    await this.savePlayer(player);

    // Broadcast
    this.broadcastRemort(player, oldLevel, oldRemorts);
  }

  private applyRemortBonuses(player: Player): void {
    const bonuses = this.config.bonuses_per_remort;
    const remorts = player.remorts;

    // Apply stat bonuses
    player.bonuses.stats.strength += bonuses.stats.strength * remorts;
    player.bonuses.stats.dexterity += bonuses.stats.dexterity * remorts;
    player.bonuses.stats.constitution += bonuses.stats.constitution * remorts;
    player.bonuses.stats.intelligence += bonuses.stats.intelligence * remorts;
    player.bonuses.stats.wisdom += bonuses.stats.wisdom * remorts;
    player.bonuses.stats.charisma += bonuses.stats.charisma * remorts;

    // Apply vital bonuses
    player.bonuses.hp += bonuses.hp * remorts;
    player.bonuses.mana += bonuses.mana * remorts;
    player.bonuses.moves += bonuses.moves * remorts;

    // Apply combat bonuses
    player.bonuses.hitroll += bonuses.hitroll * remorts;
    player.bonuses.damroll += bonuses.damroll * remorts;
    player.bonuses.damage_multiplier += (bonuses.damage_percent / 100) * remorts;
    player.bonuses.ac += bonuses.ac * remorts;

    // Apply magic bonuses
    player.bonuses.spell_power += (bonuses.spell_power / 100) * remorts;
    player.bonuses.mana_regen += (bonuses.mana_regen / 100) * remorts;
    player.bonuses.hp_regen += (bonuses.hp_regen / 100) * remorts;

    // Calculate new XP needed
    player.exp_needed_multiplier = 1 +
      (bonuses.exp_needed_increase / 100) * remorts;
  }

  getRemortBonusDisplay(remorts: number): string {
    const bonuses = this.config.bonuses_per_remort;

    const totalBonuses = {
      str: bonuses.stats.strength * remorts,
      dex: bonuses.stats.dexterity * remorts,
      con: bonuses.stats.constitution * remorts,
      int: bonuses.stats.intelligence * remorts,
      wis: bonuses.stats.wisdom * remorts,
      cha: bonuses.stats.charisma * remorts,

      hp: bonuses.hp * remorts,
      mana: bonuses.mana * remorts,
      moves: bonuses.moves * remorts,

      hitroll: bonuses.hitroll * remorts,
      damroll: bonuses.damroll * remorts,
      damage: bonuses.damage_percent * remorts,

      spell_power: bonuses.spell_power * remorts,
    };

    return `
&WRemort Bonuses (${remorts} remorts):&n

&CStats:&n
  STR: &G+${totalBonuses.str}&n  DEX: &G+${totalBonuses.dex}&n  CON: &G+${totalBonuses.con}&n
  INT: &G+${totalBonuses.int}&n  WIS: &G+${totalBonuses.wis}&n  CHA: &G+${totalBonuses.cha}&n

&CVitals:&n
  HP: &G+${totalBonuses.hp}&n  Mana: &G+${totalBonuses.mana}&n  Moves: &G+${totalBonuses.moves}&n

&CCombat:&n
  Hit: &G+${totalBonuses.hitroll}&n  Dam: &G+${totalBonuses.damroll}&n  Damage: &G+${totalBonuses.damage}%&n

&CMagic:&n
  Spell Power: &G+${totalBonuses.spell_power}%&n
`.trim();
  }
}
```

### Remort Commands

```typescript
// src/commands/player/remort.command.ts
@Command({
  name: 'remort',
  aliases: ['reborn', 'prestige'],
  description: 'Remort to start over with permanent bonuses',
  minLevel: 50,
})
class RemortCommand {
  async execute(ch: Character, args: string[]): Promise<void> {
    const remortSys = gameServer.remortingSystem;

    // Show remort info
    if (!args.length) {
      const canRemort = await remortSys.canRemort(ch as Player);

      ch.send(`
&W╔════════════════════════════════════════════╗&n
&W║           REMORT SYSTEM                    ║&n
&W╚════════════════════════════════════════════╝&n

${canRemort.can ? '&GYou are eligible to remort!&n' : `&R${canRemort.reason}&n`}

&WCurrent Status:&n
  Level: ${ch.level}
  Remorts: ${(ch as Player).remorts}
  Race: ${ch.race.name}

${remortSys.getRemortBonusDisplay((ch as Player).remorts + 1)}

&WWhat happens when you remort:&n
  • Reset to level 1
  • Gain permanent stat bonuses
  • Gain permanent HP/mana/moves
  • Unlock remort races (if first remort)
  • Keep your equipment (if requirements met)
  • XP required increases by 10%

&YType 'remort confirm' to remort.&n
      `);
      return;
    }

    // Confirm remort
    if (args[0].toLowerCase() === 'confirm') {
      const canRemort = await remortSys.canRemort(ch as Player);

      if (!canRemort.can) {
        ch.send(canRemort.reason);
        return;
      }

      // Do remort
      ch.send('&WYou begin the remorting process...&n\n');

      await remortSys.remort(ch as Player);

      ch.send(`
&G╔════════════════════════════════════════════╗&n
&G║       REMORT SUCCESSFUL!                   ║&n
&G╚════════════════════════════════════════════╝&n

You have been reborn as a level 1 character!

${remortSys.getRemortBonusDisplay((ch as Player).remorts)}

${(ch as Player).remorts === 1 ? '&Y** Remort races are now available! **&n\n' : ''}

Good luck on your journey!
      `);
    }
  }
}
```

---

## Combat System

### Damage Calculation (From WarDome Code)

```typescript
// src/systems/combat/damage-calculator.ts
class DamageCalculator {
  /**
   * Calculate total damage output for a character
   * Based on WarDome's spell_oghma damage calculation
   */
  calculateDamage(attacker: Character, target: Character): DamageResult {
    let baseDamage = 0;

    // Base damage from damroll (80% of damroll)
    baseDamage = attacker.damroll * 0.8;

    // Weapon damage
    const weapon = attacker.equipment.wielding;
    if (weapon && weapon.type === ItemType.WEAPON) {
      // Roll weapon dice
      const weaponDamage = this.rollDice(
        weapon.damageDice,
        weapon.damageSides
      );

      // Apply weapon condition (0-100%)
      const conditionedDamage = Math.floor(
        (weaponDamage * weapon.condition) / 100
      );

      baseDamage += conditionedDamage;

    } else {
      // Unarmed damage
      if (!attacker.isNPC) {
        // Player unarmed
        const handDamage = attacker.getSkillLevel(SkillType.HAND_DAMAGE);
        if (handDamage > 0) {
          baseDamage += 1 + Math.floor(handDamage / 50);
        }

        // Base unarmed based on level
        baseDamage += this.random(
          Math.floor(attacker.level / 40),
          Math.floor(attacker.level / 20)
        );

      } else {
        // NPC unarmed
        const npc = attacker as NPC;
        baseDamage += npc.damNumDice * (npc.damSizeDice + 1) * 0.5;
      }
    }

    // Strength bonus (multiplicative)
    const strBonus = 1 + (attacker.stats.strength / 100);
    baseDamage = Math.floor(baseDamage * strBonus);

    // Remort damage bonus (from Death Scythe: +7 per remort)
    if (!attacker.isNPC) {
      const player = attacker as Player;
      baseDamage += player.remorts * 7;  // WarDome remort scaling
    }

    return {
      total: baseDamage,
      breakdown: {
        base: attacker.damroll * 0.8,
        weapon: weapon ? this.rollDice(weapon.damageDice, weapon.damageSides) : 0,
        strength: Math.floor(baseDamage * (attacker.stats.strength / 100)),
        remort: !attacker.isNPC ? (attacker as Player).remorts * 7 : 0,
      }
    };
  }

  /**
   * Calculate attack rates (2nd, 3rd, 4th attacks)
   */
  getAttackRates(character: Character): AttackRates {
    const rates = {
      first: 100,  // Always attack once
      second: 0,
      third: 0,
      fourth: 0,
    };

    if (!character.isNPC) {
      // Player attack rates based on skills
      const player = character as Player;
      rates.second = player.getSkillLevel(SkillType.SECOND_ATTACK);
      rates.third = player.getSkillLevel(SkillType.THIRD_ATTACK);
      rates.fourth = player.getSkillLevel(SkillType.FOURTH_ATTACK);

    } else {
      // NPC attack rates from mob specials
      const npc = character as NPC;
      rates.second = npc.attack1 || 0;
      rates.third = npc.attack2 || 0;
      rates.fourth = npc.attack3 || 0;
    }

    return rates;
  }

  /**
   * Estimate average damage per round
   * Based on WarDome's oghma spell
   */
  estimateDPR(character: Character): number {
    const baseDamage = this.calculateDamage(character, null).total;
    const rates = this.getAttackRates(character);

    // Calculate expected number of attacks per round
    const expectedAttacks = 1 +
      (rates.second / 100) +
      (rates.third / 100) +
      (rates.fourth / 100);

    return Math.floor(baseDamage * expectedAttacks);
  }
}
```

### Combat Round

```typescript
// src/systems/combat/combat-manager.ts
class CombatManager {
  private combats = new Map<string, Combat>();
  private roundDuration = 2000;  // 2 seconds per round

  startCombat(attacker: Character, defender: Character): void {
    const combatId = this.generateCombatId(attacker, defender);

    const combat: Combat = {
      id: combatId,
      participants: [attacker, defender],
      round: 0,
      startTime: Date.now(),
    };

    this.combats.set(combatId, combat);

    // Set fighting status
    attacker.fighting = defender;
    defender.fighting = attacker;

    // Start combat rounds
    this.scheduleCombatRound(combatId);
  }

  private async scheduleCombatRound(combatId: string): Promise<void> {
    await this.delay(this.roundDuration);

    const combat = this.combats.get(combatId);
    if (!combat) return;

    // Execute combat round
    await this.executeCombatRound(combat);

    // Check if combat should continue
    if (this.shouldContinueCombat(combat)) {
      combat.round++;
      this.scheduleCombatRound(combatId);
    } else {
      this.endCombat(combat);
    }
  }

  private async executeCombatRound(combat: Combat): Promise<void> {
    for (const attacker of combat.participants) {
      if (attacker.hp <= 0 || !attacker.fighting) continue;

      const defender = attacker.fighting;

      // Calculate number of attacks
      const attackRates = this.damageCalc.getAttackRates(attacker);
      const attacks = [
        { rate: 100, attack: 1 },              // First attack: always
        { rate: attackRates.second, attack: 2 },
        { rate: attackRates.third, attack: 3 },
        { rate: attackRates.fourth, attack: 4 },
      ];

      // Execute each attack
      for (const { rate, attack } of attacks) {
        if (Math.random() * 100 < rate) {
          await this.executeAttack(attacker, defender, attack);
        }
      }
    }
  }

  private async executeAttack(
    attacker: Character,
    defender: Character,
    attackNumber: number
  ): Promise<void> {
    // Calculate to-hit
    const toHit = this.calculateToHit(attacker, defender);
    const roll = this.rollD20();

    if (roll + toHit < defender.ac) {
      // Miss
      this.sendCombatMessage(attacker, defender, 'miss', attackNumber);
      return;
    }

    // Hit - calculate damage
    const damageResult = this.damageCalc.calculateDamage(attacker, defender);
    let damage = damageResult.total;

    // Check for critical hit
    const criticalChance = this.getCriticalChance(attacker);
    if (Math.random() < criticalChance) {
      damage *= 2;
      this.sendCombatMessage(attacker, defender, 'critical', attackNumber, damage);
    } else {
      this.sendCombatMessage(attacker, defender, 'hit', attackNumber, damage);
    }

    // Apply damage
    defender.hp -= damage;

    // Check for death
    if (defender.hp <= 0) {
      await this.handleDeath(defender, attacker);
    }
  }

  private calculateToHit(attacker: Character, defender: Character): number {
    let toHit = attacker.hitroll;

    // Remort bonus
    if (!attacker.isNPC) {
      toHit += (attacker as Player).remorts;
    }

    // Weapon skill bonus
    const weapon = attacker.equipment.wielding;
    if (weapon) {
      const skillType = this.getWeaponSkill(weapon.weaponType);
      const skillLevel = attacker.getSkillLevel(skillType);
      toHit += Math.floor(skillLevel / 20);  // Up to +4 from skill
    }

    return toHit;
  }

  private async handleDeath(victim: Character, killer: Character): Promise<void> {
    // Death messages
    this.sendDeathMessages(victim, killer);

    // Create corpse
    const corpse = await this.createCorpse(victim);
    victim.room.addItem(corpse);

    // Award experience
    if (!killer.isNPC && victim.isNPC) {
      const exp = this.calculateExperience(killer as Player, victim as NPC);
      (killer as Player).gainExperience(exp);
    }

    // Remove from combat
    this.removeCombatant(victim);

    // Respawn or remove
    if (victim.isNPC) {
      const npc = victim as NPC;
      if (npc.respawns) {
        this.scheduleRespawn(npc);
      }
    } else {
      // Player death
      await this.handlePlayerDeath(victim as Player);
    }
  }
}
```

---

Due to length limits, I'll continue with the remaining sections. Should I continue with:

1. World System (area format, zone files)
2. Complete Project Structure
3. AI Agent Task Breakdown (all phases)
4. Complete Timeline (24 weeks)
5. Testing Strategy
6. Deployment Guide

**Which section would you like me to detail next?** Or should I create Part 2 of V4?