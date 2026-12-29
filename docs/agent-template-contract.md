# Agent template source, build, and verification contract

This page records the observed contract for the repository-context example at base revision
`3a14d449b5044f983672c5b2ae328cb7aa2f2e8b` (main, checked before this documentation change).
The direct Agent Tool Platform dependencies are pinned to `0.4.0`; the repository requires Node
`>=24`. The platform's [documentation-driven development pilot at reviewed revision
`2f49714c158fc846895ea4081b7e2891c3c6b5e0`](https://github.com/ashergarland/agent-tool-platform/blob/2f49714c158fc846895ea4081b7e2891c3c6b5e0/docs/documentation-driven-development.md)
is guidance under review, not a released dependency or owner approval for this contract.

Lifecycle and evidence are separate. `unassigned` means an observed behavior has not been granted
supported status by owner approval; `verified` describes the evidence, not approval. These rule IDs
are stable local identifiers; do not reuse an ID for a different rule.

| ID | Behavior | Owner; lifecycle | Evidence |
| --- | --- | --- | --- |
| `ACT-SOURCE-001` | Canonical source and definition validation | Template maintainer; unassigned | Verified for the linked parser and loader cases |
| `ACT-BUILD-001` | Deterministic composition and generated outputs | Template maintainer; unassigned | Verified for the current valid build and deterministic-output tests |
| `ACT-CHECK-001` | Non-mutating generated-output check | Template maintainer; unassigned | Partial: stale-lock check is tested; per-output missing/stale and obsolete-adapter cases are not |
| `ACT-ROUTE-001` | Routing and evaluation ownership boundary | Template maintainer; unassigned | Partial: source marks routing as unconsumed; evaluation behavior is missing |
| `ACT-PREP-001` | Downstream preparation boundary | Template maintainer; unassigned | Partial: API compatibility is tested with synthetic readiness only |

No owner approval or lifecycle decision is established by the implementation or tests. No open
decision is silently resolved here: whether routing or evaluation becomes executable template
behavior, and who approves such behavior, remain for the template maintainer to decide.

## Contract rules

### `ACT-SOURCE-001` — canonical source

- **Owner; lifecycle; applicable version:** Template maintainer; unassigned; source schema version
  `1`, agent `repository-context@1.0.0`, and direct Platform package pins `0.4.0`.
- **Prerequisites and behavior:** Run with Node `>=24` and dependencies installed from
  `package-lock.json`. `agent.yaml` supplies the stable ID, name, version, instruction path, and
  capability selections. `instructionsFile` must resolve to a file inside the repository. The
  wrapper rejects malformed YAML, unknown or missing source fields, duplicate capability
  selections, unsupported YAML features, and invalid instruction paths before constructing the
  canonical Agent Kit definition.
- **Observable result and effects:** A valid source plus instruction text becomes an
  `AgentDefinition`; line endings in instruction text are normalized. Loading source does not write
  generated files.
- **Failure and recovery:** The wrapper reports invalid source or missing instructions as errors.
  Correct the source or its repository-relative path, then rerun the build/check command.
- **Acceptance examples:** Positive: the checked-in source loads `instructions/agent.md` and the
  two selections `ast-summarizer` and `git-optimizer` into the repository-context definition.
  Negative: malformed YAML or a missing declared instruction file is rejected.
- **Authority and evidence:** [`agent.yaml`](../agent.yaml), the parser/loader in
  [`scripts/build-agent.mjs`](../scripts/build-agent.mjs), and
  [`tests/build-agent.test.mjs`](../tests/build-agent.test.mjs) (valid mapping, malformed YAML,
  missing instructions, path and schema validation cases). The negative cases are tested through
  the exported parser/loader, not as separate CLI invocations.

### `ACT-BUILD-001` — composition outputs

- **Owner; lifecycle; applicable version:** Template maintainer; unassigned; Node `>=24`, exact
  dependencies in `package-lock.json`, and Agent Kit/capability registry `0.4.0`.
- **Prerequisites and behavior:** With valid canonical source and installed locked dependencies,
  `npm run agent:build` loads the static first-party Registry bundled in the installed package and
  delegates composition and adapter creation to Agent Kit.
- **Observable result and effects:** The current example resolves `ast-summarizer@0.1.1` and
  `git-optimizer@0.1.0`, both with the `local-package` profile and `local-stdio` binding. The build
  writes `agent.lock`, `.github/agents/repository-context.agent.md`, and `.vscode/mcp.json`; it
  removes obsolete `*.agent.md` files in `.github/agents/`, leaving unrelated files there alone.
  Repeated builds with identical source and lockfile produce byte-identical outputs. Build reports
  readiness but does not install capability artifacts or configure the environment.
- **Failure and recovery:** Source, Agent Kit validation, or capability resolution failures stop the
  build. Correct the source or pinned inputs, rebuild, and review the generated diff.
- **Acceptance examples:** Positive: the checked-in source builds the three paths above and reports
  the two resolved capabilities. Negative: an invalid source fails rather than producing a new
  composition; a stale generated adapter is removed by a write build.
- **Authority and evidence:** [`package.json`](../package.json),
  [`package-lock.json`](../package-lock.json), [`agent.yaml`](../agent.yaml),
  [`scripts/build-agent.mjs`](../scripts/build-agent.mjs), and
  [`tests/build-agent.test.mjs`](../tests/build-agent.test.mjs) (two-capability build, pinned
  versions, repeated-output equality, stale-adapter cleanup). The current CLI build was also run
  successfully. `generated/` contains only `.gitkeep`; it is not written by this build, and its
  future ownership is left open as tracked by [issue #1](https://github.com/ashergarland/agent-composition-template/issues/1).

### `ACT-CHECK-001` — check mode

- **Owner; lifecycle; applicable version:** Template maintainer; unassigned; same source and
  dependency prerequisites as `ACT-BUILD-001`.
- **Prerequisites and behavior:** `npm run agent:check` computes the expected outputs in memory and
  compares their bytes with checked-in files. It also checks for obsolete generated agent files.
- **Observable result and effects:** A clean repository reports verified; missing, different, or
  obsolete output causes a mismatch error and nonzero CLI exit. Check mode does not repair or
  otherwise mutate generated files.
- **Failure and recovery:** Review the reported mismatch, run `npm run agent:build`, inspect the
  generated diff, then run `npm run agent:check` again.
- **Acceptance examples:** Positive: the checked-in outputs pass check mode. Negative: after
  changing instruction source without rebuilding, check mode detects the stale lock and leaves its
  bytes unchanged.
- **Authority and evidence:** [`scripts/build-agent.mjs`](../scripts/build-agent.mjs) and
  [`tests/build-agent.test.mjs`](../tests/build-agent.test.mjs) (cwd-independent CLI check and
  stale-lock/non-mutation test). Evidence is partial: per-output stale/missing and obsolete-adapter
  check-mode regressions are not asserted by current tests. Extending those tests is tracked in
  [issue #2](https://github.com/ashergarland/agent-composition-template/issues/2) and is not part
  of this documentation change.

### `ACT-ROUTE-001` — routing and evaluations

- **Owner; lifecycle; applicable version:** Agent owner for any future cross-capability policy;
  template maintainer for template behavior; unassigned; no routing/evaluation contract version is
  established.
- **Prerequisites and behavior:** No routing or evaluation execution prerequisites are defined.
  `routing/workflows.yaml`, `workflows/`, and `evaluations/` are agent-owned source locations. The
  current composition build does not consume them or implement routing, workflow, or evaluation
  behavior.
- **Observable result and effects:** Changes to these files alone do not configure executable
  routing or evaluate the composed agent in this template.
- **Failure and recovery:** There is no routing/evaluation execution or recovery behavior in this
  build. A new agent owner must propose the desired contract, name its owner and version, and add
  positive and negative acceptance examples before implementation; keep unapproved intent proposed
  or unassigned.
- **Acceptance examples:** Positive: changing the current routing placeholder does not change the
  generated build. Negative: do not claim a capability is routed or evaluated merely because a
  routing/evaluation file exists.
- **Authority and evidence:** [`routing/workflows.yaml`](../routing/workflows.yaml),
  [`README.md`](../README.md), and the build inputs in
  [`scripts/build-agent.mjs`](../scripts/build-agent.mjs). No tests establish routing or evaluation
  execution; `evaluations/` currently has no authored test cases.

### `ACT-PREP-001` — downstream preparation

- **Owner; lifecycle; applicable version:** Template maintainer for the composition boundary and
  the relevant Platform API owners for preparation; unassigned; Platform `0.4.0`.
- **Prerequisites and behavior:** The output of composition can be passed to Platform
  `createPreparationPlan()` and `prepareAgent()` APIs. The template's test uses synthetic
  environment/readiness evidence.
- **Observable result and effects:** That test verifies a deterministic plan and a prepared result
  for its synthetic ready environment. This repository does not itself install capabilities, start
  MCP processes, configure providers, deploy resources, or persist/manage Agent Instance state.
- **Failure and recovery:** Real environment setup and missing-prerequisite recovery are outside
  this template's verified behavior; use the downstream Platform preparation contract and its
  owner guidance rather than interpreting a build as preparation.
- **Acceptance examples:** Positive: the synthetic readiness fixture is accepted by the public
  preparation APIs. Negative: do not claim that a successful build or synthetic test proves real
  installation, authentication, deployment, or persistent instance management.
- **Authority and evidence:** [`tests/build-agent.test.mjs`](../tests/build-agent.test.mjs)
  (Platform Prepare API compatibility test) and [`README.md`](../README.md) (lifecycle boundary).
  Real preparation, live capability execution, and persistent downstream lifecycle are untested
  here.

## Public behavior map

| Behavior | Contract | Source and evidence |
| --- | --- | --- |
| Canonical identity, instructions, and two capability selections | `ACT-SOURCE-001` | [`agent.yaml`](../agent.yaml), [`instructions/agent.md`](../instructions/agent.md), [`tests/build-agent.test.mjs`](../tests/build-agent.test.mjs) |
| Build, dependency pins, deterministic lock, and VS Code outputs | `ACT-BUILD-001` | [`scripts/build-agent.mjs`](../scripts/build-agent.mjs), [`package.json`](../package.json), [`package-lock.json`](../package-lock.json), [`tests/build-agent.test.mjs`](../tests/build-agent.test.mjs) |
| Non-mutating byte/stale-output check | `ACT-CHECK-001` | [`scripts/build-agent.mjs`](../scripts/build-agent.mjs), [`tests/build-agent.test.mjs`](../tests/build-agent.test.mjs) |
| Routing/evaluation boundary | `ACT-ROUTE-001` | [`routing/workflows.yaml`](../routing/workflows.yaml); execution evidence missing |
| Downstream preparation boundary | `ACT-PREP-001` | [`tests/build-agent.test.mjs`](../tests/build-agent.test.mjs); synthetic evidence only |

## Adapting the template

For a new agent, update the identity, version, and capability selections in `agent.yaml`, and edit
the declared canonical instruction file. Use the exact locked package Registry to discover
capability IDs; record intentional version/profile selections in the source. Define cross-capability
routing policy and acceptance cases as the agent owner, but do not assume `routing/workflows.yaml`
is read by this build. Add positive and negative evaluation cases only with an explicit owner and
contract; current evaluation execution is not provided.

Before changing behavior, propose the rule delta under an existing stable ID (or a new ID for a
distinct rule), set lifecycle and evidence separately, and include observable success and failure
examples. Record owner decisions and version/revision scope. Implement and verify those cases, then
update this contract and related guidance in the same PR. For an internal refactor, instead record
why behavior is unchanged and the regression evidence. These checks are advisory and do not replace
existing repository checks.

## Proposed documentation-impact mapping

The template maintainer owns this proposed mapping at base revision
`d2f32142027b1091d16ad02686295bd35a820432`; the underlying source and dependency versions remain
those recorded above. Changes to `agent.yaml` or `instructions/` (canonical source),
`routing/`, `workflows/`, or `evaluations/` (agent-owned policy locations), and
`scripts/build-agent.mjs`, `package.json`, or `package-lock.json` (build inputs) should be reviewed
against this contract, `docs/agent-template-contract.md`. The agent owner also owns any future
cross-capability routing policy.

Proposed acceptance examples: changing `agent.yaml` together with this contract is a matched
documentation change; changing `agent.yaml` with only `README.md` is not. Changing only
`README.md` is outside the mapped source paths. A match does not establish that the documentation
is correct: findings are advisory and a human must review their substance and any explanation.
The map is a local proposal, not an installed or passing check; integration awaits a reviewed,
immutable Platform revision. Owner approval is still open.

For this mapping PR, main was `d2f32142027b1091d16ad02686295bd35a820432`; the only open local PR
was this one. Platform [pilot #37](https://github.com/ashergarland/agent-tool-platform/pull/37) is
closed and its [consumer extension #39](https://github.com/ashergarland/agent-tool-platform/pull/39)
is still draft. Local issues [#1](https://github.com/ashergarland/agent-composition-template/issues/1)
and [#2](https://github.com/ashergarland/agent-composition-template/issues/2) remain overlapping
work as described below.

Verification: parsed the JSON with `python3 -m json.tool` and used local Python assertions to check
the exact fields, nonempty values, safe existing paths, Markdown docs, and literal file/directory
matching. The assertions covered each mapped area, the examples above, and similar unmatched path
names. Relative Markdown links resolve, and `git diff --check` passed. No Markdown linter is
configured. The shared checker, workflow integration, real Git rename/deletion handling, and
missing-history behavior were not tested; no build or application tests were run for this
documentation-only mapping. No owner approval is inferred from these checks.

## Verification record and overlapping work

Checked against base/main `3a14d449b5044f983672c5b2ae328cb7aa2f2e8b`:

- `npm run agent:build` — passed for `repository-context@1.0.0`; generated three expected outputs
  without a tracked generated-file diff.
- `npm run agent:check` — passed for the same source and resolved capabilities.
- `npm test` — all 24 existing tests passed. These include malformed YAML and missing instruction
  cases through the parser/loader, and a stale-lock check that verifies non-mutation.
- `git diff --check` — passed for the final documentation diff.
- Relative Markdown links — all local paths resolve; there are no local anchor links in these
  changes.
- CI run `51864505949` on the initial draft head reported `action_required` with zero jobs and no
  failed-job logs; it supplied no additional test evidence. The latest completed main CI run
  `36222775357` succeeded.
- No Markdown linter is defined in `package.json`; formatting and local links are reviewed as part
  of this documentation change.

Issues [#1](https://github.com/ashergarland/agent-composition-template/issues/1) and
[#2](https://github.com/ashergarland/agent-composition-template/issues/2) are the overlapping open
work. This change documents that `generated/` currently holds only `.gitkeep` without changing
ownership, and records the existing check-mode test gap without adding tests. Issue #2 retains the
per-output check-mode regression-test work.
