# Black Casebook

Evidence-first code review for Pi. `/review` inspects committed changes on the current branch, with or without a GitHub pull request. It leaves the working tree and index unchanged unless you ask for fixes.

## Install

Once the repo is on GitHub, replace `YOUR-ACCOUNT` with the owner:

```sh
pi install git:github.com/YOUR-ACCOUNT/black-casebook
```

To install from a local checkout instead, run `pi install .` from the repo root. Either install makes `/review` available across projects.

If you already have a standalone `~/.pi/agent/prompts/review.md`, back it up outside `prompts/` so Pi loads only the packaged command. Run `/reload` in an existing Pi session after installing.

## Usage

```text
/review
/review origin/main
/review abc123..def456
/review 123 focus on backward compatibility
```

Run from the Git checkout you want to review. Git is required; the GitHub CLI (`gh`) is only needed when targeting a pull request. The prompt uses your existing global and project agent instructions as review context when present. No skills or extensions are required.
