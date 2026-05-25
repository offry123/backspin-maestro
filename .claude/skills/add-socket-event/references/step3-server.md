# Step 3 — Server handler

## Which file?

- `server/src/socket/roomHandlers.ts` — room/lobby events (create, join, kick, settings, reset)
- `server/src/socket/gameHandlers.ts` — in-game events (place, steal, skip, guess, audio, drag)

## Pattern A: payload + ack (most mutations)

Use `onPayload` when the event has a client-sent payload AND returns an ack result.

```typescript
// Add the schema import at the top of the file:
import { MyActionPayloadSchema } from '@backspin-maestro/shared'

// Inside registerGameHandlers / registerRoomHandlers:
socket.on('my:action', onPayload('my:action', someLimiter, MyActionPayloadSchema, async (data, cb) => {
  const roomCode = getSocketRoomCode(socket)
  if (!roomCode) { cb({ success: false, error: 'not_in_room' }); return }

  const player = await getPlayerBySocketId(socket.id)
  if (!player) { cb({ success: false, error: 'player_not_found' }); return }

  // ... business logic ...

  io.to(roomCode).emit('some:event', ...)
  cb({ success: true })
}) as Parameters<typeof socket.on<'my:action'>>[1])
```

The `as Parameters<typeof socket.on<'my:action'>>[1]` cast is required — Socket.IO's typed `on` resolves per-event and the wrapper erases that.

## Pattern B: ack but no payload

Use `onAck` when the event has no payload but still needs a typed ack result (e.g. `game:start`, `song:skip`, `room:reset`).

```typescript
socket.on('my:action', onAck('my:action', someLimiter, async (cb) => {
  const roomCode = getSocketRoomCode(socket)
  if (!roomCode) { cb({ success: false, error: 'not_in_room' }); return }

  // ... business logic ...

  cb({ success: true })
}) as Parameters<typeof socket.on<'my:action'>>[1])
```

## Pattern C: fire-and-forget (no ack, no wrapper)

Only for events with no abuse vector and no result needed (audio sync, drag position).

```typescript
socket.on('my:action', (payload) => {
  const data = parsePayload(MyActionPayloadSchema, payload)
  if (!data) return
  const roomCode = getSocketRoomCode(socket)
  if (roomCode) socket.to(roomCode).emit('my:event', data.field)
})
```

## Guard order

Always check in this order to give the most specific error:

```typescript
const roomCode = getSocketRoomCode(socket)
if (!roomCode) { cb({ success: false, error: 'not_in_room' }); return }

const player = await getPlayerBySocketId(socket.id)
if (!player) { cb({ success: false, error: 'player_not_found' }); return }

const gameState = await getGameState(roomCode)
if (!gameState) { cb({ success: false, error: 'game_not_found' }); return }

if (gameState.phase !== 'song_phase') { cb({ success: false, error: 'wrong_phase' }); return }
if (player.id !== gameState.currentPlayerId) { cb({ success: false, error: 'not_your_turn' }); return }
```

## Conductor-only actions

For host-only mutations, use `requireConductor` instead of the manual player lookup:

```typescript
const auth = await requireConductor(socket.id)
if (!auth.ok) { cb({ success: false, error: auth.error }); return }
// auth.player, auth.roomCode are available
```

## Metrics

If the event represents a meaningful action, increment a counter in `server/src/lib/metrics.ts`:

```typescript
import { myActionCounter } from '../lib/metrics.js'
// after successful execution:
myActionCounter.inc({ result: 'success' })
```
