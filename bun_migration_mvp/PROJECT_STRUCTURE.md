# WarDome MVP: Project Structure

## Overview

This document defines the directory structure and file organization for the MVP. This is a **simplified version** focused only on what's needed for the 2-week MVP.

## Complete Directory Tree

```
wardome-mvp/
├── docs/                           # This MVP documentation
│   ├── README.md
│   ├── INDEX.md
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
├── admin/                          # Admin website
│   ├── server/
│   │   ├── index.ts                # Hono server
│   │   ├── routes/
│   │   │   ├── races.ts
│   │   │   ├── spells.ts
│   │   │   ├── skills.ts
│   │   │   └── rooms.ts
│   │   └── utils/
│   │       ├── yaml.ts
│   │       └── validate.ts
│   ├── ui/
│   │   ├── src/
│   │   │   ├── App.tsx
│   │   │   ├── pages/
│   │   │   │   ├── RaceEditor.tsx
│   │   │   │   ├── SpellEditor.tsx
│   │   │   │   ├── SkillEditor.tsx
│   │   │   │   └── RoomEditor.tsx
│   │   │   ├── components/
│   │   │   │   ├── RaceForm.tsx
│   │   │   │   ├── SpellForm.tsx
│   │   │   │   └── SkillForm.tsx
│   │   │   └── api/
│   │   │       └── client.ts
│   │   ├── package.json
│   │   └── vite.config.ts
│   └── package.json
│
├── src/                            # Game server
│   ├── core/
│   │   ├── game-loop.ts            # Main game loop (4Hz)
│   │   ├── server.ts               # TCP server
│   │   ├── connection.ts           # Connection management
│   │   └── command-interpreter.ts  # Command parsing
│   │
│   ├── systems/
│   │   ├── character/
│   │   │   ├── character.ts        # Base Character class
│   │   │   ├── player.ts           # Player class
│   │   │   └── npc.ts              # NPC class
│   │   │
│   │   ├── race/
│   │   │   ├── race-schemas.ts     # Zod schemas
│   │   │   ├── race-loader.ts      # YAML loader
│   │   │   └── race-engine.ts      # Race management
│   │   │
│   │   ├── spell/
│   │   │   ├── spell-schemas.ts    # Zod schemas
│   │   │   ├── spell-loader.ts     # YAML loader
│   │   │   ├── spell-engine.ts     # Casting engine
│   │   │   └── spell-effects.ts    # Effect handlers
│   │   │
│   │   ├── skill/
│   │   │   ├── skill-schemas.ts    # Zod schemas
│   │   │   ├── skill-loader.ts     # YAML loader
│   │   │   ├── skill-engine.ts     # Skill system
│   │   │   └── skill-improvement.ts# Proficiency
│   │   │
│   │   ├── combat/
│   │   │   ├── combat-engine.ts    # Combat manager
│   │   │   ├── damage-calculator.ts# Damage formulas
│   │   │   ├── hit-calculator.ts   # To-hit calculation
│   │   │   └── combat-round.ts     # Round processing
│   │   │
│   │   ├── world/
│   │   │   ├── world-schemas.ts    # Zod schemas
│   │   │   ├── room.ts             # Room class
│   │   │   ├── zone.ts             # Zone class
│   │   │   ├── room-loader.ts      # YAML loader
│   │   │   └── world-engine.ts     # World management
│   │   │
│   │   └── saves/
│   │       ├── player-save.ts      # Player persistence
│   │       └── save-format.ts      # JSON format
│   │
│   ├── commands/
│   │   ├── index.ts                # Command registry
│   │   ├── movement.ts             # n, s, e, w, u, d
│   │   ├── communication.ts        # say, tell, shout
│   │   ├── information.ts          # look, score, inventory
│   │   └── combat.ts               # kill, flee
│   │
│   ├── utils/
│   │   ├── dice.ts                 # Dice rolling
│   │   ├── color.ts                # ANSI colors
│   │   └── logger.ts               # Winston logging
│   │
│   ├── types/
│   │   ├── character.types.ts      # Character types
│   │   ├── combat.types.ts         # Combat types
│   │   └── common.types.ts         # Shared types
│   │
│   └── index.ts                    # Main entry point
│
├── data/                           # YAML content
│   ├── races/
│   │   ├── race-human.yaml
│   │   ├── race-elf.yaml
│   │   └── race-dwarf.yaml
│   │
│   ├── spells/
│   │   ├── damage/
│   │   │   ├── magic-missile.spell.yaml
│   │   │   ├── burning-hands.spell.yaml
│   │   │   ├── chill-touch.spell.yaml
│   │   │   ├── lightning-bolt.spell.yaml
│   │   │   └── fireball.spell.yaml
│   │   ├── healing/
│   │   │   ├── cure-light.spell.yaml
│   │   │   ├── cure-critic.spell.yaml
│   │   │   ├── armor.spell.yaml
│   │   │   ├── bless.spell.yaml
│   │   │   └── sanctuary.spell.yaml
│   │   └── utility/
│   │       ├── detect-magic.spell.yaml
│   │       ├── detect-invis.spell.yaml
│   │       ├── invisible.spell.yaml
│   │       ├── create-food.spell.yaml
│   │       └── word-of-recall.spell.yaml
│   │
│   ├── skills/
│   │   ├── combat/
│   │   │   ├── backstab.skill.yaml
│   │   │   ├── bash.skill.yaml
│   │   │   ├── kick.skill.yaml
│   │   │   └── rescue.skill.yaml
│   │   ├── defensive/
│   │   │   ├── parry.skill.yaml
│   │   │   └── dodge.skill.yaml
│   │   ├── stealth/
│   │   │   ├── hide.skill.yaml
│   │   │   ├── sneak.skill.yaml
│   │   │   ├── steal.skill.yaml
│   │   │   └── peek.skill.yaml
│   │   └── utility/
│   │       ├── track.skill.yaml
│   │       ├── pick-lock.skill.yaml
│   │       ├── second-attack.skill.yaml
│   │       ├── slash.skill.yaml
│   │       └── pierce.skill.yaml
│   │
│   └── zones/
│       └── newbie-forest/
│           ├── zone-newbie-forest.zone.yaml
│           ├── rooms/
│           │   ├── room-10000.room.yaml
│           │   ├── room-10001.room.yaml
│           │   └── ... (12 total)
│           ├── mobs/
│           │   ├── mob-10001.npc.yaml
│           │   └── ... (8 total)
│           └── objects/
│               ├── obj-10001.obj.yaml
│               └── ... (5 total)
│
├── saves/                          # Player saves
│   └── players/
│       ├── a/
│       ├── b/
│       └── ... (a-z, zzz)
│
├── tests/                          # Test files
│   ├── unit/
│   │   ├── dice.test.ts
│   │   ├── damage-calculator.test.ts
│   │   └── ...
│   └── integration/
│       ├── combat-flow.test.ts
│       └── spell-casting.test.ts
│
├── package.json
├── tsconfig.json
├── biome.json
├── .env.example
├── .gitignore
└── README.md
```

