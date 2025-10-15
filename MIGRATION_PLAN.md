# tbaMUD to Bun + TypeScript Migration Plan

## Executive Summary

This document outlines a comprehensive plan to migrate tbaMUD from C99 to TypeScript using the Bun runtime. The project consists of **~79,000 lines of C code** across **89 source files** and **46 header files**, representing a mature MUD server with decades of legacy code.

**Estimated Effort**: 6-12 months for a complete migration with testing
**Risk Level**: High - Complex networking, scripting engine, real-time game systems
**Recommendation**: Phased approach with parallel systems during transition

---

## Project Scope Analysis

### Current Codebase Statistics
- **Language**: C99
- **Lines of Code**: ~79,000 LOC
- **Source Files**: 89 .c files, 46 .h files
- **Build System**: CMake
- **Dependencies**: POSIX sockets, crypt(), standard C libraries
- **External Systems**: ASCII player files, world data files, DG Scripts

### Core Systems to Migrate

1. **Network Layer** (~3,000 LOC)
   - Raw socket handling (comm.c)
   - Telnet protocol negotiation
   - MXP, MCCP, ANSI color protocols
   - Descriptor management
   - Input/output buffering

2. **Game Loop** (~1,500 LOC)
   - Pulse-based timing system
   - Event queue processing
   - Command dispatch
   - Periodic updates (violence, mobile, zone)

3. **Database System** (~8,000 LOC)
   - World data loading (rooms, mobs, objects, zones)
   - Player file management (ASCII format)
   - Index management (vnum ↔ rnum conversion)
   - Save/load operations
   - Dynamic content generation

4. **Character System** (~6,000 LOC)
   - Player character management
   - NPC/mobile management
   - Attributes, skills, abilities
   - Inventory and equipment
   - Position and movement

5. **Object System** (~4,000 LOC)
   - Object prototypes
   - Object instances
   - Container system
   - Equipment slots
   - Object affects

6. **Combat System** (~3,000 LOC)
   - Combat rounds
   - Damage calculation
   - Hit/miss/dodge mechanics
   - Special attacks
   - Death handling

7. **DG Scripts Engine** (~15,000 LOC) ⚠️ **MOST COMPLEX**
   - Trigger system (MOB, OBJ, WLD)
   - Script parser and executor
   - Variable system (local/global context)
   - Script commands (~100+ commands)
   - Wait states and event handling

8. **OLC System** (~12,000 LOC)
   - 11 online editors (room, mob, object, zone, trigger, etc.)
   - Menu-driven interfaces
   - Validation and autosave
   - Copy/delete operations

9. **Command System** (~10,000 LOC)
   - ~200+ player commands
   - ~100+ immortal commands
   - Argument parsing
   - Permission checking
   - Social system

10. **Supporting Systems** (~16,500 LOC)
    - Magic/spell system
    - Quest system
    - Shop system
    - House system
    - Mail system
    - Board system
    - Weather system
    - Fight messages
    - Help system
    - Ban system

---

## Migration Strategy

### Approach: Phased Parallel Migration

We'll use a **side-by-side migration** approach where the new TypeScript system is built incrementally and can run in parallel with the C version during development.

### Core Principles

1. **Maintain Data Compatibility**: Keep using existing world files and player files
2. **Preserve Game Logic**: Port algorithms as-is, optimize later
3. **Test Continuously**: Each phase must be fully tested before moving on
4. **Document Everything**: TypeScript types serve as living documentation
5. **Modern Architecture**: Leverage TypeScript features while preserving game mechanics

---

## Technology Stack

### Runtime & Language
- **Bun**: v1.x (fast startup, native TypeScript, built-in WebSocket)
- **TypeScript**: v5.x (strict mode enabled)
- **Target**: ESNext modules

### Key Libraries

```json
{
  "dependencies": {
    "zod": "^3.x",           // Runtime validation for world files
    "chalk": "^5.x",          // Terminal colors for logging
    "commander": "^11.x",     // CLI argument parsing
    "winston": "^3.x"         // Structured logging
  },
  "devDependencies": {
    "@types/bun": "latest",
    "vitest": "^1.x",         // Testing
    "prettier": "^3.x",
    "eslint": "^8.x",
    "typescript": "^5.x"
  }
}
```

### Why Bun?
- Native TypeScript execution (no compilation step needed)
- Fast startup time (critical for MUD server)
- Built-in WebSocket support (upgrade from raw Telnet)
- Native test runner
- High-performance file I/O
- Compatible with Node.js ecosystem

---

## Project Structure

