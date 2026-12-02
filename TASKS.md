# Tasks

## upstream LibreChat #14152

Priority P1. Contributor work complete at `8df8e66d9c4b556a2fb8e7a72be627673d294bea`. Acceptance evidence follows.

The admin spending report handles date-only end dates and rejects invalid ranges. MongoDB checks cover tenant-specific costs and current profile visibility. All 171 focused tests, all three workspace type checks and changed-file lint passed. Both browser widths passed with a synthetic query response.

The upstream maintainers have been asked to run the official quality check and review this head. Await their decision.

On December 2, upstream moved Schedules to the Automations page, creating a merge conflict in the navigation hook. [PR #14152](https://github.com/LibreChat-AI/LibreChat/pull/14152) now contains `dev` at `5c84952f` in commit `a43cc5acf3563c64989edf5a20fae141e9e4ed40`. A regression test verifies usage visibility for admins and regular users alongside the new navigation. All 176 focused tests passed on the merged tree, including 88 MongoDB transaction tests. The shared packages built and the affected projects passed type checking with Bun 1.4.4. GitHub reports the PR can merge. Its official Quality decision is pending. Next action is to address new maintainer feedback.
