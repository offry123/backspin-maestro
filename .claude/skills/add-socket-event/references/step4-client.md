# Step 4 — client/src/hooks/useSocket.ts

## Where to add

The `handlers` object starts at line 89. Add your event as a new key. **Never** add a bare `socket.on(...)` call outside this object — the cleanup loop at lines 280–291 automatically calls `socket.off` for every key in `handlers`.

```typescript
const handlers: Partial<ServerToClientEvents> = {
  // ... existing handlers ...

  'my:event': (arg1, arg2) => {
    const store = useGameStore.getState()
    store.setSomething(arg1)
  },
}
```

## Patterns

### Simple store update

```typescript
'tokens:updated': (playerId, newTotal) => {
  const store = useGameStore.getState()
  store.setPlayers(store.players.map((p) =>
    p.id === playerId ? { ...p, tokens: newTotal } : p
  ))
},
```

### Multiple store mutations + navigation

```typescript
'game:reset': (players) => {
  useGameStore.getState().resetGame(players)
  navigate('/lobby')
},
```

### Sound effect + store update

```typescript
'game:over': (winnerId, players) => {
  const store = useGameStore.getState()
  store.setPlayers(players)
  store.setGameOver(winnerId)
  sfx.win()
  navigate('/over')
},
```

### Conditional on own playerId

```typescript
'player:kicked': (kickedId) => {
  const store = useGameStore.getState()
  if (kickedId === store.playerId) {
    store.leaveRoom()
    navigate('/')
  } else {
    store.removePlayer(kickedId)
  }
},
```

## Emitting from the client (client→server)

Client-to-server emissions happen in component/page code, not in `useSocket.ts`. Import `socket` directly:

```typescript
import socket from '../socket'

// fire-and-forget:
socket.emit('my:action', { field: value })

// with ack:
socket.emit('my:action', { field: value }, (result) => {
  if (!result.success) {
    console.error(result.error)
    return
  }
  // handle success
})
```

## The navigate closure

`navigate` inside `useSocket.ts` is the ref-wrapped version (`navigateRef.current`) so it's always fresh. It's captured in the `useEffect` body as `const navigate = (to: string) => navigateRef.current(to)`. Use this local alias, not the outer `navigate` from `useNavigate`.
