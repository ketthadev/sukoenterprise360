# 0003. Standard Dynamics 365 Customer Service tables

**Status:** accepted · **Date:** 2026-12-29

## Context

Customer service can be modeled with custom tables or with the Dynamics 365 ones.

## Decision

Use Case (`incident`), Account and Contact and customize the Customer Service app. Equipment is a custom table.

## Alternative

Custom tables in a new Model-driven App: more portable and independent of Dynamics 365 apps.

## Consequences

- Scenarios close to those found in companies.
- Requires the Customer Service trial: a developer environment can't install Dynamics 365 apps.
- The solution can only be imported where the app is already installed.
- The ticket lifecycle must be adapted to the Case status and status reason.
