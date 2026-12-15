# CircleLedger — Demo Script

Open `frontend/index.html` in a browser. The demo runs locally with simulated members and does not need a deployed realm.

## Walkthrough

1. **Create a circle** — set a name, a fixed contribution, and the member count. Note the circle ID.
2. **Join members** — add members until the circle is full. Try joining twice with the same member to show duplicate-join rejection.
3. **Start the circle** — the creator starts it; membership locks and round 1 begins.
4. **Contribute** — each member pays the exact contribution. Try an overpayment to show it is rejected.
5. **Pot payout** — when the last member pays, the full pot goes to the round's recipient and the next round begins.
6. **Rotate** — repeat contributions until every member has received the pot once; the circle completes.
7. **Dissolve** — create a second circle and dissolve it before starting to show the exit path.

## Talking points

- Ajo/esusu/susu rotation, enforced on-chain: equal contributions, one pot per member, no organizer custody.
- Exact-amount, duplicate-join, and double-contribution checks are enforced by the realm.
- Limitation: a member who never pays blocks the round; timeouts and slashing are future work.
