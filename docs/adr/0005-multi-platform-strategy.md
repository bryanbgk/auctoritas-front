# ADR-0005: Multi-platform strategy (web, mobile, browser extension)

Status: Proposed
Date: 2026-07-09

## Context

`auctoritas-back/doc.md` names **Expo (React Native)** for a future mobile
app and **Plasmo or WXT** for a future browser extension, each presumably
as its own repository (consistent with the no-monorepo decision in
[`auctoritas-back` ADR-0003](../../../auctoritas-back/docs/adr/0003-backend-technology-stack.md)).
Since none of these exist yet, this ADR is about **not painting the web
frontend into a corner** rather than committing to mobile/extension
implementation details today.

## Decision

- Keep **domain/business logic** (API calls via the generated orval
  client, TanStack Query hooks, validation, formatting) in
  framework-agnostic modules where practical, separate from Next.js-
  specific UI components — so a future Expo or Plasmo/WXT repo can
  re-implement the UI layer while reusing the same generated API client and
  query hooks *as a published package*, not by importing this repo
  directly (no monorepo, no cross-repo source imports).
- If/when a mobile or extension repo is created, the API client generation
  step (orval, per [ADR-0003](0003-frontend-technology-stack.md)) is
  duplicated there too — each client repo generates its own client from
  the same published OpenAPI spec, the same way `auctoritas-front` does.
  This keeps every client repo self-contained, at the cost of generating
  the client N times instead of once.
- Do not add React Native or extension-specific tooling to this repo now.
  This ADR is a placeholder decision to be revisited with a real ADR in
  each new repo when mobile/extension work actually starts.

## Alternatives considered

- **Extract a shared `@auctoritas/api-client` npm package now, ahead of
  needing it:** rejected as premature — publishing and versioning a
  package for consumers that don't exist yet adds process overhead without
  current payoff. Revisit once a second client repo (mobile or extension)
  is actually being built, since at that point sharing becomes real, not
  speculative.
- **Monorepo after all, once mobile/extension are added:** rejected for
  the same reasons as
  [`auctoritas-back` ADR-0003](../../../auctoritas-back/docs/adr/0003-backend-technology-stack.md) —
  consistency across client repos matters more than avoiding some
  duplicated codegen config.

## Consequences

- Some duplication is accepted (each client repo runs its own orval
  codegen) in exchange for every repo staying independently deployable and
  buildable.
- Business-logic modules in this repo should avoid deep coupling to
  Next.js-only APIs (e.g. Server Components, Route Handlers) where the
  logic itself isn't web-specific, so extracting a shared package later
  is a mechanical move rather than a rewrite — but this is a soft
  guideline, not a rule to gold-plate for platforms that don't exist yet.
