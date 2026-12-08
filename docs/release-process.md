# Release process

Release-please opens one aggregate PR with independently versioned components. Review that PR through ordinary CI and merge only an exact reviewed head. The thin `release.yml` caller then passes the exact source SHA to workflows `v4.0.0` at `33985994221997b415cfa882ba652e29822d60d3`; no mutable workflow ref is used.

| Artifact | Repository/ref shape | Release identity |
| --- | --- | --- |
| Backend image | `ghcr.io/7k-hiroba/argocd/extension:<version>` | `extension-v<version>` |
| OCI UI remote | `ghcr.io/7k-hiroba/argocd/extension-ui:<version>` | `ui-v<version>` |
| OCI chart | `ghcr.io/7k-hiroba/argocd/charts/argocd:<version>` | `chart-argocd-v<version>` |
| App package | `ghcr.io/7k-hiroba/argocd/catalog/argocd:<version>` | `package-argocd-v<version>` |
| Observability pack | `ghcr.io/7k-hiroba/argocd/catalog/observability-pack:<version>` | `package-observability-pack-v<version>` |
| Scaffold template | `ghcr.io/7k-hiroba/argocd/templates/argocd-application:<version>` | `template-argocd-application-v<version>` |
| Artifact-bound smoke suite | `ghcr.io/7k-hiroba/argocd/smoke/argocd:<chart-version>` | Evidence bound to its chart target; not an independent release-please component |

The v4 plan validates source metadata and generated outputs, then selects every configured component whose release tag is absent. The `release` environment is the single publication approval. Selected builders run in parallel: each creates or byte-compares an immutable OCI artifact, signs the exact digest with cosign, and attaches native SLSA provenance. Finalization creates ordinary GitHub tags/Releases at the same source SHA after every selected publisher succeeds.

An existing OCI version tag is reused only when its content and digest match a fresh build from the exact source. For recovery, rerun the same failed release run and reviewed source under the normal release approval. Never move a tag or replace a digest to make a rerun pass. A byte mismatch requires a new component version through release-please or an explicitly reviewed alternative.

The v4 publisher does **not** move stable/incubating/edge channels, publish `latest`, recreate catalog/template OCI indexes, promote admission, or claim deployment readiness. Source `catalog.yaml` and `templates.yaml` remain generated fail-on-diff projections; registry/catalog activation is independent. Existing aliases and indexes are not modified by v4 publication.

GitHub tags/Releases in this flow are ordinary GitHub objects, not gitsign-signed tags. The component tag ruleset remains enforced. If its creation rule rejects the workflow `GITHUB_TOKEN`, an authorized bypass actor must finalize only after all v4 publishers and evidence checks pass; do not weaken the ruleset or substitute the legacy release App.

No GitHub-Release UI asset, classic Helm index, mutable release caller, or mutable deployment pin is produced. Legacy `edge.yml` and `chart-repair.yml` callers were removed with the v4 migration. Failed runs retain their artifacts for same-source recovery; historical tags and Releases remain immutable.
