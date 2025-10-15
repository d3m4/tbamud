# WarDome MVP: Admin Website Specification

## Overview

A web-based admin panel for editing MUD content without in-game OLC. Built with **Hono** (backend API) and **React** (frontend UI).

**Why build this first**: Creating content via web forms is 10x faster than editing YAML files manually.

## Technology Stack

### Backend (Hono on Bun)
- **Hono**: Fast web framework
- **Bun**: Runtime
- **js-yaml**: YAML parsing
- **Zod**: Validation (shared with game)

### Frontend (React + Vite)
- **React 18**: UI library
- **Vite**: Build tool
- **Tailwind CSS**: Styling
- **React Hook Form**: Form handling
- **React Query**: API state management

## Architecture

```
admin/
├── server/
│   ├── index.ts              # Hono app
│   ├── routes/
│   │   ├── races.ts          # Race CRUD
│   │   ├── spells.ts         # Spell CRUD
│   │   ├── skills.ts         # Skill CRUD
│   │   └── rooms.ts          # Room CRUD
│   └── utils/
│       ├── yaml.ts           # YAML read/write
│       └── validate.ts       # Zod validation
│
└── ui/
    ├── src/
    │   ├── App.tsx
    │   ├── pages/
    │   │   ├── RaceEditor.tsx
    │   │   ├── SpellEditor.tsx
    │   │   ├── SkillEditor.tsx
    │   │   └── RoomEditor.tsx
    │   ├── components/
    │   │   ├── RaceForm.tsx
    │   │   ├── SpellForm.tsx
    │   │   └── ...
    │   └── api/
    │       └── client.ts     # API calls
    └── vite.config.ts
```

## API Endpoints

### Races

```typescript
// GET /api/races - List all races
// Response: RaceDefinition[]

// GET /api/races/:id - Get single race
// Response: RaceDefinition

// POST /api/races/:id - Create/update race
// Request: RaceDefinition
// Response: { success: boolean, errors?: string[] }

// DELETE /api/races/:id - Delete race
// Response: { success: boolean }
```

### Spells

```typescript
// GET /api/spells - List all spells
// GET /api/spells/:id - Get single spell
// POST /api/spells/:id - Create/update spell
// DELETE /api/spells/:id - Delete spell
```

### Skills

```typescript
// GET /api/skills - List all skills
// GET /api/skills/:id - Get single skill
// POST /api/skills/:id - Create/update skill
// DELETE /api/skills/:id - Delete skill
```

### Rooms

```typescript
// GET /api/rooms - List all rooms
// GET /api/rooms/:vnum - Get single room
// POST /api/rooms/:vnum - Create/update room
// DELETE /api/rooms/:vnum - Delete room
```

## Backend Implementation

### Hono Server

```typescript
// admin/server/index.ts
import { Hono } from 'hono';
import { serveStatic } from 'hono/bun';
import { cors } from 'hono/cors';
import raceRoutes from './routes/races';
import spellRoutes from './routes/spells';

const app = new Hono();

// CORS for local development
app.use('/*', cors());

// API routes
app.route('/api/races', raceRoutes);
app.route('/api/spells', spellRoutes);
app.route('/api/skills', skillRoutes);
app.route('/api/rooms', roomRoutes);

// Serve React app
app.get('/*', serveStatic({ root: './ui/dist' }));

export default app;
```

### Race Routes

```typescript
// admin/server/routes/races.ts
import { Hono } from 'hono';
import { readYAML, writeYAML } from '../utils/yaml';
import { RaceSchema } from '../../../src/systems/race/race-schemas';

const races = new Hono();

// List all races
races.get('/', async (c) => {
  const files = await Bun.file('data/races').glob('*.race.yaml');
  const races = await Promise.all(
    files.map(f => readYAML(f))
  );
  return c.json(races);
});

// Get single race
races.get('/:id', async (c) => {
  const id = c.req.param('id');
  const race = await readYAML(`data/races/${id}.race.yaml`);
  return c.json(race);
});

// Create/update race
races.post('/:id', async (c) => {
  const id = c.req.param('id');
  const data = await c.req.json();

  // Validate with Zod
  const result = RaceSchema.safeParse(data);
  if (!result.success) {
    return c.json({
      success: false,
      errors: result.error.errors
    }, 400);
  }

  // Write YAML
  await writeYAML(`data/races/${id}.race.yaml`, result.data);

  return c.json({ success: true });
});

// Delete race
races.delete('/:id', async (c) => {
  const id = c.req.param('id');
  await Bun.file(`data/races/${id}.race.yaml`).unlink();
  return c.json({ success: true });
});

export default races;
```

