# Auth boundary

Placeholder — rewrite from a real incident.

## Problem

Auth checks spread across handlers and drifted over time.

## Why it happened

Features landed faster than a clear boundary.

## Alternatives considered

1. Shared middleware only
2. Separate auth service
3. Module boundary + policy layer

## What I did

Keep identity extraction at the edge; keep authorization decisions in one place.

## Trade-offs

More structure up front; fewer scattered role checks later.

## What I learned

Treat auth as a boundary, not a one-off decorator.
