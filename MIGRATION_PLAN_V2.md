# tbaMUD → Modern TypeScript MUD Engine
## Clean Slate Migration Plan for AI Agent Development

## Executive Summary

This is a **clean slate rewrite** of tbaMUD in TypeScript/Bun, removing legacy complexity while preserving core MUD gameplay. The project is designed for **AI coding agent execution** with clear, testable milestones.

### Key Decisions
- ❌ **No DG Scripts** - Game logic in TypeScript (removes ~15K LOC)
- ❌ **No OLC** - Modern admin tools (web panel/CLI) (removes ~12K LOC)
- ✅ **Modern data formats** - YAML/JSON instead of legacy formats
- ✅ **Clean architecture** - No C legacy constraints
- ✅ **AI-first design** - Clear tasks, tests, validation
- 🎯 **Focus**: Stable, performant, extensible MUD core

### Scope Reduction
- **Original C codebase**: ~79,000 LOC
- **Removing scripts + OLC**: ~27,000 LOC (34%)
- **Effective migration**: ~52,000 LOC
- **Estimated timeline**: 3-4 months with AI agents
- **Risk level**: MEDIUM (reduced complexity)

---

## Architecture Vision

### Modern MUD Stack

```
┌─────────────────────────────────────────────┐
│           Web Admin Panel (Optional)         │
│              React + WebSocket               │
└─────────────────────────────────────────────┘
                      ▲
                      │ HTTP/WS
                      ▼
┌─────────────────────────────────────────────┐
│            Bun + TypeScript Server           │
├─────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │  Telnet  │  │WebSocket │  │   API    │  │
│  │  Server  │  │  Server  │  │  Server  │  │
│  └──────────┘  └──────────┘  └──────────┘  │
├─────────────────────────────────────────────┤
│              Game Engine Core                │
│  ┌──────────────────────────────────────┐  │
│  │  Command System                       │  │
│  │  Combat Engine                        │  │
│  │  Movement & Navigation                │  │
│  │  Inventory & Equipment                │  │
│  │  Character Management                 │  │
│  │  Game Loop & Events                   │  │
│  └──────────────────────────────────────┘  │
├─────────────────────────────────────────────┤
│            Data Layer (Modern)               │
│  ┌──────────────────────────────────────┐  │
│  │  YAML World Files                     │  │
│  │  JSON Player Files                    │  │
│  │  SQLite for Analytics (Optional)      │  │
│  │  Redis for Sessions (Optional)        │  │
│  └──────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### Core Principles

1. **TypeScript-First**: Leverage type system for safety
2. **Modular Design**: Clear separation of concerns
3. **Event-Driven**: Async/await throughout
4. **Testable**: Every component has unit tests
5. **Observable**: Built-in metrics and logging
6. **Extensible**: Plugin system for custom content
7. **Modern Protocols**: WebSocket + optional HTTP API

---

## Technology Stack

### Runtime
```json
{
  "runtime": "Bun 1.x",
  "language": "TypeScript 5.x",
  "target": "ESNext"
}
```

### Core Dependencies
```json
{
  "dependencies": {
    "@colyseus/schema": "^2.x",      // Efficient state serialization
    "zod": "^3.x",                    // Runtime validation
    "yaml": "^2.x",                   // YAML parsing
    "commander": "^11.x",             // CLI
    "winston": "^3.x",                // Logging
    "chalk": "^5.x",                  // Terminal colors
    "nanoid": "^5.x"                  // Unique IDs
  },
  "devDependencies": {
    "@types/bun": "latest",
    "vitest": "^1.x",
    "prettier": "^3.x",
    "eslint": "^8.x"
  }
}
```

### Optional Enhancements
```json
{
  "optional": {
    "better-sqlite3": "^9.x",         // Analytics/persistence
    "ioredis": "^5.x",                // Session management
    "@fastify/websocket": "^10.x",   // Alternative WS
    "pino": "^8.x"                    // High-performance logging
  }
}
```

---

## Project Structure

```
mud-engine/
├── src/
│   ├── main.ts                       # Entry point
│   ├── server.ts                     # Server orchestration
│   │
│   ├── core/
│   │   ├── game-loop.ts              # Main game loop
│   │   ├── config.ts                 # Configuration
│   │   ├── constants.ts              # Game constants
│   │   ├── events.ts                 # Event emitter
│   │   └── plugin-manager.ts         # Plugin system
│   │
│   ├── network/
│   │   ├── telnet/
│   │   │   ├── telnet-server.ts      # Telnet listener
│   │   │   ├── telnet-protocol.ts    # IAC negotiation
│   │   │   └── ansi.ts               # Color codes
│   │   ├── websocket/
│   │   │   ├── ws-server.ts          # WebSocket listener
│   │   │   └── ws-protocol.ts        # Message format
│   │   ├── connection.ts             # Abstract connection
│   │   └── session.ts                # Session management
│   │
│   ├── entities/
│   │   ├── base/
│   │   │   ├── entity.ts             # Base entity class
│   │   │   └── identifiable.ts       # ID mixin
│   │   ├── character.ts              # Base character
│   │   ├── player.ts                 # Player character
│   │   ├── npc.ts                    # Non-player character
│   │   ├── item.ts                   # Game items
│   │   ├── room.ts                   # Rooms/locations
│   │   ├── zone.ts                   # Zone/area
│   │   └── affect.ts                 # Effects/buffs
│   │
│   ├── systems/
│   │   ├── combat/
│   │   │   ├── combat-manager.ts     # Combat orchestration
│   │   │   ├── damage-calculator.ts  # Damage formulas
│   │   │   ├── combat-round.ts       # Round resolution
│   │   │   └── fight-actions.ts      # Attack, flee, etc.
│   │   ├── movement/
│   │   │   ├── movement-manager.ts   # Movement validation
│   │   │   ├── pathfinding.ts        # A* pathfinding
│   │   │   └── teleport.ts           # Instant travel
│   │   ├── inventory/
│   │   │   ├── inventory-manager.ts  # Container logic
│   │   │   ├── equipment-manager.ts  # Wear/remove
│   │   │   └── weight-calculator.ts  # Encumbrance
│   │   ├── magic/
│   │   │   ├── spell-system.ts       # Spell casting
│   │   │   ├── mana-manager.ts       # Mana pool
│   │   │   └── spell-effects.ts      # Spell implementations
│   │   ├── skills/
│   │   │   ├── skill-system.ts       # Skill checks
│   │   │   ├── skill-tree.ts         # Progression
│   │   │   └── passive-skills.ts     # Always-on skills
│   │   └── social/
│   │       ├── communication.ts      # Chat channels
│   │       ├── emotes.ts             # Social actions
│   │       └── groups.ts             # Party system
│   │
│   ├── commands/
│   │   ├── command-parser.ts         # Parse input
│   │   ├── command-registry.ts       # Command database
│   │   ├── command-handler.ts        # Execution
│   │   ├── decorators.ts             # @Command decorator
│   │   ├── player/
│   │   │   ├── movement.commands.ts  # north, south, etc.
│   │   │   ├── info.commands.ts      # look, inventory, score
│   │   │   ├── item.commands.ts      # get, drop, wear, etc.
│   │   │   ├── combat.commands.ts    # kill, flee, etc.
│   │   │   ├── chat.commands.ts      # say, tell, shout
│   │   │   ├── magic.commands.ts     # cast, memorize
│   │   │   └── social.commands.ts    # smile, wave, etc.
│   │   └── admin/
│   │       ├── world.commands.ts     # goto, teleport
│   │       ├── player.commands.ts    # kick, ban, promote
│   │       ├── system.commands.ts    # shutdown, reload
│   │       └── debug.commands.ts     # stat, set, test
│   │
│   ├── data/
│   │   ├── loaders/
│   │   │   ├── world-loader.ts       # Load world from YAML
│   │   │   ├── player-loader.ts      # Load players from JSON
│   │   │   ├── zone-loader.ts        # Load zones
│   │   │   └── item-loader.ts        # Load item templates
│   │   ├── savers/
│   │   │   ├── world-saver.ts        # Save world state
│   │   │   └── player-saver.ts       # Save players
│   │   ├── schemas/
│   │   │   ├── world.schema.ts       # Zod schema for world
│   │   │   ├── player.schema.ts      # Zod schema for player
│   │   │   └── item.schema.ts        # Zod schema for items
│   │   ├── repositories/
│   │   │   ├── room.repository.ts    # Room CRUD
│   │   │   ├── player.repository.ts  # Player CRUD
│   │   │   └── item.repository.ts    # Item CRUD
│   │   └── index-manager.ts          # Vnum/ID management
│   │
│   ├── ai/
│   │   ├── npc-ai.ts                 # NPC behavior
│   │   ├── wander.ts                 # Random movement
│   │   ├── aggro.ts                  # Aggression logic
│   │   ├── merchant.ts               # Shop keeper
│   │   └── quest-giver.ts            # Quest NPCs
│   │
│   ├── world/
│   │   ├── world-manager.ts          # World state
│   │   ├── zone-manager.ts           # Zone lifecycle
│   │   ├── room-manager.ts           # Room operations
│   │   ├── spawn-manager.ts          # NPC/item spawning
│   │   ├── reset-manager.ts          # Zone resets
│   │   └── time-manager.ts           # In-game time/weather
│   │
│   ├── utils/
│   │   ├── logger.ts                 # Logging utility
│   │   ├── dice.ts                   # Dice roller
│   │   ├── string-utils.ts           # Text manipulation
│   │   ├── validators.ts             # Input validation
│   │   ├── bit-flags.ts              # Flag operations
│   │   ├── color-codes.ts            # Color processing
│   │   ├── levenshtein.ts            # Fuzzy matching
│   │   └── rate-limiter.ts           # Command throttling
│   │
│   └── types/
│       ├── index.ts                  # Type exports
│       ├── enums.ts                  # Enumerations
│       ├── interfaces.ts             # Core interfaces
│       └── constants.ts              # Type-level constants
│
├── data/                             # Game content (YAML/JSON)
│   ├── world/
│   │   ├── zones/
│   │   │   ├── newbie-zone.yaml
│   │   │   ├── midgaard.yaml
│   │   │   └── ...
│   │   ├── rooms/
│   │   │   └── (generated from zones)
│   │   ├── npcs/
│   │   │   ├── merchants.yaml
│   │   │   ├── guards.yaml
│   │   │   └── ...
│   │   └── items/
│   │       ├── weapons.yaml
│   │       ├── armor.yaml
│   │       ├── consumables.yaml
│   │       └── ...
│   ├── players/
│   │   └── (JSON files, organized by ID)
│   ├── config/
│   │   ├── game.yaml                 # Game settings
│   │   ├── classes.yaml              # Character classes
│   │   ├── races.yaml                # Character races
│   │   ├── skills.yaml               # Skill definitions
│   │   └── spells.yaml               # Spell definitions
│   └── text/
│       ├── motd.txt
│       ├── help/
│       └── ...
│
├── admin/                            # Admin panel (optional)
│   ├── package.json
│   ├── src/
│   │   ├── App.tsx                   # React app
│   │   ├── components/
│   │   └── api/
│   └── dist/
│
├── tests/
│   ├── unit/
│   │   ├── entities/
│   │   ├── systems/
│   │   ├── commands/
│   │   └── utils/
│   ├── integration/
│   │   ├── combat.test.ts
│   │   ├── movement.test.ts
│   │   └── inventory.test.ts
│   └── e2e/
│       ├── player-journey.test.ts
│       └── admin-operations.test.ts
│
├── scripts/
│   ├── migrate-legacy-data.ts        # Convert old formats
│   ├── seed-world.ts                 # Create test world
│   ├── validate-data.ts              # Check YAML validity
│   └── benchmark.ts                  # Performance tests
│
├── docs/
│   ├── architecture.md
│   ├── data-formats.md
│   ├── commands.md
│   └── api.md
│
├── package.json
├── tsconfig.json
├── bunfig.toml
└── README.md
```

---

## Modern Data Formats

### Zone Definition (YAML)

```yaml
# data/world/zones/newbie-zone.yaml
id: "newbie-001"
name: "Newbie Training Grounds"
description: "A safe area for new adventurers to learn the basics"
level_range: [1, 5]
reset_time: 600  # seconds

