---
"gradle-pnpm-plugin": minor
---

Update default pnpm version to 12.23.0

Builds that do not pin pnpm now run pnpm 12, which brings breaking changes:

- `pnpm-workspace.yaml` must not contain settings pnpm does not recognize; they now fail the build instead of being ignored
- `--frozen-lockfile false` is no longer accepted; use `--no-frozen-lockfile` in task `arguments`
- Git dependencies on GitHub, GitLab and Bitbucket always resolve over HTTPS

See the [pnpm 12 release notes](https://github.com/pnpm/pnpm/releases/tag/v12.0.0) for details. Pin `pnpm.version` or `devEngines.packageManager` to keep using pnpm 11.
