# WarDome MUD: AI Agent Tasks

## Overview

This document provides a complete task breakdown for AI coding agents. Each task is designed to be:
- **Independent**: Can be completed without blocking other tasks
- **Testable**: Has clear success criteria
- **Focused**: Limited scope to fit within AI context limits
- **Documented**: Required reading materials specified

## How to Use This Document

1. Find a task marked `[ ]` (incomplete)
2. Read the **Context** section to understand dependencies
3. Read the **Required Reading** to get necessary information
4. Complete the task following the **Acceptance Criteria**
5. Mark task as `[x]` when complete
6. Run tests to verify completion

## Task Status Legend

- `[ ]` - Not started
- `[~]` - In progress
- `[x]` - Complete
- `[!]` - Blocked (waiting on dependency)

---

## Phase 1: Foundation (Weeks 1-4)

### Week 1: Project Setup & Core Infrastructure

#### Task 1.1: Initialize Project
- **Status**: [ ]
- **Context**: Create new Bun/TypeScript project from scratch
- **Required Reading**:
  - PROJECT_STRUCTURE.md (full)
  - OVERVIEW.md (sections 1-3)
- **Acceptance Criteria**:
  - [ ] package.json created with all dependencies
  - [ ] tsconfig.json configured for Bun
  - [ ] biome.json configured for linting
  - [ ] Directory structure created (src/, data/, tests/, etc.)
  - [ ] .env.example created
  - [ ] README.md with setup instructions
  - [ ] Git repository initialized
  - [ ] `bun install` runs successfully
- **Estimated Time**: 1 hour

#### Task 1.2: Implement Logging System
- **Status**: [ ]
- **Context**: Create Winston-based logging system
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/utils/logger.ts)
- **Acceptance Criteria**:
  - [ ] src/utils/logger.ts created
  - [ ] Multiple log levels (debug, info, warn, error)
  - [ ] File logging to logs/ directory
  - [ ] Console logging with colors
  - [ ] Log rotation configured
  - [ ] Tests written and passing
- **Estimated Time**: 2 hours

#### Task 1.3: Implement Dice Rolling Utility
- **Status**: [ ]
- **Context**: Core utility for damage, healing, and checks
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/utils/dice.ts)
- **Acceptance Criteria**:
  - [ ] src/utils/dice.ts created
  - [ ] roll(dice, sides) function
  - [ ] rollFormula(string) function (e.g., "3d6+5")
  - [ ] d20(), d100() convenience functions
  - [ ] Tests for various dice combinations
  - [ ] Tests for formula parsing
- **Estimated Time**: 2 hours
- **Example**:
```typescript
// Expected API
import { roll, rollFormula, d20 } from '@utils/dice';

roll(3, 6); // Returns number between 3-18
rollFormula('2d8+5'); // Parses and rolls
d20(); // Convenience for 1d20
```

#### Task 1.4: Implement Color System
- **Status**: [ ]
- **Context**: ANSI color codes for terminal output
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/utils/color.ts)
- **Acceptance Criteria**:
  - [ ] src/utils/color.ts created
  - [ ] Color code constants (RED, GREEN, BOLD, etc.)
  - [ ] colorize(text, color) function
  - [ ] stripColors(text) function
  - [ ] Parse @-codes (@r for red, @n for normal, etc.)
  - [ ] Tests written and passing
- **Estimated Time**: 2 hours

#### Task 1.5: Implement Hot-Reload System
- **Status**: [ ]
- **Context**: Watch YAML files for changes during development
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/utils/hot-reload.ts)
  - OVERVIEW.md (Architecture Principles section 4)
- **Acceptance Criteria**:
  - [ ] src/utils/hot-reload.ts created
  - [ ] Uses chokidar to watch file changes
  - [ ] Emits events on file change
  - [ ] Can be enabled/disabled via config
  - [ ] Debounces rapid changes
  - [ ] Tests written
- **Estimated Time**: 3 hours

### Week 2: Game Loop & Networking

#### Task 2.1: Implement Game Loop
- **Status**: [ ]
- **Context**: Central game loop running at 4Hz (4 ticks/second)
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/core/game-loop.ts example)
  - OVERVIEW.md (Technology Stack)