### YAML Utilities

```typescript
// admin/server/utils/yaml.ts
import YAML from 'js-yaml';

export async function readYAML(path: string): Promise<any> {
  const file = Bun.file(path);
  const text = await file.text();
  return YAML.load(text);
}

export async function writeYAML(path: string, data: any): Promise<void> {
  const yaml = YAML.dump(data, {
    indent: 2,
    lineWidth: 80,
    noRefs: true,
  });
  await Bun.write(path, yaml);
}
```

## Frontend Implementation

### Race Editor Page

```typescript
// admin/ui/src/pages/RaceEditor.tsx
import { useState, useEffect } from 'react';
import { useQuery, useMutation } from '@tanstack/react-query';
import { getRaces, saveRace } from '../api/client';
import RaceForm from '../components/RaceForm';

export default function RaceEditor() {
  const [selectedRace, setSelectedRace] = useState<string | null>(null);

  // Fetch all races
  const { data: races, isLoading } = useQuery({
    queryKey: ['races'],
    queryFn: getRaces,
  });

  // Save mutation
  const saveMutation = useMutation({
    mutationFn: saveRace,
    onSuccess: () => {
      alert('Race saved!');
    },
  });

  if (isLoading) return <div>Loading...</div>;

  return (
    <div className="flex h-screen">
      {/* Race list sidebar */}
      <div className="w-64 bg-gray-100 p-4">
        <h2 className="text-xl font-bold mb-4">Races</h2>
        <ul>
          {races?.map(race => (
            <li
              key={race.id}
              onClick={() => setSelectedRace(race.id)}
              className="cursor-pointer hover:bg-gray-200 p-2"
            >
              {race.name}
            </li>
          ))}
        </ul>
        <button
          onClick={() => setSelectedRace('new')}
          className="mt-4 w-full bg-blue-500 text-white p-2"
        >
          New Race
        </button>
      </div>

      {/* Race form */}
      <div className="flex-1 p-8">
        {selectedRace && (
          <RaceForm
            raceId={selectedRace}
            onSave={(data) => saveMutation.mutate(data)}
          />
        )}
      </div>
    </div>
  );
}
```

### Race Form Component

```typescript
// admin/ui/src/components/RaceForm.tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { RaceSchema } from '../../../src/systems/race/race-schemas';

export default function RaceForm({ raceId, onSave }) {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(RaceSchema),
  });

  return (
    <form onSubmit={handleSubmit(onSave)} className="space-y-4">
      <div>
        <label className="block font-bold">ID</label>
        <input
          {...register('id')}
          className="border p-2 w-full"
          placeholder="race-human"
        />
        {errors.id && <p className="text-red-500">{errors.id.message}</p>}
      </div>

      <div>
        <label className="block font-bold">Name</label>
        <input
          {...register('name')}
          className="border p-2 w-full"
          placeholder="Human"
        />
        {errors.name && <p className="text-red-500">{errors.name.message}</p>}
      </div>

      <div>
        <label className="block font-bold">Abbreviation</label>
        <input
          {...register('abbr')}
          className="border p-2 w-16"
          placeholder="Hum"
          maxLength={3}
        />
        {errors.abbr && <p className="text-red-500">{errors.abbr.message}</p>}
      </div>

      <div className="grid grid-cols-3 gap-4">
        <div>
          <label className="block font-bold">STR</label>
          <input
            type="number"
            {...register('stats.strength', { valueAsNumber: true })}
            className="border p-2 w-full"
          />
        </div>
        <div>
          <label className="block font-bold">DEX</label>
          <input
            type="number"
            {...register('stats.dexterity', { valueAsNumber: true })}
            className="border p-2 w-full"
          />
        </div>
        <div>
          <label className="block font-bold">CON</label>
          <input
            type="number"
            {...register('stats.constitution', { valueAsNumber: true })}
            className="border p-2 w-full"
          />
        </div>
        <div>
          <label className="block font-bold">INT</label>
          <input
            type="number"
            {...register('stats.intelligence', { valueAsNumber: true })}
            className="border p-2 w-full"
          />
        </div>
        <div>
          <label className="block font-bold">WIS</label>
          <input
            type="number"
            {...register('stats.wisdom', { valueAsNumber: true })}
            className="border p-2 w-full"
          />
        </div>
        <div>
          <label className="block font-bold">CHA</label>
          <input
            type="number"
            {...register('stats.charisma', { valueAsNumber: true })}
            className="border p-2 w-full"
          />
        </div>
      </div>

      <div>
        <label className="block font-bold">Description</label>
        <textarea
          {...register('description')}
          className="border p-2 w-full h-32"
          placeholder="Race description..."
        />
      </div>

      <button
        type="submit"
        className="bg-blue-500 text-white px-6 py-2 rounded"
      >
        Save Race
      </button>
    </form>
  );
}
```

