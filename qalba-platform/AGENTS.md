<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Quddam bug fixes and release stabilization

## Keep the work small

- During stabilization, fix confirmed release blockers first. Block release for data loss, privacy or access failures, incorrect charges or credits, or a broken core journey without a usable workaround. Record unrelated polish and feature ideas separately. Do not expand a fix into a redesign or another general audit.
- Before editing, record the base commit, one owner, affected files and one expected player outcome. Check local changes and pending branches. If work overlaps, agree on one writer or sequence the fixes. Preserve other work.
- Keep one root cause per change. If the same symptom returns, reopen the original case, check the missing coverage and inspect the combined changes. Avoid stacking speculative patches.

## Prove the fix

1. Reproduce on the base revision with synthetic data. Capture expected and actual behavior. Write a regression test that fails for that reason first. For a device-only failure, record exact steps, device/browser and before/after evidence, and automate the closest testable behavior. An unconfirmed symptom remains open.
2. Make the smallest correction at the cause. Repeat the failing case and a neighboring success or failure path. Keep the test. Never weaken assertions, skip a failing case or accept a passing retry alone.
3. Test the affected path on the combined candidate, including prerequisite branches. Use an isolated test environment. Never use live payments or production data.

| Change | Evidence to collect |
| --- | --- |
| Joining, buzzer, timer or scoring | TV and two phones join by QR/code. In شبكة الحروف or البرق, verify one winner for competing presses, no duplicate score after reconnect, and a clean next round. Check both games for shared logic. |
| Authentication or room access | Valid entry succeeds, invalid access is rejected and reconnect restores only the correct role. |
| Checkout, credits or refunds | Verify duplicate delivery and retry against isolated PostgreSQL. Confirm one intended balance change and preserved history. Run the relevant checkout and billing tests. |
| Questions or answers | Validate content, check the changed prompt and accepted answers, and verify the affected round. |

## Decide when to stop

- Run targeted tests during the fix. Before approving the combined release candidate, follow the README from `qalba-platform/` after setup. Run `npm run content:validate`, `npm run lint`, `npm run typecheck`, `npm test`, `npm run build` and applicable integration, browser and gameplay checks. Reuse recorded results only for the same revision and environment. Recheck after merging prerequisites or resolving conflicts.
- A new failure blocks that change. Isolate or revert only the offending change in its own branch. Record pre-existing failures separately with base evidence. Missing checks stay marked unverified. Never claim a release is ready with failed required checks or open blockers.
- Report the tested commit, cause, before/after evidence, checks run, gaps and rollback step. Once the agreed outcome and required checks pass, close the fix. Track unrelated findings separately without reopening the scope.

## Finish a stabilization batch

- Freeze a single outcome, base commit, short acceptance checklist and named blockers at the start. Group duplicates under the same root cause. Work on one cause per owner at a time.
- Keep new findings in a separate queue unless they break the agreed outcome, create a safety or data risk, or were introduced by this patch. If a patch causes a regression, isolate it or withdraw that patch before starting another. Never discard concurrent work.
- After two failed fixes for the same symptom, stop patching. Record the smallest reproduction and the missing evidence. Resume when a new test or diagnosis distinguishes the causes.
- Distinguish **open defect**, **waiting for verification**, and **verified**. Record the missing check and responsible party for pending evidence. Do not restart development just because external verification is pending. Never mark a missing or skipped test as passed.
- Close the batch when the frozen checks pass on the combined candidate and all blockers are resolved. Reopen only with evidence of a failed requirement, a new blocker or a relevant change to the tested revision. No extra general audit for closure.
- In the normal change summary, record the batch ID, candidate SHA, confirmed fixes, regressions introduced, and reopened root causes with links. Compare equal windows of ten verified fixes by counting how many return within 14 days. Count each cause only once per window, exclude duplicates, and mark immature windows pending. Do not claim improvement before two comparable windows have matured.
