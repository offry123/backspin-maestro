---
name: add-socket-event
description: Add a Socket.IO event end-to-end across all 4 required files. Skipping any step produces a silent runtime failure.
metadata:
  author: backspin-maestro
  version: 1.0.0
---

# Add a Socket.IO event

## Step 0 — Gather before writing anything

Ask (or infer from context) before touching any file:

| Question | Why it matters |
|---|---|
| Event name | Must follow `noun:verb` convention — see `references/conventions.md` |
| Direction | client→server, server→client, or both |
| Payload shape | Determines schema fields |
| Ack needed? | client→server mutations should always have a typed ack callback |

---

## Step 1 — `shared/src/schemas.ts`

Add a Zod schema for the payload. See `references/step1-shared.md` for the exact pattern and available building blocks.

- Name it `{EventName}PayloadSchema` (PascalCase event name + PayloadSchema)
- Export it
- Skip this step if the event carries no payload (e.g. a no-arg server→client event)

---

## Step 2 — `shared/src/events.ts`

Two things happen here. See `references/step2-events.md` for patterns.

1. Import the new schema and derive + export the TypeScript type:
   `export type XxxPayload = z.infer<typeof XxxPayloadSchema>`

2. If client→server with ack: define the Result type (`AckResult<...>` or a custom union)

3. Add the typed signature to the correct interface:
   - `ServerToClientEvents` — server pushes to client
   - `ClientToServerEvents` — client sends to server

---

## Step 3 — Server handler

Register the handler in the right file. See `references/step3-server.md` for `onPayload` vs `onAck` patterns and the cast required by Socket.IO's typed `on`.

- Room/lobby events → `server/src/socket/roomHandlers.ts`
- In-game events → `server/src/socket/gameHandlers.ts`
- Import the new schema from `@backspin-maestro/shared`

---

## Step 4 — `client/src/hooks/useSocket.ts`

Add an entry to the `handlers` object (the declarative map starting at line 89). See `references/step4-client.md`.

- The cleanup loop at line 280–291 automatically calls `socket.off` for every key in `handlers` — you get cleanup for free
- Never add a bare `socket.on(...)` call outside the `handlers` map

---

## Checklist before finishing

- [ ] Schema exported from `shared/src/schemas.ts`
- [ ] TypeScript type derived via `z.infer` in `shared/src/events.ts`
- [ ] Event signature added to the correct interface in `events.ts`
- [ ] Result type defined (if ack)
- [ ] Server handler uses `onPayload` or `onAck` wrapper (never raw try/catch)
- [ ] Handler registered in the correct `*Handlers.ts` file
- [ ] Client listener added to the `handlers` object in `useSocket.ts`
- [ ] `pnpm --filter @backspin-maestro/server build` passes (type-checks the shared package)

## Reference files

- `references/conventions.md` — naming rules, rate limiters, error string format
- `references/step1-shared.md` — schemas.ts patterns and building blocks
- `references/step2-events.md` — events.ts type patterns
- `references/step3-server.md` — server handler patterns
- `references/step4-client.md` — useSocket.ts wiring pattern
