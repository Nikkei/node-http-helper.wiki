_**This document is PUBLIC. Please be careful.**_

## Setup

### Prerequisites

- Node.js
- Enable [corepack](https://nodejs.org/docs/latest-v19.x/api/corepack.html) by `corepack enable`

## How to Run Tests

- **Install dependencies**: `npm ci`.
- **Clean up built artifacts**:  `npm run clean`.
    - To avoid a complex cyclic problem, this does not remove `.turbo/` (turborepo's cache files) due to this clean script is also invoked by turborepo. 
    - **Clean up turborepo's cache files (`.turbo/`)**: e.g. `find . -name ".turbo" -type d -prune | xargs -p rm -rf`.
- **Check type integrity**: `npm run typecheck`.
- **Run unit tests**:  `npm run test`.
    - **Run unit tests with updating snapshots**:   `npm run test:update_snapshots`.
- **Run lint**:  `npm run lint`.
    - **Fix autofixable lint problems**:  `npm run lint:fix`.
- **Check code format**:  `npm run format:check`.
    - **Apply code format**:  `npm run format`.


## Release Engineering

### How to Release

1. Bump version defined in package.json.
    - To create a change, `npm version <version> --no-git-tag-version --workspace ./packages/http-helper` is useful.
1. Land a commit including the change by _step 1_ into _main_ branch. 
1. Create a new release from  ["Releases"](https://github.com/Nikkei/node-http-helper/releases).
    - Should create a version tag
    - A version tag should be `v<major>.<minor>.<patch>` format.
1. Check to start [the release automation workflow on GitHub Action](https://github.com/Nikkei/node-http-helper/actions/workflows/publish_package_to_npm.yaml).

## Update TypeScript

We don't update it by dependabot automatically to avoid a breaking change high frequently (See [the PR that disable dependabot for TypeScript](https://github.com/Nikkei/node-http-helper/pull/122)).

But this does not block to update TypeScript forever. We should update it if we have a new feature in newer TypeScript version! And then, let's release its change as breaking change as major version.