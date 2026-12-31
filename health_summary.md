# HPM package health summary

Snapshot: `2026-12-31T06:57:12Z`

These are factual crawl observations, not package quality, safety, or abandonment scores.

## Current observations

- Failing: **216**
- Passing: **522**
- Warning: **312**

## Changes since the previous successful snapshot

- Baseline: **2**
- New Failure: **4**
- Persistent Failure: **212**
- Restored: **1**
- Unchanged: **831**

## Introduced and resolved failures

| Change | Package | Author | Evidence |
| --- | --- | --- | --- |
| NEW_FAILURE | Dashboard Widgets | Dan Danache (@agamemnon.dandanache) | sourceFetch, crawl:source |
| NEW_FAILURE | Hubitat drivers for NodOn smart devices. |  | manifestFetch, crawl:manifest |
| NEW_FAILURE | IKEA Zigbee drivers | Dan Danache (@dandanache) | crawl:source |
| RESTORED | Unified Thermostat | Simon Burke (sburke781) | No current failure |
| NEW_FAILURE | Switch Bindings | Joel Wetzel | communityReachability |

A request failure can be transient. Persistent status means the same package was observed failing in consecutive successful snapshots; it does not prove that the project is unmaintained.
