# MVP to Full Migration Transition Guide

This document explains how to scale from the 2-week MVP (in `bun_migration_mvp/`) to the complete 24-week full migration (in `bun_migration/`).

## Overview

The MVP is designed as a **proof of concept** that validates:
- The TypeScript/Bun architecture works
- YAML + Zod content system is viable
- Admin website speeds up content creation
- Core game systems function correctly

Once the MVP is complete and tested, you'll expand it into the full WarDome II migration by adding more content and systems incrementally.

## What You Already Have (After MVP)

After completing the MVP, you'll have a working foundation:

### ✅ Core Systems
- Game loop (4Hz tick rate)
- TCP telnet server
- Command parser
- Player authentication
- Character creation
- Combat system (basic)
- Spell system (15 spells)
- Skill system (15 skills)
- Movement system
- Room system

### ✅ Infrastructure
- Admin website for content editing
- YAML → Zod → TypeScript pipeline
- Hot-reload for development
- File-based storage
- Type-safe data loading

### ✅ Content
- 3 races (Human, Elf, Dwarf)
- 15 spells (5 damage, 5 healing, 5 utility)
- 15 skills (6 combat, 4 stealth, 5 utility)
- 1 zone (Newbie Forest: 12 rooms, 8 NPCs, 5 objects)

## What Changes in Full Migration

The full migration adds **scale and depth**, not new architecture. You'll be adding more content using the same patterns.

### Content Expansion

| Category | MVP | Full | How to Add |
|----------|-----|------|------------|
| **Races** | 3 | 24 | Add YAML files to `data/races/` |
| **Spells** | 15 | 246 | Add YAML files to `data/spells/` |
| **Skills** | 15 | 84 | Add YAML files to `data/skills/` |
| **Zones** | 1 | 31+ | Add YAML files to `data/zones/` |
| **Rooms** | 12 | 2000+ | Expand zone files |
| **NPCs** | 8 | 500+ | Add to zone files |
| **Objects** | 5 | 800+ | Add to zone files |

### New Systems to Add

These systems don't exist in MVP but are needed for full migration:

1. **Remort System** (Phase 3)
   - Unlimited remorting
   - +2 to all stats per remort
   - Remort requirements per race

2. **Class System** (Phase 2)
   - Warrior, Cleric, Thief, Mage classes
   - Class-specific abilities
   - Multi-class support

3. **Equipment System** (Phase 2)
   - Wear locations (head, body, legs, etc.)
   - Equipment stats and bonuses
   - Weapon damage types

4. **Magic Schools** (Phase 3)
   - 9 schools of magic (Evocation, Necromancy, etc.)
   - School specialization bonuses
   - Opposing school penalties

5. **Advanced Combat** (Phase 3)
   - Dual-wield system
   - Weapon styles (slash, pierce, etc.)
   - Critical hits and fumbles
   - Damage mitigation (armor, resistance)

6. **Quest System** (Phase 4)
   - Quest definitions in YAML
   - Quest progression tracking
   - Rewards and reputation

7. **Social System** (Phase 4)
   - Clans/Guilds
   - Player groups
   - Communication channels

8. **Economy System** (Phase 4)
   - Shops with inventory
   - Currency system
   - Trading between players

## Transition Strategy

### Step 1: Complete and Test MVP (Week 1-2)

Follow `bun_migration_mvp/TIMELINE_MVP.md`:
- Build admin website first
- Implement core systems
- Add MVP content
- Test thoroughly with players

**Success Criteria**:
- [ ] Players can create characters (3 races)
- [ ] Players can level 1-10 in Newbie Forest
- [ ] All 15 spells work correctly
- [ ] All 15 skills work correctly
- [ ] Combat is balanced and fun
- [ ] No critical bugs

### Step 2: Content Expansion (Week 3-6)

Use the admin website to add more content without touching code:

**Week 3: Races**
- Add remaining 21 races using admin website
- Reference `bun_migration/DATA_RACES.md` for stats
- Test each race creation flow

**Week 4: Spells (Part 1)**
- Add 50 more spells (total: 65)
- Focus on common spells from all schools
- Test spell casting and effects

**Week 5: Skills**
- Add remaining 69 skills (total: 84)
- Add weapon proficiencies
- Test skill progression

**Week 6: Spells (Part 2)**
- Add remaining 181 spells (total: 246)
- Add rare/powerful spells
- Balance mana costs and cooldowns

### Step 3: New Systems (Week 7-12)

Follow `bun_migration/AGENT_TASKS.md` Phase 2:

**Week 7-8: Class System**
- Implement 4 base classes
- Add class selection to character creation
- Add class-specific abilities

**Week 9: Equipment System**
- Implement wear locations
- Add equipment loading from YAML
- Add equipment stats

