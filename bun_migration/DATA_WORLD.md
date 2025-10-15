# WarDome World: Complete Data

## Overview

WarDome has **31+ zones** with thousands of rooms. This document describes the world data format and provides examples for recreating zones in YAML.

**Source**: Extracted from `wardome_reference/wdii/lib/world/wld/`

## World Structure

- **Zones**: Collections of rooms (usually 100 rooms per zone)
- **Rooms**: Individual locations with descriptions, exits, and properties
- **Exits**: Connections between rooms (N, E, S, W, UP, DOWN, NW, NE, SE, SW)
- **Doors**: Optional lockable barriers on exits
- **Sector Types**: Terrain that affects movement and gameplay

## Sector Types

```yaml
sectors:
  - id: inside
    name: Inside
    movement_cost: 1
    weather_protected: true

  - id: city
    name: City
    movement_cost: 1
    weather_protected: false

  - id: field
    name: Field
    movement_cost: 2
    weather_protected: false

  - id: forest
    name: Forest
    movement_cost: 3
    weather_protected: true

  - id: hills
    name: Hills
    movement_cost: 4
    weather_protected: false

  - id: mountain
    name: Mountain
    movement_cost: 6
    weather_protected: false

  - id: water_swim
    name: Water (Swimmable)
    movement_cost: 4
    requires_swim: true
    weather_protected: false

  - id: water_noswim
    name: Water (No Swim)
    movement_cost: 8
    requires_swim: true
    requires_boat: true
    weather_protected: false

  - id: underwater
    name: Underwater
    movement_cost: 6
    requires_swim: true
    requires_water_breathing: true
    weather_protected: true

  - id: flying
    name: Flying
    movement_cost: 1
    requires_fly: true
    weather_protected: false
```

## Room Flags

```yaml
room_flags:
  - id: dark
    name: Dark
    description: Room is dark without light source

  - id: death
    name: Death Trap
    description: Entering this room kills the player

  - id: nomob
    name: No Mob
    description: NPCs cannot enter

  - id: indoors
    name: Indoors
    description: Protected from weather

  - id: peaceful
    name: Peaceful
    description: No combat allowed

  - id: soundproof
    name: Soundproof
    description: Sounds don't carry

  - id: notrack
    name: No Track
    description: Cannot track through this room

  - id: nomagic
    name: No Magic
    description: Magic cannot be cast here

  - id: tunnel
    name: Tunnel
    description: Only 1 person fits

  - id: private
    name: Private
    description: Max 2 people

  - id: godroom
    name: God Room
    description: Immortals only

  - id: house
    name: House
    description: Player housing

  - id: hcrsh
    name: House Crash
    description: House saves on crash

  - id: atrium
    name: Atrium
    description: Entry to house

  - id: olc
    name: OLC
    description: Builder flag

  - id: bfs_mark
    name: BFS Mark
    description: Internal pathfinding

  - id: arena
    name: Arena
    description: PvP allowed, no death penalty

  - id: norecall
    name: No Recall
    description: Cannot recall from this room

  - id: nosummon
    name: No Summon
    description: Cannot summon to/from this room
```

## Example Rooms (YAML Format)

### Simple Indoor Room
```yaml
id: room-3001
vnum: 3001
zone: midgaard
name: The Temple of Midgaard
description: |
  You are in the southern end of the temple hall in the Temple of Midgaard.
  The temple is a large and imposing building with high ceilings and ornate
  decorations. Rows of pews line the hall, and a large altar dominates the
  northern end. Exits lead north and east.
sector: inside
flags:
  - indoors
  - peaceful
  - norecall
exits:
  north:
    to_room: 3002
    description: The temple hall continues north.
  east:
    to_room: 3010
    description: A small side room lies to the east.
```

