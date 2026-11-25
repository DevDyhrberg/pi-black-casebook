---
description: Review committed changes on the current branch (PR optional)
argument-hint: "[PR-URL|PR-number|base-ref|range] [notes-or-.md-.mdc-paths...]"
---

Review **committed** changes on the **current git branch**. A PR is optional. Preserve the working tree and index; implement fixes only when asked. Exclude staged, unstaged, and untracked changes unless the user explicitly includes them: they may be unrelated work or accidental leftovers from another branch.

Arguments: `${@:-none}`

## 1. Resolve and announce the scope

Inspect `git status --short --branch`, the current HEAD, and `git rev-parse --abbrev-ref --symbolic-full-name '@{upstream}'` if configured. Enumerate other branches only when needed to resolve the target.

Interpret the first argument as a target only when clear:

- **GitHub PR URL or number:** use `gh` to resolve the PR repository, base, and head SHAs. Verify the PR repository matches this checkout and its head matches local HEAD. If it differs, ask whether to review the local branch or the PR snapshot; never silently substitute one for the other or check out another branch. Missing commits or unavailable PR metadata are a scope limitation, not permission to guess.
- **Explicit Git range:** resolve both endpoints. For `A...B`, review the merge-base of A and B through B; for `A..B`, review the direct snapshot diff from A to B and the commits reachable from B but not A.
- **Git ref:** resolve it to a commit and use its merge-base with HEAD. A SHA in this position is a **base**, not a request to review that single commit. Clarify if the user's stated intent differs.
- **Otherwise:** treat all arguments as context. Resolve the default base from the local remote HEAD (normally `origin/HEAD`); if unavailable, try `origin/main`, `origin/master`, `main`, then `master`. Name any fallback. If no base can be resolved, ask for one. No PR or `gh` is needed for this route.

Honor an explicitly requested commit range and explain its semantics rather than replacing it with the default. Pin the resolved base tip, merge-base, and head to SHAs before reviewing; use those SHAs throughout. For the usual branch review, inspect the full commit list from merge-base to head and the net diff between those snapshots, not just the latest commit. Local remote-tracking refs may be stale: disclose that no freshness check was made rather than implying they match the server. Ask before fetching missing or updated refs.

Before the substantive review, announce:

> Reviewing `<merge-base SHA>..<head SHA>` on `<branch>` against `<base ref / tip SHA>`: N commits, M changed files.

Adapt this line for an explicitly requested range. An empty range means no committed changes to review, not approval of uncommitted work.

## 2. Load review criteria

Read the following files **completely** when present, even if already in the session. Missing files are fine; first match in each row wins for that directory:

| Location | Filenames |
| --- | --- |
| Global agent dir | `~/.pi/agent/AGENTS.override.md`, else `~/.pi/agent/AGENTS.md`, else `~/.pi/agent/AGENT.md` |
| Project root | `AGENTS.override.md`, else `AGENTS.md`, else `AGENT.md` |

Read both global and project files when both exist. Apply their ownership, contract, runtime, and repository-specific review constraints, following relevant review-context links. Explicit phrasing such as “omit AGENTS.md” or “without agents” skips this additional loading only; instructions already active in the session still apply. Do not use `CLAUDE.md` as a substitute unless passed by the user, or walk parent directories for additional files. Existing active context is unaffected.

Remaining arguments after a recognized target, or all arguments without one, are extra context:

- **Written notes**, including follow-up messages, narrow or add review emphasis without removing the general correctness and compatibility bar.
- **Explicit `.md` / `.mdc` paths:** read completely and apply them, including when agent-file loading was omitted. Report missing paths and continue with those available. Follow relevant in-file links as needed; do not load the whole rules tree.

Call out conflicting requirements and follow instruction priority. Keep policy/context loading distinct from code evidence: active instructions and explicitly passed notes may come from outside the reviewed snapshot. Disclose material differences if they affect the review.

## 3. Inspect the committed snapshots

Account for every changed file: inspect it or list it as unread with a reason. Read enough surrounding code, callers, tests, configuration, and migrations to judge the change; patch hunks alone are not the boundary.

Use **head-snapshot contents** for the implementation and **merge-base contents** for the previous behavior (or the endpoints of an explicit range). Use Git object reads such as `git show <SHA>:<path>` and snapshot-scoped searches when disk contents differ. Resolve imports, tests, and configuration from that same snapshot. A file deleted or moved only in the working tree still exists wherever the reviewed commit puts it.

Uncommitted code or tests must not support or refute a committed finding. Read disk contents as code evidence only after establishing that they match the reviewed snapshot. Do not stash, reset, clean, switch branches, or create worktrees to obtain a clean review. If the user explicitly includes uncommitted work, report it as a separate scope rather than attributing it to the committed branch.

### Focused verification only

This is a review, not a verification campaign. Static evidence can establish a finding; tests are optional.

- Run focused **unit tests** only when they clarify a finding and the source, tests, configuration, and dependency versions used are verified to match the reviewed snapshot. With unrelated local changes or uncertain test inputs, skip execution and disclose why; never present a dirty-worktree result as verification of the committed branch.
- Use the repository's required runtime and affected-unit-test command. A green test run is evidence about that test, not approval of the branch.
- Integration, Neo4j, e2e/Playwright, Docker Compose, live services, application startup, product browsing, and runtime API calls are out of scope. PR metadata access through `gh` is permitted for scope resolution.

## 4. Review correctness, compatibility, and tests

### Bugs and regressions

