---
date: '2026-01-31'
title: 'Senior Backend Engineer'
company: 'headcount365'
location: 'Remote (US company)'
range: 'May 2024 - Jan 2026'
url: 'https://www.headcount365.com/'
---

- Built and maintained the ATS integration layer of a Django/DRF headcount-planning SaaS: two-way sync of requisitions, jobs, offers and hiring teams with Greenhouse, Lever, Ashby and iCIMS through native APIs and the Merge unified API; also contributed to the Workday integration (applications, offers, job-posting stages).
- Designed and wrote most of the Merge.dev integration layer (API client, webhook handlers, event-driven reaction system, per-ATS strategies), so each new ATS became a plug-in strategy instead of custom code.
- Refactored the integrations into an ATS-agnostic DDD/hexagonal structure (adapter interface, push/link/import use cases, generic pull-sync classes), decoupling the requisition domain from vendors.
- Improved reliability with retries and backoff, fault-tolerant hiring-team sync, queue-freeze fixes, Slack failure alerts and Sentry-driven fixes; added secret scanning (detect-secrets) to pre-commit and CI.
- Co-built the Employment Actions module (approval workflows, granular permissions, SLAs, activity log, Celery email notifications) and email-based approvals with signed, tokenized links.
- Top code contributor over 19 months: 600+ commits across 330+ tickets and 100+ new test files.
