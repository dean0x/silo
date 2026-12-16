# Contributing to Silo

Thank you for your help.

## Report a bug or ask for a feature

1. Search the [issues](https://github.com/dean0x/silo/issues) first.
2. If no issue matches, open a new issue. Use the bug report form or the feature request form.
3. Do not report a security problem in a public issue. Follow [SECURITY.md](SECURITY.md).

## Build and test

```bash
git clone https://github.com/dean0x/silo.git
cd silo
npm ci
npm run typecheck
npm run build
```

Silo needs Node.js 18 or later. There is no test script yet. Make sure that the type check and the build pass.

## Pull requests

1. Make a branch from `main`.
2. Make the change. Add or update tests where the project has tests.
3. Do the checks in the "Build and test" section and make sure that they pass.
4. Open a pull request against `main` and fill in the template.

The maintainer squash-merges each pull request.
The pull request title becomes the commit title.
Use a [Conventional Commits](https://www.conventionalcommits.org/) title, for example `fix: handle an empty file`.

## License

By contributing, you agree that your contributions are licensed under the MIT License.
