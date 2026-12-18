# Evidence: lean orchestrator

Measurements behind seven candidate rules and one setting for an agent that orchestrates
implementer and reviewer sub-agents. Applied together on one project, rules 1 to 7 came with
69% fewer implementer and reviewer tokens per modified line at comparable pull request size
(sheet 0, with its limits).

**None of these rules is a kernel rule.** They are proven on a single project,
`quittance-rs`, and the kernel admits a rule only once it has proven itself across
projects. An orchestrator skill waits for a second project.

## Candidate rules and their evidence level

| # | Candidate rule | Evidence level | Sheet |
|---|---|---|---|
| 1 | Start a new implementer for every correction round; never resume the conversation of a finished agent. | weak indication | 3 |
| 3 | Never poll: commit in the foreground, wait for CI with a single blocking call that returns when CI ends, and read only the filtered logs of failed jobs. | strong indication | 1 |
| 4 | Each sub-agent returns a single final report of 10 lines at most. | strong indication | 1 |
| 5 | Keep outputs targeted: `git diff --stat` first, then read only the needed line ranges of a file. | applied, not measured | none |
| 6 | Compare screenshots by sha256; the orchestrator reads each one once, reduced to 50%. | applied, not measured | none |
| 7a | Handle one pull request per session. | strong indication | 1 |
| 7b | Give every brief a "Done when" section that commands can verify. | strong indication | 2 |
| 8 | Run `git submodule update --init` in every new worktree before any work. | verified (bug and fix) | 4 |

Rule 7b is close to the "Acceptance criteria" of `templates/feature-contract.md`; it adds
that commands verify them.

Rule 8 needs no new kernel rule: the hook wrapper in `templates/githook` blocks a commit
when `.agents` is empty and names the command to run. See also the Install and Upgrade
sections of the README.

### Settings used, not proven

Rule 2 is a setting of the measured runs, not a proven rule: no separate QA, and no agent
to wait for CI. Evidence level: applied, not measured. It does not replace the QA role or
the QA step of the kernel's flow.

## Sources

Written on 2026-12-18 from a local summary report. No figure was added: everything comes
from that report, except the tokens per line of each pull request and the orchestrator
medians, recomputed from its tables.

These sources are local and not versioned:

- **Baseline**: local measurement JSON of 2026-12-06, with its local notes.
- **New rules**: local measurement JSON of 2026-12-18, lots 1 to 5.
- **Lot brief**: brief of the lots, local.

