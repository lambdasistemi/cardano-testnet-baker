# cardano-testnet-baker

Deterministic Cardano testnet artifact baker.

## What is this

`cardano-testnet-baker` turns a declarative **scenario JSON** into a
versioned, reproducible set of Cardano testnet artifacts. A scenario
describes the network (magic and id), the hard-fork era schedule,
genesis parameters, the stake pools, the faucets, and an optional
ChainDB synthesis request. Given the same scenario the baker emits
byte-for-byte identical output, so the same network can be rebuilt on
any machine.

The tool exposes three subcommands:

- `scenario validate` runs semantic checks that the JSON Schema alone
  cannot express (at least one pool and faucet, unique labels, faucet
  funding within max supply, synthesis slot-count rules).
- `bake` validates the scenario and writes the artifact set: Byron,
  Shelley, Alonzo, and Conway genesis files plus a node `config.json`,
  per-pool keys (cold, KES, VRF, operational certificate, stake),
  faucet (UTxO) keys with matching address info, and a deterministic
  `metadata.json` of input and artifact digests. When the scenario
  enables synthesis, `bake` also drives the stock upstream
  `db-synthesizer` to produce a `chain-db/` seed and a
  `synthesis-report.json`.
- `dress` takes a baker output and a named consumer **profile** and
  writes a runtime directory in the shape that consumer expects. The
  one built-in profile, `antithesis-configurator`, reproduces the
  per-pool layout the Antithesis configurator container emits.

Determinism is the core invariant. `bake` output is a pure function of
the scenario, the baker version, and the pinned dependencies. The
synthesized ChainDB seed is likewise deterministic; only host-dependent
observations (wall time, host name) live in `synthesis-report.json`,
never in `metadata.json`. `dress` is deterministic given a fixed
`--system-start`; without it the only non-determinism is the
runtime `systemStart` / `startTime` derived from the wall clock.

## Architecture

```mermaid
flowchart TD
    scenario["scenario JSON (schema v1)"]
    validate["scenario validate (semantic checks)"]
    bake["bake"]
    synth["db-synthesizer (stock IOG exe)"]
    baked["baked artifacts: genesis/ pools/ utxo-keys/ metadata.json"]
    chaindb["chain-db/ + synthesis-report.json"]
    dress["dress --profile antithesis-configurator"]
    runtime["runtime tree: p1..pN/configs + keys, utxo-keys/"]
    accept["docker compose acceptance (cardano-node)"]

    scenario --> validate
    scenario --> bake
    bake --> baked
    bake -->|synthesis enabled| synth
    synth --> chaindb
    baked -->|single-node run.sh| accept
    baked --> dress
    dress --> runtime
    runtime -->|multi-pool run.sh| accept
```

The library is built with haskell.nix on GHC 9.12.3 against
cardano-node 10.7.1-aligned Cardano packages from CHaP, and the stock
`db-synthesizer` from a pinned `ouroboros-consensus`. The flake's
default app wraps the executable with `db-synthesizer` already on
`PATH`.

## Install

The supported install path today is Nix. Run the published flake
directly:

```sh
nix run github:lambdasistemi/cardano-testnet-baker -- --help
```

The flake offers binary caches (`cache.iog.io`,
`paolino.cachix.org`) so the heavy Cardano dependency closure does not
have to be built locally.

Other distribution channels are planned but not yet published: a
SHA-pinned OCI image at `ghcr.io/lambdasistemi/cardano-testnet-baker`
and native binaries (Linux DEB/RPM/AppImage, macOS Homebrew tap) once
the `distribute-binaries` flow is wired in. Every channel publishes the
same scenario-input contract.

## Quickstart

```sh
git clone https://github.com/lambdasistemi/cardano-testnet-baker
cd cardano-testnet-baker

# 1. Validate a committed example scenario.
nix run . -- scenario validate examples/scenarios/local-fast.json

# 2. Bake it into a fresh output directory.
nix run . -- bake \
    --scenario examples/scenarios/local-fast.json \
    --out /tmp/local-fast

# 3. Inspect the result.
ls /tmp/local-fast
#   genesis/  pools/  utxo-keys/  metadata.json  chain-db/  synthesis-report.json
```

`local-fast` enables synthesis, so the bake also produces `chain-db/`
and `synthesis-report.json`. A scenario without a `synthesis` block
produces only the genesis, key, and metadata artifacts.

## Usage

### Commands

```text
cardano-testnet-baker scenario validate <SCENARIO>
cardano-testnet-baker bake   --scenario <SCENARIO> --out <DIR>
cardano-testnet-baker dress  --baked <DIR> --profile <NAME> --out <DIR>
                             [--system-start <UNIX>]
cardano-testnet-baker --version
```

- `scenario validate <SCENARIO>` — decode and semantically validate a
  scenario JSON file; prints `valid scenario: <path>` on success.
- `bake --scenario <SCENARIO> --out <DIR>` — bake artifacts. `<DIR>`
  must not exist or must be empty. Prints `baked artifacts: <DIR>`.
