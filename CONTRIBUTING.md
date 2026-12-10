# Contributing to MiniORMUtils-B4X

Thanks for helping improve MiniORMUtils. Bug reports, feature suggestions, documentation fixes, and pull requests are all welcome.

## Reporting bugs

Before opening an issue, please search the [existing issues](https://github.com/pyhoon/MiniORMUtils-B4X/issues) to avoid duplicates.

A useful bug report includes:

- B4X platform and version (B4A, B4i, or B4J).
- MiniORMUtils version.
- Database type and version (SQLite, MariaDB, or MySQL).
- A minimal code sample that reproduces the problem.
- Expected and actual behavior.
- Relevant logs, including `DB.Statement` when the issue is SQL-related.

Do not include credentials, personal data, or other sensitive information.

## Suggesting features

Open an issue describing the use case and the platforms/databases involved. If possible, include a small API sketch showing how the feature would be used.

## Pull requests

- Keep each pull request focused on one topic.
- Follow the existing B4X code style, including tab indentation and member naming.
- Update the documentation in `docs/` and the `README.md` when behavior or usage changes.
- Test on every affected platform/database where possible, and note what you tested in the pull request.
- Do not commit generated artifacts such as `Objects/` or `AutoBackups/`.
- Update `manifest.txt`, `README.md`, and `source/MiniORM.bas` when changing the version.

By submitting a contribution, you agree that it will be licensed under the [MIT License](LICENSE).

## Development notes

- The library source is in `source/MiniORM.bas`.
- The documentation is built with [Docsify](https://docsify.js.org/) and lives in `docs/`.
- Preview the documentation locally with:

  ```sh
  npx docsify-cli serve docs
  ```

- The GitHub Pages workflow is in `.github/workflows/pages.yml`.

## Support and questions

- Documentation: <https://pyhoon.github.io/MiniORMUtils-B4X/>
- B4X forum thread: <https://www.b4x.com/android/forum/threads/b4x-sql-miniormutils.166030/>
- Issues: <https://github.com/pyhoon/MiniORMUtils-B4X/issues>

## Code of conduct

Be respectful and constructive. Harassment, personal attacks, and disruptive behavior are not acceptable in project spaces.
