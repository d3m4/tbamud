# WarDome MUD: Project Structure

## Overview

This document defines the complete directory structure and file organization for the TypeScript/Bun MUD implementation.

## Directory Tree

```
wardome-mud/
├── src/
│   ├── core/
│   │   ├── game-loop.ts           # Main game loop
│   │   ├── server.ts               # Network server
│   │   ├── connection.ts           # Connection management
│   │   ├── command-interpreter.ts  # Command parsing
│   │   └── output-formatter.ts     # Text formatting & colors
│   │
│   ├── systems/
│   │   ├── character/
│   │   │   ├── character.ts        # Character class
│   │   │   ├── player.ts           # Player class (extends Character)
│   │   │   ├── npc.ts              # NPC class (extends Character)
│   │   │   ├── stats.ts            # Stat calculations
│   │   │   └── equipment.ts        # Equipment management
│   │   │
│   │   ├── race/
│   │   │   ├── race-engine.ts      # Race system
│   │   │   ├── race-loader.ts      # YAML loader
│   │   │   └── race-schemas.ts     # Zod schemas
│   │   │
│   │   ├── spell/
│   │   │   ├── spell-engine.ts     # Spell casting
│   │   │   ├── spell-loader.ts     # YAML loader
│   │   │   ├── spell-schemas.ts    # Zod schemas
│   │   │   ├── spell-effects.ts    # Effect handlers
│   │   │   └── spell-targeting.ts  # Target resolution
│   │   │
│   │   ├── skill/
│   │   │   ├── skill-engine.ts     # Skill system
│   │   │   ├── skill-loader.ts     # YAML loader
│   │   │   ├── skill-schemas.ts    # Zod schemas
│   │   │   ├── skill-improvement.ts # Skill leveling
│   │   │   └── skill-checks.ts     # Success/fail rolls
│   │   │
│   │   ├── combat/
│   │   │   ├── combat-engine.ts    # Combat manager
│   │   │   ├── damage-calculator.ts # Damage formulas
│   │   │   ├── hit-calculator.ts   # To-hit calculations
│   │   │   ├── critical-hits.ts    # Critical system
│   │   │   └── combat-round.ts     # Round processing
│   │   │
│   │   ├── world/
│   │   │   ├── world-engine.ts     # World manager
│   │   │   ├── room.ts             # Room class
│   │   │   ├── zone.ts             # Zone class
│   │   │   ├── room-loader.ts      # YAML loader
│   │   │   ├── zone-loader.ts      # YAML loader
│   │   │   ├── exit.ts             # Exit/door system
│   │   │   ├── pathfinding.ts      # BFS pathfinding
│   │   │   └── world-schemas.ts    # Zod schemas
│   │   │
│   │   ├── remort/
│   │   │   ├── remort-engine.ts    # Remort system
│   │   │   ├── remort-bonuses.ts   # Stat bonuses
│   │   │   └── remort-process.ts   # Remort workflow
│   │   │
│   │   ├── object/
│   │   │   ├── object.ts           # Object class
│   │   │   ├── object-loader.ts    # YAML loader
│   │   │   ├── object-schemas.ts   # Zod schemas
│   │   │   ├── weapon.ts           # Weapon type
│   │   │   ├── armor.ts            # Armor type
│   │   │   └── container.ts        # Container type
│   │   │
│   │   ├── affect/
│   │   │   ├── affect-engine.ts    # Affect system
│   │   │   ├── affect.ts           # Affect class
│   │   │   └── affect-tick.ts      # Affect duration
│   │   │
│   │   ├── communication/
│   │   │   ├── channels.ts         # Chat channels
│   │   │   ├── emotes.ts           # Emote system
│   │   │   └── messaging.ts        # Message routing
│   │   │
│   │   └── saves/
│   │       ├── player-save.ts      # Player persistence
│   │       ├── save-format.ts      # JSON format
│   │       └── save-loader.ts      # Load/save
│   │
│   ├── commands/
│   │   ├── index.ts                # Command registry
│   │   ├── movement.ts             # n, s, e, w, u, d, etc.
│   │   ├── communication.ts        # say, tell, shout, etc.
│   │   ├── information.ts          # look, examine, score, etc.
│   │   ├── combat.ts               # kill, flee, etc.
│   │   ├── skills.ts               # backstab, bash, hide, etc.
│   │   ├── spells.ts               # cast, memorize, etc.
│   │   ├── objects.ts              # get, drop, wear, remove, etc.
│   │   ├── social.ts               # smile, nod, wave, etc.
│   │   ├── admin.ts                # shutdown, reload, etc.
│   │   └── help.ts                 # help, commands, etc.
│   │
│   ├── utils/
│   │   ├── dice.ts                 # Dice rolling (1d6, 3d8, etc.)
│   │   ├── string.ts               # String utilities
│   │   ├── color.ts                # Color codes
│   │   ├── validation.ts           # Input validation
│   │   ├── logger.ts               # Logging system
│   │   ├── scheduler.ts            # Task scheduler
│   │   └── hot-reload.ts           # File watcher
│   │
│   ├── types/
│   │   ├── character.types.ts      # Character types
│   │   ├── combat.types.ts         # Combat types
│   │   ├── world.types.ts          # World types
│   │   ├── spell.types.ts          # Spell types
│   │   ├── skill.types.ts          # Skill types
│   │   └── common.types.ts         # Shared types
│   │
│   └── index.ts                    # Main entry point
│
├── data/
│   ├── races/
│   │   ├── race-human.yaml
│   │   ├── race-drow.yaml
│   │   ├── race-dwarf.yaml
│   │   └── ... (24 total)
│   │
│   ├── spells/
│   │   ├── evocation/
│   │   │   ├── fireball.spell.yaml
│   │   │   ├── lightning-bolt.spell.yaml
│   │   │   └── ...
│   │   ├── healing/
│   │   │   ├── cure-light.spell.yaml
│   │   │   ├── cure-critic.spell.yaml
│   │   │   └── ...
│   │   ├── custom/
│   │   │   ├── death-scythe.spell.yaml
│   │   │   ├── peace.spell.yaml
│   │   │   └── ...
│   │   └── ... (246 total)
│   │
│   ├── skills/
│   │   ├── combat/
│   │   │   ├── backstab.skill.yaml
│   │   │   ├── bash.skill.yaml
│   │   │   └── ...
│   │   ├── weapon/
│   │   │   ├── slash.skill.yaml
│   │   │   ├── pierce.skill.yaml
│   │   │   └── ...
│   │   └── ... (84 total)
│   │
│   ├── zones/
│   │   ├── zone-midgaard.zone.yaml
│   │   ├── zone-haon-dor.zone.yaml
│   │   └── ... (31+ total)
│   │
│   ├── rooms/
│   │   ├── midgaard/
│   │   │   ├── room-3000.room.yaml
│   │   │   ├── room-3001.room.yaml
│   │   │   └── ... (~100 rooms)
│   │   ├── haon-dor/
│   │   │   └── ...
│   │   └── ...
│   │
│   ├── objects/
│   │   ├── weapons/
│   │   │   ├── sword-short.obj.yaml
│   │   │   ├── dagger-iron.obj.yaml
│   │   │   └── ...
│   │   ├── armor/
│   │   │   ├── leather-armor.obj.yaml
│   │   │   ├── plate-mail.obj.yaml
│   │   │   └── ...
│   │   └── ...
│   │
│   ├── npcs/
│   │   ├── midgaard/
│   │   │   ├── guard.npc.yaml
│   │   │   ├── shopkeeper.npc.yaml
│   │   │   └── ...
│   │   └── ...
│   │
│   ├── socials/
│   │   ├── socials.yaml           # All social commands
│   │
│   ├── help/
│   │   ├── commands.yaml          # Command help
│   │   ├── spells.yaml            # Spell help
│   │   ├── skills.yaml            # Skill help
│   │   └── gameplay.yaml          # Gameplay help
│   │
│   └── config/
│       ├── game.yaml              # Game settings
│       ├── combat.yaml            # Combat settings
│       ├── experience.yaml        # XP tables
│       └── server.yaml            # Server settings
│
├── saves/
│   ├── players/
│   │   ├── a/
│   │   │   ├── alice.json
│   │   │   └── arthur.json
│   │   ├── b/
│   │   │   └── bob.json
│   │   └── ...
│   │
│   └── backups/
│       └── ...
│
├── logs/
│   ├── server.log
│   ├── error.log
│   ├── combat.log
│   └── admin.log
│
├── tests/
│   ├── unit/
│   │   ├── systems/
│   │   │   ├── race-engine.test.ts
│   │   │   ├── spell-engine.test.ts
│   │   │   ├── skill-engine.test.ts
│   │   │   ├── combat-engine.test.ts
│   │   │   └── ...
│   │   ├── utils/
│   │   │   ├── dice.test.ts
│   │   │   └── ...
│   │   └── ...
│   │
│   ├── integration/
│   │   ├── combat-flow.test.ts
│   │   ├── spell-casting.test.ts
│   │   ├── character-creation.test.ts
│   │   └── ...
│   │
│   └── e2e/
│       ├── login-flow.test.ts
│       ├── combat-scenario.test.ts
│       └── ...
│
├── docs/
│   ├── api/                        # Generated TypeDoc
│   ├── design/
│   │   ├── architecture.md
│   │   ├── data-flow.md
│   │   └── ...
│   └── guides/
│       ├── getting-started.md
│       ├── creating-content.md
│       └── ...
│
├── scripts/
│   ├── generate-data.ts            # Generate YAML from templates
│   ├── validate-data.ts            # Validate all YAML files
│   ├── import-area.ts              # Import from old format
│   └── dev-server.ts               # Development server
│
├── .vscode/
│   ├── settings.json
│   ├── launch.json
│   └── extensions.json
│
├── package.json
├── tsconfig.json
├── biome.json                      # Linter config
├── .gitignore
├── .env.example
├── README.md
└── LICENSE
```

