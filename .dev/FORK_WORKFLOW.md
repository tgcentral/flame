# Fork workflow (tgcentral/flame)

How changes in this fork get from a branch to the running image on madeleine.

`origin` = `tgcentral/flame` (this fork). Upstream = `pawelmalak/flame`.

## 1. Branch, commit, push

```sh
git switch master && git pull
git switch -c <branch>            # never work directly on master
# ...edit...
git add <files>                   # name files; avoid `git add .` (picks up CLAUDE.md, scanner CSVs)
git commit -m "fix: ..."
git push -u origin <branch>       # -u sets upstream; later just `git push`
```

## 2. Open a PR against the fork (not upstream)

```sh
gh pr create --repo tgcentral/flame --base master --head <branch> \
  --title "..." --body "..."      # or --fill to use commit messages
```

- Without `--repo`, `gh` targets the parent `pawelmalak/flame` → public upstream PR.
- One-off fix so plain `gh pr create` targets the fork: `gh repo set-default tgcentral/flame`
- Web UI equivalent: on the compare page, set **base repository** to `tgcentral/flame`.

## 3. Watch CI

The `Docker image` workflow (`.github/workflows/docker.yml`) builds amd64 + arm64. On PRs it only builds (no push).

```sh
gh pr checks --watch                     # checks for the current branch's PR
gh run list --limit 5                    # recent workflow runs
gh run watch <run-id> --exit-status      # live progress
gh run view <run-id> --log-failed        # logs of failed steps only
```

## 4. Merge (publishes the image)

```sh
gh pr merge <n> --repo tgcentral/flame --squash --delete-branch   # or --merge / --rebase
# With --repo, gh deletes only the remote branch; clean up locally:
git switch master && git pull --prune
git branch -D <branch>                   # -D needed: squash-merged commits aren't ancestors of master
```

Push to `master` → `ghcr.io/tgcentral/flame:latest` + `:sha-<short>`.
Tag `vX.Y.Z` → `:X.Y.Z`. Weekly Monday 04:00 UTC rebuild picks up base-image/Alpine patches.

Manual rebuild (workflow must exist on `master`):

```sh
gh workflow run docker.yml --repo tgcentral/flame
```

## 5. Deploy on madeleine

```sh
docker login ghcr.io -u tgcentral        # PAT with read:packages; skip if the package is public
docker pull ghcr.io/tgcentral/flame:latest
```

Compose image: `ghcr.io/tgcentral/flame:latest` (replaces `pawelmalak/flame:latest`). Redeploy in Arcane, then re-scan.

Package visibility: GitHub → profile → Packages → flame → Package settings.

## 6. Pull in upstream changes

```sh
git remote add upstream https://github.com/pawelmalak/flame.git   # once
git fetch upstream
git switch -c sync/upstream master
git merge upstream/master                # resolve conflicts, then push + PR as above
```

## Notes

- npm ≥ 11 blocks dependency install scripts unless listed in `allowScripts` in `package.json`.
  `sqlite3` is pinned there by exact version; after bumping sqlite3 run
  `npm install-scripts approve sqlite3`, or the native build is skipped and the server won't start.
- Check production deps: `npm audit --omit=dev`

Reference: GitHub CLI manual — https://cli.github.com/manual
