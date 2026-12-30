# 0002. Data ownership by field

**Status:** accepted · **Date:** 2026-12-29

## Context

A ticket exists in SQL and in Dataverse and is synchronized both ways. Without an owner for each piece of data, one
update can overwrite the other or create a loop.

## Decision

- SQL owns the opening data, client, equipment and cancellation request.
- Dataverse owns status, technician and notes.
- Each side only writes to the copy the fields that belong to the other.

## Alternatives

A single system owning everything, or "last write wins".

## Consequences

- Conflicts and synchronization loops become much easier to avoid.
- The API doesn't change the status: the client only requests cancellation, and the agent decides.
