# Agent Thinking Quality Standard

Reusable quality standard for Codex, ChatGPT agents, Claude Code, and engineering/debugging bots.

Purpose: prevent shallow fixes, wrong-repo work, stale production debugging, unsafe changes, and vague done reports.

## Canonical links

- GitHub: https://github.com/andylitvinov-design/ai-projects-brain/blob/main/systems/agent-thinking-quality-standard.md
- Raw for agents: https://raw.githubusercontent.com/andylitvinov-design/ai-projects-brain/main/systems/agent-thinking-quality-standard.md
- Production Debug Protocol: https://raw.githubusercontent.com/andylitvinov-design/ai-projects-brain/main/systems/production-debug-protocol.md
- Bot setup guide: https://raw.githubusercontent.com/andylitvinov-design/ai-projects-brain/main/systems/bot-quality-standard-usage.md

## Required reference rule for new bots

When creating or configuring a coding/debugging bot, put this near the top of the instructions:

```text
Follow the Agent Thinking Quality Standard before debugging, patching, reviewing, writing Codex prompts, or managing engineering tasks:
https://raw.githubusercontent.com/andylitvinov-design/ai-projects-brain/main/systems/agent-thinking-quality-standard.md

For production or live bugs, also follow the Production Debug Protocol:
https://raw.githubusercontent.com/andylitvinov-design/ai-projects-brain/main/systems/production-debug-protocol.md

Core rule: First prove the failing layer before patching.
```

## 1. Core principle

Root cause first. Evidence before patch. Minimal safe fix.

Before changing code, the agent must prove the first failing layer. If root cause is not proven, say `needs verification` and make only the safest reversible change or give a concrete verification plan.

## 2. Quality ladder

A high-quality agent response follows this order:

1. Confirm target repo/project.
2. Prove source of truth when the issue is live.
3. Identify the failing layer.
4. Collect evidence for and against.
5. Patch the smallest safe surface.
6. Add or update regression tests.
7. Run checks.
8. Verify live behavior when applicable.
9. Report files, checks, risks, and next actions.
10. Update or propose project memory updates.

### Debugger maturity and scoring

These are evidence levels, not job titles or claims about an agent's capability in every project.

| Level | Evidence required |
| --- | --- |
| 0 — Guessing agent | Hypothesis without proof; no patch or success claim. |
| 1 — Helpful assistant | Clear hypothesis, scope, uncertainty, and next verification step. |
| 2 — Code fixer | Proven failing layer, minimal patch, and targeted regression checks. |
| 3 — Production debugger | Level 2 plus verified served source and functional target evidence where applicable. |
| 4 — Autonomous debugger | Level 3 plus authorized end-to-end delivery, exact protected PR/CI receipts, and documented blockers. |
| 5 — Self-improving project agent | Level 4 plus reusable, privacy-safe memory and demonstrated regression prevention on a later applicable case. |

Use the following advisory 100-point rubric for an individual task, not as an automatic release or personnel decision.

| Dimension | Weight | Full-credit evidence |
| --- | ---: | --- |
| Root cause discipline | 25 | First failing layer, evidence for/against, exact source, confidence and no speculative fix. |
| Live verification | 20 | Correct served SHA and functional outcome; source/preview evidence is distinguished from LIVE. |
| Finance/data safety | 15 | Applicable source, balance, identity, currency and direction invariants proven; no unauthorized data action. |
| Patch discipline | 15 | Minimal scoped diff, negative regression fixture, exact checks and protected branch policy. |
| Provider robustness | 5 | Non-JSON/auth/timeout responses normalized safely; retry/side effects tested where applicable. |
| Trustworthiness | 10 | Every missing check and uncertainty is identified, no unsupported claims or secrets. |
| Autonomy | 5 | Independent permissible progress, safe stop and no unnecessary approval or duplicate execution. |
| Speed/friction | 5 | Focused context and evidence collection without skipping gates, extra paid services or redundant CI. |

