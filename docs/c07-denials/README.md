# C-07(b): claims that must be denied

**Note, 2026-11-29.** These three files are the record of C-07(b) as M2 ran it
on the Crossplane engine, on 2026-09-16 and 2026-09-17. They are Crossplane
`Database` objects, and the XRD that denied them left platform-config's `main`
in M2b (it remains on the branch
[`crossplane`](https://github.com/platform-factory/platform-config/tree/crossplane)).
The text below is that record. Today a database claim is a key in
`claims.yaml`, its schema is `charts/claims/values.schema.json` in
platform-config, and [`.github/checks/must-fail.yaml`](../../.github/checks/must-fail.yaml)
holds the claims this repo's PR check must refuse. Nothing applies these files
now.

Three deliberately bad `Database` claims, each denied by a different rule in
the XRD schema (ADR-0014: the schema denies first). They were never applied
from `k8s/`; the test applied them by hand and recorded the message the
developer saw at each of the three surfaces: the CLI validator, the API
server, and Argo CD.

| File | What is wrong | Which rule denies it |
|---|---|---|
| `wrong-region.yaml` | `region: europe-west1` | the `region` enum |
| `oversized.yaml` | `size: XL` | the `size` enum |
| `cel-size-tier.yaml` | `size: L` with `tier: standard` | the CEL rule "size L only for critical" |

The oversized claim is also the answer to "what about a raw machine type?":
the schema has no field that could carry one, so `tier: db-custom-64-245760`
is an unknown field and is rejected before the enum is even consulted.