## Key Files Explained

### Core Files

**src/index.ts**
```typescript
// Main entry point
import { GameServer } from './core/server';
import { GameLoop } from './core/game-loop';
import { loadAllData } from './utils/data-loader';

async function main() {
  // Load all game data
  await loadAllData();

  // Start server
  const server = new GameServer(4000);
  await server.start();

  // Start game loop
  const gameLoop = new GameLoop();
  gameLoop.start();
}

main();
```

**src/core/game-loop.ts**
```typescript
// Main game loop - runs every 250ms
export class GameLoop {
  private interval: Timer;
  private pulse: number = 0;

  start() {
    this.interval = setInterval(() => {
      this.tick();
    }, 250); // 4 ticks per second
  }

  private tick() {
    this.pulse++;

    // Every tick (0.25s)
    this.processInput();
    this.processOutput();

    // Every 2 seconds (8 ticks)
    if (this.pulse % 8 === 0) {
      this.processCombat();
    }

    // Every 10 seconds (40 ticks)
    if (this.pulse % 40 === 0) {
      this.processMobs();
      this.processZones();
    }

    // Every 30 seconds (120 ticks)
    if (this.pulse % 120 === 0) {
      this.processAffects();
      this.processRegeneration();
    }

    // Every 60 seconds (240 ticks)
    if (this.pulse % 240 === 0) {
      this.processSaves();
    }
  }
}
```