rooms:
  - id: "newbie-001-001"
    vnum: 3001
    title: "The Training Hall"
    description: |
      You are in a large, well-lit hall with wooden training dummies
      scattered around. Exits lead north and east.
    sector: inside
    flags: [no_mob, safe]
    exits:
      north:
        to: 3002
        keywords: ["door", "north"]
      east:
        to: 3003
        description: "A wooden door leads east"
        flags: [door, closeable]

  - id: "newbie-001-002"
    vnum: 3002
    title: "The Equipment Room"
    description: "Weapon racks line the walls..."
    sector: inside
    spawns:
      - type: npc
        template: "trainer-basic"
        max: 1
      - type: item
        template: "wooden-sword"
        max: 3
        reset_on_take: true

npcs:
  - id: "trainer-basic"
    name: "a training instructor"
    short_desc: "A weathered instructor stands here, ready to help"
    long_desc: |
      This experienced fighter has trained countless adventurers.
      He looks ready to assist you.
    level: 10
    race: human
    class: warrior
    stats:
      strength: 18
      dexterity: 14
      constitution: 16
      intelligence: 12
      wisdom: 13
      charisma: 11
    flags: [sentinel, helper]
    behaviors:
      - type: greet
        message: "Welcome, young adventurer! Need any help?"
      - type: teach
        skills: ["bash", "kick", "rescue"]

