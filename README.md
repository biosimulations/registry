# registry (archived)

**Archived 2026-10-25. Not maintained.** This repository held one file, `registry.json`: a flat list of the packages
(name, version, PyPI or conda-forge) installed into the shared simulator image that
[compose-api](https://github.com/biosimulations/compose-api) runs process-bigraph documents in.

It is no longer the source of that list:

- compose-api stopped fetching it on 2026-09-22 and keeps a pinned, reviewed copy, which has since gained packages this
  file never had (biosim-toolkit, pyvcell).
- What may run, and why, is compose-api's registry of record,
  [`compose_api/registry/manifest.yaml`](https://github.com/biosimulations/compose-api/blob/main/compose_api/registry/manifest.yaml):
  entries with their module roots, curation level and evidence.
- What each environment actually contains is recorded per environment version (its lock, installed packages and
  interfaces), served at `GET /registry/environments/{name}/versions` and described in
  [docs/plan-environment-versions.md](https://github.com/biosimulations/compose-api/blob/main/docs/plan-environment-versions.md).

`registry.json` stays readable here, because pbest's `_default_registry_deps()` still fetches it from the `dev` branch
when `pbest containerize` is given no dependencies.
