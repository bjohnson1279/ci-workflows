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
| `postgres` | `false` | Start PostgreSQL 16 and set `DATABASE_URL` and `TEST_DATABASE_URL` |
| `setup-command` | `""` | Shell command to run after installing, such as `npx prisma generate` |
| `docker` | `false` | Build the Dockerfile in the repository root |

### Versions

Callers use the `v1` tag. Test a change from a branch before moving the tag, because moving it updates every caller.
