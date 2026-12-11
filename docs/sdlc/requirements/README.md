# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-STACK-001 · approved · source: requirements

Technology stack approved by the product owner for this project.

Backend: Spring Boot 4.1. Frontend: Angular 22. Database: PostgreSQL 16. Cloud: AWS. Design must use exactly these; no substitutions. Rationale given: AWS only needs to host a small static web app since note data stays in the browser; PostgreSQL is provisioned as part of standard setup but is not used to store notes, since the product itself keeps notes local to the device by design.

### REQ-SERVICES-001 · approved · source: requirements

Clarifies the actual role of the approved cloud and database services given the local-only design.

AWS hosting: serves only a small static web app so the browser can load it -- cheap, reliable, and within a free-to-run footprint for a single user, because all note data stays client-side. PostgreSQL 16: provisioned as part of standard setup but sits unused by the notes feature itself, since there is no server account and no sync -- this matches the choice to keep everything local and private to the device.

### REQ-SCOPE-001 · approved · source: requirements

Defines in-scope capabilities and explicit exclusions for this lightweight notes app.

In scope: write a new plain-text note; open and read a note; edit an existing note; delete a note; single flat list of all notes, newest edit first; text search filtering the list; first-line preview per note; automatic 'last edited' timestamps; notes kept in the browser on one device with no sync or backup; responsive web app for desktop and mobile; a note is one free-text body with no separate title field; free to use with no payments or subscriptions; no passcode or encryption beyond the device's own browser. Out of scope -- not to be designed or built: cloud backup and cross-device sync; user accounts, login or authentication. Delivery scope noted as 'lightweight'.

### REQ-FEAT-001 · approved · source: requirements:Writing & editing notes

Requirements for creating and editing plain-text notes with automatic timestamps.

- Write a new note: user creates a note and types plain text; saved as a single free-text body with no separate title field.
- Plain text only: any formatting, images, attachments or markdown typed by the user is not applied or kept; only plain text remains.
- Edit an existing note: user opens an existing note, changes its text, and saves the updated plain-text body.
- Automatic last-edited timestamp: recorded automatically on creation and updated automatically whenever the note is changed and saved.

### REQ-FEAT-002 · approved · source: requirements:Notes list & reading

Requirements for viewing notes as a single ordered list and reading full note content.

- Single flat list of notes: all notes in one flat list, most-recently-edited first, no tags/folders/pinning; editing a note moves it to the top.
- First-line preview: each list entry shows the first line of the note body; a note that is empty or whose first line is blank still appears, just without a preview line.
- Open and read a note: user selects a note from the list and reads its full plain-text body.

### REQ-FEAT-003 · approved · source: requirements:Searching notes

Requirements for text search that filters the note list.

- Search filters the list: typing text into a search box filters the list to notes whose text contains that search text, keeping newest-edited-first order; clearing the box restores the full list.
- No matches message: when search text matches no notes, the list shows no notes and indicates there are no matches.

### REQ-FEAT-004 · approved · source: requirements:Deleting notes

Requirement for deleting unwanted notes.

- Delete a note: user can delete a note; it is removed from the list and no longer stored on the device; remaining notes stay in newest-edited-first order.

### REQ-FEAT-005 · approved · source: requirements:Storage & access

Requirements for local-only storage and frictionless, free access.

- Notes kept in the browser: notes are stored locally in the browser on one device only, with no server account, login, sync or backup; data stays on that single device.
- Free with no accounts or passcode: app is free with no payment, billing or subscription ever requested; user reaches notes directly with no login or passcode, relying on the device being personal for privacy.

### NFR-001 · approved · source: requirements:NFR-001

Privacy: notes stay private to the single device.

All notes are kept only in the browser on the user's single personal device, with no server account, no sync and no sharing, so notes are visible only to whoever uses that device. Quality attribute: privacy.

### NFR-002 · approved · source: requirements:NFR-002

Availability: notes persist across browser close/reopen.

Notes remain stored in the browser so that when the user closes the browser and reopens the app on the same browser and device, all their notes are still present. Quality attribute: availability.

### NFR-003 · approved · source: requirements:NFR-003