```
tbamud-ts/
├── src/
│   ├── core/
│   │   ├── game-loop.ts          // Main game loop
│   │   ├── config.ts              // Configuration management
│   │   └── constants.ts           // Game constants
│   ├── network/
│   │   ├── server.ts              // Network server
│   │   ├── connection.ts          // Connection handling
│   │   ├── protocol/
│   │   │   ├── telnet.ts          // Telnet protocol
│   │   │   ├── ansi.ts            // ANSI color codes
│   │   │   └── mxp.ts             // MXP protocol
│   │   └── buffer.ts              // Input/output buffering
│   ├── database/
│   │   ├── index.ts               // Main DB interface
│   │   ├── loaders/
│   │   │   ├── world-loader.ts    // World file parsing
│   │   │   ├── mob-loader.ts
│   │   │   ├── object-loader.ts
│   │   │   ├── zone-loader.ts
│   │   │   └── trigger-loader.ts
│   │   ├── player/
│   │   │   ├── player-loader.ts   // ASCII player files
│   │   │   ├── player-saver.ts
│   │   │   └── player-index.ts
│   │   └── index-manager.ts       // Vnum/rnum conversion
│   ├── entities/
│   │   ├── character.ts           // Base character class
│   │   ├── player.ts              // Player character
│   │   ├── mobile.ts              // NPC/mobile
│   │   ├── object.ts              // Game object
│   │   ├── room.ts                // Room/world location
│   │   ├── zone.ts                // Zone data
│   │   └── descriptor.ts          // Player connection
│   ├── combat/
│   │   ├── combat-engine.ts       // Combat system
│   │   ├── damage.ts              // Damage calculation
│   │   └── fight-messages.ts      // Combat messages
│   ├── scripting/
│   │   ├── dg-engine.ts           // DG Scripts engine
│   │   ├── trigger.ts             // Trigger system
│   │   ├── script-parser.ts       // Script parser
│   │   ├── script-executor.ts     // Script execution
│   │   ├── variables.ts           // Variable system
│   │   ├── commands/
│   │   │   ├── mob-commands.ts    // Mob script commands
│   │   │   ├── obj-commands.ts    // Object script commands
│   │   │   └── wld-commands.ts    // World script commands
│   │   └── context.ts             // Script context
│   ├── commands/
│   │   ├── command-parser.ts      // Command parsing
│   │   ├── command-registry.ts    // Command registration
│   │   ├── player/
│   │   │   ├── movement.ts        // Movement commands
│   │   │   ├── communication.ts   // Say, tell, etc.
│   │   │   ├── information.ts     // Look, who, etc.
│   │   │   ├── items.ts           // Get, drop, wear, etc.
│   │   │   └── combat.ts          // Kill, flee, etc.
│   │   ├── immortal/
│   │   │   ├── admin.ts           // Shutdown, wizhelp
│   │   │   ├── building.ts        // Dig, redit, etc.
│   │   │   └── testing.ts         // Stat, goto, etc.
│   │   └── social.ts              // Social commands
│   ├── olc/
│   │   ├── editor-base.ts         // Base editor class
│   │   ├── room-editor.ts         // Room OLC
│   │   ├── mobile-editor.ts       // Mobile OLC
│   │   ├── object-editor.ts       // Object OLC
│   │   ├── zone-editor.ts         // Zone OLC
│   │   ├── shop-editor.ts         // Shop OLC
│   │   ├── trigger-editor.ts      // Trigger OLC
│   │   ├── quest-editor.ts        // Quest OLC
│   │   ├── help-editor.ts         // Help OLC
│   │   └── menus.ts               // OLC menu system
│   ├── systems/
│   │   ├── magic/
│   │   │   ├── spell-system.ts    // Spell casting
│   │   │   ├── spell-parser.ts    // Spell commands
│   │   │   └── spells.ts          // Individual spells
│   │   ├── quest/
│   │   │   ├── quest-engine.ts    // Quest system
│   │   │   └── autoquest.ts       // Auto-quest
│   │   ├── shop/
│   │   │   └── shop-system.ts     // Shop mechanics
│   │   ├── house/
│   │   │   └── house-system.ts    // Player housing
│   │   ├── mail/
│   │   │   └── mail-system.ts     // Mudmail
│   │   └── board/
│   │       └── board-system.ts    // Bulletin boards
│   ├── events/
│   │   ├── event-queue.ts         // Event management
│   │   ├── mud-event.ts           // MUD events
│   │   └── wait-event.ts          // Script wait events
│   ├── utils/
│   │   ├── logger.ts              // Logging utilities
│   │   ├── string-utils.ts        // String manipulation
│   │   ├── number-utils.ts        // Dice rolls, etc.
│   │   ├── bit-utils.ts           // Bitvector operations
│   │   ├── color.ts               // Color code processing
│   │   └── validators.ts          // Input validation
│   ├── types/
│   │   ├── index.ts               // Type exports
│   │   ├── enums.ts               // Game enumerations
│   │   ├── interfaces.ts          // Core interfaces
│   │   ├── bitflags.ts            // Flag type definitions
│   │   └── schemas.ts             // Zod schemas
│   └── main.ts                    // Entry point
├── lib/                           // Keep existing game data
│   ├── world/                     // (unchanged)
│   ├── text/                      // (unchanged)
│   ├── etc/                       // (unchanged)
│   └── ...
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── scripts/
│   ├── migrate-data.ts            // Data migration scripts
│   └── validate-world.ts          // World file validation
├── docs/
│   ├── API.md
│   ├── ARCHITECTURE.md
│   └── MIGRATION.md
├── package.json
├── tsconfig.json
├── bunfig.toml                    // Bun configuration
└── README.md
```

---

## Migration Phases

### Phase 1: Foundation & Infrastructure (Weeks 1-3)

**Goal**: Establish project structure, core types, and basic utilities

#### Tasks:
1. Initialize Bun project with TypeScript
2. Set up linting, formatting, testing infrastructure
3. Define core type system:
   - Index types (vnum, rnum)
   - Bitvector types (128-bit flags as arrays or BigInt)
   - Core enums (directions, positions, sectors, etc.)
4. Implement utility functions:
   - String manipulation (str_dup equivalent)
   - Number utilities (dice rolls, ranges)
   - Bit flag operations
   - Color code system
5. Create logging system (replace log(), mudlog())
6. Port constants from constants.c

#### Deliverables:
- `src/types/` fully defined
- `src/utils/` with 100% test coverage
- `src/core/constants.ts`
- Working logger with multiple levels