### System Files

**src/systems/race/race-engine.ts**
```typescript
import { z } from 'zod';
import { RaceSchema } from './race-schemas';
import { RaceLoader } from './race-loader';

export type RaceDefinition = z.infer<typeof RaceSchema>;

export class RaceEngine {
  private races = new Map<string, RaceDefinition>();
  private loader: RaceLoader;

  constructor() {
    this.loader = new RaceLoader('./data/races');
  }

  async loadAll(): Promise<void> {
    const races = await this.loader.loadAll();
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

  getStarterRaces(): RaceDefinition[] {
    return this.getAllRaces().filter(r => r.remort_required === 0);
  }
}
```

**src/systems/spell/spell-engine.ts**
```typescript
import { SpellDefinition } from './spell-schemas';
import { Character } from '../character/character';

export class SpellEngine {
  private spells = new Map<string, SpellDefinition>();

  async castSpell(
    caster: Character,
    spellId: string,
    target?: Character
  ): Promise<SpellResult> {
    const spell = this.spells.get(spellId);
    if (!spell) throw new Error(`Spell not found: ${spellId}`);

    // Check requirements
    if (caster.mana < spell.mana_cost) {
      return { success: false, message: "Not enough mana!" };
    }

    // Check restrictions
    if (this.hasRestrictions(caster, spell)) {
      return { success: false, message: "You cannot cast that here!" };
    }

    // Deduct mana
    caster.mana -= spell.mana_cost;

    // Execute effects
    const result = await this.executeEffects(caster, spell, target);

    // Send messages
    this.sendMessages(caster, spell, target, result);

    return result;
  }
}
```

