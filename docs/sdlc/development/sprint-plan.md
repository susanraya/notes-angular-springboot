# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Local storage foundation, note creation, and the core flat list with preview and read view

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Write a new note | 5 | frontend-agent | US-008 |
| US-003 | Story | See all notes as a single flat list | 5 | frontend-agent | US-001 |
| US-004 | Story | See a first-line preview for each note | 2 | frontend-agent | US-003 |
| US-005 | Story | Open and read a note | 2 | frontend-agent | US-003 |
| US-008 | Story | Keep notes on this device in the browser | 5 | frontend-agent | — |

## Sprint 2: Sprint 2

Editing, search, delete, responsive layout, and deployment to AWS

Capacity: 20 points · Committed: 17

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-002 | Story | Edit an existing note | 3 | frontend-agent | US-001 |
| US-006 | Story | Filter the note list by text | 3 | frontend-agent | US-003 |
| US-007 | Story | Delete a note | 2 | frontend-agent | US-003 |
| US-009 | Story | Use the app in desktop and mobile browsers | 8 | frontend-agent | US-001, US-003 |
| ↳ US-009-T1 | Task | Implement responsive layout for list, note view and search | — | frontend-agent | — |
| ↳ US-009-T2 | Task | Set up AWS static hosting pipeline for the Angular SPA | — | devops-agent | — |
| ↳ US-009-T3 | Task | Provision Spring Boot health-check service and PostgreSQL per standard setup | — | devops-agent | — |
| ↳ US-009-T4 | Task | Run cross-browser/responsive QA pass | — | qa-agent | — |
| US-010 | Story | Use the app for free with no accounts or passcode | 1 | qa-agent | US-008 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
