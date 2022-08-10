## How to Run Tests

1. `npm run build`
2. `npm run test`


## Release Engineering

### How to Release

1. Bump version defined in package.json.
    - `npm version <version> --no-git-tag-version --workspace ./packages/http-helper` is useful.
2. Create a new release from  ["Releases"](https://github.com/Nikkei/node-http-helper/releases).
    - Should create a version tag
    - A version tag should be `v<major>.<minor>.<patch>` format.