#### C Files to Port:
- `utils.h` → `src/utils/`
- `constants.c/.h` → `src/core/constants.ts`
- `structs.h` → `src/types/`
- `screen.h` → `src/utils/color.ts`

---

### Phase 2: Data Structures & Entities (Weeks 4-6)

**Goal**: Create TypeScript classes/interfaces for all game entities

#### Tasks:
1. Define entity interfaces:
   - `Character` (base class)
   - `Player` (extends Character)
   - `Mobile` (extends Character)
   - `GameObject`
   - `Room`
   - `Zone`
   - `Descriptor`
2. Implement entity factories
3. Create memory management patterns (replace CREATE/free macros)
4. Port index management system (vnum ↔ rnum)
5. Implement affect system
6. Create equipment/inventory system

#### Deliverables:
- `src/entities/` complete with all entity classes
- Entity factories with validation
- Unit tests for all entities

#### C Files to Port:
- `structs.h` (char_data, obj_data, room_data) → `src/entities/`
- `handler.c` → `src/entities/` (helper methods)
- `db.h` (index management) → `src/database/index-manager.ts`

---

### Phase 3: Database Layer (Weeks 7-10)

**Goal**: Read and parse all world data files and player files

#### Tasks:
1. Implement world file parsers:
   - Room files (.wld)
   - Mobile files (.mob)
   - Object files (.obj)
   - Zone files (.zon)
   - Shop files (.shp)
   - Trigger files (.trg)
   - Quest files (.qst)
2. Implement player file loader (ASCII format)
3. Create index files parser
4. Build caching system
5. Implement save functionality
6. Add data validation with Zod schemas
7. Create migration tools for data format updates

#### Deliverables:
- `src/database/loaders/` complete
- All world files successfully loaded
- Player files readable/writable
- Validation schemas for all file formats

#### C Files to Port:
- `db.c` (~4,000 LOC) → `src/database/loaders/`
- `players.c` → `src/database/player/`
- `objsave.c` → `src/database/player/player-saver.ts`
- `genolc.c` (save functions) → `src/database/` (save operations)

---

### Phase 4: Network Layer (Weeks 11-13)

**Goal**: Handle player connections and implement protocol support

#### Tasks:
1. Create TCP server using Bun
2. Implement Telnet protocol:
   - Telnet negotiation (IAC commands)
   - NAWS (window size)
   - TTYPE (terminal type)
3. Add protocol extensions:
   - ANSI color codes
   - MXP (MUD eXtension Protocol)
   - Optional: MCCP compression
4. Implement descriptor management:
   - Connection states
   - Input buffering
   - Output buffering
   - Command queue
5. Create login sequence
6. Add connection security (max connections, ban system)

#### Deliverables:
- Working network server
- Telnet client can connect
- Color codes functional
- Login sequence operational

#### C Files to Port:
- `comm.c` (~3,000 LOC) → `src/network/`
- `protocol.c/.h` → `src/network/protocol/`
- `telnet.h` → `src/network/protocol/telnet.ts`
- `ban.c/.h` → `src/network/ban.ts`

---

### Phase 5: Game Loop & Core Systems (Weeks 14-16)

**Goal**: Implement the central game loop and event system

#### Tasks:
1. Create game loop:
   - Pulse-based timing (setInterval or custom)
   - Violence pulse (2 seconds)
   - Mobile pulse (10 seconds)
   - Zone pulse (10 seconds)
2. Implement event queue:
   - Priority queue for events
   - Event scheduling
   - Event cancellation
3. Add periodic update systems:
   - Point regeneration
   - Affect updates
   - Weather updates
   - Auto-save
4. Create shutdown/reboot handling
5. Implement core game state management

#### Deliverables:
- `src/core/game-loop.ts` operational
- Event system functional
- All periodic updates working
- Graceful shutdown

#### C Files to Port:
- `comm.c` (game loop section) → `src/core/game-loop.ts`
- `limits.c` → `src/core/limits.ts`
- `weather.c` → `src/systems/weather.ts`
- `mud_event.c/.h` → `src/events/`
- `lists.c/.h` → `src/events/event-queue.ts`

---

### Phase 6: Command System (Weeks 17-20)

**Goal**: Port all player and immortal commands

#### Tasks:
1. Create command parser:
   - Levenshtein distance matching ("Did you mean?")
   - Argument parsing
   - Permission checking
2. Implement command registry
3. Port movement commands (north, south, etc.)
4. Port communication commands (say, tell, shout, etc.)
5. Port information commands (look, who, score, etc.)
6. Port item commands (get, drop, wear, remove, etc.)
7. Port combat commands (kill, flee, etc.)
8. Port immortal commands (goto, stat, switch, etc.)
9. Port social commands
10. Create command decorators for:
    - Position requirements
    - Level requirements
    - Subcmd handling

#### Deliverables:
- `src/commands/` complete with all commands
- Command parser with fuzzy matching
- All ~200+ commands functional

#### C Files to Port:
- `interpreter.c/.h` (~2,500 LOC) → `src/commands/command-parser.ts`
- `act.comm.c` → `src/commands/player/communication.ts`
- `act.informative.c` → `src/commands/player/information.ts`
- `act.item.c` → `src/commands/player/items.ts`
- `act.movement.c` → `src/commands/player/movement.ts`
- `act.offensive.c` → `src/commands/player/combat.ts`
- `act.other.c` → `src/commands/player/other.ts`
- `act.social.c` → `src/commands/social.ts`
- `act.wizard.c` (~5,000 LOC) → `src/commands/immortal/`

