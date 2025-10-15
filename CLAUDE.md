# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**tbaMUD** is a MUD (Multi-User Dungeon) server derived from CircleMUD and DikuMUD. It's a text-based multiplayer online game engine written in C99 with extensive scripting support through DG Scripts.

## Build System

### CMake Build (Primary, Linux only)

```bash
# Configure the build
cmake -B build -S .

# Build the main executable
cmake --build build

# Build specific targets
cmake --build build --target circle    # Main MUD server
cmake --build build --target utils     # All utilities
cmake --build build --target wld2html  # Single utility
```

### CMake Options

- **Memory debugging**: `cmake -B build -S . -DMEMORY_DEBUG:int=1`
- **Static analysis**: Enabled when clang-tidy is available and `STATIC_ANALYSIS` is set

### Build Output

- Binary outputs: `bin/` directory
- Main executable: `bin/circle`
- Utilities: `bin/` (autowiz, plrtoascii, etc.)

### Source Structure

```
src/           - Main source files (compiled into circle executable)
src/util/      - Utility programs
lib/           - Game data files
  world/       - Zone files (wld/, mob/, obj/, zon/, shp/, trg/, qst/)
  text/        - Text files (help, news, motd, etc.)
  etc/         - Configuration files
  plrfiles/    - ASCII player files
  plrobjs/     - Player object saves
```

## Code Architecture

### Core Systems

**Game Loop** (`comm.c`):
- Central game loop in `main()` at comm.c:2900+
- Handles socket I/O, command processing, and game updates
- Pulse-based timing: `PULSE_VIOLENCE` (2 sec), `PULSE_MOBILE` (10 sec), `PULSE_ZONE` (10 sec)

**Database** (`db.c`, `db.h`):
- `boot_db()`: Main initialization, loads all world data
- World data stored in global arrays: `world[]`, `obj_proto[]`, `mob_proto[]`, `zone_table[]`
- Index types: Virtual numbers (vnums) vs. Real numbers (rnums/array indices)
- Key conversion functions: `real_room()`, `real_mobile()`, `real_object()`, `real_zone()`

**Character System** (`structs.h`):
- `struct char_data`: Master structure for PCs and NPCs
- `struct descriptor_data`: Connection/soul of player
- `struct player_special_data`: PC-only data (not allocated for NPCs)
- Important: Always check `IS_NPC(ch)` before accessing player_specials

**Object System**:
- `struct obj_data`: Object instances
- `struct obj_flag_data`: Runtime properties
- Prototype system: `obj_proto[]` array contains templates

**World & Rooms**:
- `struct room_data`: Room definitions
- 10 directions: N, E, S, W, UP, DOWN, NW, NE, SE, SW
- Sector types: INSIDE, CITY, FIELD, FOREST, HILLS, MOUNTAIN, WATER_SWIM, WATER_NOSWIM, FLYING, UNDERWATER

### DG Scripts System

**Trigger Architecture**:
- Three trigger types: MOB (mobile), OBJ (object), WLD (world/room)
- `struct trig_data`: Individual trigger
- `struct script_data`: Collection of triggers + global variables
- `struct trig_var_data`: Script variables (local or global context)

**Trigger Types**:
- Mob: RANDOM, COMMAND, SPEECH, ACT, DEATH, GREET, ENTRY, RECEIVE, FIGHT, HITPRCNT, BRIBE, LOAD, MEMORY, CAST, LEAVE, DOOR, TIME, DAMAGE
- Object: RANDOM, COMMAND, TIMER, GET, DROP, GIVE, WEAR, REMOVE, LOAD, CAST, LEAVE, CONSUME, TIME
- World: RANDOM, COMMAND, SPEECH, RESET, ENTER, DROP, CAST, LEAVE, DOOR, LOGIN, TIME

**Important DG Script Details**:
- Variable substitution uses `%variable%` syntax
- Actor context handling: `%actor.room%` returns room UID (not vnum) when `ACTOR_ROOM_IS_UID` is defined
- Script execution depth limit: `MAX_SCRIPT_DEPTH` (10)
- Commands are in `dg_mobcmd.c`, `dg_objcmd.c`, `dg_wldcmd.c`

### OLC (Online Creation) System

**Editor States**:
All OLC editors use connection states (CON_OEDIT, CON_REDIT, CON_MEDIT, etc.) defined in structs.h

**OLC Modules**:
- `oedit.c`: Object editor
- `redit.c`: Room editor
- `medit.c`: Mobile editor
- `zedit.c`: Zone editor
- `sedit.c`: Shop editor
- `trigedit.c`: Trigger editor
- `qedit.c`: Quest editor
- `hedit.c`: Help file editor
- `cedit.c`: Config editor
- `aedit.c`: Social/action editor
- `prefedit.c`: Player preference editor

**Autosave**: Most OLC changes autosave to disk by default

### Bitvector System (128-bit)

The codebase uses 128-bit bitvector arrays for flags:
- `RF_ARRAY_MAX` (4): Room flags
- `PM_ARRAY_MAX` (4): Player/mob flags
- `PR_ARRAY_MAX` (4): Preference flags
- `AF_ARRAY_MAX` (4): Affect flags
- `TW_ARRAY_MAX` (4): Wear flags
- `EF_ARRAY_MAX` (4): Extra flags
- `ZN_ARRAY_MAX` (4): Zone flags

