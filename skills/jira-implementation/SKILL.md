---
name: jira-implementation
description: Implement a Jira issue end-to-end from requirements and code investigation through targeted verification, independent review, and repository-ready delivery.
whenToUse: When the user asks to implement or fix a Jira issue, supplies a Jira key for code changes, or asks to continue an interrupted issue implementation.
---

# Jira Implementation

Follow repository instructions and the user's authorization boundaries throughout this workflow.

## 1. Establish the requirements

1. Read the Jira issue, its comments, and relevant linked requirements with the available Jira
   integration.
2. Identify the expected behavior, acceptance criteria, target branch, and explicit exclusions.
3. Inspect the affected code and existing tests before deciding on an implementation.
4. Use project documentation and domain-specific tools when they can resolve ambiguity.
5. If Jira, documentation, and observed code behavior conflict, stop and present the evidence.
   Do not choose a contract silently.

## 2. Plan according to size

- For a small, well-scoped change, state the approach briefly and proceed.
- For a large, architectural, or risky change, present a short plan covering the affected
  modules, implementation approach, compatibility risks, and verification. Wait for approval.
- Keep the plan at the level of decisions the user can review, not a list of mechanical edits.

## 3. Implement a scoped change

- Match existing project conventions and use applicable language-standard skills.
- Keep the diff focused on the requested outcome.
- Trivial adjacent fixes are allowed, but track them separately for the final report.
- Do not broaden the task into an unrelated refactor.
- Follow the repository's branch, commit, and pull-request conventions. Commit, push, or create
  a pull request only as part of the user's requested workflow or an authorized automation.

## 4. Verify the actual change

1. Run the narrowest tests and checks that cover the changed behavior.
2. Exercise the original user scenario end-to-end when feasible.
3. Run additional project-specific checks triggered by the changed files.
4. Use broader builds or suites for shared, architectural, or build-system changes, or when
   narrow checks are inconclusive.
5. Do not claim success from imports or compilation alone when a behavioral scenario can be run.

## 5. Obtain independent review

When a read-only reviewer is available, delegate the final diff to it. Provide:

- the Jira key and acceptance criteria;
- the base branch or comparison revision;
- the complete final diff and relevant file paths;
- the checks already run and their results;
- known compatibility concerns and intentional trade-offs.

The reviewer does not need to repeat the implementation or full test suite. Resolve every blocking
finding, rerun the affected checks, and have the reviewer inspect the resulting diff again. Record
non-blocking findings separately instead of silently expanding the implementation.

## 6. Deliver a verifiable result

Report:

- the implemented behavior and important design decisions;
- verification performed, including exact failures or unavailable checks;
- the independent review verdict and any remaining findings;
- trivial adjacent fixes separately from the main change;
- remaining risks, unrelated issues, and follow-up work without hiding them in the diff.

Continue through pull-request review, CI, and merge only within the user's requested workflow. Do
not treat a successful local change as permission to push, merge, or modify Jira state.