items:
  - id: "wooden-sword"
    name: "wooden sword"
    keywords: ["wooden", "sword", "training"]
    short_desc: "a wooden training sword"
    long_desc: "A sturdy wooden sword lies here, well-balanced for training."
    type: weapon
    weight: 3
    value: 10
    stats:
      damage: "1d6"
      hit_bonus: 0
      weapon_type: slash
    flags: [no_sell]
```

### Player File (JSON)

```json
{
  "id": "player-12345",
  "name": "Conan",
  "password_hash": "$2a$10$...",
  "email": "conan@example.com",
  "created_at": "2025-01-15T10:30:00Z",
  "last_login": "2025-10-15T14:25:00Z",
  "play_time": 86400,

  "character": {
    "race": "human",
    "class": "warrior",
    "level": 10,
    "experience": 50000,
    "alignment": 0,

    "stats": {
      "strength": 18,
      "dexterity": 14,
      "constitution": 16,
      "intelligence": 10,
      "wisdom": 10,
      "charisma": 12
    },

    "vitals": {
      "hp": 120,
      "hp_max": 150,
      "mana": 50,
      "mana_max": 50,
      "moves": 200,
      "moves_max": 250
    },

    "position": {
      "zone": "midgaard",
      "room": 3001,
      "standing": "standing"
    },

    "skills": {
      "bash": 75,
      "kick": 60,
      "rescue": 50
    },

    "affects": [
      {
        "type": "strength",
        "modifier": 2,
        "duration": 300,
        "expires_at": "2025-10-15T15:00:00Z"
      }
    ]
  },

  "inventory": [
    {
      "template": "wooden-sword",
      "equipped": "wielding",
      "condition": 100
    },
    {
      "template": "leather-armor",
      "equipped": "body",
      "condition": 85
    }
  ],

  "preferences": {
    "color": true,
    "brief": false,
    "autoloot": true,
    "channels": ["gossip", "auction"]
  }
}
```

### Configuration (YAML)

```yaml
# data/config/game.yaml
server:
  name: "My MUD"
  port: 4000
  ws_port: 4001
  max_players: 100