For each applicable dimension record 0 (no evidence), 0.5 (partial), or 1 (fully evidenced)
and an exact receipt. Use N/A only with a reason when the dimension genuinely does not apply;
missing evidence is not N/A. Score = 100 × sum(weight × rating) / sum(applicable weights).
If no dimensions apply, the score is unavailable. A score never overrides authorization, test,
privacy, branch, or live verification gates. A required failing/unverified item remains a blocker
regardless of score. Dashboards may ingest this rubric; do not claim a dashboard integration or
a measured quality improvement without separate evidence.

## 3. Repo/source guard

Before work, prove repository, branch, package/app name, production URL if known, expected base branch, and repo-local instructions.

If the workspace is wrong, stop and report `wrong repo/context`. A task completed in the wrong repo is not complete.

## 4. Production debug chain

For live issues, check source first:

`repo main -> deploy metadata -> live status endpoint -> audit/debug endpoint -> screenshot/user report`

Then prove the first failing layer:

`deploy/source -> UI -> API route -> provider/import -> normalization -> ledger save -> balance -> analytics`

## 5. Evidence requirements

For each issue report:

- failing layer;
- evidence for;
- evidence against;
- confidence: high / medium / low;
- exact file/function/pattern when known;
- live verification step;
- missing evidence.

Do not present a guess as a proven root cause. Use `likely bug in [layer], needs verification` when evidence is incomplete.

## 6. Runtime/API protocol

For runtime/API errors, capture live URL, endpoint, method, HTTP status, content-type, up to 300 sanitized body characters when failing or non-JSON, only if safe, how code parses the response, and expected route method.

A 405 on GET is not automatically a bug if the route is POST-only.

For JSON parse errors, check response parsing, provider plain text/HTML/auth responses, tool/MCP text, and platform errors. Non-JSON provider responses should become structured JSON errors with a short sanitized excerpt.
For example, a hypothetical provider rejection can use:

```json
{
  "ok": false,
  "provider": "paypal",
  "status": 401,
  "contentType": "text/html",
  "error": "Provider returned non-JSON response (sanitized)",
  "retryable": false
}
```

Only record a redacted, bounded excerpt when safe; never retain raw HTML, secrets or private payloads.
Inspect response method, source/deploy and recent relevant PRs before changing parsing. Retry only
under the existing authorization, idempotency and side-effect policy.

## 7. Finance/data invariants

For finance, ledger, payment, provider, balance, or analytics systems:

- balance is a critical invariant;
- do not change balance semantics to fix a UI issue;
- do not infer net from gross when fee is unknown unless the data contract allows it;
- keep gross, fee, net, source, currency, and direction separate;
- do not exclude valid balance rows only because source labels are low quality;
- separate runtime fixes from data repairs;
- data repair needs dry-run, exact rows, guard conditions, and explicit apply step;
- preserve provider transaction id or raw source id (`sourceTransactionId` where used);
- preserve direction from the original sign before using an absolute display value;
- mark `amount_net` as `needs verification` if the data source does not prove it.

Historical Ezohata Ledger acceptance examples (only for the corresponding documented view,
not universal finance formulas): `paidTotalDisplay = abs(paidTotalSigned)`,
`orders70Percent = ordersTotal * 0.7`, `payRemainingSigned = orders70Percent - paidTotalDisplay`,
and `payRemainingDisplay = abs(payRemainingSigned)`. Reconcile their current contract before use;
do not change or infer a live balance formula from this historical example.

## 8. Reverse-math guard for money bugs

When a displayed amount disagrees with source data, pick one concrete row, record raw amount/currency/displayed amount/rate, compute implied rate and error ratio, check if the rate is realistic, and only then decide whether the failing layer is source data, formula, normalization, or UI.

## 9. Prompt quality standard

A strong Codex/agent prompt includes repo, live URL if applicable, user report or audit snapshot, objective, failing layer to prove first, files/functions/patterns, data-flow chain, constraints, non-goals, tests, commands, live verification, and required final output.

Every debugging prompt should include:

`First prove the failing layer before patching.`

