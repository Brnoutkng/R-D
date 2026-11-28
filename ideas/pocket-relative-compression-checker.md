# RD-130 — Pocket relative compression checker

[Register](../REGISTER.md) · [Research history](../RESEARCH_SUGGESTIONS.md) · [Decisions](../DECISIONS.md)

| Field | Record |
| --- | --- |
| Status | **Future option** |
| Stage reached | Owner shortlisted for low-cost feasibility; no prototype |
| Kind | product |
| Repository | No dedicated development repo found |
| Repository state | R&D entry only; no dedicated build. |
| Evidence basis | Owner-reported workshop experience and manufacturer documentation for existing diagnostic tools. |
| Evidence confidence | High that the method is established; unverified for the proposed low-cost implementation and demand.; confidence in this record, not product readiness |
| Evidence date | 2026-11-28 |
| Last reviewed | 2026-11-28 |

## Idea

A standalone pit or workshop tool for starter-equipped engines that compares cranking compression events without removing the spark plugs. Show the strongest event as 100 and the others relative to it. A supported No. 1 reference and firing order could optionally identify cylinders.

## Why it is at this status

The owner previously used this method on an engine analyser and found it useful for spotting one or two weak cylinders. The case for a dedicated tool depends on low cost, easy setup and repeatable results; the method itself is established.

## Next useful step

If resumed, compare repeatability of a two-battery-clip voltage-only capture against conventional readings on known even and weak cylinders before designing hardware. Treat a separate current clamp as a likely cost disqualifier for the basic version.

## What would justify reopening or advancing it

A low-cost two-clip test repeatedly detects a useful imbalance and rejects poor-quality traces instead of reporting a pass.

## Names and search terms

Battery-clip compression balance checker, No-plug-removal compression screen

## Decisions and boundaries to retain

- Relative imbalance only. No absolute pressure, guarantee of healthy compression or cylinder numbering without valid synchronisation.
- Optional cylinder reference is fitment dependent, including accessible plug-lead pickup; no universal coil-on-plug support assumed.
- Candidate only. No parts, prototype or development committed.

## Decision history

| Date | Decision / evidence |
| --- | --- |
| 2026-11-28 | Owner recalled comparing cylinders to a best event normalised to 100, with an inductive No. 1 reference when identifying cylinders was useful, and asked to add the idea to the list if it can be inexpensive. |

## Sources

[C-NOV28-RELATIVE-COMPRESSION](../SOURCES.md#c-nov28-relative-compression), [R-PICO-RELATIVE-COMPRESSION](../SOURCES.md#r-pico-relative-compression), [R-DITEX-RELATIVE-COMPRESSION](../SOURCES.md#r-ditex-relative-compression)
