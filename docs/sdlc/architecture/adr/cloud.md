<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Azure
- GCP

## Decision Outcome

Chosen option: AWS, because Hosts the static Angular SPA (S3/CloudFront) so the browser can load it, which is the only hosting the product actually needs since all note data stays on the device (US-008).

## Consequences

A static-only hosting path on AWS is cheap and reliable for a single user; the provisioned backend and RDS add minimal cost but are kept at the smallest footprint.
<!-- sdlc:auto:end adr -->