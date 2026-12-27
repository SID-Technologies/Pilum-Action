# Pilum Deploy Action

Build and deploy your services from one config file each, with [Pilum](https://github.com/SID-Technologies/Pilum), an open-source deployment CLI. It ships to Cloud Run, AWS Lambda and ECS, Azure Container Apps, Cloudflare Pages, npm and Homebrew.

It suits repositories with several services: Pilum builds them in parallel, deploys them in dependency order, and a failure stops only that service and the ones that depend on it. It deploys onto infrastructure you already have, and doesn't create any.

New to Pilum? Start with the [quick start](https://pilum.dev/docs/getting-started/quick-start/). A service needs a `pilum.yaml`:

```yaml
name: my-api
provider: gcp
type: gcp-cloud-run
project: my-gcp-project
region: us-central1
registry_name: my-repo
build:
  language: go
```

## Usage

### Deploy on release (Google Cloud)

```yaml
name: Deploy
on:
  release:
    types: [published]

permissions:
  contents: read
  id-token: write # lets Google verify this workflow, so there's no key to store

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ vars.GCP_SERVICE_ACCOUNT }}
      - uses: google-github-actions/setup-gcloud@v3
      - run: gcloud auth configure-docker us-central1-docker.pkg.dev --quiet

      - uses: SID-Technologies/pilum-action@v1
        with:
          tag: ${{ github.event.release.tag_name }}
```

### Deploy on release (AWS)

Swap the Google steps for:

```yaml
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE }}
          aws-region: us-east-1
```

### Deploy specific services

```yaml
- uses: SID-Technologies/pilum-action@v1
  with:
    command: deploy
    tag: v1.0.0
    services: api-gateway worker-service
```

### Build and push only (no deploy)

```yaml
- uses: SID-Technologies/pilum-action@v1
  with:
    command: publish
    tag: ${{ github.sha }}
```

### Validate configs in PR

```yaml
name: Validate
on: [pull_request]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: SID-Technologies/pilum-action@v1
        with:
          command: check
```

### Dry-run preview

```yaml
- uses: SID-Technologies/pilum-action@v1
  with:
    command: dry-run
    tag: ${{ github.event.release.tag_name }}
```

### Publish npm package

```yaml
- uses: SID-Technologies/pilum-action@v1
  with:
    command: deploy
    tag: ${{ github.event.release.tag_name }}
  env:
    NODE_AUTH_TOKEN: ${{ secrets.NODE_AUTH_TOKEN }}
```

### Deploy from a subdirectory

```yaml
- uses: SID-Technologies/pilum-action@v1
  with:
    command: deploy
    tag: v1.0.0
    working-directory: ./services
```

### Pin a specific Pilum version

```yaml
- uses: SID-Technologies/pilum-action@v1
  with:
    version: v0.15.5
    command: deploy
    tag: v1.0.0
```

### Advanced flags

```yaml
- uses: SID-Technologies/pilum-action@v1
  with:
    command: deploy
    tag: v1.0.0
    flags: --only-tags=deploy --debug --no-deps
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `version` | No | `latest` | Pilum version to install |
| `command` | No | `deploy` | Pilum command (`deploy`, `build`, `publish`, `push`, `check`, `dry-run`, `rollback`, `status`, `list`) |
| `tag` | No | | Version tag passed to `--tag` |
| `services` | No | | Space-separated list of services to target |
| `working-directory` | No | `.` | Directory to run Pilum from |
| `flags` | No | | Additional CLI flags, split on spaces. Quote a value that contains spaces |
| `telemetry` | No | `true` | Share anonymous build telemetry. Set to `false` to turn it off |

## Credentials

Pilum uses the cloud's own CLI, so log in the way you normally would before this step: [google-github-actions/auth](https://github.com/google-github-actions/auth), [aws-actions/configure-aws-credentials](https://github.com/aws-actions/configure-aws-credentials) or [azure/login](https://github.com/Azure/login).

Providers that take a token read it from the environment:

```yaml
env:
  CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }} # Cloudflare Pages
  NODE_AUTH_TOKEN: ${{ secrets.NODE_AUTH_TOKEN }}           # npm and GitHub Packages
  GH_TOKEN: ${{ secrets.HOMEBREW_TAP_TOKEN }}               # Homebrew
```

## Security

- Inputs are passed to Pilum as arguments and never run as shell code.
- The download is checked against the checksums published with the Pilum release.

## Telemetry

The action turns Pilum's anonymous build telemetry on, and says so in the job log. To turn it off:

```yaml
- uses: SID-Technologies/pilum-action@v1
  with:
    command: deploy
    telemetry: false
```

A job-level `PILUM_TELEMETRY=0` or `DO_NOT_TRACK=1` turns it off too.

Each `deploy`, `build`, `publish`, `push` or `rollback` sends the Pilum version, OS and architecture, the command, success or failure, duration, service count, built-in recipe names, and for failed steps the step name and an error category. Never service names, project IDs, paths, tags, repo names or error messages. Sending gives up after one second and never fails a run. Details: [pilum.dev/docs/reference/telemetry](https://pilum.dev/docs/reference/telemetry/).

## Platform Support

The action automatically detects the runner's OS and architecture:

| Runner | OS | Arch |
|--------|-----|------|
| `ubuntu-latest` | linux | amd64 |
| `ubuntu-24.04-arm` | linux | arm64 |
| `macos-latest` | darwin | arm64 |
| `macos-15-intel` | darwin | amd64 |

Windows runners aren't supported.

## License

Apache 2.0 — See [LICENSE](LICENSE).
