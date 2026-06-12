# Scenario fields and bake output layout

## Scenario JSON (schema v1)

Source of truth: `schemas/scenario/v1.schema.json` and the `FromJSON`
instances in `src/Cardano/Testnet/Baker/Scenario.hs`. Unknown keys are
rejected at decode time. Semantic rules beyond the schema are in
`src/Cardano/Testnet/Baker/Validation.hs`.

Top-level object (all required except `synthesis`):

| Field | Type | Notes |
|---|---|---|
| `schemaVersion` | integer | Must be `1`. |
| `scenarioId` | string | `^[a-z0-9][a-z0-9._-]*$`. Stable identifier. |
| `seed` | string | Hex (`^[0-9a-fA-F]+$`); HKDF seed material for all derived keys. |
| `network` | object | `{ networkMagic: int >= 0, networkId: "Mainnet" | "Testnet" }`. |
| `eraSchedule` | object | `{ shelley, alonzo, conway }` activation epochs (int >= 0). |
| `genesis` | object | See below. |
| `pools` | array | >= 1 pool. |
| `faucets` | array | >= 1 faucet. |
| `synthesis` | object | Optional; see below. |

`genesis`: `epochLength` (>= 1), `activeSlotsCoeff` (0 < x <= 1),
`securityParam` (>= 1), `k` (>= 1), `maxLovelaceSupply` (>= 1).

`pool`: `label`, `pledge`, `cost`, `margin` (0..1), `stake`,
`coldKeyLabel`, `vrfKeyLabel`, `kesKeyLabel`, `stakeKeyLabel`. Labels
match `^[A-Za-z0-9][A-Za-z0-9._-]*$`.

`faucet`: `label`, `paymentKeyLabel`, `lovelace` (>= 1), optional
`metadata` (any JSON).

`synthesis`: `enabled` (bool, required), `slotCount` (int >= 1;
**required when `enabled` is true**), `profile` (non-empty string,
optional).

### Semantic validation failures

From `Validation.hs`: empty pools, empty faucets, duplicate pool labels
(case-insensitive), duplicate faucet labels, total faucet funding
exceeding `maxLovelaceSupply`, synthesis enabled without `slotCount`,
non-positive `slotCount`, and empty `profile` string.

## Bake output tree

Written by `src/Cardano/Testnet/Baker/Bake.hs`. The bake stages into a
hidden `.<name>.staging` sibling directory and atomically renames it
into `--out` on success.

```text
<out>/
├── genesis/
│   ├── byron-genesis.json
│   ├── shelley-genesis.json
│   ├── alonzo-genesis.json
│   ├── conway-genesis.json
│   └── config.json
├── pools/<pool-label>/keys/
│   ├── cold.skey   cold.vkey
│   ├── kes.skey    vrf.skey
│   ├── opcert.cert
│   └── stake.skey  stake.vkey
├── utxo-keys/
│   ├── <faucet-label>.skey
│   └── <faucet-label>.addr.info
└── metadata.json
```

With `synthesis.enabled: true` the bake also writes:

```text
<out>/
├── chain-db/            # immutable/, ledger/, volatile/
└── synthesis-report.json
```

`metadata.json` (canonical, key-sorted JSON) contains `scenarioId`,
`schemaVersion`, `bakerVersion`, `bakerCommit`, `inputDigest`,
`artifactDigests` (per relative path, SHA256 base16), `derivationVersion`,
and `createdBy`. It deliberately holds no timestamp or host field.

`synthesis-report.json` contains `schemaVersion`, `scenarioId`,
`scenarioDigest`, `bakerVersion`, `synthesis.{slotCount,profile}`,
`chainDb.{path,bytes,fileCount,packagedBytes}`, and a host-dependent
`observation.{wallTimeMilliseconds,startedAt,completedAt,host}`. Only
the `observation` block is non-deterministic; the
`example-bake-determinism` check (`nix/checks.nix`) diffs everything
else byte-for-byte and strips `observation` before comparing reports.

`.skey` files are written mode `0600`.
