# LearnJoy — Education Management SaaS

**Portfolio case study by Mahdi Shoghinezhad** · Pasargad Rayaneh Apadana

LearnJoy is an in-development, Persian-first education management platform for vocational schools and independent training providers. It aims to simplify enrollment, contracts, tuition management and day-to-day academic operations while keeping the proprietary application on a centrally managed server.

[Explore the illustrative interface](index.html)

## Engineering focus

- Multi-tenant architecture and role-based access control.
- Versioned vocational training tariffs, precise monetary calculations and validation.
- Separate workflows for official vocational training and institution-specific courses.
- Mobile-first PWA with bounded offline workflows, durable operation queues and server-side reconciliation.
- Central subscription management, integrations and auditable financial workflows.

## Current status

The HTML workflow prototype covers enrollment, contract generation and tuition calculations. An initial Python domain layer has passed 14 unit tests locally. A Django scaffold and four integration tests have been authored; those integration tests have not yet been verified in CI. The production PWA, secure offline synchronization, payment integrations and messaging remain planned work.

## Planned technology

Python · Django · PostgreSQL · React · TypeScript · PWA · IndexedDB · Redis · Docker · Playwright

## Portfolio scope

The illustrative dashboard uses fictional records and is not connected to the production system. This repository contains only public-facing material; commercial application source, private architecture details, credentials and customer data are excluded.

Project website: https://learnjoy.ir (availability and public launch status not asserted).

© Pasargad Rayaneh Apadana. Original portfolio materials and proprietary product rights reserved; third-party names and components remain subject to their respective rights.