## Key Files Explained

### Entry Point

**src/index.ts**
```typescript
import { GameServer } from './core/server';
import { GameLoop } from './core/game-loop';
import { logger } from './utils/logger';

async function main() {
  logger.info('Starting WarDome MVP...');

  // Start TCP server
  const server = new GameServer(4000);
  await server.start();
  logger.info('Server listening on port 4000');

  // Start game loop
  const gameLoop = new GameLoop();
  gameLoop.start();
  logger.info('Game loop started at 4Hz');
}

main().catch(console.error);
```

### Game Loop

**src/core/game-loop.ts**
```typescript
export class GameLoop {
  private pulse: number = 0;

  start() {
    setInterval(() => this.tick(), 250); // 4Hz
  }

  private tick() {
    this.pulse++;

    // Every tick
    this.processInput();
    this.processOutput();

    // Every 2 seconds (8 ticks)
    if (this.pulse % 8 === 0) {
      this.processCombat();
    }

    // Every 30 seconds (120 ticks)
    if (this.pulse % 120 === 0) {
      this.processAffects();
      this.processSaves();
    }
  }
}
```

### Character System

**src/systems/character/character.ts**
```typescript
export class Character {
  constructor(
    public name: string,
    public stats: CharacterStats,
    public vitals: CharacterVitals,
    public combat: CharacterCombat,
  ) {}

  takeDamage(amount: number): void {
    this.vitals.hp -= amount;
    if (this.vitals.hp < 0) this.vitals.hp = 0;
  }

  heal(amount: number): void {
    this.vitals.hp += amount;
    if (this.vitals.hp > this.vitals.max_hp) {
      this.vitals.hp = this.vitals.max_hp;
    }
  }

  isDead(): boolean {
    return this.vitals.hp <= 0;
  }
}
```

### Race System

**src/systems/race/race-engine.ts**
```typescript
import { RaceDefinition } from './race-schemas';
import { RaceLoader } from './race-loader';

export class RaceEngine {
  private races = new Map<string, RaceDefinition>();

  async loadAll(): Promise<void> {
    const loader = new RaceLoader('./data/races');
    const races = await loader.loadAll();
    for (const race of races) {
      this.races.set(race.id, race);
    }
  }

  getRace(id: string): RaceDefinition | undefined {
    return this.races.get(id);
  }

  getAllRaces(): RaceDefinition[] {
    return Array.from(this.races.values());
  }
}
```

