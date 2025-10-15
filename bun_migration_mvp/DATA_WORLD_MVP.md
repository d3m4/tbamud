# WarDome MVP: Newbie Forest Zone

## Overview

The MVP includes **one complete zone**: The Newbie Forest. This zone is based on WarDome's original newbie area and contains **12 rooms** designed for levels 1-5.

## Zone Definition

```yaml
id: zone-newbie-forest
vnum: 100
name: Newbie Forest
description: |
  A small forest area perfect for new adventurers. The forest is
  relatively safe, with weak creatures and simple challenges. This
  is where most players begin their journey in WarDome.
level_range:
  min: 1
  max: 5
builders:
  - AI Agent Team
flags: []
lifespan: 30
reset_mode: normal
rooms:
  start: 10000
  end: 10011
recall_point: 10000
```

## Room Layout (ASCII Map)

```
              [10005]
                 |
    [10003]--[10001]--[10004]
                 |
    [10006]--[10000]--[10002]--[10007]
                 |         |
              [10008]   [10009]
                 |
              [10010]
                 |
              [10011]
```

## Complete Room Definitions (12 Rooms)

### Room 1: Forest Entrance (Recall Point)
```yaml
id: room-10000
vnum: 10000
zone: newbie-forest
name: Forest Entrance
description: |
  You stand at the entrance to the Newbie Forest. A well-worn path
  leads deeper into the trees to the north. To the south, you can
  see the gates of the city in the distance. This is a safe area
  where you can rest and prepare for your adventure.
sector: field
flags:
  - peaceful
  - recall_point
exits:
  north:
    to_room: 10001
    description: A dirt path leads into the forest.
  south:
    to_room: 3000
    description: The path leads back to the city.
  east:
    to_room: 10002
    description: A narrow trail leads east.
  down:
    to_room: 10008
    description: Stone steps descend into darkness.
spawns:
  objects:
    - vnum: 10001  # Training Sword
      location: ground
      max_count: 1
      respawn_time: 60
```

**Why this room**: Safe starting point, connects to city and forest.

### Room 2: Forest Path
```yaml
id: room-10001
vnum: 10001
zone: newbie-forest
name: A Forest Path
description: |
  You are walking along a narrow dirt path through the forest. Tall
  trees tower overhead, their branches forming a canopy that filters
  the sunlight. You can hear birds singing and small animals rustling
  in the underbrush. The path continues north and south, and smaller
  trails branch off to the east and west.
sector: forest
flags: []
exits:
  north:
    to_room: 10005
    description: The path continues deeper into the forest.
  south:
    to_room: 10000
    description: The path leads back to the entrance.
  east:
    to_room: 10004
    description: A small trail winds east through the trees.
  west:
    to_room: 10003
    description: A small trail winds west through the trees.
spawns:
  mobs:
    - vnum: 10001  # Rabbit
      max_count: 2
      respawn_time: 5
```

**Why this room**: Central hub connecting multiple areas.

### Room 3: Dense Thicket (West)
```yaml
id: room-10003
vnum: 10003
zone: newbie-forest
name: Dense Thicket
description: |
  The trees grow thick here, making travel difficult. Thorny bushes
  and tangled vines block your way in most directions. You can barely
  see a few feet ahead. The main path lies to the east.
sector: forest
flags:
  - dark
exits:
  east:
    to_room: 10001
    description: The main path is visible through the trees.
spawns:
  mobs:
    - vnum: 10002  # Young Wolf
      max_count: 1
      respawn_time: 10
```

**Why this room**: Dark area, introduces light mechanics.

### Room 4: Sunny Clearing (East)
```yaml
id: room-10004
vnum: 10004
zone: newbie-forest
name: A Sunny Clearing
description: |
  The trees open up here into a small clearing bathed in sunlight.
  Wildflowers dot the grass, and you can hear bees buzzing nearby.
  It's a peaceful spot to rest. The forest path lies to the west.
sector: field
flags:
  - peaceful
exits:
  west:
    to_room: 10001
    description: The path leads back into the forest.
spawns:
  objects:
    - vnum: 10002  # Wildflowers
      location: ground
      max_count: 3
      respawn_time: 30
```