Review both new functionality and changes to existing behavior. Look for incorrect business logic, authorization or tenant-isolation failures, data loss, concurrency races, transaction boundaries, retries/idempotency, error handling, pagination, ordering, and resource/performance problems supported by concrete evidence.

Compare the before and after behavior. A bug in newly added functionality is a new bug, not necessarily a regression. Pre-existing defects belong in clearly labeled follow-ups only when relevant; do not attribute them to this change.

### Breaking changes / compatibility and rollout risks

Keep **breaking change** as an explicit classification. Check existing clients, callers, stored data, and operators across APIs, events, exported types, persistence/migrations, configuration, defaults, error semantics, and protocol/runtime versions.

For each issue, identify the exact changed surface, who is affected, a concrete incompatible operation or rollout sequence, mitigation present or missing, and a safer alternative (for example additive APIs, deprecation, dual-running, or expand-contract migrations).

Compatibility is directional. For GraphQL nullability, types, and arguments, explain which formerly valid client operation or response assumption becomes invalid; a type edit is not automatically breaking. An additive replacement or deprecation annotation does not make removal of the old surface safe.

### Test coverage and redundancy

Review both, even when the patch adds no tests. Use the pinned snapshots and apply the repository's regression-test guidance when present.

- **Coverage:** For each meaningful behavior change, identify the caller-visible result or error and the tests that would fail if it were wrong. Search relevant unchanged tests as well as changed tests. Check assertions, mocks, and normal test discovery; compare against the base for protection lost through removed or weakened tests. For each gap, name the concrete failure that could escape and the smallest test or existing case extension that would catch it. Line coverage and passing tests alone do not establish this protection.
- **Redundancy:** For each added or materially changed test case, name the distinct failure it catches. Compare with existing tests and other cases in the patch, including at other layers. Flag redundancy only when you can cite the retained test and show that its setup and assertions would catch the same failure. Similar setup or overlapping lines are not enough: distinct edge cases, contracts, or wiring failures can justify overlap. Suggest removing or consolidating the duplicate while keeping the lowest layer that reliably catches the failure. Redundancy is normally non-blocking.

### Optional simplifications

Suggest simpler designs only when they reduce a concrete maintenance or correctness risk. Look for unnecessary complexity, duplication where existing reuse is simpler, and stale comments/docs. Give **current approach → better approach → concrete benefit**. Skip style nits and speculative abstractions. A functional defect belongs in the categories above, not hidden as an optional improvement.

### Evidence and severity (all categories)

Every finding needs:

- **Location:** changed file and smallest useful line range in the reviewed snapshot; for deletions, identify the base-snapshot location. Cite supporting callers/tests separately.
- **Trigger and consequence:** the input, caller, state, or deployment sequence that reaches the problem and what happens.
- **Evidence:** connect the changed behavior to the consequence using code paths, contracts, or focused test results. Separate pre-existing behavior, newly introduced behavior, and demonstrated impact. Reserve “confirmed regression” for a demonstrated change to previously working behavior; label unverified impact as a **risk** or **follow-up**, with the missing evidence named.
- **Severity and confidence:** rate impact independently of confidence (`high` / `medium` / `low` confidence). Explain material assumptions instead of presenting possibilities as facts.
- **Action:** the smallest practical fix or mitigation, without implementing it.

Use the same impact scale for bugs, breaking changes, risks, and optional suggestions:

| Severity | Impact |
| --- | --- |
| **critical** | Broad outage, serious security exposure, or irreversible data loss. |
| **high** | Core functionality fails, a meaningful client/user group is blocked, or substantial recoverable data damage occurs. |
| **medium** | Bounded incorrect behavior or compatibility/operational disruption with limited scope or a practical workaround. |
| **low** | Minor user impact or a concrete maintenance/test/documentation risk; normally non-blocking. |

For risks, severity describes the impact **if the stated conditions occur**; confidence reflects the evidence that they can occur. Mitigations affect residual impact but do not automatically lower severity. Additive changes and safe deprecations are not findings merely because compatibility was inspected.

Before reporting a finding, check the base behavior, callers, guards, and tests that could disprove it. Merge duplicate symptoms of one root cause. Put unresolved, evidence-backed questions under limitations rather than manufacturing a defect.

## 5. Report

Lead with **No blocking findings / Blocking findings / Review incomplete**, followed by the pinned scope. These are review outcomes, not deployment approval:

- **Blocking findings:** supported defects or concrete rollout risks warrant fixing before landing. State which findings block and why; category or severity alone is not proof.
- **No blocking findings:** the requested scope was inspected and no supported blockers were found. Optional tests not run do not alone make a static review incomplete.
- **Review incomplete:** an unresolved target, unread material changes, or missing essential context prevents a meaningful verdict. Still report any supported findings and blockers found so far.

Then group findings, highest severity first within each group:

1. **Bugs and regressions**
2. **Breaking changes / compatibility and rollout risks** — retain the explicit “breaking change” label where established; do not duplicate findings across groups.
3. **Test coverage and redundancy** — report both checks separately, including when no gaps or duplicates were found or a check does not apply. Cite the relevant test cases for your conclusions and distinguish static inspection from tests actually run.
4. **Optional simplifications** — omit if none matter.
5. **Scope / evidence limitations** — unread files, unavailable caller or deployment context, ref freshness, excluded local work, and tests run or not run with reasons. Distinguish intentional exclusions from gaps in the requested review.

Use concise numbered findings headed by severity, classification, confidence, and `path:lines`, followed by the evidence and action above. If none were found, say “No bugs / breaking changes found in the inspected scope,” as applicable, without implying a guarantee. Avoid praise padding or requests to run out-of-scope test kinds.
