# Contributing

This is about changing the framework itself. The rules for a planning repository's own content are in
[context/contributing.md](./context/contributing.md).

## Read first

- [context/maintaining.md](./context/maintaining.md): adding, moving, or removing a rule, or citing one
- [context/index.md](./context/index.md): finding the file that owns a rule
- [context/verification/index.md](./context/verification/index.md): planning how a change will be verified, or verifying
  it

## Delivery

- **Landing**: pull request, with bypass. Maintainers push to `master` directly, since few people write here; everyone
  else opens a pull request.
- **History**: linear and rebased, so each commit is one complete change. GitHub does not protect `master`.
- **Required checks**: none enforced by GitHub. The `Markdown` job runs on every push and pull request; a maintainer
  runs the same commands before pushing.

## Commit messages

[Conventional Commits](https://www.conventionalcommits.org/) with the scope `winter-context-planning`. The type is
usually `docs`; `feat`, `fix`, `refactor`, and `chore` also apply. Co-author agent-assisted commits the way your harness
does.

## Checks

A change passes the verification methods in [context/verification/matrix.md](./context/verification/matrix.md) before it
lands. Those methods follow winter-canon's
[verifiability matrix](https://github.com/c5xlabs/winter-canon/blob/master/verifiability-matrix.md) convention, which
governs how a repository declares them.