---

### Phase 7: Combat System (Weeks 21-23)

**Goal**: Full combat mechanics

#### Tasks:
1. Port combat engine:
   - Combat rounds
   - Initiative/turn order
   - Hit calculation
   - Damage calculation
   - Damage types
2. Implement combat actions:
   - Basic attack
   - Skills (bash, kick, etc.)
   - Spells in combat
3. Port fight messages
4. Add death handling:
   - Death sequence
   - Corpse creation
   - Experience loss
5. Implement aggro/memory system

#### Deliverables:
- `src/combat/` fully functional
- All combat tested
- Fight messages working

#### C Files to Port:
- `fight.c/.h` (~3,000 LOC) → `src/combat/`
- `db.c` (fight messages) → `src/combat/fight-messages.ts`

---

### Phase 8: Magic & Spell System (Weeks 24-25)

**Goal**: Implement magic system

#### Tasks:
1. Port spell system:
   - Spell parser
   - Mana costs
   - Casting time
   - Target selection
2. Implement individual spells
3. Add spell affects
4. Create spell saving throws
5. Implement spell levels/circles

#### Deliverables:
- `src/systems/magic/` complete
- All spells functional

#### C Files to Port:
- `spell_parser.c` → `src/systems/magic/spell-parser.ts`
- `spells.c/.h` → `src/systems/magic/spells.ts`
- `magic.c` → `src/systems/magic/spell-system.ts`
- `class.c` (spell tables) → `src/systems/magic/`

---

### Phase 9: DG Scripts Engine (Weeks 26-32) ⚠️ **MOST COMPLEX**

**Goal**: Full scripting engine with all trigger types

#### Tasks:
1. **Trigger System** (Week 26):
   - Trigger data structures
   - Trigger attachment to mobs/objs/rooms
   - Trigger activation conditions
   - Trigger types (RANDOM, COMMAND, SPEECH, etc.)

2. **Script Parser** (Weeks 27-28):
   - Parse .trg files
   - Command parsing
   - Variable substitution (`%actor%`, `%self%`, etc.)
   - Context resolution

3. **Script Executor** (Weeks 29-30):
   - Command execution
   - Control flow (if/else/while)
   - Script depth limiting
   - Error handling
   - Debugging support

4. **Variable System** (Week 31):
   - Local variables (context > 0)
   - Global variables (context 0)
   - Variable persistence
   - Type coercion

5. **Script Commands** (Week 32):
   - Port ~100+ script commands:
     - Mob commands (mteleport, mforce, mecho, etc.)
     - Object commands (oteleport, oforce, oecho, etc.)
     - World commands (wteleport, wforce, wecho, etc.)

6. **Wait Events**:
   - Script wait states
   - Event continuation
   - Wait queue management

#### Deliverables:
- `src/scripting/` fully operational
- All trigger types working
- All script commands implemented
- Scripts from original MUD run correctly

#### C Files to Port:
- `dg_scripts.c/.h` (~3,000 LOC) → `src/scripting/dg-engine.ts`
- `dg_triggers.c` (~1,500 LOC) → `src/scripting/trigger.ts`
- `dg_variables.c` (~2,000 LOC) → `src/scripting/variables.ts`
- `dg_db_scripts.c` → `src/scripting/script-parser.ts`
- `dg_mobcmd.c` (~1,200 LOC) → `src/scripting/commands/mob-commands.ts`
- `dg_objcmd.c` (~900 LOC) → `src/scripting/commands/obj-commands.ts`
- `dg_wldcmd.c` (~700 LOC) → `src/scripting/commands/wld-commands.ts`
- `dg_event.c/.h` → `src/scripting/wait-events.ts`
- `dg_handler.c` → `src/scripting/` (helper functions)
- `dg_comm.c` → `src/scripting/` (communication)
- `dg_misc.c` → `src/scripting/` (utilities)
- `dg_olc.c` → `src/olc/trigger-editor.ts`

---

### Phase 10: OLC System (Weeks 33-38)

**Goal**: Online creation editors

#### Tasks:
1. Create base editor framework:
   - Menu system
   - State management
   - Input parsing
   - Validation
   - Save/cancel

2. Port individual editors:
   - **Week 33**: Room editor (redit)
   - **Week 34**: Mobile editor (medit)
   - **Week 35**: Object editor (oedit)
   - **Week 36**: Zone editor (zedit)
   - **Week 37**: Trigger editor (trigedit), Shop editor (sedit)
   - **Week 38**: Quest editor (qedit), Help editor (hedit), Config editor (cedit)

3. Implement OLC commands:
   - List (olist, rlist, mlist, etc.)
   - Copy (ocopy, rcopy, etc.)
   - Delete (odelete, rdelete, etc.)

4. Add autosave functionality

#### Deliverables:
- `src/olc/` complete with all 11 editors
- All editors functional
- OLC changes persist correctly

