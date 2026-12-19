# 1. Keep the Jackson 2 backends

- Status: accepted
- Date: 2026-12-19

## Context

Jackson moved to the `tools.jackson` namespace. Jackson 2, in the `com.fasterxml.jackson` namespace, is still
maintained, and its presence in the Java ecosystem is significant: many applications and libraries depend on it and
cannot migrate at once.

## Decision

The Jackson 2 backends stay in the project, as modules of their own in the `com.fasterxml.jackson` namespace.

## Consequences

- Applications on Jackson 2 can use SenML without adding Jackson in the `tools.jackson` namespace.
- The backends are legacy: they are removed when Jackson 2 is no longer maintained.
