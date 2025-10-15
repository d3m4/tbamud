# WarDome MVP: AI Agent Tasks

## Overview

This document contains **~25 tasks** to build a playable MUD in 2 weeks. Each task has clear acceptance criteria and estimated time.

## Task Status Legend

- `[ ]` - Not started
- `[~]` - In progress
- `[x]` - Complete

---

## Week 1: Foundation (Days 1-7)

### Day 1-2: Admin Website (Tasks 0.1-0.4)

#### Task 0.1: Initialize Admin Project
- **Status**: [ ]
- **Required Reading**: ADMIN_WEBSITE.md, OVERVIEW.md
- **Acceptance Criteria**:
  - [ ] `admin/` directory created
  - [ ] package.json with Hono, React, Vite
  - [ ] TypeScript configured
  - [ ] `bun install` runs successfully
  - [ ] Dev server starts on port 3000
- **Estimated Time**: 1 hour

#### Task 0.2: Build Admin API (Hono Backend)
- **Status**: [ ]
- **Required Reading**: ADMIN_WEBSITE.md, DATA_RACES_MVP.md
- **Acceptance Criteria**:
  - [ ] `admin/server/index.ts` created
  - [ ] GET /api/races endpoint
  - [ ] POST /api/races/:id endpoint
  - [ ] Reads/writes YAML files
  - [ ] Validates with Zod
  - [ ] API responds correctly
- **Estimated Time**: 3 hours

#### Task 0.3: Build Race Editor UI
- **Status**: [ ]
- **Required Reading**: ADMIN_WEBSITE.md, DATA_RACES_MVP.md
- **Acceptance Criteria**:
  - [ ] React form for race editing
  - [ ] All stat fields (STR, DEX, CON, INT, WIS, CHA)
  - [ ] Save button writes to API
  - [ ] Validation errors shown
  - [ ] Can create/edit all 3 races
- **Estimated Time**: 4 hours

#### Task 0.4: Build Spell & Skill Editor UI
- **Status**: [ ]
- **Required Reading**: ADMIN_WEBSITE.md, DATA_SPELLS_MVP.md, DATA_SKILLS_MVP.md
- **Acceptance Criteria**:
  - [ ] Spell editor form
  - [ ] Skill editor form
  - [ ] Can add/edit/delete spells
  - [ ] Can add/edit/delete skills
  - [ ] Validation works
- **Estimated Time**: 4 hours

**Day 1-2 Total**: 12 hours

### Day 3-4: Core Infrastructure (Tasks 1.1-1.5)

#### Task 1.1: Initialize Game Project
- **Status**: [ ]
- **Required Reading**: PROJECT_STRUCTURE.md, OVERVIEW.md
- **Acceptance Criteria**:
  - [ ] `src/` directory created
  - [ ] package.json with dependencies
  - [ ] tsconfig.json configured for Bun
  - [ ] biome.json for linting
  - [ ] `bun install` runs
  - [ ] Directory structure matches PROJECT_STRUCTURE.md
- **Estimated Time**: 1 hour

#### Task 1.2: Implement Utilities
- **Status**: [ ]
- **Required Reading**: PROJECT_STRUCTURE.md (src/utils/)
- **Acceptance Criteria**:
  - [ ] `src/utils/dice.ts` - roll(), rollFormula(), d20()
  - [ ] `src/utils/color.ts` - ANSI color codes
  - [ ] `src/utils/logger.ts` - Winston logging
  - [ ] Tests written for dice rolling
  - [ ] All tests passing
- **Estimated Time**: 3 hours

#### Task 1.3: Implement Game Loop
- **Status**: [ ]
- **Required Reading**: OVERVIEW.md (Game Loop section)
- **Acceptance Criteria**:
  - [ ] `src/core/game-loop.ts` created
  - [ ] Runs at 250ms intervals (4Hz)
  - [ ] Pulse counter increments
  - [ ] Different tick rates for systems
  - [ ] Can start/stop loop
  - [ ] Tests for timing
- **Estimated Time**: 2 hours

#### Task 1.4: Implement TCP Server
- **Status**: [ ]
- **Required Reading**: OVERVIEW.md (Networking)
- **Acceptance Criteria**:
  - [ ] `src/core/server.ts` created
  - [ ] Listens on port 4000
  - [ ] Accepts telnet connections
  - [ ] Handles disconnections
  - [ ] Tracks active connections
  - [ ] Can connect via `telnet localhost 4000`