Accepted risk: no backup or cross-device sync; notes can be permanently lost.

There is no backup or cross-device sync. If the user clears their browser data or switches to another device or browser, the notes are gone and cannot be recovered. Quality attribute: availability. Marked as an accepted risk in requirements input.

### NFR-004 · approved · source: requirements:NFR-004

Accepted risk: no passcode or extra encryption beyond the browser.

Notes are protected only by the device's own browser, with no app login, passcode or additional encryption, so anyone with access to the personal device can read them. Quality attribute: security. Marked as an accepted risk in requirements input.

### NFR-005 · approved · source: requirements:NFR-005

Compatibility: responsive on desktop and mobile browsers.

The app works as a responsive web app; the list, note view, search, and create/edit/delete actions are usable at both desktop and small mobile screen sizes. Quality attribute: compatibility.

### NFR-006 · approved · source: requirements:NFR-006

Accepted risk: web-app-only delivery, no native app.

The product is delivered solely as a browser-based web app, with no native desktop or mobile application provided. Quality attribute: compatibility. Marked as an accepted risk in requirements input.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-11

**Capabilities in scope:** Write a new plain-text note, Open and read a note, Edit an existing note, Delete a note, Single flat list of all notes, newest edit first, Text search that filters the note list, First-line preview shown for each note in the list, Automatic 'last edited' timestamps on notes, Notes kept in the browser on one device, with no sync or backup, Responsive web app that works on desktop and mobile browsers, A note is one free-text body with no separate title field, Free to use, with no payments or subscriptions, No passcode or encryption beyond the device's own browser

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | Spring Boot | — |
| cloud | AWS | The app needs somewhere to be hosted so the browser can load it, and AWS is the listed option. Because all your note data stays in the browser, hosting only has to serve a small static web app — cheap, reliable and well within a free-to-run footprint for a single user. |
| database | PostgreSQL | Your notes are stored in the browser on the one device by design — there is no server account and no sync — so the product itself does not put note data in a database. PostgreSQL is listed as the only database option and is provisioned as part of the standard setup; it simply sits unused by the notes themselves, which matches your choice to keep everything local and private to the device. |
| frontend | Angular | — |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Create and edit notes

The user can write new plain-text notes and edit existing ones. A note is a single free-text body with no separate title field; the app automatically tracks a 'last edited' timestamp whenever a note is created or changed. Notes are plain text only — no rich formatting, images, attachments or markdown rendering.

### US-001: Write a new note

**Priority:** critical

> As a personal notes user, I want to create a new plain-text note, so that I can quickly capture a thought on my device.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am on the notes list | I choose to create a new note and type plain text into the note body | the note is saved as a single free-text body with no separate title field |
| AC-002 | I have typed text into a new note | the note is saved | a 'last edited' timestamp is recorded automatically for that note and it appears in the list |
| AC-003 | I am writing a new note | I type formatting such as bold, images or attachments | only plain text is stored and no rich formatting, images, attachments or markdown rendering is applied |

### US-002: Edit an existing note

**Priority:** critical

> As a personal notes user, I want to edit the text of a note I already created, so that I can keep my notes up to date.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | an existing note is open | I change its text and the change is saved | the updated plain-text body is stored for that note |
| AC-005 | I have edited and saved a note | the change is saved | the note's 'last edited' timestamp is updated automatically to the time of the edit |

## EPIC-002: View, read and organise notes

The user can open and read any note and see all notes as a single flat list ordered by most recently edited (newest first). Each list entry shows the first line of the note as a preview and reflects the automatic 'last edited' timestamp. There are no tags, folders or pinning.

### US-003: See all notes as a single flat list

**Priority:** critical

> As a personal notes user, I want to see all my notes in one flat list ordered by most recently edited, newest first, so that I can find my latest notes at the top without any folders or categories.

| ID | Given | When | Then |
|---|---|---|---|
| AC-006 | I have several notes | I open the notes list | all notes are shown in a single flat list ordered by 'last edited' time with the most recently edited note first |
| AC-007 | I edit a note that was lower in the list | the edit is saved | that note moves to the top of the list as the most recently edited |
| AC-008 | I am viewing the notes list | the list is displayed | no tags, folders or pinning controls are present |

