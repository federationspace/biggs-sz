# exa-mcp (retired, phase 1)

The exa-mcp app was retired: Exa is a hosted commercial search API and this
cluster has no Exa account; the self-hosted `searxng` stack replaced it.

Phase 1 (this state): the app manifests are removed and this placeholder
keeps the Kustomization's `path` present in the git artifact, so the
Kustomization reconciles an empty resource set and its `prune: true` deletes
everything it had applied (Deployment, Service, ExternalSecret,
RemoteMCPServer, Agent). No manual cluster cleanup is needed.

Phase 2 (follow-up PR): remove this placeholder and `ks.yaml`, drop the
stanza from `ai-system/kustomization.yaml`; the root Kustomization then
deletes the `exa-mcp` Kustomization object itself.
