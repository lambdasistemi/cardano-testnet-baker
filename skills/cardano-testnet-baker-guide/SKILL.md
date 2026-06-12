---
name: cardano-testnet-baker-guide
description: >-
  Guide for working in the cardano-testnet-baker repository, a Haskell
  CLI that bakes deterministic Cardano testnet artifacts from a scenario
  JSON. Load this when a task mentions cardano-testnet-baker, the
  `scenario validate`, `bake`, or `dress` subcommands, scenario JSON
  (schemaVersion/scenarioId/seed/eraSchedule/genesis/pools/faucets/synthesis),
  the v1 scenario schema (schemas/scenario/v1.schema.json), bake output
  (genesis/, pools/<label>/keys/, utxo-keys/, metadata.json, chain-db/,
  synthesis-report.json), ChainDB synthesis / db-synthesizer, the
  dressing layer (Profile, Layout, Patch, Topology, RuntimeMold,
  antithesis-configurator, p1/p2/p3 runtime trees), compose acceptance
  (just acceptance-*), determinism checks, or the Haskell modules under
  src/Cardano/Testnet/Baker/. Also load for errors like "scenario
  decode failed", "scenario semantic validation failed", "output
  directory is not empty", "unknown profile", or "ensure db-synthesizer
  is on PATH".
---

# cardano-testnet-baker guide

`cardano-testnet-baker` is a single-package Haskell CLI. It reads a
declarative scenario JSON and produces deterministic Cardano testnet
artifacts; an optional synthesis step adds a ChainDB seed, and a
separate `dress` step reshapes a bake into a consumer's runtime layout.

## Repository map

| Path | Purpose |
|---|---|
| `app/Main.hs` | Thin executable wrapper; calls `runCLI`. |
| `src/Cardano/Testnet/Baker.hs` | Umbrella module re-exporting the public API (note: it does **not** re-export the `Dress`/`Dressing.*` modules). |
| `src/Cardano/Testnet/Baker/CLI.hs` | `optparse-applicative` parser and dispatch for `scenario validate`, `bake`, `dress`, `--version`. |
| `src/Cardano/Testnet/Baker/Scenario.hs` | Scenario JSON model + `FromJSON` (rejects unknown keys). |
| `src/Cardano/Testnet/Baker/Validation.hs` | Semantic checks (`ValidationFailure`). |
| `src/Cardano/Testnet/Baker/Bake.hs` | Bake orchestration: stage → write artifacts → optional synthesis → metadata → atomic rename. |
| `src/Cardano/Testnet/Baker/Genesis.hs` | Renders genesis files + node `config.json`. |
| `src/Cardano/Testnet/Baker/Keys.hs` | Deterministic pool/faucet key derivation (uses `cardano-api`). |
| `src/Cardano/Testnet/Baker/Determinism.hs` | HKDF-SHA256 domain-separated byte derivation from the seed. |
| `src/Cardano/Testnet/Baker/Metadata.hs` | `BakeMetadata`, canonical (key-sorted) JSON, SHA256 digests. |
| `src/Cardano/Testnet/Baker/Synthesis.hs` | `db-synthesizer` runner, bulk credentials, `synthesis-report.json`. |
| `src/Cardano/Testnet/Baker/TextEnvelope.hs` | Cardano text-envelope encoding for keys. |
| `src/Cardano/Testnet/Baker/Dress.hs` | IO orchestrator for `dress`; the only IO in the dressing pipeline. |
| `src/Cardano/Testnet/Baker/Dressing/{Profile,Layout,Patch,Topology,Runtime}.hs` | The pure dressing building blocks. |
| `src/Cardano/Testnet/Baker/Dressing/Profiles/AntithesisConfigurator.hs` | The one built-in profile. |
| `schemas/scenario/v1.schema.json` | Published JSON Schema for scenarios. |
| `examples/scenarios/` | Four scenarios: `local-fast`, `normal`, `antithesis-fast`, `antithesis-master`. |
| `compose/acceptance/` | Single-node (`run.sh`) and multi-pool (`multi/run.sh`, uses `dress`) acceptance harnesses. |
| `nix/` | haskell.nix project (`project.nix`), dev shell, flake checks, `db-synthesizer` (`iog-tools.nix`). |
| `specs/` | Spec-driven design material (001 bake CLI, 002 synthesis, 003 dressing). |
| `test/` | hspec suite mirroring the `src/` module tree. |

