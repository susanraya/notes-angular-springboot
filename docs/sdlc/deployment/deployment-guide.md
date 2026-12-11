# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Angular SPA Hosting | AWS S3 static website behind CloudFront | Static assets (Angular 22 build) | CDN edge caching; effectively unlimited for a single-user static app | dev |
| Spring Boot Service | AWS Elastic Beanstalk (single instance) | Java 21 / Spring Boot 4.1 | Single small instance; minimal footprint as it serves only health, no note data | dev |
| PostgreSQL Database | AWS RDS for PostgreSQL 16 (single-AZ, smallest instance) | PostgreSQL 16 | Single instance; provisioned per standard setup but unused by notes | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_Angular_SPA_Hosting["Angular SPA Hosting<br/>AWS S3 static website behind CloudFront"]
  n_Spring_Boot_Service["Spring Boot Service<br/>AWS Elastic Beanstalk (single instance)"]
  n_PostgreSQL_Database["PostgreSQL Database<br/>AWS RDS for PostgreSQL 16 (single-AZ, smallest instance)"]
  n_Spring_Boot_Service -->|"JDBC/TLS"| n_PostgreSQL_Database
```
<!-- sdlc:auto:end topology -->
