---
releasing_schema: 1
repo: Mifiel/csharp-api-client
default_branch: master
owners: ["@genaromadrid"]
packages:
  - id: api-client
    name: MifielAPIClient
    path: MifielAPI/MifielAPI
    registry: nuget
    registry_url: https://www.nuget.org
    visibility: public
    version_files:
      - path: MifielAPI/MifielAPI/MifielAPI.csproj
        const: Version
    changelog:
      path: CHANGELOG.md
      format: keep-a-changelog
    tag:
      pattern: "v{version}"
      annotated: true
      signed: true
release_tool:
  name: manual
  mode: pr-only
  commands:
    prepare: []
    verify:
      - ["dotnet", "test", "MifielAPI/MifielAPI.sln", "-c", "Release"]
      - ["dotnet", "pack", "MifielAPI/MifielAPI/MifielAPI.csproj", "-c", "Release"]
publish:
  mode: ci-trusted-publishing
  workflow: .github/workflows/publish.yml
  trigger: tag
  environment: release
secrets: []
bot:
  registry_credentials: none
---

# Releasing MifielAPIClient

Pip, Mifiel's release-preparer bot, opens the release PR. This repo has no release-please workflow or config, and no workflow creates tags.

## Steps

1. Squash-merge the release PR.
2. On the merge commit, a maintainer runs:

```sh
git tag -s vX.Y.Z -m "MifielAPIClient X.Y.Z" && git push origin vX.Y.Z
```

The org tag ruleset restricts who can create, move, or delete `v*` tags. It does not verify tag signatures, and the publish workflow does not check them. Signing release tags with `git tag -s` is a process step.

3. Approve the `release` environment deployment.
4. Confirm the version on NuGet.

No GitHub Release.

Never delete or move a pushed tag.

## Secrets and 2FA

- No `NUGET_API_KEY` anywhere: not in repository, organization, or environment secrets.
- `NUGET_USER` is a repository variable (the nuget.org username), not a secret.
- NuGet 2FA stays required on the owner account.
- The NuGet trusted publisher is owner `Mifiel`, repo `csharp-api-client`, workflow `publish.yml`, environment `release`.
