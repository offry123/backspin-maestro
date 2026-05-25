# Step 2 — shared/src/events.ts

## 2a. Import schema and derive type

Add near the top of `events.ts` with the existing imports:

```typescript
import { MyActionPayloadSchema } from './schemas.js'

export type MyActionPayload = z.infer<typeof MyActionPayloadSchema>
```

## 2b. Define Result type (client→server with ack only)

**Simple case** — just success/failure with an error union (use `AckResult`):

```typescript
export type MyActionResult = AckResult<
  | 'rate_limited' | 'not_in_room' | 'player_not_found'
  | 'wrong_phase' | 'server_error'
>
```

**Complex case** — success carries data:

```typescript
export type MyActionResult =
  | { success: true; newTotal: number; updatedPlayerId: string }
  | { success: false; error: 'rate_limited' | 'not_in_room' | 'server_error' }
```

Always include `server_error` as a possible error — the `onPayload`/`onAck` wrapper emits it automatically on throw and the type must allow it.

## 2c. Add to the event interface

### Server→client event

```typescript
export interface ServerToClientEvents {
  // existing events ...
  'my:event': (payload: MyEventPayload) => void
  // or with primitives (no separate type needed):
  'my:event': (playerId: string, newTotal: number) => void
}
```

### Client→server with ack

```typescript
export interface ClientToServerEvents {
  // existing events ...
  'my:action': (payload: MyActionPayload, cb: (result: MyActionResult) => void) => void
}
```

### Client→server fire-and-forget (no ack)

```typescript
export interface ClientToServerEvents {
  // existing events ...
  'my:action': (payload: MyActionPayload) => void
}
```

## Existing payload interfaces in events.ts (for reference)

Complex server→client payloads that can't be primitives are defined as interfaces in `events.ts` rather than derived from schemas:

```typescript
// Example — PlacementResultPayload (server pushes this, no schema needed):
export interface PlacementResultPayload {
  playerId: string
  correct: boolean
  song: Song
  correctPosition: number
}
```

Use this pattern for server→client payloads that the server constructs from multiple sources (not validated from client input).