- **Acceptance Criteria**:
  - [ ] src/core/game-loop.ts created
  - [ ] Runs at 250ms intervals (4Hz)
  - [ ] Pulse counter increments
  - [ ] Different frequencies for different systems
  - [ ] Can be started/stopped
  - [ ] Tests for timing accuracy
- **Estimated Time**: 3 hours

#### Task 2.2: Implement TCP Server
- **Status**: [ ]
- **Context**: Telnet-style MUD server on port 4000
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/core/server.ts)
- **Acceptance Criteria**:
  - [ ] src/core/server.ts created
  - [ ] Listens on configurable port (default 4000)
  - [ ] Accepts TCP connections
  - [ ] Handles disconnections gracefully
  - [ ] Tracks active connections
  - [ ] Tests for connection handling
- **Estimated Time**: 4 hours

#### Task 2.3: Implement Connection Class
- **Status**: [ ]
- **Context**: Represents single player connection
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/core/connection.ts)
- **Acceptance Criteria**:
  - [ ] src/core/connection.ts created
  - [ ] Connection class with send()/receive()
  - [ ] Input buffering
  - [ ] Output buffering
  - [ ] Connection states (connected, playing, disconnected)
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 2.4: Implement Command Interpreter
- **Status**: [ ]
- **Context**: Parse and route player commands
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/core/command-interpreter.ts)
- **Acceptance Criteria**:
  - [ ] src/core/command-interpreter.ts created
  - [ ] Parse command string into [command, args]
  - [ ] Command registry system
  - [ ] Fuzzy matching for typos
  - [ ] Permission checking
  - [ ] Tests for parsing and routing
- **Estimated Time**: 4 hours

### Week 3: Character System

#### Task 3.1: Define Character Types
- **Status**: [ ]
- **Context**: TypeScript interfaces for character data
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/types/character.types.ts)
  - DATA_RACES.md (Race Stat Summary)
- **Acceptance Criteria**:
  - [ ] src/types/character.types.ts created
  - [ ] CharacterStats interface (str, dex, con, int, wis, cha)
  - [ ] CharacterVitals interface (hp, mana, moves)
  - [ ] CharacterCombat interface (hitroll, damroll, ac)
  - [ ] Export all types
- **Estimated Time**: 2 hours

#### Task 3.2: Implement Character Class
- **Status**: [ ]
- **Context**: Base character class (both PCs and NPCs)
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/systems/character/character.ts)
  - DATA_RACES.md (overview)
- **Acceptance Criteria**:
  - [ ] src/systems/character/character.ts created
  - [ ] Character class with stats, vitals, combat
  - [ ] Getter/setter methods
  - [ ] takeDamage(amount) method
  - [ ] heal(amount) method
  - [ ] Tests written
- **Estimated Time**: 4 hours

#### Task 3.3: Implement Player Class
- **Status**: [ ]
- **Context**: Player extends Character with PC-specific data
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/systems/character/player.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/character/player.ts created
  - [ ] Player extends Character
  - [ ] Adds: experience, remorts, skills, spells
  - [ ] Connection reference
  - [ ] send(message) convenience method
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 3.4: Implement NPC Class
- **Status**: [ ]
- **Context**: NPC extends Character with AI data
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/systems/character/npc.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/character/npc.ts created
  - [ ] NPC extends Character
  - [ ] Adds: AI behavior, respawn point
  - [ ] Simple AI tick() method
  - [ ] Tests written
- **Estimated Time**: 3 hours

### Week 4: Data Loading System

