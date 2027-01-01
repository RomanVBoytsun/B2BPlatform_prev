# Z02-B07 — Invitation lifecycle (proposal, OPEN)

ADR-148, FR-029, 06.36 sections 171–178, B01/B04/B06. No new mail subsystem or settings catalog.

![Lifecycle](images/z02-b07-invitation-lifecycle.svg)

## Tests NOT RUN
B07-T01 spring DST; T02 autumn DST; T03 nonexistent local time; T04 ambiguous time; T05 setting/zone change; T06 exact expiry and lock wait; T07 unknown send; T08 duplicate send; T09 GET scanner; T10 wrong proof binding; T11 concurrent acceptance; T12 lost response; T13 reissue race; T14 final refusal; T15 existing administrator; T16 restored consumed link; T17 secret leakage; T18 proof revocation race. Trace Z02-SEC-01–12 and IT-03/04/08/11/16/20. OPEN: actual transport contract, proof revocation, key lifecycle, clock tolerance, schema and verification. No normative changes.

## Open technical issues

Transport, proof revocation, keys, clock and enforcement remain open.

