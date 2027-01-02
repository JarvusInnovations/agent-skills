# Releasing without a bot token

The three release workflows run on GitHub's built-in token. No personal access token is
needed, so none can expire. Use this for every new repo, and to move an existing one.

The [`release-publish` README](https://github.com/JarvusInnovations/infra-components/tree/main/github-actions/release-publish)
is the reference for the action's inputs, npm trusted publishing and error cases. This page
is the recipe for a whole repo. If they disagree, the README is right; fix this page.

## The one rule behind all of it

**Events made with the built-in token start no workflows**, except `workflow_dispatch` and
`repository_dispatch`. A pull request it opens does create runs, but
[they wait for approval](https://docs.github.com/en/actions/concepts/security/github_token).
For a release, that has two consequences:

1. **`on: release` and `on: push: tags` workflows do not start.** A deploy or a package
   publish that relied on them stops, and nothing turns red. `release-publish` has to start
   it by name.
2. **Checks on a new Release PR wait for approval**, `release-validate` included. Editing
   the PR's title or body starts a new validate run without approval, and every release
   does that anyway. To release the held runs, select **Approve workflows to run** on the PR.

## The repository setting

**Allow GitHub Actions to create and approve pull requests** must be on, or
`release-prepare` cannot open the Release PR. It can still refresh one that is already open,
so the failure can stay hidden until the release after the move.

```sh
# read
gh api repos/<owner>/<repo>/actions/permissions/workflow
# turn on (needs admin)
gh api -X PUT repos/<owner>/<repo>/actions/permissions/workflow \
  -F can_approve_pull_request_reviews=true
```

## The workflows

`release-prepare.yml`:

```yaml
permissions:
  contents: read
  pull-requests: write
# ...
    - uses: JarvusInnovations/infra-components@channels/github-actions/release-prepare/latest
      with:
        github-token: ${{ github.token }}
        release-branch: main
```

`release-validate.yml`:

```yaml
permissions:
  contents: read
# ...
    - uses: JarvusInnovations/infra-components@channels/github-actions/release-validate/latest
      with:
        github-token: ${{ github.token }}
```

`release-publish.yml`:

```yaml
permissions:
  contents: write # create the tag and release
  actions: write  # start the workflows below
# ...
    - uses: JarvusInnovations/infra-components@channels/github-actions/release-publish/latest
      with:
        github-token: ${{ github.token }}
        dispatch-workflows: deploy.yaml
```

If nothing runs after a release, leave out `dispatch-workflows` and `actions: write`.

**Moving a repo that still has the secret:** `${{ secrets.BOT_GITHUB_TOKEN || github.token }}`
also works, and switches over when the secret is deleted. An *expired* secret still counts
as set, though, and the release fails. Pass `github.token` alone unless you need the switch.

## Each workflow that follows a release

The action dispatches the workflow **at the release tag**, so the checkout, `github.ref` and
any image tags taken from the ref are the same as they were for `on: release`.

```yaml
on:
  release:
    types: [ published ] # still fires for a release that a person publishes
  workflow_dispatch:
    inputs:
      release-tag:
        description: 'Release tag to deploy, e.g. v1.2.3. Run the workflow from this same tag.'
        required: true
        type: string

env:
  RELEASE_TAG: ${{ inputs.release-tag || github.event.release.tag_name }}

jobs:
  check-ref:
    runs-on: ubuntu-latest
    permissions: {}
    steps:
      - name: Check that the run is at its release tag
        run: |
          if [ "$GITHUB_REF" != "refs/tags/$RELEASE_TAG" ]; then
            echo "::error::This run is at $GITHUB_REF, not at tag $RELEASE_TAG."
            exit 1
          fi

  deploy:
    needs: [check-ref]
    # a dispatched run has no release event, so also read the tag: v1.2.3-rc.1
    if: ${{ !github.event.release.prerelease && !contains(github.ref_name, '-') }}
```

- **Search the workflow for `github.event.release`.** Every use is empty in a dispatched run.
  The dangerous one is `if: ${{ !github.event.release.prerelease }}`: it is then always
  true, so a release candidate deploys to production.
- **Keep `check-ref` if the workflow deploys.** Someone who starts it by hand can leave the
  branch picker on `develop`, and would build one commit and label it as another.
- **Prefer the dispatch to `workflow_call`.** A called workflow runs at the release branch,
  not at the tag, so the tag has to be passed to every checkout and version step. npm
  trusted publishing also checks the calling workflow's file name.

## Moving an existing repo

1. List what the token's events started: `grep -nE 'release:|tags:|BOT_GITHUB_TOKEN' .github/workflows/*`.
2. Edit the three release workflows and each workflow that follows a release, as above.
3. Check required checks: `gh api repos/<owner>/<repo>/rules/branches/main`. A required check
   that only runs on `pull_request` blocks the Release PR until someone approves its run.
4. Have an admin turn on the repository setting.
5. Merge to `develop` **before** the next Release PR merges. Publish runs the workflow file
   that the Release PR brings to `main`.
6. After a release has worked, delete the repo's secret if no other workflow reads it.

## Check the next release

Only a real release tests this path. Look for:

1. `release-publish` succeeds, and its log says `Starting <workflow> at vX.Y.Z...`.
2. The workflow has exactly one new run, event `workflow_dispatch`, at the tag:
   `gh run list --workflow <workflow> --limit 3 --json event,headBranch,conclusion`
3. The deployed service or published package reports the new version.
4. The next push to `develop` opens a new Release PR, by `github-actions`.

**If the release exists but the workflow did not start**, start it by hand. Do not re-run
`release-publish`: it fails because the release exists.

```sh
gh workflow run <workflow> --ref vX.Y.Z -f release-tag=vX.Y.Z
```

**If the release was not created, with a 403 or 404**, the workflow files on `develop` and at
the release commit probably differ. The built-in token may not release such a commit.
Publish the release by hand; `on: release` then starts the rest.