#### C Files to Port:
- `oasis.c/.h` → `src/olc/editor-base.ts`
- `redit.c` → `src/olc/room-editor.ts`
- `medit.c` → `src/olc/mobile-editor.ts`
- `oedit.c` → `src/olc/object-editor.ts`
- `zedit.c` → `src/olc/zone-editor.ts`
- `sedit.c` → `src/olc/shop-editor.ts`
- `trigedit.c` → `src/olc/trigger-editor.ts`
- `qedit.c` → `src/olc/quest-editor.ts`
- `hedit.c` → `src/olc/help-editor.ts`
- `cedit.c` → `src/olc/config-editor.ts`
- `aedit.c` → `src/olc/social-editor.ts`
- `prefedit.c` → `src/olc/preference-editor.ts`
- `msgedit.c` → `src/olc/message-editor.ts`
- `oasis_list.c` → `src/olc/list-commands.ts`
- `oasis_copy.c` → `src/olc/copy-commands.ts`
- `oasis_delete.c` → `src/olc/delete-commands.ts`
- `genolc.c` → `src/olc/` (shared utilities)
- `genwld.c/.h` → `src/olc/generators/`
- `genmob.c/.h` → `src/olc/generators/`
- `genobj.c/.h` → `src/olc/generators/`
- `genzon.c/.h` → `src/olc/generators/`
- `genshp.c/.h` → `src/olc/generators/`
- `genqst.c` → `src/olc/generators/`

---

### Phase 11: Supporting Systems (Weeks 39-42)

**Goal**: All remaining game systems

#### Tasks:
1. **Week 39**: Quest system, Shop system
2. **Week 40**: House system, Mail system
3. **Week 41**: Board system, Help system
4. **Week 42**: Special procedures, Spec assigns

#### Deliverables:
- `src/systems/` complete
- All auxiliary systems working

#### C Files to Port:
- `quest.c/.h` → `src/systems/quest/`
- `shop.c/.h` → `src/systems/shop/`
- `house.c/.h` → `src/systems/house/`
- `mail.c/.h` → `src/systems/mail/`
- `boards.c/.h` → `src/systems/board/`
- `spec_procs.c/.h` → `src/systems/specials/`
- `spec_assign.c` → `src/systems/specials/spec-assign.ts`
- `castle.c` → `src/systems/specials/castle.ts`
- `config.c/.h` → `src/core/config.ts`
- `graph.c/.h` → `src/utils/graph.ts`
- `ban.c/.h` → `src/network/ban.ts`
- `modify.c/.h` → `src/utils/text-editor.ts`
- `improved-edit.c/.h` → `src/utils/improved-text-editor.ts`
- `asciimap.c/.h` → `src/utils/ascii-map.ts`
- `ibt.c/.h` → `src/utils/ibt.ts`

---

### Phase 12: Utilities & Tools (Weeks 43-44)

**Goal**: Port utility programs

#### Tasks:
1. Port utilities to TypeScript:
   - autowiz → Bun script
   - plrtoascii → Bun script (may be obsolete)
   - rebuildAsciiIndex → Bun script
   - rebuildMailIndex → Bun script
   - wld2html → Bun script
   - sign → Bun script
   - split → Bun script
2. Create new utilities:
   - World file validator
   - Performance profiler
   - Database migration tool

#### Deliverables:
- `scripts/` with all utility scripts
- Updated documentation

#### C Files to Port:
- `src/util/autowiz.c` → `scripts/autowiz.ts`
- `src/util/plrtoascii.c` → `scripts/plrtoascii.ts`
- `src/util/rebuildAsciiIndex.c` → `scripts/rebuild-ascii-index.ts`
- `src/util/rebuildMailIndex.c` → `scripts/rebuild-mail-index.ts`
- `src/util/wld2html.c` → `scripts/wld2html.ts`
- `src/util/sign.c` → `scripts/sign.ts`
- `src/util/split.c` → `scripts/split.ts`

---

### Phase 13: Testing & Quality Assurance (Weeks 45-48)

**Goal**: Comprehensive testing and bug fixes

#### Tasks:
1. **Unit Tests**:
   - 80%+ code coverage
   - All utilities tested
   - All entities tested
   - Parser tests

2. **Integration Tests**:
   - Database loading
   - Command execution
   - Combat scenarios
   - Script execution
   - OLC operations

3. **End-to-End Tests**:
   - Full login sequence
   - Movement through world
   - Combat sessions
   - Quest completion
   - Building with OLC

4. **Load Testing**:
   - 100+ concurrent connections
   - Performance profiling
   - Memory leak detection

5. **Compatibility Testing**:
   - Original world files load correctly
   - Player files migrate properly
   - Scripts execute identically

#### Deliverables:
- Full test suite
- Test coverage report
- Performance benchmarks
- Bug tracker with issues resolved

---

### Phase 14: Documentation & Polish (Weeks 49-52)

**Goal**: Production-ready release

#### Tasks:
1. Write comprehensive documentation:
   - API documentation (TypeDoc)
   - Architecture guide
   - Developer guide
   - Migration guide
   - Admin manual

2. Performance optimization:
   - Profile hot paths
   - Optimize database queries
   - Reduce memory allocations
   - Cache frequently accessed data

3. Add monitoring:
   - Performance metrics
   - Error tracking
   - Health checks
   - Admin dashboard (optional)

4. Create deployment guides:
   - Docker containerization
   - Systemd service
   - Process manager (PM2/systemd)
   - Backup strategies

5. Final polish:
   - Code cleanup
   - Remove debug code
   - Standardize formatting
   - Final security audit

#### Deliverables:
- Complete documentation
- Deployment ready
- Performance optimized
- Production launch

---

## Key Technical Decisions

### 1. Bitvector Implementation

**Problem**: C uses 128-bit bitvector arrays (4 x 32-bit integers)

**Solutions**:
- **Option A**: `BigInt` (native 128-bit support)
- **Option B**: `Uint32Array` (matches C implementation)
- **Recommendation**: Use `BigInt` for simplicity, convert to/from `Uint32Array` for file I/O

