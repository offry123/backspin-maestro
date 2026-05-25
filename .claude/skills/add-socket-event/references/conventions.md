# Conventions

## Event naming

Format: `noun:verb` — noun is the entity, verb is what happened (past tense for server→client, imperative for client→server).

```
server→client (past/state):   player:joined  song:new  steal:result  game:reset
client→server (imperative):   card:place  room:create  steal:attempt  song:skip
```

Multi-word nouns use camelCase on the right: `room:settingsUpdated`, `player:disconnected`.

## Rate limiters

Import from `server/src/lib/rateLimit.ts`. Pick based on action type:

| Limiter | Use for |
|---|---|
| `roomLimiter` | Room/lobby mutations (create, join, reset, kick, settings) |
| `placeLimiter` | Card placement |
| `stealLimiter` | Steal actions |
| `skipLimiter` | Song skip |
| `guessLimiter` | Song guess |

Pass `null` for the limiter argument to `onPayload`/`onAck` if the event is fire-and-forget with no abuse vector (e.g. `room:rejoin`, `audio:play`, `drag:move`).

## Error string format

snake_case, specific enough to act on. Standard set:

```
not_in_room         player_not_found      game_not_found
wrong_phase         not_your_turn         rate_limited
invalid_payload     not_host              server_error
insufficient_tokens not_conductor         room_not_found
```

Always include `server_error` as the final fallback in every Result union — the `onPayload`/`onAck` wrapper emits it automatically on throw, but the type must allow it.

## Broadcast vs single-socket

```typescript
io.to(roomCode).emit(...)        // everyone in room including sender
socket.to(roomCode).emit(...)    // everyone in room EXCEPT sender
socket.emit(...)                 // only this socket
```

Use `io.to(roomCode)` for game state changes that everyone needs to see. Use `socket.to(roomCode)` for "I did something, tell the others" (audio sync, drag position).