**Important**: Always use array-aware macros like `IS_SET_AR()`, `SET_BIT_AR()`, `REMOVE_BIT_AR()` instead of single-int bit operations.

### Communication & Protocols

**Color System**:
- Color codes use `@` symbol (e.g., `@r` for red)
- Protocol system (protocol.c, protocol.h) handles client capabilities
- ANSI color, MXP, MCCP support through Kavir's protocol snippet

**Command System** (`interpreter.c`):
- `ACMD()` macro defines command functions
- Command table `cmd_info[]` maps command strings to functions
- Position, level, and subcmd checks
- "Did you mean?" Levenshtein distance matching for typos

### Player File System

**ASCII Player Files**:
- Located in `lib/plrfiles/`
- Alphabetically organized subdirectories (A-Z, ZZZ)
- Format: ASCII with tagged fields
- Functions: `load_char()`, `save_char()` in players.c
- Variables saved separately to `lib/plrvars/` for DG script persistence

### Event Systems

**MUD Events** (`mud_event.c`, `lists.c`):
- Event-driven delayed actions
- List system for managing event queues
- Example: Whirlwind skill demonstrates event/list usage

**DG Wait Events**:
- `wait` command in triggers uses separate event system
- `struct wait_event_data` ties events to triggers

## Key Patterns & Conventions

### Index Types
```c
typedef IDXTYPE room_vnum;  // Virtual number (what builders use)
typedef IDXTYPE room_rnum;  // Real number (array index)

// Special values
#define NOWHERE ((IDXTYPE)~0)  // 65535 if unsigned
#define NOTHING ((IDXTYPE)~0)
#define NOBODY  ((IDXTYPE)~0)
```

### Character Checks
```c
// ALWAYS check IS_NPC before accessing player_specials
if (!IS_NPC(ch)) {
  PRF_FLAGGED(ch, PRF_COLOR);  // Safe
}

// For both PCs and NPCs
GET_LEVEL(ch)
IN_ROOM(ch)
GET_NAME(ch)
```

### Memory Management
- Use `CREATE()` macro for allocations (defined in utils.h)
- Free functions: `free_char()`, `free_obj()`, `free_room()`, etc.
- Memory debugging available with zmalloc.c when `MEMORY_DEBUG` is enabled

### String Handling
```c
char *str_dup(const char *source);  // Safe strdup
void free_string(char **string);    // Safe string free
```

## Common Development Tasks

### Running the MUD
```bash
cd /home/d3m4/dev/github/tbamud
./bin/circle
# Default port: 4000
# Logs to: ../syslog
```

### Auto-run Scripts
- `autorun`: Main production autorun script
- `autorun.sh`: Alternative shell script version
- Creates numbered syslog files and handles crashes

### Debugging
```c
log("Format string %d", value);         // Basic logging
mudlog(NRM, LVL_GOD, TRUE, "text");     // Level-based logging
basic_mud_log("critical error");        // Early boot logging
```

### Adding New Content

**New Command**:
1. Add `ACMD(do_yourcommand)` to appropriate act.*.c file
2. Add prototype to act.h
3. Add entry to `cmd_info[]` in interpreter.c
4. Implement function in act file

**New Trigger Type**:
1. Add `#define` in dg_scripts.h (MOB/OBJ/WLD section)
2. Implement trigger handler in dg_triggers.c
3. Add to appropriate trigger list in dg_olc.c for trigedit

**New Object/Room/Mobile Type**:
1. Update structs.h defines
2. Add to OLC menus (oedit.c, redit.c, medit.c)
3. Add string arrays in constants.c
4. Handle in loading/saving (db.c, gen*.c files)

## Important Gotchas

1. **Mob vs PC data**: Mobs accessing `player_specials` causes SYSERR. Always use `IS_NPC()` checks.

2. **Trigger purging**: If `%actor%` dies during script, `%force% %actor%` will crash. Always check validity.

3. **Unsigned index types**: When `CIRCLE_UNSIGNED_INDEX` is 1, special values are 65535, not -1.

4. **Color codes in text editor**: Count color codes when formatting (`@r`, `@n`, etc.)

5. **Bitvector operations**: Use `_AR` macros for all flag operations on 128-bit arrays.

6. **Zone boundaries**: Buildwalk stops at zone boundaries. Check zone top/bottom before creating rooms.

7. **Script variable context**: Global vars have context 0, local vars have context > 0.

## Static Analysis

clang-tidy is configured in `.clang-tidy`:
- Enabled checks: clang-analyzer-*, bugprone-*, performance-*, portability-*
- Header filter: `src/.*`
- Run via CMake when `STATIC_ANALYSIS` is set

## Resources

- Main development: https://github.com/tbamud/tbamud
- Documentation: `doc/` directory (various platform-specific READMEs)
- Changelog: Available on GitHub commits
- DG Scripts: Version 1.0.14 integrated
- OasisOLC: Version 2.0.6 integrated
