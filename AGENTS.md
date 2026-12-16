# AGENTS.md: biggs-sz

Guidance for AI coding agents working in this repository.

## What this repo is

Flux CD GitOps repo for a single k3s homelab cluster (`cluster0`). All desired
cluster state lives here as YAML; Flux reconciles it. There is no app source
code here, only declarative infrastructure.

- `clusters/cluster0/flux-system/`: Flux itself (`FluxInstance` +
  Git/Helm/OCI repository sources).
- `clusters/cluster0/kubernetes/apps/<namespace>/`: applications grouped by
  namespace.
- `docs/runbooks/`, `docs/postmortems/`: operational procedures and incident
  writeups. Read the relevant runbook before node work.
- `renovate.json`: Renovate config. The flux and helm-values managers scan
  `clusters/**.yaml`; automerge is branch-based, dashboard on GitHub Issues.

## The golden rules (read before changing anything)

1. Edit YAML in Git; never mutate the cluster. Use kubectl to inspect live
   state, but make every persistent change here and let Flux converge.
2. Flux tracks `main`. Nothing reconciles until merged to `main`. Do not
   promise a fix is "live" until then.
3. Secrets via External Secrets + 1Password. Never hardcode credentials. Add
   an `ExternalSecret` against ClusterSecretStore `onepassword-connect` whose
   `remoteRef` matches the 1Password item and field names exactly. If the item
   does not exist yet, that is a prerequisite: say so.

## App layout convention

Each app is one or more Flux `Kustomization` resources pointing at raw
manifests:

```
kubernetes/apps/<ns>/<app>/
  ks.yaml        # Flux Kustomization(s); several can share one file
  app/           # raw manifests (Deployment, HelmRelease, ExternalSecret, ...)
```

- `ks.yaml` sets `targetNamespace: <ns>`, `prune: true`, `wait: false` (use
  `wait: true` only where a dependent Kustomization needs health gating, e.g.
  `lan-dns` after `k8s-gateway`),
  `path: ./clusters/cluster0/kubernetes/apps/<ns>/<app>/app/`, and
  `commonMetadata.labels.app.kubernetes.io/name: <app>`.
- The `app/` directory holds raw manifests with **no inner
  `kustomization.yaml`**; Flux builds the directory directly. Exceptions exist
  where a generator is needed (e.g. `games/worldofpunchout` packs its static
  site with a `configMapGenerator`); such a file must set `namespace:` so the
  hashed ConfigMap name is rewritten into the Deployment.
- Multi-stage apps put several Kustomizations in one `ks.yaml` with
  `dependsOn` for ordering (see `cert-manager`: chart first, then issuers).
- The `<ns>/kustomization.yaml` lists each app's `ks.yaml`; add new apps there.
- A **new namespace directory** needs no central registration: the root Flux
  Kustomization (path `clusters/cluster0`) auto-discovers
  `apps/<ns>/`. It does need its own `kustomization.yaml` listing
  `namespace.yaml` plus each app `ks.yaml`; without one, Flux recurses into
  `app/` and a single unknown kind fails the whole dry-run.

## Cluster specifics that bite

- **Nodes**: `control-00` (single k3s control plane, also the NAS host),
  `worker-00`, `worker-01`, `worker-02`, and the GPU node `ai-00` (below).
  `worker-05` was retired; stale references to it and to `control-01` are
  bugs, not history.
- **GPU node `ai-00`** (`192.168.2.90`, 2x Radeon AI PRO R9700 32 GB, no Ceph
  OSD) is tainted `amd.com/gpu=present:NoSchedule` and labelled
  `biggs.sz/role=ai`. Both come from `/etc/rancher/k3s/config.yaml` on the
  node, not from Git, so only pods that tolerate the taint land there; a
  DaemonSet that should run on every node needs the toleration (NFD worker and
  victoria-logs-collector carry it; Cilium and node-exporter tolerate
  everything).
  - GPU resources: the ROCm plugin (`kube-system/amd-gpu-device-plugin`) runs
    with `product` naming, so the R9700s are **`amd.com/gpu-ai-pro-r9700`**
    (2). The board's iGPU stays enabled because it drives the console HDMI; it
    appears as plain `amd.com/gpu` (1) and nothing may request it. Never
    request bare `amd.com/gpu` on ai-00.
  - `kube-system/generic-device-plugin` adds `squat.ai/uinput` (16) and one
    shared render-node resource per card, `squat.ai/r9700-a` (`0000:03:00.0`)
    and `squat.ai/r9700-b` (`0000:07:00.0`), 8 each, mounted at
    `/dev/dri/renderD200`. They are keyed on `/dev/dri/by-path`, which is
    hardware config: re-check after any slot change. `cardN` numbers shift
    between boots, so never key anything on them.
  - Per-card VRAM is `node_drm_memory_vram_{size,used}_bytes` (node-exporter
    `--collector.drm`). It includes the 512 MiB iGPU; filter the R9700s by
    size (`> 16e9`), not by card name. The series carry no `node` label;
    select ai-00 with `instance="192.168.2.90:9100"`.