**Why this room**: Safe rest area, contrasts with dark thicket.

### Room 5: Deep Forest
```yaml
id: room-10005
vnum: 10005
zone: newbie-forest
name: Deep Forest
description: |
  You have ventured deep into the forest. The trees are ancient here,
  their massive trunks covered in moss. Strange sounds echo through
  the woods - howls, rustling, and the occasional snap of a twig.
  The path continues south back toward the entrance.
sector: forest
flags: []
exits:
  south:
    to_room: 10001
    description: The path leads back toward the entrance.
spawns:
  mobs:
    - vnum: 10003  # Forest Spider
      max_count: 2
      respawn_time: 10
```

**Why this room**: Deeper danger, harder mobs.

### Room 6: Stream Crossing (West)
```yaml
id: room-10006
vnum: 10006
zone: newbie-forest
name: A Babbling Stream
description: |
  A small stream cuts through the forest here, its clear water
  flowing over smooth stones. The water is shallow enough to cross
  easily. You can see fish swimming in the deeper pools. The forest
  continues to the east.
sector: water_swim
flags: []
exits:
  east:
    to_room: 10000
    description: The forest entrance lies to the east.
spawns:
  mobs:
    - vnum: 10004  # Small Fish
      max_count: 3
      respawn_time: 5
```

**Why this room**: Water sector, introduces swim mechanics.

### Room 7: Ancient Oak (East)
```yaml
id: room-10007
vnum: 10007
zone: newbie-forest
name: The Ancient Oak
description: |
  A massive oak tree dominates this area, its trunk so wide that
  three people couldn't wrap their arms around it. The tree's
  gnarled roots create natural seats and hiding places. Local
  legends say this tree is hundreds of years old.
sector: forest
flags: []
exits:
  west:
    to_room: 10002
    description: A trail leads back west.
spawns:
  mobs:
    - vnum: 10005  # Tree Spirit (rare spawn)
      max_count: 1
      respawn_time: 60
```

**Why this room**: Landmark room, rare spawn.

### Room 8: Hidden Cave Entrance
```yaml
id: room-10008
vnum: 10008
zone: newbie-forest
name: Cave Entrance
description: |
  You have descended into a small cave beneath the forest. The air
  is cool and damp, and water drips from the ceiling. You can hear
  faint echoes from deeper in the cave. Stone steps lead back up
  to the forest, and a dark tunnel leads south.
sector: inside
flags:
  - dark
  - indoors
exits:
  up:
    to_room: 10000
    description: Stone steps lead back to the forest.
  south:
    to_room: 10010
    description: A dark tunnel leads deeper into the cave.
spawns:
  objects:
    - vnum: 10003  # Torch
      location: ground
      max_count: 2
      respawn_time: 30
```

**Why this room**: Underground area, introduces caves.

### Room 9: Berry Bushes
```yaml
id: room-10009
vnum: 10009
zone: newbie-forest
name: Berry Bushes
description: |
  Dense bushes heavy with ripe berries fill this area. The berries
  look edible, though you're not entirely sure if they're safe.
  Small animals have clearly been eating them, as evidenced by the
  tracks and droppings nearby.
sector: forest
flags: []
exits:
  north:
    to_room: 10002
    description: The trail leads back north.
spawns:
  objects:
    - vnum: 10004  # Berries
      location: ground
      max_count: 5
      respawn_time: 15
```

**Why this room**: Food source, foraging area.