See `references/scenario-and-output.md` for the scenario field list and
the exact bake output tree, and `references/dressing.md` for the
dressing building blocks.

## Build, test, run

Run inside `nix develop`. Prefer `just` over raw `cabal`/`nix`.

```sh
just build            # cabal build all --enable-tests -O0
just unit             # run the unit-tests suite (just unit "<match>" to filter)
just format-check     # fourmolu -m check src app test
just hlint            # hlint src app test
just validate-scenarios   # check-jsonschema over the committed examples
just CI               # full local mirror of GitHub CI
```

The flake's default app wraps the executable with `db-synthesizer` on
`PATH`, so `nix run . -- bake` can synthesize without extra setup.
Inspect the pinned synthesizer with `nix run .#db-synthesizer -- --help`.

## Navigating the code

- Entry point is `app/Main.hs` → `Cardano.Testnet.Baker.CLI.runCLI`.
  The three subcommands map to `runScenarioValidate`, `runBakeOptions`,
  and `runDress`.
- A bake is `bakeScenarioWithSynthesisRunner` in `Bake.hs`: it
  validates, checks the output dir is empty, writes into a `.staging`
  sibling, runs synthesis if requested, writes `metadata.json`, then
  atomically renames into place.
- Determinism flows from `Determinism.deriveBytes` (HKDF over the
  scenario `seed`) into `Keys.hs`; canonical JSON + digests live in
  `Metadata.hs`.
- The dressing pipeline keeps all IO in `Dress.hs`; everything else
  (`Dressing/Profile.applyProfile` and the `Layout`/`Patch`/`Topology`/
  `Runtime` values) is pure. The built-in profile is assembled in
  `Dressing/Profiles/AntithesisConfigurator.hs`.
- Tests live under `test/Cardano/Testnet/Baker/` with the same module
  names as `src/`; `test/Spec.hs` is `hspec-discover`.

## Using cardano-testnet-baker

```sh
# validate a scenario (prints "valid scenario: <path>")
nix run . -- scenario validate examples/scenarios/local-fast.json

# bake into a fresh/empty directory (prints "baked artifacts: <dir>")
nix run . -- bake --scenario examples/scenarios/local-fast.json --out /tmp/lf

# dress a bake for the antithesis-configurator profile
nix run . -- dress \
    --baked /tmp/lf \
    --profile antithesis-configurator \
    --out /tmp/lf-runtime \
    --system-start 1700000000   # optional; otherwise wall clock / 120s
```

`bake`'s `--out` must be nonexistent or empty, else it fails with
`output directory is not empty`. `dress` requires a known
`--profile`; the only built-in is `antithesis-configurator`. Acceptance:
`just acceptance-local-fast` / `just acceptance-normal` (single node),
`just acceptance-antithesis-master` / `just acceptance-antithesis-fast`
(three nodes via `dress`).

## Answering questions

- **"What does it produce / what's the output layout?"** — README
  *Usage → Baking* and `references/scenario-and-output.md`.
- **"What goes in a scenario / what fields are valid?"** — the README
  *Scenario schema* section, `schemas/scenario/v1.schema.json`, and the
  `FromJSON` instances in `Scenario.hs`; semantic rules live in
  `Validation.hs`.
- **"Is it deterministic?"** — yes for `bake`; only
  `synthesis-report.json`'s `observation` block and `dress`'s
  `systemStart`/`startTime` are host/clock dependent. See README
  *What is this* and the `example-bake-determinism` check in
  `nix/checks.nix`.
- **"How do I run a multi-pool network?"** — `dress` + the multi-pool
  compose harness; see README *Dressing* / *acceptance* and
  `references/dressing.md`.
- **"How do I add a new consumer profile?"** — construct a `Profile`
  from the `Layout`/`Patch`/`Topology`/`RuntimeMold` building blocks and
  register it in `dressProfiles` (`Dress.hs`); see
  `references/dressing.md`.
- **"What cardano-node version?"** — libraries are pinned to the
  cardano-node 10.7.1 release in `cabal.project`; acceptance uses a
  digest-pinned `ghcr.io/intersectmbo/cardano-node` image.