## Features

### Validation
- ✅ Real-time form validation using Zod
- ✅ Shows errors before saving
- ✅ Prevents invalid data

### File Watching
- ✅ Detects external YAML changes
- ✅ Auto-reloads in admin UI
- ✅ Warns on conflicts

### Hot Reload Integration
- ✅ Game server watches YAML files
- ✅ Changes in admin UI → YAML save → game reloads
- ✅ Instant feedback

## Room Editor (Bonus)

Visual map editor for zones:

```typescript
// admin/ui/src/pages/RoomEditor.tsx
export default function RoomEditor() {
  return (
    <div className="flex">
      {/* Canvas for visual map */}
      <div className="flex-1 bg-gray-900 p-4">
        <canvas id="room-map" width="800" height="600" />
      </div>

      {/* Room properties sidebar */}
      <div className="w-80 bg-white p-4">
        <h3>Room Properties</h3>
        {/* Room form fields */}
      </div>
    </div>
  );
}
```

Visual features:
- Drag to create rooms
- Click to edit room
- Drag between rooms to create exits
- See entire zone layout

## Development Workflow

### Start Admin Server

```bash
cd admin/server
bun run index.ts
# Runs on http://localhost:3000/api
```

### Start Admin UI

```bash
cd admin/ui
bun run dev
# Runs on http://localhost:5173
# Proxies API to localhost:3000
```

### Build for Production

```bash
cd admin/ui
bun run build
# Builds to admin/ui/dist

cd admin/server
bun run index.ts
# Serves API + static files on port 3000
```

## Security Considerations (MVP)

For MVP, admin website runs **locally only**:
- No authentication (localhost only)
- No HTTPS (not exposed to internet)
- Direct file access (no permissions)

**After MVP**, add:
- Password protection
- HTTPS
- User roles (admin, builder, viewer)
- Audit log

## Benefits

### vs Manual YAML Editing
- ✅ **10x faster**: Forms vs text editing
- ✅ **No syntax errors**: Validation prevents mistakes
- ✅ **Visual**: See data structure clearly
- ✅ **Accessible**: Non-technical users can edit

### vs In-Game OLC
- ✅ **Better UX**: Real forms, not command-line
- ✅ **Simultaneous editing**: Multiple builders
- ✅ **Version control**: Git tracks all changes
- ✅ **Easy backup**: Just copy YAML files

## Estimated Time

- Backend API: 3 hours
- Race editor UI: 2 hours
- Spell editor UI: 2 hours
- Skill editor UI: 2 hours
- Room editor UI: 3 hours (bonus)

**Total**: 8-12 hours (Day 1-2 of MVP timeline)

---

**Priority**: HIGH - Build this FIRST
**Complexity**: Medium
**Payoff**: HUGE - Makes all content creation easier
**Status**: Ready for implementation
