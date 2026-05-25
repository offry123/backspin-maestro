# Step 1 — shared/src/schemas.ts

## Available building blocks

These are already defined at the top of `schemas.ts` — reuse them:

```typescript
const trimmedNonEmpty = (max: number)  // z.string().trim().min(1).max(max)
const RoomCodeSchema                   // 6-char uppercase alphanumeric
const PlayerIdSchema                   // z.string().uuid()
const PositionSchema                   // z.number().int().min(0)
const AvatarSchema                     // z.string().max(200).optional()
```

## Adding a schema

```typescript
// At the bottom of schemas.ts, after the existing exports:
export const MyActionPayloadSchema = z.object({
  targetPlayerId: PlayerIdSchema,
  message: trimmedNonEmpty(200),
  count: z.number().int().min(1).max(10),
})
```

Naming rules:
- PascalCase event name + `PayloadSchema`
- Must be `export` — the server imports it directly for validation
- No default values — Zod coercion is done in `.preprocess()` if needed (see `DecadeFilterSchema` for the pattern)

## When to skip this step

- Server→client events with no payload: `'audio:pause': () => void` — no schema needed
- Server→client events with only primitives: `'player:kicked': (playerId: string) => void` — no schema needed
- The payload type is defined inline in `events.ts` instead
