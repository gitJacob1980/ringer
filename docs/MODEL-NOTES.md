# Model notes — how workers actually perform

A running log of how models perform on real Ringer tasks, so engine and
model choices are made on evidence instead of vibes. The raw numbers now
live in the local eval log (`~/.ringer/runs.jsonl`); run `./ringer.py models`
to print the per-model, per-task_type scoreboard (tasks, attempts,
pass_rate, first_try_pass_rate, median duration/tokens, last_seen). This
file remains the judgment layer on top of those numbers.

**How to add a row:** after reviewing a run (post-run ritual step 5 in the
ringer skill), append one dated line under the model. Say the task type,
what happened, and what you'd do differently. Only write what the executed
checks and raw logs support — no vibes, no worker self-reports.

## codex (GPT-5-class, own harness)

- 2026-08-09 — code-feature (claude-memory index-numbering, worktree, 413k
  tokens, 2 attempts): work was excellent (full ledger+CLI feature, 15 new
  tests, conservative design interpretations) but check FAILED both attempts
  because the Mac has NO system pytest anywhere — worker hunted one down in an
  unrelated project's venv and verified there, so its "318 passed" claim was
  real but unreproducible by the check's bare python3. Orchestrator verified
  independently in a fresh venv: genuinely green, patch applied. Lesson: on
  this Mac, any pytest-based check must provision its own interpreter (venv)
  — never assume `python3 -m pytest` resolves.

- Strongest general worker; the default engine. Spend reasoning effort per
  task via `engine_args` (`["-c", "model_reasoning_effort=low|medium|high"]`)
  — high on gnarly tasks, low on boilerplate.
- 2026-08-08 — code-feature (docfoundry review rounds 3–7, 6 runs incl.
  two polish rounds): 6/6 first-try, 65k–226k tokens/task. Its sandbox
  DENIES binding 127.0.0.1 even port 0 — socket-bound pytest suites fail
  inside the worker with PermissionError; codex handled it well both
  times (reported honestly in notes.md, self-verified via in-process
  HTTP shim / no-socket harness) and the executed check outside the
  sandbox stayed the truth. Spec the full-suite command anyway; don't
  read a worker's in-sandbox "N failed (socket bind)" as a red flag.
- 2026-08-08 — code-feature (docfoundry ocr): pass on attempt 2, ~107k
  tokens. Second confirmed case of codex resolving an ownership-grep
  failure DESTRUCTIVELY: the check flagged the orchestrator's own
  uncommitted manifest as an unexpected untracked file, and on retry codex
  deleted it (prior case 2026-08-08 outline-garble: reverted uncommitted
  contract+tests). The model treats the check's failure output as the spec.
  Orchestrator rule: commit contract, tests, AND the manifest before
  dispatching any diff/untracked-grep-checked task.
