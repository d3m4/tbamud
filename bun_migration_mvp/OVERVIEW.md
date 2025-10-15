# WarDome MUD MVP: Overview

## Project Goal

Create a **playable MUD in 2 weeks** using TypeScript and Bun, based on WarDome's Newbie Forest zone. This is a proof-of-concept to validate the architecture before committing to the full 6-month migration.

## What We're Building

A minimal but complete MUD with:
- **3 Races**: Human, Elf, Dwarf
- **15 Spells**: Core damage, healing, and utility spells
- **15 Skills**: Essential combat, stealth, and utility skills
- **1 Zone**: Newbie Forest (10-15 interconnected rooms)
- **Basic Combat**: WarDome damage formula with multiple attacks
- **Player Persistence**: JSON-based save system
- **Admin Website**: Web UI for editing races, spells, skills, rooms

## Technology Stack

### Runtime & Language
- **Bun**: Fast TypeScript runtime (https://bun.sh)
- **TypeScript 5.0+**: Full type safety
- **Node.js std lib**: Available via Bun compatibility

### Data & Validation
- **YAML**: Human-friendly content format
- **Zod**: Runtime validation and type inference
- **js-yaml**: YAML parsing
- **chokidar**: File watching for hot-reload

### Web Admin
- **Hono**: Fast web framework for Bun
- **React**: Admin UI components
- **Tailwind CSS**: Styling
- **Vite**: Build tool for admin UI

### Development Tools
- **Biome**: Linting and formatting
- **Vitest**: Testing framework

## Architecture Principles

### 1. Content-First Design
All game content in YAML files:
- Easy to read and edit
- Type-safe with Zod validation
- Hot-reload during development
- Git-friendly (track changes)

### 2. Modular Systems
Each system is independent:
- Race system (`src/systems/race/`)
- Spell system (`src/systems/spell/`)
- Skill system (`src/systems/skill/`)
- Combat system (`src/systems/combat/`)
- World system (`src/systems/world/`)

### 3. Admin-First Workflow
Build admin website FIRST (Task 0.1):
- Create/edit content via web UI
- Real-time validation
- Visual room editor
- No need for in-game OLC

### 4. Type Safety
YAML → Zod → TypeScript types:
```typescript
const RaceSchema = z.object({
  id: z.string(),
  name: z.string(),
  stats: z.object({
    strength: z.number(),
    // ...
  })
});

type RaceDefinition = z.infer<typeof RaceSchema>;
```

## Project Timeline (2 Weeks)

### Week 1: Foundation (Days 1-7)
**Days 1-2**: Admin Website
- Hono backend API
- React admin UI
- Race, spell, skill, room editors
- Validation with Zod

**Days 3-4**: Core Infrastructure
- Project setup (Bun + TypeScript)
- Game loop (4Hz tick rate)
- TCP server (telnet)
- Connection management
- Command interpreter

**Days 5-7**: Character & Race System
- Character class (stats, vitals, combat)
- Player class (extends Character)
- NPC class (extends Character)
- Race system (load 3 races from YAML)

### Week 2: Content (Days 8-14)
**Days 8-9**: Spell & Skill Systems
- Spell engine (cast, mana, effects)
- Skill engine (use, proficiency, cooldown)
- Create 15 spell YAML files
- Create 15 skill YAML files

**Days 10-11**: Combat & World
- Damage calculator (WarDome formula)
- Combat engine (rounds, multiple attacks)
- Room class (exits, characters, objects)
- World engine (zone management)
- Create Newbie Forest zone (10-15 rooms)

**Days 12-14**: Commands & Polish
- Movement commands (n, s, e, w, etc.)
- Combat commands (kill, flee)
- Communication commands (say, tell)
- Information commands (look, score)
- Player save/load (JSON)
- Bug fixing and testing

## Success Criteria

After 2 weeks, the MVP is complete if:

✅ **Connectivity**: Players can telnet to port 4000
✅ **Character Creation**: Choose from 3 races
✅ **Exploration**: Walk around Newbie Forest (10-15 rooms)
✅ **Combat**: Fight NPCs with WarDome damage formula
✅ **Spells**: Cast 15 spells (damage, healing, utility)
✅ **Skills**: Use 15 skills (backstab, hide, etc.)
✅ **Persistence**: Character saves/loads correctly
✅ **Admin**: Edit content via web UI
✅ **Stability**: Runs for 1+ hour without crashing

## MVP Scope Limitations

### What's Included ✅
- 3 races (no remorting)
- 15 spells (basic effects only)
- 15 skills (core mechanics)
- 1 zone (Newbie Forest)
- Basic combat (no advanced features)
- Simple NPCs (basic AI)
- Player saves (JSON files)
- Admin website (CRUD operations)

### What's NOT Included ❌
- Remorting system
- Advanced combat (critical hits, styles)
- Complex NPC AI
- Shops and economy
- Quests
- Groups/parties
- PvP
- Advanced spells (summons, teleport)
- Multiple zones
- Objects and equipment (can wield/drop but no stats)

## After MVP: Next Steps

### Option 1: Expand Content
Continue with full migration plan:
- Add 21 more races
- Add 231 more spells
- Add 69 more skills
- Add 30 more zones
- Estimated: 4-5 more months

### Option 2: Iterate MVP
Improve based on feedback:
- Add requested features
- Fix bugs
- Optimize performance
- Add quality-of-life improvements
- Estimated: 2-4 weeks per iteration

### Option 3: Ship As-Is
MVP is a complete (small) MUD:
- Good for 5-10 players
- Low maintenance
- Can add content slowly over time

## File Organization

```
wardome-mvp/
├── docs/                        # This MVP documentation
│   ├── README.md
│   ├── OVERVIEW.md
│   ├── TIMELINE_MVP.md
│   ├── AGENT_TASKS_MVP.md
│   ├── PROJECT_STRUCTURE.md
│   ├── ADMIN_WEBSITE.md
│   ├── DATA_RACES_MVP.md
│   ├── DATA_SPELLS_MVP.md
│   ├── DATA_SKILLS_MVP.md
│   └── DATA_WORLD_MVP.md
│
├── admin/                       # Admin website
│   ├── server/
│   │   └── index.ts            # Hono API
│   └── ui/
│       └── src/                # React app
│
├── src/                         # Game server
│   ├── core/
│   │   ├── game-loop.ts
│   │   ├── server.ts
│   │   ├── connection.ts
│   │   └── command-interpreter.ts
│   ├── systems/
│   │   ├── character/
│   │   ├── race/
│   │   ├── spell/
│   │   ├── skill/
│   │   ├── combat/
│   │   └── world/
│   ├── commands/
│   ├── utils/
│   └── index.ts
│
├── data/                        # YAML content
│   ├── races/                   # 3 files
│   ├── spells/                  # 15 files
│   ├── skills/                  # 15 files
│   └── zones/newbie-forest/     # 1 zone, 10-15 rooms
│
├── saves/                       # Player data
│   └── players/
│
├── tests/                       # Test files
│   ├── unit/
│   └── integration/
│
├── package.json
├── tsconfig.json
├── biome.json
└── .env.example
```

## Development Workflow

### Day 1-2: Build Admin Website
```bash
cd admin
bun install
bun dev              # Start admin UI (port 3000)
```

Visit http://localhost:3000 to create races, spells, skills, rooms

### Day 3+: Build Game Server
```bash
cd ../src
bun install
bun dev              # Start game server (port 4000)
```

Connect via telnet:
```bash
telnet localhost 4000
```

### Hot Reload
Both admin and game watch YAML files:
- Edit race in admin UI
- File saves to `data/races/human.race.yaml`
- Game auto-reloads race definition
- Changes take effect immediately

## Key Features

### 1. Admin Website (New!)
- **Race Editor**: Form for all race stats
- **Spell Editor**: Create spells with effects
- **Skill Editor**: Define skills with requirements
- **Room Editor**: Visual map of zone
- **Live Validation**: Zod catches errors
- **Hot Reload**: Changes reflect in game

### 2. Game Loop
- Runs at 4Hz (250ms ticks)
- Combat every 2 seconds
- Affects tick every 30 seconds
- Saves every 60 seconds

### 3. Combat System
Based on WarDome formula:
```
damage = damroll * 0.8
damage += weapon_dice (XdY)
damage *= (1 + STR / 100)
```

### 4. Spell System
- Mana costs
- Cast times
- Targeting (self, enemy, area)
- Effects (damage, heal, buff)
- Restrictions (nomagic rooms)

### 5. Skill System
- Proficiency 0-100
- Improves with use
- Energy costs
- Cooldowns

## Testing Strategy

### Manual Testing (MVP)
- Create character
- Walk around zone
- Fight NPC
- Cast spells
- Use skills
- Disconnect/reconnect (test saves)

### Automated Testing (If Time)
- Unit tests for damage calculator
- Unit tests for spell effects
- Integration test for combat

## Deployment

### Development
```bash
bun dev
```

### Production
```bash
bun build
bun start
```

Use systemd or pm2 for process management.

## Resources

All documentation is self-contained in `docs/`:
- No external dependencies
- No references to other repos
- All data extracted and included

## Questions?

1. Read relevant DATA_*.md file
2. Check AGENT_TASKS_MVP.md for task details
3. See ADMIN_WEBSITE.md for web UI spec

---

**Goal**: Playable MUD in 2 weeks
**Scope**: Minimal but complete
**Approach**: Admin-first, content-driven
**Success**: Players can connect, explore, and fight