### US-004: See a first-line preview for each note

**Priority:** high

> As a personal notes user, I want each note in the list to show its first line as a preview, so that I can recognise a note without opening it.

| ID | Given | When | Then |
|---|---|---|---|
| AC-009 | a note has text on its first line | it is shown in the list | the first line of the note body is displayed as the preview for that entry |
| AC-010 | a note is empty or its first line is blank | it is shown in the list | the entry still appears without a preview line rather than being hidden |

### US-005: Open and read a note

**Priority:** critical

> As a personal notes user, I want to open a note from the list and read its full text, so that I can review what I wrote.

| ID | Given | When | Then |
|---|---|---|---|
| AC-011 | I am viewing the notes list | I select a note | the full plain-text body of that note is displayed for reading |

## EPIC-003: Search notes

A search box filters the single flat note list by text so the user can find a note by its content.

### US-006: Filter the note list by text

**Priority:** high

> As a personal notes user, I want to type text into a search box and have the list filter to matching notes, so that I can quickly find a note by its content.

| ID | Given | When | Then |
|---|---|---|---|
| AC-012 | I have several notes | I type text into the search box | the list shows only notes whose text contains the entered search text, keeping the newest-edited-first order |
| AC-013 | I have typed search text that matches no notes | the filter is applied | the list shows no notes and indicates there are no matches |
| AC-014 | I have an active search filter | I clear the search box | the full flat list of all notes is shown again |

## EPIC-004: Delete notes

The user can delete a note they no longer want from their device.

### US-007: Delete a note

**Priority:** high

> As a personal notes user, I want to delete a note I no longer need, so that I can keep my list free of notes I don't want.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | a note exists | I delete it | the note is removed from the list and is no longer stored on the device |
| AC-016 | I have just deleted a note | I return to the notes list | the deleted note no longer appears and the remaining notes stay in newest-edited-first order |

## EPIC-005: Local storage, platform and access

The app is a responsive web app that works in desktop and mobile browsers. Notes are stored locally in the browser on the one device, with no server account, no sync and no backup — so clearing browser data loses the notes. The app is free with no payments or subscriptions, and there is no login or accounts and no passcode or encryption beyond the device's own browser.

### US-008: Keep notes on this device in the browser

**Priority:** critical

> As a personal notes user, I want my notes stored locally in the browser on this one device, so that I can use the app privately without a server account or sign-in.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I have created notes | I close the browser and reopen the app on the same browser and device | my notes are still present, loaded from the browser's local storage on that device |
| AC-018 | I am using the app | I create, edit or delete notes | no server-side account, login, sync or backup is involved and the data stays on the one device |
| AC-019 | Assumption: notes live only in this browser's local storage with no backup | I clear the browser data or switch to another device or browser | the notes are not available and are lost, since there is no sync or backup |

### US-009: Use the app in desktop and mobile browsers

**Priority:** high

> As a personal notes user, I want the app to work responsively in both desktop and mobile browsers, so that I can use it on whichever device browser I have.

| ID | Given | When | Then |
|---|---|---|---|
| AC-020 | I open the app in a desktop browser | the app loads | the list, note view, search and create/edit/delete actions are usable at desktop screen sizes |
| AC-021 | I open the app in a mobile browser | the app loads | the layout adapts responsively so the same actions are usable on a small screen |
| AC-022 | Assumption: delivery is a browser-based web app only | I look for a native desktop or mobile app | none is provided because the product is delivered solely as a responsive web app |

### US-010: Use the app for free with no accounts or passcode

**Priority:** medium

> As a personal notes user, I want the app to be free and require no login or passcode, so that I can start taking notes immediately on my personal device.

| ID | Given | When | Then |
|---|---|---|---|
| AC-023 | Assumption: the app is free with no payments or subscriptions | I use any feature of the app | no payment, billing or subscription is ever requested |
| AC-024 | Assumption: there is no passcode or encryption beyond the device's own browser | I open the app on my device | I reach my notes directly without a login or passcode, with privacy relying on the device being personal |
<!-- sdlc:auto:end epics -->
