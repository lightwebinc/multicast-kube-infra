# multicast-kube-infra

[![Lint](https://github.com/lightwebinc/multicast-kube-infra/actions/workflows/lint.yml/badge.svg)](https://github.com/lightwebinc/multicast-kube-infra/actions/workflows/lint.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

> Part of the [**BSV Layered Multicast**](https://github.com/lightwebinc/bsv-multicast) open-source project; see the main repository for the full architecture, design docs, and BRC specifications.

Kubernetes deployment infrastructure for the BSV multicast transaction-distribution stack
(`shard-proxy`, `shard-listener`, `retry-endpoint`, `subtx-generator`). The
BRC-139 announcer (`shard-manifest`) ships as its own chart and is deployed
alongside participants; see [`docs/architecture.md`](docs/architecture.md).

![An operator runs multicast-kube-infra to bring up a cluster, the platform addons and the multicast application charts, in that order](docs/figures/three-layers.svg)

This repo is **distribution-agnostic**: the cluster bring-up lives under
`distributions/<dist>/`, while the platform addons (`platform/`) and the application
layer (`apps/`) consume only a `KUBECONFIG`. The shipped distribution is **k0s**.

## Quickstart (k0s reference)

```bash
# 1. Copy and edit examples; these files are .gitignored. (k0sctl.yaml is not
#    copied: bootstrap renders it from k0sctl.yaml.example on every run.)
cp distributions/k0s/hosts.example.env       distributions/k0s/hosts.env
cp distributions/k0s/k0s-config.yaml.example distributions/k0s/k0s-config.yaml
cp apps/environments/production.yaml.example apps/environments/production.yaml

# 2. Bring everything up.
make all

# 3. Verify.
make verify
```

`make all` runs `preflight → bootstrap → platform → apps → verify`. All targets are
idempotent; re-running converges to desired state.

## Layout

| Path | Contents |
|---|---|
| `distributions/k0s/`     | k0sctl-driven cluster bootstrap. SSH host list. |
| `platform/cni/`          | Calico (default), Cilium, kube-router options. |
| `platform/multus/`       | Multus CNI install. |
| `platform/nads/`          | `NetworkAttachmentDefinition` templates (`mcast-fabric`, `bgp-transit`, `bgp-ibgp`, `mcast-vf`). |
| `platform/sriov/`        | SR-IOV device plugin + CNI for the data-plane perf pool (opt-in via `ENABLE_SRIOV=true`). |
| `platform/secrets/`      | External Secrets Operator + `ClusterSecretStore` template. |
| `apps/`                   | Helmfile composing the data-plane charts (proxy/listener/retry/subtx-gen). |
| `scripts/`                | Operator entry points (called from the Makefile). |
| `docs/`                   | Architecture, quickstart, networking, secrets, ops, troubleshooting. |

## Defaults

- **Distribution**: `DIST=k0s`
- **CNI**: `CNI=calico` (alternatives: `cilium`, `kube-router`)
- **Networking mode** (per app chart): `multus` with macvlan over the dedicated fabric NIC

Override on the command line:

```bash
make platform CNI=cilium
make apps     ENV=production
```

## Secrets posture

External Secrets Operator (ESO) is installed as a platform addon. A
`ClusterSecretStore` template is shipped at `platform/secrets/cluster-secret-store.example.yaml`
with no provider wired; operators choose Vault, AWS Secrets Manager, GCP Secret Manager,
etc. See `docs/secrets.md` for guidance. Bootstrap secrets (k0s join tokens, registry
credentials) are kept out of Git via `*.example` templates and `.gitignore`.

## See also

- [`docs/architecture.md`](docs/architecture.md): repo philosophy and contracts
- [`docs/quickstart-k0s.md`](docs/quickstart-k0s.md): 10-minute walkthrough
- [`docs/networking.md`](docs/networking.md): Multus, CNI choices, BGP-ready notes
- [`docs/operations.md`](docs/operations.md): day-2 (upgrade, scale-out, drain)
- Upstream architecture: [`bsv-multicast/DESIGN.md`](https://github.com/lightwebinc/bsv-multicast/blob/main/DESIGN.md)

## License

Apache 2.0; see [LICENSE](LICENSE).
