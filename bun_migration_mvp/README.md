# WarDome MUD: MVP (2-Week Playable Demo)

This directory contains documentation for creating a **Minimum Viable Product** of WarDome MUD in 2 weeks.

## What is This?

This is a **focused, simplified version** of the full migration plan. Instead of 24 weeks and all 246 spells, this gets you a **playable MUD in 2 weeks** with:

✅ 3 playable races
✅ 15 spells (damage, healing, utility)
✅ 15 skills (combat, stealth, utility)
✅ 1 complete zone (Newbie Forest, 10-15 rooms)
✅ Basic combat system
✅ Player saves
✅ **Admin website** for easy content editing

## Why MVP First?

1. **Test the concept** - See if the architecture works
2. **Get playable fast** - 2 weeks vs 6 months
3. **Iterate based on feedback** - Test with real players
4. **Prove the tech stack** - Validate Bun/TypeScript/YAML approach
5. **Build confidence** - Complete something before tackling full scope

## Quick Start

**AI Agent starting work:**
1. Read [OVERVIEW.md](./OVERVIEW.md) - 5 minutes
2. Read [AGENT_TASKS_MVP.md](./AGENT_TASKS_MVP.md) - Find a task
3. Read task-specific DATA files
4. Start coding!

**Total onboarding**: ~15 minutes

## What's In This MVP?

### Week 1: Foundation + Admin Website
- Project setup (Bun + TypeScript)
- Core utilities (dice, colors, logging)
- Game loop (4Hz tick rate)
- TCP server (telnet connections)
- Character system (stats, vitals, combat)
- Race system (3 races only)
- **Admin website** (web-based content editor)

### Week 2: Content + Gameplay
- Spell system (15 spells)
- Skill system (15 skills)
- Combat system (WarDome damage formula)
- World system (rooms, zones, exits)
- Newbie Forest zone (10-15 rooms)
- Player saves (JSON persistence)
- Commands (movement, communication, combat)

## Files in This Directory

### Planning
- **[README.md](./README.md)** - This file
- **[OVERVIEW.md](./OVERVIEW.md)** - MVP goals, scope, timeline
- **[TIMELINE_MVP.md](./TIMELINE_MVP.md)** - 2-week schedule
- **[AGENT_TASKS_MVP.md](./AGENT_TASKS_MVP.md)** - ~20 tasks with acceptance criteria

### Architecture
- **[PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)** - Simplified project structure
- **[ADMIN_WEBSITE.md](./ADMIN_WEBSITE.md)** - Web editor specification

### Content Specifications
- **[DATA_RACES_MVP.md](./DATA_RACES_MVP.md)** - 3 races (Human, Elf, Dwarf)
- **[DATA_SPELLS_MVP.md](./DATA_SPELLS_MVP.md)** - 15 core spells
- **[DATA_SKILLS_MVP.md](./DATA_SKILLS_MVP.md)** - 15 core skills
- **[DATA_WORLD_MVP.md](./DATA_WORLD_MVP.md)** - Newbie Forest zone

## Key Differences from Full Plan

| Feature | Full Plan | MVP |
|---------|-----------|-----|
| Timeline | 24 weeks | 2 weeks |
| Races | 24 | 3 |
| Spells | 246 | 15 |
| Skills | 84 | 15 |
| Zones | 31+ | 1 |
| Rooms | 500+ | 10-15 |
| Estimated Hours | 400 | 50 |

## Technology Stack

Same as full plan:
- **Runtime**: Bun
- **Language**: TypeScript 5.0+
- **Data**: YAML + Zod validation
- **Admin UI**: React + Hono
- **Testing**: Vitest

## Success Criteria (2 weeks)

After 2 weeks, you should have:

✅ Players can connect via telnet
✅ Players can create characters (choose from 3 races)
✅ Players can explore Newbie Forest (10-15 rooms)
✅ Players can fight NPCs (basic combat)
✅ Players can cast 15 spells
✅ Players can use 15 skills
✅ Characters save/load correctly
✅ Admin website works for editing content
✅ Game runs stably for 1+ hour

## After MVP: What's Next?

Once MVP is complete:

**Option 1**: Continue with full plan
- Add remaining 21 races
- Add remaining 231 spells
- Add remaining 69 skills
- Add remaining 30 zones

**Option 2**: Iterate on MVP
- Add features based on player feedback
- Fix bugs discovered during testing
- Optimize performance
- Add QoL features

**Option 3**: Ship MVP as-is
- Small but complete MUD
- Good for small player base
- Low maintenance burden

## Who Should Use This?

✅ You want to test the concept fast
✅ You have 2 weeks to dedicate
✅ You want a playable demo before committing to 6 months
✅ You're working solo or with a small team
✅ You prefer iterative development

❌ You want the full WarDome experience immediately
❌ You need all 246 spells from day 1
❌ You don't want to add content later

## Getting Started

1. **Read all files in this directory** (~1 hour)
2. **Start with Task 0.1** (Admin Website)
3. **Follow AGENT_TASKS_MVP.md** in order
4. **Test frequently** as you build
5. **Deploy MVP** after 2 weeks
6. **Gather feedback** from testers
7. **Decide next steps** (continue or iterate)

## Folder Structure (After Build)

```
wardome-mvp/
├── docs/                   # This MVP documentation
├── admin/                  # Admin website (React + Hono)
├── src/                    # Game server (TypeScript)
│   ├── core/
│   ├── systems/
│   ├── commands/
│   └── utils/
├── data/                   # YAML content (3 races, 15 spells, etc.)
│   ├── races/
│   ├── spells/
│   ├── skills/
│   └── zones/
├── saves/                  # Player data
├── tests/                  # Test files
└── package.json
```

## Next Steps

1. Read [OVERVIEW.md](./OVERVIEW.md) for MVP goals
2. Read [AGENT_TASKS_MVP.md](./AGENT_TASKS_MVP.md) for tasks
3. Start with Task 0.1: Build admin website
4. Have fun building! 🚀

---

**Timeline**: 2 weeks
**Estimated Effort**: ~50 hours
**Difficulty**: Moderate
**Reward**: Playable MUD at the end!
