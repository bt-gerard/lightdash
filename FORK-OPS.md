# Fork Operations Runbook

Step-by-step instructions to sync `lod-metrics` with upstream and publish a
new image to Artifact Registry. Context and design: `FORK.md`.

Expected time: ~20–30 min, mostly waiting on tests and the image build.
Frequency: weekly (or whenever you want upstream fixes).

## Prerequisites (once per machine)

- Remotes: `origin` = `bt-gerard/lightdash`, `upstream` =
  `lightdash/lightdash` (`git remote -v` to check).
- Node from `.nvmrc` (24.x since 3.3xx) via fnm, pnpm via corepack:
  ```bash
  eval "$(fnm env)" && fnm use --install-if-missing
  ```
- `sfw` (Socket Firewall) installed: `npm i -g sfw`.
- `git-secrets` installed: `brew install git-secrets`. The pre-commit hook
  hard-fails without the binary. Never commit with `--no-verify` — it skips
  the secrets scan AND lint-staged.
- Recommended (machine-local, no repo diff): upstream's pattern registration
  is buggy — the Google patterns are fused into one dead regex and no
  private-key pattern exists despite the script's comment. Register working
  ones once per machine:
  ```bash
  git secrets --add 'ya29\.[0-9A-Za-z_-]+'
  git secrets --add 'AIza[0-9A-Za-z_-]{35}'
  git secrets --add 'BEGIN[[:space:]][A-Z[:space:]]*PRIVATE[[:space:]]KEY'
  ```
  (No literal spaces in patterns — git-secrets word-splits when combining.)
- Git hooks only exist after `pnpm install` has run (husky `prepare` script
  sets `core.hooksPath`). A fresh clone or automation env that commits
  before installing has NO pre-commit checks.
- 1Password unlocked — commits are SSH-signed and every rebased commit gets
  re-signed. If 1Password is locked, commits hang or fail.
- `gcloud` authenticated against project `playvalve-main`.

## 1. Preflight

```bash
cd ~/workspace/lightdash
git checkout lod-metrics
git status --short          # must be clean; stash anything uncommitted
git stash -u                # if needed
git fetch upstream --tags
git tag --sort=-creatordate | head -1     # newest upstream release tag
```

Rebase onto the **latest release tag**, not raw `main` — upstream releases
roughly daily so the tag is at most hours behind, and it gives the image a
meaningful version. Everything below uses `$TAG`:

```bash
TAG=0.3404.0   # <- replace with the tag from above
```

Optional: preview the conflict surface without touching anything:

```bash
git merge-tree --write-tree --name-only HEAD $TAG
```

Only files under our diff surface should conflict (`grep -rn "FORK: LOD"
packages/` lists it, plus the generated files and JSON schemas which can't
carry markers).

## 2. Rebase

```bash
git rebase $TAG
```

If it completes with no conflicts, skip to step 3. Otherwise resolve each
stop with the recipes below, then:

```bash
git add <resolved files>
git rebase --continue        # repeat until "Successfully rebased"
```

**Orientation gotcha:** during a rebase the sides are inverted vs a merge —
`--ours` = the upstream base you're rebasing onto, `--theirs` = your fork
commit being replayed.

### Recipe A — source or test files

Keep upstream's surrounding changes and re-apply only our marked additions
(the `// FORK: LOD` hunks). Typical case: upstream added/removed code right
where we appended ours. If upstream *deleted* a block we appended after
(happened with the warehouse-column tests in `translator.test.ts`), keep the
deletion and keep only our block.

### Recipe B — generated files (`packages/backend/src/generated/*`)

Never hand-merge these. Take the upstream side and regenerate:

```bash
git checkout --ours packages/backend/src/generated/swagger.json
CYPRESS_INSTALL_BINARY=0 sfw pnpm install --frozen-lockfile
pnpm generate-api
# sanity check: diff vs upstream must be ONLY our fields
git diff $TAG --stat -- packages/backend/src/generated/
git add packages/backend/src/generated/
git rebase --continue
```

