# Tasks

## upstream LibreChat #14152

**December 13, P1.** GitHub reports [PR #14152](https://github.com/LibreChat-AI/LibreChat/pull/14152) mergeable at `b654c35c9d6a5858b4359fcd8a7110e903e355cf`, which includes `dev` at `b70ee6ef`. The navigation keeps the upstream removal of the assistant builder and the admin-only usage entry. Using the registered user model in the transaction suite fixed six TypeScript errors. All 215 focused tests passed on Node 24.24.0, along with the client type check and the pagination and SharePoint URL assertions. The shared packages built and all affected static checks passed. GitHub stopped the [official Quality Decision](https://github.com/LibreChat-AI/LibreChat/actions/runs/49063759971) before the first job under its `pull_request_target` policy. Fifteen other workflows require approval. The PR description records the evidence. Await upstream review and address new feedback.

**December 7, upstream blocker.** GitHub's [run annotation](https://github.com/LibreChat-AI/LibreChat/actions/runs/47713382446) identifies the policy for `pull_request_target` as the reason Quality Decision stopped before starting any jobs at `75a51bd3`. Fourteen other runs require maintainer approval. The PR description links the affected runs.

**December 6, P1.** GitHub reports [PR #14152](https://github.com/LibreChat-AI/LibreChat/pull/14152) mergeable at `75a51bd3c8d4329da35b12b1942508500c4572d2` after merging `dev` at `d0536295`. Resolved conflicts in the navigation test and API endpoint definitions. All 214 focused tests passed, including the navigation and endpoint suites. Direct assertions verified usage pagination and SharePoint parameter encoding. The packages built and the affected static checks passed. The configuration migration suite timed out during MongoDB setup on the first attempt and passed with the original timeout on retry. Await the upstream quality decision and review.

Priority P1. Contributor work complete at `8df8e66d9c4b556a2fb8e7a72be627673d294bea`. Acceptance evidence follows.

The admin spending report handles date-only end dates and rejects invalid ranges. MongoDB checks cover tenant-specific costs and current profile visibility. All 171 focused tests, all three workspace type checks and changed-file lint passed. Both browser widths passed with a synthetic query response.

The upstream maintainers have been asked to run the official quality check and review this head. Await their decision.

On December 2, upstream moved Schedules to the Automations page, creating a merge conflict in the navigation hook. [PR #14152](https://github.com/LibreChat-AI/LibreChat/pull/14152) now contains `dev` at `5c84952f` in commit `a43cc5acf3563c64989edf5a20fae141e9e4ed40`. A regression test verifies usage visibility for admins and regular users alongside the new navigation. All 176 focused tests passed on the merged tree, including 88 MongoDB transaction tests. The shared packages built and the affected projects passed type checking with Bun 1.4.4. GitHub reports the PR can merge. Its official Quality decision is pending. Next action is to address new maintainer feedback.