- **Estimated Time**: 3 hours

#### Task 1.5: Implement Connection & Command Interpreter
- **Status**: [ ]
- **Required Reading**: PROJECT_STRUCTURE.md (src/core/)
- **Acceptance Criteria**:
  - [ ] `src/core/connection.ts` - Connection class
  - [ ] `src/core/command-interpreter.ts` - Parse commands
  - [ ] Input/output buffering
  - [ ] Command registry system
  - [ ] Tests for command parsing
- **Estimated Time**: 3 hours

**Day 3-4 Total**: 12 hours

### Day 5-7: Character & Race System (Tasks 2.1-2.4)

#### Task 2.1: Implement Character Types
- **Status**: [ ]
- **Required Reading**: DATA_RACES_MVP.md
- **Acceptance Criteria**:
  - [ ] `src/types/character.types.ts` created
  - [ ] CharacterStats interface
  - [ ] CharacterVitals interface
  - [ ] CharacterCombat interface
  - [ ] All types exported
- **Estimated Time**: 1 hour

#### Task 2.2: Implement Character Classes
- **Status**: [ ]
- **Required Reading**: OVERVIEW.md (Character System)
- **Acceptance Criteria**:
  - [ ] `src/systems/character/character.ts` - Base class
  - [ ] `src/systems/character/player.ts` - Player class
  - [ ] `src/systems/character/npc.ts` - NPC class
  - [ ] Stats, vitals, combat properties
  - [ ] takeDamage(), heal() methods
  - [ ] Tests written
- **Estimated Time**: 4 hours

#### Task 2.3: Implement Race System
- **Status**: [ ]
- **Required Reading**: DATA_RACES_MVP.md (full file)
- **Acceptance Criteria**:
  - [ ] `src/systems/race/race-schemas.ts` - Zod schemas
  - [ ] `src/systems/race/race-loader.ts` - YAML loading
  - [ ] `src/systems/race/race-engine.ts` - Runtime management
  - [ ] loadAll() works
  - [ ] getRace(id) works
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 2.4: Create Race YAML Files
- **Status**: [ ]
- **Required Reading**: DATA_RACES_MVP.md (all 3 races)
- **Acceptance Criteria**:
  - [ ] `data/races/race-human.yaml` created
  - [ ] `data/races/race-elf.yaml` created
  - [ ] `data/races/race-dwarf.yaml` created
  - [ ] All stats match DATA_RACES_MVP.md exactly
  - [ ] Files validate with schema
- **Estimated Time**: 30 minutes

**Day 5-7 Total**: 8.5 hours

**Week 1 Total**: ~33 hours

---

## Week 2: Content & Gameplay (Days 8-14)

### Day 8-9: Spell & Skill Systems (Tasks 3.1-3.6)

#### Task 3.1: Implement Spell System
- **Status**: [ ]
- **Required Reading**: DATA_SPELLS_MVP.md (full file)
- **Acceptance Criteria**:
  - [ ] `src/systems/spell/spell-schemas.ts` - Zod schemas
  - [ ] `src/systems/spell/spell-loader.ts` - YAML loading
  - [ ] `src/systems/spell/spell-engine.ts` - Casting logic
  - [ ] `src/systems/spell/spell-effects.ts` - Effect handlers
  - [ ] castSpell() method works
  - [ ] Mana checking works
  - [ ] Tests written
- **Estimated Time**: 5 hours

#### Task 3.2: Create Spell YAML Files
- **Status**: [ ]
- **Required Reading**: DATA_SPELLS_MVP.md (all 15 spells)
- **Acceptance Criteria**:
  - [ ] 15 spell YAML files created in `data/spells/`
  - [ ] All spells match DATA_SPELLS_MVP.md exactly
  - [ ] Files validate with schema
  - [ ] Organized by type (damage/, healing/, utility/)
- **Estimated Time**: 2 hours