```typescript
type BitFlags = bigint;

function hasFlag(flags: BitFlags, flag: bigint): boolean {
  return (flags & flag) !== 0n;
}

function setFlag(flags: BitFlags, flag: bigint): BitFlags {
  return flags | flag;
}

function removeFlag(flags: BitFlags, flag: bigint): BitFlags {
  return flags & ~flag;
}
```

### 2. Memory Management

**Problem**: C uses manual memory management with CREATE/free macros

**Solutions**:
- **Option A**: Let TypeScript GC handle everything
- **Option B**: Object pooling for frequently created objects
- **Recommendation**: Start with GC, add pooling only if performance issues arise

### 3. Index Management (vnum ↔ rnum)

**Problem**: C uses parallel arrays for vnum-to-rnum conversion

**Solutions**:
- **Option A**: `Map<vnum, rnum>` + separate arrays
- **Option B**: Single `Map<vnum, Entity>` with numeric keys
- **Recommendation**: Use `Map<number, Entity>` for simplicity

```typescript
class IndexManager<T> {
  private vnumToEntity = new Map<number, T>();
  private entities: T[] = [];

  getByVnum(vnum: number): T | undefined {
    return this.vnumToEntity.get(vnum);
  }

  getByRnum(rnum: number): T | undefined {
    return this.entities[rnum];
  }

  add(vnum: number, entity: T): void {
    this.vnumToEntity.set(vnum, entity);
    this.entities.push(entity);
  }
}
```

### 4. Event Loop Architecture

**Problem**: C uses pulse-based timing with blocking I/O

**Solutions**:
- **Option A**: Single `setInterval` per pulse type
- **Option B**: Single event loop with priority queue
- **Recommendation**: Use multiple `setInterval` for simplicity

```typescript
class GameLoop {
  start() {
    // Violence pulse: every 2 seconds
    setInterval(() => this.performViolence(), 2000);

    // Mobile pulse: every 10 seconds
    setInterval(() => this.performMobile(), 10000);

    // Zone pulse: every 10 seconds
    setInterval(() => this.performZone(), 10000);
  }
}
```

### 5. DG Scripts Implementation

**Problem**: C scripts are text-based with custom parser

**Solutions**:
- **Option A**: Keep text format, port parser 1:1
- **Option B**: Convert scripts to JavaScript/TypeScript at load time
- **Option C**: Hybrid: parse to AST, execute from AST
- **Recommendation**: Option C - parse to AST for better error handling and debugging

```typescript
interface ScriptAST {
  commands: ScriptCommand[];
}

interface ScriptCommand {
  type: 'if' | 'eval' | 'echo' | 'teleport' | ...;
  args: string[];
  children?: ScriptCommand[];
}

class ScriptExecutor {
  execute(script: ScriptAST, context: ScriptContext): void {
    for (const cmd of script.commands) {
      this.executeCommand(cmd, context);
    }
  }
}
```

### 6. Connection Protocol

**Problem**: C uses raw Telnet, should we modernize?

**Solutions**:
- **Option A**: Keep Telnet only (legacy compatibility)
- **Option B**: Add WebSocket support alongside Telnet
- **Option C**: Telnet + WebSocket + optional HTTP API
- **Recommendation**: Option B - Telnet for compatibility, WebSocket for modern clients

```typescript
class NetworkServer {
  startTelnetServer(port: number) {
    // Traditional Telnet on port 4000
    Bun.listen({
      port,
      socket: {
        open: (socket) => this.handleConnection(socket, 'telnet'),
        data: (socket, data) => this.handleData(socket, data),
        close: (socket) => this.handleDisconnect(socket),
      }
    });
  }

  startWebSocketServer(port: number) {
    // Modern WebSocket on port 4001
    Bun.serve({
      port,
      fetch: (req, server) => {
        if (server.upgrade(req)) return;
        return new Response('MUD Server', { status: 200 });
      },
      websocket: {
        open: (ws) => this.handleConnection(ws, 'websocket'),
        message: (ws, msg) => this.handleMessage(ws, msg),
        close: (ws) => this.handleDisconnect(ws),
      }
    });
  }
}
```

### 7. Configuration Management

**Problem**: C uses compile-time #defines and runtime config file

**Solutions**:
- **Option A**: Environment variables
- **Option B**: JSON/TOML config file
- **Option C**: Hybrid: env vars override config file
- **Recommendation**: Option C with Zod validation

```typescript
const configSchema = z.object({
  port: z.number().default(4000),
  maxPlayers: z.number().default(300),
  logLevel: z.enum(['debug', 'info', 'warn', 'error']).default('info'),
  dataDir: z.string().default('./lib'),
  // ... more config
});

type Config = z.infer<typeof configSchema>;

function loadConfig(): Config {
  const config = JSON.parse(await Bun.file('config.json').text());
  return configSchema.parse({
    ...config,
    // Environment variables override
    port: process.env.MUD_PORT ? parseInt(process.env.MUD_PORT) : config.port,
  });
}
```

---

## Risk Assessment & Mitigation

### High Risks

#### 1. Script Engine Compatibility ⚠️ **CRITICAL**
**Risk**: Existing DG scripts may not work correctly in TypeScript implementation
**Impact**: Breaks existing world content
**Mitigation**:
- Create comprehensive script test suite
- Parse all existing scripts and validate
- Build script compatibility checker
- Document breaking changes
- Provide migration guide for script authors

