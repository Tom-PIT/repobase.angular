## Which branch to target

| Change | Branch from / PR into |
|---|---|
| Feature, refactor, or a bug not in an open release's scope | `dev` (`feature/…`, `fix/<JIRA-ID>-<name>`) |
| Bug found in an RC, Jira fix version `<Component> <version>` | `release/<version>` (`fix/<JIRA-ID>-<name>`) |
| Production bug in a released version | hotfix release branch cut by the PM from `v<version>` (`hotfix/<JIRA-ID>-<name>`) |
| RC red at "Fetch pinned dependencies" | `release/<version>`, fix `dependencies.lock.json` |

A release branch is feature-frozen: only bug fixes, stabilisation, release docs and urgent release-specific changes. A PR into it needs the Jira key in the title and at least one approval. If the change has no fix version for that release, it goes to `dev`.

## When you branch from a release branch

Remind the developer every time: **the fix must also reach `dev`.** After the release-branch PR merges, open a second PR with the same change into `dev` (cherry-pick), with the same Jira key. The back-merge at `final` comes too late for work continuing on `dev`, and a hotfix branch may never be finalised.

## Builds

Do not create or run builds (e.g. `dotnet build`) unless I explicitly ask for it.

Do not use a build as a self-verification step after writing or editing code on your own initiative.