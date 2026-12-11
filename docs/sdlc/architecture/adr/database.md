<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Listed as the only database option and provisioned as part of the standard setup; it is wired to the backend but holds no note data because notes live only in the browser (NFR-001, US-008).

## Consequences

Provisioned-but-unused for note data keeps the setup consistent with the standard footprint while matching the local-and-private design. Smallest single-AZ instance keeps it free-to-run.
<!-- sdlc:auto:end adr -->