# 0001. API with Controllers

**Status:** accepted · **Date:** 2026-12-29

## Context

ASP.NET Core offers Controllers and Minimal APIs.

## Decision

Use thin Controllers: business rules stay outside them.

## Alternative

Minimal APIs, the initial recommendation: less code per endpoint.

## Consequences

- A very common model in existing enterprise systems.
- More structure per endpoint.
