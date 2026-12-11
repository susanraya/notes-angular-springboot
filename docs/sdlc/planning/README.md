# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Lets the user write new plain-text notes and edit existing ones; a note is a single free-text body with no title field, and a 'last edited' timestamp is tracked automatically on create/change.

Plain text only — no rich formatting, images, attachments or markdown rendering. Covers story creation (US-001) and editing (US-002) of note text.

**Related:** US-001, US-002

### EPIC-002 · approved · source: planning:EPIC-002

Lets the user view all notes as a single flat list ordered newest-edited-first, see a first-line preview per entry, and open any note to read its full text.

No tags, folders or pinning. Covers list ordering/display (US-003), first-line preview (US-004), and open/read (US-005).

**Related:** US-003, US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Provides a search box that filters the single flat note list by text content.

Covers text-filtering of the note list while preserving newest-edited-first order (US-006).

**Related:** US-006

### EPIC-004 · approved · source: planning:EPIC-004

Lets the user delete a note they no longer want from their device.

Covers removal of a note from the list and from device storage (US-007).

**Related:** US-007

### EPIC-005 · approved · source: planning:EPIC-005

Defines the app as a responsive web app storing notes locally in the browser on one device, with no server account, sync, backup, login, passcode or payments.

Covers local browser storage with no sync/backup (US-008), responsive desktop/mobile browser support (US-009), and free/no-login/no-passcode access (US-010).

**Related:** US-008, US-009, US-010

### SPRINT-1 · approved · source: plan:Sprint 1

Sprint 1 goal is local storage foundation, note creation, and the core flat list with preview and read view; capacity 20 points.

Plan v1, approved. Goal text maps to: local storage foundation -> US-008; note creation -> US-001; flat list with preview and read view -> US-003, US-004, US-005. Full item-to-sprint assignment (points, roles) is in the attached plan item table and not restated here.

**Related:** EPIC-005, US-008, EPIC-001, US-001, EPIC-002, US-003, US-004, US-005

### SPRINT-2 · approved · source: plan:Sprint 2

Sprint 2 goal is editing, search, delete, responsive layout, and deployment to AWS; capacity 20 points.

Plan v1, approved. Goal text maps to: editing -> US-002; search -> US-006; delete -> US-007; responsive layout -> US-009 / US-009-T1; deployment to AWS -> US-009-T2 (AWS static hosting), US-009-T3 (Spring Boot/PostgreSQL provisioning), plus cross-browser QA (US-009-T4) and free/no-login access (US-010). Full item-to-sprint assignment (points, roles) is in the attached plan item table and not restated here.

**Related:** US-002, EPIC-003, US-006, EPIC-004, US-007, US-009, US-009-T1, US-009-T2, US-009-T3, US-009-T4, US-010
<!-- sdlc:auto:end narrative -->