#### Task 3.3: Implement Skill System
- **Status**: [ ]
- **Required Reading**: DATA_SKILLS_MVP.md (full file)
- **Acceptance Criteria**:
  - [ ] `src/systems/skill/skill-schemas.ts` - Zod schemas
  - [ ] `src/systems/skill/skill-loader.ts` - YAML loading
  - [ ] `src/systems/skill/skill-engine.ts` - Execution logic
  - [ ] `src/systems/skill/skill-improvement.ts` - Proficiency system
  - [ ] useSkill() method works
  - [ ] Skill checks work (roll vs proficiency)
  - [ ] Tests written
- **Estimated Time**: 5 hours

#### Task 3.4: Create Skill YAML Files
- **Status**: [ ]
- **Required Reading**: DATA_SKILLS_MVP.md (all 15 skills)
- **Acceptance Criteria**:
  - [ ] 15 skill YAML files created in `data/skills/`
  - [ ] All skills match DATA_SKILLS_MVP.md exactly
  - [ ] Files validate with schema
  - [ ] Organized by category (combat/, stealth/, utility/)
- **Estimated Time**: 2 hours

**Day 8-9 Total**: 14 hours

### Day 10-11: Combat & World (Tasks 4.1-4.5)

#### Task 4.1: Implement Combat System
- **Status**: [ ]
- **Required Reading**: OVERVIEW.md (Combat System)
- **Acceptance Criteria**:
  - [ ] `src/systems/combat/damage-calculator.ts` - WarDome formula
  - [ ] `src/systems/combat/hit-calculator.ts` - To-hit calculation
  - [ ] `src/systems/combat/combat-engine.ts` - Round management
  - [ ] `src/systems/combat/combat-round.ts` - Process attacks
  - [ ] Combat rounds work (every 2 seconds)
  - [ ] Damage formula matches WarDome
  - [ ] Tests written
- **Estimated Time**: 6 hours

#### Task 4.2: Implement World System
- **Status**: [ ]
- **Required Reading**: DATA_WORLD_MVP.md (full file)
- **Acceptance Criteria**:
  - [ ] `src/systems/world/world-schemas.ts` - Zod schemas
  - [ ] `src/systems/world/room.ts` - Room class
  - [ ] `src/systems/world/zone.ts` - Zone class
  - [ ] `src/systems/world/room-loader.ts` - YAML loading
  - [ ] `src/systems/world/world-engine.ts` - Management
  - [ ] moveCharacter() works
  - [ ] Tests written
- **Estimated Time**: 5 hours

#### Task 4.3: Create Newbie Forest Zone
- **Status**: [ ]
- **Required Reading**: DATA_WORLD_MVP.md (all 12 rooms)
- **Acceptance Criteria**:
  - [ ] `data/zones/newbie-forest/zone-newbie-forest.zone.yaml` created
  - [ ] All 12 room YAML files created
  - [ ] All exits connect correctly
  - [ ] Room descriptions match DATA_WORLD_MVP.md
  - [ ] Files validate with schema
- **Estimated Time**: 3 hours

#### Task 4.4: Create NPCs for Newbie Forest
- **Status**: [ ]
- **Required Reading**: DATA_WORLD_MVP.md (NPCs section)
- **Acceptance Criteria**:
  - [ ] 8 NPC YAML files created
  - [ ] NPCs match DATA_WORLD_MVP.md specs
  - [ ] HP, level, aggressive flags set correctly
  - [ ] Files validate with schema
- **Estimated Time**: 1 hour

#### Task 4.5: Create Objects for Newbie Forest
- **Status**: [ ]
- **Required Reading**: DATA_WORLD_MVP.md (Objects section)
- **Acceptance Criteria**:
  - [ ] 5 object YAML files created
  - [ ] Objects match DATA_WORLD_MVP.md specs
  - [ ] Weapon, food, light objects work
  - [ ] Files validate with schema
- **Estimated Time**: 1 hour

**Day 10-11 Total**: 16 hours

### Day 12-14: Commands & Polish (Tasks 5.1-5.5)

#### Task 5.1: Implement Movement Commands
- **Status**: [ ]
- **Required Reading**: OVERVIEW.md
- **Acceptance Criteria**:
  - [ ] `src/commands/movement.ts` created
  - [ ] Commands: n, s, e, w, u, d
  - [ ] Exit validation
  - [ ] Movement messages
  - [ ] Tests written
- **Estimated Time**: 2 hours