**Week 10-11: Advanced Combat**
- Add dual-wield
- Add weapon styles
- Add critical hits

**Week 12: Remort System**
- Implement remort command
- Add stat bonuses per remort
- Add remort requirements

### Step 4: World Expansion (Week 13-18)

Add remaining 30 zones incrementally:

**Strategy**:
1. Choose a zone from `bun_migration/DATA_WORLD.md`
2. Create zone YAML file with rooms
3. Add NPCs and objects for that zone
4. Test zone connectivity and balance
5. Repeat

**Priority Order**:
1. Newbie zones (levels 1-10): 3 zones
2. Low-level zones (11-20): 5 zones
3. Mid-level zones (21-40): 8 zones
4. High-level zones (41-60): 10 zones
5. Epic zones (61+): 5 zones

Use admin website to make this faster!

### Step 5: Advanced Features (Week 19-24)

Follow `bun_migration/AGENT_TASKS.md` Phase 4-5:

**Week 19-20: Quest System**
- Define quest YAML schema
- Implement quest tracking
- Add 10 starter quests

**Week 21: Social Features**
- Implement clans/guilds
- Add group system
- Add communication channels

**Week 22: Economy**
- Implement shops
- Add currency
- Add trading

**Week 23: Polish**
- Balance all content
- Fix bugs
- Optimize performance

**Week 24: Launch Prep**
- Final testing
- Write documentation
- Deploy to production

## File-by-File Comparison

### Data Files

**MVP** (`bun_migration_mvp/`):
```
DATA_RACES_MVP.md       - 3 races with full specs
DATA_SPELLS_MVP.md      - 15 spells with full specs
DATA_SKILLS_MVP.md      - 15 skills with full specs
DATA_WORLD_MVP.md       - 1 zone (Newbie Forest)
```

**Full** (`bun_migration/`):
```
DATA_RACES.md           - All 24 races with full specs
DATA_SPELLS.md          - All 246 spells organized by school
DATA_SKILLS.md          - All 84 skills organized by category
DATA_WORLD.md           - All 31+ zones with format specs
```

### Project Structure

**MVP** (`bun_migration_mvp/PROJECT_STRUCTURE.md`):
```
src/
  core/        - Game loop, server
  systems/     - Combat, spell, skill, movement, room
  data/        - Loaders and schemas
  commands/    - Player commands
```

**Full** (`bun_migration/PROJECT_STRUCTURE.md`):
```
src/
  core/        - Game loop, server
  systems/     - Combat, spell, skill, movement, room, remort, class, quest, social, economy
  data/        - Loaders and schemas (more schemas!)
  commands/    - Player commands (more commands!)
```

The **structure stays the same**, you just add more files to each directory!

### Tasks

**MVP**: 25 tasks in 2 weeks (`bun_migration_mvp/AGENT_TASKS_MVP.md`)
**Full**: ~80 tasks in 24 weeks (`bun_migration/AGENT_TASKS.md`)

The full task list breaks down like this:
- **Phase 1 (Week 1-6)**: Foundation - Same as MVP + content expansion
- **Phase 2 (Week 7-12)**: Core Systems - Classes, equipment, advanced combat
- **Phase 3 (Week 13-18)**: World Building - Add all zones
- **Phase 4 (Week 19-22)**: Advanced Features - Quests, social, economy
- **Phase 5 (Week 23-24)**: Polish & Launch

## Using the Admin Website

The admin website is your **secret weapon** for scaling from MVP to full:

### During MVP
- Create 3 race definitions
- Create 15 spell definitions
- Create 15 skill definitions
- Test the editing workflow

### After MVP
- **Races**: Use forms to add 21 more races (much faster than writing YAML!)
- **Spells**: Add 231 more spells using the spell form
- **Skills**: Add 69 more skills using the skill form
- **Zones**: Create entire zones with rooms, NPCs, objects using zone editor

**Time Savings**:
- Manual YAML: ~10 min per spell × 231 spells = **38.5 hours**
- Admin website: ~2 min per spell × 231 spells = **7.7 hours**
- **Saves ~31 hours** on spells alone!

## Validation Strategy

As you scale, validation becomes critical:

### MVP Validation
- 33 total content items (3 races + 15 spells + 15 skills)
- Test everything manually
- Fix bugs immediately

### Full Validation
- 354 total content items (24 races + 246 spells + 84 skills)
- **Cannot test everything manually!**

**Strategy**:
1. **Zod catches schema errors** automatically
2. **Unit tests** for each system
3. **Integration tests** for common workflows
4. **Smoke tests** for all content (load without crashing)
5. **Player testing** for balance and fun

Add tests incrementally as you add content!

## When to Reference Each Folder

