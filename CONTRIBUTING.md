# Contributing to Tindev

Thanks for helping improve Tindev. The project is maintained by [Humza Butt](https://github.com/Hum2a).

## Before you start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md).
- Search [existing issues](https://github.com/Hum2a/Tindev/issues) so you do not duplicate a report.
- For security issues, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## Local setup

1. Fork the repository and clone your fork.
2. Follow [Getting started](README.md#getting-started) and [docs/development.md](docs/development.md).
3. Create a branch from `master`.

```bash
git checkout master
git pull
git checkout -b your-change
```

## Making a change

- Keep the pull request focused on one change.
- Use TypeScript for React components and CSS Modules for new styles, matching the files under `client/src`.
- Do not commit `.env`, `.env.local`, or Firebase credentials.
- Run `npm test -- --watchAll=false` from `client/` when you touch behaviour covered by tests.

Commit messages should be short and specific. [Conventional Commits](https://www.conventionalcommits.org/) are a good fit:

- `feat: add spoken-language proficiency labels`
- `fix: keep the role picker in sync after sign-out`
- `docs: describe Firestore rules`

## Pull requests

Open the pull request against `master`. Fill in the template and link a related issue when there is one (`Closes #123`).

[Humza Butt](https://github.com/Hum2a) is the code owner for the repository (see `.github/CODEOWNERS`).

## Issues

Use the bug or feature templates. Include the browser, what you expected, and what happened. Screenshots help for layout bugs.
