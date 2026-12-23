# Contributing

Thank you for helping improve FUTMinna Campus Transit OSS. Contributions from students, university transport teams, and the wider open-source community are welcome.

## Before you start

- For bugs and proposed features, use the repository's issue forms when available.
- For substantial changes, open an issue first to discuss the problem and approach.
- Do not put credentials, private passenger information, or sensitive real-time location data in issues, commits, screenshots, or test fixtures.
- For a security vulnerability, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## Branch names

Create a short, descriptive branch from `main` using one of these prefixes:

- `feature/` — new capability, for example `feature/route-favourites`
- `fix/` — bug fix, for example `fix/stale-vehicle-position`
- `docs/` — documentation, for example `docs/api-setup`
- `chore/` — maintenance, for example `chore/update-dependencies`
- `test/` — test-only change, for example `test/route-validation`

Use lowercase kebab-case after the prefix. Keep each branch focused on one change.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>[optional scope]: <short imperative summary>
```

Common types are `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, and `chore`. Add `!` for a breaking change and explain it in the commit body or footer.

Examples:

```text
feat(routes): add accessible stop descriptions
fix(api): reject expired vehicle locations
docs: explain local development setup
```

## Pull requests

Before requesting review:

1. Rebase or merge the latest `main` and keep the change focused.
2. Explain the problem, the solution, and any user-visible or API impact in the PR description. Link related issues.
3. Add or update tests for behavior changes; run the relevant checks and report the results. If a check cannot be run, explain why.
4. Update documentation and examples when behavior or setup changes.
5. Check that the diff contains no secrets, personal data, or unlicensed material.
6. For changes affecting passenger data or location handling, describe the privacy and retention implications.

Pull requests need a maintainer review and passing applicable automated checks before merge. Maintainers may request revisions or decline changes that conflict with project goals, safety, privacy, or the code of conduct.

## Decisions and licensing

Discuss significant API, data-format, or architectural changes before implementation. Until the project publishes an explicit software license and contribution policy, do not assume that code submitted here may be redistributed or relicensed.
