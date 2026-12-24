# .github

The public face of the [Glyndor](https://github.com/Glyndor) organisation and the formats its repositories share.

## What is here

- **`profile/`**: the page shown at github.com/Glyndor.
- **`.github/ISSUE_TEMPLATE/`** and **`.github/PULL_REQUEST_TEMPLATE.md`**: the forms a repository uses when it has none of its own.
- **`SECURITY.md`**, **`SUPPORT.md`**, **`CONTRIBUTING.md`**, **`CODE_OF_CONDUCT.md`** and **`.github/FUNDING.yml`**: the community files GitHub shows on every repository of the organisation that does not carry its own.

## What is not here

Continuous integration. Every repository of the organisation owns its workflows, its tests and the names of its required checks, so a change to how one project is checked is a pull request in that project. The shared workflows this repository used to publish were retired; the `v1.x` tags, up to `v1.21.0`, still point at them for the repositories that pinned a commit.

## Changing something

Open a pull request against `main`. Two checks run: the workflows of this repository are linted, and every commit must carry a `Signed-off-by` trailer (`git commit -s`).

## License

[MIT](LICENSE).