Pull request numbers and commit 16cd663 refer to `quittance-rs`. The measurement JSON of
the runs has no pull request field: each agent is attached to its pull request through its
session and its task description (for example #46 is session 4590d2e6, lot 5).

## Sheet 0: the whole package

- **Rule**: rules 1 to 7 of the orchestrator prompt, applied together.
- **Hypothesis**: at equal size, the package reduces the token cost of a pull request.
- **Metric**: implementer + reviewer tokens per modified line, pull requests of 390 to
  970 lines.
- **Baseline**: 31.8k tokens/line, that is 80.8M for 2,537 lines (n=4 pull requests: #27,
  #29, #31+#35, #32+#37; orchestrator sessions 543c045a and b0114f2b).
- **Measurement**: 9.8k tokens/line, that is 23.6M for 2,419 lines, a change of −69%
  (n=4 pull requests: #43, #44, #45, #46).
- **Sources**: baseline JSON, new rules JSON, the pull requests above.
- **Limits**:
  - Before/after without a control: the brief, sequential instead of parallel execution,
    the short orchestrator and the absence of rounds all changed at the same time.
  - n=4 on each side, with strong noise: lot 3 (722 lines) took 8.6M, lot 4 (728 lines)
    3.1M.
  - The content of the pull requests differs between the two series (CI, e2e and lots A-C
    against a frontend reorganization).
  - The orchestrator is excluded from the metric: in the baseline it covered several pull
    requests and cannot be attributed to each one.
  - In favor: the worst new lot (lot 2: 17.5k/line) stays below the best baseline
    (#29: 23.1k/line).
- **Level**: strong indication. Not "verified": before/after without a control, n=4.

Implementer + reviewer tokens per line, by pull request:

| Series | Pull request | Lines | Impl. + rev. | k/line |
|---|---|---|---|---|
| Baseline | #27 | 393 | 14.6M | 37.2 |
| Baseline | #29 | 420 | 9.7M | 23.1 |
| Baseline | #31 + #35 | 755 | 29.5M | 39.1 |
| Baseline | #32 + #37 | 969 | 27.0M | 27.9 |
| New rules | #43 lot 2 | 468 | 8.2M | 17.5 |
| New rules | #44 lot 3 | 722 | 8.6M | 11.9 |
| New rules | #45 lot 4 | 728 | 3.1M | 4.3 |
| New rules | #46 lot 5 | 501 | 3.7M | 7.4 |

## Sheet 1: one pull request per session, no polling, short reports

- **Rule**: one pull request per session (7a), no polling (3), one final report of
  10 lines at most per sub-agent (4).
- **Hypothesis**: an orchestrator limited to one pull request, which does not query CI in
  a loop and receives only short reports, stays small.
- **Metric**: orchestrator turns and tokens, per pull request.
- **Baseline** (n=2 sessions):
  - 543c045a: 110 turns, 15.9M for about 6 pull requests (≈ 2.65M each if spread evenly).
  - b0114f2b: 258 turns, 39.3M, maximum context 274k, for lots A, B, C, CI and debugging.
- **Measurement**: 9 to 16 turns (median 15), 0.62 to 1.15M (median ≈ 0.9M) per pull
  request (n=6: #39, #42, #43, #44, #45, #46).
- **Sources**: baseline JSON, new rules JSON; sessions 543c045a, b0114f2b.
- **Limits**:
  - The three rules are measured together: the gain cannot be attributed to any one of them.
  - Comparing per session mechanically favors the rule "one pull request per session". Only
    the comparison per pull request counts: ≈ 2.65M against ≈ 0.9M, and only for 543c045a
    ("about 6 pull requests": the denominator is approximate). b0114f2b cannot be reduced
    to a cost per pull request.
  - Values were read at the final report; several sessions were later resumed by mistake.
- **Level**: strong indication.

## Sheet 2: a brief whose "Done when" is verifiable by commands

- **Rule**: every brief carries a "Done when" that commands can verify (7b).
- **Hypothesis**: an executable end criterion gets the work right the first time and
  removes correction rounds, the largest cost in the baseline.
- **Metric**: number of correction rounds per pull request.
- **Baseline**: implementers relaunched 6 to 10 times by resuming their conversation (n=3:
  lots A, B, C; session b0114f2b). Extreme case: a22554e1, 182 turns, 46.3M.
- **Measurement**: 0 rounds over 6 pull requests (n=6: #39, #42 to #46). Lot 5 had one
  relay after a blockage, which is not a correction round.
- **Sources**: new rules JSON, baseline JSON, lot brief.
- **Limits**:
  - Confounded with sequential execution: lots A, B and C ran in parallel, which can cause
    rework unrelated to the brief.
  - Zero rounds also depends on how demanding the reviewer is: to be checked against the
    review reports.
  - Showing the difference between briefs requires quoting one from the baseline
    (transcripts kept).
- **Level**: strong indication; probably the main lever, not demonstrated.

## Sheet 3: a new implementer for every round

- **Rule**: a new implementer for every correction round, never resuming the conversation
  of a finished agent (1).
- **Hypothesis**: starting from a new context costs less than relaunching an implementer
  that carries its whole history.
- **Metric**: turns, tokens and context of the implementer that takes over.
- **Baseline**: relaunch by resuming the conversation: a22554e1, 182 turns, 46.3M (n=1,
  extreme case).
- **Measurement**: one relay (lot 5, session 4590d2e6), n=1:
  - initial implementer a0a2b89e: 18 turns, 1.77M, maximum context 128k;
  - relay implementer a895d2aa ("continuation and pull request"): 13 turns, 0.85M, maximum
    context 76k.
- **Sources**: new rules JSON (session 4590d2e6, #46), baseline JSON.
- **Limits**:
  - The rule triggers on a correction round, and there was none. It was therefore never
    exercised as written: the only data point is a relay after a blockage.
  - The relay only did the end of the work: its smaller context comes partly from that,
    not only from the new start.
  - n=1, without a control (no resumed conversation on the same task).
  - The ×2 gain over resuming a conversation is an estimate, not a measurement.
- **Level**: weak indication.

## Sheet 4: worktree initialized with its submodules

- **Rule**: create each worktree, then run `git submodule update --init` (8).
- **Hypothesis**: without this command, `.agents` is empty in a new worktree and the hooks
  do not run.
- **Metric**: content of `.agents` and execution of the hooks in a new worktree.
- **Baseline**: `.agents` observed empty in a new worktree; hooks inactive.
- **Measurement**: manual test of 2026-12-18, new worktree on master (16cd663, after #46
  was merged):
  - before init, `ls .agents` returns nothing;
  - `git submodule update --init` checks `.agents` out at 1bc094e (hooks, rules, scripts,
    skills…);
  - `git commit --allow-empty -m "test hook"` is rejected by commit-msg ("invalid header,
    expected <type>(<scope>): …"), so the hook runs.
- **Sources**: `quittance-rs` master 16cd663; submodule `.agents` 1bc094e; the commands
  above, which can be replayed.
- **Limits**:
  - A corrective rule, not a token saving; to be kept apart from the −69%.
  - The test proves that the command fixes the bug. It does not prove that agents run it:
    the prompt has to require it.
- **Level**: verified (bug and fix).

## Rules applied without a sheet

Rules 2, 5 and 6 have no isolated data; only sheet 0 covers them. Having no agent wait for
CI (rule 2) is close to the absence of polling (rule 3), without a separate measurement.
