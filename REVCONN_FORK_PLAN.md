# Revconn Cloud Console: fork work plan

## Baseline and upstream

- Repository: Revconn-ltd/revconn-cc
- Upstream: https://github.com/glincker/levelrail
- Baseline commit: `8110be365092efbf27e4f8924a469fe82f46bac5`
- Development branch: `revconn/develop`
- Preserve `main` as the original code reference until a reviewed synchronization or release changes it.
- GitHub fork metadata supplies the upstream link. In local clones, add a remote named `upstream` for `glincker/levelrail`.

## License and asset review

- Code license: Apache-2.0 for code.
- Keep LICENSE, NOTICE and copyright notices; document significant changes and visibly credit Levelrail with https://levelrail.com in README and the product about page. Levelrail names, logos and docs/assets/brand are excluded from Apache-2.0; replace them with independently created Revconn assets before distributing a modified product. Audit font OFL terms, Go, Rust and npm dependencies. Map control-plane API, tenants, deployments and identity to RDS contracts without changing production infrastructure.
- Inventory direct and transitive dependencies from lockfiles and manifests. Record license, provenance and notices for redistributable assets. This review is incomplete until each shipped asset and dependency is checked.

## Rebrand and RDS integration

1. Inventory source names, package names, URLs, environment variables, UI copy, graphics and generated artifacts. Record compatibility and migration impact before edits.
2. Define product identity and RDS interfaces against the actual RDS architecture and API contracts. Keep source attribution visible where required.
3. Implement product changes in small reviews on `revconn/develop`; test affected packages and the public interfaces they expose.
4. Review configuration, credentials, domains and publisher ownership before changing deployment or release settings.

## Release gate

- release.yml can publish on v* tags or manual dispatch; additional main, workflow_run and release/** workflows can stage or publish artifacts. Audit GHCR, Docker Hub, npm, Terraform, desktop signing, secrets and runners before any release event.
- Do not deploy, publish packages, push release tags or modify production infrastructure before the configuration, license and asset audit is approved.

## Upstream synchronization

1. Fetch upstream and compare its default branch with baseline `8110be365092efbf27e4f8924a469fe82f46bac5` and the current fork `main`.
2. Review upstream changes for security, licenses, assets, APIs, migrations and workflow changes.
3. Merge or cherry-pick approved changes into a temporary branch from `revconn/develop`; resolve conflicts and run relevant checks.
4. Review and merge into `revconn/develop`. Update this baseline record only after the synchronization is verified.