The diff should be ~20 lines (`ignoreDimensions` / `compiledIgnoreDimensions`).
Anything else means regeneration picked up an unrelated local change — stop
and investigate.

### Bail out

If a conflict looks like a real upstream refactor of the query builder (not
a positional clash), abort and treat it as development work, not a sync:

```bash
git rebase --abort
```

The branch is untouched after an abort.

## 3. Reinstall dependencies

Upstream moves the lockfile almost every release. Even if the rebase had no
conflicts:

```bash
CYPRESS_INSTALL_BINARY=0 sfw pnpm install --frozen-lockfile
pnpm generate-api
git status --short   # if generated files changed, commit: "chore: regenerate api spec"
```

(`CYPRESS_INSTALL_BINARY=0` skips the Cypress binary download, which fails
behind sfw's proxy and isn't needed for the sync.)

## 4. Verify

All four gates must pass. No green, no push — ever.

```bash
pnpm -F common build && pnpm -F warehouses build   # backend typechecks against their dist/
pnpm -F common test && pnpm -F common typecheck
pnpm -F backend test && pnpm -F backend typecheck
```

Snapshot policy when the backend suite reports snapshot diffs:

- **Flag-off byte-identity snapshots** (`lodQueries.test.ts`, flag-off cases):
  these assert "our SQL == upstream SQL when LOD is disabled". If upstream
  intentionally changed base SQL generation, re-record (`pnpm -F backend test
  -- -u`) and eyeball the diff — it should mirror an upstream change you can
  point at in their changelog.
- **LOD snapshots** (flag-on cases): a diff means *our feature's output
  changed*. Do not blind-update — review the SQL, understand why, fix or
  consciously accept.

## 5. Bump base version references

```bash
# FORK.md      -> "Upstream release tag: `<TAG>`"
# cloudbuild.yaml -> _UPSTREAM_TAG: '<TAG>'  and reset  _LOD_SUFFIX: '1'
git add FORK.md cloudbuild.yaml
git commit -m "chore: bump fork base to $TAG"
```

(`_LOD_SUFFIX` only increments when re-releasing on the *same* upstream tag,
e.g. after a fork-side hotfix.)

## 6. Push

A rebase rewrites history, so this must be a force push:

```bash
git push --force-with-lease origin lod-metrics
```

`--force-with-lease` refuses to clobber the remote if someone else pushed
since your fetch. Never use plain `--force`.

## 7. Build & publish to Artifact Registry

Images land in `us-central1-docker.pkg.dev/playvalve-main/lightdash/lightdash`
tagged `<TAG>-lod.<suffix>` and `<git sha>`.

**Path A — Cloud Build trigger** (once the GitHub connection is set up):
the push in step 6 triggers `cloudbuild.yaml` automatically; the trigger
maps `_GIT_SHA` to `$SHORT_SHA`. Watch it:

```bash
gcloud builds list --project playvalve-main --limit 3
```

**Path B — manual submit** (works today, no trigger needed). `SHORT_SHA` is
empty on manual builds, so pass `_GIT_SHA` explicitly:

```bash
gcloud builds submit \
  --project playvalve-main \
  --config cloudbuild.yaml \
  --substitutions _GIT_SHA=$(git rev-parse --short HEAD) \
  .
```

The build uses BuildKit on an `E2_HIGHCPU_32` machine, ~30 min, 1 h timeout.
The upload filter is `.gcloudignore` (fork-owned): it includes `.gitignore`
but re-includes the tracked `AGENTS.md` files — without them the backend
postbuild fails on the `SKILLS.md` symlinks.

**Docker Hub bases.** Docker Hub rate-limits Cloud Build's shared IPs (429),
and `mirror.gcr.io` passes cache misses through to it. So the first build
step points the Dockerfile's Docker Hub images (`dockerfile` frontend,
`duckdb`, `node`, `python`) at copies in `${_AR}`. When a sync changes one
of those tags or digests, copy the new one from your machine first:

