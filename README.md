# ci-kit

Small reusable building blocks for GitHub Actions workflows. Each one lives in its own directory and is used as `alexcarol/ci-kit/<name>`.

| Action | What it does |
|---|---|
| [`build-unchanged`](./build-unchanged) | Fails when a pull request changes the build output |

Pin actions to a commit and let Renovate update it:

```yaml
uses: alexcarol/ci-kit/build-unchanged@<commit sha> # main
```

## License

[MIT](./LICENSE)
