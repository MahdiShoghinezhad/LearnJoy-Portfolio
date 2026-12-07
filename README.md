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

The private Python/Django beta has integrated enrollment, branch-scoped permissions, tuition receipts and installments, class scheduling with overlap prevention, attendance, learner photographs, private document attachments, and editable contract review drafts. PostgreSQL-backed CI has passed 381 automated tests (63 domain, 307 Django, 11 Chromium browser tests), including an offline attendance browser workflow. Assessment reviews, sample credential registers, consent-scoped synthetic alumni albums, optional authenticator MFA, and a bounded offline attendance pilot are implemented. Official credential issuance and live SMS delivery remain gated. The commercial release, production security, offline sync and deployment remain in development.

## Planned technology

Python · Django · PostgreSQL · React · TypeScript · PWA · IndexedDB · Redis · Docker · Playwright

## Portfolio scope

The illustrative dashboard uses fictional records and is not connected to the production system. This repository contains only public-facing material; commercial application source, private architecture details, credentials and customer data are excluded.

Project website: https://learnjoy.ir (availability and public launch status not asserted).

© Pasargad Rayaneh Apadana. Original portfolio materials and proprietary product rights reserved; third-party names and components remain subject to their respective rights.