#### 2. Performance Degradation
**Risk**: TypeScript/Bun may be slower than C for game loop
**Impact**: Poor player experience with lag
**Mitigation**:
- Early performance benchmarking (Phase 5)
- Optimize hot paths (combat, scripting)
- Use Bun's native performance features
- Consider worker threads for heavy operations
- Set performance targets: <100ms per game tick

#### 3. Data Corruption During Migration
**Risk**: Player files or world files corrupted during format changes
**Impact**: Data loss, angry players
**Mitigation**:
- Create comprehensive backup strategy
- Implement validation before and after migration
- Rollback capability
- Parallel run period (both servers running)
- Migration dry-run with test data

#### 4. Scope Creep
**Risk**: Adding new features instead of pure migration
**Impact**: Project never completes
**Mitigation**:
- Strict "port as-is" policy
- New features only AFTER migration complete
- Track deviations in separate document
- Code review to catch feature additions

### Medium Risks

#### 5. Developer Burnout
**Risk**: 6-12 months is a long time for one person
**Impact**: Abandoned project
**Mitigation**:
- Break into manageable phases
- Celebrate milestone completions
- Allow breaks between phases
- Consider bringing in help for specific phases

#### 6. C Code Understanding
**Risk**: Not understanding subtle C behavior
**Impact**: Bugs in TypeScript version
**Mitigation**:
- Extensive documentation of C code behavior
- Unit tests that match C output
- Ask community for clarification
- Keep C version running for comparison

#### 7. Tooling Immaturity
**Risk**: Bun is relatively new, may have bugs
**Impact**: Unexpected runtime issues
**Mitigation**:
- Stay on stable Bun releases
- Have Node.js fallback plan
- Report Bun bugs upstream
- Consider dual runtime support

---

## Testing Strategy

### Unit Testing
- **Tool**: Vitest (Bun native)
- **Coverage Target**: 80%+
- **Focus Areas**:
  - Utilities (100% coverage)
  - Entity creation/modification
  - Parser functions
  - Database loaders
  - Combat calculations

```typescript
// Example: src/utils/dice.test.ts
import { describe, test, expect } from 'bun:test';
import { diceRoll } from './dice';

describe('diceRoll', () => {
  test('1d6 returns between 1 and 6', () => {
    for (let i = 0; i < 100; i++) {
      const result = diceRoll(1, 6);
      expect(result).toBeGreaterThanOrEqual(1);
      expect(result).toBeLessThanOrEqual(6);
    }
  });

  test('2d6+3 returns between 5 and 15', () => {
    const result = diceRoll(2, 6, 3);
    expect(result).toBeGreaterThanOrEqual(5);
    expect(result).toBeLessThanOrEqual(15);
  });
});
```

### Integration Testing
- Test cross-system interactions
- Database + Entity system
- Network + Command system
- Script + Event system

```typescript
// Example: tests/integration/combat.test.ts
import { describe, test, expect, beforeEach } from 'bun:test';
import { setupTestWorld, createTestPlayer, createTestMob } from './helpers';

describe('Combat System Integration', () => {
  beforeEach(async () => {
    await setupTestWorld();
  });

  test('player attacks mob and deals damage', async () => {
    const player = createTestPlayer({ level: 10 });
    const mob = createTestMob({ vnum: 3001 });

    const initialHp = mob.hitpoints;
    await player.executeCommand('kill mob');

    // After combat round, mob should have less HP
    expect(mob.hitpoints).toBeLessThan(initialHp);
  });
});
```

### End-to-End Testing
- Simulate real player sessions
- Test complete workflows

```typescript
// Example: tests/e2e/newbie-flow.test.ts
import { describe, test, expect } from 'bun:test';
import { TestClient } from './test-client';

describe('New Player Flow', () => {
  test('new player can complete newbie zone', async () => {
    const client = new TestClient();

    // Connect and create character
    await client.connect();
    await client.sendCommand('newcharacter testplayer');
    await client.sendCommand('password test123');

    // Get orientation quest
    expect(await client.sendCommand('quest list')).toContain('Orientation');

    // Move to trainer
    await client.sendCommand('north');
    await client.sendCommand('east');
    await client.sendCommand('say hello');

    // Complete quest
    expect(await client.sendCommand('quest log')).toContain('completed');

    await client.disconnect();
  });
});
```

---

## Performance Targets

### Response Time
- **Command execution**: <50ms average
- **Combat round**: <100ms
- **Script execution**: <200ms per script
- **Database query**: <10ms average
- **Save operation**: <500ms

### Throughput
- **Concurrent connections**: 300+ players
- **Commands per second**: 1000+
- **Combat rounds per second**: 100+

### Resource Usage
- **Memory**: <2GB for 100 players
- **CPU**: <50% single core utilization at 100 players
- **Disk I/O**: <10MB/s average

### Benchmarking
Use Bun's built-in profiler and external tools:

```typescript
// Profile a function
import { profile } from 'bun';

const result = await profile(async () => {
  // Expensive operation
  await loadAllWorldFiles();
});

console.log(`Execution time: ${result.time}ms`);
console.log(`Memory used: ${result.memory}MB`);
```

---

## Migration Checklist

### Pre-Migration
- [ ] Backup all player files
- [ ] Backup all world files
- [ ] Document current C server behavior
- [ ] Create test player accounts
- [ ] Create performance baseline