game:
  starting_zone: "newbie-001"
  starting_room: 3001
  max_level: 50
  pvp_enabled: false
  auto_save_interval: 300

combat:
  round_duration: 2000  # ms
  flee_chance: 0.3
  death_penalty: 0.1    # XP loss

leveling:
  base_xp: 1000
  xp_multiplier: 1.5
  stat_points_per_level: 3
```

---

## AI Agent Development Workflow

### Agent Task Structure

Each task follows this format:

```typescript
interface AgentTask {
  id: string;
  phase: number;
  title: string;
  description: string;
  prerequisites: string[];
  deliverables: Deliverable[];
  testCriteria: TestCriteria[];
  estimatedHours: number;
  complexity: 'low' | 'medium' | 'high';
}

interface Deliverable {
  type: 'code' | 'test' | 'docs' | 'data';
  path: string;
  description: string;
}

interface TestCriteria {
  type: 'unit' | 'integration' | 'e2e';
  description: string;
  acceptanceCriteria: string[];
}
```

### Example Agent Task

```yaml
task: P1T3
phase: 1
title: "Implement Dice Roller Utility"
description: |
  Create a dice rolling utility that supports standard RPG notation
  (e.g., "2d6+3", "1d20", "3d8-2")

prerequisites:
  - P1T1  # Project setup
  - P1T2  # Type definitions

deliverables:
  - type: code
    path: src/utils/dice.ts
    description: "Dice roller with parser and roller"
  - type: test
    path: tests/unit/utils/dice.test.ts
    description: "100% test coverage"
  - type: docs
    path: docs/utils/dice.md
    description: "API documentation with examples"

test_criteria:
  - type: unit
    description: "All dice notation formats work correctly"
    acceptance:
      - "Parses '2d6+3' correctly"
      - "Rolls produce values in expected range"
      - "Handles invalid input gracefully"
      - "Performance: 10,000 rolls < 100ms"

complexity: low
estimated_hours: 2

code_hints:
  - "Use regex to parse dice notation"
  - "Support XdY, XdY+Z, XdY-Z formats"
  - "Use crypto.getRandomValues for randomness"
  - "Cache parsed notation for performance"

validation:
  command: "bun test tests/unit/utils/dice.test.ts"
  coverage_threshold: 100
