# Development Workflow

## Before coding
- Read `AGENTS.md` and the relevant docs.
- Inspect the repository tree, package manifest, lockfile, and current branch.
- Confirm the actual framework and available scripts.
- Check whether the task already exists or is partly implemented.

## During coding
- Make small, focused changes.
- Follow existing naming and component conventions.
- Keep content separate from layout when practical.
- Avoid unnecessary dependencies and global side effects.
- Handle loading, empty, error, and success states where relevant.
- Keep secrets out of source control.

## Before committing
Run the scripts that actually exist in the repository, such as:
- install using the package manager indicated by the lockfile;
- lint;
- type-check;
- unit/integration tests;
- production build.

Do not invent commands. If a script is missing, say so and recommend whether it should be added.

## Commit and review
Use concise commit messages describing the change. Review the diff for accidental deletions, secrets, generated files, accessibility regressions, and documentation drift. Update `CHANGELOG.md`.

## Pull request description
Include purpose, key changes, screenshots for visual work, tests run and results, deployment impact, environment changes, and known limitations.