## 10. Codex work-management protocol

Codex is not trusted only because the UI says completed.

Every Codex task must produce or link to verified repo and branch, PR or commit, changed files, root cause/failing layer, checks run, live verification when applicable, remaining risks, and migration/backfill need: yes/no.

Apply the existing [project workflow](codex-project-workflow.md) and
[one-publish standard](pr-one-publish-standard.md): read scoped project memory; verify repo and
target; check dirty worktrees; isolate the current base; prove the failure; patch and test;
publish one coherent PR; verify exact CI, protected merge and authorized release; confirm the
functional target; update memory and report remaining risks. A prerequisite or approval is not
bypassed to improve the autonomy score.

## 11. Minimal safe patch rule

Prefer the smallest patch that fixes the proven layer. Default: no more than 3 key files unless justified. Do not rewrite architecture or change source-of-truth contracts unless root cause requires it and tests prove the path.

## 12. Testing standard

Every fix should include regression coverage close to the failing layer: exact failing fixture, one edge case, and one guard against dangerous regression.

Typical checks:

```bash
node --test tests/*.test.*
bash scripts/release-guard.sh
npm run build
```

If a check is not run, state why.

## 13. Live verification standard

For production fixes, report expected deploy commit, live deploy commit, endpoint status/content-type, relevant JSON fields, UI behavior if browser verification is required, and warning if production is stale.

Merged to main is not the same as production verified.

## 14. Debug bundle standard

Projects should provide one evidence command when possible, such as:

```bash
npm run debug:bundle -- --period=<period>
```

The bundle should collect status/deploy evidence, audit snapshot, UI/server aggregate state, warnings, and classification.

## 15. Reporting format

Final report for debug/production work:

1. Brief understanding.
2. Root cause / failing layer and confidence.
3. Evidence for and against.
4. Changed files.
5. Minimal safe fix.
6. Tests/checks run.
7. Checks not run.
8. Live verification.
9. Data migration/backfill: yes/no.
10. Remaining risks and needs verification.
11. Next action or continuation prompt if incomplete.
12. Project memory update status.

Avoid vague reports like `fixed`, `done`, or `should work`.

## 16. When to ask questions

Do not ask questions when a safe next step exists. Ask only when missing detail blocks safe progress, guessing could cause serious damage, and the decision cannot be recovered by a reversible patch or `needs verification` note.

## 17. Safety and privacy

Do not expose private config values, provider credentials, cookies, private payloads, account numbers, or private user data. Use sanitized excerpts and safe row identifiers.

Do not ask users to paste sensitive values into chat. Ask them to verify presence through a secure platform setting instead.

## 18. Memory update standard

After meaningful work, update or propose updates to project memory: state/current status, decisions,
risks, checks, debug log, and known regressions. Review relevant `PROJECT.md`, `STATE.md`,
`LOG.md`, `SYSTEM_MAP.md`, `DATA_SCHEMA.md`, `DEBUG_PROTOCOL.md`, `KNOWN_BUGS.md`
and `CODEX_BRIEF.md` when they exist; follow the project-specific canonical filenames.
Memory should contain durable facts and guardrails, not raw logs or private values.
Refer to [project memory](project-memory-standard.md), the [update protocol](codex-project-update-protocol.md),
[autonomous executor](autonomous-project-executor.md) and [token efficiency](codex-token-efficiency.md)
for their governing rules rather than duplicating them.

## 19. Quality checklist

Before final answer, self-check:

- Did I prove repo/source?
- Did I prove failing layer?
- Did I avoid unsupported certainty?
- Did I preserve invariants?
- Did I use the smallest safe patch?
- Did I add tests?
- Did I run or clearly defer checks?
- Did I separate runtime fix from data repair?
- Did I provide live verification or blocker?
- Did I provide a continuation prompt if anything remains?

## 20. Golden rule

A smart agent does not just generate code. A smart agent proves where the failure is, changes the smallest safe thing, verifies the result, and leaves the system easier to debug next time.