### Room 10: Dark Tunnel
```yaml
id: room-10010
vnum: 10010
zone: newbie-forest
name: Dark Tunnel
description: |
  You are in a narrow tunnel carved through solid rock. It's pitch
  black here without a light source. You can feel the walls closing
  in around you. The tunnel continues south to what sounds like a
  larger chamber, or you can head north back to the cave entrance.
sector: inside
flags:
  - dark
  - indoors
exits:
  north:
    to_room: 10008
    description: The tunnel leads back to the cave entrance.
  south:
    to_room: 10011
    description: The tunnel opens into a chamber ahead.
spawns:
  mobs:
    - vnum: 10006  # Giant Rat
      max_count: 2
      respawn_time: 8
```

**Why this room**: Dark maze-like area, requires light.

### Room 11: Spider's Lair
```yaml
id: room-10011
vnum: 10011
zone: newbie-forest
name: Spider's Lair
description: |
  You have entered a large underground chamber. Thick spider webs
  cover the walls and ceiling, and you can see the desiccated husks
  of previous victims wrapped in silk. A massive spider lurks in the
  shadows, guarding its territory. This is clearly a dangerous place.
sector: inside
flags:
  - dark
  - indoors
exits:
  north:
    to_room: 10010
    description: A dark tunnel leads back north.
spawns:
  mobs:
    - vnum: 10007  # Giant Spider (boss)
      max_count: 1
      respawn_time: 30
  objects:
    - vnum: 10005  # Spider Silk
      location: ground
      max_count: 1
      respawn_time: 30
```

**Why this room**: Mini-boss room, end-game for zone.

### Room 12: Secret Glade
```yaml
id: room-10002
vnum: 10002
zone: newbie-forest
name: A Hidden Glade
description: |
  You have discovered a hidden glade nestled between the trees. A
  small pond reflects the sky, and colorful flowers grow wild around
  its edges. This peaceful spot feels magical, almost as if it's
  protected by some unseen force.
sector: field
flags:
  - peaceful
exits:
  west:
    to_room: 10000
    description: A trail leads back to the forest entrance.
  east:
    to_room: 10007
    description: A trail leads toward an ancient oak.
  south:
    to_room: 10009
    description: Berry bushes are visible to the south.
spawns:
  mobs:
    - vnum: 10008  # Fairy (friendly NPC)
      max_count: 1
      respawn_time: 60
```

**Why this room**: Peaceful area, friendly NPC, quest potential.

## NPCs to Create (8 total)

```yaml
# mob-10001.npc.yaml
id: npc-rabbit
vnum: 10001
name: a fluffy rabbit
level: 1
hp: 10
description: A small fluffy rabbit hops around looking for food.
aggressive: false
```

```yaml
# mob-10002.npc.yaml
id: npc-young-wolf
vnum: 10002
name: a young wolf
level: 2
hp: 25
description: A young wolf prowls the forest, hunting for prey.
aggressive: true
```

```yaml
# mob-10003.npc.yaml
id: npc-forest-spider
vnum: 10003
name: a forest spider
level: 3
hp: 40
description: A large spider with hairy legs scuttles across the ground.
aggressive: true
```

```yaml
# mob-10004.npc.yaml
id: npc-small-fish
vnum: 10004
name: a small fish
level: 1
hp: 5
description: A small fish swims lazily in the stream.
aggressive: false
```

```yaml
# mob-10005.npc.yaml
id: npc-tree-spirit
vnum: 10005
name: a tree spirit
level: 4
hp: 60
description: A mystical spirit inhabits the ancient oak tree.
aggressive: false
```

```yaml
# mob-10006.npc.yaml
id: npc-giant-rat
vnum: 10006
name: a giant rat
level: 2
hp: 30
description: A rat the size of a small dog with glowing red eyes.
aggressive: true
```

```yaml
# mob-10007.npc.yaml
id: npc-giant-spider
vnum: 10007
name: a GIANT SPIDER
level: 5
hp: 100
description: A massive spider the size of a horse, the guardian of this lair.
aggressive: true
boss: true
```

```yaml
# mob-10008.npc.yaml
id: npc-fairy
vnum: 10008
name: a tiny fairy
level: 3
hp: 50
description: A delicate fairy with shimmering wings flits about the glade.
aggressive: false
friendly: true
```