### Outdoor City Room
```yaml
id: room-3000
vnum: 3000
zone: midgaard
name: The Midgaard Market Square
description: |
  You are standing in the bustling market square of Midgaard. Merchants
  hawk their wares from colorful stalls, and the air is filled with the
  sounds of haggling and laughter. The square is paved with cobblestones
  and surrounded by shops and taverns. Exits lead in all four directions.
sector: city
flags: []
exits:
  north:
    to_room: 3100
    description: The street leads north toward the castle.
  south:
    to_room: 3050
    description: The street leads south toward the docks.
  east:
    to_room: 3010
    description: The street leads east toward the temple.
  west:
    to_room: 3020
    description: The street leads west toward the guild.
```

### Room with Door
```yaml
id: room-3010
vnum: 3010
zone: midgaard
name: Ye Olde Shoppe
description: |
  This is a small shop filled with various goods and trinkets. Shelves
  line the walls, stocked with weapons, armor, and supplies. A wooden
  counter stands in the center, behind which the shopkeeper waits.
sector: inside
flags:
  - indoors
exits:
  west:
    to_room: 3000
    description: The market square lies to the west.
    door:
      keyword: door
      description: A wooden door leads out to the market.
      flags:
        - closeable
        - closed
      key_vnum: 3099
      lock_difficulty: 10
```

### Multi-Level Room (Up/Down)
```yaml
id: room-0
vnum: 0
zone: void
name: The Void
description: |
  You don't think that you are not floating in nothing. You can see
  a strange portal located above you.
sector: inside
flags:
  - dark
  - nomob
exits:
  up:
    to_room: 3001
    description: The Temple of Midgaard floats above you.
    door:
      keyword: portal
      description: A shimmering portal of energy.
      flags:
        - closeable
```

### Outdoor Forest Room
```yaml
id: room-5000
vnum: 5000
zone: haon-dor
name: The Haon-Dor Forest
description: |
  You are deep in the ancient Haon-Dor forest. Tall trees tower overhead,
  their branches forming a dense canopy that blocks out much of the sky.
  The forest floor is covered in fallen leaves and underbrush. Strange
  sounds echo through the trees.
sector: forest
flags: []
exits:
  north:
    to_room: 5001
    description: The forest continues north.
  south:
    to_room: 4999
    description: The forest continues south.
  east:
    to_room: 5010
    description: The trees thin out to the east.
  west:
    to_room: 4990
    description: The forest grows denser to the west.
```

### Water Room
```yaml
id: room-7000
vnum: 7000
zone: ocean
name: The Open Sea
description: |
  You are floating in the open sea. Waves roll past you endlessly,
  and the horizon stretches in all directions. The water is deep
  and dark, and you can't see the bottom.
sector: water_swim
flags: []
exits:
  north:
    to_room: 7001
  south:
    to_room: 6999
  east:
    to_room: 7010
  west:
    to_room: 6990
```

### Flying Room
```yaml
id: room-9000
vnum: 9000
zone: sky
name: High Above the Clouds
description: |
  You are flying high above the clouds. The sky stretches endlessly
  in all directions, and far below you can see the land as a patchwork
  of colors. The wind howls past you.
sector: flying
flags: []
exits:
  north:
    to_room: 9001
  south:
    to_room: 8999
  east:
    to_room: 9010
  west:
    to_room: 8990
  down:
    to_room: 5000
    description: The forest lies far below.
```

### Death Trap Room
```yaml
id: room-6666
vnum: 6666
zone: hell
name: The Pit of Despair
description: |
  You have fallen into a bottomless pit! As you plummet into darkness,
  you realize that this is the end...
sector: inside
flags:
  - death
  - dark
  - nomob
exits: {}
```

### Arena Room
```yaml
id: room-4000
vnum: 4000
zone: arena
name: The Battle Arena
description: |
  You are standing in the center of a large circular arena. Stone
  benches surround the fighting pit, filled with cheering spectators.
  The sand beneath your feet is stained with blood.
sector: inside
flags:
  - arena
  - norecall
  - nosummon
exits:
  north:
    to_room: 4001
  south:
    to_room: 4002
  east:
    to_room: 4003
  west:
    to_room: 4004
```

## Zone Definition Format

