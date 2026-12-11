# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

Single-user, local-only notes web app: Angular 22 SPA holds all note data in browser localStorage, with no login, sync or backup. Spring Boot, PostgreSQL and AWS are part of the standard platform setup but intentionally carry no note data.

Approved architecture, version 1. The SPA delivers create/read/edit/delete, a flat list ordered newest-edited-first, first-line previews, and client-side text search entirely in-browser with no round-trip. The Spring Boot 4.1 backend and PostgreSQL 16 database are provisioned by the standard setup per product owner's explicit design choice: hosting serves only the static SPA, the API is a minimal health/placeholder service, and PostgreSQL sits unused by the notes feature. SPA and API are served from two separate origins per the platform deploy model.

**Related:** US-001, US-002, US-003, US-004, US-005, US-006, US-007, US-008, US-009, US-010

### ARCH-COMP-SPA · approved · source: architecture:components:spa

Angular 22 SPA is the entire notes product: all CRUD, listing, preview, search and timestamping happen in the browser against localStorage, with no server dependency for note data.

Component 'spa' (Angular Notes SPA, Angular 22). Delivers create/read/edit/delete notes, a flat list ordered by last-edited newest-first, first-line preview, client-side text filtering, and automatic last-edited timestamps. Persists all notes to the browser's localStorage only — no server call is made for note data.

**Related:** US-001, US-002, US-003, US-004, US-005, US-006, US-007, US-008, US-009, US-010

### ARCH-COMP-API · approved · source: architecture:components:api

Spring Boot 4.1 service is provisioned by the standard platform setup to supply a backend host but intentionally performs no note-related work, exposing only a health/readiness endpoint.

Component 'api' (Spring Boot Service, Spring Boot 4.1). Provisioned by the standard setup to give the platform a backend host. Serves a health/readiness endpoint only; it stores no note data because notes are local to the browser by design.

**Related:** US-008

### ARCH-COMP-DB · approved · source: architecture:components:db

PostgreSQL 16 is provisioned and wired to the Spring Boot service as part of the standard setup, but by product-owner design it holds no note data and remains unused by the notes feature.

Component 'db' (PostgreSQL Database, PostgreSQL 16). Provisioned as part of the standard setup and wired to the Spring Boot service. By the product owner's design it holds no note data and sits unused by the notes, which live only in the browser.

**Related:** US-008

### ARCH-CP-CREATE · approved · source: architecture:critical_paths:create_and_save

Creating a note types plain text and saves it directly to localStorage with an automatic last-edited timestamp; any pasted rich content is reduced to plain text before storage.

Critical path: Create and save a note locally. User creates a note, types plain text, and the SPA saves it to localStorage with an automatic last-edited timestamp. Any pasted rich formatting/images/markdown is reduced to plain text before storage.

**Related:** US-001, US-002

### ARCH-CP-LIST-SEARCH · approved · source: architecture:critical_paths:list_preview_search

The SPA loads all notes from localStorage, orders them newest-edited-first with first-line previews, and filters the list in-memory as the user types, preserving order.

Critical path: List, preview and search notes. SPA loads notes from localStorage, orders by last-edited newest-first, shows first-line previews, and filters the list in-memory as the user types in the search box while preserving order.

**Related:** US-003, US-006, US-007

### ARCH-CP-EDIT-DELETE · approved · source: architecture:critical_paths:edit_reorder_delete

Editing a note updates its body and timestamp and moves it to the top of the list; deleting removes it from storage and the list while preserving remaining order.

Critical path: Edit, reorder and delete. Editing a note updates its body and last-edited timestamp, moving it to the top; deleting removes it from localStorage and from the list while remaining notes keep their order.

**Related:** US-004, US-005

### ARCH-EP-HEALTH · approved · source: architecture:endpoints:health

The only defined API endpoint is a liveness/readiness health probe; it is never called as part of any note operation, since all note CRUD and search happen client-side.

GET /health - Liveness/readiness probe for the provisioned Spring Boot service. The notes app does not call this for any note operation; all note CRUD and search happen in the browser.