### Configuration Files

**package.json**
```json
{
  "name": "wardome-mud",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "bun --watch src/index.ts",
    "start": "bun src/index.ts",
    "test": "bun test",
    "test:watch": "bun test --watch",
    "lint": "biome check .",
    "lint:fix": "biome check --apply .",
    "format": "biome format --write .",
    "validate": "bun scripts/validate-data.ts",
    "docs": "typedoc src/index.ts"
  },
  "dependencies": {
    "zod": "^3.22.4",
    "js-yaml": "^4.1.0",
    "chalk": "^5.3.0",
    "winston": "^3.11.0",
    "chokidar": "^3.5.3"
  },
  "devDependencies": {
    "@biomejs/biome": "^1.4.1",
    "@types/bun": "latest",
    "@types/js-yaml": "^4.0.9",
    "typedoc": "^0.25.4"
  }
}
```

**tsconfig.json**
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
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "allowSyntheticDefaultImports": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "baseUrl": "./src",
    "paths": {
      "@/*": ["./*"],
      "@systems/*": ["./systems/*"],
      "@commands/*": ["./commands/*"],
      "@utils/*": ["./utils/*"],
      "@types/*": ["./types/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

**biome.json**
```json
{
  "$schema": "https://biomejs.dev/schemas/1.4.1/schema.json",
  "organizeImports": {
    "enabled": true
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true
    }
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2
  }
}
```

**.env.example**
```env
# Server
PORT=4000
HOST=0.0.0.0

# Game
GAME_NAME=WarDome MUD
WELCOME_MESSAGE=Welcome to WarDome!
MAX_PLAYERS=100

# Paths
DATA_DIR=./data
SAVES_DIR=./saves
LOGS_DIR=./logs

# Development
HOT_RELOAD=true
DEBUG=false
LOG_LEVEL=info
```

## File Naming Conventions

- **TypeScript files**: kebab-case (e.g., `game-loop.ts`)
- **Classes**: PascalCase (e.g., `GameLoop`, `SpellEngine`)
- **Interfaces/Types**: PascalCase with suffix (e.g., `CharacterStats`, `SpellDefinition`)
- **Functions**: camelCase (e.g., `castSpell`, `calculateDamage`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `MAX_LEVEL`, `BASE_HITROLL`)
- **YAML files**: kebab-case with type suffix (e.g., `fireball.spell.yaml`, `backstab.skill.yaml`)

## Import Organization

```typescript
// 1. External imports
import { z } from 'zod';
import chalk from 'chalk';

// 2. Internal absolute imports (using @/* paths)
import { Character } from '@systems/character/character';
import { SpellEngine } from '@systems/spell/spell-engine';

// 3. Internal relative imports
import { calculateDamage } from './damage-calculator';
import type { SpellResult } from './spell-schemas';

// 4. Type-only imports
import type { SpellDefinition } from './spell-schemas';
```

## Module Boundaries

Each system should be independent with clear interfaces:

```typescript
// Good: System exports clear interface
export interface ISpellEngine {
  castSpell(caster: Character, spellId: string, target?: Character): Promise<SpellResult>;
  getSpell(id: string): SpellDefinition | undefined;
}

// Bad: System reaches into another system's internals
import { spellEngine['_internalState'] } from './spell-engine'; // ❌
```

## Testing Structure

```typescript
// tests/unit/systems/spell-engine.test.ts
import { describe, expect, test, beforeEach } from 'bun:test';
import { SpellEngine } from '@systems/spell/spell-engine';
import { Character } from '@systems/character/character';

describe('SpellEngine', () => {
  let engine: SpellEngine;
  let caster: Character;

  beforeEach(() => {
    engine = new SpellEngine();
    caster = new Character({ name: 'Test' });
  });

  test('casting fireball costs mana', async () => {
    const initialMana = caster.mana;
    await engine.castSpell(caster, 'spell-fireball');
    expect(caster.mana).toBeLessThan(initialMana);
  });

  test('casting without mana fails', async () => {
    caster.mana = 0;
    const result = await engine.castSpell(caster, 'spell-fireball');
    expect(result.success).toBe(false);
  });
});
```

---

**Status**: Ready for implementation
**Next Steps**: Use this structure to create initial project files
