# WarDome MUD Migration: Overview

## Project Goal

Migrate WarDome MUD from C (CircleMUD/tbaMUD codebase, ~79K LOC) to TypeScript using Bun runtime. This is a **complete clean slate rewrite** - no import tools, no scripting system, no OLC editors. All content will be recreated from scratch using modern YAML/JSON formats.

## Why This Migration?

1. **Team Skills**: Team knows TypeScript, not C
2. **No Legacy Data**: No existing players or data to preserve
3. **Modern Architecture**: File-based content, hot-reload, type safety
4. **Content-First**: Easy creation of spells, skills, areas, races
5. **AI-Driven Development**: All coding done by AI agents with clear tasks

## What We're Building

A modern MUD with WarDome's core content:
- **24 Races** with unique stat distributions
- **246 Spells** across 9 schools of magic
- **84 Skills** (combat, stealth, weapon proficiencies, styles)
- **Unlimited Remorting** (+2 all stats per remort)
- **31+ Areas** with custom WarDome zones
- **Combat System** based on WarDome's damage formulas

## What We're NOT Building

- ❌ No DG Scripts trigger system (~15K LOC)
- ❌ No OLC online editors (~12K LOC)
- ❌ No import/migration tools
- ❌ No database (file-based only)
- ✅ Clean slate, modern architecture

## Technology Stack

### Runtime & Language
- **Bun**: Fast TypeScript runtime with native TS execution
- **TypeScript 5.0+**: Full type safety, interfaces, enums
- **Node.js compatibility**: Standard library available

### Data Formats
- **YAML**: Primary format for content definitions (spells, skills, areas)
- **JSON**: Runtime configuration, player saves
- **Zod**: Runtime validation and type inference

### Key Libraries
- **chokidar**: File watching for hot-reload
- **js-yaml**: YAML parsing
- **zod**: Schema validation
- **chalk**: Terminal colors
- **winston**: Logging

### Development Tools
- **Vitest**: Fast unit testing
- **Playwright**: E2E testing for MUD client
- **Biome**: Linting and formatting
- **TypeDoc**: Documentation generation

## Architecture Principles

### 1. Content-First Design
All game content is defined in YAML files that are:
- Easy to read and edit
- Type-safe with Zod schemas
- Hot-reloadable during development
- Version controlled with Git

### 2. Modular Systems
Each system is independent with clear interfaces:
- Race system (DATA_RACES.md, SYSTEM_RACE.md)
- Spell system (DATA_SPELLS.md, SYSTEM_SPELL.md)
- Skill system (DATA_SKILLS.md, SYSTEM_SKILL.md)
- Combat system (SYSTEM_COMBAT.md)
- World system (DATA_WORLD.md, SYSTEM_WORLD.md)
- Remort system (SYSTEM_REMORT.md)

### 3. Type Safety
Full TypeScript type safety from YAML to runtime:
```typescript
// YAML -> Zod Schema -> TypeScript Type
const SpellSchema = z.object({
  id: z.string(),
  name: z.string(),
  // ...
});

type SpellDefinition = z.infer<typeof SpellSchema>;
```

### 4. Hot Reload Everything
During development, changes to YAML files are immediately reflected:
```typescript
// File watcher detects changes
watcher.on('change', (path) => {
  if (path.endsWith('.spell.yaml')) {
    spellEngine.reload(path);
  }
});
```

## Project Timeline

**Duration**: 24 weeks (6 months)
**Approach**: AI agent-driven development with clear, testable tasks

See **TIMELINE.md** for detailed weekly breakdown.

### High-Level Phases

1. **Weeks 1-4**: Foundation (core systems, networking)
2. **Weeks 5-8**: Content Systems (races, spells, skills)
3. **Weeks 9-12**: World & Areas (rooms, zones, movement)
4. **Weeks 13-16**: Advanced Features (combat, remorting, equipment)
5. **Weeks 17-20**: Content Creation (all 246 spells, 84 skills, 31+ areas)
6. **Weeks 21-24**: Testing, Polish, Deployment

## File Organization

This migration documentation is organized into focused files for AI agents:

### Data Files (Content Definitions)
- `DATA_RACES.md` - All 24 races with YAML definitions
- `DATA_SPELLS.md` - All 246 spells organized by category
- `DATA_SKILLS.md` - All 84 skills organized by type
- `DATA_WORLD.md` - World/area/room format examples

### System Files (Implementation Guides)
- `SYSTEM_CHARACTER.md` - Character/Player system
- `SYSTEM_RACE.md` - Race system implementation
- `SYSTEM_SPELL.md` - Spell engine implementation
- `SYSTEM_SKILL.md` - Skill system implementation
- `SYSTEM_COMBAT.md` - Combat engine implementation
- `SYSTEM_REMORT.md` - Remort system implementation
- `SYSTEM_WORLD.md` - World/room/area system

### Project Files (Planning & Tasks)
- `PROJECT_STRUCTURE.md` - Complete directory tree
- `AGENT_TASKS.md` - AI agent task breakdown
- `TIMELINE.md` - 24-week development timeline
- `TESTING.md` - Testing strategy
- `DEPLOYMENT.md` - Deployment guide

## How AI Agents Should Use This

Each AI agent working on a specific system should read:

1. **This file (OVERVIEW.md)** - Understand the big picture
2. **Relevant DATA_*.md** - Get the content specifications
3. **Relevant SYSTEM_*.md** - Get implementation guidance
4. **AGENT_TASKS.md** - Find specific tasks to complete
5. **TESTING.md** - Understand testing requirements

### Example: Agent Working on Spell System

**Read these files:**
1. `OVERVIEW.md` (this file)
2. `DATA_SPELLS.md` (all 246 spells)
3. `SYSTEM_SPELL.md` (spell engine implementation)
4. `SYSTEM_COMBAT.md` (damage calculations)
5. `AGENT_TASKS.md` (find spell-related tasks)

**Don't read:**
- `DATA_WORLD.md` (not relevant to spells)
- `SYSTEM_REMORT.md` (not needed yet)
- Full migration plan V4 (too much context)

## Success Criteria

The migration is successful when:

✅ All 24 races are playable with correct stats
✅ All 246 spells are implemented and working
✅ All 84 skills are functional
✅ Combat damage matches WarDome formulas
✅ Unlimited remorting works (+2 stats per remort)
✅ All 31+ areas are recreated and explorable
✅ Players can create characters, explore, fight, cast, remort
✅ File-based saves preserve player data
✅ Hot-reload works for all YAML content
✅ 80%+ test coverage on core systems

## Next Steps

1. Read `PROJECT_STRUCTURE.md` to understand code organization
2. Read `TIMELINE.md` to see the development schedule
3. Read `AGENT_TASKS.md` to find tasks to work on
4. Read system-specific files for implementation details

---

**Remember**: This is a clean slate migration. We're recreating WarDome's content in a modern, maintainable TypeScript codebase designed for AI-assisted development.