- **Local LLM**: `ai-system/radiance` runs the Radiance engine on both R9700s
  (TP=2), OpenAI-compatible on `radiance.ai-system.svc:8000` (engine key from
  1Password `radiance`). The model is the `postBuild.substitute` block in
  `ai-system/radiance/ks.yaml`; clients always ask for model `local`. Every
  substitute value keeps inner quotes (`'"2"'`): Flux substitutes after
  kustomize re-serializes, so a bare number lands as an integer and the
  Deployment apply is rejected (args must be strings). The
  engine's argv parser matches flags exactly and rejects unknown ones: one list
  item per flag and per value, never `--flag=value`. Public ingress is
  `llm.gregbob.net` via agentgateway (`ai-system/agentgateway-ai`), guarded by
  the `llm-api-key` client-token policy (1Password `radiance-model-api-key`).
  Its Secrets live in a separate, health-gated Kustomization the route depends
  on, because the policy fails open while its Secret is missing and
  `*.gregbob.net` is a public wildcard. The chat UI is `ai-system/open-webui`
  (`chat.gregbob.net`), which signs in with Pocket ID itself (password login
  and signup off) and calls Radiance in-cluster with the engine key. Its OAuth
  settings come from the manifest on every start; its other settings
  (connections, default model) are seeded once, then owned by Admin Settings.