```

---

## Migration Phases (Revised for AI Agents)

### Phase 1: Foundation (Week 1) 🤖

**Goal**: Project scaffolding, core types, utilities

#### Tasks:

**P1T1: Project Initialization** (2h)
- Initialize Bun project with TypeScript
- Set up linting, formatting (Prettier, ESLint)
- Configure tsconfig.json
- Set up test framework (Vitest)
- Create basic package.json scripts

**P1T2: Type System** (4h)
- Define core enums (Direction, Position, Sector, etc.)
- Create base interfaces (Entity, Identifiable, etc.)
- Define bitvector types
- Type-safe constants

**P1T3: Dice Utility** (2h)
- Parse dice notation (2d6+3)
- Roll dice with crypto.getRandomValues
- 100% test coverage

**P1T4: String Utilities** (3h)
- Text wrapping
- Color code processing
- Capitalization helpers
- Input sanitization

**P1T5: Bit Flag Utilities** (2h)
- Flag operations (has, set, remove)
- Support BigInt or arrays
- Type-safe flag enums

**P1T6: Logger Setup** (3h)
- Winston logger configuration
- Multiple log levels
- File and console output
- Colored terminal output

**P1T7: Validators** (2h)
- Name validation
- Command validation
- Input sanitization
- Zod schema helpers

**Deliverables**:
- ✅ Complete `src/types/`
- ✅ Complete `src/utils/` with 100% coverage
- ✅ Logger functional
- ✅ All tests passing

---

### Phase 2: Entities & Domain Models (Week 2) 🤖

**Goal**: Core game entities with full type safety

#### Tasks:

**P2T1: Base Entity Classes** (4h)
- Abstract `Entity` class
- `Identifiable` mixin
- UUID generation
- Clone/serialize methods

**P2T2: Character Entity** (6h)
- Base `Character` class
- Stats (STR, DEX, CON, INT, WIS, CHA)
- Vitals (HP, Mana, Moves)
- Position tracking
- Affect system

**P2T3: Player Entity** (4h)
- Extends `Character`
- Player-specific fields (email, preferences)
- Permission levels
- Session tracking

**P2T4: NPC Entity** (3h)
- Extends `Character`
- AI behavior hooks
- Spawn configuration
- Patrol routes

**P2T5: Item Entity** (5h)
- Base `Item` class
- Item types (weapon, armor, consumable, etc.)
- Equipment slots
- Durability system
- Weight/value

**P2T6: Room Entity** (4h)
- `Room` class
- Exits (with doors, locks, keys)
- Sector types
- Room flags
- Contents (items, characters)

**P2T7: Zone Entity** (3h)
- `Zone` class
- Zone metadata
- Reset configuration
- Level ranges

**P2T8: Affect System** (4h)
- `Affect` class
- Stat modifiers
- Duration tracking
- Stackable effects

**Deliverables**:
- ✅ Complete `src/entities/`
- ✅ All entities with factories
- ✅ Unit tests for each entity
- ✅ Documentation

---

### Phase 3: Data Layer (Week 3) 🤖

**Goal**: Load/save game data in modern formats

#### Tasks:

**P3T1: YAML Parser** (3h)
- Zone YAML parser
- Schema validation with Zod
- Error handling
- Type inference

**P3T2: World Loader** (6h)
- Load zones from YAML
- Create rooms from zone data
- Build exit connections
- Validate references

**P3T3: NPC Loader** (4h)
- Parse NPC definitions
- Create NPC templates
- Link to zones/rooms
- Spawn configuration

**P3T4: Item Loader** (4h)
- Parse item definitions
- Create item templates
- Equipment validation
- Stats validation

**P3T5: Player Loader** (5h)
- Load players from JSON
- Schema validation
- Password hashing (bcrypt)
- Session restoration

**P3T6: Player Saver** (4h)
- Save player state to JSON
- Atomic writes
- Backup on save
- Auto-save scheduling

**P3T7: Index Manager** (3h)
- Vnum to Entity mapping
- ID generation
- Fast lookups
- Reference validation

**P3T8: Migration Tool** (4h)
- Convert legacy data to YAML/JSON
- Data validation
- Rollback support
- Progress reporting

**Deliverables**:
- ✅ Complete `src/data/`
- ✅ All loaders functional
- ✅ Test world loads successfully
- ✅ Migration tool for legacy data

---

### Phase 4: Network Layer (Week 4) 🤖

**Goal**: Handle player connections

#### Tasks:

**P4T1: Abstract Connection** (3h)
- Base `Connection` interface
- Input/output buffering
- State management
- Heartbeat

**P4T2: Telnet Server** (6h)
- TCP server with Bun
- Telnet protocol (IAC)
- NAWS, TTYPE negotiation
- Input echo handling

**P4T3: ANSI Color System** (3h)
- Color code parsing (@r, @g, etc.)
- ANSI escape sequences
- Color preferences
- Strip colors for non-ANSI clients

**P4T4: WebSocket Server** (4h)
- WebSocket server with Bun
- JSON message format
- Authentication
- Reconnection logic

**P4T5: Session Manager** (4h)
- Session creation
- Session storage
- Timeout handling
- Multi-session prevention

**P4T6: Login Sequence** (5h)
- Name entry
- Password verification
- Character creation
- MOTD display

**P4T7: Connection Security** (3h)
- Rate limiting
- Ban system
- Max connections per IP
- Flood protection

**Deliverables**:
- ✅ Complete `src/network/`
- ✅ Telnet client can connect
- ✅ WebSocket client can connect
- ✅ Login sequence works
- ✅ Colors functional

---

### Phase 5: Game Loop & Events (Week 5) 🤖

**Goal**: Core game loop and event system

#### Tasks:

**P5T1: Game Loop Core** (5h)
- Main loop with setInterval
- Pulse system (combat, mobile, zone)
- Tick counter
- Performance monitoring

**P5T2: Event System** (4h)
- Event emitter
- Priority queue
- Event scheduling
- Event cancellation

**P5T3: Combat Pulse** (3h)
- 2-second combat rounds
- Combat state updates
- Damage application
- Death handling

**P5T4: Mobile Pulse** (4h)
- NPC AI updates
- Wandering
- Aggressive behavior
- Pathing

**P5T5: Zone Reset System** (4h)
- Zone age tracking
- Reset conditions
- Respawn NPCs/items
- Clean corpses

**P5T6: Point Regeneration** (3h)
- HP regeneration
- Mana regeneration
- Move regeneration
- Affected by position

**P5T7: Auto-Save** (2h)
- Periodic player saves
- Crash recovery
- Graceful shutdown
- Save on disconnect

**P5T8: Time & Weather** (3h)
- In-game time progression
- Weather system
- Day/night cycle
- Seasonal effects

**Deliverables**:
- ✅ Complete `src/core/game-loop.ts`
- ✅ Event system operational
- ✅ All pulses working
- ✅ Performance: <50ms per tick

---

### Phase 6: Command System (Week 6-7) 🤖

**Goal**: Full command parsing and execution

#### Tasks:

**P6T1: Command Parser** (6h)
- Parse player input
- Split command and arguments
- Levenshtein distance matching
- Alias support

**P6T2: Command Registry** (4h)
- Command registration
- Permission checking
- Position requirements
- Command metadata

**P6T3: Command Decorator** (3h)
- `@Command()` decorator
- Auto-registration
- Metadata reflection
- Help text generation

**P6T4: Movement Commands** (4h)
- north, south, east, west, up, down
- northwest, northeast, southwest, southeast
- Door handling (open, close, lock, unlock)
- Movement validation

**P6T5: Information Commands** (6h)
- look (room, object, character)
- inventory
- equipment
- score
- who
- time
- weather

**P6T6: Item Commands** (6h)
- get (from room, from container)
- drop
- put (into container)
- give
- wear
- remove
- wield
- hold

**P6T7: Communication Commands** (5h)
- say
- tell
- reply
- shout
- gossip
- emote
- Custom channels

**P6T8: Combat Commands** (4h)
- kill
- flee
- consider
- Skills (bash, kick, etc.)

**P6T9: Magic Commands** (4h)
- cast
- practice
- Spell targeting

**P6T10: Social Commands** (3h)
- smile, wave, nod, etc.
- Targeted socials
- Dynamic social loading

**P6T11: Admin Commands** (6h)
- goto
- teleport
- stat (room, player, npc, item)
- set
- load (mob, object)
- purge
- shutdown
- reload

**Deliverables**:
- ✅ Complete `src/commands/`
- ✅ 50+ commands functional
- ✅ Help system
- ✅ Fuzzy matching

---

### Phase 7: Combat System (Week 8) 🤖

**Goal**: Full combat mechanics

#### Tasks:

**P7T1: Combat Manager** (6h)
- Combat state tracking
- Combatant pairing
- Turn order
- Combat cleanup

**P7T2: Hit Calculation** (4h)
- To-hit formula
- AC calculations
- Critical hits
- Fumbles

**P7T3: Damage Calculator** (5h)
- Base damage
- Weapon damage
- Strength bonus
- Damage types (slash, pierce, bludgeon)
- Resistance/vulnerability

**P7T4: Combat Round** (4h)
- Attack resolution
- Multiple attacks
- Defensive actions
- Combat messages

**P7T5: Death & Corpses** (4h)
- Death sequence
- Corpse creation
- Loot distribution
- Experience loss

**P7T6: Flee System** (3h)
- Flee chance calculation
- Random direction
- Can't flee conditions
- Pursuit

**P7T7: Combat Skills** (5h)
- Bash
- Kick
- Rescue
- Disarm
- Skill checks

**Deliverables**:
- ✅ Complete `src/systems/combat/`
- ✅ Combat fully functional
- ✅ All skills working
- ✅ Death handling

---

### Phase 8: Character Systems (Week 9) 🤖

**Goal**: Character progression and management

#### Tasks:

**P8T1: Experience System** (4h)
- XP calculation
- Level progression
- XP sharing (groups)
- Level caps

**P8T2: Leveling System** (5h)
- Level up mechanics
- Stat increases
- HP/Mana/Move gains
- Skill/spell gains

**P8T3: Class System** (6h)
- Class definitions (YAML)
- Class abilities
- Class restrictions
- Multi-classing (optional)

**P8T4: Race System** (4h)
- Race definitions (YAML)
- Racial bonuses
- Race restrictions
- Starting equipment

**P8T5: Skill System** (5h)
- Skill checks (d20-style)
- Skill improvement
- Skill caps by class/level
- Practice mechanics

**P8T6: Equipment System** (5h)
- Wear locations
- Equipment restrictions
- Stat bonuses from gear
- Equipment sets

**P8T7: Inventory System** (4h)
- Container logic
- Weight limits
- Item stacking
- Sorting/organizing

**Deliverables**:
- ✅ Complete `src/systems/`
- ✅ Character progression
- ✅ Classes and races
- ✅ Skills functional

---

### Phase 9: Magic System (Week 10) 🤖

**Goal**: Spell casting and effects

#### Tasks:

**P9T1: Spell System Core** (5h)
- Spell definitions (YAML)
- Mana costs
- Cast times
- Spell levels

**P9T2: Spell Targeting** (4h)
- Self-targeting
- Single target
- Area of effect
- Room-wide

**P9T3: Spell Effects** (8h)
- Damage spells (fireball, etc.)
- Healing spells
- Buff spells (strength, haste)
- Debuff spells (slow, weakness)
- Utility spells (light, teleport)

**P9T4: Spell Memorization** (3h)
- Memorized spell slots
- Spell preparation
- Spell forgetting
- Rest to regain

**P9T5: Saving Throws** (3h)
- Save calculations
- Resist chance
- Partial effects
- Immunity

**P9T6: Mana System** (2h)
- Mana pool
- Mana regeneration
- Mana potions
- Out of mana penalties

**Deliverables**:
- ✅ Complete `src/systems/magic/`
- ✅ 20+ spells implemented
- ✅ Spell effects functional
- ✅ Mana system working

---

### Phase 10: World Systems (Week 11) 🤖

**Goal**: World management and NPC AI

#### Tasks:

**P10T1: World Manager** (4h)
- World state management
- Room tracking
- Entity tracking
- World events

**P10T2: Zone Manager** (4h)
- Zone loading/unloading
- Zone reset logic
- Zone instance (optional)

**P10T3: Spawn Manager** (5h)
- NPC spawning
- Item spawning
- Spawn limits
- Respawn timers

**P10T4: NPC AI Core** (6h)
- Behavior tree system
- State machine
- Perception (see players)
- Memory (remember attackers)

**P10T5: Wander Behavior** (3h)
- Random movement
- Stay in zone
- Path constraints
- Return home

**P10T6: Aggressive Behavior** (4h)
- Attack on sight
- Level-based aggro
- Aggro range
- Call for help

**P10T7: Quest Giver NPC** (4h)
- Dialogue system
- Quest assignment
- Quest completion
- Rewards

**P10T8: Merchant NPC** (5h)
- Shop inventory
- Buy/sell
- Haggling
- Restocking

**Deliverables**:
- ✅ Complete `src/world/` and `src/ai/`
- ✅ NPCs behave intelligently
- ✅ Spawning works
- ✅ Merchants functional

---

### Phase 11: Advanced Features (Week 12) 🤖

**Goal**: Polish and enhancements

#### Tasks:

**P11T1: Group System** (5h)
- Group formation
- Group commands
- XP sharing
- Group combat

**P11T2: Quest System** (6h)
- Quest definitions (YAML)
- Quest tracking
- Quest objectives
- Quest rewards

**P11T3: Help System** (4h)
- Help files (Markdown)
- Help search
- Context-sensitive help
- Command help

**P11T4: Admin Panel Prep** (4h)
- REST API endpoints
- Authentication (JWT)
- CORS configuration
- WebSocket for real-time

**P11T5: Metrics & Monitoring** (4h)
- Performance metrics
- Player statistics
- System health
- Error tracking

**P11T6: Rate Limiting** (3h)
- Command rate limiting
- Connection rate limiting
- Spam prevention

**P11T7: Mailbox System** (4h)
- Send mail
- Read mail
- Delete mail
- Mail notifications

**Deliverables**:
- ✅ Groups functional
- ✅ Quests working
- ✅ Help system complete
- ✅ Admin API ready

---

### Phase 12: Testing & QA (Week 13) 🤖

**Goal**: Comprehensive testing and bug fixes

#### Tasks:

**P12T1: Unit Test Coverage** (10h)
- 80%+ code coverage
- All utilities tested
- All entities tested
- All systems tested

**P12T2: Integration Tests** (8h)
- Combat scenarios
- Command execution
- World interaction
- Data persistence

**P12T3: E2E Tests** (8h)
- Full player journey
- Character creation to level 10
- Quest completion
- Group activities

**P12T4: Load Testing** (6h)
- 100+ concurrent connections
- Stress test combat
- Memory leak detection
- Performance profiling

**P12T5: Bug Fixes** (8h)
- Fix failing tests
- Fix reported bugs
- Edge case handling
- Error message improvements

**Deliverables**:
- ✅ 80%+ test coverage
- ✅ All tests passing
- ✅ Performance meets targets
- ✅ No critical bugs

---

### Phase 13: Documentation & Deployment (Week 14) 🤖

**Goal**: Production-ready release

#### Tasks:

**P13T1: API Documentation** (6h)
- TypeDoc generation
- API reference
- Code examples
- Architecture docs

**P13T2: User Documentation** (6h)
- Player manual
- Command reference
- Getting started guide
- FAQ

**P13T3: Admin Documentation** (4h)
- Installation guide
- Configuration guide
- Backup procedures
- Troubleshooting

**P13T4: Deployment Scripts** (5h)
- Docker containerization
- Systemd service
- Nginx reverse proxy
- SSL setup

**P13T5: Performance Optimization** (6h)
- Profile hot paths
- Optimize database queries
- Cache frequently accessed data
- Reduce memory allocations

**P13T6: Security Audit** (4h)
- Input validation review
- SQL injection prevention (if DB)
- XSS prevention (web panel)
- Rate limiting verification

**P13T7: CI/CD Setup** (3h)
- GitHub Actions
- Automated testing
- Automated deployment
- Release process

**Deliverables**:
- ✅ Complete documentation
- ✅ Deployment ready
- ✅ CI/CD pipeline
- ✅ Production launch

---

## AI Agent Execution Strategy

### Multi-Agent Coordination

```typescript
// Agent orchestration
interface AgentPool {
  foundation: Agent[];      // 2 agents (Phase 1-2)
  dataLayer: Agent[];       // 2 agents (Phase 3)
  network: Agent[];         // 1 agent (Phase 4)
  gameLogic: Agent[];       // 3 agents (Phase 5-7)
  systems: Agent[];         // 2 agents (Phase 8-9)
  world: Agent[];           // 2 agents (Phase 10-11)
  qa: Agent[];              // 2 agents (Phase 12)
  docs: Agent[];            // 1 agent (Phase 13)
}
```

### Agent Workflow

```mermaid
graph TD
    A[Task Assignment] --> B[Prerequisites Check]
    B --> C[Code Generation]
    C --> D[Test Generation]
    D --> E[Run Tests]
    E --> F{Tests Pass?}
    F -->|No| G[Debug & Fix]
    G --> E
    F -->|Yes| H[Documentation]
    H --> I[Code Review]
    I --> J{Approved?}
    J -->|No| K[Revisions]
    K --> C
    J -->|Yes| L[Merge to Main]
    L --> M[Next Task]
