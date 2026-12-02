# Merge-conflict observer implementation plan

Child issue: [#100](https://github.com/edithatogo/alaveteli/issues/100). Parent rollout: [repository-standards #192](https://github.com/edithatogo/repository-standards/issues/192).
Owning contract: [spec.md](./spec.md). This is a draft source candidate, not task,
phase, track, integration or deployment completion.

## Phase 1: Source candidate and validation

- [~] **Task 1.1: Prepare the immutable source observer and evidence.**
  - Pin the develop baseline `58d2f13e089145307b0d1d5ca460d08cfb84384a` and its tree `6b9206dbedf253a399dddc9e5ef76e2c4ffa2730`.
  - Check complete current PR paths; preserve all existing owners.
  - Add only the canonical P8 caller and this unique track/registry entry.
  - Run exact caller/source checks, workflow linters and additive-link/JSON checks.
  - Keep the source candidate open until the required native checks and audit are evidenced.
- [ ] **Task 1.2: Close the explicit native validation gaps.**
  - Run the current-head Ruby/RSpec matrix, `bundle exec rubocop`,
    `bundle exec brakeman` and every other required repository check.
  - Local Ruby and Bundler are unavailable; this is a blocking qualification gap,
    not an exemption, ignored finding or lower acceptance threshold.
  - Complete the workflow's PR health audit and report its actual score and basis;
    no numeric score or 995/1000 pass is assigned without measurement.
- [ ] **Task 1.3: Integrate and verify receiving execution.**
  - Link the actual PR to issue #100 and retain exact tested-head receipts.
  - Resolve actionable findings through the ordinary process, preserving checks.
  - Attach the prepared local task Git note to the published source commit.
  - Observe the receiving-develop observer run and record its source identity.
  - Record completion only when all applicable task/phase criteria pass.

## Preserved ownership and rollback

PR #87 retains Rack/assets planning. PRs #85/#86 retain the endorsed client
contracts. PRs #95/#96 retain Gemfile/lockfile changes and PR #99 owns its existing
security paths. This track does not claim, alter or close their tasks.
Rollback removes only `.github/workflows/merge-conflict-reconcile.yml`.
No production server, FOI request, runtime dependency, credential, upstream
repository or user-computer action is part of this source-maintenance candidate.
