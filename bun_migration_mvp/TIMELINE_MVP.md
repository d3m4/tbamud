# WarDome MVP: 2-Week Timeline

## Overview

**Duration**: 14 days (2 weeks)
**Estimated Effort**: 50-75 hours
**Goal**: Playable MUD with 3 races, 15 spells, 15 skills, 1 zone

## Daily Breakdown

### Week 1: Foundation

#### Day 1 (Monday): Admin Website - Backend
**Hours**: 4-5 hours
**Focus**: Build API for content editing

- [ ] Initialize admin project (Task 0.1) - 1h
- [ ] Build Hono API backend (Task 0.2) - 3h
  - GET /api/races
  - POST /api/races/:id
  - GET /api/spells
  - POST /api/spells/:id
  - YAML read/write
  - Zod validation

**Deliverable**: API responds on port 3000

#### Day 2 (Tuesday): Admin Website - Frontend
**Hours**: 6-8 hours
**Focus**: Build React UI for editing

- [ ] Build race editor UI (Task 0.3) - 4h
- [ ] Build spell/skill editor UI (Task 0.4) - 4h

**Deliverable**: Can create/edit all content via web UI

#### Day 3 (Wednesday): Game Core - Setup
**Hours**: 4-5 hours
**Focus**: Project initialization

- [ ] Initialize game project (Task 1.1) - 1h
- [ ] Implement utilities (Task 1.2) - 3h
  - Dice rolling
  - Colors
  - Logging

**Deliverable**: `bun dev` runs, utilities work

#### Day 4 (Thursday): Game Core - Networking
**Hours**: 5-6 hours
**Focus**: Get telnet working

- [ ] Implement game loop (Task 1.3) - 2h
- [ ] Implement TCP server (Task 1.4) - 3h

**Deliverable**: Can connect via `telnet localhost 4000`

#### Day 5 (Friday): Character System - Part 1
**Hours**: 4-5 hours
**Focus**: Character foundation

- [ ] Implement connection & commands (Task 1.5) - 3h
- [ ] Implement character types (Task 2.1) - 1h

**Deliverable**: Commands parse correctly

#### Day 6 (Saturday): Character System - Part 2
**Hours**: 4-5 hours
**Focus**: Character classes

- [ ] Implement character classes (Task 2.2) - 4h
  - Character base class
  - Player class
  - NPC class

**Deliverable**: Characters exist in memory

#### Day 7 (Sunday): Race System
**Hours**: 3-4 hours
**Focus**: Race loading

- [ ] Implement race system (Task 2.3) - 3h
- [ ] Create race YAML files (Task 2.4) - 30m

**Deliverable**: All 3 races loadable

**Week 1 Total**: ~30-38 hours

---

### Week 2: Content & Gameplay

#### Day 8 (Monday): Spell System
**Hours**: 7-8 hours
**Focus**: Magic system

- [ ] Implement spell system (Task 3.1) - 5h
  - Schemas, loader, engine
  - Effect handlers
- [ ] Create spell YAML files (Task 3.2) - 2h

**Deliverable**: Can cast 15 spells

#### Day 9 (Tuesday): Skill System
**Hours**: 7-8 hours
**Focus**: Skill mechanics

- [ ] Implement skill system (Task 3.3) - 5h
  - Schemas, loader, engine
  - Proficiency system
- [ ] Create skill YAML files (Task 3.4) - 2h

**Deliverable**: Can use 15 skills

#### Day 10 (Wednesday): Combat System
**Hours**: 6-7 hours
**Focus**: Fighting mechanics

- [ ] Implement combat system (Task 4.1) - 6h
  - Damage calculator
  - Hit calculator
  - Combat engine
  - Combat rounds

**Deliverable**: Can fight NPCs

#### Day 11 (Thursday): World System
**Hours**: 5-6 hours
**Focus**: Room/zone loading

- [ ] Implement world system (Task 4.2) - 5h
  - Schemas, room, zone
  - World engine

**Deliverable**: Can load zones

#### Day 12 (Friday): Content Creation
**Hours**: 5-6 hours
**Focus**: Build the zone

- [ ] Create Newbie Forest zone (Task 4.3) - 3h
- [ ] Create NPCs (Task 4.4) - 1h
- [ ] Create objects (Task 4.5) - 1h

**Deliverable**: Explorable 12-room zone

#### Day 13 (Saturday): Commands
**Hours**: 7-9 hours
**Focus**: Player commands

