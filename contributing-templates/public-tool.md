<!--
Template: public tool or pipeline, bound for publication (and, for a pipeline, nf-core). Replace
every <placeholder> and ALL_CAPS link target, delete the text marked (pipeline only) in a
non-pipeline repo, and delete this comment. An nf-core pipeline keeps docs/CONTRIBUTING.md and its
nf-core general part, and puts sections 1-5 under "Pipeline specific contribution guidelines".
-->

# Contributing to <org>/<repo>

<repo> is public and is being built for publication<, and for inclusion in nf-core>, so these
rules apply to every contributor, human or agent. Setup, commands and tests:
[<dev-guide>](DEV_GUIDE_PATH).

A **blocker** stops a merge; a **release blocker** stops a release.

## 1. Issues and pull requests

- Work that changes behaviour starts from an issue, opened with the issue forms, so the design is
  agreed before code is written. Check open and closed issues and PRs first: link work already in
  flight, and reopen a settled decision only with new evidence.
- Branch from `<base-branch>` as `<branch-pattern>` and open the PR against `<base-branch>`.
- (pipeline only) `main` holds releases; only `dev`, `patch` and the <release-mechanism> release PR
  may target it.
- One concept per PR, linking its issue with `Closes #N`; no drive-by refactors. The description
  says what changed, why, and how it was tested.
- Merge with a merge commit, never squash or rebase, so atomic commits survive.

## 2. Commits and versions

- Subjects follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). One
  concept per commit, even within one PR.
- <release-mechanism> sets the version. Never edit version numbers or `CHANGELOG.md` by hand.
- **Release blockers:** no `CITATION.cff` with current authors and version, (pipeline only) no
  Zenodo DOI, or an output change released under an existing version.

## 3. Code, tests and docs

- Pin every dependency: declare it in <manifest>, let the tool regenerate the lock file, and pin
  containers by version or `sha-<7>`, never `latest`.
- No monolithic multi-purpose scripts, and write only the code the change needs. Don't copy data or
  logic from <upstream-project>, which owns it.
- No silent fallbacks: a missing required input stops the run with a clear error.
- Every behaviour change adds or updates a test, and every snapshot or baseline change is explained
  in the PR. Tests are behavioural and deterministic.
- Docs, help text and citations change in the same PR as the behaviour.
- **Blockers:** an unpinned dependency or container, (pipeline only) a new tool missing from
  `CITATIONS.md`, an undocumented output, or non-public test data.

## 4. Comments

A comment stands on its own: give the reason in terms of the data, the chemistry or the tool's
behaviour, and quote the measurement that settled it. Never refer to context the reader cannot
see: a PR, issue, review, earlier script or conversation.

## 5. Claims and public-repository hygiene

- Check a claim before stating or repeating it. Measure speed and accuracy end to end on real data
  against `<base-branch>`, state the data and hardware, and mark a number nobody reproduced as
  unverified. Docs, PR descriptions and comments match the committed code.
- Nothing private or site-specific anywhere, fixtures, deny-lists, issues and pasted logs included:
  no sample or delivery IDs, personal paths or usernames, HPC site or host names, private
  repository links, internal tracking labels or agent names. Name data by public accession or a
  generic description, never by an internal ID, and people only to credit authorship.
- Humans remain responsible for submitted code: review any AI-generated code yourself and
  understand it.

Contributions are made under the repository's <licence> licence.
