# WarDome MUD: TypeScript/Bun Migration Documentation

This directory contains comprehensive documentation for migrating WarDome MUD from C to TypeScript using Bun runtime.

## Overview

This is a **clean slate migration** - no import tools, no DG Scripts, no OLC editors. All content from WarDome will be recreated as modern YAML files for AI-driven development.

**Timeline**: 24 weeks (6 months)
**Approach**: AI agent-driven development
**Target**: Fully functional MUD with all WarDome content

## Quick Start

**New to this project?**
1. Start with [INDEX.md](./INDEX.md) - navigation guide
2. Read [OVERVIEW.md](./OVERVIEW.md) - project goals and architecture
3. Browse other files based on your role

**AI Agent looking for work?**
1. Read [AGENT_TASKS.md](./AGENT_TASKS.md)
2. Find a task marked `[ ]` (incomplete)
3. Read the required documentation
4. Complete the task
5. Mark it `[x]` when done

## Files in This Directory

### Core Planning
- **[INDEX.md](./INDEX.md)** - Navigation guide for all documentation
- **[OVERVIEW.md](./OVERVIEW.md)** - Project summary, goals, tech stack, architecture
- **[PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)** - Complete directory tree and code organization
- **[AGENT_TASKS.md](./AGENT_TASKS.md)** - Detailed task breakdown (~80 tasks)
- **[TIMELINE.md](./TIMELINE.md)** - 24-week development schedule

### Data Specifications
- **[DATA_RACES.md](./DATA_RACES.md)** - All 24 races with exact stats from WarDome
- **[DATA_SPELLS.md](./DATA_SPELLS.md)** - All 246 spells organized by school
- **[DATA_SKILLS.md](./DATA_SKILLS.md)** - All 84 skills organized by category
- **[DATA_WORLD.md](./DATA_WORLD.md)** - Zone/room format with examples

## What's Different from the Old Plans?

**Previous versions** (MIGRATION_PLAN_V1-V3.md):
- ❌ Monolithic single-file documents (30K+ tokens)
- ❌ Too large for AI agent context windows
- ❌ Mixed data with implementation details

**This version** (bun_migration/ directory):
- ✅ Modular files focused on specific topics
- ✅ Each file fits within AI context limits
- ✅ Clear separation: data vs. implementation vs. planning
- ✅ Navigation guide (INDEX.md)
- ✅ Detailed task breakdown with acceptance criteria

## Who Should Read What?

### Project Managers
→ OVERVIEW.md, TIMELINE.md, AGENT_TASKS.md

### System Architects
→ OVERVIEW.md, PROJECT_STRUCTURE.md, all DATA_*.md

### AI Coding Agents
→ INDEX.md first, then task-specific files

### Content Creators
→ Relevant DATA_*.md files

## Project Stats

- **Total Documentation**: ~8,000 lines
- **Total Tasks**: ~80
- **Estimated Effort**: ~400 hours
- **Timeline**: 24 weeks
- **Content to Create**:
  - 24 race YAML files
  - 246 spell YAML files
  - 84 skill YAML files
  - 31+ zone YAML files
  - 500+ room YAML files

## Key Features

### Clean Slate Approach
- No DG Scripts (~15K LOC removed)
- No OLC editors (~12K LOC removed)
- No import tools
- File-based storage (YAML/JSON)
- Modern TypeScript/Bun architecture

### Content-First Design
- All game content in YAML
- Hot-reload during development
- Type-safe with Zod validation
- Easy to edit and extend

### AI-Friendly Tasks
- Tasks are independent
- Tasks have clear acceptance criteria
- Tasks include required reading
- Tasks fit in AI context windows

## Technology Stack

- **Runtime**: Bun (fast TypeScript execution)
- **Language**: TypeScript 5.0+
- **Data**: YAML files with Zod validation
- **Testing**: Vitest (unit, integration, e2e)
- **Linting**: Biome

## Project Status

- [x] Documentation complete
- [ ] Project initialized
- [ ] Core systems implemented
- [ ] Content created
- [ ] Testing complete
- [ ] Deployed

## Next Steps

1. Initialize Bun/TypeScript project (AGENT_TASKS.md Task 1.1)
2. Implement core utilities (AGENT_TASKS.md Tasks 1.2-1.5)
3. Build game loop and networking (AGENT_TASKS.md Tasks 2.1-2.4)
4. Continue through all phases...

## Directory Structure Preview

The final project will have this structure:

```
wardome-mud/
├── src/                 # TypeScript source
│   ├── core/            # Game loop, server, commands
│   ├── systems/         # Game systems (race, spell, skill, etc.)
│   ├── commands/        # Player commands
│   ├── utils/           # Utilities (dice, colors, etc.)
│   └── types/           # TypeScript types
├── data/                # YAML content
│   ├── races/           # 24 race files
│   ├── spells/          # 246 spell files
│   ├── skills/          # 84 skill files
│   ├── zones/           # Zone definitions
│   └── rooms/           # Room definitions
├── tests/               # Test files
├── saves/               # Player saves
└── logs/                # Log files
```

See [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) for complete details.

## Resources

- **WarDome Reference**: `../WARDOME_REFERENCE.md`
- **WarDome Source**: `../wardome_reference/`
- **tbaMUD Reference**: `../CLAUDE.md`

## Contact & Support

This is an AI-assisted migration project. All work is tracked in AGENT_TASKS.md.

## License

To be determined by project owner.

---

**Start here**: [INDEX.md](./INDEX.md)
**Find work**: [AGENT_TASKS.md](./AGENT_TASKS.md)
**Understand structure**: [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)
