# qbit-webhooks

Level: Installed by others

## Before editing

Read [README.md](README.md), [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_STYLE.md](CODE_STYLE.md) for setup and conventions on this branch.
For vulnerability reports, follow [SECURITY.md](SECURITY.md).

## Where to work

Start in `src/`. Check dependencies and build plugins in `pom.xml`.
Use `checkstyle/` for style rules.
Use a local receiver or stub in delivery tests. Keep test messages out of live destinations.

## Checks

Check active profiles in `pom.xml` and use the test procedure for the affected module.
Update `CHANGELOG.md` for user-visible changes.
Run `git diff --check` and report failed or skipped checks, including any missing prerequisites.

## Differences

This branch has no root Maven wrapper. Check its Maven and JDK requirements before building.