#### Task 4.1: Implement Zod Schemas for Races
- **Status**: [ ]
- **Context**: Runtime validation for race YAML files
- **Required Reading**:
  - DATA_RACES.md (full file)
  - PROJECT_STRUCTURE.md (src/systems/race/race-schemas.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/race/race-schemas.ts created
  - [ ] RaceSchema using Zod
  - [ ] Validates all fields (stats, size, etc.)
  - [ ] Export RaceDefinition type
  - [ ] Tests with valid/invalid data
- **Estimated Time**: 2 hours

#### Task 4.2: Implement Race Loader
- **Status**: [ ]
- **Context**: Load and validate race YAML files
- **Required Reading**:
  - DATA_RACES.md (File Format section)
  - PROJECT_STRUCTURE.md (src/systems/race/race-loader.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/race/race-loader.ts created
  - [ ] loadAll() reads all .race.yaml files
  - [ ] loadOne(path) loads single file
  - [ ] Validates with RaceSchema
  - [ ] Returns parsed RaceDefinition objects
  - [ ] Error handling for invalid files
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 4.3: Implement Race Engine
- **Status**: [ ]
- **Context**: Manages race data at runtime
- **Required Reading**:
  - DATA_RACES.md (full file)
  - PROJECT_STRUCTURE.md (src/systems/race/race-engine.ts example)
- **Acceptance Criteria**:
  - [ ] src/systems/race/race-engine.ts created
  - [ ] loadAll() populates internal Map
  - [ ] getRace(id) retrieves race
  - [ ] getAllRaces() returns all races
  - [ ] getStarterRaces() filters remort_required: 0
  - [ ] Hot-reload support
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 4.4: Create Race YAML Files (24 total)
- **Status**: [ ]
- **Context**: Create all 24 race definition files
- **Required Reading**:
  - DATA_RACES.md (all 24 race definitions)
- **Acceptance Criteria**:
  - [ ] data/races/ directory created
  - [ ] All 24 race YAML files created
  - [ ] Exact stats from DATA_RACES.md
  - [ ] All files validate with RaceSchema
  - [ ] `bun scripts/validate-data.ts` passes
- **Estimated Time**: 3 hours
- **Note**: Can use script to generate from template

---

## Phase 2: Content Systems (Weeks 5-8)

### Week 5: Spell System

#### Task 5.1: Implement Spell Schemas
- **Status**: [ ]
- **Context**: Zod schemas for spell definitions
- **Required Reading**:
  - DATA_SPELLS.md (File Format section)
  - PROJECT_STRUCTURE.md (src/systems/spell/spell-schemas.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/spell/spell-schemas.ts created
  - [ ] SpellSchema with all fields
  - [ ] SpellEffectSchema for effect types
  - [ ] SpellTargetingSchema for targeting
  - [ ] Export types
  - [ ] Tests written
- **Estimated Time**: 4 hours

#### Task 5.2: Implement Spell Loader
- **Status**: [ ]
- **Context**: Load spell YAML files
- **Required Reading**:
  - DATA_SPELLS.md (File Format section)
  - PROJECT_STRUCTURE.md (src/systems/spell/spell-loader.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/spell/spell-loader.ts created
  - [ ] loadAll() reads all .spell.yaml files
  - [ ] Validates with SpellSchema
  - [ ] Error handling
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 5.3: Implement Spell Engine
- **Status**: [ ]
- **Context**: Spell casting system
- **Required Reading**:
  - DATA_SPELLS.md (Core Spells section)
  - PROJECT_STRUCTURE.md (src/systems/spell/spell-engine.ts example)
- **Acceptance Criteria**:
  - [ ] src/systems/spell/spell-engine.ts created
  - [ ] castSpell(caster, spellId, target) method
  - [ ] Mana checking
  - [ ] Requirement checking
  - [ ] Message sending
  - [ ] Tests for basic spells
- **Estimated Time**: 5 hours

#### Task 5.4: Implement Spell Effects System
- **Status**: [ ]
- **Context**: Execute spell effect types
- **Required Reading**:
  - DATA_SPELLS.md (effects examples)
  - PROJECT_STRUCTURE.md (src/systems/spell/spell-effects.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/spell/spell-effects.ts created
  - [ ] damage effect handler
  - [ ] heal effect handler
  - [ ] apply_affect effect handler
  - [ ] remove_affect effect handler
  - [ ] Tests for each effect type
- **Estimated Time**: 6 hours

#### Task 5.5: Create Core Spell YAML Files
- **Status**: [ ]
- **Context**: Create 50 core spells
- **Required Reading**:
  - DATA_SPELLS.md (Core Spells Detailed Examples)
- **Acceptance Criteria**:
  - [ ] data/spells/ directory structure created
  - [ ] 50 core spell YAML files created
  - [ ] Organized by school (evocation/, healing/, etc.)
  - [ ] All files validate
  - [ ] Includes: Fireball, Heal, Armor, etc.
- **Estimated Time**: 6 hours

### Week 6: Skill System

#### Task 6.1: Implement Skill Schemas
- **Status**: [ ]
- **Context**: Zod schemas for skill definitions
- **Required Reading**:
  - DATA_SKILLS.md (File Format section)
- **Acceptance Criteria**:
  - [ ] src/systems/skill/skill-schemas.ts created
  - [ ] SkillSchema with all fields
  - [ ] SkillEffectSchema
  - [ ] Export types
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 6.2: Implement Skill Loader
- **Status**: [ ]
- **Context**: Load skill YAML files
- **Required Reading**:
  - DATA_SKILLS.md (File Format section)
- **Acceptance Criteria**:
  - [ ] src/systems/skill/skill-loader.ts created
  - [ ] loadAll() method
  - [ ] Validation
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 6.3: Implement Skill Engine
- **Status**: [ ]
- **Context**: Skill execution system
- **Required Reading**:
  - DATA_SKILLS.md (Combat Skills section)
  - PROJECT_STRUCTURE.md (src/systems/skill/skill-engine.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/skill/skill-engine.ts created
  - [ ] useSkill(character, skillId, target) method
  - [ ] Skill check (roll vs proficiency)
  - [ ] Energy cost checking
  - [ ] Cooldown tracking
  - [ ] Tests for basic skills
- **Estimated Time**: 5 hours

#### Task 6.4: Implement Skill Improvement
- **Status**: [ ]
- **Context**: Skill leveling (0-100 proficiency)
- **Required Reading**:
  - DATA_SKILLS.md (Skill Proficiency System)
- **Acceptance Criteria**:
  - [ ] src/systems/skill/skill-improvement.ts created
  - [ ] improveSkill(character, skillId, success) method
  - [ ] Different improve rates for success/fail
  - [ ] Max proficiency cap
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 6.5: Create Combat Skill YAML Files
- **Status**: [ ]
- **Context**: Create 30 core combat skills
- **Required Reading**:
  - DATA_SKILLS.md (Combat Skills section)
- **Acceptance Criteria**:
  - [ ] data/skills/combat/ created
  - [ ] 30 combat skill YAML files
  - [ ] Includes: Backstab, Bash, Kick, etc.
  - [ ] All files validate
- **Estimated Time**: 5 hours

### Week 7: Combat System

#### Task 7.1: Implement Damage Calculator
- **Status**: [ ]
- **Context**: Calculate damage based on WarDome formula
- **Required Reading**:
  - WARDOME_REFERENCE.md (Combat System section)
  - PROJECT_STRUCTURE.md (src/systems/combat/damage-calculator.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/combat/damage-calculator.ts created
  - [ ] calculateDamage(attacker, defender) method
  - [ ] Base damage: damroll * 0.8
  - [ ] Weapon damage: XdY dice
  - [ ] STR bonus: dam * (1 + STR/100)
  - [ ] Tests matching WarDome formula
- **Estimated Time**: 4 hours

#### Task 7.2: Implement Hit Calculator
- **Status**: [ ]
- **Context**: Calculate to-hit chance
- **Required Reading**:
  - WARDOME_REFERENCE.md (Combat System section)
- **Acceptance Criteria**:
  - [ ] src/systems/combat/hit-calculator.ts created
  - [ ] calculateToHit(attacker, defender) method
  - [ ] Hitroll + bonuses
  - [ ] Compare vs AC
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 7.3: Implement Combat Engine
- **Status**: [ ]
- **Context**: Manage combat rounds
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/systems/combat/combat-engine.ts)
  - DATA_SKILLS.md (Multiple Attacks section)
- **Acceptance Criteria**:
  - [ ] src/systems/combat/combat-engine.ts created
  - [ ] startCombat(attacker, defender) method
  - [ ] processCombatRound() method
  - [ ] Multiple attacks support
  - [ ] Death handling
  - [ ] Tests for combat flow
- **Estimated Time**: 6 hours

#### Task 7.4: Implement Combat Round
- **Status**: [ ]
- **Context**: Single round of combat (called every 2s)
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/systems/combat/combat-round.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/combat/combat-round.ts created
  - [ ] processCombatant(character) method
  - [ ] Rolls attacks
  - [ ] Applies damage
  - [ ] Sends messages
  - [ ] Tests written
- **Estimated Time**: 4 hours

### Week 8: World System

#### Task 8.1: Implement World Schemas
- **Status**: [ ]
- **Context**: Zod schemas for rooms and zones
- **Required Reading**:
  - DATA_WORLD.md (full file)
  - PROJECT_STRUCTURE.md (src/systems/world/world-schemas.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/world/world-schemas.ts created
  - [ ] RoomSchema with all fields
  - [ ] ZoneSchema with all fields
  - [ ] ExitSchema for exits
  - [ ] DoorSchema for doors
  - [ ] Export types
  - [ ] Tests written
- **Estimated Time**: 4 hours

#### Task 8.2: Implement Room Class
- **Status**: [ ]
- **Context**: Room object with characters, exits, etc.
- **Required Reading**:
  - DATA_WORLD.md (Example Rooms section)
  - PROJECT_STRUCTURE.md (src/systems/world/room.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/world/room.ts created
  - [ ] Room class with properties
  - [ ] addCharacter(character) method
  - [ ] removeCharacter(character) method
  - [ ] sendToRoom(message) method
  - [ ] Tests written
- **Estimated Time**: 4 hours

#### Task 8.3: Implement Room Loader
- **Status**: [ ]
- **Context**: Load room YAML files
- **Required Reading**:
  - DATA_WORLD.md (Room YAML Schema section)
- **Acceptance Criteria**:
  - [ ] src/systems/world/room-loader.ts created
  - [ ] loadAll() method
  - [ ] Validation with RoomSchema
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 8.4: Implement World Engine
- **Status**: [ ]
- **Context**: Manage all rooms and zones
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/systems/world/world-engine.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/world/world-engine.ts created
  - [ ] loadAll() loads all zones/rooms
  - [ ] getRoom(vnum) retrieves room
  - [ ] moveCharacter(char, direction) method
  - [ ] Tests written
- **Estimated Time**: 5 hours

#### Task 8.5: Create Midgaard Zone
- **Status**: [ ]
- **Context**: Create starter zone with 20 rooms
- **Required Reading**:
  - DATA_WORLD.md (Example: Complete Small Zone)
- **Acceptance Criteria**:
  - [ ] data/zones/zone-midgaard.zone.yaml created
  - [ ] data/rooms/midgaard/ directory created
  - [ ] 20 room YAML files created
  - [ ] All rooms connected with exits
  - [ ] Mix of indoor/outdoor, shops, temple
  - [ ] All files validate
- **Estimated Time**: 8 hours

---

## Phase 3: Advanced Features (Weeks 9-12)

### Week 9: Remort System

#### Task 9.1: Implement Remort Engine
- **Status**: [ ]
- **Context**: Unlimited remorting with stat bonuses
- **Required Reading**:
  - WARDOME_REFERENCE.md (Remorting System section)
  - PROJECT_STRUCTURE.md (src/systems/remort/remort-engine.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/remort/remort-engine.ts created
  - [ ] canRemort(player) check
  - [ ] processRemort(player) method
  - [ ] Reset level to 1
  - [ ] Increment remort count
  - [ ] Apply bonuses
  - [ ] Tests written
- **Estimated Time**: 4 hours

#### Task 9.2: Implement Remort Bonuses
- **Status**: [ ]
- **Context**: Calculate bonuses from remorts
- **Required Reading**:
  - WARDOME_REFERENCE.md (Recommended TypeScript Implementation)
  - DATA_RACES.md (Remort Bonuses section)
- **Acceptance Criteria**:
  - [ ] src/systems/remort/remort-bonuses.ts created
  - [ ] calculateStatBonus(remorts) returns +2 per stat
  - [ ] calculateHPBonus(remorts) returns +100 per
  - [ ] calculateManaBonus(remorts) returns +50 per
  - [ ] Tests matching WarDome formula
- **Estimated Time**: 2 hours

### Week 10: Object System

#### Task 10.1: Implement Object Schemas
- **Status**: [ ]
- **Context**: Zod schemas for items
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/systems/object/object-schemas.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/object/object-schemas.ts created
  - [ ] ObjectSchema base
  - [ ] WeaponSchema extends Object
  - [ ] ArmorSchema extends Object
  - [ ] Tests written
- **Estimated Time**: 4 hours

#### Task 10.2: Implement Object Class
- **Status**: [ ]
- **Context**: Base item class
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/systems/object/object.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/object/object.ts created
  - [ ] Object class with properties
  - [ ] getName(), getDescription() methods
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 10.3: Implement Weapon Class
- **Status**: [ ]
- **Context**: Weapon type with damage
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/systems/object/weapon.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/object/weapon.ts created
  - [ ] Weapon extends Object
  - [ ] Damage dice (XdY)
  - [ ] Weapon type (slash, pierce, bludgeon)
  - [ ] Tests written
- **Estimated Time**: 3 hours

### Week 11: Commands

#### Task 11.1: Implement Movement Commands
- **Status**: [ ]
- **Context**: Commands: n, s, e, w, u, d, nw, ne, sw, se
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/commands/movement.ts)
- **Acceptance Criteria**:
  - [ ] src/commands/movement.ts created
  - [ ] All 10 direction commands
  - [ ] Exit validation
  - [ ] Door handling (closed/locked)
  - [ ] Movement messages
  - [ ] Tests written
- **Estimated Time**: 4 hours

#### Task 11.2: Implement Communication Commands
- **Status**: [ ]
- **Context**: Commands: say, tell, shout, etc.
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/commands/communication.ts)
- **Acceptance Criteria**:
  - [ ] src/commands/communication.ts created
  - [ ] say command
  - [ ] tell command
  - [ ] shout command
  - [ ] Message formatting
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 11.3: Implement Information Commands
- **Status**: [ ]
- **Context**: Commands: look, examine, score, inventory, etc.
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/commands/information.ts)
- **Acceptance Criteria**:
  - [ ] src/commands/information.ts created
  - [ ] look command (room, object, character)
  - [ ] score command (stats display)
  - [ ] inventory command
  - [ ] equipment command
  - [ ] Tests written
- **Estimated Time**: 5 hours

#### Task 11.4: Implement Combat Commands
- **Status**: [ ]
- **Context**: Commands: kill, flee, etc.
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/commands/combat.ts)
- **Acceptance Criteria**:
  - [ ] src/commands/combat.ts created
  - [ ] kill command
  - [ ] flee command
  - [ ] Integration with CombatEngine
  - [ ] Tests written
- **Estimated Time**: 3 hours

### Week 12: Save System & Testing

#### Task 12.1: Implement Player Save System
- **Status**: [ ]
- **Context**: JSON persistence for players
- **Required Reading**:
  - PROJECT_STRUCTURE.md (src/systems/saves/player-save.ts)
- **Acceptance Criteria**:
  - [ ] src/systems/saves/player-save.ts created
  - [ ] savePlayer(player) writes JSON
  - [ ] loadPlayer(name) reads JSON
  - [ ] Directory structure (saves/players/a/, b/, etc.)
  - [ ] Tests written
- **Estimated Time**: 4 hours

#### Task 12.2: Write Integration Tests
- **Status**: [ ]
- **Context**: Full-flow testing
- **Required Reading**:
  - PROJECT_STRUCTURE.md (tests/integration/)
- **Acceptance Criteria**:
  - [ ] tests/integration/combat-flow.test.ts created
  - [ ] Test full combat scenario
  - [ ] Test spell casting flow
  - [ ] Test character creation flow
  - [ ] All tests passing
- **Estimated Time**: 6 hours

---

## Phase 4: Content Creation (Weeks 13-20)

### Weeks 13-16: Spell & Skill Content

#### Task 13.1: Create Remaining Spell Files (196 spells)
- **Status**: [ ]
- **Context**: Create all 246 spell YAML files (50 done in week 5)
- **Required Reading**:
  - DATA_SPELLS.md (full file)
- **Acceptance Criteria**:
  - [ ] All 246 spell YAML files created
  - [ ] Organized by school
  - [ ] Custom WarDome spells included
  - [ ] All files validate
- **Estimated Time**: 20 hours
- **Can be split**: Create 50 spells per week

#### Task 14.1: Create Remaining Skill Files (54 skills)
- **Status**: [ ]
- **Context**: Create all 84 skill YAML files (30 done in week 6)
- **Required Reading**:
  - DATA_SKILLS.md (full file)
- **Acceptance Criteria**:
  - [ ] All 84 skill YAML files created
  - [ ] All categories covered
  - [ ] All files validate
- **Estimated Time**: 10 hours

### Weeks 17-20: World Content

#### Task 17.1: Create 10 More Zones (30 zones total)
- **Status**: [ ]
- **Context**: Create zones with 50-100 rooms each
- **Required Reading**:
  - DATA_WORLD.md (full file)
  - WARDOME_REFERENCE.md (Zone Files Found section)
- **Acceptance Criteria**:
  - [ ] 10 more zone YAML files
  - [ ] 500-1000 room YAML files total
  - [ ] Mix of level ranges
  - [ ] All files validate
- **Estimated Time**: 80 hours
- **Can be split**: 2 zones per week, 20 hours each

---

## Phase 5: Polish & Deploy (Weeks 21-24)

### Week 21: Performance & Optimization

#### Task 21.1: Optimize Hot Paths
- **Status**: [ ]
- **Context**: Profile and optimize critical paths
- **Required Reading**: N/A
- **Acceptance Criteria**:
  - [ ] Profile game loop
  - [ ] Optimize combat calculations
  - [ ] Optimize world lookups
  - [ ] Reduce allocations
  - [ ] Benchmarks improved by 20%+
- **Estimated Time**: 10 hours

### Week 22: Testing & Bug Fixes

#### Task 22.1: Achieve 80% Test Coverage
- **Status**: [ ]
- **Context**: Write missing tests
- **Required Reading**: PROJECT_STRUCTURE.md (tests/)
- **Acceptance Criteria**:
  - [ ] Run coverage report
  - [ ] Identify gaps
  - [ ] Write missing unit tests
  - [ ] 80%+ coverage achieved
- **Estimated Time**: 15 hours

### Week 23: Documentation

#### Task 23.1: Write User Documentation
- **Status**: [ ]
- **Context**: Player-facing documentation
- **Required Reading**: N/A
- **Acceptance Criteria**:
  - [ ] Getting started guide
  - [ ] Command reference
  - [ ] Spell reference
  - [ ] Skill reference
  - [ ] Published to docs/
- **Estimated Time**: 10 hours

### Week 24: Deployment

#### Task 24.1: Setup Production Environment
- **Status**: [ ]
- **Context**: Deploy to server
- **Required Reading**: N/A (will create DEPLOYMENT.md)
- **Acceptance Criteria**:
  - [ ] Server configured
  - [ ] Process manager (systemd/pm2)
  - [ ] Automatic restart on crash
  - [ ] Logging configured
  - [ ] Domain/IP accessible
- **Estimated Time**: 8 hours

---

## Quick Start for New AI Agents

1. Read OVERVIEW.md to understand the project
2. Read PROJECT_STRUCTURE.md to understand code organization
3. Find an incomplete task `[ ]` in this file
4. Read the **Required Reading** for that task
5. Complete the task following **Acceptance Criteria**
6. Mark task as `[x]`
7. Submit for review

## Task Dependencies Graph

```
Task 1.1 (Project Setup)
  ├─> Task 1.2 (Logging)
  ├─> Task 1.3 (Dice)
  └─> Task 1.4 (Colors)

Task 2.1 (Game Loop)
  └─> Task 2.2 (TCP Server)
      └─> Task 2.3 (Connection)
          └─> Task 2.4 (Command Interpreter)

Task 3.1 (Character Types)
  └─> Task 3.2 (Character Class)
      ├─> Task 3.3 (Player Class)
      └─> Task 3.4 (NPC Class)

Task 4.1 (Race Schemas)
  └─> Task 4.2 (Race Loader)
      └─> Task 4.3 (Race Engine)
          └─> Task 4.4 (Race YAML Files)

(And so on...)
```

---

**Total Tasks**: ~80
**Estimated Total Time**: ~400 hours
**Timeline**: 24 weeks with multiple agents working in parallel
**Status**: Ready for AI agent assignment
