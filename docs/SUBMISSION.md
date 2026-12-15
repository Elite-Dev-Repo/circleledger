# CircleLedger — Submission Summary

CircleLedger is a ROSCA (ajo/esusu/susu) savings circle implemented as a Gno.land realm. A fixed group contributes equal GNOT each round, and one member receives the whole pot per round until every member has received it once.

## How it works

1. `CreateCircle(name, contributionUgnot, maxMembers)` opens a circle.
2. Members join with `JoinCircle(id)`; members can leave before start with `LeaveCircle(id)`.
3. The creator starts the circle with `StartCircle(id)`.
4. Each round, members pay the fixed contribution with `Contribute(id)`. When everyone has paid, the pot goes to that round's recipient and the next round begins.
5. `DissolveCircle(id)` lets the creator dissolve a not-yet-started circle.

## Safety

- Exact-contribution enforcement; over- and under-payment panic.
- Duplicate-join and double-contribution protection.
- Funds are held only within the realm's banker; pots are paid from collected contributions.
- A member who never pays blocks that round — a documented limitation of the current version.

## Included

- `circleledger/circleledger.gno` — the realm.
- `circleledger/circleledger_test.gno` — tests for the full rotation, overpayment rejection, duplicate-join rejection, and dissolve-before-start.
- `frontend/index.html` — a single-file demo frontend.
- `docs/DEPLOY.md` — deployment steps for the Onyx testnet (`onyx-1`).
- `docs/DEMO_SCRIPT.md` — a walkthrough of the demo.

## Status

Not deployed yet; the module path uses a placeholder username. See `docs/DEPLOY.md`.
