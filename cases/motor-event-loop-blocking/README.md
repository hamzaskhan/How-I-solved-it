# Motor / event loop

Placeholder — rewrite from a real measurement.

## Problem

Expected Motor to make Mongo reads feel faster under load.

## Why it happened

I mixed up non-blocking I/O with lower query latency.

## Alternatives considered

1. More pool tuning
2. Indexes / projections
3. Caching hot reads

## What I did

Keep Motor for not blocking the event loop; fix the actual query path separately.

## Trade-offs

Need two measurements: Mongo latency vs event-loop wait.

## What I learned

Motor removed event-loop blocking. It did not magically speed up reads.
