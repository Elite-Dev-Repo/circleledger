# CircleLedger

Demo video: https://youtu.be/e02KIxOldL4

Live deployment: https://onyx.testnets.gno.land/r/g1yfw3upppgepahra50lkyrtthc95t0rvpwutmd5/circleledger

Demo circle: https://onyx.testnets.gno.land/r/g1yfw3upppgepahra50lkyrtthc95t0rvpwutmd5/circleledger:circle/1

Rotating savings circles — ajo / esusu / ROSCA — as a Gno realm, with escrowed contributions and automatic pot payout.

A fixed group contributes the same amount every round. Each round, the whole pot is paid automatically to the next member in the payout order. Every member receives the pot exactly once, then the circle completes. Contributions are held by the realm, never by the organizer, and there is no admin withdrawal: the realm only sends coins as a round pot to the scheduled recipient, or as refunds of the current round if the organizer dissolves the circle.

## Why

Rotating savings groups move real money for millions of people, but they run on trust in one treasurer and a paper ledger. CircleLedger keeps the social model and removes the custody risk: the roster and payout order are public before anyone pays, contributions are escrowed on-chain, payout is automatic when the last member pays, and every member's contribution and payout history stays verifiable.

## How it works

1. `CreateCircle(name, contributionUgnot, memberCap)` — organizer is member #1 and first in the payout order. 3–24 members.
2. `JoinCircle(id, displayName)` — while open. Join order is payout order.
3. `LeaveCircle(id)` — before start only.
4. `StartCircle(id)` — organizer locks the roster (minimum 3 members).
5. `Contribute(id)` — attach exactly the contribution in ugnot. When the last member pays, the pot is sent to that round's recipient in the same transaction.
6. `DissolveCircle(id)` — organizer ends early; current-round contributions are refunded to whoever paid them. Completed rounds are final.

Read functions: `CircleCount()`, `Stats()`, `MemberInfo(address)`. `Render` serves an index of circles, a per-circle page (`circle/<id>`) with payout order and round status, and a how-it-works page (`how`) on gnoweb.

Safety rules enforced in the realm:

- Contributions only from direct wallet calls (`IsUserCall` checked before reading the send envelope, so an intermediary realm cannot fake a payment).
- Exact contribution amount only; wrong amounts, double contributions, and non-member contributions revert.
- No coins accepted on non-payable calls, so funds cannot be locked by mistake.
- Caller identity always derived from the crossing frame, never from an address parameter.
- Names sanitized before being rendered as Markdown.

## Layout

- `circleledger/` — the realm (`circleledger.gno`), tests (`circleledger_test.gno`, 4 tests: full lifecycle, guards, dissolve refunds, leave + render), `gnomod.toml`
- `frontend/index.html` — interactive demo of the circle flow (single file, no build step)
- `docs/DEPLOY.md` — testnet deployment steps
- `docs/SUBMISSION.md` — hackathon submission draft
- `docs/DEMO_SCRIPT.md` — demo video script

## Run the tests

Requires the Gno toolchain (https://docs.gno.land/builders/install/):

```bash
cd circleledger
gno fmt ./...
gno lint ./...
gno test ./...
gnodev .   # local devnet + gnoweb
```

## Try the demo

Open `frontend/index.html` in a browser: create a circle, join members, start it, and contribute round by round to watch the pot rotate.

## Deploy

See `docs/DEPLOY.md`. Short version: replace the placeholder module path in `circleledger/gnomod.toml` with `gno.land/r/<your-g1-address>/circleledger`, fund a key from the testnet faucet, and `gnokey maketx addpkg` to the Onyx testnet (`onyx-1`).

## License

MIT
