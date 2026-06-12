# Repository Agent Guide

## What this repo is

`cardano-testnet-baker` is a Haskell CLI that turns a declarative
**scenario JSON** into a deterministic, reproducible set of Cardano
testnet artifacts (Byron/Shelley/Alonzo/Conway genesis, a node
`config.json`, per-pool keys, faucet keys, and a digest `metadata.json`),
optionally driving the stock upstream `db-synthesizer` to add a
`chain-db/` seed. A separate `dress` step rewrites a baker output into
the per-pool runtime layout a consumer expects (the built-in
`antithesis-configurator` profile). The project is built with
haskell.nix on GHC 9.12.3 against cardano-node 10.7.1-aligned packages
from CHaP, and developed spec-first (see `specs/`).

## How to work here

All commands run inside the Nix dev shell. Use the `just` recipes
rather than raw `cabal`/`nix` invocations.

- Enter the dev shell: `nix develop`
- Build everything (fast, `-O0`): `just build`
- Run the unit tests: `just unit` (or `just unit "<match>"`)
- Format check (CI invariant): `just format-check`
- Lint: `just hlint`
- Validate the committed example scenarios: `just validate-scenarios`
- Mirror the full CI pipeline locally: `just CI`
- Run the CLI: `nix run . -- <command>` (e.g.
  `nix run . -- scenario validate examples/scenarios/local-fast.json`)
- List every recipe: `just --list`

Scope notes: the codebase is Hackage-ready (`cabal check` clean),
`-Werror` with the canonical warning set, Fourmolu (70-char limit,
leading commas/arrows, 4-space indent), HLint clean. Every
asset-producing change must pass the Docker Compose acceptance flow
before merge. Releases use Conventional Commits.

## Skills

Activatable procedures live under `skills/`. Load the one whose
description matches your task.

- `skills/cardano-testnet-baker-guide/` — repository map, build/test/run
  commands, where each feature lives in the source, verified CLI usage
  for `scenario validate` / `bake` / `dress`, and pointers for
  answering common user questions about this project.
