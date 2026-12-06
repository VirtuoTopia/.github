# Contributing to VirtuoTopia

Thank you for your interest. VirtuoTopia is developed by a dedicated team in private repositories; this
guide describes how members of the organization work. Each repository may add its own rules in its
`README.md` or `CLAUDE.md`.

## Issues

- Open an issue with one of the forms: bug, feature, task or spike. A blank issue is not offered.
- One issue per problem or piece of work. Search first; add to an existing issue instead of opening a
  duplicate.
- New issues get the label `needs: triage` and land in the backlog of the project board, where they
  are prioritised.

## Branches and commits

- Branch from `main`, named `<type>/<issue>-<short-description>`, for example `feat/42-realm-list`
  or `fix/57-null-manifest`.
- `main` is protected: every change reaches it through a pull request.
- Commits on your branch are free-form; they are squashed when the pull request is merged.

## Pull requests

- The title is a [Conventional Commit](https://www.conventionalcommits.org/): `feat: …`, `fix: …`,
  `docs: …`, `refactor: …`, `test: …`, `build: …`, `ci: …`, `chore: …`, optionally with a scope,
  `feat(client): …`, and `!` for a breaking change, `feat!: …`. A check rejects other titles. The
  title becomes the commit message on `main`, and the release tooling derives versions and the
  changelog from it.
- The description says what changes and why, links the issue (`Closes #42`) and how it was tested.
- Keep pull requests small; one that takes more than half an hour to review should be split.
- Open early as a draft if you want feedback; the checks run on drafts too.
- A pull request needs one approval from someone other than the last person who pushed, the code
  owners' approval where a repository defines code owners, green checks and resolved review threads.
  It is merged by squashing; the branch is deleted afterwards.

## Code

Java projects build with Gradle (Kotlin DSL) on BellSoft Liberica JDK 25 or newer and apply the
Gradology convention plugin, which enforces the coding conventions: a build that fails a check is
fixed in the code, never by weakening the check. Every source file carries the SPDX license header
the build expects.

## License

Contributions are made under the license of the repository they are made to, Apache License 2.0
unless the repository says otherwise.
