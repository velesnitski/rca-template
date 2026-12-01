# ADR 0001: RCA for ongoing incidents, verified evidence and fix verification

- **Status:** Accepted
- **Date:** 2026-12-01

## Problem

The template assumed an incident that was resolved before the RCA was written,
with facts gathered from sources of equal weight. In practice an RCA is often
requested while the incident is still open and several partial fixes have
shipped. Three failures followed from the old shape:

1. A shipped fix was read as a resolution even when the broken metric never
   recovered, because nothing in the template asked for the metric after release.
2. Figures quoted by stakeholders entered the Impact table on the same footing
   as measured values.
3. Detection analysis missed two common patterns: a repeated finding dropped
   as "already alerting", and signals that each describe one component while
   the impact lands on a whole segment, so none of them looks large enough to
   escalate.

## Decision

- Add a *Current state* field and a *Fix Verification* table; a fix counts only
  when the metric recovers under the affected users' real conditions.
- Add a *Verified* column to the Timeline; second-hand rows stay visible but
  never become findings, impact numbers or the basis of an action.
- Require a baseline, an unaffected control segment and named confounders next
  to impact numbers.
- Name the "suppressed as known" and "wrong aggregation level" patterns in
  Chain B, and add Aggregation, Incident ownership and Fix verification rows
  to the Swiss Cheese table.
- Record decision latency and steps that left a meeting without an owner.
- Mirror all of this in the input form, the analysis prompt and the HTML
  export.

## Consequences

- Reports get longer by one table (Fix Verification) and one column (Verified).
- An RCA can no longer be promoted to FINAL while any fix is unverified or any
  impact number is second-hand.
- The HTML export's section numbers changed; documents generated from 1.1.0
  keep their own numbering and do not need regeneration.