#### Task 5.2: Implement Combat Commands
- **Status**: [ ]
- **Required Reading**: OVERVIEW.md
- **Acceptance Criteria**:
  - [ ] `src/commands/combat.ts` created
  - [ ] Commands: kill, flee
  - [ ] Integration with CombatEngine
  - [ ] Tests written
- **Estimated Time**: 2 hours

#### Task 5.3: Implement Communication Commands
- **Status**: [ ]
- **Required Reading**: OVERVIEW.md
- **Acceptance Criteria**:
  - [ ] `src/commands/communication.ts` created
  - [ ] Commands: say, tell, shout
  - [ ] Message formatting
  - [ ] Tests written
- **Estimated Time**: 2 hours

#### Task 5.4: Implement Information Commands
- **Status**: [ ]
- **Required Reading**: OVERVIEW.md
- **Acceptance Criteria**:
  - [ ] `src/commands/information.ts` created
  - [ ] Commands: look, score, inventory, equipment
  - [ ] Formatted output
  - [ ] Tests written
- **Estimated Time**: 3 hours

#### Task 5.5: Implement Player Saves
- **Status**: [ ]
- **Required Reading**: PROJECT_STRUCTURE.md (src/systems/saves/)
- **Acceptance Criteria**:
  - [ ] `src/systems/saves/player-save.ts` created
  - [ ] savePlayer() writes JSON to saves/players/
  - [ ] loadPlayer() reads JSON
  - [ ] Directory structure (a/, b/, c/, etc.)
  - [ ] Auto-save every 60 seconds
  - [ ] Tests written
- **Estimated Time**: 3 hours

**Day 12-14 Total**: 12 hours

**Week 2 Total**: 42 hours

---

## Summary

**Total Tasks**: 25
**Total Estimated Time**: 75 hours (accounting for testing, debugging, iteration)
**Actual MVP Target**: 50-60 hours (some tasks will go faster, some slower)

## Task Dependencies

```
Task 0.1 (Admin Init)
  └─> Task 0.2 (Admin API)
      └─> Task 0.3 (Race Editor)
          └─> Task 0.4 (Spell/Skill Editor)

Task 1.1 (Game Init)
  ├─> Task 1.2 (Utilities)
  ├─> Task 1.3 (Game Loop)
  └─> Task 1.4 (TCP Server)
      └─> Task 1.5 (Connection/Commands)

Task 2.1 (Types)
  └─> Task 2.2 (Character Classes)
      └─> Task 2.3 (Race System)
          └─> Task 2.4 (Race YAML)

Task 3.1 (Spell System)
  └─> Task 3.2 (Spell YAML)

Task 3.3 (Skill System)
  └─> Task 3.4 (Skill YAML)

Task 4.1 (Combat)
Task 4.2 (World)
  └─> Task 4.3 (Zone YAML)
      ├─> Task 4.4 (NPC YAML)
      └─> Task 4.5 (Object YAML)

Task 5.1-5.4 (Commands) - Can be done in parallel
Task 5.5 (Saves)
```

## Parallel Development

Multiple agents can work simultaneously on:
- Week 1 Day 1-2: Agent A (Admin), Agent B (Planning)
- Week 1 Day 3-4: Agent A (Core), Agent B (Utilities)
- Week 1 Day 5-7: Agent A (Character), Agent B (Race YAML)
- Week 2 Day 8-9: Agent A (Spells), Agent B (Skills)
- Week 2 Day 10-11: Agent A (Combat), Agent B (World + YAML)
- Week 2 Day 12-14: Agent A (Commands), Agent B (Testing)

## Testing Strategy

Each task should include:
- [ ] Unit tests for core logic
- [ ] Integration tests for system interaction
- [ ] Manual testing via telnet

## How to Use This Document

1. **Find an incomplete task** `[ ]`
2. **Read required documentation** (listed in task)
3. **Complete acceptance criteria**
4. **Mark task complete** `[x]`
5. **Move to next task**

## Progress Tracking

Update this section weekly:

**Week 1 Progress**: X/13 tasks complete
**Week 2 Progress**: X/12 tasks complete
**Overall**: X/25 tasks complete (X%)

---

**Status**: Ready for development
**First Task**: Task 0.1 (Initialize Admin Project)
**Estimated Completion**: 2 weeks with 1-2 agents
