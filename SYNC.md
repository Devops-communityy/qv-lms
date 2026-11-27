# Syncing qv-lms with upstream frappe/lms

`Devops-communityy/qv-lms` is a public fork of [frappe/lms](https://github.com/frappe/lms)
(AGPL-3.0). It is kept **almost identical** to upstream. All Quantum Vector behaviour lives in the
`qv_custom` app.

## Branch model

| Branch | What it is |
|---|---|
| `qv-stable` (default) | Upstream release tag + the QV ops commit (this file, `.qv/UPSTREAM_PIN`, `.github/workflows/upstream-check.yml`). **Nothing else.** |
| `develop` etc. | Upstream branches, untouched |

The QV ops commit only **adds** files that upstream doesn't have, so it never conflicts and can be
replayed onto any new tag.

Current pin: see [`.qv/UPSTREAM_PIN`](.qv/UPSTREAM_PIN).

## Compatibility matrix (update on every sync)

| qv-stable based on | frappe | payments | frappe_docker | Python | Node |
|---|---|---|---|---|---|
| lms `v16.4.0` | `v16.61.0` | `v16.0.1` | `v4.3.0` | 3.14 | 24 |

To find the matching versions for a new LMS tag, read `[tool.bench.frappe-dependencies]` in that
tag's `pyproject.toml`, then pick the newest frappe and payments **tags** in that range.

## Upgrade process

The weekly `upstream-check` workflow opens an issue labelled `upstream-release` when a new tag
appears. Then:

### 1. Fetch upstream tags

```bash
git clone git@github.com:Devops-communityy/qv-lms.git && cd qv-lms
git remote add upstream https://github.com/frappe/lms.git   # once
git fetch upstream --tags
OLD=$(cat .qv/UPSTREAM_PIN)        # e.g. v16.4.0
NEW=v16.5.0                         # tag from the issue
git log --oneline "$OLD..$NEW" | wc -l   # how much changed
```

### 2. Build the new qv-stable from the new tag

```bash
git checkout qv-stable
git tag "qv-stable-$OLD" qv-stable           # keep the old base for rollback
git rebase --onto "$NEW" "$OLD" qv-stable    # replays only the QV ops commit(s)
echo "$NEW" > .qv/UPSTREAM_PIN
git commit -am "chore: pin qv-stable to frappe/lms $NEW"
git push origin "qv-stable-$OLD"
git push --force-with-lease origin qv-stable
```

If the rebase reports a conflict, someone has committed a core change to `qv-stable`. Move
it into `qv_custom` instead (see `qv_custom/README.md` → "Limits").

### 3. Bump the pinned stack

- `qv-infra/versions.env`: `LMS_VERSION`, and `FRAPPE_VERSION` / `PAYMENTS_VERSION` if needed
- `qv_custom/.github/workflows/ci.yml` env block (same values)
- `qv_custom/pyproject.toml` `[tool.bench.frappe-dependencies]` if the major changed
- The compatibility matrix above

### 4. Run qv_custom tests

Open a PR in `qv_custom` with the bumped versions. CI installs frappe → payments → lms
(`qv-stable`) → qv_custom and runs `bench run-tests --app qv_custom`. It must be green.

### 5. bench update on staging

```bash
# qv-infra: tag a release candidate → GitHub Action builds ghcr.io/devops-communityy/qv-lms:<tag>
git tag v2026.12.0-rc1 && git push origin v2026.12.0-rc1

# on staging
export QV_IMAGE_TAG=v2026.12.0-rc1
docker compose -f docker-compose.prod.yml --env-file .env pull
docker compose -f docker-compose.prod.yml --env-file .env exec backend \
  bench --site "$SITE_NAME" backup --with-files
docker compose -f docker-compose.prod.yml --env-file .env up -d
docker compose -f docker-compose.prod.yml --env-file .env exec backend \
  bench --site "$SITE_NAME" migrate
```

Smoke test: `/lms` loads, login works, open a course, enroll a test user, run a test payment in
Razorpay test mode.

### 6. Promote to prod

Tag the same commit without `-rc` (e.g. `v2026.12.0`), then repeat step 5 on prod. Take a backup
first. Close the `upstream-release` issue.

### Rollback

Set `QV_IMAGE_TAG` back to the previous image, `up -d`, then restore the backup taken before
migrate if the schema changed (`bench --site … restore …`).

## One-time fork setup

```bash
# Devops-communityy is a GitHub *user* account (not an org), so run this logged in as it, without --org
gh repo fork frappe/lms --fork-name qv-lms --clone=false
gh repo clone Devops-communityy/qv-lms && cd qv-lms
git remote add upstream https://github.com/frappe/lms.git   # gh may already have added it
git fetch upstream --tags
git checkout -b qv-stable v16.4.0
# copy in SYNC.md, .qv/UPSTREAM_PIN, .github/workflows/upstream-check.yml
git add SYNC.md .qv .github/workflows/upstream-check.yml
git commit -m "chore(qv): add upstream sync workflow and docs"
git push -u origin qv-stable
gh repo edit Devops-communityy/qv-lms --default-branch qv-stable
gh api -X PUT repos/Devops-communityy/qv-lms/actions/permissions -F enabled=true -f allowed_actions=all
# Upstream's own workflows (CI, crowdin, releases…) would run in the fork. Disable everything except ours:
gh workflow list -R Devops-communityy/qv-lms --all --json id,path --jq '.[] | select(.path | endswith("upstream-check.yml") | not) | .id' \
  | xargs -I{} gh workflow disable {} -R Devops-communityy/qv-lms
```
