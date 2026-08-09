# Contributing to HuTasker
Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

- Before jumping into a PR be sure to search [existing PRs](https://github.com/AdamXweb/HuTasker/pulls) or [issues](https://github.com/AdamXweb/HuTasker/issues) for an open or closed item that relates to your submission.

## Developing

The default branch is `main`, and pull requests should be made against it. There is no release
schedule — the only tagged release is the `v0.1.5` pre-release from August 2022.

There is also a [Developing guide](https://github.com/AdamXweb/HuTasker/wiki/Developing) in the wiki,
written in 2022.

### Running it locally

```sh
npm install   # postinstall downloads the pinned Hugo 0.101.0 extended binary into bin/
npm start     # hugo server on http://localhost:1313
npm run build # hugo --gc --minify into public/
```

Every templated page calls Airtable during the build, so a base ID and token are required or the
build fails. Set them under `[api]` in `config/_default/params.toml` as `baseid` and `key`, or as the
environment variables `HUGOxPARAMSxAPIxBASEID` and `HUGOxPARAMSxAPIxKEY`. `key` is sent as the
`Authorization` header unchanged, so include the `Bearer ` prefix.

For the offline data route, copy `env-sample.py` to `env.py` (git-ignored), fill in the Airtable
credentials and table names, install `requirements.txt`, then run `npm run csv` to write
`data/<table>.csv` and `data/<table>.json`.

Known rough edge: `npm test` runs `npm run lint`, and `lint:scripts` points ESLint at a `functions`
directory that is not in the repository, so the command exits with an error before linting anything.

## Commit Guidelines

HuTasker uses the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
specification. The automatic changelog tool uses these to automatically generate
a changelog based on the commit messages. Here's a guide to writing a commit message
to allow this:

### Format

```
type(scope)!: subject
```

- `type`: the type of the commit is one of the following:

  - `feat`: new features.
  - `fix`: bug fixes.
  - `docs`: documentation changes.
  - `refactor`: refactor of a particular code section without introducing
    new features or bug fixes.
  - `style`: code style improvements.
  - `perf`: performance improvements.
  - `test`: changes to the test suite.
  - `ci`: changes to the CI system.
  - `build`: changes to the build system (we don't yet have one so this shouldn't apply).
  - `chore`: for other changes that don't match previous types. This doesn't appear
    in the changelog.
  - It is encouraged to add the Github issue to the commit message e.g. `fix: #1 etc`

## Making a Pull Request

- Be sure to [check the "Allow edits from maintainers" option](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/allowing-changes-to-a-pull-request-branch-created-from-a-fork) while creating you PR.
- If your PR refers to or fixes an issue, be sure to add `refs #XXX` or `fixes #XXX` to the PR description. Replacing `XXX` with the respective issue number. Se more about [Linking a pull request to an issue
  ](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue).
- Be sure to fill the PR Template accordingly.