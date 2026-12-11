<!-- sdlc:auto:start adr -->
# ADR-0002: Use Spring Boot 4.1 for Backend

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- Spring Boot 4.1
- Quarkus
- Micronaut

## Decision Outcome

Chosen option: Spring Boot 4.1, because Provisioned by the standard setup to provide the platform's backend host; in this design it only exposes a health endpoint because note data is local to the browser by the product owner's choice.

## Consequences

The service carries no note responsibility, so it stays a minimal single instance. No auth or persistence logic is implemented since accounts and server storage are out of scope.
<!-- sdlc:auto:end adr -->