# driver-location-heatmap

## Functional Requirement
1. Driver publishes location that appears on supply map
2. Aggregate location into geographic map buckets at 1-minute granularity for latest 20 minutes
3. Read the recent heatmap
4. Query older aggregated heatmap when the window ends >= 1 hour ago
5. Support asynchronous downloads of historical heatmap aggregates for large time ranges

## Non-functional Requirement
1. p95 latency:
    - < 3 s from an accepted update to visibility
    - recent heatmap read < 500ms
    - old heatmap read < 5s
2. Scale:
    - 2M DAU, peak 500k/s
    - update sent every 5s
3. 


## High-level


## Deep Dive



