# STATE: tx-large-load-tracker

Updated 2026-10-06.

## Objective
A daily, sourced digest of ERCOT/Texas large-load interconnection (Batch Zero, the governor's audit
and permit freeze, 16 TAC §25.194) that runs through the Dec 10 / Dec 17 milestones.

## Authorization (2026-10-06)
- Rebuild the archived ercot-datacenter-bot as a Texas large-load tracker.
- Not covered: external sends, adding this project to PORTFOLIO.yaml (portfolio decision).

## Done (2026-10-06)
- Tracker built (stdlib only); 10 offline tests pass on Python 3.10 (Linux) and 3.9.6 (macOS).
- First live run 2026-10-06 06:25 CT: 7/7 sources ok, 644 items recorded as baseline.

## Next
- Re-check the press-report milestones (Oct 19, Dec 10, Dec 17) against primary documents as they
  appear (PUCT open-meeting agenda; ERCOT filings in 58317/58481 or a new control number).
- After Dec 17: record the final Batch Zero classifications; decide whether to keep running.
- Possible next sources: ERCOT market notices; SEC filings of Texas data-center developers.