```

### Quality Gates

Each task must pass:
1. ✅ **Type Check**: `bun run type-check`
2. ✅ **Lint**: `bun run lint`
3. ✅ **Tests**: `bun test` (100% for that task)
4. ✅ **Coverage**: Meet coverage threshold
5. ✅ **Build**: `bun build` succeeds
6. ✅ **Integration**: Works with existing code

---

## Performance Targets

### Response Time
- Command execution: <50ms
- Combat round: <100ms
- Room lookup: <1ms
- Player save: <200ms

### Throughput
- 300+ concurrent connections
- 1000+ commands/second
- 100+ combat rounds/second

### Resource Usage
- Memory: <2GB @ 100 players
- CPU: <50% single core @ 100 players
- Startup: <5 seconds

---

## Benefits vs. Original Plan

### Removed Complexity
| System | LOC Removed | Complexity |
|--------|-------------|------------|
| DG Scripts | ~15,000 | Very High |
| OLC Editors | ~12,000 | High |
| **Total** | **~27,000** | **34% less** |

### Added Benefits
- ✅ Modern data formats (YAML/JSON)
- ✅ Type-safe game logic
- ✅ No script compatibility concerns
- ✅ Easier debugging
- ✅ Better testability
- ✅ Potential web admin panel
- ✅ API for external tools

### Timeline Comparison
| Approach | Timeline | Complexity |
|----------|----------|------------|
| Original (with scripts/OLC) | 6-12 months | Very High |
| **Clean Slate** | **3-4 months** | **Medium** |

---

## Next Steps

### Option 1: Proof of Concept (Recommended)
**Duration**: 2 weeks
**Scope**: Phases 1-4

Test if approach works:
- Set up project
- Create core entities
- Load YAML world files
- Basic network connection

**Decision Point**: Continue or pivot?

### Option 2: Minimal Viable MUD
**Duration**: 6 weeks
**Scope**: Phases 1-6

Playable MUD with:
- Login
- Movement
- Combat
- Basic commands

**Decision Point**: Validate with users

### Option 3: Full Production
**Duration**: 14 weeks
**Scope**: All phases

Complete, production-ready MUD engine

---

## Repository Structure

```
# Main repository
mud-engine/
  - Core TypeScript MUD engine
  - Tests
  - Documentation

# Content repository (separate)
mud-content/
  - YAML world files
  - Player data
  - Configuration
  - Custom scripts (TypeScript plugins)

# Admin panel (optional, separate)
mud-admin/
  - React admin panel
  - Real-time monitoring
  - Content editor
```

---

## Conclusion

This clean slate approach:

✅ **Removes 34% of complexity** (no scripts/OLC)
✅ **Reduces timeline by 50%** (3-4 months vs 6-12)
✅ **Enables AI agents** (clear, testable tasks)
✅ **Modern architecture** (TypeScript, YAML, WebSocket)
✅ **Better maintainability** (type safety, tests)
✅ **Extensible** (plugin system for custom logic)

The project is **AI-agent friendly** with:
- Clear task definitions
- Test-driven development
- Automated validation
- Incremental progress

**Recommendation**: Start with **2-week POC** (Phases 1-4) to validate approach, then commit to full migration.

---

**Ready to begin?** 🚀
