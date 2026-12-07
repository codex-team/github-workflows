# github-workflows

Reusable GitHub Actions workflows and workflow templates.

## Available workflow files

### Bump a package version in a pull request

File: [`tasks/bump-node-package-version-in-pr.yml`](tasks/bump-node-package-version-in-pr.yml)

This file compares the package version in a pull request with the base branch. If the version is unchanged, it increments the patch version with Yarn and commits the change to the pull request branch. If the version was already changed in the pull request, it stops without adding another bump.

The file is currently stored under `tasks/`, not `.github/workflows/`, so GitHub Actions does not discover it as a workflow in this repository. To use it, copy it into the consuming repository's `.github/workflows/` directory. The workflow needs the `contents: write` permission to commit the version bump.

For example, from the root of the consuming repository:

```sh
mkdir -p .github/workflows
curl -fsSL https://raw.githubusercontent.com/codex-team/github-workflows/f3eda072ef03cba2ce793e1fdf3c6de8eabaccf7/tasks/bump-node-package-version-in-pr.yml \
  -o .github/workflows/bump-node-package-version-in-pr.yml
```

Ensure the copied workflow or repository Actions settings grant write access to contents. A workflow-level permission can be added near the top of the file:

```yaml
permissions:
  contents: write
```

### Publish a package and send a notification (legacy)

File: [`.github/workflows/npm-publish-and-notify-reusable.yml`](.github/workflows/npm-publish-and-notify-reusable.yml) on `main`.

The `main` version installs dependencies, builds the package, publishes it with `yarn publish --access=public`, then sends a notification after a successful publish.

Required caller secrets:

- `NPM_TOKEN`
- `CODEX_BOT_NOTIFY_EDITORJS_PUBLIC_CHAT`

This version uses an npm access token and is kept for repositories that have not migrated.

Call it with:

```yaml
jobs:
  publish:
    uses: codex-team/github-workflows/.github/workflows/npm-publish-and-notify-reusable.yml@main
    secrets:
      NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
      CODEX_BOT_NOTIFY_EDITORJS_PUBLIC_CHAT: ${{ secrets.CODEX_BOT_NOTIFY_EDITORJS_PUBLIC_CHAT }}
```

### Publish a package and send a notification (v2, Trusted Publishing)

File: [`.github/workflows/npm-publish-and-notify-reusable.yml`](https://github.com/codex-team/github-workflows/blob/v2/.github/workflows/npm-publish-and-notify-reusable.yml) on the `v2` branch.

The `v2` workflow installs dependencies, builds the package, publishes with npm Trusted Publishing (OIDC) and provenance, then sends a notification after a successful publish. It uses Node.js 22 and does not require an `NPM_TOKEN`.

The caller must choose the npm dist-tag with the required `dist_tag` input, grant OIDC access, and pass the notification secret. For a stable 2.x release while 3.x is published under `next`, use `latest`:

```yaml
permissions:
  contents: read
  id-token: write

jobs:
  publish:
    uses: codex-team/github-workflows/.github/workflows/npm-publish-and-notify-reusable.yml@v2
    with:
      dist_tag: latest
    secrets:
      CODEX_BOT_NOTIFY_EDITORJS_PUBLIC_CHAT: ${{ secrets.CODEX_BOT_NOTIFY_EDITORJS_PUBLIC_CHAT }}
```

Before migrating, configure npm Trusted Publishing for the package with the calling repository and workflow filename. The filename is the caller's file in `.github/workflows/`, not this reusable workflow's filename.

## Versioning and migration

- `@main` keeps the legacy token-based publishing workflow for existing repositories.
- `@v2` is the new major version and uses Trusted Publishing.
- Keep the `v2` branch separate from `main` while repositories still depend on the legacy `@main` workflow. Apply v2 fixes to the `v2` branch; do not merge the v2 publishing implementation into `main`, because that would change the workflow used by legacy callers.
- Migrate a repository by configuring its npm Trusted Publisher, granting `id-token: write` in the caller workflow, switching the reusable workflow reference to `@v2`, choosing a `dist_tag`, and removing the `NPM_TOKEN` secret.
