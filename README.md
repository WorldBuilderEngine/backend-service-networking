# Service networking

The Omega library in [source](source) reads authored service registrations
and resolves API contracts offline. It makes no network calls. The root
application checks [the saved registry](deploy/k8s/registry.json) from the
repository root. It never deploys anything.

```sh
omega run --run-directories-readonly "$PWD::/" build.omg
omega build --compare-tests --build-dir target/tests source/build.omg
omega build --build-dir target/bin build.omg
target/bin/registry_check
```

The check requires the read and internal contracts, a registered publish
route and the three named hops with a 128 MiB baseline. It reports the first
missing contract in the broader gateway and storage lists separately.
The saved registry lacks both property-map contracts and both asset-storage
contracts. An offline check cannot certify deployment readiness.

## Library

Add `source` as a path dependency named `service_networking`.
[registry.omg](source/registry.omg) takes the document bytes and caller-owned
slices for routes, hops and rejection-log fields. Call `load` once. Discard the
scratch tables on a zero route count. On success retain the input and use
only the populated table prefixes. Each route contains byte spans for the
contract, service and endpoint. Use `text::view` against the original input.
`resolve` returns a matching route or `Unknown`. [contracts.omg](source/contracts.omg)
covers the 21 original contract names and four requirement groups.

The host supplies inline bytes, file contents or a single-service document.
It also reads runtime values by the environment-variable spans in each hop.
`hop_limit` checks a named hop. `all_limits` requires all limits in registry
order. See [the shared policy](docs/publish-ingress-policy-contract.md).

The reader accepts the canonical key order in the saved JSON, with optional
publish policy, ordinary JSON whitespace and unescaped ASCII tokens. Endpoints
accept HTTP or HTTPS with DNS-style hosts and optional ports 1–65535.
Escapes, embedded whitespace, extra fields and alternate key orders fail
closed. The check app reserves 64 KiB for a document, 128 routes, 16 hops and
32 fields. The package accepts caller-sized tables. The previous general JSON
and environment loader remains in [the last Rust revision](https://github.com/WorldBuilderEngine/backend-service-networking/tree/87766e8).