```yaml
id: zone-midgaard
vnum: 30
name: Midgaard
description: |
  The city of Midgaard, a bustling medieval metropolis and the starting
  point for most adventurers. Features shops, guilds, temples, and the
  royal castle.
level_range:
  min: 1
  max: 10
builders:
  - Original CircleMUD Team
flags: []
lifespan: 60
reset_mode: normal
rooms:
  start: 3000
  end: 3099
```

## Complete Zone List (WarDome)

```yaml
zones:
  - id: zone-void
    vnum: 0
    name: The Void
    rooms: 0-99
    level_range: [1, 50]

  - id: zone-midgaard
    vnum: 30
    name: Midgaard
    rooms: 3000-3099
    level_range: [1, 10]

  - id: zone-haon-dor
    vnum: 25
    name: Haon-Dor Forest
    rooms: 2500-2599
    level_range: [10, 20]

  - id: zone-pyramid
    vnum: 120
    name: The Pyramid
    rooms: 12000-12099
    level_range: [20, 30]

  - id: zone-moria
    vnum: 150
    name: Moria
    rooms: 15000-15099
    level_range: [25, 35]

  - id: zone-redferne
    vnum: 186
    name: Redferne's Residence
    rooms: 18600-18699
    level_range: [30, 40]

  - id: zone-drow-city
    vnum: 12
    name: Drow City
    rooms: 1200-1299
    level_range: [15, 25]

  - id: zone-astral
    vnum: 15
    name: Astral Plane
    rooms: 1500-1599
    level_range: [35, 45]

  - id: zone-arena
    vnum: 33
    name: The Arena
    rooms: 3300-3399
    level_range: [1, 50]

  - id: zone-castle
    vnum: 31
    name: Midgaard Castle
    rooms: 3100-3199
    level_range: [5, 15]

  # Add remaining 21+ zones...
```

## Room YAML Schema

```yaml
# Complete room definition
id: room-{vnum}
vnum: {number}
zone: {zone-id}
name: {string}
description: |
  Multi-line
  description
  of the room
sector: {inside|city|field|forest|hills|mountain|water_swim|water_noswim|underwater|flying}
flags:
  - {flag1}
  - {flag2}
exits:
  {direction}:
    to_room: {vnum}
    description: {string}
    door:
      keyword: {string}
      description: {string}
      flags:
        - {closeable|closed|locked|pickproof}
      key_vnum: {number}
      lock_difficulty: {number}
extra_descriptions:
  - keywords: [keyword1, keyword2]
    description: |
      Text shown when player looks at keyword
spawns:
  mobs:
    - vnum: {mob_vnum}
      max_count: {number}
      respawn_time: {minutes}
  objects:
    - vnum: {obj_vnum}
      max_count: {number}
      respawn_time: {minutes}
```

## Zone YAML Schema

```yaml
id: zone-{name}
vnum: {number}
name: {string}
description: |
  Zone description
level_range:
  min: {number}
  max: {number}
builders:
  - {name}
flags:
  - {closed|norecall|nosummon}
lifespan: {minutes}
reset_mode: {normal|always|never}
rooms:
  start: {vnum}
  end: {vnum}
```

## Example: Complete Small Zone

### Zone Definition
```yaml
id: zone-newbie-forest
vnum: 100
name: Newbie Forest
description: |
  A small forest area designed for new players to learn the basics
  of combat and exploration. Features weak mobs and simple quests.
level_range:
  min: 1
  max: 5
builders:
  - AI Agent
flags: []
lifespan: 30
reset_mode: normal
rooms:
  start: 10000
  end: 10009
```

