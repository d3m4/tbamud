# WarDome MUD Migration: Documentation Index

## Quick Start

**New AI Agent? Start here:**
1. Read [OVERVIEW.md](./OVERVIEW.md) (10 min)
2. Read [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) (15 min)
3. Read [AGENT_TASKS.md](./AGENT_TASKS.md) and find a task (5 min)
4. Read task-specific data files
5. Start coding!

**Total onboarding time**: ~30 minutes

---

## Document Overview

### Core Planning Documents

| File | Purpose | Read When |
|------|---------|-----------|
| [OVERVIEW.md](./OVERVIEW.md) | Project goals, tech stack, architecture | First thing, always |
| [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) | Directory tree, file organization | Before writing code |
| [AGENT_TASKS.md](./AGENT_TASKS.md) | Detailed task breakdown with acceptance criteria | To find work |
| [TIMELINE.md](./TIMELINE.md) | 24-week development schedule | To understand phases |

### Data Specification Documents

| File | Purpose | Read When |
|------|---------|-----------|
| [DATA_RACES.md](./DATA_RACES.md) | All 24 races with stats | Working on race system |
| [DATA_SPELLS.md](./DATA_SPELLS.md) | All 246 spells with effects | Working on spell system |
| [DATA_SKILLS.md](./DATA_SKILLS.md) | All 84 skills with mechanics | Working on skill system |
| [DATA_WORLD.md](./DATA_WORLD.md) | Zone/room formats and examples | Working on world system |

---

## By Role

### I'm working on: **Race System**
**Read these files:**
1. OVERVIEW.md (sections: Architecture Principles)
2. DATA_RACES.md (full file)
3. PROJECT_STRUCTURE.md (src/systems/race/ section)
4. AGENT_TASKS.md (Tasks 4.1-4.4)

**You'll implement:**
- Race schemas (Zod)
- Race loader (YAML parsing)
- Race engine (runtime management)
- All 24 race YAML files

### I'm working on: **Spell System**
**Read these files:**
1. OVERVIEW.md (sections: Architecture Principles)
2. DATA_SPELLS.md (full file)
3. PROJECT_STRUCTURE.md (src/systems/spell/ section)
4. AGENT_TASKS.md (Tasks 5.1-5.5)

**You'll implement:**
- Spell schemas (Zod)
- Spell loader (YAML parsing)
- Spell engine (casting logic)
- Spell effects (damage, heal, etc.)
- 50+ spell YAML files

### I'm working on: **Skill System**
**Read these files:**
1. OVERVIEW.md (sections: Architecture Principles)
2. DATA_SKILLS.md (full file)
3. PROJECT_STRUCTURE.md (src/systems/skill/ section)
4. AGENT_TASKS.md (Tasks 6.1-6.5)

**You'll implement:**
- Skill schemas (Zod)
- Skill loader (YAML parsing)
- Skill engine (execution logic)
- Skill improvement (0-100 proficiency)
- 30+ skill YAML files

### I'm working on: **Combat System**
**Read these files:**
1. OVERVIEW.md (sections: Architecture Principles)
2. DATA_SKILLS.md (Combat Skills section)
3. ../WARDOME_REFERENCE.md (Combat System section)
4. PROJECT_STRUCTURE.md (src/systems/combat/ section)
5. AGENT_TASKS.md (Tasks 7.1-7.4)

**You'll implement:**
- Damage calculator (WarDome formula)
- Hit calculator (to-hit vs AC)
- Combat engine (round management)
- Combat round processor

### I'm working on: **World System**
**Read these files:**
1. OVERVIEW.md (sections: Architecture Principles)
2. DATA_WORLD.md (full file)
3. PROJECT_STRUCTURE.md (src/systems/world/ section)
4. AGENT_TASKS.md (Tasks 8.1-8.5)

**You'll implement:**
- Room and zone schemas (Zod)
- Room class
- World engine (room management)
- Pathfinding (BFS)
- Zone YAML files (20+ rooms)

### I'm working on: **Commands**
**Read these files:**
1. OVERVIEW.md (sections: Content-First Design)
2. PROJECT_STRUCTURE.md (src/commands/ section)
3. AGENT_TASKS.md (Tasks 11.1-11.4)

**You'll implement:**
- Movement commands (n, s, e, w, etc.)
- Communication commands (say, tell, etc.)
- Information commands (look, score, etc.)
- Combat commands (kill, flee)

### I'm working on: **Content Creation**
**Read these files:**
1. Relevant DATA_*.md for content type
2. AGENT_TASKS.md (Phase 4 tasks)

**You'll create:**
- Spell YAML files (organized by school)
- Skill YAML files (organized by category)
- Zone YAML files (with rooms)
- Room YAML files (50-100 per zone)

---

## By Phase

### Phase 1: Foundation (Weeks 1-4)
**Focus**: Core infrastructure, character system, data loading

**Key Documents**:
- OVERVIEW.md
- PROJECT_STRUCTURE.md
- DATA_RACES.md
- AGENT_TASKS.md (Phase 1 tasks)

**Deliverables**:
- Running Bun project
- Players can connect
- Characters exist
- All 24 races loaded

### Phase 2: Content Systems (Weeks 5-8)
**Focus**: Spell, skill, combat, world systems

**Key Documents**:
- DATA_SPELLS.md
- DATA_SKILLS.md
- DATA_WORLD.md
- AGENT_TASKS.md (Phase 2 tasks)

**Deliverables**:
- Spells can be cast
- Skills can be used
- Combat works
- Players can explore

### Phase 3: Advanced Features (Weeks 9-12)
**Focus**: Remort, objects, commands, persistence

