![BLACK-CASEBOOK-02 terminal banner](docs/w-tec-sys.svg)

# Black Casebook

**Review committed code in [Pi](https://pi.dev), with or without a pull request.** Run `/review` before merging to catch bugs, breaking changes, and gaps or duplication in tests. For reviewing past coding-agent sessions instead, see [Oracle](https://github.com/DevDyhrberg/pi-oracle).

Black Casebook ships one [prompt template](prompts/review.md), not an extension or a static analyzer. Pi expands `/review` into instructions for its coding agent. The agent uses its available tools to inspect Git snapshots and surrounding code, then writes a report in the conversation.

## Install and load

Once the [first release](https://github.com/DevDyhrberg/pi-black-casebook/releases) is published, install the `stable` branch:

```sh
pi install git:github.com/DevDyhrberg/pi-black-casebook@stable
```

Run `pi update --extensions` to pick up published releases. To follow `main` instead, omit `@stable`.

For a local checkout, run `pi install .` from the package root. If you previously installed the template by hand, move `~/.pi/agent/prompts/review.md` out of the `prompts/` directory to avoid a duplicate command. Open Pi in the Git checkout you want to review, or run `/reload` if it's already open. Use `pi list` to see configured packages.

## Choose what to review

| Command | Scope |
| --- | --- |
| `/review` | From where the current branch diverged from the locally known default branch to `HEAD`. |
| `/review origin/main` | From the merge base of `origin/main` and `HEAD` to `HEAD`. A lone SHA also acts as a base, not as a request to review one commit. |
| `/review abc123..def456` | The direct diff between the two committed snapshots. With `abc123...def456`, the starting point is their merge base instead. |
| `/review 123 focus on backward compatibility` | GitHub PR #123, with extra attention to compatibility. A PR URL works too. |

You need Git, and `gh` only for PR targets. The PR route checks that the PR belongs to this repository and its head matches local `HEAD`. If they don't match, the agent asks which snapshot to review instead of switching branches. Local refs can be stale; the agent is told to ask before fetching.

Add written notes or paths to `.md` or `.mdc` files to provide review context. The prompt also tells the agent to read the global and project `AGENTS` guidance it finds unless you opt out of that additional read with `omit AGENTS.md`. Instructions already active in Pi still apply.

## What the agent does

1. **Announces the scope.** It resolves the endpoints to commit SHAs and names the range and branch before reviewing. By default, staged, unstaged, and untracked changes are excluded. If you explicitly include them, the agent reports them separately.
2. **Checks the code around the diff.** It compares committed snapshots and follows affected callers, tests, and configuration. It separates newly introduced issues from pre-existing ones. The review can be static; focused unit tests are optional and only appropriate when the test inputs match the reviewed snapshot. Integration tests and live-service checks are out of scope.
3. **Reports what it found.** The report starts with **No blocking findings**, **Blocking findings**, or **Review incomplete**. Findings cite the relevant code, explain the trigger and consequence, and suggest a fix. The report distinguishes bugs from compatibility risks and calls out test gaps, redundant tests, and anything it couldn't verify. No blockers found is not approval to deploy.

## Data and side effects

The template asks the agent to preserve your working tree and index and to implement fixes only on request. This is a prompt instruction, not a read-only sandbox. Review the template before using it with an agent that can run commands.

Code, diffs, review instructions, and command output the agent reads may be sent to Pi's configured model provider. A PR lookup also contacts GitHub through `gh`. Black Casebook does not write a separate report file; the result appears in the Pi conversation and can be retained in its session history.

## Cutting a release

On GitHub, open **Actions → Release → Run workflow** on `main`. Choose `current` for the first release (`v0.1.0`), then choose `patch`, `minor`, or `major` to bump the version for future releases. The workflow checks that the prompt exists, pushes the tag, publishes a GitHub Release with generated notes, and then advances `stable`. It does not publish to npm.

You can also push a `vX.Y.Z` tag that matches `package.json` at the tagged commit. If the tag was pushed but publication or the `stable` update failed, retry from that tag: `gh workflow run release.yml --ref vX.Y.Z`.
