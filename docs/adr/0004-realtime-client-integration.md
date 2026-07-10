# ADR-0004: Realtime client integration

Status: Proposed
Date: 2026-07-09

> Mirrors [`auctoritas-back` ADR-0006](../../../auctoritas-back/docs/adr/0006-realtime-communication.md),
> which makes the transport decision (Socket.io over Supabase Realtime).
> This ADR covers only the client-side integration.

## Context

The kanban/calendar boards need near-instant updates across users viewing
the same board. The backend has decided on a NestJS Socket.io gateway with
a Redis adapter, authenticated with the same JWT as the REST API.

## Decision

- Connect via `socket.io-client`, authenticating the socket handshake with
  the current access token (same token used for REST calls, see
  [front ADR-0003](0003-frontend-technology-stack.md)).
- On mounting a board view, `join` the `board:<id>` room; on unmount,
  leave it. Reconnect logic re-joins the room and **re-fetches the board's
  current state via REST** (through the orval client) to reconcile any
  events missed while disconnected, rather than trusting the socket stream
  alone to be complete.
- Incoming board events update the **TanStack Query cache** directly
  (`queryClient.setQueryData`) rather than triggering a full refetch per
  event, to keep the UI responsive under frequent updates.
- Optimistic local updates (drag-and-drop, edits) apply immediately in the
  UI, then reconcile against the server broadcast; conflicting concurrent
  edits use last-write-wins per
  [back ADR-0006](../../../auctoritas-back/docs/adr/0006-realtime-communication.md) —
  the frontend does not attempt client-side conflict resolution beyond
  showing the latest state.
- Finance views do not need a socket connection for the MVP (realtime is
  task/board-only, per the backend ADR).

## Alternatives considered

See [`auctoritas-back` ADR-0006](../../../auctoritas-back/docs/adr/0006-realtime-communication.md#alternatives-considered)
for the transport-level alternatives (Supabase Realtime, polling, SSE) —
those tradeoffs are decided at the backend level and not re-litigated here.

## Consequences

- The frontend takes a dependency on `socket.io-client` in addition to the
  orval-generated REST client — two distinct data-access patterns to
  maintain (request/response vs. event stream).
- If the backend later switches transport (e.g. to Supabase Realtime, per
  the "revisit" note in the backend ADR), this ADR must be revisited in
  lockstep — it is not an independent frontend choice.
