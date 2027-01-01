# ci-workflows

Shared GitHub Actions workflows for my repositories.

## Node CI

[`node-ci.yml`](.github/workflows/node-ci.yml) runs lint, typecheck, tests and build for an npm project.

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    uses: bjohnson1279/ci-workflows/.github/workflows/node-ci.yml@v1
```

It runs these `package.json` scripts, in this order:

| Script | If it is missing |
|---|---|
| `lint` | Skipped, with a notice on the run |
| `typecheck` | Skipped, with a notice on the run |
| `test:coverage`, or else `test` | The run fails, unless `tests: false` |
| `build` | Skipped, with a notice on the run |

Coverage minimums belong in each project's own test configuration, so they apply locally too.

### Inputs

| Input | Default | Purpose |
|---|---|---|
| `node-version` | `"24"` | Node.js version |
| `install` | `true` | Run `npm ci`. Use `false` for a project with no dependencies and no lockfile |
| `tests` | `true` | Require a test script |
| `postgres` | `false` | Start PostgreSQL and set `DATABASE_URL` and `TEST_DATABASE_URL` |
| `postgres-version` | `"16"` | PostgreSQL major version |
| `redis` | `false` | Start Redis and set `REDIS_URL` and `TEST_REDIS_URL` |
| `redis-version` | `"8"` | Redis major version |
| `dynamodb` | `false` | Start DynamoDB Local and set `DYNAMODB_ENDPOINT` |
| `setup-command` | `""` | Shell command to run after installing, such as `npx prisma generate` |
| `check-command` | `""` | Shell command to run after the build, for project-specific checks |
| `docker` | `false` | Build the Dockerfile in the repository root |

### Required status checks

The check is reported as `<job> / Lint, typecheck, test and build`. If a branch rule requires another name, add a job with that name to the caller:

```yaml
  verify:
    needs: ci
    if: always()
    runs-on: ubuntu-latest
    steps:
      - run: test "${{ needs.ci.result }}" = success
```

### Versions

Callers use the `v1` tag. Test a change from a branch before moving the tag, because moving it updates every caller.