### ARCH-DEPLOY-SPA · approved · source: architecture:deployment_nodes:spa_hosting

The Angular SPA build is hosted as a static site on AWS S3 behind CloudFront — the only hosting the product functionally needs since note data stays on-device.

Deployment node: Angular SPA Hosting — AWS S3 static website behind CloudFront, serving static assets (Angular 22 build).

**Related:** US-008

### ARCH-DEPLOY-API · approved · source: architecture:deployment_nodes:api_hosting

The Spring Boot service runs on a single-instance AWS Elastic Beanstalk environment as part of the standard platform setup, exposing only the health endpoint.

Deployment node: Spring Boot Service — AWS Elastic Beanstalk (single instance), Java 21 / Spring Boot 4.1.

### ARCH-DEPLOY-DB · approved · source: architecture:deployment_nodes:db_hosting

A single-AZ, smallest-instance AWS RDS PostgreSQL 16 database is provisioned as part of the standard setup but remains unused by the notes feature.

Deployment node: PostgreSQL Database — AWS RDS for PostgreSQL 16 (single-AZ, smallest instance), PostgreSQL 16.

### ARCH-TECH-FRONTEND · approved · source: architecture:technology_decisions:frontend

Angular 22 was chosen over React and Vue to deliver the entire product as a responsive SPA performing all note operations directly against browser localStorage, with no backend dependency.

Frontend decision: Angular 22 (alternatives considered: React, Vue). Delivers the whole product as a responsive SPA that performs all note CRUD, flat-list ordering, first-line preview and in-memory search directly against browser localStorage, satisfying the local-only, responsive requirements (US-008, US-009) with no backend dependency.

**Related:** US-008, US-009

### ARCH-TECH-BACKEND · approved · source: architecture:technology_decisions:backend

Spring Boot 4.1 was chosen over Quarkus and Micronaut as the standard-setup backend host, but in this design it only exposes a health endpoint since note data is local to the browser by product-owner choice.

Backend decision: Spring Boot 4.1 (alternatives considered: Quarkus, Micronaut). Provisioned by the standard setup to provide the platform's backend host; in this design it only exposes a health endpoint because note data is local to the browser by the product owner's choice.

### ARCH-TECH-DATABASE · approved · source: architecture:technology_decisions:database

PostgreSQL 16 was the only database option listed and is provisioned as part of the standard setup; it is wired to the backend but holds no note data, which per the input also traces to NFR-001 (not in the known requirement key list provided).

Database decision: PostgreSQL 16 (alternatives considered: MySQL, SQLite). Listed as the only database option and provisioned as part of the standard setup; it is wired to the backend but holds no note data because notes live only in the browser. Input cites NFR-001 and US-008 as the motivating requirements; NFR-001 was not included in the known requirement keys supplied for this phase, so it is noted here rather than linked.

**Related:** US-008

### ARCH-TECH-CLOUD · approved · source: architecture:technology_decisions:cloud

AWS was chosen over Azure and GCP solely to host the static Angular SPA (S3/CloudFront), which is the only hosting the product actually needs since all note data stays on the device.

Cloud decision: AWS (alternatives considered: Azure, GCP). Hosts the static Angular SPA (S3/CloudFront) so the browser can load it, which is the only hosting the product actually needs since all note data stays on the device (US-008).

**Related:** US-008
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| spa | Angular Notes SPA | Angular 22 | Delivers the entire notes experience in the browser: create/read/edit/delete notes, flat list ordered by last-edited newest-first, first-line preview, client-side text filtering and automatic last-edited timestamps. Persists all notes to the browser's localStorage only — no server call for note data. | — |
| api | Spring Boot Service | Spring Boot 4.1 | Provisioned by the standard setup to give the platform a backend host. Serves a health/readiness endpoint only; it stores no note data because notes are local to the browser by design. | db |
| db | PostgreSQL Database | PostgreSQL 16 | Provisioned as part of the standard setup and wired to the Spring Boot service. By the product owner's design it holds no note data and sits unused by the notes, which live only in the browser. | — |

