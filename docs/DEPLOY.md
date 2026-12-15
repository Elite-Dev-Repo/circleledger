# Deploying CircleLedger

CircleLedger is not deployed yet. The module path in `circleledger/gnomod.toml` uses the placeholder `gno.land/r/placeholder/circleledger`.

## Before deploying

1. Replace `placeholder` in `circleledger/gnomod.toml` with the registered Gno.land username for the deploying account.
2. Fund that account with test GNOT from the Onyx testnet faucet.
3. Run the tests: `gno test ./circleledger`

## Deploy to Onyx testnet

```sh
gnokey maketx addpkg -pkgpath "gno.land/r/<username>/circleledger" -pkgdir ./circleledger -gas-fee 1000000ugnot -gas-wanted 20000000 -broadcast -chainid onyx-1 -remote https://rpc.testnet.gno.land:443 <key-name>
```

Replace `<username>` and `<key-name>` with the deploying account values.

## After deploying

- Confirm the realm renders with `Render(path)`.
- Record the deployed realm path in the README.
- Point the frontend demo at the deployed realm for live calls.