## Objects to Create (5 total)

```yaml
# obj-10001.obj.yaml
id: obj-training-sword
vnum: 10001
name: a training sword
type: weapon
description: A simple wooden sword used for training.
weapon_type: slash
damage_dice: 1
damage_size: 4
```

```yaml
# obj-10002.obj.yaml
id: obj-wildflowers
vnum: 10002
name: wildflowers
type: misc
description: A handful of colorful wildflowers.
```

```yaml
# obj-10003.obj.yaml
id: obj-torch
vnum: 10003
name: a torch
type: light
description: A wooden torch that provides light.
duration: 30
```

```yaml
# obj-10004.obj.yaml
id: obj-berries
vnum: 10004
name: some berries
type: food
description: A handful of ripe berries.
nutrition: 10
```

```yaml
# obj-10005.obj.yaml
id: obj-spider-silk
vnum: 10005
name: spider silk
type: misc
description: Strong silk from a giant spider.
value: 50
```

## Zone Features

### Progression Path
1. **Entry** (10000): Safe area
2. **Easy mobs** (10001-10004): Rabbits, fish
3. **Medium mobs** (10003, 10005): Wolves, spiders
4. **Underground** (10008-10011): Cave exploration
5. **Boss fight** (10011): Giant Spider

### Teaching Elements
- ✅ **Peaceful rooms**: Safe areas to rest
- ✅ **Dark rooms**: Need light sources
- ✅ **Water sectors**: Swimming
- ✅ **Indoor sectors**: Caves
- ✅ **Aggressive vs passive mobs**: Combat choice
- ✅ **Boss encounter**: Harder fight
- ✅ **Friendly NPCs**: Not all mobs are hostile

### Level Scaling
- **Level 1**: Rabbits, fish (10 HP)
- **Level 2**: Wolves, rats (25-30 HP)
- **Level 3**: Forest spiders (40 HP)
- **Level 4**: Tree spirit (60 HP)
- **Level 5**: GIANT SPIDER boss (100 HP)

## Implementation Notes

### Recall Point
Room 10000 is the recall point. When players use Word of Recall spell, they teleport here.

### Respawn Times
- **Common mobs** (rabbits, fish): 5 minutes
- **Uncommon mobs** (wolves, spiders): 10 minutes
- **Boss** (giant spider): 30 minutes
- **Rare spawns** (tree spirit): 60 minutes

### Zone Reset
Zone resets every 30 minutes:
- Dead mobs respawn
- Objects respawn
- Doors reset to default state

## File Organization

```
data/zones/newbie-forest/
├── zone-newbie-forest.zone.yaml
├── rooms/
│   ├── room-10000.room.yaml
│   ├── room-10001.room.yaml
│   ├── ... (12 total)
│   └── room-10011.room.yaml
├── mobs/
│   ├── mob-10001.npc.yaml
│   ├── ... (8 total)
│   └── mob-10008.npc.yaml
└── objects/
    ├── obj-10001.obj.yaml
    ├── ... (5 total)
    └── obj-10005.obj.yaml
```

## Why This Zone?

### Perfect for MVP
- ✅ **Small scope**: 12 rooms (manageable)
- ✅ **Complete experience**: Entry to boss fight
- ✅ **Variety**: Forest, cave, water, clearing
- ✅ **Teaching**: Introduces all core mechanics
- ✅ **Self-contained**: Doesn't require other zones

### Based on WarDome
- ✅ WarDome had a newbie forest zone
- ✅ Similar level range (1-5)
- ✅ Familiar to WarDome players

### Expandable
After MVP, can easily add:
- More rooms branching off
- Additional NPCs
- Quests (find herbs, kill boss)
- Connections to other zones

---

**Total Rooms**: 12
**Total NPCs**: 8
**Total Objects**: 5
**Level Range**: 1-5
**Estimated Time**: 4 hours to create all YAML files
**Status**: Ready for implementation