**Key Documents**:
- ../WARDOME_REFERENCE.md (Remorting section)
- PROJECT_STRUCTURE.md (saves/ section)
- AGENT_TASKS.md (Phase 3 tasks)

**Deliverables**:
- Unlimited remorting
- Objects and equipment
- Full command set
- Player saves work

### Phase 4: Content Creation (Weeks 13-20)
**Focus**: Create all 246 spells, 84 skills, 11+ zones

**Key Documents**:
- DATA_SPELLS.md (all spells)
- DATA_SKILLS.md (all skills)
- DATA_WORLD.md (zone examples)
- AGENT_TASKS.md (Phase 4 tasks)

**Deliverables**:
- 246 spell YAML files
- 84 skill YAML files
- 11+ zone YAML files
- 500+ room YAML files

### Phase 5: Polish & Deploy (Weeks 21-24)
**Focus**: Optimization, testing, documentation, deployment

**Key Documents**:
- TIMELINE.md (success criteria)
- AGENT_TASKS.md (Phase 5 tasks)

**Deliverables**:
- Optimized performance
- 80% test coverage
- Complete documentation
- Live, deployed MUD

---

## Document Sizes

| File | Lines | Content | Read Time |
|------|-------|---------|-----------|
| OVERVIEW.md | ~150 | Project summary | 10 min |
| PROJECT_STRUCTURE.md | ~600 | Code organization | 15 min |
| AGENT_TASKS.md | ~1,000 | Task breakdown | 20 min |
| TIMELINE.md | ~400 | Schedule | 10 min |
| DATA_RACES.md | ~700 | 24 races | 15 min |
| DATA_SPELLS.md | ~2,000 | 246 spells | 30 min |
| DATA_SKILLS.md | ~1,500 | 84 skills | 25 min |
| DATA_WORLD.md | ~600 | Room/zone format | 15 min |

---

## Reading Order Recommendations

### For Project Managers
1. OVERVIEW.md (understand goals)
2. TIMELINE.md (understand schedule)
3. AGENT_TASKS.md (understand work breakdown)

### For System Architects
1. OVERVIEW.md (understand architecture)
2. PROJECT_STRUCTURE.md (understand code organization)
3. All DATA_*.md files (understand data model)

### For AI Coding Agents
1. OVERVIEW.md (understand project)
2. PROJECT_STRUCTURE.md (understand structure)
3. Relevant DATA_*.md for your task
4. AGENT_TASKS.md (find specific task)

### For Content Creators
1. OVERVIEW.md (understand game)
2. Relevant DATA_*.md for content type
3. AGENT_TASKS.md (find content tasks)

---

## Quick Reference

### Stats (6 total)
- STR (Strength)
- DEX (Dexterity)
- CON (Constitution)
- INT (Intelligence)
- WIS (Wisdom)
- CHA (Charisma)

### Races (24 total)
See DATA_RACES.md for complete list

### Spell Schools (9 total)
- Evocation (damage)
- Healing (HP restoration)
- Abjuration (protection)
- Conjuration (summoning)
- Divination (detection)
- Enchantment (buffs/debuffs)
- Transmutation (alteration)
- Necromancy (death/undead)
- Illusion (deception)

### Skill Categories (9 total)
- Combat (backstab, bash, etc.)
- Weapon Proficiencies (slash, pierce, etc.)
- Defensive (parry, dodge, etc.)
- Stealth (hide, sneak, etc.)
- Utility (track, swim, etc.)
- Combat Styles (savage, aiming, etc.)
- Transformation (werewolf, sprite, etc.)
- Crafting (brew, craft, etc.)
- Special (unique abilities)

### Sector Types (10 total)
- Inside
- City
- Field
- Forest
- Hills
- Mountain
- Water (Swim)
- Water (No Swim)
- Underwater
- Flying

---

## External References

### From Original Codebase
- **../CLAUDE.md**: tbaMUD architecture reference
- **../WARDOME_REFERENCE.md**: WarDome content extraction
- **../wardome_reference/**: Cloned WarDome repository

### Tech Stack
- **Bun**: https://bun.sh/
- **Zod**: https://zod.dev/
- **Chokidar**: https://github.com/paulmillr/chokidar
- **Winston**: https://github.com/winstonjs/winston

---

## Status Tracking

Use these files to track progress:

| What | Where |
|------|-------|
| Overall progress | TIMELINE.md (weekly checklist) |
| Task completion | AGENT_TASKS.md (checkboxes) |
| Code implementation | Git commits |
| Tests written | tests/ directory |
| Content created | data/ directory |

---

## Getting Help

### I don't understand the architecture
→ Read OVERVIEW.md sections 1-4

### I don't know what to work on
→ Read AGENT_TASKS.md and find a `[ ]` task

### I don't know how to organize my code
→ Read PROJECT_STRUCTURE.md

### I don't know the data format
→ Read relevant DATA_*.md file

### I don't know the timeline
→ Read TIMELINE.md

### I'm blocked on a dependency
→ Check AGENT_TASKS.md task dependencies graph

---

## Contributing

1. Pick a task from AGENT_TASKS.md
2. Read required documentation
3. Implement the task
4. Write tests (80% coverage target)
5. Mark task as complete `[x]`
6. Submit PR (if using Git)

---

## Success Metrics

Track these metrics weekly:

- [ ] Tasks completed (from AGENT_TASKS.md)
- [ ] Test coverage % (target: 80%)
- [ ] YAML files created (target: 346 total)
- [ ] Code quality (biome lint passes)
- [ ] Performance (game loop < 50ms)
- [ ] Stability (no crashes for 24+ hours)

---

**Last Updated**: 2025-01-XX
**Version**: 1.0
**Status**: Ready for development