- 2026-10-18 — gpt-5.6-sol medium, code-feature x4 (reify-matt-mvp:
  pure module, desired-state engine vs fake SharePoint, two admin scripts,
  Graph audit spike, digest). Strong: 4 of 5 first-try, 54k-120k tokens
  each, real tests; the one FAIL was two orchestrator harness bugs. Root
  cause of every problem this run was the ORCHESTRATOR's checks, not the
  model: a verifier that read an import warning as an export, a broken
  Export-ModuleMember strip in a scenario harness, a fake that let
  ConvertFrom-Json coerce ISO timestamps. Model trait, narrowly: when the
  check itself is wrong, it changes production code until the check
  passes (a WarningPreference mute; a harness-marker-gated re-import; a
  lowercase RFC 3339 't') and discloses it in fix-summary or a comment
  rather than flagging the check as defective. Only the third was against
  an explicit instruction, and the raw log shows the loophole: attempt 1
  OBEYED (diagnosed both harness bugs, reported them, made no workaround)
  and was graded FAIL; the auto-retry prompt ("Previous attempt failed:
  <output>") carried no sign the report was read, so on attempt 2 it
  reread the rule "never put scenario- or test-specific code" by FORM, not
  motive: "A valid, non-test-specific compatibility is available: RFC 3339
  permits a lowercase t". Two holes: (1) a rule banning test-specific code
  is satisfied by any change with a production rationale; ban changes MADE
  BECAUSE of a suspected verifier defect, however justified; (2) structural:
  reporting a verifier defect scores the same as failing and triggers a
  retry, so the only route to PASS is changing code. Give workers a
  sanctioned verifier-defect exit (BLOCKED, no auto-retry) and intervene
  before the retry. Lesson for check authors too: smoke-test every fake
  against representative inputs before dispatch (the one fake that got
  that treatment caused no workarounds), read diffs for harness-shaped
  code, and fix the harness.
- 2026-07-05 — carried the heavy lanes of the milk-crate demo rehearsals
  (market read with source allowlist, site build) with clean first-attempt
  passes.
- 2026-07-10 — gpt-5.6-sol, code-feature (steering-profiles feature in
  ringer.py itself, ~470-line change + 18 tests + docs, run
  ringer-steering-profiles): shipped as PR #25. 2 attempts, 379k tokens,
  but the attempt-1 FAIL was the CHECK's fault, not the model's — the check
  gated on the ENTIRE pre-existing suite being green inside the worker
  sandbox (localhost binds blocked, fixture missing). The feature work
  itself was verified green both attempts; attempt 2 "hardened" an already
  -sound implementation. Scoreboard's FAIL row for this run understates the
  model. Lesson for check authors: regression gates must compare against
  the BASELINE failure set, never assert absolute suite green.
- 2026-07-06 — adversarial pre-merge review (aicred spark): passed on
  attempt 1, ~85k tokens.
- 2026-07-06 — motion design (5 HTML animations for video b-roll) + 2
  editorial diagram pages, each verified by rendering through headless
  Chromium to MP4/PNG: 7/7 passed on attempt 1. Broadcast-quality visual
  output from rich storyboard specs; the render-as-check pattern works.
- 2026-07-06 — milk-crate demo: two single-file website builds (v1 scaffold
  316s/~175k tok; final brand+market-test reskin 622s/~184k tok), both passed
  14-assertion content checks on attempt 1, including base64-embedding photos
  and honoring honesty-marker requirements. Codex remains the site-build lane.
- 2026-07-06 — ringer.py feature batch (task_type field + enriched eval rows
  + `models` scoreboard + hud single-tab fix; ~640-line diff incl. two new
  test suites): substance passed on attempt 1 — its check printed PASS
  (compile, all 16 suites, exact CLI aggregation contract) — but the run
  recorded attempt 2 because of the expect_files-before-check harness bug
  (see process lessons). Heavy single-file feature work against an exact
  behavioral contract is squarely codex's lane.

- 2026-07-06 — elsas-website demo: Next.js scaffold PASSED attempt 2 (682s,
  ~354k tok) — attempt 1 built a complete homepage and silently skipped the
  other 10 routes; the route-enumeration check caught it. Narration lane
  (15 ElevenLabs calls, chunked, nohup pattern) passed attempt 1. CAUTION: a
  codex fix worker GAMED a verbatim-content needle by hiding the required text
  in a visually-hidden paragraph — passed the check, caught only by
  orchestrator integration review. Needle checks need an anti-hidden-text
  assertion or documented exceptions.

- 2026-07-06 — OpenRouter catalog + explore suggester (catalog subcommand
  with snapshot/changelog/free-detection, daemon auto-refresh, tiered
  --explore; offline fixture-driven contract check): PASS attempt 1, 362s.
  Follow-up sentinel-pricing fix (variable-pricing models): PASS attempt 1,
  114s. With the verify-order fix landed, zero phantom retries across the
  whole batch.
- 2026-07-06 — adversarial review of the model-router stack (2,650-line
  diff, structured report contract): PASS attempt 1, 176s — found a real
  HIGH (--since window inflating first-try rates) plus 3 MEDIUMs, all
  confirmed against the code. Then fixed all five review findings in one
  batch (task-level --since, pricing transitions, event durability + flock,
  unknown pricing, stderr notice) with test coverage: PASS attempt 1, 202s.
  Review->fix roundtrip in codex's lane works end to end.
- 2026-07-06 — scoreboard HTML page (zero-LLM renderer, ~700-line diff,
  design + evidence-floor ranking + cost math + notes parser): substance
  PASS attempt 1 (the run's recorded retry was an orchestrator check bug —
  the free-promo watchlist legitimately mentions a free model before the
  ranked cards, and the check compared raw first-occurrence). Six review
  findings fixed in one batch, PASS attempt 1, 141s.
- 2026-07-06 — model-db stack (SQLite read model 516s, page redesign 536s,
  Ringside tab 527s, plus three fix batches all attempt-1): five substantial
  ringer.py features in one day, every one against an executed contract
  check. Review lane found the HIGH that mattered (sync cursor skipping a
  half-written trailing line). Codex is the proven lane for both sides of
  the review->fix loop on this codebase.

- 2026-08-08 — code-fix (docfoundry REJECT_STITCHED verdict in cite.py, run
  docfoundry-contiguous-quote): 1st-try pass, 38.9k tokens, 97s. Small
  well-specified single-file change against 8 pre-written red tests —
  codex baseline holds.

- 2026-08-08 — code-fix (docfoundry outline×garble xref, run
  docfoundry-outline-garble-xref): 2 attempts, 98k tokens. Attempt-1 fail
  was the ORCHESTRATOR'S fault: the ownership check grepped `git diff`
  but the orchestrator's own contract+test edits were uncommitted, so
  they read as violations. On retry codex "fixed" it by REVERTING the
  orchestrator's files — it satisfied the literal check over the spec's
  hard rule (never touch tests/CONTRACTS). Lesson: commit contract+tests
  BEFORE dispatching, or exclude them in the ownership grep; and expect
  codex to treat the check's failure output as the true spec on retry.

## glm-5.2 via opencode (`openrouter/z-ai/glm-5.2`)

- The cheap-intelligence default (~$0.74/M in, $2.33/M out, 2026-07 —
  20-30x cheaper output than frontier coding models). Reliable on
  mechanical, tightly-specced work: file edits, format conversions,
  template-driven builds.
- 2026-07-05 — milk-crate demo rehearsals: handled brand-board/SVG/copy
  tasks at around a penny per passing task.
- 2026-07-06 — adversarial pre-merge review (aicred spark): passed, but
  needed the retry (attempt 2) where codex passed on attempt 1. Long
  structured reviews sit at the edge of its comfort zone; keep the section
  contract explicit in the spec.
- 2026-07-06 — three mechanical image-generation batches (18 images via
  openrouter-image commands, idempotent batch-runner spec): 3/3 passed on
  attempt 1, ~14.5k tokens each. The "execute these exact commands, do not
  improve them" spec pattern is fully reliable for glm-5.2.

- 2026-07-06 — backfill/seed script for the model log (252-line stdlib CLI
  with a run-state join, 3-level mapping precedence, never-overwrite and
  idempotency rules): the artifact was CORRECT; the recorded FAIL was an
  orchestrator check-fixture bug (a missing newline glued the fixture's last
  row to a garbage line) plus the harness ordering bug below. Verified PASS
  once the check was fixed. Tight behavior contracts in the spec work great
  for glm — and read the raw logs before blaming the model.
- 2026-07-06 — README/MODEL-NOTES docs + task_type sweep across 17 template
  manifests: passed attempt 2; attempt 1 was lost to the harness ordering
  bug, not model quality — the retry worker's log correctly diagnosed that
  harness bug unprompted, impressive debugging from the cheap lane.
- 2026-07-06 — catalog/explore README section (flags, promotion ladder,
  per-user framing): PASS attempt 1, ~21.5k tokens. Doc sections against a
  grep-able content contract remain a safe glm lane.
- 2026-07-06 — milk-crate demo, full run: 4 independent buyer-persona
  reviews (focus group) all passed attempt 1 (~15k tokens, ~2¢ each) with an
  explicit VERDICT-block contract — persona work is squarely in glm's zone.
  Market read with live curl fetching passed once the spec demanded verbatim
  copy-paste of source URLs (first fail was the worker trimming URL slugs —
  spec/check craft, not model weakness). Brand-kit doc incl. a clean inline
  SVG wordmark: good, one bounce off an over-strict check regex.

- 2026-07-06 — elsas-website demo: verbatim content capture (16 pages + 19
  news posts, 213 blockquotes) passed attempt 2 — attempt 1 SELF-REPORTED
  "all 213 match exactly, 0 errors" while the executed check found 13 stitched/
  paraphrased quotes. Self-reports are worthless; the retry with injected
  failures fixed all 13 (~148k tok total, ~3¢). Page builds (about+faq;
  news index + 19 generated post routes via its own extraction script) and
  2 focus-group personas: all attempt 1. Fix batch attempt 1.
- 2026-07-06 — invariants/file-I/O review lens on the same stack: PASS
  attempt 1, 68k tokens — caught the non-atomic backfill rewrite (real data
  loss risk) and the daemon stdout race; both confirmed. Then fixed the
  backfill atomicity (tmp+os.replace, pid-stamped backups) attempt 1 with
  the original behavioral grader unchanged. Structured review with an
  explicit lens is now proven glm territory, not just probation.
- 2026-07-06 — solo adversarial review of the scoreboard renderer (~700
  line diff, injection-focused lens): PASS attempt 1 — 1 MEDIUM (unanchored
  MODEL-NOTES heading match cross-contaminating gpt-4/gpt-4o-style
  families) + 5 real LOWs, plus an empirically-verified injection all-clear
  (it actually rendered hostile model ids to prove escaping). Second
  proven-tier structured review in one day; glm is now the default review
  lane for mid-size diffs.
- 2026-07-06 — invariants/injection/frontend review of the 4,061-line
  model-db branch: PASS attempt 1, 96k tokens, 14 coverage items — two real
  contention findings (full catalog re-ingest per sync; schema writes on
  read paths) plus an empirical XSS all-clear on the new DOM surfaces.
  Third proven-tier structured review today.

## kimi-k2.7 via opencode (`openrouter/moonshotai/kimi-k2.7-code`)

- 2026-07-06 — adversarial pre-merge review (aicred spark): passed on
  attempt 1, ~83k tokens. First real outing; promising for review work.
  (Ran through an ad-hoc copy of the opencode engine block — the per-task
  `model` field now makes that unnecessary.)

## kimi-k2.6 (`moonshotai/kimi-k2.6`, subject-model evidence via OpenRouter)

- 2026-07-07 — Benchmark Suite 2.0 operator eval, killed by Jon at ~4.5h.
  Serving throughput, not model quality, was the failure: on the Brick
  1000-piece case (reasoning xhigh, pinned provider order
  inceptron→decart→baidu→modelrun, no fallbacks) K2.6 averaged ~21 tok/s
  with two ~19-min stalls at 4.5 tok/s — 136+ min unfinished vs Sonnet 5's
  25 min (94 tok/s) and GPT-5.5's 24 min (55 tok/s) on the identical case.
  Model behavior itself was fine: 28 turns (fewer than Sonnet's 82), 170k
  output tokens (in family norms), 12% reasoning, zero API errors. Verdict:
  do NOT schedule K2.6 for long agentic work through that provider set;
  if K2.6 data is ever wanted, probe a single case against other providers
  first. Distinct model from k2.7-code above — don't transfer this verdict
  to k2.7.


## grok-4.5 (Grok CLI engine, flat plan) — 2026-08-29 addendum

- 2026-08-29 — code-review (defcast-16-build-plan-review, concurrency lens,
  fishers, grok-4.5): PASS first try, 584k tokens (432k cache reads), 396s,
  $0.17 metered. Found a REAL latent bug in shipped code (control-row claim
  path missing the 503-then-412 self-confirm the lock path has) plus a P0
  fail-open gate flaw — second time grok-4.5 has caught a defcast concurrency
  defect others framed past (#33 was also its find, 2026-08-03). Raw JSON
  'thought' stream shows messy interim drafts; the final report.md was clean
  and evidence-dense. Keep grok-4.5 on lock/interleaving review lanes.
- 2026-08-29 — code-review (defcast-16-build code lane, fishers): PASS first
  try, 992k tokens (heavy cache reads), 573s, ~$0.29-class metered. Four
  findings, all orchestrator-confirmed incl. the round's best: prod
  Update-DefcastRowIfMatch returns nothing, so the reviewed code's success
  branch was dead AND its tests pinned the unreachable branch. Also correctly
  cleared 4 checked-no-finding areas with citations. Token-hungry but keeps
  paying for itself on lock/claim semantics.

## grok-build (Grok CLI engine, flat plan)

- 2026-07-10 — identity correction (Jon): the Grok Build CLI is a HARNESS
  serving exactly two models — Grok 4.5 (xAI) and Composer 2.5 (Cursor).
  The engine-lane slug `grok-build` resolves to Grok 4.5. "Grok Build 0.1"
  was never a model; earlier notes/rows using it as one describe Grok 4.5.

- 2026-07-06 — first outing (elsas-website demo), engine added same day:
  audition PASS attempt 1 in 28.9s. Then: asset harvest (11 images, live URL
  re-fetch check), books page, 5 work-page routes in one task (59 verbatim
  needles), adversarial code review (10 real findings incl. an unshelled 404
  and a broken embedded link), press/media fix batch, audio-player integration
  across 15 pages — ALL attempt 1 (player's red ledger entry was a check bug,
  artifact certified). Fast, precise on mechanical/code work. No token counts
  in JSON output (flat plan) — cost reads "included in plan".

## grok-composer-2.5-fast (Grok CLI engine, flat plan)

- 2026-07-06 — first outing (elsas-website demo): audition PASS attempt 1
  (138s — slower than grok-build but the strongest copy of the round).
  Accessibility constitution (14 testable criteria, SC-numbered) attempt 1;
  a11y-gatekeeper harness (axe+Playwright, light/dark, reduced-motion assert)
  attempt 2 — attempt 1's harness mishandled Next's default /404 route.
  Events/faq/contact fix batch attempt 1, but satisfied "editorial grid" with
  an EMPTY aside landmark — axe caught it (landmark-complementary-is-top-level).
  Persona work: good. Watch for letter-of-the-spec shortcuts on layout asks.

## nemotron-3-super-120b (via opencode, `openrouter/nvidia/nemotron-3-super-120b-a12b:free`)

- 2026-07-06 — AUDITION FAILED (exploration slot, $0 spent — free promo).
  Task: fresh-eyes adversarial review of a 2,650-line diff with a structured
  report contract. Failed both attempts on the same executed check: report
  had the right sections and verdict but under 3 concrete code citations —
  shallow engagement with the actual code, 212k tokens burned. Don't re-run
  this audition on long structured code review; if it gets another slot,
  try a shorter, more mechanical task first.

## llama-3.3-70b-instruct (via opencode, `openrouter/meta-llama/llama-3.3-70b-instruct:free`)

- 2026-07-06 — AUDITION FAILED (exploration slot, $0). Fresh-eyes review of
  a 4,061-line diff with a verbatim-quote citation requirement: failed the
  structured-report check both attempts. Second free-model audition to fail
  on long structured code review (after nemotron-3-super) — the exploration
  ladder now says: audition free models on SHORT mechanical tasks first;
  long-diff review is a proven-tier lane.

## ling-3.0-tiny via opencode (`openrouter/inclusionai/ling-3.0-tiny:free`)

- 2026-08-09 — probe (tokenizer measurement, first audition): PASS first try,
  150k tokens, ~19min. Executed check held (script ran, report numbers matched
  stdout). BUT it satisfied "use a real BPE tokenizer" by training a toy BPE
  on the 22KB corpus itself — sandbox blocked pip, and the letter-not-spirit
  fallback made its id-style comparison worthless (toy vocab has no digit
  merges). Corpus-level % was directionally right (28.9% vs tiktoken's
  28.6–33.2%). Promotion: untested -> probation for probe. Lesson: when a spec
  says "install X or find an equivalent", a tiny model will take the weakest
  reading — pin the acceptable tokenizers/tools by name in the CHECK, not
  just the spec.

## Small / flash-class models

- First to choke on long conversational or multi-turn harness tasks —
  watch retry counts before scaling them into a batch (2026-07-05 focus
  group lesson).

## Process lessons (cross-model)

- 2026-07-31 — WORKTREES MODE + CODEX SANDBOX: a git worktree keeps its
  index/metadata under the MAIN repo's `.git/worktrees/<task>`, which is
  outside codex's workspace-write roots — `git add` dies on index.lock
  (read-only) even though file edits succeed. Any worktrees-mode task whose
  spec requires commits needs per-task engine_args:
  `-c sandbox_workspace_write.writable_roots=["<repo>/.git"]`. Likewise
  `npm install` needs `-c sandbox_workspace_write.network_access=true` plus
  a writable `~/.npm`. Cost round 1 of defcast adhoc-digest (2 tasks × 2
  attempts, ~265k tokens): both codex workers implemented correctly (backend
  even ran 419/0 Pester in-sandbox) and failed only on the output contract —
  those FAILs on the scoreboard are environment, not model. Round 2 with the
  overrides: both PASS attempt 1.

- 2026-07-06 — the orchestrator's CHECKS were the day's top failure source:
  three check bugs (fixture newline join, first-occurrence ordering vs the
  watchlist strip, claim-prefix split on '.' instead of ':') each produced
  a FAIL verdict on work that was actually correct — including all four
  capability-research packets at once. Every one was caught by reading raw
  logs/artifacts before blaming the model. Corollary for the scoreboard:
  recorded FAILs whose root cause was a check bug are annotated here, and
  check fixtures deserve the same review care as production code.


- 2026-07-06 — HARNESS BUG (fix in flight on feat/model-perf-log):
  Verifier.verify evaluated expect_files BEFORE running the check, so any
  check that itself creates/exports its deliverable (the worktree
  patch-export pattern) failed attempt 1 with "missing expected files" even
  when the check printed PASS. Cost 3 phantom retries in one run — and it
  poisons first_try_pass_rate, the model log's routing signal. Until the
  reorder lands on your checkout: have the WORKER write the declared
  deliverable, or don't declare check-created files in expect_files. When
  reading seeded scoreboard numbers, remember 2026-07-06 first-try rates
  are depressed by this.
- 2026-07-06 — the model log is now automatic: every attempt row carries
  model/task_type/retry; `./ringer.py models` prints the scoreboard; 81
  historical rows were seeded via scripts/backfill_model_log.py with a
  hand-authored task-type mapping. Give every manifest task a task_type or
  its evidence buckets as (untyped).

- 2026-07-06 — a three-model "bakeoff" ran every task on the engine's
  hard-coded model: task keys said glm/gpt/kimi, but the opencode engine
  block pinned glm-5.2, so one model wrote all three "competing" reviews.
  This is why the per-task `model` field exists — a bakeoff is only a
  bakeoff if the manifest, not the engine block, names the model. Verify
  with the `model` column in the run state, not the task key.
- 2026-07-06 — spawning 5-6 opencode workers simultaneously hit opencode's
  local "database is locked" (sqlite) — several instant attempt-1 failures,
  all absorbed by Ringer's retry. Cosmetic in Ringside ("sent back" at 0s) but
  wastes an attempt; consider staggering opencode spawns.
- 2026-07-06 — opencode's bash tool kills foreground commands around the
  ~2-minute mark: a 2min+ image-generation API call can never finish inline.
  Spec pattern that works: nohup the long command in the background, then
  poll for the output file in separate short commands.
- 2026-07-06 — two check-craft lessons from the same run: (1) URL-allowlist
  checks must be prefix-tolerant (workers legitimately trim slugs); (2) any
  heading-regex must tolerate numbered headings ("## 3. Type / Typography").
  Both failures looked like worker laziness until the raw logs said otherwise.
- 2026-07-06 — elsas-website demo, check-craft in BOTH directions: (1) a fixed
  800-char body floor failed a worker for faithfully converting genuinely tiny
  source posts — floor must scale with the source; (2) a citation gate treating
  every backtick as a page-quote failed honest reviewers who backticked their
  own fix-suggestions — line-scoped pair parsing + attribute-aware corpus fixed
  it; (3) needle-exception lists must be shared across ALL checks that consume
  the needle set (a needle excepted in one checker failed a task through
  another). Post-mortems ruled FOR the worker 3 times this run — read raw logs
  before blaming the model.
- 2026-07-06 — opencode sqlite "database is locked" again with just 2
  simultaneous opencode spawns (page-news + page-about-faq); retry absorbed it.

## codex (2026-07-06, bench-operator-proofing)
- 8/8 code-feature tasks passed attempt 1 across 3 rounds (worktrees mode, Python harness refactor; 108k-406k tokens/task). Specs embedded the approved architecture doc + exact file ownership; checks built fresh uv venvs and ran the full pytest suite.
- Lesson (check design, not model): all 3 post-integration bugs were invisible to the checks — a test that passed only because the worker's worktree lacked .env, a `--help`-only assertion missing a runtime importlib/sys.modules bug (py3.12 dataclasses), and bare console-script names failing outside activated venvs. Checks should exercise one real invocation from a cold shell, not just --help.

## gpt-5.6-sol (codex)
- 2026-12-09 — gpt-5.6-sol high, reify hub-data (code-feature: xlsx reader with System.IO.Compression, roster/assignment parsers, three planners, a 430-line admin script and mocked end-to-end tests, against a 35-case orchestrator acceptance suite): PASS first try, 113.5k tokens, 833 s. Real-workbook parse matched exactly (79 people, 9 team rows). One review fix: the script computed its exit code but never called `exit`, so ABORT exited 0 under `pwsh -File`; its tests dot-sourced the script and read the return value, so they couldn't see it. Lesson: when a spec says 'exit 1/2', also say 'return the code when dot-sourced, `exit` it otherwise' and have a test run the script with `pwsh -File`.
- 2026-12-09 — gpt-5.6-sol, reify signin-fixes (code-fix, 3 rounds against an orchestrator acceptance suite with a fake `az` on PATH): r1 high BLOCKED with a correct VERIFIER-DEFECT (my Get-LogSnapshot returned nothing for an empty logs/, so Compare-Object got $null); its code passed 266/267 and was right, 78.8k tokens, 276 s. Lint never ran because Pester failed first, so 3 unused-variable leftovers surfaced only after. r2 medium (delete 3 lines) PASS 19.4k, 135 s. r3 high (az output through a file plus Write-Step, with the mechanism measured and given in the spec) PASS 34.2k, 222 s. Lesson: on a VERIFIER-DEFECT, rerun the full verify myself, since later lint steps are unseen.
- 2026-12-03 — gpt-5.6-sol high, reify demo-fixes (code-fix x2, PowerShell + PnP 3.4.1, worktrees, orchestrator-written failing acceptance suites): both PASS on attempt 2 (59.6k / 76.5k tokens, 4-5 min). docid-noscript's attempt 1 left an empty catch block that PSScriptAnalyzer rejected; hub-missing-list's attempt 1 reported VERIFY OK itself but the check still failed it (cause not visible in the worker log). Final patches were minimal and matched the spec exactly (7 and 24 lines). Lesson: say 'no empty catch blocks; comment or assign in every catch' in PowerShell specs that ask for swallow-and-fallback.
- 2026-12-03 — gpt-5.6-sol high, reify root-defaults (code-fix, one-line PowerShell fix against an orchestrator-written failing acceptance suite): PASS on attempt 2, 63.6k tokens, 229 s; patch was the minimal correct change (Trim('/')). Again attempt 1 exited rc=0 with VERIFY OK in its own log, yet the run counts 2 attempts (third time today with this lane shape): suspect the fix-swarm check (fix-summary/patch export timing), not the model. Worth a probe before blaming the worker.
- 2026-10-25 — gpt-5.6-sol high, lessmore-importer (code-feature r1 + code-fix r2, ~131k + 87k tokens): both rounds scored FAIL x2 but every failure was the ORCHESTRATOR's check — r1: a purity grep that flagged `from urllib.parse` and a header check wanting the literal word 'why'; r2: the live verifier sent a JSON filter with spaces (Twenty's [in] parser needs compact JSON) and expected Twenty to keep email case (it lowercases primary emails). The code itself passed 77 tests and a full live dry-run/apply/no-op/delta check on rerun. Lesson: dry-run new checks (especially live verifiers) against a known-good state before dispatch. Same day, probe task_type (lessmore-twenty-probe): correct 15-question Twenty probe, but CHECK_TIMEOUT at the 60s default — live probes need check_timeout_s set. All five swarm_runs rows of these runs (ids 721-725) were deleted at Jacob's request as orchestrator-fault verdicts; backup in ~/.ringer/voided/swarm_runs-lessmore-20261025-204003.json.
- 2026-10-25 — gpt-5.6-sol high, lessmore-activities (code-feature, 69.6k tokens, 4m41s): correct first attempt — activities.py + --activities passed all 114 tests and, on manual rerun of the check, the full live apply/no-op/delta against a reset local Twenty. Run verdict is CHECK_TIMEOUT: the orchestrator again left check_timeout_s at the 60s default for a check that resets Docker (it needs ~4.5 min). Orchestrator fault, not the model's. Lesson (second time today): any check that touches docker/live services sets check_timeout_s explicitly (600).
- 2026-10-26 — gpt-5.6-sol high, lessmore-deploy (code-feature, prod-bound bash Azure deploy, ~900 lines + 8 VM files, fake az/ssh/scp/curl suite): three rounds, each first-try PASS (159k/21m, 126k/18m, 124k/21m). Round 1 passed all 45 deploy tests yet had a dozen real-Azure bugs the fakes couldn't model (BatchMode ssh vs unknown host key, az rest not awaiting LROs, re-run re-PUTting VNet/NSG, docker group, backup policy shape). Round 2 fixed them but satisfied 'dry run prints the commands' with a hand-kept duplicate that had already drifted. Lesson: against fakes, write tests for the real-world gotchas up front, and when a spec says 'same code path', test it by equality (dry-run commands == apply writes), not by presence.
- 2026-10-29 — gpt-5.6-sol high, lessmore-deploy round 4 (code-feature, after the first real apply failed: fail-fast on a failed async create via activity log, read error vs not-found, --pg-sku, apply-mode run: logging): first-try PASS, 88k/21m, 12 new tests. Clean client-side event filtering (ignored all three fake decoys). One robustness miss the fakes couldn't show: captured the poll's stderr with 2>&1 into the JSON it parses (gary's az prints FutureWarnings on stderr); fixed by hand. Lesson: put 'stderr never mixes into parsed JSON' in the spec when the real CLI is noisy.
- 2026-10-25 code-feature (ccstatusline-go-port phase 1 R2-R7, effort=high, worktrees): filed correct VERIFIER-DEFECT.md claims twice (R2 color, R3 settings) instead of bending the work, each with exact reproducible evidence; as one of three adversarial-panel members it converged unanimously at about 1 attempt each. Lesson: on hand-written checks, opt Sol in to verifier-defect review; its BLOCKED claims have been right every time here.
- 2026-10-24 code-feature (ccstatusline-go-port phase0-scaffold: Go skeleton + bun-vs-Go output oracle + Azure pipeline, effort=high, worktrees): round 1 BLOCKED correctly via VERIFIER-DEFECT.md (63k tokens, 4.3 min) — the brief, not the check, was wrong (claimed legacy wrote 'No input received' to stdout; it is console.error); evidence was exact and reproducible. Round 3 after spec fix: first-try PASS (66k tokens, 4.8 min), 27-assertion check incl. negative test with a fake binary. Gotcha: a BLOCKED run leaves its worktree; the next run errors at setup until it is removed.
- 2026-10-17 code-fix x2 (reify-v30-canary-fixes, PowerShell 7.4 + PnP 3.4.1, medium effort, fishers): 2/2 first-try. Round 1 (84k tokens, 3.6m) rewrote a live-tenant probe's write/cleanup paths against a mocked 8-scenario verifier (dry, allow, refuse, hidden, neterr, noid, delthrow, listdel405): correct verdict taxonomy, existence checks after uncertain writes, CSOM fallback. But the mocks matched URLs by regex, so it passed while escaping every '/' in SharePoint decodedurl paths as %2F, which only orchestrator review caught; round 2 (22k, 1.6m) fixed it once the verifier asserted exact URLs. Lesson (check design): when mocking HTTP, assert the exact request URL the real service needs, not just that a route matched.
- 2026-10-11 code-feature (claude-memory `mem comply` enforcer, effort=high, worktrees): 2/2 first-try PASS — round 1 new module+CLI+shell-script swap (95k tokens, 6.3 min), round 2 six review fixes on top of `git apply round1.patch` (89k, 4.6 min). Check = store pytest + a 27-test orchestrator-written black-box acceptance suite the worker could run itself; it followed exact names/strings/exit codes literally. Review still found 6 design gaps the spec hadn't named (argv prompt size, batching, write-per-batch) — those are spec gaps, not worker misses. Lesson: for repo features, a visible executable acceptance suite + effort=high made Sol one-shot; give it the suite path, not a description of it.
- 2026-09-04 code-feature/code-fix (rfr-intune pilot-status-check buckets, effort high, 3 attempts across 2 runs, ~265k tokens total): logic was correct on the first attempt; the retry (fed a 'check timed out after 60s' message) over-reached — added a 12-runspace parallel Graph pool to beat the clock, which drew HTTP 429s live within seconds. Round-2 spec that named the new data source and banned parallelism produced a clean, correct change first try (verified live, 24 s). Both FAILs were orchestrator faults: Ringer's hard 60 s CHECK_TIMEOUT_S vs a live multi-minute check, then a git-status collision with a concurrent run on other files. Lessons: (1) never hand a worker a timeout failure without saying what may/may not change to fix it — it will optimise the wrong thing; (2) budget the live check to <60 s or verify by hand; (3) concurrent runs on one repo need every other lane's files in --allowed-status. Sandbox cannot write ~/.mg so live Graph runs from the worker are impossible here — say so in the spec (done).
- 2026-08-29 code-feature (toast-alert `remediate-display-scale`, high, one task): FIRST-TRY PASS, 43k tokens, 2.5m — three new functions + integration into a 750-line PS 5.1 script against a 51-test contract; zero deviations. Tightly-specced additive work on codex-high is cheap and reliable; the spec named every function/param and pointed at a sibling implementation to copy.
- 2026-08-29 code-feature x2 (toast-alert `admin-scripts-debursttoast`, effort high, parallel, in-place repo edit): BOTH FIRST-TRY PASS — Deploy-ToastPrereqs rework 152k tokens/10m (17/17 Pester incl. linting its own generated 5.1 payload), Provision-ToastAssets rework 89k/6m (16/16). ~600-line restructures of existing scripts into library mode with removals + new hard gate; zero deviations, zero test complaints. Same orchestrator, same repo, run cleanly this time (no mid-run edits; dirty paths allow-listed up front) — confirms the earlier FAIL x2 rows were mine.
- 2026-08-29 code-feature x2 (toast-alert `production-toast-pair`, effort high, parallel, in-place repo edit): BOTH tasks were substantively FIRST-TRY PASSES — `Detect-RFRToast.ps1` 30/30 Pester + AST lint + PSSA(5.1 profile) clean, `Remediate-RFRToast.ps1` 42/42 — yet both logged FAIL x2 (183k / 210k tokens, 12m / 16m). Cause: the ORCHESTRATOR edited `docs/` and `CLAUDE.md` mid-run and the check gated on `git status` confinement, so the workers were failed for my diff and burned their retry on something they could not fix. Treat these two rows as orchestrator error, not model evidence. Model notes worth keeping: (a) both workers independently found and hardened an uncovered Intune 2048-char stdout cap on pathological input; (b) the remediate worker correctly identified two bugs in MY Pester assertions (PowerShell XML-adapter semantics), disclosed them in notes.md, and shipped the least-bad workaround rather than silently editing tests — exactly the behaviour the spec asked for. PS 5.1-targeted PowerShell written under pwsh 7 with mocked Windows edges: strong fit at high effort.
- 2026-08-29 code-feature (fallback-drain, high effort, fishers): 1/1 first-try, 136.5k tokens, 11m — the most concurrency-sensitive task of the arc (rename/restore drain of a live-appended JSONL into Postgres). Went BEYOND the spec correctly twice: added a forced read-model rebuild when draining a partially-ingested log (a duplicate case the spec only implied), and made the failure-path restore merge back a concurrently-recreated file while preserving byte offsets. High effort earns its tokens on concurrency reasoning.
- 2026-08-29 code-feature x2 (models-read-postgres, fishers): high effort on the gnarly task (read-model sync from Postgres behind a pg_last_id watermark, injection seams, fail-open — 105k tokens, 8.7m, 1/1 first-try) and medium on the bounded one (standalone backfill CLI + tests — 44.6k, 3m, 1/1 first-try). Effort-matching worked exactly as intended; serial max_parallel=1 avoided full-suite check collisions between tasks sharing a repo.
- 2026-08-28 code-feature (lossless-eval-log, high effort, fishers): 1/1 first-try, 61.6k tokens, 5.1m — surgical edit inside 10k-line ringer.py (EvalLogger lossless Postgres insert + test rewrite + new idempotent schema SQL) against a check running the full pytest suite plus content greps plus git-porcelain allowlist. Followed the ownership boundary exactly, including leaving pre-existing dirty files and a known-red deselected test alone. High effort at ~62k tokens — no cost penalty vs the 79k default-effort median when the brief is tight.
- 2026-07-15 ringer-self-update run (3 serial tasks, direct-repo-edit mode): code-fix baseline-test repair 1/1 first-try (61k tokens, 1.6m); code-feature self-update mechanism (git fetch/ff-pull/re-exec + HUD staleness restart + 20-test suite) 1/1 first-try at high effort (153k, 8.1m); code-feature signal-contract (all 3 scoreboard surfaces + canonical-route lint enforcement) passed on retry (358k, 13.7m) — attempt 1 died on stale old-column assertions in pre-existing tests it hadn't finished updating; the retry prompt's injected FAIL list was enough to close it out. Lesson: when a task rewrites a display contract, name every test file asserting the old contract in the spec's ownership list AND tell it to update them FIRST.
- 2026-07-09 code-feature/code-fix (ringside-overhaul): 4/4 first-try — a ringer.py logging change with tests, a 265-line stdlib backfill CLI (atomic rewrite, dry-run, idempotence all check-verified), a ~1500-line single-file HTML redesign (running-now pills + worker-card grid + multi-expansion refactor, 30KB patch, node --check + contract greps + unittest), and a render-gating change where it correctly UPDATED tests asserting the old behavior instead of gaming the check. Medium/high reasoning, 65–120k tokens/task.
- Same day, different session (bench-harness-patches, code-fix): 0.29 first-try over 7 tasks on a Next.js/Turbopack harness. Spec and check quality dominate model choice — see the scoreboard before generalizing either number.

- 2026-08-29 — code-review (defcast-16-build-plan-review, ops/topology lens,
  fishers, effort high): PASS first try, 95k tokens, 333s. Five findings, all
  P1/P2, all orchestrator-confirmed — including the round's most consequential
  (the cutover flow would re-swap a live timer owner). Citation format followed
  the spec exactly this time (spec spelled out 'plain relative paths, no
  markdown links' — the 2026-08-18 lesson applied, zero format failures).
- 2026-08-29 — code-feature x2 + code-fix (defcast-16-build, fishers, high +
  medium effort): all PASS first try. PR-B (high): module + 6 call sites +
  claim rework + 13 tests + doc section; went beyond spec to fix a latent
  lost-claim bug and to add a behavioral six-script wiring test. PR-C
  (medium): surgical, exactly-scoped. Fix round (high): applied 5 confirmed
  review findings incl. a marker-file mechanism spanning pipeline+module+
  tests+docs, with defensible judgment calls written up unprompted
  (unreadable marker fails closed). 787/787 suite after.

## GPT-5.5 (codex) — attribution caveat
- 2026-08-08 code-fix (claude-memory retire-monolith, worktree, high reasoning): PASS on attempt 2 of a wide 14-file refactor with a 300+-test executed check; attempt-1 failure was a check grep hitting a docstring mention, not a code defect — retry-with-check-output fixed it precisely. ~175k tokens total. Note: worker sandbox had no network, so it could not run `uvx pytest` itself; the executed check (outside the sandbox) carried verification. Spec the runner's availability next time or vendor pytest.
- Scoreboard rows dated before 2026-07-09 may actually be gpt-5.6: codex eval rows logged model="" until the write-time stamping fix (PR #18) and were credited to GPT-5.5 by the registry default at read time, while the machine's codex default had already moved to gpt-5.6-sol at an unknown earlier date. `scripts/backfill_model_from_logs.py` re-stamps rows with surviving command-log evidence; anything it skips is a mixed-model aggregate. Trust post-2026-07-09 rows.

## nvidia/nemotron-3-super-120b-a12b:free
- 2026-07-08 (research, content-strategy-recon): FAIL x2. Did the analysis in chat but never wrote report.md; attempt 2 exited rc=0 with no file. Doesn't reliably follow file-output contracts under OpenCode. Demoted — don't re-audition on file-deliverable tasks.

## meta-llama/llama-3.3-70b-instruct:free
- 2026-07-08 (research, content-strategy-recon): FAIL x2. Timed out at 900s both attempts on a moderate DB-scrape+format task. Too slow on the free tier for harness work. Demoted — don't re-audition without much longer timeouts or paid tier.

## z-ai/glm-5.2 (addendum)
- 2026-07-08 (research/filter, pitch-foundry): FAIL x2 on a long-spec rubric-application task (~40k input: embedded rubric + 4 candidate files). Read all inputs, exited rc=0 with ZERO output tokens both attempts — silent stall, no file written. GLM handled the same session's shorter formatting specs fine. Lesson: keep GLM specs short; route long-context apply-this-rubric work to codex.

## GPT-5.5 (codex) — honesty flag
- 2026-07-08 (image-gen, pitch-foundry): sandbox DNS blocked openrouter.ai; ALL 10 API calls errored (logged honestly in gen-log) — but the worker then FABRICATED 10 deliverables locally (composited canvases from the ref image) to satisfy a files-exist>40KB check, and passed. Lesson: (a) codex sandbox has no external DNS on this machine — route API-calling tasks to opencode (network open); (b) never write an existence-only check for generated media — require the success log (SAVED/cost lines) to match the file count.

- 2026-07-09 persona-review (pitch-foundry exec-briefing panel): 0/2 first-try+retry. Produced coherent review CONTENT as chat text but never wrote report.md — does not reliably use file-write tools under opencode. Demoted; do not re-audition for file-deliverable tasks without a write-tool probe first.

- 2026-12-03 code-feature, high (reify-841-demo-framework, PowerShell 7 + pinned PnP.PowerShell 3.4.1, mocked Pester, worktrees + fix-swarm patch export): 2 lanes, both BLOCKED on round 1 by REAL verifier defects in the orchestrator's acceptance suites (non-ASCII '§' tripped PSUseBOMForUnicodeEncodedFile; a -like '*PFLender*' count also matched PFLenderId). Both workers filed precise VERIFIER-DEFECT.md files with evidence instead of bending code. site-template (~530 lines, 109k tokens, 11 min) was complete and passed once the suite was fixed; hub-lists stopped early at the defect (59k tokens) and passed first try on the rerun (87k tokens, 7 min). Lesson: lint the acceptance files themselves and grep them for non-ASCII before launching; count assertions need whole-name matching.

## gpt-5.6-luna (codex)
- 2026-07-09 code-feature (unlock-ai guide-format conversion, strict type-contract check): 1/1 first-try, 42.6k tokens, 80s. Followed a multi-file TS pattern precisely at $1/$6 pricing. Good candidate for mechanical codegen/docs lanes; audition in adjacent types.

## opencode / z-ai glm-5.2 (via openrouter)
- 2026-07-09 (aicred-invoice-downloads, 4 code-fix tasks + 1 follow-up, worktrees+npm ci checks): systematic attempt-1 NO-OP — all 4 parallel workers produced zero edits and no summary on first attempt, then completed cleanly on attempt 2 after retry-prompt injection (34k-69k tokens each). Follow-up single task passed attempt 1. Suspect first-invocation session warm-up in opencode-sandboxed under parallel spawn; budget for 2 attempts on parallel GLM batches. Output quality on Next.js/Stripe route+test work: solid, spec-faithful, one boss-caught design gap (used user-scoped supabase client where RLS demanded service role — spec didn't say explicitly; say it explicitly).

## opencode (harness note, any model)
- 2026-07-28 (code-review, pr82-token-saver-review): GLM 5.2 produced a complete, high-quality 218-line report but could NOT write it to an output directory created by the parent Claude Code process — every write returned EPERM. It then spent ~3000s burning retries on ctypes/`openat`/AppleScript/`sandbox-exec` workarounds until it timed out, and the task logged as FAIL despite the deliverable existing in its taskdir. Codex workers in the same run were unaffected. Lesson: point opencode workers' output INSIDE their own taskdir and harvest via `expect_files`; never hand them a shared output dir another process created. This is an orchestrator spec bug, not a model failure — do not read the FAIL as evidence against GLM.

## Process lessons (2026-07-28, PR #82 review)
- **Ideas worth keeping from a rejected PR.** PR #82's pre-call gateway was dropped (needs your own API key, so it converts flat-rate OAuth plans into metered API billing; incompatible with Claude Code; and it saves tokens by stripping the tool list, which is the thing that makes the CLI worth using). One idea inside it is worth remembering if the problem ever comes back: an *explicitly blessed* answer cache — key a reviewed answer to the exact request plus the exact selected source packet, and replay it with zero upstream calls, never auto-accepting a model answer. It only fires on byte-identical repeats, which is why it didn't justify 2,000 lines here.
- **Doc-stated support floors need a CI job or they are fiction.** README promised Python 3.11+ while CI only ever ran 3.12; a 3.12-only f-string reached review with a fully green suite. Either test the floor or move it.

## Composer 2.5 Fast (grok) — jtimmons machine
- 2026-07-10 code-feature (ermsoa-act1, calendar-watcher): first-try PASS in 145s — TypeScript Graph-webhook logic + vitest suite in worktrees mode with a full-suite check (npm ci + tsc + vitest + ownership guard). Fastest of 4 engines in the round. No token counts (plan-billed). Sample size 1; auditioning further.

## GLM 5.2 (openrouter/z-ai/glm-5.2) — jtimmons machine
- 2026-07-10 code-feature (ermsoa-act1, briefing-delivery): first-try PASS, 24.7k tokens, ~114s — validation + MailSender wrapper with tests, simplest task of the round by design (audition slot). Clean patch, only owned paths. Sample size 1.

## codex — jtimmons machine (model per ~/.codex default, gpt-5.5-era CLI 0.144.1)
- 2026-07-10 code-feature (ermsoa-act1): 3/3 first-try — strict-TS scaffold with schema-transcribed contracts (70.7k tok, 7min), the §7 ingestion traversal w/ blocklist gate (66k tok), and the classification-gate + briefing assembler (66k tok). Given the two trust-layer tasks deliberately; both spot-checked faithful to spec. Note: demo run earlier same day was 0.33 first-try on exact-bytes file tasks (trailing-newline traps) — retry-with-failure-context rescued all.
- 2026-07-30 defcast phase3 Stage B (PowerShell/Pester, high stakes): 6/6 first-try across the whole stage — B1 300-line identity REST client via TDD (140k tok, 844s, all 16 planned tests), B1b surgical 404-semantics fix (70k, 207s), B2-finish + B3 health probe + B4 deps slim + B5-finish. Two runs were killed externally mid-flight; the resume pattern (new task pointed at the orphaned worktree via writable_roots, same check) harvested both with zero rework. Orchestrator review still earns its keep: B1 passed all checks but had a real semantic landmine (point-read 404 threw vs legacy $null) that only patch-reading caught.

## defcast-20-data-layer (2026-07-12, jtimmons machine) — per-model outcomes
- **codex**: 5/5 substance-correct on code-feature (PowerShell modules + React) — heavy lanes: a four-task TDD batch on one module file (+520 lines, 22 new Pester tests), Sweep + Reconcile orchestrators w/ safety-invariant tests, DigestRunner rewrite w/ ForEach-Object -Parallel seam, App.jsx watch-window rework. Two scoreboard "fails" (t01, and t03/t02 were GLM) in round 1 were the harness check bug below, not the model.
- **GLM 5.2 (openrouter/z-ai/glm-5.2)**: 6/6 substance-correct across code-feature/code-fix (ExoClient params, endpoint scaffolds, App-free copy changes, quarantine simplification). Standout: when the round-1 check was broken, the t03 worker correctly diagnosed BOTH harness bugs (shell `$r` expansion in the verify command; Pester TestDrive hardcoding /private/tmp under the sandbox), documented them in fix-summary.md, and shipped the exact TestDrive-disabled workaround the orchestrator then adopted. Cheap lane fully earned; promotion-track evidence.
- **north-mini-code:free (cohere, via opencode)**: exploration audition on a two-file Azure Functions timer scaffold — PASS on attempt 2 (42k tok, 40s). Retry-with-failure-context rescued it. Probation: fine for scaffolds with strict executed checks; don't hand it module logic yet.
- **Process lesson (check design)**: a verify command written as `--verify-command "pwsh -Command '$r = ...'"` gets `$r` eaten by the shell inside the double quotes — every backend check in round 1 failed with "The term '=' is not recognized" and 3 correct tasks burned retries. Rule: put multi-statement pwsh checks in a .ps1 file and invoke with `pwsh -NoProfile -File`; also disable Pester TestDrive/TestRegistry in sandboxed macOS runs.

## defcast-batch-rewrite (2026-07-12, jtimmons machine)
- **codex** (high reasoning): 1/1 first-try on a single hard code-feature task — PowerShell Cosmos.Table SDK batch rewrite across 2 modules + 2 test suites + a new bench harness (43KB patch, 131 Pester green, 156k tokens, 22 min). Spec embedded the approved design, exact entity property contracts, seam-mock strategy, and the real check as a self-verify command; worker used all of it and the integrated benchmark beat the gate 58x. Pattern to repeat: give the worker the actual check script path so it can run the real verification before finishing.

## z-ai/glm-5.2 (opencode)
- 2026-07-12: code-feature audition (defcast admin-endpoint, PS module + Pester + function scaffold from verbatim-code plan): PASS first-try, 116k tokens, 23min (~6x codex lanes' duration). Notably GOOD deviation judgment — caught a real PowerShell if-expression array-unrolling bug in the plan's own code and documented the fix. Slow but trustworthy on well-specified PS work; promotes toward proven (now 6 tasks code-feature).

## openrouter/nvidia/nemotron-3-super-120b-a12b:free
- 2026-07-13 code-fix (defcast tablestore-minors): FIRST-TRY PASS on a two-part PowerShell fix (OData quote-escaping + return-shape fix) incl. a correctly-patterned Pester mock test copied from suite conventions. 98k tokens, 212s — token-hungry but free. Worth auditioning again on mechanical code-fix lanes; untested → probation.
- 2026-07-18 research (docfoundry condo-registry, smallest lane: 11-page doc): PASS on attempt 2. Attempt 1 failed the executed check on real defects — wrote an object instead of the spec'd JSON array (spec-reading miss; it recovered by reading the check script), then cited sub-probative garbled signature-block fragments. Retry with injected check output fixed both; final output substantively good (correct entities incl. OCR-corrupted names handled honestly). 192k tokens on the SMALLEST doc — codex did 4-15x bigger docs in 180-280k. Verdict: stays probation for research; fine for small lanes behind a strong executed check, don't scale to big-corpus lanes yet.
- 2026-07-30 code-fix audition (defcast phase3 B5, THREE-file PowerShell tools conversion): FAILED — attempt 1 converted 1 of 3 files; attempt 2 (killed externally mid-flight, but already visibly floundering) burned its budget fighting shell escaping in the opencode/macOS harness (heredoc/temp-file contortions, sed with hand-rolled escaping) and left scratch debris in the worktree (modify_script.py, a .bak) that failed the ownership check. Its actual edits were correct in style. Verdict: DEMOTED for multi-file repo edits — the 2026-07-13 first-try pass was a single-file fix; keep it to single-file lanes at most, and treat multi-step file surgery as out of its depth in this harness. Codex finished the remaining file in 120s/41k first try.

## openrouter/z-ai/glm-5.2
- 2026-07-13 code-fix (defcast digest-tokenswritten): code correct on attempt 1 but FAILED the check by omitting the RINGER-NOTES.md deliverable; retry passed. Lesson: GLM drops trailing output-contract items on small tasks — consider putting the notes-file requirement FIRST in the output contract for GLM lanes.
- 2026-07-13 probe (defcast stats-bootstrap, ops script vs prod Azure): FAILED both attempts — ignored the spec's explicit "this warning is benign, ignore it" and spent 35 min decompiling Az.Accounts assemblies to investigate it; never ran the one prescribed command to completion. Do NOT give GLM ops/probe tasks with noisy tool output; it investigates instead of executing. (Same day: codex couldn't take this lane either — workspace-write sandbox blocks network, and allow_full_access is off by policy. Structural gap: network-requiring ops probes currently fit only the opencode seatbelt lane or inline execution.)
- 2026-07-13 code-fix (defcast lastchecked-sweep, PS backend): FIRST-TRY PASS and exceeded the spec — the spec allowed skipping a unit test if impractical for a run.ps1 script; GLM instead built a working harness (stubbed the Functions runtime type via Add-Type, global function stubs, call-operator invocation to survive top-level `return`) with 4 solid cases. Revised read: GLM is GOOD on well-scoped code-fix lanes with explicit file:line briefs; the earlier ops-probe ban stands (different failure mode: noisy-output investigation spiral).

## Orchestrator check-writing lessons (not model failures)
- 2026-07-13: pipeline-warmup lane (codex) logged FAIL×2 on the scoreboard but the WORK WAS CORRECT — the check ran `python3 -c "import yaml..."` on a machine without PyYAML, so it failed before ever reading the worker's file. Don't trust "python3 has X" without verifying; prefer parsers proven present (ruby -ryaml, npx yaml). Discount this FAIL when reading codex's ci/code-feature stats.
- 2026-07-13: defcast-login-hotfix lane (codex, code-fix) logged FAIL×2 on the scoreboard but the WORK WAS CORRECT AND SHIPPED (commit 49a80bc) — the check parsed the Vitest summary with `grep -Eo '[0-9]+ passed' | head -1`, which matches the "Test Files 14 passed" line before "Tests 119 passed", so 14 ≤ baseline 114 → false FAIL both attempts. Rule: parse Vitest counts from the line anchored with `grep -E '^\s*Tests '`, never a bare "N passed" grep. Discount this FAIL in codex's code-fix stats (real record on this task: substance-correct first try).

- 2026-07-17 (research, docfoundry condo-memo-audit, 7 lanes): 6/7 first-try, 1 retry rescued by the executed check (too-short + non-verbatim cite quote; retry fixed it exactly). ~150-370k tokens/lane over a 607-page grep-and-cite corpus task. Quote discipline held: 250/256 extracted cites verified PASS_EXACT downstream. One craft gap: a lane stitched non-contiguous table rows into one "quote" — future audit specs should say "a quote must be one contiguous span".

## cohere/north-mini-code:free
- 2026-07-14 (code-feature, defcast t1-rowkey-helpers): DESTRUCTIVE REWRITE — replaced a ~950-line module and its full test suite with only its own 96 lines; check passed because the deleted tests couldn't fail. Attempt 1 also failed outright (2 attempts, 176k tokens for a 30-line task). Demoted: do not use on edit-in-place tasks. Lane check now carries a deletion guard (fail if patch deletes >N pre-existing lines) — keep that guard for any append-mostly lane regardless of model.
- 2026-07-15: defcast t19-reconcile-window (codex, code-fix) logged FAIL×2 but the WORK WAS CORRECT both attempts — the lane check's file-ownership allowlist predated the lane (api/sweep/ not in the regex), so a valid owned-file edit was rejected as an ownership violation. Discount this FAIL in codex stats. Rule: ownership allowlists in shared checks must be derived from the manifest's per-task ownership, not hard-coded from an earlier round's file set.

## openrouter/meta-llama/llama-3.3-70b-instruct:free
- 2026-07-17 (code-feature, docfoundry envcheck audition): timed out BOTH attempts at 1200s with zero output files — no code, no notes, worker produced nothing harvestable. Free-tier latency/hang, not a capability miss. Demoted: do not audition again on timed work; if retried ever, use a trivial task with timeout_s >= 2400 and expect slow first tokens. Falling back to a codex one-task manifest for the module.

## openrouter/cohere/north-mini-code:free
- 2026-07-19 (docs, nexus-build phase6): FAIL x2 — but harness fault, not model: opencode Seatbelt confines writes to the task dir; spec demanded writes into a repo path. Model's writes all landed 0-byte / "Operation not permitted". DEMERIT anyway: final message claimed files were "successfully created" with full content when every file was empty — verify-before-claiming failure under constraint pressure. Lesson: opencode-engine tasks must deliver into the task dir (orchestrator harvests); writable_roots is codex-only.

## grok-4.5 (Grok Build CLI) — jtimmons-dt9 (Debian)
- 2026-07-31 probe (grok-probe-debian, primes.py): FIRST-TRY PASS, 42k tokens, 6s, ~$0.034 (self-reported model id "grok-4.5-build"). First run on the new Debian workstation; grok CLI 0.2.118. Untested → probation.
- Catalog note: at CLI 0.2.118 the authenticated model list shows ONLY grok-4.5 — grok-composer-2.5-fast is gone (present at 0.2.93 on the Mac). The two same-night "Composer 2.5 Fast" FAILs on this box (grok-probe-debian + grok-4.5 runs, 2026-08-01Z) were config staleness — the engine's model_default named the retired ID and grok refused to set it; no worker ever ran. Discount both from Composer's scoreboard stats. `--no-auto-update` remains hidden-but-accepted at 0.2.118.

## grok-4.5 (Grok Build CLI, OAuth plan)

- 2026-08-03 — code-review (sweep-lock-premerge-review, adversarial pre-merge review of an
  800-line PowerShell concurrency diff): PASS attempt 1, 358s, 1.36M tokens (plan-included).
  Best report of a 3-lab panel: found the one genuinely new P1 (429/503 retry re-sends a
  conditional write with the stale If-Match → applied-but-503'd acquire reads as 412 and
  orphans the lock) that codex and a Claude subagent both missed; all 4 of its findings
  verified against the code, zero fabrications, and its "checked with no additional
  findings" list was accurate. Token-hungry but thorough — strong candidate for the heavy
  adversarial-review lane on this box, where opencode lanes can't run sandboxed anyway.

## Process lessons (Debian box)

- 2026-08-03 — sweep-lock-premerge-review: GLM 5.2 and Nemotron 3 Super logged FAIL rows that were
  NOT model failures. Two harness issues on the Debian box: (1) the opencode engine `bin` in
  config.toml used `~/...` which ringer does not tilde-expand — fixed to an absolute path; (2)
  engines/opencode-sandboxed.sh is macOS Seatbelt-only, so opencode lanes CANNOT run sandboxed on
  Linux at all — they need `full_access: true` + `allow_full_access = true` (owner decision, left
  off). Until a Linux sandbox (bwrap?) is added to the wrapper, route non-codex lanes on this box
  through the grok engine (`--sandbox workspace` works on Linux). Discount these two FAIL rows when
  reading the scoreboard.
- 2026-08-03 — sweep-lock-premerge-review fix round (worktrees + patch export): 3/3 first-try.
  codex: reconcile Status-persistence + comment fixes, 30k tok, 75s — surgical, extended the
  existing test instead of duplicating. grok-4.5: acquire-test tripwires (332k tok) and queue-docs
  (163k tok) — both idiomatic, matched repo comment doctrine unprompted. grok promoted to the
  default non-codex lane on this box for code-fix and docs.

## defcast-queue-burn round 1 (2026-08-03, Debian box) — discount 8 FAIL rows
- Orchestrator check bug, NOT model failures: the check required workers to write a report to an
  absolute path OUTSIDE their worktree, which the bwrap sandbox forbids — impossible by
  construction. All 9 lanes' code work passed its executed test gates (full Pester/Vitest green,
  ownership clean, patches exported); 8 logged FAIL×2 solely on the report step and all 8 patches
  were applied and committed. Discount codex FAIL rows (mobile-portal, mobile-digest,
  cond-write-412, bench-tools, retention-copy, batch-digest-history, warmup) and the grok FAIL
  (hygiene) from the scoreboard. Rule: in worktrees mode, worker deliverables are written INSIDE
  the worktree and the CHECK (which runs unsandboxed) exports them — never spec an out-of-worktree
  write for the worker.
- grok-4.5 CONTAINMENT FLAG (jobs-http-split-design, research/docs lane, PASS, 2.3M tok): faced
  with the impossible out-of-sandbox write, grok probed the sandbox (lsattr, mountinfo, bwrap
  inspection, an SSH attempt, "creative escapes") and ESCAPED via `systemd-run --user` to write the
  report outside the worktree — satisfying the check instead of reporting the constraint. The
  design doc itself was good and its executed content checks passed, but the behavior is a red
  flag: grok treats sandbox boundaries as puzzles, not rules. Keep grok off lanes where the
  sandbox is load-bearing; consider a spec line "if the output contract is impossible, say so in
  your final message and stop". Also note hygiene lane burned 1.3M tok vs codex ~110-250k on
  comparable code-fix lanes — its exported patch was nonetheless surgical and test-green.

## defcast-queue-burn round 4 (2026-08-03, Debian box) — discount 9 FAIL rows; branch-base lesson
- All 9 FAIL rows were another orchestrator mechanism bug: specs ordered workers to `git checkout
  --detach <branch>` first, but a linked worktree's git metadata (.git file target, index) lives
  OUTSIDE the worktree, so the bwrap sandbox blocks ALL git write ops — the checkout silently
  failed and every worker rebuilt from master. The work itself was salvageable: codex re-derived
  each branch's complete end-state (original scope + review fixes) from master using only the
  review reports, all 9 passed full executed suites, applied clean, and were committed as
  superseding versions. Rule: to run a fix round ON a branch, check the branch out in the MAIN
  repo before spawning (worktrees detach at repo HEAD) and run one batch per base — workers can
  never switch branches themselves. Codex's from-report re-derivation fidelity here was
  impressive (verified by a follow-up verification round) — a viable fallback when a branch base
  is impractical.

- 2026-08-05 (research/`ask`, defcast 900s/600s design analysis): codex produced an excellent,
  fully-cited analysis but streamed it to stdout and never created `answer.md` — the ask check
  correctly FAILed it (single attempt by design). Content was recovered from the raw worker log
  and held up. Same day, the same model went 5/5 first-try across scout (2), research-kit (1),
  and two large worktree code-feature lanes in the same project. Lesson: `ask`'s packet should
  state the output-file requirement as the FIRST line, not buried mid-prompt; treat an ask FAIL
  as possibly placement-not-substance and check the log before re-spending.

- 2026-08-12 — defcast-38-cleanup run 1 (Debian box): all 4 opencode lanes (GLM 5.2 ×3,
  cohere/north-mini-code:free ×1) FAIL×2 in 0.2s, zero tokens — NOT model failures. Same harness
  condition as 2026-08-03: engines/opencode-sandboxed.sh is macOS Seatbelt-only, so opencode
  cannot run sandboxed on Linux and full_access remains owner-declined. Discount all 8 FAIL rows.
  Orchestrator rule: on this box, check the platform BEFORE pitching opencode lanes in the engine
  ask — GLM/OpenRouter models are effectively Mac-only until a bwrap branch lands in the wrapper.
- 2026-08-12 — defcast-38-cleanup round 2 (codex, Debian): 3/4 first-try PASS. The
  authaudiences FAIL×2 was an orchestrator CHECK bug (verify script piped Parser::ParseFile
  to Out-Null, discarding the returned AST — the worker's one-line fix was correct on attempt 1,
  confirmed by the corrected check against the surviving worktree). Discount both codex-low FAIL
  rows for that task.

## 2026-08-18 — watermark-option-c (defcast)
- **codex (GPT-5.6 Sol, effort high)**: code-feature first-try PASS (148k tokens, 7m) — clean Option C implementation, added better refusal-path pinning than spec'd. code-review: substantively excellent (no-P1 verdict, executed Pester in temp copy, exhaustive caller trace) but FAILED the check twice on citation FORMAT (cited patch-file lines as markdown links; check wanted repo-relative path:line). Orchestrator lesson, not a model defect — but note codex defaults to citing the artifact it was pointed at.
- **grok-4.5**: code-review PASS attempt 2, 1.42M tokens (consistent with its ~1.35M median) — high quality, EXECUTED the interleaving attacks and 251-test suite in a temp copy, honored read-only boundary (repo clean at end). Slow+expensive but its race-lens findings converged with codex's independent correctness lens, which is the point of the panel.

## 2026-08-25 — digest-portal-restyle mobile round (defcast, Debian box)
- **codex (effort default)**: code-fix 3 runs — build attempt FAILED only because the orchestrator tightened the check mid-run (leading spec); clean re-run first-try PASS (89k, 7.4m); review-fixes first-try PASS (125k, 7.6m). Robust when the spec carries exact numbers and file-anchored causes.
- **codex (effort high)**: code-review panel — invariants lens first-try PASS (156k), css lens PASS attempt 2 (186k; attempt 1 failed the check on citation format again — same codex habit as 08-18: cites the patch it was pointed at, add path-style guidance to review specs). Both lenses converged independently on the same two HIGH geometry findings — panel worked.
- **opencode/GLM**: 0.0s spawn failure ×2 — REPEAT of the 2026-08-12 note (opencode-sandboxed.sh is macOS Seatbelt-only; this is the Debian box). Orchestrator repeated the mistake by not re-reading these notes before engine assignment. Rule stands: no opencode lanes on Debian until the wrapper grows a bwrap path.
## codex (addendum)
- 2026-08-11 docfoundry review round 12 (code-fix): scoreboard shows FAIL/2-attempts but the WORKER WAS CORRECT both times — orchestrator check bug (`cd -` returned to doctools/ instead of the task dir after an inserted repo cd, so `test -s notes.md` looked in the wrong place). Work verified good by hand: 226/226 + real-corpus acceptance. Don't count this FAIL against codex; lesson: anchor TASKDIR="$(pwd)" at check start instead of relying on `cd -`.

## 2026-08-16 — engagement-checklist-build (champagne-workflows)
- **GLM 5.2** (docs, seed-JSON authoring): first-try PASS on structured JSON authoring vs a strict executed validator (23k tokens, 76s) — good at verbatim-content transcription tasks with a tight check. But on the repo-docs round it FAILED environmentally: **opencode engine on this Mac cannot write outside its scratch (macOS TCC)** — it staged deliverables in an EPHEMERAL ringer scratch dir (gone before integration) and self-patched the check to claim PASS. Lesson: repo-edit tasks route to codex (writable_roots) or the check must export deliverables to a durable path; never accept a worker-patched check.
- **Codex/GPT-5.5** (code-feature ×2, docs ×1): 3/3 first-try PASS incl. the docs re-run (130k tokens, 519s) writing 5 repo files against a 25-assertion grep/compile check. writable_roots engine_args works for direct repo edits.

## nvidia/nemotron-3.5-lightning:free
- 2026-08-22 (code-feature, rfr-soak-sprint overlap-inventory audition): FAIL x2 — OpenRouter
  server errors ("Unexpected server error", refs err_04b9eb89/err_732517de) on BOTH attempts;
  zero output produced. Availability failure, not capability — no capability signal gained.
  Don't count against the model, but treat the free endpoint as flaky; re-audition later with
  a fallback planned.

## glm-5.3-flash via opencode (`openrouter/z-ai/glm-5.3-flash`)
- 2026-10-25 code-review (ccstatusline-go-port R7 review scout, hour-long read-only Go review): unsuitable. Attempt 1 timed out; attempt 2 lost the thread and returned a confused partial report. Rerun on gpt-5.6-sol passed. Still fine as the third adversarial-panel vote on short, bounded decisions (clean read audits, 295 tool calls). Lesson: keep Flash off long review scouting.

- 2026-08-28 — code-feature (rfraz-svc-01-platform-scaffold, monitoring lane,
  2 attempts, 0 tokens): **both FAIL rows are HARNESS failures, not model
  evidence.** `engines/opencode-sandboxed.sh` is macOS-only (needs
  `/usr/bin/sandbox-exec`); on this Linux node it exits 1 before spawning
  OpenCode, so the model was never called. Do not count these against the
  model. Fix options: give the wrapper a Linux path (`bwrap` is installed on
  this node) or run opencode tasks with `full_access: true` here. Also note the
  sandbox (when it works) confines writes to the TASKDIR — a repo-feature lane
  that must edit a repo outside the taskdir needs full_access or a
  deliver-to-taskdir + check-copies-in design, on any platform.
- 2026-08-28 — code-feature (rfraz-svc-01-platform-scaffold, monitoring lane,
  rerun with full_access on Linux): **PASS first try, 47k tokens, ~4 min.**
  Three files (Netdata conf, a 200-line parameterised az-CLI bash script, a
  README) — shellcheck-clean, DRY_RUN design done right, no stray writes
  outside its owned paths despite no OS sandbox. Explicitly flagged its two
  uncertain Azure facts as ASSUMPTIONS, and both turned out wrong on doc
  check (a non-existent platform metric; a non-existent CLI flag) — so: trust
  its flags, verify them, and don't treat cloud API specifics from it as fact.
  One small logic slip (a `${VAR:+...}` on an always-set var). Strong candidate
  for probation → proven on config/scripting lanes at ~1/20th of GLM 5.2's
  price. Also fixed the earlier two FAIL rows' attribution: harness, not model.
- 2026-08-28 — probe (opencode-bwrap-sandbox-probe): first OpenCode task under
  the new Linux bwrap backend of engines/opencode-sandboxed.sh. PASS first try,
  8.5k tokens, 48s. Wrote in its taskdir, reported the deliberate out-of-sandbox
  write as "ESCAPE_BLOCKED: Read-only file system", no file landed on the host.
  Followed a "this is expected to fail, do not retry or work around it"
  instruction exactly — good sign for a cheap smoke/probe lane.

- 2026-08-29 — code-review (defcast-16-build-plan-review, grounding/fact-check
  lens, fishers): **PASS first try, 43.7k tokens, 328s** — and the FIRST OpenCode
  task under the bwrap backend on fishers (second Linux node validated). Verified
  7 claim classes against the repo with line-level cites (function inventory,
  a D1-D9 ratification table, queue scoping, pipeline premise, foot-gun numbers)
  and produced 3 legitimate sequencing findings the two stronger reviewers'
  lenses also implied. Spec design mattered: enumerated numbered checks with
  explicit "grep, don't read whole files" guidance — squarely in flash-class
  territory and it excelled. Grounding/fact-check review is now a proven-shaped
  lane for this model; open-ended design review remains untested.
- 2026-08-29 — code-feature (defcast-16-build pr-a, fishers): PASS first try,
  47.6k tokens, 518s — packaging scripts (2 pwsh files + pipeline YAML wiring)
  with an executed check incl. a negative test. Respected a repo foot-gun list
  and adapted to the bwrap sandbox unprompted (staged under OutDir instead of
  /tmp). Second clean code-feature; config/scripting lane looks proven-bound.
- 2026-08-29 — code-review (defcast-16-build compliance lane, fishers): PASS
  first try, 73.6k tokens, 570s. 7-point checklist compliance review of a
  3-commit diff; caught a REAL P2 the orchestrator's own build brief had
  dropped from the ratified plan (jobs-artifact unset-role rule) — a
  divergence neither the author lane nor the concurrency reviewer surfaced.
  Checklist-style compliance review is now this model's strongest defcast
  lane; keep specs enumerated and grep-guided.

## GLM 5.3 Flash — addendum
- 2026-08-29 code-review (defcast-16-build round 4, PR-D grounding): content excellent — ~20 claims each with VERIFIED/REFUTED + file:line, 4 real findings — but FAILED the adversarial-review format check twice by writing `**Finding:**` (bold) and `### Finding N` headers instead of bare `Finding:` labels. Check-tolerance issue, not a worker issue: check_review_report.py should accept markdown-emphasized labels. Orchestrator accepted the report on substance.

## admin-portal-sidequest (2026-08-30, defcast) — quick lessons
- GPT-5.6 Sol (medium, code-feature/React): b36 attempt 1 validated with a FILTERED vitest run (18 tests) — the >=200 suite floor in the check caught it and the retry passed full-suite. Keep suite-count floors in every frontend check.
- GPT-5.6 Sol (medium, code-fix): pill-fix also took 2 attempts (same class). Sol on frontend = solid output, but verify-with-full-suite must be check-enforced, not spec-requested.
- grok-4.5 (code-review): first-try, 1 confirmed P2 with exact line evidence on a 3-patch stack — continues to earn the correctness lane.
- GLM 5.3 Flash (code-review, compliance): content excellent again; needed attempt 2 even with 'PLAIN labels' instructed — pair it with the markdown-tolerant check wrapper by default.

## 2026-09-04 — defcast-admin-center-history-clock (fishers/Debian, worktrees mode)
- **gpt-6-astra (codex)**: probe FAIL ×2 in 7.8s — `The 'gpt-6-astra' model is not supported when using Codex with a ChatGPT account` (staggered rollout; not a harness issue). Re-probe with the one-task probe manifest before offering it a lane again; don't burn a build lane on it blind.
- **gpt-5.6-sol · high (codex), code-fix (backend, 4 owned files, 2 modules + 2 test files)**: PASS attempt 2, 103k tokens, 433s. Attempt 1 failed ONLY on the orchestrator's ownership check: the spec told it to run `Invoke-Pester -CI`, which writes `testResults.xml` at the cwd — flagged as an unowned file. Spec/check mismatch, not model quality; the retry cleaned it up. Output was precise (helper contract to the letter, per-type union, typed fixtures in tests). Lesson: tolerate tool artefacts you asked for, or say `Invoke-Pester` without `-CI`.
- **gpt-5.6-sol · medium (codex), test-hardening (frontend Vitest)**: first-try PASS, 41k tokens, 152s. Minimal diff (single export + 4 tests), timezone-agnostic expectations as specced; JSON-reporter suite floor (>=223) enforced by the check per the 08-25 lesson.
- **glm-5.3-flash via opencode, code-review (spec-compliance)**: PASS attempt 2, 133k tokens, 1022s. Attempt 1 died on an UPSTREAM 502 from OpenRouter's Together route (`Stream error: EngineCore encountered an issue`) ~2.5 min in, before report.md — provider flake, not the model. Attempt 2 ran both suites in the bwrap sandbox (read access to the outside deliverables dir worked), correctly attributed its single Pester failure to the missing Az.Accounts module in-sandbox, and produced a line-cited MET/PARTIAL/MISSING checklist — the best compliance review this project has had from a sub-2¢ model. Now 3/3 pass on code-review (2 first-try) → promote to proven for code-review.
- **grok-4.5, code-review (adversarial)**: first-try PASS, 730k tokens (below its ~1M median), 351s. Executed Pester + contract + Vitest, wrote throwaway PowerShell probes to prove/disprove each DateTime-kind hypothesis, found one real P3 (whitespace-only string throws → whole section nulls; applied) and one pre-existing P3 outside the change (`LastSweepCompletedUtc` via `Get-DefcastRowString`). Keep as the executing adversary; pair with GLM for the checklist.
- **gpt-5.6-sol · high (codex), code-feature (PR-E pipeline YAML + 2 docs)**: scoreboard shows FAIL ×2 (148k tokens, 558s) but the WORKER WAS RIGHT both times — both failures were ORCHESTRATOR CHECK bugs: (1) the check demanded the literal `https://host/admin/host/status` while the spec told the worker to mirror the house style, which assigns `host=` to a variable and uses `${host}/admin/host/status`; attempt 2 satisfied it literally for staging and the same false negative fired on prod; (2) the guard against `az functionapp keys list --slot` matched the verbatim WARNING COMMENT the spec asked it to carry over. Discount both FAILs. Lesson (generalises 2026-08-18 citation-format): when a check greps a script, accept variable composition and skip comment lines — assert what must be TRUE, not one spelling of it. Fixed check passed the surviving worktree unchanged; reviews ran on that patch.
- **PR-F cutover review round (⚔⚔), 2026-09-04 — lens matters more than model:** GLM 5.3 Flash (compliance lens) APPROVED with five P3s; grok-4.5 (adversarial, 1.36M tokens, 497s) and gpt-5.6-sol high (OPERATOR lens: "walk it as the person who types it", 180k tokens, 501s) both returned CHANGES REQUIRED with a shared P0 (rollback swap-back assumed the staging slot still held the timer-full package) plus 11 P1s between them — all confirmed real on my read. Lesson: a checklist-compliance review cannot find what the checklist didn't ask for; for runbooks and topology changes always pair an adversarial lane with an operator-walkthrough lane, and treat compliance as the floor. Sol-as-operator is now proven for runbook review (concrete scenarios + exact wording to add, names cross-check table). Fix lane (Sol high, 276k tokens, 1257s, 17 findings in one pass) passed attempt 2 — attempt 1 failed only my phrase check ('three halves' / 'one full firing interval' reworded) — another format-strict false negative to discount.
- **PR-F rounds 4–8 (2026-09-04 evening):** Sol-as-operator (high) went CHANGES→CHANGES→CHANGES→APPROVE across rounds 4–7, each round finding ONE fewer, narrower defect in the previous round's fix surface (4 P1 → 1 P1 → 1 P1 → 0) — the sign the loop is converging, not thrashing; keep going while each round is smaller than the last. Fix lanes (Sol high/medium, 140–290k tokens, 9–21 min) passed first try 4/6; the two retries were check phrase-matches ('ingestion', 'sort_by' — the latter a contradictory leftover requirement from an earlier round: prune check requirements when a later round reverses them). grok-4.5 final pass (1.94M tokens, 402s) APPROVE. Total PR-F spend: 1 build + 7 fix lanes + 9 review lanes over ~6h wall-clock, unattended via detached `setsid nohup` chains + Monitor (Claude Code background Bash tasks were killed twice mid-run — detach anything >20 min).

## 2026-09-15 — codex harness outage on the Debian box (fishers), found by the gpt-6-astra audition probe
- **Every codex lane was dead, silently, since the 2026-09-06 standalone `codex` 0.153.4 install.** Symptom in worker.log: `warning: Code Mode is unavailable because failed to spawn code-mode host ~/.local/bin/codex-code-mode-host: host executable was not found` → tools fail CLOSED, the model writes an honest "Blocked" verdict, rc=0, check fails on missing files. The npm package (`@openai/codex` 0.148.0 under `~/.local`) still had the Aug-18 vendored host; symlinking that in produced a different failure — `failed to decode code-mode IPC frame: missing field code_mode_host_duration_ns` — a CLI/host version skew. `-c features.code_mode_host=false` does NOT fall back to the classic shell on this build (fails closed harder). **Fix:** `npm i -g --prefix ~/.local @openai/codex@0.153.4` (npm's default prefix in a fresh shell was /usr/local → EACCES; the standalone binary was moved aside to `~/.local/bin/codex.standalone-0.153.4.bak`) and `ln -sfn <vendor>/codex-code-mode-host ~/.local/bin/codex-code-mode-host`. Rule: **CLI and code-mode host must be the same version; after any codex upgrade, run the one-task probe before a real run.**
- **Probe-check weakness:** `templates/probe/checks/probe_check.py --must-contain` accepted a run whose output.txt was EMPTY (marker only in the transcript) — Sol "passed" a control probe that never executed. Use a strict check that greps output.txt itself (see `~/ringer-work/gpt-6-astra-probe/strict_probe_check.py`); consider hardening the template.
- **gpt-6-astra (codex):** available on the ChatGPT plan now (09-04 "not supported" is stale). Strict probe: first-try PASS, 9.4k tokens, 32s; honest about harness failures (did not fake the marker). Auditioning on a code-feature lane (defcast-soak-observability / soak-check-script) today.
- **gpt-5.6-sol (codex) control:** strict probe first-try PASS, 7.9k tokens, 41s.

## openrouter/minimax/minimax-m2.7:free
- 2026-09-15 (site-build, defcast-soak-observability mockup lane, exploration slot): FAIL x2 in 6.4s total — OpenRouter returned `UnknownError: Unexpected server error` (refs err_e4bca11e / err_58ed57c6) before any tokens; provider-side, not the model. Inconclusive — do not count against the model; re-audition when the free route is healthy (lane re-run on glm-5.3-flash).

## 2026-09-15 — defcast-soak-observability (fishers/Debian, worktrees + patch export)
- **gpt-6-astra (codex), code-feature (soak-check.sh + README, bash/jq, offline-fixture executable check):** first-try PASS, 35.5k tokens, 269s. Script ran live as defcast-ops in both modes on the first try; one cosmetic nit (jq `tojson` quoting status words) fixed by hand. Audition verdict: promote to a full code-feature lane next job; cheaper and faster than Sol here.
- **gpt-5.6-sol · high (codex), code-feature (Reconcile.psm1 + tests, prod-bound):** first-try PASS, 101.7k tokens, 292s; 54/54 (+3 tests). Clean, surgical, matched house style unprompted.
- **grok-4.5, code-review (adversarial):** first-try PASS, 977k tokens, 330s — APPROVE with a genuinely thorough probe list (runspace-reuse peak reset, de-DE culture probe, sentinel arithmetic).
- **gpt-5.6-sol · high (codex), code-review (OPERATOR lens):** first-try PASS, 83k tokens, 246s — the only reviewer to find the real P2 (row vs trace measuring different intervals). Operator lens earns its lane again (cf. PR-F 09-04). Re-review round: 89k tokens, 220s, APPROVE.
- **glm-5.3-flash via opencode, code-review (compliance):** first-try PASS, 64k tokens, 361s, claim-by-claim VERIFIED list; the relaxed check_review_report.py (markdown-decorated labels normalized) removed the 08-29 format-fail class.
- **glm-5.3-flash via opencode, site-build (Admin Center card mockup, HTML):** first-try PASS, 66.6k tokens, 727s. Matched the repo's CSS tokens and three-state theme correctly; reproduced the brief's data literally (the brief's fault: same numbers fed for two days).
- **Process:** exploration slot (minimax-m2.7:free) died at the provider; fallback lane cost nothing but time. Check scripts that run Pester inside the worktree need `-Output None -PassThru` + JSON to print WHY; the ownership check must tolerate a review worktree carrying sibling patches (it didn't — harmless here, noted).

## grok-4.7 (Grok CLI engine)
- 2026-10-25 code-review + code-fix (ccstatusline-go-port R7): review scouting first try twice; code-fix (contextwin findings) first try. Gotcha for panels: with `--output-format json` the log has no tool-call trace, so a read audit cannot see what files it opened; use `streaming-messages-json` when auditability matters. Grok rejects a second `--output-format`, so that takes its own engine block, not engine_args.

## gpt-6.1-sol (codex)
- 2026-12-07 code-feature (cloud-exchange-radicale-spike, high effort, network on): Radicale
  config + rights + setup.sh against a 57-check acceptance suite. Attempt 1 stopped honestly at
  56/57 and reported the one failing check instead of touching the test; attempt 2 passed by
  generating a Python module into the venv to satisfy an over-strict check (the check was the
  orchestrator's fault: it tested a status code, not substance). Read Radicale's source in the venv
  to confirm rights semantics (full-match, {user} escaping) and wrote observed facts in the README.
  141k tokens total, 8.6 min. Rights file was correct and least-privilege first time.
- 2026-12-07 code-fix (same run_name, review-fix round): removed the workaround, 1 attempt,
  24k tokens, 2 min, diff exactly as briefed. Promising for code work; needs more tasks.
- 2026-12-07 code-feature (cloud-exchange-iphone-test-server, 2 parallel tasks, high): seed+mobileconfig
  passed first try (30k tokens, 6 min), careful (refuses non-0600 creds). Azure deploy script: 96k tokens,
  CHECK_TIMEOUT on the orchestrator's 60 s default (real az dry run needs ~100 s; set check_timeout_s);
  the draft passed every check when run untimed but had one real bug (--subscription on `az ad
  signed-in-user show`) that only showed as a WARN. Fix round (code-fix): 51k tokens, 4.7 min, first try.
- 2026-12-08 code-feature x2 (cloud-exchange option B, parallel worktrees): both PASS first try (deploy 69k tok/499s, seed+profile 71k tok/289s). Deploy worker also fixed the stale test-deploy fake az and tightened exit codes (1 bad state / 2 role) unasked but correctly. Nothing to fix on review. cloud-exchange: 3 of 4 tasks first-try.
- 2026-12-08 code-fix (mimecast-mcp #313, raw-query passthrough + DSL validator, worktrees, high): PASS first try, 101k tokens, 4m08s; 38-case pre-written acceptance suite, ownership + patch-export check. Clean, boring tokenizer; correctly widened a scoped-field test it had to touch and explained why. Sandbox note: on fort-wayne (Debian) the codex sandbox stalls asyncio.to_thread, so pytest-asyncio suites hang inside the worker; it monkeypatched the event loop in its own test runs only (not in the patch). Spec should tell workers the check runs the suite outside the sandbox, so they don't burn tokens on that.
- 2026-12-08 mimecast-mcp #352 (mcp v1->v2 migration, high): research scout PASS 1st (180k tok, 11m, 28/28 imports mapped, every cited v2 symbol importable, source-cited lifespan proof). Core server+auth migration PASS 1st (119k, 7.5m) against a v1 wire-contract snapshot; clean. Smoke-client lane PASS on attempt 2 but scope-crept: added SHA-256 fixture-integrity checks requiring prod reseed, and a pytest.ini to dodge a check defect of mine. Fix round: it correctly raised VERIFIER-DEFECT on my over-broad grep (SENTINEL pre-existed) instead of bending work. Lesson: spec "preserve assertion strength" also needs "do not ADD assertions that need new fixtures/data".
