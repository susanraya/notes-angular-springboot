<!-- sdlc:auto:start adr -->
# ADR-0001: Use Angular 22 for Frontend

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- Angular 22
- React
- Vue

## Decision Outcome

Chosen option: Angular 22, because Delivers the whole product as a responsive SPA that performs all note CRUD, flat-list ordering, first-line preview and in-memory search directly against browser localStorage, satisfying the local-only, responsive requirements (US-008, US-009) with no backend dependency.

## Consequences

All logic runs client-side, so clearing browser data loses notes (accepted risk NFR-003). Angular's built-in reactive forms, routing and responsive CSS cover every story without extra UI libraries.
<!-- sdlc:auto:end adr -->