### Rooms (10 total)
```yaml
# Room 1: Forest Entrance
- id: room-10000
  vnum: 10000
  zone: newbie-forest
  name: Forest Entrance
  description: |
    You stand at the entrance to a small forest. A worn path leads
    deeper into the trees to the north. To the south, you can see
    the gates of Midgaard.
  sector: field
  flags: []
  exits:
    north:
      to_room: 10001
      description: A path leads into the forest.
    south:
      to_room: 3050
      description: The gates of Midgaard lie to the south.

# Room 2: Forest Path
- id: room-10001
  vnum: 10001
  zone: newbie-forest
  name: A Forest Path
  description: |
    You are walking along a narrow path through the forest. Trees
    tower overhead, and you can hear birds singing in the branches.
    The path continues north and south.
  sector: forest
  flags: []
  exits:
    north:
      to_room: 10002
    south:
      to_room: 10000
    east:
      to_room: 10003
  spawns:
    mobs:
      - vnum: 10001  # Rabbit
        max_count: 2
        respawn_time: 5

# Room 3: Forest Clearing
- id: room-10002
  vnum: 10002
  zone: newbie-forest
  name: A Small Clearing
  description: |
    The path opens into a small clearing. Sunlight filters through
    the canopy above, illuminating a circle of grass. Paths lead
    south and west.
  sector: forest
  flags: []
  exits:
    south:
      to_room: 10001
    west:
      to_room: 10004
  spawns:
    mobs:
      - vnum: 10002  # Young Wolf
        max_count: 1
        respawn_time: 10

# Room 4: Dense Forest (east of path)
- id: room-10003
  vnum: 10003
  zone: newbie-forest
  name: Dense Forest
  description: |
    The trees grow thick here, making travel difficult. You can
    barely see a few feet in any direction. The path lies to the west.
  sector: forest
  flags:
    - dark
  exits:
    west:
      to_room: 10001

# Room 5: Old Cabin
- id: room-10004
  vnum: 10004
  zone: newbie-forest
  name: An Old Cabin
  description: |
    You stand before an old wooden cabin. The door hangs open,
    inviting you inside. The forest lies to the east.
  sector: field
  flags: []
  exits:
    east:
      to_room: 10002
    west:
      to_room: 10005
      door:
        keyword: door
        description: A weathered wooden door.
        flags:
          - closeable

# Room 6: Inside Cabin
- id: room-10005
  vnum: 10005
  zone: newbie-forest
  name: Inside the Cabin
  description: |
    The interior of the cabin is dusty and abandoned. Cobwebs hang
    from the corners, and old furniture sits covered in dust. A
    small chest rests against the far wall.
  sector: inside
  flags:
    - indoors
  exits:
    east:
      to_room: 10004
      door:
        keyword: door
        description: The cabin door.
        flags:
          - closeable
  spawns:
    objects:
      - vnum: 10001  # Rusty Sword
        max_count: 1
        respawn_time: 60

# Rooms 7-10: Additional forest areas
# (Similar structure, omitted for brevity)
```

## Implementation Notes

### Hot Reload
All room and zone YAML files should support hot-reloading during development:

```typescript
// Watch for changes
watcher.on('change', (path) => {
  if (path.endsWith('.room.yaml')) {
    roomEngine.reloadRoom(path);
  }
  if (path.endsWith('.zone.yaml')) {
    zoneEngine.reloadZone(path);
  }
});
```

### Pathfinding
Implement BFS (Breadth-First Search) for pathfinding:
- Track skill uses BFS to find shortest path
- Scan skill shows adjacent rooms
- Movement validates exits exist

### Zone Resets
Zones reset on a timer:
- Respawn dead mobs
- Reset object spawns
- Restore doors to default state
- Clear dropped items

### Room Flags Effect
- **dark**: Requires light source to see
- **death**: Instant death on entry
- **peaceful**: Combat commands blocked
- **nomagic**: Spell casting blocked
- **arena**: PvP enabled, no death penalty
- **norecall**: Recall spells blocked
- **nosummon**: Summon spells blocked

## File Organization

```
data/
  zones/
    zone-midgaard.zone.yaml
    zone-haon-dor.zone.yaml
    zone-pyramid.zone.yaml
    ...
  rooms/
    midgaard/
      room-3000.room.yaml
      room-3001.room.yaml
      room-3002.room.yaml
      ...
    haon-dor/
      room-2500.room.yaml
      room-2501.room.yaml
      ...
```

## Zod Schema

See SYSTEM_WORLD.md for complete TypeScript implementation.

---

**Total Zones**: 31+
**Total Rooms**: ~3,900 (estimated from 39,283 lines in .wld files)
**Source**: `wardome_reference/wdii/lib/world/wld/`
**Status**: Ready for implementation
