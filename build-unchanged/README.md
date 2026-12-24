# build-unchanged

Fails when a pull request changes the build output. Made for dependency updates: if the built site is byte for byte the same, there is nothing to review and the update can be merged automatically.

## Usage

Add two steps to a job that already builds the project:

```yaml
on:
  pull_request:
  push:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm run build

      - if: github.event_name == 'push'
        uses: alexcarol/ci-kit/build-unchanged@<commit sha> # main
        with:
          mode: save

      - if: startsWith(github.head_ref, 'renovate/')
        uses: alexcarol/ci-kit/build-unchanged@<commit sha> # main
        with:
          mode: compare
```

Put the `compare` step last: when it has to rebuild, it replaces `node_modules` with the base branch's.

## Inputs

| Input | Default | Description |
|---|---|---|
| `mode` | (required) | `save` stores the fingerprint of the checked out commit, `compare` checks a pull request |
| `build-command` | `rm -rf .astro && npm ci && npm run build` | Installs dependencies and builds from a clean checkout |
| `output-dir` | `dist` | Directory with the build output |

## How it works

1. `save`, on the base branch, stores a hash of every built file in the Actions cache. This takes 1-2 seconds.
2. `compare`, on a pull request, hashes its build and compares it with the hashes saved for the commit it would be merged into. If they are equal it passes, also in 1-2 seconds.
3. If they differ, or nothing was saved, it builds the base commit in the same job and compares the two builds. This avoids false alarms from content that depends on the date. If they still differ, the step fails and prints the changed files and words.

It is an action and not a reusable workflow because GitHub rounds every job up to a full minute on private repositories, and as a step it can reuse the job's own build.

## Requirements

- The build has to be deterministic: two builds of the same commit, at the same time and path, must be identical.
- Use it with the `pull_request` event and the default checkout, so that the checked out commit is the merge commit.
- `compare` needs the credentials that `actions/checkout` keeps by default to fetch the base commit of a private repository.
- It only sees the build output. Changes to server code that is not part of it, or to runtime settings, need their own tests.