```bash
docker buildx imagetools create \
  --tag us-central1-docker.pkg.dev/playvalve-main/lightdash/<name>:<tag> \
  docker.io/<image>:<tag>[@<digest>]
```

Confirm the image exists:

```bash
gcloud artifacts docker images list \
  us-central1-docker.pkg.dev/playvalve-main/lightdash/lightdash \
  --include-tags --limit 5
```

## 7b. Publish the CLI to Artifact Registry

Publish the CLI from the same commit as the image, with the same suffix as
`_LOD_SUFFIX` in `cloudbuild.yaml`:

```bash
fnm use
scripts/publish-fork-cli.sh <suffix>     # e.g. 1 -> <TAG>-lod.1
```

It sets the version on `@lightdash/common`, `@lightdash/warehouses` and
`@lightdash/cli`, builds them, and publishes all three to
`https://us-east1-npm.pkg.dev/playvalve-data-dev/lightdash-npm/` (pnpm turns
`workspace:*` into the exact version). Then it installs the CLI from the
registry into a temp folder and checks the version and `ignoreDimensions`. Last,
it tags the commit `cli-<version>` and pushes the tag. The `package.json`
changes are reset; nothing to commit.

Needs `artifactregistry.writer` on `playvalve-data-dev` (data-engineering has
it). Versions are immutable: a rebuild needs a new suffix.

Then bump the `@lightdash/cli` pin in the consumer repos (exact version, plus
the lockfile).

## 8. Deploy (Cloud Run)

Two production services run the fork, both with `LIGHTDASH_LOD_METRICS_ENABLED=true`
(since 2026-09-16). Do NOT `gcloud run deploy` by hand; bump the image in
terraform, one PR per repo:

| Instance | Cloud Run service | Repo / file | What to bump |
|---|---|---|---|
| Playvalve (lightdash.bluetile.com) | `lightdash-test` in `playvalve-data-dev` | `playvalve-terraform-infra/projects/playvalve-data-dev/lightdash.tf` | variable `lightdash_image_tag` default → `<TAG>-lod.<suffix>` |
| BestPlay (lightdash.bestplay.app) | `lightdash` in `bestplay-dev` | `bestplay-terraform-infra/projects/bestplay-dev/lightdash.tf` | the `image = ".../lightdash:<TAG>-lod.<suffix>"` line |

```bash
terraform plan   # review: only the Cloud Run image (and, on Playvalve, the
                 # pre-deploy backup null_resource) should change
terraform apply  # Playvalve runs `gcloud sql backups create` first; on BestPlay
                 # take one by hand before applying:
                 # gcloud sql backups create --instance=lightdash-db --project=bestplay-dev
```

Before any apply on these Cloud Run v2 services, confirm `invoker_iam_disabled`
and `default_uri_disabled` are still in code (they are, since 2026-08-27); a
provider older than those arguments silently resets them. Upgrades run the
Lightdash DB migrations on first start of the new revision, so the backup is the
rollback lever, not the old image tag.

Smoke test after deploy: `curl -s https://<domain>/api/v1/health` reports the
new version; open an LOD chart (a metric with `ignore_dimensions`, e.g.
`unique_sessions_any_slice` on the Block Blitz admon funnel explore) and check
the compiled SQL contains `lod_base` / `lod_1` CTEs, and that a non-LOD chart
still runs.

## Rollback

- **Mid-rebase:** `git rebase --abort` — nothing changed.
- **After force-push, before deploy:** the old branch tip is in `git reflog`
  (`lod-metrics@{1}`); `git push --force-with-lease origin <old-sha>:lod-metrics`.
- **After deploy:** point Cloud Run back at the previous image tag — old
  images stay in Artifact Registry, that's the primary rollback lever. A bad
  sync never needs to be fixed under time pressure; redeploy the last good
  tag and fix the branch calmly.
