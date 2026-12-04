# Provider integration design

A provider checkout owns the model catalog configuration for one endpoint and pins the engine it runs. Copy-in makes the shared source visible in each update diff and keeps the provider's files outside the replacement directory. [Update procedure](SYNC.md)

The engine decides the available inventory. Pi and OpenCode use that inventory to send requests through their native SDKs.

```mermaid
flowchart LR
    Upstream[Tagged upstream release] --> Engine[Copied engine]
    Pack[Provider pack] --> Engine
    Catalog[Provider model catalog] --> Engine
    Engine <--> Snapshot[Last valid inventory]
    Engine --> Pi[Pi adapter]
    Engine --> OpenCode[OpenCode adapter]
    Pi --> Chat[Provider chat routes]
    OpenCode --> Chat
```

## Inventory

A valid live response replaces the inventory, including a valid empty list. On a discovery failure, the runtime keeps the last valid snapshot for the provider connection. A pack can supply a small fallback for the first startup. Explicit live checks fail on discovery errors.

A pack declares fields or decodes provider-specific records. Context and output limits track their sources independently. Chat capabilities come from the catalog or pack, with conservative defaults when evidence is missing. [Thinking policy](THINKING.md)

For a provider with multiple protocols, normalized models carry the selected native API. Models with unsupported routes stay outside both pickers. A provider can define its own catalog reader to combine multiple catalog views before normalization.

A normalized model can also carry `requestHeaders`: headers the provider requires on every call for that model. Both projections apply them, so a per-model wire guarantee stays a catalog fact rather than an adapter special case.

## Acceptance

- A fresh generated checkout can install from its lockfile, discover a fixture, and send a streamed chat from both native hosts.
- A catalog change removes retired models. An empty live result and a failed discovery produce different observable outcomes.
- A compatible engine update and rollback preserve provider files. A failing update restores the previous engine and pin.
- Guts AI, CommandCode, and 9Router exercise the provider contracts. Any live chat verification uses a model with confirmed zero input and output rates. The fixture path covers the same contracts when a provider offers no usable free model.

## Accounts and quota

Quota is per account, but a host wants one row per product. Pooling therefore
lives in the catalog (`aggregateQuotaAccounts`), where it can see every account
a hook returned and weight the absolute `used`/`limit` amounts exactly;
percentages alone can only be averaged, which is wrong once allowances differ.
The contract keeps only the shape and the label rule, because the label is
protocol surface: T3 renders `window.label` alone, so `quotaWindowLabel` names
the provider there and every pack spells it the same way.

A vendor that issues a separate credential for account reads declares
`quotaAuth`; the catalog resolves it before calling the hook, so the hook keeps
the one `HookContext` shape.
