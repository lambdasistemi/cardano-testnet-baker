# The dressing layer

`dress` reshapes a baker output into the per-pool runtime tree a
consumer expects. All IO is in `src/Cardano/Testnet/Baker/Dress.hs`;
the transformation itself is the pure `applyProfile` in
`Dressing/Profile.hs`. The only run-time non-determinism is the clock
reading used for the runtime overrides when `--system-start` is omitted.

## A Profile is four building blocks

`Dressing/Profile.hs` defines:

```haskell
data Profile = Profile
    { profileName     :: Text
    , profileLayout   :: Layout
    , profilePatches  :: [Patch]
    , profileTopology :: Topology
    , profileRuntime  :: RuntimeMold
    }
```

- **Layout** (`Dressing/Layout.hs`) — per-pool directory and host-name
  conventions. Pools are addressed by 1-based `PoolIx`, assigned by
  walking the bake's `pools/` directory in sorted order. The
  antithesis layout uses `p<n>` dirs, `p<n>.example` hosts, `configs/`
  and `keys/` subdirs.
- **Patch** (`Dressing/Patch.hs`) — a typed, named JSON edit pinned to
  a `PatchTarget` (`TargetConfig`, `TargetShelleyGenesis`,
  `TargetAlonzoGenesis`, `TargetByronGenesis`, `TargetConwayGenesis`,
  `TargetTopology`). Patches compose by list concatenation and
  `applyPatches` folds them left-to-right over a target value. Some
  patches read the `RuntimeOverrides` record (e.g. `setSystemStart`).
- **Topology** (`Dressing/Topology.hs`) — a closed sum type of
  connectivity rules. The only constructor today is
  `Ring { ringValency, ringAdvertise, ringTrustable }`; `renderTopology`
  emits the per-pool `topology.json` with access points ordered
  `[previous, next]` (wrapping).
- **RuntimeMold** (`Dressing/Runtime.hs`) — the rule deriving runtime
  fields from a `Now` clock value. `runtimeAlign` is the alignment
  quantum in seconds (antithesis: 120). `runtimeOverrides` floors the
  clock to that boundary and yields both the UNIX seconds and the ISO
  string.

## The antithesis-configurator profile

`Dressing/Profiles/AntithesisConfigurator.hs` composes the building
blocks to reproduce the bash configurator's output. Its patch list, in
application order:

1. `dropGenesisHashes` — drop `AlonzoGenesisHash`, `ByronGenesisHash`,
   `ConwayGenesisHash`, `ShelleyGenesisHash` from `config.json`
2. `dropHasEKG` — drop `hasEKG`
3. `dropMapBackends` — drop `options.mapBackends`
4. `setPeerSharing True` — set `PeerSharing: true`
5. `setLedgerDBInMemory` — set `LedgerDB: { Backend: "V2InMemory" }`
6. `bumpAlonzoExUnits` — `maxTxExUnits` → 14M mem / 14B steps,
   `maxBlockExUnits` → 80M mem / 64B steps (`alonzo-genesis.json`)
7. `setSystemStart` — write `systemStart` into `shelley-genesis.json`
8. `setByronStartTime` — write `startTime` into `byron-genesis.json`

Layout: `p<n>` dirs / `p<n>.example` hosts. Topology: `Ring` valency 2,
advertised, trustable. Runtime: 120-second alignment.

## Dressed output tree (N pools)

```text
<out>/
├── p<n>/configs/{config.json, topology.json,
│                 alonzo-genesis.json, byron-genesis.json,
│                 conway-genesis.json, shelley-genesis.json}
├── p<n>/keys/{kes.skey, vrf.skey, opcert.cert}    # mode 0600
└── utxo-keys/...                                  # passed through
```

## Adding a new profile

Construct a `Profile` value from the public building blocks (reuse
`antithesisLayout`/`antithesisTopology` or write your own) and add it to
the `dressProfiles` map in `Dress.hs` so the CLI can select it by name.
No existing module needs to change — that composability is the reason
the layer exists (see `specs/003-dressing-profile-substitution/spec.md`).
The CLI's `dress --profile` looks the name up in that map and reports
`unknown profile: <name>` with the known set on a miss.
