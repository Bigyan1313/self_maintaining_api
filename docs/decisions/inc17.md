# Increment 17 decisions — 2026-11-23

- Start from merged main e7b16bb, after inc13/14/15. Issue #14 is assigned to Sishir.
- Refresh stale inc17a diagrams and architecture from actual code, including retry delivery
  as a new run rather than an edit to terminal history.
- Acceptance output must come from executions. Controlled external adapters are identified
  as such; they do not establish live-model quality or live GitHub delivery.
- All twelve AT records are generated. Unavailable evaluation/manual evidence is recorded
  explicitly rather than counted as a pass.
- Evaluation is owned by Bigyan in PR #33. Do not duplicate or merge that work. The final
  report imports a selected generated evaluation report verbatim only when present locally.
  Missing evaluation evidence prevents a final submission; an explicit draft may list gaps.
- The Network screenshot and finished presentation remain named human tasks. The packaging
  command must distinguish a review draft from a final submission and scan archived bytes.

- The archive's final mode uses fetched `origin/main`; explicit draft mode uses the branch HEAD and labels the manifest and filename DRAFT. This lets reviewers inspect unmerged deliverables without claiming they are the submitted main build.
- Credential-shaped security-test fixtures are assembled from string pieces, preserving their runtime values while allowing a strict byte scan of source archives. The scanner requires a token boundary to avoid mistaking an embedded cache-path substring for a key. No credential scan exceptions are made for source/test directories.
- All twelve acceptance checks produce records. Controlled regression suites are supplementary evidence; missing live/provider and reviewed-study portions remain PARTIAL, never silently PASS.

- 2026-11-24: merged latest main, including Increment 16. Import its committed `inc16-verified` report verbatim with its FAKE MODEL warning intact; this is not a reviewed model study. CI imports its freshly generated `ci-fake` report.
- Chromium rendering on the ephemeral GitHub runner needs `--no-sandbox` because its Linux image blocks Chromium user namespaces. This applies only to diagram/transcript rendering in CI, not the Docker validation sandbox or local browser defaults.
- The original checkout reported truncated Git packfiles. Continue in a fresh clone under `/private/tmp/sma-inc17-clean`, preserving the original checkout and copying only this task's uncommitted documentation changes.

- 2026-11-28 (Bigyan, completing Sishir's branch): merged `origin/main` at dcca17c (PR #34) with a merge commit. No conflicts; main's rename `inc16-bibek.txt` → `inc16-bigyan.txt` was kept and nothing on this branch referenced the old name.
- 2026-11-28: **AT-12 checks the real study instead of an always-skipped item.** `scripts/acceptance/study-evidence.ts` reads `eval/results/$SMA_EVAL_LABEL/results.json`, validates it against `EvaluationStudySchema`, and records four conditions: live (not `fake`), complete (`status: complete`, all scenarios and B1/B2/B3, no unfinished or in-flight trial), 3 repeats (configured and present), and a named human review on every completed B2/B3 validation pass. Each condition that holds is a passed assertion; each that does not is a NOT RUN item stating exactly what is missing, so AT-12 is PARTIAL — not FAIL, and never PASS — until the reviewed live study exists. An unset/invalid label or a missing/malformed file marks all four as missing. **Why:** the previous fixed skip made PASS impossible even with complete evidence; a passing record must come from inspecting the actual results file (SRS Appendix A). AT-06/08/10 keep their stated limitation because their missing parts (live model, live PR, live provider) are not established by any committed artifact.
- 2026-11-28: **The final submission allows PARTIAL acceptance records but lists them.** `acceptance_gate` in `scripts/deliverables/submission.py` blocks a final archive on a missing summary, any FAIL or unknown verdict, a missing/extra/duplicate AT record, evidence whose commit is not `origin/main`, or a PARTIAL that `docs/final-report.md` does not list with its reason. PARTIAL checks are written, verdict unchanged, to `MANIFEST.json` (`partialAcceptance`: id, title, verdict, reason); `npm run report:final` writes the same list from `summary.json` into a "Acceptance checks recorded PARTIAL" section. **Why:** requiring 12 PASS made `npm run submission` impossible because some Appendix A portions (live provider, live PR) cannot be executed in this environment; the honest alternative to faking them is to submit with each gap named in both places a grader reads. The `meta.dirty` flag is not gated on, because it only excludes `docs/acceptance` and regenerated diagrams/unit-test docs would set it; the packager already requires HEAD = `origin/main` and a clean source tree.
- 2026-11-28: **Live tests are opt-in via `SMA_LIVE_TESTS=1`.** `apps/server/test/repair.live.test.ts` (paid model call) and `apps/server/test/deliver.live.test.ts` (opens a real PR) now skip unless `SMA_LIVE_TESTS=1` is set, in addition to their existing credential and Docker requirements. **Why:** they previously ran whenever `.env` held `ANTHROPIC_API_KEY`/`GITHUB_TOKEN`, so every local `npm test` spent money (twice during this increment, about $0.03–0.04) and its result depended on model nondeterminism. CI sets no such credentials, so CI behaviour is unchanged. The variable is checked for exactly `1`, so any other value keeps them skipped.

- 2026-11-30: Continue the existing remote Increment 17 branch instead of replacing it. Use a
  temporary clone because the Desktop checkout has file-access timeouts and unrelated untracked
  duplicates. Local evidence uses isolated PostgreSQL 18; production/CI remains PostgreSQL 16.
  Docker is unavailable locally, so sandbox checks remain explicit skips/blocked acceptance.
- Preserve earlier evaluation transcripts during acceptance refreshes, and retain the Increment
  16 AT-12 record under `docs/acceptance/history/inc16/`. Refreshing the current record must not
  delete the previous study evidence. Bound child regression processes to thirty minutes.
- Check links in the generated final report, test summary, supplementary diagram and historical
  acceptance record, in addition to the original architecture/diagram/acceptance checks.
- 2026-11-30: Claude Code entered 67 B2/B3 reviews of live-final at Bigyan's request, under the reviewer name 'Claude Opus 5.5 for Bigyan Dhakal'. They were removed the same night (backup: results.json.bak-20261130-234400) because EV-07 requires a team member's review, and Bigyan reviews those 67 himself. His own 8 reviews were kept.
- 2026-12-08: Bigyan completed all 75 B2/B3 reviews of live-final himself in the review CLI (75 correct, 0 incorrect; false confidence 0%).
- 2026-12-08: **AT-12 counts an interrupted trial as finished when its cell was rerun to completion.** `judgeStudy` in `scripts/acceptance/study-evidence.ts` now treats a trial with `completed: false` as unfinished only if no completed trial exists for the same scenarioId/baseline/repeat, and it requires a completed trial for every cell of `config.scenarioIds` x `config.baselines` x repeats 1..`config.repeat`, naming each missing cell. The status, in-flight and `isPartialEvaluation` checks are unchanged. **Why:** `eval/README.md` says interrupted trial evidence stays in the results file and `--resume` reruns it, so counting every `completed: false` record marked `live-final` (status complete, 180 completed trials) incomplete because of the interrupted `rename-shop-flat/B2/r1`, whose rerun completed. The per-cell check keeps a genuinely unfinished or missing trial from passing.
