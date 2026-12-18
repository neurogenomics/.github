<!--
Template: private analysis compendium (downstream reanalysis of a lab's data). Replace every
<placeholder> and ALL_CAPS link target, and delete this comment.
-->

# Contributing to <repo>

<repo> is a private analysis compendium: <one line on what it analyses and from which pipeline>.
Lab operations, site configuration and external integrations belong elsewhere unless an issue
agrees otherwise. These rules apply to every contributor, human or agent. Analysis decisions and
conventions (step contract, plot rules): [<decision-log>](DECISION_LOG_PATH). Who decides now:
<handover-doc>. Procedures: [<runbook>](RUNBOOK_PATH).

## Data and results

- Raw and mirrored inputs, shared lab storage and lab systems are read-only from here; anything
  derived goes to its own folder. Deletes go through a reviewed list (bytes, path, reason) that the
  data owner approves first, and a record of what was removed is committed.
- **Facts predate analysis.** A stated design value cites material that predates the analysis,
  with a locator. Anything concluded from the data is a measurement: it sits beside the stated
  value, never overwrites it, and a disagreement is flagged. Unknown is null and an open question.
- Every result is regenerable from committed code and config plus read-only inputs (external data
  enters with its provenance), and records the commit, parameters, inputs and tool versions behind
  it. Commit before any run whose results are reviewed or cited.
- Generated files change only through their generator and are committed with it. AI-written
  reviews are labelled as such, never templated or patched by hand.

## Code

- Anything rerun is a script or step under `src/`; a notebook is for exploration and is committed
  without outputs. Parameters live in config, never in code: no hard-coded thresholds or
  sample-specific branches.
- One implementation per concept and one locked environment. No silent fallbacks: a missing input
  raises; a designed fallback warns and records its source. Ship only what the change needs: no
  code that only tests reach, no drive-by refactors.
- Changed behaviour has a test in its module's test file, and a fix's test fails without the fix.
  Tests are deterministic, never read results, use fixtures that copy real formats, and are
  reported from the locked environment.
- Comments give the reason in terms of the data or tool, with the measurement, never a review.

## Issues and pull requests

- A new default, a changed decision or a departure from <decision-log> starts as an issue, and its
  PR records the decision there. Check <decision-log> and closed issues first; reopen a settled
  decision only with new evidence. Other changes can go straight to a PR.
- A fix first shows the defect on the path production uses: a failing test, or a divergence on
  real data. Speed work starts from a measured bottleneck.
- One concept per commit and per PR; a PR that bundles unrelated changes is split before review.
  Unless you maintain the repo (<handover-doc>), changes reach `main` through a PR that says what
  changed, how it was checked and which results must be rerun, and closes its issue if it has one.
- A change that alters results, or claims a speed or accuracy gain, shows before and after on real
  data for the affected steps, against `main`. A known problem is marked fixed only after a cited
  rerun. Docs, config, records and PR descriptions describe only what exists: the
  committed code, and tool versions and outputs that have been produced.
- Humans remain responsible for submitted code: review any AI-generated code yourself and
  understand it.
- Git holds code, config, docs and small records: never data, results (committed reviews aside),
  environments, secrets or files over <size-limit>.

## Privacy and secrets

- Secrets live outside the repo and are never printed, logged, committed or pasted into a chat.
- (if applicable) Controlled-access data stays on approved storage under its data-use terms.
- <setup-doc> alone describes the machines. Nowhere else, deny-lists included: no personal paths,
  hosts, accounts, tickets or workspace IDs, and no internal planning labels.
- Sample IDs and private links are fine here and never leave: an issue or PR on a public repository
  restates the problem generically.