### Use `bun_migration_mvp/` when:
- Building the initial foundation (Week 1-2)
- Understanding core architecture
- Creating the admin website
- Testing basic game loops
- Validating the approach works

### Use `bun_migration/` when:
- Adding more races (beyond 3)
- Adding more spells (beyond 15)
- Adding more skills (beyond 15)
- Adding new zones (beyond Newbie Forest)
- Implementing new systems (remort, class, quest, etc.)
- Following the 24-week timeline

## Common Pitfalls

### Pitfall 1: Adding Too Much Too Fast
**Problem**: Try to implement all 246 spells in week 3
**Solution**: Add content in batches (50 spells per week), test between batches

### Pitfall 2: Skipping the Admin Website
**Problem**: Try to write all YAML files manually
**Solution**: Build admin website first (Task 0.1), use it to create content 5-10x faster

### Pitfall 3: Not Testing Incrementally
**Problem**: Add 100 items, then discover core bug affecting all of them
**Solution**: Test after each batch (add 20 spells → test → add 20 more)

### Pitfall 4: Ignoring Balance
**Problem**: Add all content with WarDome stats, discover everything is broken
**Solution**: Playtest frequently, adjust stats in admin website, iterate

### Pitfall 5: Forgetting the MVP Lessons
**Problem**: Rewrite systems instead of extending them
**Solution**: Keep the same patterns from MVP, just add more files

## Decision Points

### Decision 1: MVP First or Full Immediately?

**Recommendation**: **MVP First**

**Why**:
- Validates architecture in 2 weeks
- Tests if TypeScript/Bun/YAML approach works
- Proves admin website saves time
- Identifies problems early
- Low risk (2 weeks vs 24 weeks)

**If MVP succeeds**: Scale to full with confidence
**If MVP fails**: Pivot or abandon without wasting 6 months

### Decision 2: Parallel Development or Sequential?

For content expansion (Step 2), you have options:

**Sequential** (Recommended):
- Week 3: Races only
- Week 4: Spells (batch 1)
- Week 5: Skills
- Week 6: Spells (batch 2)

**Parallel**:
- Weeks 3-6: Add races, spells, skills simultaneously

**Recommendation**: **Sequential**
- Easier to debug issues
- Can focus on quality
- Less overwhelming
- Better for solo developer

### Decision 3: When to Add Tests?

**MVP**: Minimal tests (smoke tests only)
**Full**: Comprehensive tests

**Add tests when**:
- Core systems stabilize (Week 6)
- Before adding 100+ content items (Week 7)
- Before implementing new systems (Week 8+)

## Success Metrics

Track these metrics to know you're ready to scale:

### After MVP (Week 2)
- [ ] 3 races, 15 spells, 15 skills, 1 zone **all work**
- [ ] Admin website **saves time** vs manual YAML
- [ ] Players can **reach level 10** in Newbie Forest
- [ ] No **critical bugs** (crashes, data loss)
- [ ] You **understand the codebase** well

### After Content Expansion (Week 6)
- [ ] 24 races, 65 spells, 84 skills **all load**
- [ ] Players tested **5+ races**
- [ ] Admin website used to create **90%+ of content**
- [ ] Performance is **acceptable** (no lag)

### After New Systems (Week 12)
- [ ] Classes, equipment, remort **fully functional**
- [ ] Advanced combat **feels good**
- [ ] No **regressions** in existing systems
- [ ] Test coverage **>60%**

### After World Expansion (Week 18)
- [ ] 31+ zones **all accessible**
- [ ] Players can **level 1-60+**
- [ ] Each zone **feels unique**
- [ ] Balance is **reasonable** (will iterate)

### Launch Ready (Week 24)
- [ ] All systems **stable**
- [ ] All content **playable**
- [ ] Performance **optimized**
- [ ] Documentation **complete**
- [ ] Ready for **public players**

## Recommended Reading Order

When you're ready to scale from MVP to full:

1. **Read this document** (you are here!)
2. **Complete MVP** using `bun_migration_mvp/` files
3. **Test MVP thoroughly** with players
4. **Review** `bun_migration/OVERVIEW.md` for full scope
5. **Reference** `bun_migration/DATA_*.md` as you add content
6. **Follow** `bun_migration/AGENT_TASKS.md` for implementation order
7. **Track progress** with `bun_migration/TIMELINE.md`

## Final Thoughts

The MVP is **not throwaway code**. It's the **foundation** you'll build on.

Every system in the MVP will be used in the full migration:
- Game loop → stays the same
- Command parser → add more commands
- Combat system → add more features
- Spell system → add more spells
- Skill system → add more skills
- Admin website → add more content

You're not migrating twice. You're:
1. **Validating** with MVP (2 weeks)
2. **Scaling** to full (22 more weeks)

The architecture stays the same. You just add more content and systems incrementally.

Good luck! 🚀
