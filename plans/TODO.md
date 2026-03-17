# canopy/http-data — TODO

## Status: Has Bug (v1.0.0)

React Query-style data fetching. RemoteData, query caching, mutations, pagination.

---

## Critical: Bugs to Fix

- [ ] **`makeQueryCmd` hardcodes `now = 0`** — instead of getting actual time. This breaks staleness tracking entirely (all data appears infinitely stale or fresh depending on comparison). Fix to use `Time.now` or accept current time as parameter.

---

## Features to Add

- [ ] Stale-while-revalidate pattern (show stale data while refetching)
- [ ] Optimistic updates — apply mutation result before server confirms
- [ ] Query deduplication — don't send identical requests simultaneously
- [ ] Window focus refetching — refetch when tab becomes visible
- [ ] Garbage collection — evict unused cache entries after configurable time
- [ ] Dependent queries — query B depends on result of query A
- [ ] Query cancellation — cancel in-flight queries
- [ ] Infinite query improvements — bidirectional cursor pagination
- [ ] Cache persistence to localStorage/IndexedDB

---

## Test Improvements

- [ ] Excellent coverage (5 files, 2575 lines) — add regression test for timestamp bug
