# Reusable workflows

| Workflow                                      | Description                                                      |
| --------------------------------------------- | ---------------------------------------------------------------- |
| [Build image](#build-image)                   | Builds and publishes Docker images to Amazon ECR.                |
| [Update GitOps values](#update-gitops-values) | Updates application environment values in the GitOps repository. |

## Composite actions

| Action                                      | Description                                                               |
| ------------------------------------------- | ------------------------------------------------------------------------- |
| [Build image](#build-image-composite-action) | Builds Docker images in the caller's job, including with on-disk secrets. |

## Build image

Builds a Docker image and publishes it to Amazon ECR for pull requests and pushes to `main`.

### Inputs

| Input            | Type   | Required | Default                   | Description                               |
| ---------------- | ------ | -------- | ------------------------- | ----------------------------------------- |
| `architecture`   | string | No       | `amd64`                   | Runner architecture: `amd64` or `arm64`.  |
| `context`        | string | No       | `.`                       | Docker build context.                     |
| `file`           | string | No       | `Dockerfile`              | Path to the Dockerfile.                   |
| `build-args`     | string | No       | Empty                     | Newline-separated Docker build arguments. |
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

Builds a Docker image and publishes it to Amazon ECR from the caller's job. Unlike a reusable workflow, the action runs alongside the caller's other steps, so files prepared earlier in the job can be supplied as Docker BuildKit secrets.

The caller must check out the source before invoking the action and grant `contents: read` and `id-token: write` permissions. The AWS role ARN is an action input because composite actions cannot access `secrets` directly.

### Inputs

| Input            | Required | Default      | Description                                                        |
| ---------------- | -------- | ------------ | ------------------------------------------------------------------ |
| `context`        | No       | `.`          | Docker build context.                                              |
| `file`           | No       | `Dockerfile` | Path to the Dockerfile.                                            |
| `build-args`     | No       | Empty        | Newline-separated Docker build arguments.                          |
| `build-secrets`  | No       | Empty        | Newline-separated Docker BuildKit secrets, including `src` paths.   |
| `tag-prefix`     | No       | Empty        | Prefix for all image tags, for example `ui`.                       |
| `repository-uri` | Yes      | —            | ECR image repository URI.                                          |
| `aws-role-arn`   | Yes      | —            | AWS IAM role ARN used to publish the image.                        |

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
