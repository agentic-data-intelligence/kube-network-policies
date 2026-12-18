# Changes in this fork

This is Agentic Data Intelligence's fork of
[kubernetes-sigs/kube-network-policies](https://github.com/kubernetes-sigs/kube-network-policies), licensed under
Apache 2.0 like upstream. Our changes live only on the `adi/*` branches. `main` is upstream's `main`, unchanged.

## Our code vs upstream's

- **Upstream base:** [`f2b3419`](https://github.com/kubernetes-sigs/kube-network-policies/commit/f2b341915cb8a0f1fc40be9368c0afe19eaf62c2)
  (upstream `main` on 2026-12-05, "Merge pull request #457").
- **Commits on top of it:** only the ones listed below, plus the commits that change this file.
- **Everything else is upstream's, unchanged.** To see exactly what we changed:
  `git diff f2b341915cb8a0f1fc40be9368c0afe19eaf62c2 adi/fix-447`.

## Changelog

### 2026-12-18: `adi/fix-447`, conntrack labels before the policy engine is ready

- **Commit:** `75acbc3`, "dataplane: enable the conntrack labels before the policy engine is ready".
- **Author:** Tino Fernandez Traba <tino@agentic-data.com>.
- **Files:** `pkg/dataplane/controller.go` and its test, `pkg/dataplane/controller_test.go`.
- **Issue:** [kubernetes-sigs/kube-network-policies#447](https://github.com/kubernetes-sigs/kube-network-policies/issues/447).
- **Why:** the kernel adds the conntrack labels extension to a connection only when the connection is created, and
  only while a `ct label set` rule is loaded in its network namespace. Upstream loads that rule with the first sync,
  after the policy engine is ready. Connections that pods open while the agent waits for the engine never get the
  extension. Their label can't be set later, so every packet of such a connection is queued and judged again for as
  long as it lives. A destination allowed only by a `domainNames` peer is then denied once its DNS answer expires,
  and the long-lived connection stalls.
- **What changed:** before waiting for the policy engine, the agent loads a regular chain, `ct-labels`, holding a
  `ct label set` rule. No hook jumps to it, so the rule never matches a packet, but while it is loaded the kernel adds
  the extension to every new connection. Every sync keeps the chain. If the engine never becomes ready, the agent
  now runs its usual shutdown, which removes its table unless `--fail-open` is set.
- **Upstream:** not proposed yet.

### 2026-12-18: `adi/fix-447`, upstream's pending golang.org/x/net bump

- **Commit:** `dc2acd9`, "build(deps): bump the golang-x group with 2 updates", a cherry-pick (`-x`) of upstream's
  [`3986ce4`](https://github.com/kubernetes-sigs/kube-network-policies/commit/3986ce4d8978969f347df882dfb9ca07fb235627),
  Dependabot's [kubernetes-sigs/kube-network-policies#461](https://github.com/kubernetes-sigs/kube-network-policies/pull/461),
  open upstream. Upstream's code, not ours.
- **Files:** `go.mod`, `go.sum`: `golang.org/x/net` 0.63.0 to 0.64.0, `golang.org/x/sys` 0.50.0 to 0.51.0,
  `golang.org/x/crypto` 0.59.0 to 0.60.0.
- **Why:** our image build refuses fixable CRITICAL or HIGH vulnerabilities, and `golang.org/x/net` 0.63.0, linked into
  the agent, has two HIGH ones fixed in 0.64.0 (CVE-2026-97044, CVE-2026-97047).
- **Drop it** once upstream merges #461 and this branch is rebased onto it.

## Images

We build the `npa-v1alpha2` agent image from a pinned commit of this branch, with upstream's `Dockerfile` and
`--build-arg TARGET_BUILD=npa-v1alpha2`, as upstream's `make image-push-npa-v1alpha2` does. Its tag is upstream's
format plus `-adi-fix447`. The build is `agentic-data-intelligence/kubernetes_platform`'s
`.github/workflows/build-kube-network-policies.yaml`.