## Configuration Files

### package.json

```json
{
  "name": "wardome-mvp",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "bun --watch src/index.ts",
    "start": "bun src/index.ts",
    "test": "bun test",
    "lint": "biome check ."
  },
  "dependencies": {
    "zod": "^3.22.4",
    "js-yaml": "^4.1.0",
    "chalk": "^5.3.0",
    "winston": "^3.11.0"
  },
  "devDependencies": {
    "@biomejs/biome": "^1.4.1",
    "@types/bun": "latest",
    "@types/js-yaml": "^4.0.9"
  }
}
```

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ESNext"],
    "types": ["bun-types"],
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "baseUrl": "./src",
    "paths": {
      "@/*": ["./*"],
      "@systems/*": ["./systems/*"],
      "@commands/*": ["./commands/*"],
      "@utils/*": ["./utils/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

### .env.example

```env
# Server
PORT=4000
HOST=0.0.0.0

# Game
GAME_NAME=WarDome MVP
MAX_PLAYERS=50

# Paths
DATA_DIR=./data
SAVES_DIR=./saves

# Development
DEBUG=false
LOG_LEVEL=info
```

### .gitignore

```
node_modules/
dist/
saves/
*.log
.env
.DS_Store
```

## Import Organization

```typescript
// 1. External imports
import { z } from 'zod';

// 2. Internal absolute imports
import { Character } from '@systems/character/character';
import { SpellEngine } from '@systems/spell/spell-engine';

// 3. Internal relative imports
import { calculateDamage } from './damage-calculator';

// 4. Type-only imports
import type { SpellDefinition } from './spell-schemas';
```

## File Naming Conventions

- **TypeScript**: `kebab-case.ts` (e.g., `game-loop.ts`)
- **Classes**: `PascalCase` (e.g., `GameLoop`, `SpellEngine`)
- **Types**: `PascalCase` suffix (e.g., `CharacterStats`, `SpellDefinition`)
- **Functions**: `camelCase` (e.g., `castSpell`, `calculateDamage`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `MAX_LEVEL`, `BASE_HP`)
- **YAML**: `kebab-case.type.yaml` (e.g., `fireball.spell.yaml`)

## Module Boundaries

Each system is independent:

```typescript
// Good: Clear interface
export interface ISpellEngine {
  castSpell(caster: Character, spellId: string): Promise<void>;
}

// Bad: Reaching into internals
import { spellEngine['_private'] } from './spell-engine'; // ❌
```

## Development Workflow

### Start Game Server

```bash
bun dev
# Runs on port 4000
# Connect via: telnet localhost 4000
```

### Start Admin Website

```bash
cd admin/server
bun run index.ts
# Runs on port 3000
# Visit: http://localhost:3000
```

### Run Tests

```bash
bun test
bun test --watch
```

### Lint & Format

```bash
bun run lint
biome format --write .
```

## Build for Production

```bash
bun build src/index.ts --outdir dist --target bun
bun dist/index.js
```

## Deployment

### Using systemd

```ini
[Unit]
Description=WarDome MUD
After=network.target

[Service]
Type=simple
User=mud
WorkingDirectory=/opt/wardome-mvp
ExecStart=/usr/local/bin/bun src/index.ts
Restart=always

[Install]
WantedBy=multi-user.target
```

### Using Docker

```dockerfile
FROM oven/bun:latest

WORKDIR /app
COPY . .
RUN bun install

EXPOSE 4000
CMD ["bun", "src/index.ts"]
```

## Differences from Full Plan

This MVP structure is **simplified**:

### Removed Systems
- ❌ Remort system (not in MVP)
- ❌ Affect system (basic only)
- ❌ Object system (basic only)
- ❌ Communication system (basic only)

### Simplified Systems
- ⚠️ Combat (no critical hits, styles)
- ⚠️ Spell (basic effects only)
- ⚠️ Skill (basic proficiency only)
- ⚠️ World (no pathfinding yet)

### After MVP
When expanding to full plan, add:
- `src/systems/remort/`
- `src/systems/affect/`
- `src/systems/object/` (full implementation)
- `src/systems/communication/` (channels, emotes)
- More commands in `src/commands/`

---

**Status**: Ready for implementation
**Start**: Create this structure with Task 1.1
**Total Files**: ~80 TypeScript files + ~45 YAML files
