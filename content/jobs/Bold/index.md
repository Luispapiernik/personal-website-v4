---
date: '2026-12-01'
title: 'Senior Backend Software Engineer, Payments'
company: 'Bold'
location: 'Medellín, CO (remote)'
range: 'Mar 2026 - Present'
url: 'https://bold.co/'
---

- Designed and delivered a new Domain-Driven Design bounded context for a core QR-payments capability: event storming with product, domain spec, decision log, an aggregate with domain events and optimistic concurrency, an internal API, and a full test suite (about 1.8 lines of test per line of code).
- Designed and am running a zero-downtime migration of existing merchants into the new domain (150+ so far, in progress) with a one-off AWS Fargate job, dry-run mode and automated CSV audit reports.
- Built the serverless backend for IoT payment terminals over MQTT (AWS IoT Core, Lambda, CDK): device provisioning, configuration, card and QR payment flows, and void/reversal orchestration.
- Designed and implemented refunds from the back-office tool, modelling refund vs. void vs. reversal vs. chargeback, and aligned operations, engineering and accounting through a written spike.
- Fixed two access-control vulnerabilities in payment and transaction endpoints with the security team, adding merchant-scoped authorization and tests.
- Diagnosed a race condition caused by reads from an eventually consistent projection and proposed strongly consistent alternatives; on-call for production payment systems, including the holiday peak.
