# Reusable workflows

| Workflow                                      | Description                                                      |
| --------------------------------------------- | ---------------------------------------------------------------- |
| [Build image](#build-image)                   | Builds and optionally publishes Docker images to Amazon ECR.     |
| [Python Semantic Release](#python-semantic-release) | Creates versioned GitHub releases for Python projects.    |
| [Update GitOps values](#update-gitops-values) | Updates application environment values in the GitOps repository. |
| [Update YAML values](#update-yaml-values)     | Updates a YAML file in the calling repository.                    |

## Composite actions

| Action                                      | Description                                                               |
| ------------------------------------------- | ------------------------------------------------------------------------- |
| [Build image](#build-image-composite-action) | Builds Docker images in the caller's job, including with on-disk secrets. |

## Build image

Builds a Docker image and optionally publishes it to Amazon ECR. Image publishing is controlled by the `push` input and defaults to `false`.

### Inputs

| Input            | Type   | Required | Default                   | Description                               |
| ---------------- | ------ | -------- | ------------------------- | ----------------------------------------- |
| `architecture`   | string | No       | `amd64`                   | Runner architecture: `amd64` or `arm64`.  |
| `context`        | string | No       | `.`                       | Docker build context.                     |
| `file`           | string | No       | `Dockerfile`              | Path to the Dockerfile.                   |
| `build-args`     | string | No       | Empty                     | Newline-separated Docker build arguments. |
| `push`           | boolean | No       | `false`                   | Push the built image to ECR.              |
| `tag-prefix`     | string | No       | Empty                     | Prefix for all image tags, for example `ui`; a hyphen is added automatically. |
| `repository-uri` | string | No       | `vars.ECR_REPOSITORY_URI` | ECR image repository URI.                 |

### Outputs

| Output    | Description                                                                                       |
| --------- | ------------------------------------------------------------------------------------------------- |
| `sha-tag` | Image tag containing the seven-character commit SHA and optional prefix; for pull requests, this is the head commit SHA. |

### Usage

```yaml
name: Build

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write

jobs:
  build:
    uses: danwiltshire/github-workflows/.github/workflows/build-image.yml@main
    with:
      architecture: arm64
      tag-prefix: ui
      push: ${{ github.event_name == 'push' || github.event_name == 'pull_request' }}
      build-args: |
        VERSION=1.2.3
    secrets: inherit

  show-tag:
    needs: build
    runs-on: ubuntu-24.04
    steps:
      - run: echo "$IMAGE_TAG"
        env:
          IMAGE_TAG: ${{ needs.build.outputs.sha-tag }}
```

For example, `tag-prefix: ui` produces `ui-abcdef1` and, on pushes to `main`, `ui-latest`. Use a different prefix such as `api` for another image in the same repository.

## Build image composite action

Builds a Docker image and optionally publishes it to Amazon ECR from the caller's job. Unlike a reusable workflow, the action runs alongside the caller's other steps, so files prepared earlier in the job can be supplied as Docker BuildKit secrets.

The caller must check out the source before invoking the action and grant `contents: read` and `id-token: write` permissions. The AWS role ARN is an action input because composite actions cannot access `secrets` directly.

### Inputs

| Input            | Required | Default      | Description                                                        |
| ---------------- | -------- | ------------ | ------------------------------------------------------------------ |
| `context`        | No       | `.`          | Docker build context.                                              |
| `file`           | No       | `Dockerfile` | Path to the Dockerfile.                                            |
| `build-args`     | No       | Empty        | Newline-separated Docker build arguments.                          |
| `build-secrets`  | No       | Empty        | Newline-separated Docker BuildKit secrets, including `src` paths.   |
| `push`           | No       | `"false"`    | Push the built image to ECR.                                       |
| `tag-prefix`     | No       | Empty        | Prefix for all image tags, for example `ui`.                       |
| `repository-uri` | Yes      | —            | ECR image repository URI.                                          |
| `aws-role-arn`   | No       | Empty        | AWS IAM role ARN used when `push` is enabled.                     |

### Outputs

| Output    | Description                                                                                       |
| --------- | ------------------------------------------------------------------------------------------------- |
| `sha-tag` | Image tag containing the seven-character commit SHA and optional prefix; for pull requests, this is the head commit SHA. |

### Usage

```yaml
name: Build

on:
  pull_request:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-24.04-arm
    permissions:
      contents: read
      id-token: write

    steps:
      - name: Check out source
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7
        with:
          persist-credentials: false
          ref: ${{ github.event.pull_request.head.sha || github.sha }}

      - name: Prepare build secrets
        env:
          NPMRC: ${{ secrets.NPMRC }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
        run: |
          umask 077
          mkdir -p "$RUNNER_TEMP/build-secrets"
          printf '%s' "$NPMRC" > "$RUNNER_TEMP/build-secrets/npmrc"
          printf '%s' "$NPM_TOKEN" > "$RUNNER_TEMP/build-secrets/npm-token"

      - name: Build image
        id: image
        uses: danwiltshire/github-workflows/.github/actions/build-image@main
        with:
          repository-uri: ${{ vars.ECR_REPOSITORY_URI }}
          aws-role-arn: ${{ secrets.AWS_ROLE_ARN_ECR_PUBLISH }}
          tag-prefix: api
          push: ${{ github.event_name == 'push' || github.event_name == 'pull_request' }}
          build-secrets: |
            id=npmrc,src=${{ runner.temp }}/build-secrets/npmrc
            id=npm-token,src=${{ runner.temp }}/build-secrets/npm-token

      - name: Show image tag
        run: echo "$IMAGE_TAG"
        env:
          IMAGE_TAG: ${{ steps.image.outputs.sha-tag }}
```

Store generated secret files under `$RUNNER_TEMP`, and consume them with a Dockerfile secret mount:

```dockerfile
# syntax=docker/dockerfile:1

RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    --mount=type=secret,id=npm-token \
    npm ci
```

## Python Semantic Release

Runs Python Semantic Release for a Python package, commits the next version, creates a Git tag and GitHub release, and publishes any configured distribution files as release assets. Releases are skipped when no release-worthy commits are found or when the triggering actor is `version-bumping[bot]`.

This workflow requires `VERSION_BUMPING_APP_ID` and `VERSION_BUMPING_APP_PRIVATE_KEY` secrets for a GitHub App with permission to write repository contents and releases. It writes the version bump using the app identity so the automated commit does not retrigger the release job.

### Inputs

| Input               | Type   | Required | Default                              | Description                                                    |
| ------------------- | ------ | -------- | ------------------------------------ | -------------------------------------------------------------- |
| `directory`         | string | No       | `.`                                  | Project directory containing the Python package.                |
| `version-toml`      | string | No       | `"pyproject.toml:project.version"`   | Newline-separated Python Semantic Release `version_toml` entries. |
| `version-variables` | string | No       | Empty                                | Newline-separated Python Semantic Release `version_variables` entries. |

The version entries use Python Semantic Release's `file:field` or `file:variable` syntax. Add multiple entries as separate lines.

### Outputs

| Output     | Description                           |
| ---------- | ------------------------------------- |
| `released` | Whether a release was created, as a string (`"true"` or `"false"`). |

### Usage

```yaml
name: Release

on:
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  release:
    uses: danwiltshire/github-workflows/.github/workflows/python-semantic-release.yml@main
    secrets: inherit
    with:
      directory: .
      version-toml: |
        "pyproject.toml:project.version"
      version-variables: |
        "src/my_package/__init__.py:__version__"
```

The `released` output can be used by later jobs:

```yaml
jobs:
  release:
    uses: danwiltshire/github-workflows/.github/workflows/python-semantic-release.yml@main
    secrets: inherit

  publish:
    needs: release
    if: needs.release.outputs.released == 'true'
    runs-on: ubuntu-latest
    steps:
      - run: echo "A release was created."
```

Only the configuration required for version bumping and publishing GitHub release assets is generated. The workflow does not currently upload distribution artifacts to the workflow run or publish packages to a package index.

## Update YAML values

Merges YAML values into a file in the calling repository and commits the change. Unlike [Update GitOps values](#update-gitops-values), this workflow does not assume an application/environment directory structure or target a separate repository.

The caller must grant `contents: write` permission. The workflow pushes to the source branch for pull requests, the triggering branch for branch events, and the repository's default branch for tag or release events. Commits made with the workflow token do not trigger a new workflow run.

### Inputs

| Input    | Type   | Required | Default | Description                                                                  |
| -------- | ------ | -------- | ------- | ---------------------------------------------------------------------------- |
| `path`   | string | Yes      | —       | Path to the YAML file relative to the calling repository root.                |
| `values` | string | Yes      | —       | Non-empty YAML mapping to merge into the file; quote values that must be strings. |

### Outputs

| Output | Description                           |
| ------ | ------------------------------------- |
| None   | This workflow does not define outputs. |

### Usage

```yaml
name: Update configuration

on:
  workflow_dispatch:

permissions:
  contents: write

jobs:
  update:
    uses: danwiltshire/github-workflows/.github/workflows/update-yaml-values.yml@main
    with:
      path: config/production.yaml
      values: |
        image:
          tag: "abcdef1"
        replicas: 3
```

## Update GitOps values

Merges YAML values into an application's environment file in `danwiltshire/helm-charts` and commits the change to its default branch.

### Inputs

| Input         | Type   | Required | Default | Description                                                                                 |
| ------------- | ------ | -------- | ------- | ------------------------------------------------------------------------------------------- |
| `application` | string | Yes      | —       | Application directory under `apps/`, for example `k8s-books`.                               |
| `environment` | string | Yes      | —       | Environment filename under `apps/<application>/envs/`, without `.yaml`, for example `prod`. |
| `values`      | string | Yes      | —       | Non-empty YAML mapping to merge into the file; quote values that must be strings.           |

### Outputs

| Output | Description                            |
| ------ | -------------------------------------- |
| None   | This workflow does not define outputs. |

### Usage

```yaml
name: Build and promote

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write

jobs:
  build:
    uses: danwiltshire/github-workflows/.github/workflows/build-image.yml@main
    with:
      architecture: arm64
      push: true
    secrets: inherit

  promote-to-prod:
    uses: danwiltshire/github-workflows/.github/workflows/update-gitops-values.yml@main
    if: github.event_name == 'push'
    needs: build
    secrets: inherit
    with:
      application: ${{ github.event.repository.name }}
      environment: prod
      values: |
        imageTag: "${{ needs.build.outputs.sha-tag }}"
```