- `dress --baked <DIR> --profile <NAME> --out <DIR> [--system-start <UNIX>]`
  — dress a baker output for a consumer profile. The only built-in
  profile is `antithesis-configurator`. `--system-start` pins the
  runtime `systemStart` (UNIX seconds); omit it to align the wall clock
  down to a 120-second boundary. Prints `dressed runtime: <DIR>`.

### Scenario schema

Scenarios conform to [`schemas/scenario/v1.schema.json`](./schemas/scenario/v1.schema.json).
Top-level required fields: `schemaVersion` (always `1`), `scenarioId`,
`seed` (hex), `network`, `eraSchedule`, `genesis`, `pools`, `faucets`.
`synthesis` is optional. Four examples are committed under
[`examples/scenarios/`](./examples/scenarios/): `local-fast`, `normal`,
`antithesis-fast`, and `antithesis-master`.

Validate every committed example against the published JSON Schema:

```sh
just validate-scenarios
```

### Baking

```sh
just bake-local-fast        # bake the local-fast example
just bake-examples          # bake local-fast and normal
just bake-antithesis-fast   # bake the 3-pool fast scenario
just bake-antithesis-master # bake the 3-pool master scenario
```

A bake output directory contains `genesis/`, `pools/<label>/keys/`,
`utxo-keys/`, and `metadata.json`. With synthesis enabled it also
contains `chain-db/` and `synthesis-report.json`. `metadata.json`
records the canonical input digest and per-artifact digests; it
intentionally omits any wall-clock or host field.

### ChainDB seed synthesis

Synthesis is an optional scenario feature (`synthesis.enabled: true`
with a positive `slotCount`). An enabled bake keeps the genesis, pool,
faucet, and metadata outputs and adds:

- `chain-db/` — the immutable synthesized seed (with `immutable/`,
  `ledger/`, and `volatile/` sub-directories)
- `synthesis-report.json` — schema version, scenario id, scenario
  digest, baker version, slot count and profile, ChainDB size on disk,
  packaged-size proxy, file count, and a host-dependent observation
  (wall time, start/finish timestamps, host name)

The deterministic seed is derived from the scenario, baker version, and
pinned dependencies. Inspect the pinned upstream synthesizer exposed by
this flake:

```sh
nix run .#db-synthesizer -- --help
```

### Dressing for a consumer profile

`dress` reads a baker output and writes the per-pool runtime tree the
chosen profile expects. The `antithesis-configurator` profile produces,
for an N-pool bake:

- `<out>/p<n>/configs/{config.json, topology.json, *-genesis.json}`
- `<out>/p<n>/keys/{kes.skey, vrf.skey, opcert.cert}`
- `<out>/utxo-keys/...` (passed through from the bake)

Pools are indexed positionally (`p1`, `p2`, … in sorted bake order).
The profile drops `*GenesisHash`, `hasEKG`, and `options.mapBackends`
from `config.json`, sets `PeerSharing` and an in-memory `LedgerDB`
backend, bumps the Alonzo ExUnits caps, lays out a bidirectional ring
topology (valency 2, hosts `p<n>.example`), and writes the runtime
`systemStart` / Byron `startTime`.

### Determinism and acceptance

Run the Nix check that bakes the `local-fast` example twice and diffs
the output bytes, the synthesis report (minus the host observation),
and file modes:

```sh
nix build .#checks.x86_64-linux.example-bake-determinism
```

Start a digest-pinned `cardano-node` image
(`ghcr.io/intersectmbo/cardano-node`, aligned with the 10.7.1 release
the libraries target) from baked assets:

```sh
# single-node acceptance from a baked artifact directory
just acceptance-local-fast
just acceptance-normal

# multi-pool acceptance via `dress` (3 cardano-node containers)
just acceptance-antithesis-master  # waits until each pool opens its ChainDB
just acceptance-antithesis-fast    # waits for cross-pool block agreement
```

The single-node harness copies baked assets into a temporary runtime
directory, patches only the runtime `systemStart` and Byron
`startTime`, mounts the assets read-only, and waits for the node
startup signal. The multi-pool harness calls `dress` with the
`antithesis-configurator` profile and brings up three nodes wired in a
ring.

## Documentation

For AI agents, start at [AGENTS.md](AGENTS.md), which points at the
[`cardano-testnet-baker-guide`](skills/cardano-testnet-baker-guide/SKILL.md)
skill. Spec-driven design material for each feature lives under
[`specs/`](./specs/).

## Development

```sh
nix develop          # cabal, GHC 9.12.3, fourmolu, hlint, hls, just, jq, docker-compose
just --list          # available recipes
just build           # cabal build all --enable-tests -O0
just unit            # run the unit-tests suite
just format-check    # fourmolu -m check (CI invariant)
just hlint           # hlint over src app test
just CI              # mirror the GitHub CI pipeline locally
```

## License

Apache-2.0. See [LICENSE](./LICENSE).