- **Game streaming**: `dreamcast/` runs fenrir/direwolf (Moonlight) on ai-00,
  proxied at VIP `192.168.2.11`. It is the AMD port of the biggs.dog stack:
  pinned to the `midilicious/fenrir` fork (P0: `User.spec.gpuVendor`, commit
  `7dcd7d2`), whose CRDs come from the `fenrir` GitRepository (unpruned
  Kustomization) and whose operator/agent/proxy images are the
  `v0.1.8-amd.1` digest pins in the `direwolf-operator` OCI chart. The
  `szkud` User sets `gpuVendor: amd`, which skips the operator's NVIDIA
  game-container env block so VA-API (radeonsi) encodes on the R9700.
  Sessions request the shared card-A resource `squat.ai/r9700-a` (wolf +
  game container, 2 per session of the 8 slots) and each App's `wait-vram`
  init container blocks until Radiance has released card A
  (`/sys/bus/pci/devices/0000:03:00.0/mem_info_vram_used`); the GPU arbiter
  (`dreamcast/gpu-arbiter-*`, a port of biggs.dog's) scales Radiance to 0
  while any `app=direwolf-worker` pod is non-terminal and back to 1 after,
  which is why the Radiance Deployment declares no `replicas`. The game container must
  keep its `resources` at or under the User policy -- the operator validates
  them and they are what the scheduler caps (4 concurrent sessions).
- The control plane hosts media pods on purpose: downloads stage on the
  node's local SSD, then move to the ZFS pool locally instead of over the
  1Gbps network. Most `*arr` apps and `sabnzbd` pin to `control-00`;
  `jellyfin` pins to `worker-02` (Lunar Lake iGPU, `xe` driver, requests
  `gpu.intel.com/xe`) and `plex` to `worker-01` (Raptor Lake iGPU, `i915`
  driver, requests `gpu.intel.com/i915`) for hardware transcoding;
  `silo` pins to `worker-00` (Intel iGPU, `i915` driver, requests
  `gpu.intel.com/i915`) and `continuwuity` pins to `worker-01`.
- **Hermes**: `hermes/hermes` is the personal Hermes agent (migrated
  laptop HERMES_HOME on the `hermes-data` PVC), Matrix-enabled, dashboard at
  `hermes.gregbob.net` behind Pocket ID OIDC. Image: upstream `nousresearch/hermes-agent` v1.0.0, tag+digest
  pinned (switched 2026-12 following biggs.dog cluster1's 3a9c3e1c); the
  harness2 plugin loads from the `hermes-data` PVC install
  (`$HERMES_HOME/plugins/harness2`), the image no longer seeds it.
  - **kubectl in the pod**: the `install-kubectl` init container copies
    kubectl v1.34.2 (cluster0 runs v1.34.3; no 1.34.3 tag upstream) into
    `/opt/data/.local/bin` on the PVC (already on the gateway PATH), and
    the pod's ServiceAccount `hermes` carries read + debug RBAC only
    (`app/rbac.yaml`: get/list/watch on everything incl. secrets, plus
    pods/log, pods/exec, pods/port-forward). No write verbs: persistent
    changes still go through a PR in this repo.
  - **Matrix E2EE caveat**: the E2EE key store is
    `/opt/data/platforms/matrix/store/` on the `hermes-data` PVC
    (`crypto.db` plus sync state). The account's identity and every Megolm
    session live there, so deleting or re-creating the PVC gives the bot a
    fresh E2EE identity on the same device: clients see a key change and
    must re-verify, and encrypted history from before the wipe is
    undecryptable by the bot. `MATRIX_E2EE_MODE` is plain Deployment env
    (a policy string, not a secret); without it the adapter defaults to
    E2EE off and drops every encrypted message, with only a log line to
    show for it. Any future data migration must carry
    `platforms/matrix/store/` in the copied subset.
- **Auth**: `auth/pocket-id` is the OIDC provider (`id.gregbob.net`,
  passkey-only), backed by `cnpg-pocket-id`. Only infrastructure settings
  (URL, DB, encryption key) are in the manifests; Application Configuration
  (signups, session length, email) lives in the admin UI and the database.
  Each OIDC client gets its own PR. Lost admin passkey: `kubectl -n auth exec deploy/pocket-id -- /app/pocket-id
  one-time-access-token <user>` prints a one-hour login link.
- **SSO for apps without their own login**: `auth/oauth2-proxy` (Pocket ID
  client `oauth2-proxy`, sign-in pages at `auth.gregbob.net`, one session
  cookie for `.gregbob.net`, sessions in its own Valkey). To guard a route,
  add an `AgentgatewayPolicy` with `traffic.extAuth` to Service
  `auth/oauth2-proxy:80` path `/oauth2/auth` (copy
  `ai-system/radiance-dashboard/auth/policy-sso.yaml`) and add the
  namespace to `auth/oauth2-proxy/app/reference-grant.yaml`. extAuth fails
  closed (403 when oauth2-proxy is missing or down), but a route without its
  policy is open, so ship the policy in a Kustomization the route depends on.
  Who may sign in is set in Pocket ID (the client's allowed user groups).
- **StorageClasses**: `local-path` (k3s built-in, **default**, node-local SSD),
  `ceph-block` (Rook-Ceph RBD, replicated, node-independent),
  `nfs-storage` (`provisioner: nfs`, shared media volumes from the NAS).
  There is no host-path StorageClass.
- **LoadBalancer IPs come from Cilium**, not MetalLB. `CiliumLoadBalancerIPPool`
  `pool` in `kube-system/cilium/bgp/bgp-config.yaml` hands out
  `192.168.2.6-192.168.2.254`, advertised over BGP to the UDM. Pin a VIP with
  the `io.cilium/lb-ipam-ips` annotation, **not** `spec.loadBalancerIP`. A
  MetalLB HelmRepository source and a live `metallb-system` namespace still
  exist; both are legacy and unused.
  Assigned VIPs: `.7` k8s-gateway, `.8` lan-dns, `.9`
  wildcard-gregbob-net Gateway, `.10` livekit media, `.11` dreamcast
  (Moonlight proxy). The pool overlaps the
  DHCP/node range, so check `kubectl get svc -A -o wide` before giving a node
  or a Service an address in it.
- **Ingress lives in `network/`**: `agentgateway` (the Gateway API
  implementation, Gateway `wildcard-gregbob-net`), `k8s-gateway` (DNS
  authority for the `gregbob.net` zone), `lan-dns` (CoreDNS LAN resolver).
  **There is no cloudflared / Cloudflare Tunnel any more** (removed
  2026-09-13). Public traffic reaches the cluster through a router
  port-forward of 80/443 to the gateway VIP `192.168.2.9`, with Cloudflare
  proxying in front (orange cloud, origin = the WAN IP).
- **HTTPRoute convention**: `parentRefs` names `wildcard-gregbob-net` in
  namespace `network` **by name only**, no `sectionName`. The Gateway's
  listeners allow routes from all namespaces.
- **Remote access** is a WireGuard VPN on the UDM, not an in-cluster
  component. NetBird was removed (2026-09-13); a `wireguard` namespace and a
  `wireguard` HelmRepository source survive as legacy with no manifests
  behind them.
- **TLS**: cert-manager with the `letsencrypt-prod` ClusterIssuer via
  Cloudflare DNS-01. One `Certificate`, `wildcard-gregbob-net` in `network`,
  covers `*.gregbob.net` and the apex.
- **Monitoring is VictoriaMetrics, not Prometheus.** Scrape with
  `VMServiceScrape` and alert with `VMRule`; vmagent and vmalert run
  `selectAllByDefault: true`, so objects in any namespace are discovered.
  There is no Prometheus operator. Of its CRDs, only `PrometheusRule` is
  installed (`observability/prometheus-operator-crds`), so charts can ship
  upstream alert rules that the VM operator converts to `VMRule`s. Leave the
  `ServiceMonitor` CRD off: it would make charts (volsync, Rook) emit
  ServiceMonitors that duplicate the existing VMServiceScrapes. Adding any
  `monitoring.coreos.com` CRD needs a VM operator restart (bump
  `victoria-metrics-operator.podLabels.prometheus-crds-revision`). Alerts route
  to Matrix via `matrix-alertmanager-receiver`.

## Validation

There is no CI build. Validate before pushing:

```sh
# Render a namespace root (catches YAML + reference errors)
kubectl kustomize clusters/cluster0/kubernetes/apps/<ns>

# Live state
kubectl get kustomizations -n flux-system
flux get sources all
```