```mermaid
graph TD
  c_spa["Angular Notes SPA"]
  c_api["Spring Boot Service"]
  c_db["PostgreSQL Database"]
  c_api --> c_db
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Create and save a note locally

User creates a note, types plain text, and the SPA saves it to localStorage with an automatic last-edited timestamp. Any pasted rich formatting/images/markdown is reduced to plain text before storage.

- **Components:** spa
- **Modules:** NotesStore (localStorage service), NoteEditorComponent, PlainTextSanitizer
- **Key functions:** createNote(), saveNote(id, body), toPlainText(input), touchLastEdited(id)

```mermaid
sequenceDiagram
  participant U as User
  participant E as NoteEditorComponent
  participant S as NotesStore
  participant L as localStorage
  U->>E: Type plain text body
  E->>E: toPlainText strips formatting
  U->>E: Save
  E->>S: saveNote(id, body)
  S->>S: touchLastEdited sets timestamp
  S->>L: write notes JSON
  S-->>E: saved note
  E-->>U: Note appears at top of list
```

### List, preview and search notes

SPA loads notes from localStorage, orders by last-edited newest-first, shows first-line previews, and filters the list in-memory as the user types in the search box while preserving order.

- **Components:** spa
- **Modules:** NotesStore (localStorage service), NotesListComponent, SearchFilter
- **Key functions:** loadNotes(), sortByLastEditedDesc(notes), firstLinePreview(body), filterByText(notes, query)

```mermaid
sequenceDiagram
  participant U as User
  participant List as NotesListComponent
  participant S as NotesStore
  participant L as localStorage
  List->>S: loadNotes()
  S->>L: read notes JSON
  L-->>S: notes array
  S->>S: sortByLastEditedDesc
  S-->>List: ordered notes
  List->>List: firstLinePreview per note
  U->>List: Type search text
  List->>List: filterByText keeps order
  List-->>U: Matching notes or no-matches message
```

### Edit, reorder and delete

Editing a note updates its body and last-edited timestamp, moving it to the top; deleting removes it from localStorage and from the list while remaining notes keep their order.

- **Components:** spa
- **Modules:** NotesStore (localStorage service), NoteEditorComponent, NotesListComponent
- **Key functions:** saveNote(id, body), touchLastEdited(id), deleteNote(id), sortByLastEditedDesc(notes)

```mermaid
sequenceDiagram
  participant U as User
  participant E as NoteEditorComponent
  participant S as NotesStore
  participant L as localStorage
  U->>E: Edit and save
  E->>S: saveNote(id, body)
  S->>S: touchLastEdited updates time
  S->>L: write notes JSON
  S-->>E: note moves to top
  U->>S: deleteNote(id)
  S->>L: remove note and write
  S-->>U: Note gone, order preserved
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Angular SPA Hosting | AWS S3 static website behind CloudFront | Static assets (Angular 22 build) | CDN edge caching; effectively unlimited for a single-user static app | dev |
| Spring Boot Service | AWS Elastic Beanstalk (single instance) | Java 21 / Spring Boot 4.1 | Single small instance; minimal footprint as it serves only health, no note data | dev |
| PostgreSQL Database | AWS RDS for PostgreSQL 16 (single-AZ, smallest instance) | PostgreSQL 16 | Single instance; provisioned per standard setup but unused by notes | dev |

| Source | Target | Protocol |
|---|---|---|
| Spring Boot Service | PostgreSQL Database | JDBC/TLS |

```mermaid
graph LR
  n_Angular_SPA_Hosting["Angular SPA Hosting<br/>AWS S3 static website behind CloudFront"]
  n_Spring_Boot_Service["Spring Boot Service<br/>AWS Elastic Beanstalk (single instance)"]
  n_PostgreSQL_Database["PostgreSQL Database<br/>AWS RDS for PostgreSQL 16 (single-AZ, smallest instance)"]
  n_Spring_Boot_Service -->|"JDBC/TLS"| n_PostgreSQL_Database
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | Angular 22 | [ADR-0001](adr/frontend.md) |
| Backend | Spring Boot 4.1 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
