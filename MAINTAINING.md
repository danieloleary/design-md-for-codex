# Maintaining This Skill

Made by Dan O'Leary for friends, builders, and people tired of generic AI UI.

Codex moves fast. This repo stays useful by checking the public skill, the docs, and the design files as changes land.

For the short maintainer checklist, see `MAINTENANCE-CHECKLIST.md`.

## Drift Check

`.github/workflows/stay-current.yml` runs on pushes to `main` and pull requests into `main`. To check public drift between changes, run `./qa/ci-check.ps1` locally or use the manual workflow on `main`. The workflow checks that:

- The public install prompt still points at a real skill folder.
- The GitHub Pages showcase and important public files return `200`.
- `DESIGN.md` files pass the latest `@google/design.md` linter.
- `tokens.json` parses.
- The page avoids common encoding artifacts.
- Required skill, example, and QA files are present.

If the drift check fails, treat it as signal. The usual fixes:

- Update the install wording if Codex changes skill-installer phrasing.
- Update `skills/design-system/SKILL.md` if Codex skill conventions change.
- Update `skills/design-system/references/DESIGN.md` if the DESIGN.md validator gets stricter.
- Update the showcase links if GitHub Pages behavior or repo paths change.

## Manual Release Check

Before sharing a release, run:

```powershell
.\qa\smoke-test.ps1
```

That script uses the local Codex skill-installer helper, installs the public GitHub skill into a temp folder, validates the package when the validator exists, lints the design files, parses tokens, and prints the manual Codex QA prompt.

Then run the fixture:

```text
Use $skill-installer to install https://github.com/danieloleary/design-md-for-codex/tree/main/skills/design-system
```

Restart Codex, open `qa/fixture`, and ask:

```text
$design-system Make this page follow DESIGN.md.
```

The result should pull the fixture away from its intentionally generic blue-gradient start and toward the local `DESIGN.md` rules.

## Release Rule

Cut a new release when a change makes the skill easier to install, easier to trust, easier to test, or easier to share. Keep small copy-only tweaks on `main` unless they change the launch packet or public instructions.
