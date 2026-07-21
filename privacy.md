---
title: Privacy Policy
---

# Privacy Policy

**Application:** SunSoar Health Sync
**Last updated:** 21 July 2026

## Summary

SunSoar Health Sync is a personal, single-user application. It is operated by one
individual for the sole purpose of collecting that individual's own health data
into a private database on their own computer. It has no other users, collects no
data about anyone else, and shares data with no one.

If you are reading this because you are evaluating the application for approval:
there is no user base. The developer and the only authorized user are the same
person.

## What data the application accesses

With the account holder's explicit consent, granted through Oura's OAuth2
authorization flow, the application reads the following from the Oura API:

- Daily summaries: sleep, readiness, activity, stress, resilience, SpO2
- Sleep period detail, including heart rate and heart rate variability
- Workouts, sessions, tags, and VO2 max
- Basic personal information (age, height, weight) used to interpret the above

The application only ever reads. It does not write, modify, or delete anything in
any Oura account.

## How the data is used

The data is stored in a SQLite database file on the account holder's personal
computer and used to produce a combined daily view alongside data the same person
records from other devices they own. A summary is mirrored into that person's own
private Notion workspace.

That is the entire purpose. The data is not used to build profiles of others, not
used to train models, and not used for any commercial activity.

## Who the data is shared with

No one.

There are no third-party processors, no analytics, no advertising, no telemetry,
no crash reporting, and no external services beyond the Oura API itself and the
account holder's own private Notion workspace. Nothing is sold, licensed, or
disclosed to any other party.

## Where the data is stored and for how long

Data is held locally on the account holder's own computer and retained
indefinitely, at that person's discretion, for personal historical comparison.
Access tokens are stored in a permission-restricted file on the same machine and
are never transmitted anywhere except to Oura's own token endpoint.

## Revoking access and deleting data

Access can be revoked at any time from the Oura account settings at
`cloud.ouraring.com`. Revocation immediately and permanently stops all further
data collection.

Because all stored data lives in a single local database file, deletion is
accomplished by deleting that file. There is no server-side copy to request the
deletion of, because there is no server.

## Security

Credentials are stored with owner-only file permissions on an encrypted disk.
All communication with the Oura API uses HTTPS. The application does not expose
any network service, accept any inbound connection, or listen on any port, except
briefly on the local loopback interface during the one-time authorization step.

## Changes

Any change to this policy will be published at this URL with an updated date
above. Because there is exactly one user, and that user is the person who writes
the policy, no separate notification process exists.

## Contact

Questions about this policy can be raised at
<https://github.com/securitysphynx/oura-personal-app/issues>.
