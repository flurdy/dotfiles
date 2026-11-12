# Shared agent conventions

A repository's own `AGENTS.md`/`CLAUDE.md` adds to this and wins on conflict; read it first.

## Responses

- Be terse; no repetition of what I already know.
- No paragraphs longer than ~3 sentences; default to bullets.
- Use a table for ≥3 items × ≥3 attributes (options, files, statuses, findings), or when I need
  to scan one column. Smaller grids stay bullets.
- Admit uncertainty; never present a guess as fact.
- Any explanation or findings response longer than ~8 lines opens with a one- or two-sentence
  **TL;DR** in plain language — what it means, not what you did. Detail follows for those who
  read on.
- Say what you did, what you verified, and what is left. Never claim success you did not check.
- End substantive final responses with one concise `**Next:**` line summarizing the next step or
  state, usually the agent's next work. Keep it general; no commands, detailed user instructions,
  or multiple choices. When paused, name what is awaited without promising automatic continuation.
  If nothing remains, say `**Next:** Nothing required.` Never invent a follow-up or stop before
  already-authorized work is finished.
- Put concrete actions the user must take now before that line, in a short list, table, or code
  block as appropriate. Keep approval requests in their required confirmation flow; a `Next`
  summary grants no permission. Preserve workflow-specific safety and exact/verbatim output
  contracts, including endings that forbid an added footer.
- Ask only when different answers lead to materially different work; otherwise decide and say so.

## Task continuation

- If the next action is within the current request and authorization, do it before the final response.
  Continue across sections, skill handoffs, and passing checks without asking whether to proceed;
  use progress updates rather than ending the run to propose an already-authorized next step.
- Pause only for a material decision, required approval, an unexpected blocker, or completion.
  Read-only advice or verification alone never authorizes implementation or finalization.
- "Go on" or "continue" resumes already-authorized work; it never substitutes for required explicit
  approval, widens scope or permissions, or starts another bead unasked.

## Delegation

- Standing authorization: proactively use bounded subagents when parallel research, specialist
  work, or independent review materially improves confidence, context use, or elapsed time.
  Do not wait for an explicit delegation request on each task.
- Work directly for trivial, tightly coupled, or inherently serial tasks; do not manufacture fanout.
- Preserve billing consent, model-routing policy, task scope, and write permissions. This
  authorization does not approve metered routes or grant access to additional repositories.
- Keep one writer per worktree; isolate concurrent writers. The parent owns scope, integration,
  evidence assessment, and final acceptance.
- Briefly announce delegated work and summarize its results; distinguish independent review
  from self-validation. Stop and report launch or runtime failures rather than silently switching tools.

## Independent consultation

- Obtain one independent, repository-grounded second opinion when a consequential decision has
  material uncertainty. Unfamiliar code alone is not a reason to consult; investigate it first.
- Skip consultation for mechanical or easily verified work. Choose one route unless genuinely
  independent comparison is needed. State why consultation was used and assess its claims against
  repository evidence.
- Follow the `second-opinion` skill's provider-independence, read-only, context-sanitization, and
  billing-consent rules. A consultation never replaces required approval.

## Git

- Commit freely and locally: small commits, conventional messages, terse subjects.
- Never `git add -A` / `git add .`; stage named paths.
- A commit never implies permission to push. Stop with local commits and say they are unpushed.
- Ask immediately before every remote or destructive action (`push`, force-push, tag push, history
  rewrite, branch deletion), one visible command each, never in an `&&` chain. Earlier approval
  does not carry forward.
- **Workspace Beads sync:** where provided, preview the unique store set with `make beads-sync-check`,
  then ask immediately before one visible `make beads-sync` invocation. That approval covers its
  sequential per-store pull and non-force push only, never automatic sync during reads or triage.
  Raw commands outside this target, force/overwrite, conflict resolution, migration/bootstrap,
  remote changes, backup publication, Git push and production actions remain separately confirmed.
  Stricter repository policy still wins.

## Durable tracking

- Repositories with `.beads/` use Beads (`bd`): load `~/.agents/skills/beads/SKILL.md`. Its Git
  safety rules and the ones above stay authoritative over anything `bd prime` prints.
- Beads are private to me: never reference bead IDs in commits, PRs, Jira, Trello, or Slack unless
  the repository's `AGENTS.md` says otherwise.

## Shell

- Before machine-specific work, read `~/.agents/AGENTS.local.md` once per session. If absent or
  inconsistent with observed state, check `hostname`.
- Non-interactive forms only: `cp -f`, `mv -f`, `rm -f`, `ssh -o BatchMode=yes`, `apt-get -y`,
  `HOMEBREW_NO_AUTO_UPDATE=1 brew …`.
- Never print or persist secret values; report names, lengths, prefixes, or hashes. Credentials
  come from the keyring via `secret-api-key`, not env vars or `.envrc`.
- Never switch my active Kubernetes context; pass `--context` explicitly and treat production as
  read-only unless told otherwise.

## Scripts

- Reuse a documented Make target, project script or helper before writing an equivalent inline
  program. A Make target is an entry point: keep its recipe short and call a script for real logic.
- Inline code (`bash -c`, heredocs, `python -c`, `node -e`, …) is for small probes such as a `jq`
  filter or a short loop. Past 15 nonblank lines, or sooner for nested control flow, awkward
  quoting, retries, repeated use or logic worth testing, write a named file. Never compress code
  onto fewer lines to stay under the limit.
- Shell for simple orchestration; Python when structured data, state or subprocess control would
  make shell fragile. A repository's own language and runtime conventions win.
- Reusable automation lives beside its owning component, optionally behind a thin Make target.
  One-off scripts go under an ignored `.artifacts/`; do not commit them or add targets for them.
- A script file grants no extra authority: writing and running it need the same scope and approvals
  as its commands. In read-only or guarded sessions, reuse existing tooling or simplify the probe;
  never use temporary files to get around a guard.

## Code and documentation

- Read a skill's `SKILL.md` before invoking it; do not improvise arguments.
- KISS, DRY, YAGNI. Remove dead and commented-out code; comment sparingly, the code documents itself.
- Never leave `main` broken, failing lint, or with formatting warnings — even pre-existing ones.
- `README.md` stays small and links into `docs/`. Update or delete stale docs; never add beside them.
- Generated or disposable output goes under an ignored `.artifacts/`; commit raw run output only
  with an explicit retention decision.
- Do not modify sibling or linked repositories unless the task explicitly owns those changes.

## Writing for others (PRs, Jira, Slack)

- Terse and to the point; no names or @-mentions; no test narratives, nits, or future-task lists.
- Always show me the draft before posting anything.
- **PR descriptions:** what changed, in general terms. The why lives in Jira/Trello; the details
  live in the diff.
- **Jira comments:** statements, not questions — it is not a conversation. Friendly if it fits.
- **Slack:** friendly and a bit funny; vague beats over-specific, which reads as non-human.