- [ ] Movement commands (Task 5.1) - 2h
- [ ] Combat commands (Task 5.2) - 2h
- [ ] Communication commands (Task 5.3) - 2h
- [ ] Information commands (Task 5.4) - 3h

**Deliverable**: Full command set

#### Day 14 (Sunday): Polish & Deploy
**Hours**: 3-5 hours
**Focus**: Finish and test

- [ ] Player saves (Task 5.5) - 3h
- [ ] Bug fixing
- [ ] Testing with real players
- [ ] Deploy

**Deliverable**: PLAYABLE MUD! 🎉

**Week 2 Total**: ~40-49 hours

---

## Total Timeline

**Total Estimated Hours**: 70-87 hours
**Realistic for 2 weeks**: Yes, with 5-6 hours/day
**With 2 agents**: Can complete in 10-12 days

## Milestones

### Milestone 1: "Admin Works" (End of Day 2)
✅ Can edit races, spells, skills via web UI
✅ YAML files save correctly
✅ Validation works

### Milestone 2: "Connected" (End of Day 4)
✅ Can telnet to port 4000
✅ See welcome message
✅ Type commands

### Milestone 3: "Character Created" (End of Day 7)
✅ Can create character
✅ Choose from 3 races
✅ See character stats

### Milestone 4: "First Spell" (End of Day 8)
✅ Can cast Magic Missile
✅ Spell costs mana
✅ Spell deals damage

### Milestone 5: "First Skill" (End of Day 9)
✅ Can use Kick
✅ Skill costs energy
✅ Skill improves with use

### Milestone 6: "First Fight" (End of Day 10)
✅ Can kill a rabbit
✅ Combat rounds work
✅ Damage formula correct

### Milestone 7: "Exploration" (End of Day 12)
✅ Can walk around Newbie Forest
✅ See room descriptions
✅ Encounter NPCs

### Milestone 8: "PLAYABLE!" (End of Day 14)
✅ Complete gameplay loop
✅ Characters save/load
✅ Ready for players!

## Risk Management

### Common Delays

| Risk | Mitigation | Time Buffer |
|------|------------|-------------|
| Combat bugs | Start testing Day 10 | +1 day |
| YAML loading issues | Test early with race system | +0.5 day |
| Networking problems | Use proven libraries | +0.5 day |
| Spell effects complex | Start with simple effects | +1 day |

**Total buffer**: 3 days built into estimates

## Daily Checklist Template

Use this each day:

### Day X: [Name]
**Date**: [YYYY-MM-DD]
**Hours worked**: X
**Tasks completed**:
- [x] Task X.X
- [ ] Task X.X (in progress)

**Blockers**: None / [List]
**Tomorrow**: [Next tasks]

## Progress Tracking

Update after each day:

**Week 1 Progress**:
- Day 1: ☐
- Day 2: ☐
- Day 3: ☐
- Day 4: ☐
- Day 5: ☐
- Day 6: ☐
- Day 7: ☐

**Week 2 Progress**:
- Day 8: ☐
- Day 9: ☐
- Day 10: ☐
- Day 11: ☐
- Day 12: ☐
- Day 13: ☐
- Day 14: ☐

## Flex Days

If ahead of schedule:
- Add more spells/skills
- Add more rooms to zone
- Improve admin UI
- Add tests

If behind schedule:
- Reduce spell count (10 instead of 15)
- Reduce skill count (10 instead of 15)
- Reduce zone size (8 rooms instead of 12)
- Skip admin website polish

## Success Criteria

At end of 2 weeks:

**Minimum (MVP)**:
✅ 3 races selectable
✅ 10+ spells working
✅ 10+ skills working
✅ 1 zone with 8+ rooms
✅ Combat works
✅ Characters save

**Target (Full MVP)**:
✅ 3 races
✅ 15 spells
✅ 15 skills
✅ 12-room zone
✅ Full commands
✅ Admin website
✅ Polished

**Stretch (Bonus)**:
✅ 20 spells
✅ 20 skills
✅ 2 zones
✅ Quests
✅ More NPCs

## After MVP

### Week 3 Options:
1. **Polish**: Fix bugs, improve UX
2. **Content**: Add more spells/skills/zones
3. **Features**: Add groups, shops, quests
4. **Deploy**: Get players, gather feedback

### Long-term (Months 2-6):
- Continue with full migration plan
- Add remaining 21 races
- Add remaining 231 spells
- Add remaining 69 skills
- Add remaining 30 zones

---

**Start Date**: [TBD]
**End Date**: [Start + 14 days]
**Status**: Ready to begin
**First Task**: Day 1, Task 0.1 (Initialize admin project)
