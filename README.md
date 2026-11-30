![WayneTech terminal: Black Casebook](docs/waynetech.svg)

# Black Casebook

**Code review for committed changes in Pi.** Black Casebook adds `/review` so you can catch bugs and breaking changes before you merge, even if you haven't opened a pull request.

Part of **WayneTech**. For reviewing past coding sessions, see [Oracle](https://github.com/DevDyhrberg/pi-oracle).

## Quick start

Install the package:

```sh
pi install git:github.com/DevDyhrberg/pi-black-casebook
```

Open Pi in the Git checkout you want to review. If Pi is already open, run `/reload`. Then run:

```text
/review
```

Already cloned Black Casebook? Run `pi install .` from its root instead. If you previously installed `/review` by hand, move `~/.pi/agent/prompts/review.md` out of the `prompts/` directory so Pi loads only the packaged version.

## How `/review` works

A diff shows what changed, but not always what could break. `/review` traces changes to the code that depends on them so you can decide what needs fixing before you merge.

1. **Names the commits under review.** By default, it compares your branch tip with the point where your branch diverged from the default branch. It leaves uncommitted work out unless you ask to include it, so unrelated edits don't influence the findings.
2. **Reads beyond the diff.** It checks callers, tests, and configuration in the commits being compared. It looks for bugs, breaking changes, and missing or redundant tests, and separates new problems from ones that were already there.
3. **Explains each finding.** The report points to the relevant code, describes what triggers the problem, and suggests a fix. It identifies blockers and says what couldn't be verified.

For example, a finding might look like this:

> **Medium · Breaking change · High confidence — `api/orders.ts:42`**
>
> This change renames `nextCursor` to `cursor` in the orders response. `web/orders.ts:87` still reads `nextCursor` and stops when it's missing, so customers with more than one page of orders would only see the first page. Keep `nextCursor` available until clients migrate.

`/review` doesn't edit your files or change what's staged unless you ask for fixes. It may run a focused unit test to check a finding, but a clean report doesn't replace your usual tests or human sign-off.

## Usage

Use an argument to pick a different base, compare two commits, or target a pull request.

| Command | What it reviews |
| --- | --- |
| `/review` | Committed changes on your branch since it diverged from the default branch. |
| `/review origin/main` | Committed changes on your branch using `origin/main` as the base. |
| `/review abc123..def456` | The differences between two commits. |
| `/review 123 focus on backward compatibility` | Pull request #123, with extra attention to backward compatibility. Check out the PR branch first. |

You need Git. You only need the GitHub CLI (`gh`) when reviewing a pull request by number or URL. Black Casebook uses your existing Pi review instructions when it finds them; no extra skills or extensions are required.
