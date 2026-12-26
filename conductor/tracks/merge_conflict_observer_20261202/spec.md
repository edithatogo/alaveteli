# Bounded source-only merge-conflict observation

## Problem and scope

Issue [#100](https://github.com/edithatogo/alaveteli/issues/100) adds repository-local event and periodic observation
using the existing central conflict workflow. It is a child of the current
[standards rollout](https://github.com/edithatogo/repository-standards/issues/192), with its own reversible path boundary.

The caller and `standards_revision` both select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The reusable workflow is
`.github/workflows/reusable-merge-conflict-reconcile.yml`, Git blob
`8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`, SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.

## Required behavior

1. Grant only `contents: read` and `pull-requests: read`; no inherited secrets,
   caller checkout/steps, source writer, PR mutation, merge or model execution.
2. Reuse fixed central source with credential persistence disabled. Bounded
   public Git-object acquisition and at most two isolated proposals are allowed;
   the shared job's actual timeout remains 12 minutes.
3. Observe PR events, develop pushes, eligible workflow events, daily checks and
   manual wake-ups. Preserve the three-name self-loop guard and serial execution.
   GitHub can coalesce pending events; do not promise one run per event.
4. Preserve all existing workflows, runtime, request-handling, privacy, security,
   credentials and publication gates. No application source executes here.
5. Report source qualification separately from native repository qualification
   and actual receiving-develop operation. No full-task or health-audit pass is
   inferred from a valid YAML caller.

## Harness and acceptance

This spec and its linked plan provide the feedforward guide. Exact immutable
source/caller verification, actionlint 1.7.12, Zizmor 1.31.1 and the common 16
negative controls provide the source feedback. The negative cases reject altered
refs/inputs, write permissions, inherited secrets, local caller execution,
weakened event/concurrency/timeout bounds and unsafe central checkout settings.
Existing Ruby/RSpec, RuboCop, Brakeman and all final-head native checks remain
required. No `skip rspec` marker, scanner suppression or risk waiver is used.

## Current evidence and limitations

The baseline is `58d2f13e089145307b0d1d5ca460d08cfb84384a`, tree `6b9206dbedf253a399dddc9e5ef76e2c4ffa2730`.
Complete current file lists for PRs #85, #86, #87, #95, #96 and #99 claim none of
this candidate's paths. The registry amendment is additive, preserving all
existing track entries byte-for-byte. Local workflow and track-shape results are
retained with the prepared tree; hosted checks must identify the actual PR head.

Ruby/Bundler are absent from this preparation host, so the full native validation
and required PR health audit are not executed. Audit score: **not assessed**.
The track remains new and the task in progress. These are explicit acceptance
gaps, not accepted known risk. Live FOI delivery, server/load execution, external
provider activation, upstream work and user-computer installation are outside scope.