### During Migration
- [ ] Phase 1: Foundation complete
- [ ] Phase 2: Entities complete
- [ ] Phase 3: Database complete
- [ ] Phase 4: Network complete
- [ ] Phase 5: Game loop complete
- [ ] Phase 6: Commands complete
- [ ] Phase 7: Combat complete
- [ ] Phase 8: Magic complete
- [ ] Phase 9: Scripts complete (CRITICAL)
- [ ] Phase 10: OLC complete
- [ ] Phase 11: Systems complete
- [ ] Phase 12: Utilities complete
- [ ] Phase 13: Testing complete
- [ ] Phase 14: Documentation complete

### Post-Migration
- [ ] All player files load correctly
- [ ] All world files load correctly
- [ ] All scripts execute correctly
- [ ] Performance meets targets
- [ ] No data loss
- [ ] Documentation complete
- [ ] Deployment guide ready
- [ ] Community tested and approved

---

## Alternative Approaches

### Approach 2: Gradual Replacement (Hybrid System)

Instead of a full rewrite, create a hybrid system:

1. Start with TypeScript wrappers around C code
2. Use Node-API or FFI to call C functions
3. Gradually replace C functions with TypeScript
4. Final step: remove all C code

**Pros**:
- Lower risk (C code still works)
- Incremental progress
- Can ship partial migrations

**Cons**:
- More complex architecture
- FFI performance overhead
- Harder to maintain during transition
- May take longer overall

### Approach 3: Clean Slate (Modern MUD Engine)

Start fresh with modern architecture:

1. Design new data formats (JSON/YAML instead of custom format)
2. New scripting language (JavaScript instead of DG Scripts)
3. New protocols (WebSocket, REST API)
4. New web-based clients

**Pros**:
- Clean, modern architecture
- No legacy baggage
- Better developer experience

**Cons**:
- Incompatible with existing content
- Requires rebuilding all content
- May alienate existing players
- Not a "migration" but a new project

---

## Cost-Benefit Analysis

### Benefits of Migration

1. **Developer Experience**:
   - TypeScript type safety catches bugs at compile time
   - Better IDE support (autocomplete, refactoring)
   - Easier onboarding for new developers
   - Modern tooling ecosystem

2. **Maintainability**:
   - Cleaner, more readable code
   - Self-documenting types
   - Easier to add features
   - Better testing infrastructure

3. **Performance** (potential):
   - Bun's fast startup
   - Modern JIT optimization
   - Async I/O without manual event loop
   - Worker threads for parallelization

4. **Modern Features**:
   - WebSocket support
   - HTTP API potential
   - Web-based admin tools
   - Real-time monitoring

5. **Community**:
   - Larger TypeScript/JS developer pool
   - More potential contributors
   - Modern package ecosystem

### Costs of Migration

1. **Time Investment**:
   - 6-12 months of development
   - Hundreds of hours of work
   - Opportunity cost of not adding features

2. **Risk**:
   - Bugs introduced during migration
   - Performance regressions possible
   - Player data corruption risk
   - Script incompatibility

3. **Learning Curve**:
   - New runtime (Bun)
   - New patterns and idioms
   - New debugging tools

4. **Temporary Disruption**:
   - Downtime during migration
   - Player confusion
   - Potential player loss

### ROI Analysis

**Break-even point**: When time saved on future development exceeds migration time

Assumptions:
- Migration: 6 months @ 40hrs/week = 1,040 hours
- Future development speed: 2x faster in TypeScript
- Average development per year: 200 hours

**Break-even**: 1,040 / (200 * 1) = 5.2 years

If TypeScript development is 2x faster, you'll break even in about 5 years.

**Recommendation**: Only migrate if:
- You plan to actively develop for 5+ years
- You want to attract new developers
- The codebase is becoming unmaintainable
- You want to modernize the platform

---

## Conclusion

This migration is a **massive undertaking** but achievable with disciplined, phased execution. The key success factors are:

1. **Strict phase discipline**: Complete each phase fully before moving on
2. **Continuous testing**: Test early, test often
3. **Data compatibility**: Never break existing world/player data
4. **Performance monitoring**: Catch performance issues early
5. **Script compatibility**: DG Scripts are critical - get them right
6. **Community involvement**: Keep players informed and involved

### Recommended Next Steps

1. **Decision Point**: Decide if full migration is worth the effort
2. **Proof of Concept**: Build Phase 1-3 (Foundation + Database) in 4 weeks
3. **Evaluation**: Test database loading and performance
4. **Go/No-Go**: Decide whether to continue based on POC results
5. **Full Migration**: If POC succeeds, commit to full 12-month plan

### Final Recommendation

**Start with a 4-week Proof of Concept** covering Phases 1-3:
- Set up project structure
- Implement core types and utilities
- Build database loaders
- Load existing world files

This POC will reveal:
- If Bun performs adequately
- If TypeScript types model the game well
- If file parsing works correctly
- If the approach is viable

**After POC**, you'll have real data to decide whether to commit to the full migration.

---

## Questions to Consider

Before starting this migration, answer these questions:

1. **Why migrate?** What specific problems are you solving?
2. **Who will use this?** Just you, or do you want contributors?
3. **How long will you maintain it?** 5+ years to see ROI?
4. **What's your risk tolerance?** Comfortable with potential data loss?
5. **Do you have backups?** Can you rollback if migration fails?
6. **Are players aware?** Have you communicated the plan?
7. **What's Plan B?** If migration fails, what do you do?
8. **Can you test first?** Do you have a test server/player base?

---

**Document Version**: 1.0
**Last Updated**: 2025-10-15
**Author**: Migration Planning
**Status**: DRAFT - Awaiting Approval
