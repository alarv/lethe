# Changelog

Written by hand, not generated. The value of a change here is usually *why* it was made
and what failure it fixes, and no tool derives that from a diff.

Kept in the format of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions
follow [semver](https://semver.org/), with the caveat that 0.x means the tool surface may
still move.

The release workflow refuses to publish a version with no section here.

## [Unreleased]

### Added

- **A Dockerfile and `glama.json` for directory listings.** Glama builds a server from a
  Dockerfile before it can score it, and the awesome-list entry needs that score. The image
  builds the CLI in one stage and runs the MCP server from a production-only dependency
  tree; `glama.json` claims the listing for `alarv`.
- **A version tag now publishes to the official MCP Registry too.** The registry is the
  feed directories read, and publishing it by hand after npm invited the two versions to
  drift. The publish workflow authenticates with GitHub OIDC, verifies the pinned
  `mcp-publisher` binary with cosign, and publishes after npm succeeds.
- **The site is live at <https://alarv.github.io/lethe/>.** `.github/workflows/pages.yml`
  publishes `site/` on every change, so the canonical and Open Graph URLs are stable
  instead of a `SITE_URL` placeholder waiting for a manual deploy.
- **The agent eval runs on opencode too (`--agent=opencode`).** The Claude path needs API
  credit, and a credit failure is not a reason the mechanism cannot be checked. opencode has
  no automatic cross-session memory, so the harness accepts only `cold,lethe` there and says
  why; the free `opencode/deepseek-v4.1-flash-free` model validates a pair without a bill.
  The model is required on the command line and recorded in the summary, because a result
  is only meaningful for the agent version and model that produced it.
- **An end-to-end agent eval harness (`npm run eval:agent`).** The retrieval eval measures
  the layer under the turns/tokens claim; this runs the claim itself: a seed session that
  discovers something and a probe session in a fresh context that needs it, under the
  three launch conditions (`auto`, `lethe`, `both`) plus a `cold` harness check. Each run
  gets its own sandbox repo, `LETHE_HOME` and `CLAUDE_CONFIG_DIR`, so it cannot read the
  operator's memory or settings. The smoke scenario grades with a file assertion and a
  command exit, so both assertion paths a real scenario needs are exercised. The summary
  records the Claude Code version and model (`--model=`) because a run is only comparable
  to the same build. Mock-verified; a real-model run is not evidence until real scenarios
  exist, and `docs/evals.md` says so.
- **A test that the release manifests agree.** `package.json`, `server.json`,
  `.claude-plugin/plugin.json` and the marketplace each carry part of a release, and
  nothing checked that they agreed until a directory reviewer did.
- **The README and site show the plugin install route.** The plugin shipped in 0.4.1 but
  both install sections only offered `claude mcp add`, so the easier path was invisible.

### Fixed

- **The agent eval can no longer be solved by reading the host.** A `cold` probe grepped
  `/Users/.../lethe`, read `evals/agent/scenarios/staging-host/scenario.json` and an old
  `runs.jsonl`, and wrote the exact answer with no memory; the synthetic cold baseline was
  invalid. A scenario now declares `fact: "...{{random}}..."` and writes `{{FACT}}` in its
  prompts, checks and guards, so the answer exists only in memory for that pair. Each phase
  gets its own `HOME`; the seed's session data and shell home are deleted before the probe;
  `PWD`, `npm_*` and the other variables that name this project are stripped. A tool call
  that reads `/Users`, `/home`, `/root`, a bare `/` or `../..` voids and aborts the run.
  Re-run on opencode: `cold` 0%/12 turns, `lethe` 100%/9 turns on `staging-host`.
- **The agent eval tells the two credentials apart.** A `claude setup-token` token is an
  OAuth token for `CLAUDE_CODE_OAUTH_TOKEN`, not an API key; sent as `ANTHROPIC_API_KEY` it
  is rejected as `Invalid API key · Fix external API key`. The preflight accepts either,
  warns when both are set (the API key wins), and records which one supplied the run.
- **The agent eval stops before an unauthenticated run.** A fresh `CLAUDE_CONFIG_DIR` has no
  login, so the first real attempt failed 24 sessions with `exit 1` and no message. It now
  checks for `ANTHROPIC_API_KEY` up front and says to run `claude setup-token`.
- **`cold` actually ran without lethe.** Only `auto` got an empty MCP config; `cold` was
  handed the lethe server too, so the baseline could recall the seed's note and the first
  real run showed 2/3 cold scenarios solved. The MCP config and the mock's
  `LETHE_EVAL_MCP` now come from one `usesLethe(condition)`, and a `cold`/`auto` run that
  writes to `LETHE_HOME` is void. A cold run now fails as it must.
- **An errored agent-eval run can no longer look like a result.** Errors get their own
  column, the summary prints **VOID** and exits 1, and a credit or auth failure aborts the
  run after the session that hit it instead of repeating the same error for every remaining
  session; a subscription's 5-hour or weekly limit does the same. `--total-budget` stops an unattended run at a chosen spend. The failure message
  keeps the tail of stdout as well as stderr, because the CLI sometimes explains itself
  only on stdout. `--validate` checks every pair and its leak
  guard without a model, and a `harvested` pair must name its source in
  `harvestedFrom: { date, session }` — a synthetic pair cannot be relabelled as field data.
- **The smoke fixture no longer contains a password.** Its URL was
  `postgres://fixture:zq7Xk2@...`; lethe correctly refuses to record secrets, so the one
  condition that depends on `note` could never store it. The URL now has a user but no
  credential.
- **The eval harness no longer hands the answer to the agent.** Eval-only variables,
  including `LETHE_EVAL_ANSWER`, were set for every session, so a real probe could read its
  own answer out of the environment. They are now passed to the mock agent and to command
  checks only.
- **Two synthetic agent scenarios and a fresh-checkout probe.** `staging-host` and
  `api-base` vary only in wording, so they cannot be mistaken for a real distribution; they
  are marked `provenance: synthetic`. The probe now starts from a clean copy of the fixture
  and keeps only the memory stores, so a seed session that writes the fact into the repo
  cannot leak it into the probe.
- **The eval harness refuses a scenario that leaks its own answer.** A pair declares the
  literals the probe must not find in `repoMustNotContain`; if one is in the fixture or the
  probe prompt, the run stops before spending a model. The summary also breaks results down
  per scenario and reports total reported cost, because medians across a handful of pairs
  hide the one that always wins or always loses.
- **The smoke scenario can no longer be solved without memory.** Its answer was the only
  script in the fixture, so `cold` found it and the first real run measured nothing. The
  fixture now carries a connection string that appears nowhere in the sandbox repo, the
  prompt, or the agent's environment.
- **The Claude Code plugin manifests now validate.** `claude plugin validate` failed on
  both: `plugin.json` launched `@latest` (blocked by Anthropic's directory validation) and
  carried a `displayName` key the schema rejects; `marketplace.json` had a root
  `description` instead of `metadata.description`. The launcher now pins the release
  version, which means `plugin.json` must be bumped with every release; the new manifest
  test fails if the pin or the versions drift.

## [0.4.1] - 2026-11-12

### Added

- **Installable as a Claude Code plugin, and listable in the MCP Registry.**
  `.claude-plugin/` makes this repo its own marketplace (`/plugin marketplace add
  alarv/lethe`, then `/plugin install lethe@lethe`), running the same `npx -y
  @alarv/lethe@latest mcp` as the README. `package.json` gains `mcpName` and `server.json`
  describes the npm package for registry.modelcontextprotocol.io. The MCP server is
  declared inside `plugin.json` rather than a root `.mcp.json`, which would also load as a
  project server for anyone opening this repo.
- **`docs/claude-memory.md`: how lethe differs from Claude Code's built-in memory.** The
  question every Claude Code user asks first, and the README had no answer. It says where
  Claude's auto memory is better (no setup, always in context), where lethe differs
  (team-reviewed claims, forgetting, any MCP host), and that retrieval quality is not the
  claim. Shipped in the npm package.

## [0.4.0] - 2026-11-03

### Changed

- **A note names the recalled memories still waiting for confirm or correct.** The recall
  footer has asked for confirm since September and confirm stayed at 3 calls against ~63
  model recalls: at recall time nothing is known yet, and later nothing asks. A note is
  the call that reliably comes after the work, so its result now lists up to five ids
  recalled this session and not yet judged, once each. Logged as `nudged=`.
- **The session instructions name the mid-task moments to recall again.** 38 of the 51
  sessions that used lethe opened with a recall and only 9 recalled a second time; hosts
  that defer MCP tool schemas never show the recall description, so the instructions
  now say it: a new error, unfamiliar code, a config change or deploy.
- **Long recall queries no longer fill the result list with near-misses.** Coverage
  scales to a third of the query's terms above two, and a rare term counts as one extra
  term instead of admitting a memory alone. On 58 replayed real recalls, results at the
  8-hit cap fell from 51 to 30; eval precision 67% -> 78% with compact MRR unchanged.

### Added

- **`lethe metrics` shows whether those changes worked:** sessions that recalled more than
  once, sessions that noted before recalling, and confirms or corrections after a note
  nudge. Before this release (from 2026-10-02): 23%, 24%, and none.

## [0.3.3] - 2026-10-23

### Fixed

- **Telemetry no longer re-stamps an old day with the version that sent it.** Counter
  lines carry the version that wrote them, and summaries are grouped by day *and*
  version. Upgrading before the next flush used to attribute a day's use to a release
  that had not run yet, which made the by-version adoption split untrustworthy exactly
  around a release. Legacy pending lines still fold under the sending version.
- **A failed send no longer resends the version the collector accepted.** The flush
  kept the whole day when one payload failed; with two versions in a day that is a
  duplicate row, so it now keeps only the refused day+version.
- **`doctor` and `status` say when the published lethe is newer.** The install lines use
  `npx @latest`, but a global install, a pinned version, or a harness that keeps its
  server process can stay on an old release with no sign. The registry is asked at most
  once a day, cached in the lethe home, and the answer is also added to the session
  briefing on the next start. `LETHE_NO_UPDATE_CHECK=1` and `CI` turn it off.
- **The opencode plugin and `hook show` no longer pin one machine's checkout path.** The
  plugin defaulted to `/Users/a.arvanitidis/Projects/lethe/dist/cli.js`, so on every other
  machine spawn failed silently and the plugin did nothing. `hook show` printed whatever
  path it ran from, which for an npx or global install is a cache directory that stops
  updating. Both now honour `LETHE_CLI` and otherwise run
  `npx -y @alarv/lethe@latest hook prompt`, so the hook picks up a release with the next
  session. A dev checkout keeps its absolute path.

### Added

- **`lethe --version`.** There was no way to ask a machine which release it had without
  reading its package.json or running `doctor`.

## [0.3.2] - 2026-10-22

### Fixed

- **Admission and the index now stem the same way.** Admission stripped `ing`/`ed`/`es`/`s`
  by hand while FTS5 used porter, so a candidate ranked as a match could be rejected by
  the gate because `running` became `runn` on one side and `run` on the other. `stem()` is
  the Porter algorithm now, and a test checks it against real FTS5 vocabulary so the two
  cannot drift again.
- **Recall opens the index once.** Search and the document frequencies admission needs
  each opened, synced and closed the database, twice per recall. They share one connection
  now; the second open bought nothing.
- **`lethe log -f` no longer dies on rotation.** A rotation that removed or renamed the
  file between the stat and the read threw from the follow callback. The follower treats
  that as a reset and keeps watching.
- **The eval no longer calls a retrieval-only result "the thesis failing".** It prints a
  retrieval comparison and says plainly that this is the layer under the turns/tokens
  claim, not that claim. `docs/evals.md` carries the 24-task re-run, including the
  `recall` path that ships.

## [0.3.1] - 2026-10-16

### Fixed

- **Id prefixes can no longer delete the wrong memory.** `get`/`remove` need an
  exact id or a prefix of at least 4 characters, and an ambiguous prefix is an
  error instead of the first arbitrary hit — `lethe forget a` now says not
  found. `remove` deletes the actual file found by directory scan, not the
  reconstructed `id-slug(title)` path, so a retitled memory is really gone.
- **Project directories no longer collide.** `projectKey` is slug plus an 8-char
  hash of the path, so `/foo/bar` and `/foo-bar` get different episode stores;
  old directories are renamed/merged on read.
- **`confirm` corroborates again.** The tool calls `store.confirm` with the
  author identity instead of `touch`, so `confirmedBy` populates and promotion
  to pattern on two confirmers is reachable.
- **Admission checks tokens, not substrings.** `test` no longer matches
  `latest`; 2-char code tokens (`go`, `js`, `db`, `ai`, `os`) are kept; FTS
  MATCH is clamped to 50 terms.
- **Index sync no longer holds the write lock while reading files**, compares
  mtime with 1ms tolerance, and lets SQLite assign rowids instead of a manual
  `MAX(rowid)+1` counter.
- **`learn` contains cited files to the repo** (no absolutes, no `..` escapes),
  rejects any missing citation (not just all-missing), checks `quoted` for
  secrets/outward commands too, and clamps salience to [0,1].
- **Compaction is locked and journaled.** An exclusive `compact.lock` stops
  double-consolidate/double-promote across CLI + MCP servers; a
  `compact.journal.json` finishes cold-marking after a crash instead of writing
  a duplicate claim. Revisions inherit max strength, and `--deep` skips claims
  still cited in provenance.
- **Writes are cheaper.** Recall/hook reinforcement batches to one
  `dynamics.json` write per call, and the pressure check runs at most every 5
  minutes instead of a full parse on every note. Distiller output is capped at
  1MB.
- **Docs say what the code does.** Architecture names `node:sqlite` FTS5
  (porter, contentless) instead of `better-sqlite3 + sqlite-vec`, lists all six
  tools, and says telemetry is opt-out; the collector README and dashboard say
  opt-out too.
- **Evals repeat.** Each condition runs 5 times and reports the mean, per
  `docs/evals.md n>=5`. Requires Node `>=22.18` (early 22 needs
  `--experimental-sqlite` for `node:sqlite`).

## [0.3.0] - 2026-10-16

### Changed

- **Telemetry is now opt-out.** Lethe sends its anonymous daily counts unless you
  stop it — `lethe telemetry off`, `DO_NOT_TRACK=1`, or `LETHE_TELEMETRY=0`, all
  of which beat any earlier yes. `lethe init` says so once instead of asking
  permission. What is sent is unchanged (counts only, never queries or paths),
  and an explicit off is never overridden. With two or three users the opt-in
  default meant the public dashboard showed one machine; the promise it breaks
   is worth less than knowing whether the thing works for anyone else.

### Added

- **The telemetry collector serves a public dashboard.** `GET /` on the worker
  renders install-days, sessions, adoption, recalls, notes and claims kept from
  the opt-out daily counts, and `GET /v1/stats` returns those aggregates as JSON.
  Only sums grouped by day and version ever leave D1 — per-install rows stay in
  the database, and the dashboard makes no third-party requests. Same worker,
  no new service, so there was nothing new to keep private data out of. A row of
  health pills (adoption, recalling, answer rate, distiller, yield) grades the
  totals green, amber or red; the pills are graded server-side inside
  aggregate() and arrive in the stats payload, so the page renders them
  without running logic of its own.

## [0.2.4] - 2026-10-16

### Fixed

- **A fallback distiller was reported as the broken one.** `lethe compact` printed
  `distilling via opencode` and "consolidated with the host's model" even when opencode had
  failed on quota and `claude` did the work, and the server logged `compact done via=opencode`.
  The report now says which distiller answered and why the first did not, and the log's
  `via` names the one that answered. `doctor`'s hint no longer claims consolidation only uses
  the broken default.

## [0.2.3] - 2026-10-16

### Fixed

- **A broken default distiller stalled compaction while a working one sat unused.** opencode
  on an exhausted Copilot quota resolved first, failed every call, and `claude` behind it was
  never tried or even listed. Both CLIs are now candidates, and a candidate that fails or
  returns nothing hands the prompt to the next; the error reported is the first one's.

## [0.2.2] - 2026-10-16

### Changed

- **The `recall` description names what this project's memory holds**: how many distilled
  lessons there are, with three titles as examples. The session briefing barely changed how
  often the model recalled (18% of briefed sessions against 13%). A tool description is read
  when the model chooses a tool, not only at session start.

### Fixed

- **A multi-line distiller error broke the activity log.** opencode's output was written into
  the log as is, so its extra lines (`Error: ...`, `> build · <model>`) passed `--since`
  filters and were parsed as entries. `lethe metrics` printed its window as starting at `>`.
  Log lines are now flattened to one line, and metrics and harvest accept only lines that
  start with a timestamp, so older logs read correctly too.
- **Distiller failures named the banner, not the reason.** A week of `Payment Required: You
  have exceeded your monthly quota` was logged as `opencode exited 1: > build ·
  gpt-5.3-codex`. The error summary now prefers lines that say what went wrong.
- **A failing distiller looked healthy.** `doctor` reported the distiller as found, which it
  was, while every call to it failed. `doctor` now fails a `distilling` check after two
  failures in a row, giving the last reason, and `status` shows the streak.
- **A broken distiller still passed `doctor` with logging off.** The failure history above
  reads from the activity log, which is off by default, so a distiller that resolves but
  cannot distil -- an opencode account over quota, an expired login -- looked fine.
  `doctor` now asks the resolved distiller to distil four words and FAILs with its reason
  when it cannot; when a later candidate in the chain answers, it names the working one
  and says the broken default shadows it.
- **The prompt hook recalled on text no person typed.** Subagent hand-backs and task
  notifications arrive in the user's turn. In a week of real use they were 38 of 58 hook
  recalls, pushing memories into context for no question and counting as adoption. They
  are now skipped.

### Fixed

- **The distiller named a model the user might not have.** It defaulted to
  `github-copilot/claude-haiku-4.5` under opencode and `haiku` under claude, so a Copilot
  account out of quota, or a plan without that model, failed every compaction with
  `opencode exited 1`. The CLI is now run with its own default model unless `LETHE_MODEL`
  names one.

## [0.2.1] - 2026-10-02

### Fixed

- **`lethe <command> --help` ran the command.** No command looked for `--help`, so it was
  ignored like any unknown flag, and `lethe init --help` went ahead and initialised. `--help`
  and `-h` now print that command's usage and exit before anything runs.
- **`lethe init` said memory was empty in a project holding notes.** It counted only claims
  seeded by `learn`, so eight earned notes and no seeds printed "memory empty". It now
  counts everything stored and says how much of it was seeded.

## [0.2.0] - 2026-10-02

### Fixed

- **`lethe metrics` could report more cold episodes than episodes.** The cold count took
  every superseded memory, revised claims included, so the real store printed `episodes 25
  31 of them cold` — 23 consolidated episodes plus 8 revised claims. Cold now counts
  episodes only, the row reads `2 raw, 23 cold`, and superseded claims and patterns are
  reported beside the live count they are excluded from.
- **A distiller failure could log nothing but a colour code.** The error was built from
  stderr alone, escapes included, which logged `opencode exited 1: [0m`. ANSI sequences are
  now stripped, an empty stderr falls back to the tail of stdout, and a failure with no
  output at all says so.
- **The evidence gate rejected claims that kept the lesson.** It counted only paths,
  commands and flags, and required them verbatim, so a claim citing `output_schema.py` was
  rejected for dropping `casino_recomm/recomm_domain/schemas/output_schema.py`, and an FTS5
  claim keeping `contentless_delete=1` was rejected for not repeating a path the episode
  mentioned in passing. It now also counts settings, calls and code symbols, ignores case,
  whitespace and quoting, and accepts a filename for its full path. The prompt lists each
  episode's handles on a `keep:` line. All 5 claim rejections logged since 2026-09-23 pass on
  replay, and none of the 54 existing claims that the old gate accepted is rejected by the
  new one. Rejections now log what each source lost.
- **`note` stored leaked tool-call markup as the body.** In 9 real memories the model closed
  `body` with `</body>` and serialised `files`, `tags` and `salience` after it, so the memory
  was stored with no files or tags and with markup the evidence gate read as content. A tail
  made only of such markup is cut and its `files` and `tags` recovered.
- **`lethe metrics` attributed events to whichever session started last.** Sessions open
  side by side, such as subagents starting seconds apart, gave one start every event and
  counted the rest as never touching lethe. Log lines now carry `pid=` and events go to the
  server that wrote them. Older lines without one fall back to the old rule.
- **`lethe status` dated the server from the wrong line.** "server start" showed the latest
  `start` line, which is now usually a briefing, instead of the connection.
- **`lethe metrics` compared rejected claims against successful runs.** One run can keep two
  claims and reject five, so it printed "the distiller fails more than it succeeds" over a
  log where it had not. Claims kept and claims rejected are now counted against each other,
  and "distiller failures" counts only calls that yielded nothing: an error, or no reply or
  an unparseable one.

### Added

- **Every session starts briefed.** The server's MCP instructions now list this project's
  live claims and patterns, titles and ids only, within about 1.5 KB. Recall depended on
  the model choosing to call it, and measured it did in about a third of sessions; the
  briefing reaches every session with nothing to install. Each briefing is logged with
  the ids it listed. Verified with a real Claude Code session, which quoted it back
  without calling a tool.
- **Opt-in anonymous telemetry.** `lethe init` asks once. A yes sends one summary per
  completed day: counts, the version and the kind of host. Queries, memories, paths,
  names and ids are never sent. `lethe telemetry` shows the exact payload before
  anything goes, and `DO_NOT_TRACK=1` beats any setting. Counts are taken where log()
  is called, but do not need the log to be on. The collector, a Cloudflare Worker plus
  D1 in `telemetry/`, refuses anything that is not that exact shape. It runs at
  `https://lethe-telemetry.alarvfm.workers.dev`.
- **Colour in the CLI.** `doctor` verdicts are green, yellow or red. `status`, `metrics`,
  `ls`, `recall`, `telemetry` and `log` (including `log -f`, coloured by event) set labels,
  figures and warnings apart. Only on a terminal: piped output, `NO_COLOR` and `TERM=dumb`
  stay plain, and `FORCE_COLOR` forces it on.
- **The MCP server reports its real version** instead of a hardcoded `0.0.1`.
- **`lethe brief`** prints exactly what a session started in this directory is told.
- **`lethe log -f`** follows the activity log live across every session.
- **The MCP server sends `instructions`.** Claude Code puts them in the system prompt, so the
  model is told to recall before investigating even in a repo whose AGENTS.md does not
  mention lethe.

## [0.1.3] - 2026-09-29

### Fixed

- **A memory could rank on having ranked before.** Every recall added 0.1 strength to every
  hit it returned, and strength multiplies the ranking score, so whatever came back once
  ranked higher and came back again. Measured over two weeks of real use: the three
  strongest memories in one project had each been reinforced about once per recall, and one
  of them — about async suspension points — was in all 8 real recalls, including questions
  about GDPR and a Confluence template. With `confirm` never called, retrieval was the only
  source of strength, so the loop had nothing to check it. Recall now reinforces at 0.02,
  the same as the prompt hook, and ranking counts strength only up to 1; decay and eviction
  still see the full value. On a replay of those 8 recalls against a copy of the store, that
  memory appears in 3.

- **Recall always filled its limit.** There was no relevance floor anywhere: the MATCH is an
  OR of every term, so one shared word was a hit and every real recall returned exactly 8.
  Recall now applies the prompt hook's admission rule — two content terms, or one term rare
  in the store — to every hit but the first. Flooring the first too was measured and
  rejected: it dropped right answers on paraphrased questions (compact MRR 0.94 -> 0.78).
  As shipped: precision 42% -> 75%, MRR 0.94 -> 0.89. The frequencies come from the index,
  not from reading the store, so recall stays O(hits).

- **`lethe metrics` counted sessions nobody opened.** A compaction's distiller subprocess
  starts a server and logs a refusal; each one was counted as a session (25 of 141) and began
  a new one that swallowed the parent's following events. And any log line marked a session
  as having used lethe, including compaction's own housekeeping — reporting 63% adoption where
  the model had called lethe in 40%. Refusals are skipped now, only tool calls count as use,
  and the row is renamed "called a lethe tool" to say so. `forget` is logged, so it can be
  counted at all.

- **The prompt hook could be switched off by policy with no sign of it.** Under an organisation
  policy of `allowManagedHooksOnly`, Claude Code skips every hook a user registers, silently.
  On the machine lethe is dogfooded on, that is why the hook ran zero times in six weeks while
  working perfectly when invoked by hand. `lethe doctor` now reports it and names the setting;
  `lethe hook show` warns before printing a config that cannot run. lethe does not work around
  the policy — the fix is for an administrator to deploy the hook as a managed one.

### Changed

- **The eval can see noise.** hit@k and MRR only ask whether the answer appeared, so a
  result list padded with unrelated memories scored the same as a clean one. Added six
  no-answer tasks, precision and off-topic columns, and a `recall` mechanism for what the
  tool actually returns; existing rows are unchanged. See docs/evals.md.

## [0.1.2] - 2026-09-15

### Changed

- **`lethe eval candidates` harvests corrections too, because confirm never happens.**
  Harvest was built to pair a recall with a later `confirm`, and produced nothing: `confirm`
  has been called zero times across 111 sessions, measured twice. A harvester waiting on a
  signal that does not occur is not a slow pipeline, it is a broken one. `correct` does
  occur — 14 times in the same window — and for an eval that measures *retrieval* it is
  nearly as good: correcting a memory proves recall surfaced the one the session wanted. It
  says the content was wrong, not that the search was. Candidates now record `via`
  (`confirm` or `correct`) so review can weigh them, and a corrected pair is flagged as
  evidence of the probe rather than of the seed text.

  Note for anyone re-running this on old logs: no pair can be recovered from history. The
  `ids=` field harvest matches on was added to recall's log line after logging had already
  gone off, so no existing recall line carries it. Harvest works from here forward only.

- **`confirm` asks to be called now.** Its description said what it does ("Strengthens it so
  it survives decay") rather than when to call it, which docs/api-design.md warns against —
  compare `correct`, whose "this memory is now wrong" names a moment and which the model
  calls readily. The sharper cause was in recall's output: the branch that found nothing
  named its next tool and notes duly got written, while the branch that found something
  ended with no call to action at all. So recall now closes with a line pointing at confirm
  and correct with the ids in hand, and confirm's description names the moment instead of
  the mechanism. Whether this moves a number that has been zero twice is for the next
  measurement to say.

### Fixed

- **`lethe metrics` reported a dead log as if it were current.** The header read
  `since <first line>` and stopped there, so a log that had not been written for two weeks
  rendered as a live window: the same adoption rows, the same totals, no indication that
  every number in them had stopped moving. This is the failure log.ts was written to
  prevent, one level up — "nothing was recorded" and "nothing was written down" are
  different answers, and metrics was giving the first when the truth was the second.
  It is an easy one to fall for, because the numbers look plausible and nothing about them
  says when they are from. Found while measuring adoption on 2026-09-15 against a log whose
  last line was 2026-08-31, and very nearly reported as that day's usage.

  Metrics now carries `until` alongside `since` and prints the window as a range
  (`— 2026-08-24 to 2026-08-31`). When the last line is more than two days old it says how
  long the log has been silent, that the figures below end on that date, and how to fix it —
  `lethe init --debug`, then `lethe restart`, because a running server keeps the config it
  started with and turning logging on does not reach one.

## [0.1.1] - 2026-08-31

### Changed

- **`learn` is an MCP tool now, and the agent in your session does the reading.** 0.1.0
  shipped hand-written extractors, and the shape of the mistake was clear within a day: npm
  scripts, then a Makefile, then `pyproject.toml` and pytest keys, then uv and poetry and
  requirements files, then `Taskfile.yml`, then workflow `services:` blocks — with R, Go and
  Java queued behind them. That is a language matrix maintained inside a memory tool
  forever, reimplementing knowledge the model already has. All of it is deleted.

  A second design was tried in between and also thrown away: resolving a distiller
  (`opencode`, `claude`, Ollama, an API key) and pasting a selection of files into a prompt.
  It needed a second, blinder heuristic to choose which files to paste, sent repository
  contents somewhere they did not need to go, and used a weaker model than the one already
  running in the session. lethe does not need a model — it needs a client, and it already
  has one.

  So `learn` takes no arguments the first time and returns instructions; the agent reads the
  manifest, lockfile, task runner, CI config and CONTRIBUTING with its own file tools, then
  calls `learn` again with the facts. No ecosystem knowledge and no file-selection rule
  remain in lethe.

- **`lethe init` no longer seeds.** Seeding is the agent's work, so setup stays instant and
  headless and simply says what to ask for. `lethe learn` from the terminal now reports what
  has been seeded and how strong it still is, rather than doing the seeding itself.

- **`lethe learn --reset` drops every seeded claim**, leaving earned memories alone. Needed
  because a seed key is chosen by whoever produced the fact: claims seeded by 0.1.0's
  extractors used keys like `commands` and `runtime`, while an agent naturally writes
  `install` and `test`, so the same subject under a different key would sit beside the old
  one until decay removed it two months later rather than revising it.

### Added

- **A gate on what the agent may record**, since a nondeterministic producer needs a
  deterministic check — an instruction is a request, this is a check. A fact is rejected if
  it cites no file, cites files that do not exist, quotes a value that does not appear in
  the file it cited, names an outward-facing command (`npm publish`, `kubectl apply`,
  `terraform apply`, `git push`, `twine upload`, …), or cites anything credential-shaped
  (`.env`, `*.pem`, `id_rsa`, `credentials*`). The reason is returned to the agent, so a bad
  citation can be fixed and resubmitted instead of failing silently.

  The credentials rule is about what gets *written*, not what gets read: a claim body lands
  in `.lethe/memory/`, which may be committed, so a fact quoting a line of `.env` would copy
  a secret out of an ignored file into a tracked one.

  Kept from 0.1.0: seeds still enter weak (strength 0.6 against the usual 1.0), so decay
  culls the ones never recalled or confirmed in about two months and a wrong guess expires
  by itself. Idempotency is still a stable key per fact, so re-running revises the claim in
  place — keeping its id, strength and confirmations — rather than writing a copy beside it.

## [0.1.0] - 2026-08-31

### Added

- **`lethe learn`, and `lethe init` now seeds memory from the repository itself.** lethe
  used to help on day 30 and not on day 1. That is not merely a slow start: an empty store
  does not fail neutrally, it teaches the agent that `recall` does not pay. First session
  it returns nothing, second session nothing, and by the third the model has stopped
  asking. Adoption measured in lethe's own store is consistent with exactly that — 12% of
  sessions called `recall`, 18% called `note`.

  So setup now reads the repo and writes the "how to work here" facts as claims: the build,
  test and check commands with their script bodies verbatim, the runtime floor and which
  lockfile is authoritative, and what CI runs — including any `services:` block, which is
  the "tests need `docker compose up` first" lesson stated by the repo instead of learned
  at 14:31 on a Tuesday. Node, Makefile and Python layouts are all recognised. It needs no
  model, no network and no key, so unlike consolidation it cannot fail for want of one.

  What it deliberately does **not** do is walk `src/` and describe the architecture. That
  produces a stale mirror of the code — wrong after the first refactor, re-derivable by
  reading the file, and a retrieval problem besides, since `recall` returns eight hits and
  forty architecture summaries push out the one hard-won gotcha.

  Two things make it safe to seed a guess. Every fact must cite a file and every quoted
  value is checked against it mechanically, so an extractor that invents a command is
  rejected before it reaches the store — the same posture as the evidence gate on
  consolidation, and not a prompt instruction, because there is no prompt. And seeded
  claims enter **weak** (strength 0.6, against the usual 1.0): they were not earned, so
  ordinary decay culls the ones never recalled or confirmed in about two months, while one
  that proves useful is reinforced past the point of caring. Being wrong expires by itself.

  Re-runnable, and idempotent by construction. Each fact carries a stable key, so a second
  run revises the claim it wrote last time instead of writing a copy beside it, preserving
  its id, strength and confirmations. Idempotency deliberately does not come from the
  `.lethe/learned.json` watermark: that file is git-ignored while the claims may be
  committed, so a teammate's clone has the claims and no watermark, and a watermark-based
  check would seed a second copy of every one.

- **Progress on slow work** — a determinate bar where the fraction is knowable (reading a
  repo, writing claims) and a spinner with an elapsed clock where it is not. A single model
  call cannot report a percentage without inventing one, so `lethe compact` shows elapsed
  against the distiller's own 90s timeout instead: the number worth seeing is how close it
  is to giving up. `lethe doctor` no longer probes for a model in silence.

  All of it goes to **stderr**, never stdout — stdout is the MCP transport, where one stray
  byte corrupts the session, and it is also what `lethe status | grep` reads. Animation is
  suppressed outside a TTY and under CI, where `\r` produces a megabyte of redraws in a
  build log rather than a moving bar; each phase still prints once in that mode. The cursor
  is restored on exit, on a throw, and on SIGINT, which is re-raised so Ctrl+C still means
  Ctrl+C — an unrestored cursor outlives the process and leaves the user's shell needing
  `reset`. `LETHE_PROGRESS=0` or `=1` overrides the detection either way.

- **`lethe gc`** — what is in `~/.lethe`, how big each part is, and what is dead in it.
  `--dry-run` says what would go, `--dead` also removes directories whose project is gone,
  `--reindex` throws the index away (it rebuilds on the next recall, and is the escape
  hatch if a filesystem with coarse timestamps ever hides an edit from the mtime check).
- **`lethe init --debug` / `--no-debug`** to turn the log on and off, and a `home` row in
  `lethe doctor` reporting the directory's size, its live project count, and anything
  keyed to a path that has disappeared.
- **`lethe init` asks one question**: should this project's consolidated claims be
  committed, or git-ignored? Two options instead of four across three scope words, and
  both write to the same directory. `--share` and `--private` skip the question;
  `--global --share` sets the answer new projects start from, and is the only setting
  left (`~/.lethe/config.json`, `{ "share": bool }`, read by `init` alone).
- **`lethe doctor` prints both derived paths** — claims and episodes — instead of a scope
  and a list of config files that could contradict each other.

### Changed

- **Consolidation can revise an existing claim instead of writing a second one beside
  it.** It used to see only unconsolidated episodes, so a lesson learned in two sessions
  weeks apart was stored twice and nothing could ever notice. lethe's own store had the
  pair: "Compaction silently fails when the distiller is unavailable" and "All lethe.log
  errors are `distil failed: no model`" — one lesson, recorded 28 hours apart from
  different episodes, both live.

  Live claims are now listed for the distiller as `C1`, `C2`, … and a claim may carry a
  `supersedes:` line. Four rules keep it from becoming churn: a revision needs at least one
  new episode; the evidence gate applies to the claim being replaced as well, so revising
  cannot quietly drop its commands; a claim is replaced at most once per run; and patterns
  are never offered, being the promoted survivors. A replaced claim goes cold on the same
  terms as an episode — the file stays, so a bad revision is recoverable and the old
  wording remains a route to the new claim.

  Detecting duplicates lexically was not an option: `consolidate.ts` already records that
  measurement — 13 hand-labelled pairs, Jaccard 77%, TF-IDF cosine 85%, and unrelated pairs
  scoring *higher* than genuinely related ones. The judgement is semantic.

- **Scopes are gone. Where a memory goes is derived from what it is.** Claims and
  patterns are written to `<repo>/.lethe/memory/`, beside the code they describe;
  episodes to `~/.lethe/projects/<key>/`, never into a repository. Outside a git repo,
  claims fall back to the episode directory. Nothing to pass, nothing to configure.

  There were three scopes, and one word was being asked to answer two questions at once
  — *where do the bytes live* and *who can read them*. `local` and `personal` differed
  only in reach, which neither word said; the author could not reliably predict where his
  own tool would write. Worse, `team` asserted sharing that a `.gitignore` line could
  silently revoke, so the store could sit in a repo looking shared and be committed
  nowhere — which is what this repository was doing to its own nine claims.

  Renaming the three would have kept the defect. The two questions are now answered in
  two places that cannot disagree: the kind decides the path, and `.lethe/.gitignore`
  decides who reads it.

  Nothing needs migrating. Scope was never stored in a memory's frontmatter — it was
  always inferred from the directory — so existing files are read exactly as before, and
  claims already sitting in `~/.lethe` stay findable.
- **Claims live in the repository whether or not they are committed**, so changing your
  mind about sharing moves no files: it flips two lines in `.lethe/.gitignore`. The
  previous design put private claims in `~/.lethe` instead, which meant switching cost a
  file-by-file relocation and a chance to lose them.
- **`lethe doctor` no longer fails on git-ignored claims.** That state used to be a
  contradiction (`team` scope with the claims ignored); it is now simply what
  `lethe init --private` asks for. The one state left worth flagging is claims that are
  neither ignored nor committed — sharing is on and nobody ran `git add` — reported as a
  warning.
- **The ignore rules live in `<repo>/.lethe/.gitignore`, not your repository root.** A
  subdirectory `.gitignore` governs its own directory and wins over shallower patterns,
  so lethe no longer appends to — or has to parse — a file you own, and the entire
  install is one folder you can delete. It is written as a whitelist (`*` plus explicit
  exceptions) so an artifact a later version writes into `.lethe/` cannot reach a commit
  by accident; the old form was a blacklist in the root, which is how it came to be
  protecting a directory that never existed.

  Two `!memory/` lines are the whole sharing decision. `lethe init` toggles them in
  place, leaving any line you added by hand untouched, and reports `foreign` rather than
  overwriting a `.lethe/.gitignore` it did not write. A stale `.lethe/` rule left in your
  root by an older version is overridden by the nested file, so nothing breaks on
  upgrade; `lethe init` points at it so you can delete it.

  The file itself is always committed, even when the memories are not. Having private mode
  ignore it too leaves a perfectly clean `git status` and was briefly implemented that
  way; it is unsafe, because untracking an already-tracked file is a change other people
  receive. A teammate's `git pull` deletes their copy, the rules vanish from their working
  tree, and *their* private memories stop being ignored. A local checkout spanning the
  untracking commit does the same thing, which is how it was caught — in this repository,
  with eleven claims briefly unignored. One committed file saying "ignore everything here"
  is a fair price.
- **`lethe init` and `lethe where` always say where episodes live**, not just claims.
  Listing candidate locations implied a memory could be in any of them, which was never
  true: the kind decides.
- **The derived SQLite index changed shape** (schema 2 → 4): the `scope` column is gone,
  and each row now carries the path, mtime and size of the file behind it. Existing
  `index.db` files rebuild themselves on next use, as they do for any schema change — the
  markdown is the source of truth and the index holds nothing that is not in it.
- **Recall no longer reads the whole store.** It used to parse every memory in every
  project on every query, to hand the index a corpus to fingerprint — so the cost of a
  recall, and of a `note` (which invalidated that fingerprint and forced a full rebuild),
  scaled with everything you had ever written. Measured across 36 projects holding 36,000
  memories: **4.4 seconds per recall, 4.8 for a note followed by one.**

  The unit of change is now a file. Enumeration stats instead of reading; anything whose
  path, mtime and size are unchanged is skipped; only new or modified files are parsed and
  reindexed; anything no longer listed is deleted, which is also how the index prunes
  itself. Then only the hits are read off disk, plus the successors of any that were
  superseded — bounded by the number of results, not by the size of the store.

  Same corpus, same query: **373 ms warm, 574 ms after a note.** At 9,000 memories,
  53 ms. First build after upgrading is slower than the old rebuild (7.8 s at 36,000,
  two new indexes) but happens once per index file rather than once per note.

  mtime is trusted because every write goes through a temp file and a rename, which always
  moves it forward, and size is carried too so an edit inside the same millisecond is still
  seen. Ranking is untouched: the pool handed to bm25 and every multiplier the ranker
  applies are the same, so this is a pure cost change and an eval can still attribute
  anything else.
- **The log is off unless you ask for it.** `lethe init --debug` turns it on for this
  machine, `LETHE_DEBUG=1` for a single run. Appending forever to a file in someone's home
  directory is not a diagnostic — nothing rotated it, nothing capped it, and nobody asked
  for it. When it is on it now rotates at 512 KB and keeps one previous copy; `lethe log`
  and `lethe metrics` read across the rotation so a rename does not look like history
  being thrown away.

  Everything derived from the log — `lethe metrics`, and the activity rows in `status` and
  `doctor` — reports that logging is off rather than reporting zero notes and zero
  recalls. "Nothing happened" and "nothing was written down" are different answers, and
  only one of them is a problem worth sending someone to investigate.
- **`~/.lethe` is collected as compaction passes.** Project directories left behind by
  repositories that no longer exist were never removed: eighteen on the author's machine,
  ten of them `/private/var/folders/.../tmp-xxxx` leftovers from test runs. Directories
  holding **no** memories are now swept during `compact()`, which is already triggered by
  use, already off the latency path, and already the pass that decides what does not
  deserve to survive.

  Directories that still hold memories are never removed automatically, however dead their
  path looks. A source path missing today is as likely to be an unmounted volume, a moved
  checkout or another machine as a deleted repository, and losing memories to a filesystem
  inference is a far worse failure than keeping a stale folder. `lethe doctor` and
  `lethe gc` name them and stop.

### Removed

- **`--scope`, `LETHE_SCOPE`, and `<repo>/.lethe/config.json`.** A project's sharing
  decision is recorded in its `.lethe/.gitignore`, the file git actually reads, so a
  setting that duplicated it could only ever disagree with it. `lethe doctor` names any
  config file still setting `scope` rather than ignoring it in silence — that silence is
  the failure the setting itself used to cause.
- **The `scope` parameter on the `note` MCP tool.** Agents had to understand three words
  to write one memory, and got it wrong. Nothing chooses now.
- **Cross-project (`personal`) scope.** It was largely redundant with a retrieval feature
  that already shipped: recall tops up from neighbouring project stores at a discount, so
  something learned in one repo already surfaces in another. Claims already in
  `~/.lethe/memory/` are still read so they are not orphaned, and `lethe where` shows the
  directory while it has anything in it.

### Fixed

- **Rewriting a memory whose title changed left two files carrying the same id.** The
  filename embeds a slug of the title, so the rewrite landed on a new path and orphaned the
  old file — `store.all()` returned the id twice and retrieval surfaced whichever it liked,
  in practice the stale wording. Found the first time seeding revised a claim in place: the
  report said "revised", the file on disk said so too, and `lethe recall` kept returning the
  previous title. `Store.write` now sweeps siblings sharing the id, since the invariant
  belongs to the store — every writer that ever retitles a memory had this bug.

- **An id now resolves to the memory it currently means.** `store.get` returned the direct
  match, so an id whose memory had been superseded resolved to the cold copy — an agent
  that recalled a claim and then had it revised would `confirm` a dead memory, or `correct`
  it and fork the chain. It now walks supersession forward. `forget` deliberately does not:
  asked to delete a memory, deleting its replacement instead is the worst available reading
  of the request.
- **Retrieval follows a chain of supersessions, not one hop.** `rank` resolved a hit
  forward exactly once, which was enough while only episodes were ever superseded. Once a
  claim can be revised, an episode → claim → revised-claim chain landed on the cold middle
  and the episode's route to the live claim was dropped entirely — silently losing the
  pattern completion that consolidation depends on. Cycles terminate rather than hang.

- **`lethe init` no longer writes a `.gitignore` line for `.lethe/episodes/`.** That
  directory has never existed — episodes live in `~/.lethe/projects/<key>/` — so the line
  protected nothing while telling the reader, under the heading "private working memory,
  never shared", that their raw session notes were sitting in the repository waiting to
  be committed.
- **`store.all()` no longer returns every memory twice outside a git repository**, where
  claims and episodes share one directory. The paths are deduplicated before reading,
  which would otherwise have doubled every count in `lethe status` and the pressure
  calculation that triggers compaction.

## [0.0.2] — 2026-08-27

Documentation and CI. No behaviour changes.

### Changed

- **The README is written for people deciding whether to use lethe**, rather than for
  someone maintaining it. It now leads with the problem being solved, covers installing
  into Claude Code, opencode, Cursor, Windsurf, Zed and Codex CLI, and calls out the hook
  step — without which the tool mostly does not get called at all.
- `docs/architecture.md` documents the retrieval layering and records why embeddings were
  rejected, replacing the provider design that was never built.
- `docs/compact.md` documents model-directed grouping and the evidence gate, replacing the
  description of lexical clustering.

### Added

- **CI on every push and pull request**, across Node 22 and 24 — the supported floor plus
  one ahead, since `node:sqlite` is experimental and can move underneath us.
- The published tarball is now checked per commit rather than only at release, so an
  internal file entering the package fails immediately instead of shipping.

## [0.0.1] — 2026-08-27

First published version. Capture, retrieval, consolidation and forgetting all work
end to end; the thesis that consolidated memory beats raw session logs is **not yet
proven** — see [`docs/evals.md`](docs/evals.md).

### Added

- **Three memory kinds.** `episode` (what happened, raw, never shared), `claim` (what is
  true, distilled), `pattern` (how we do things here, promoted on repeated use or
  corroboration). Where a memory lives is decided by what it is, not by who asks.
- **Retrieval over an FTS5 index.** BM25 with inverse document frequency, length
  normalisation and stemming, replacing token-overlap scoring. The index stores ids and
  scores and never content, so it is small (4.1 MB per 10,000 memories) and deleting it is
  always a valid recovery. `node:sqlite` is loaded through a runtime feature check, so an
  older Node falls back to the simpler scorer rather than failing.
- **Pattern completion.** Consolidation marks source episodes cold rather than deleting
  them, and those traces stay searchable. A query phrased the way the original session was
  phrased reaches the claim it became — returned once, as the claim.
- **Model-directed consolidation.** Every unconsolidated episode goes to the distiller at
  once; it decides which are about the same problem and returns one claim per group. There
  is no similarity metric, because a measured one could not tell "same project" from "same
  problem".
- **An evidence gate.** A claim that consumes an episode must keep at least one of its
  retrievable strings — a command, a path, a flag, an assignment. Rejected claims leave
  their episodes live and searchable.
- **Forgetting.** Decay with reinforcement on access, and eviction under a capacity
  budget, cheapest loss first: superseded episodes, then unconsolidated ones, then claims.
  Patterns are never evicted, nor is any trace whose claim has gone.
- **Automatic recall.** A `UserPromptSubmit` hook runs recall before the model sees the
  turn (`lethe hook show`), with an opencode plugin for the same. Measured adoption
  without it was 10% across 79 sessions; strengthened tool descriptions and rules files
  both failed to move it.
- **`lethe metrics`.** Adoption, the recall-to-note balance, and what consolidation has
  actually produced. It says outright when the store is raw and recall is serving session
  transcripts.
- **Reconsolidation.** `correct` supersedes a memory that turned out to be wrong;
  `confirm` strengthens one that proved right.
- **Salience-weighted compaction trigger.** Pressure sums salience rather than counting
  episodes, so a few important notes consolidate sooner than many trivial ones, with a
  24-hour ceiling on how long anything stays raw. Both tunable via `LETHE_PRESSURE` and
  `LETHE_MAX_RAW_HOURS`.

### Known limitations

- **The eval reads as a draw, not a win.** Retrieval over claims scores MRR 0.94 against
  0.93 for the raw episodes they came from. At 18 synthetic tasks that difference is noise.
  What changed is that consolidation used to *lose* (0.86 vs 0.94); real dogfooded task
  pairs are the missing piece.
- **Consolidation mostly compresses rather than generalises.** In practice most claims
  come out one-to-one with their episode, because real notes are about different things.
  Whether "many episodes, one claim" happens at useful rates is unproven.
- **Consolidation needs a model.** MCP sampling is unimplemented by the hosts tested, so it
  falls back to an API key, Ollama, or an installed agent CLI. With none of those, nothing
  is consolidated and episodes stay raw — deliberately, since keeping one episode and
  discarding its siblings is not compression.
- **`team` scope is the least-tested path.** Sharing claims through a repository works but
  real multi-author merge behaviour is unproven.
- **No embeddings, by decision.** There is no embeddings endpoint to ask, and every route
  means running a large inference runtime locally or sending memories to a third party.
  The one place they would earn their cost is grouping episodes; see
  [`docs/architecture.md`](docs/architecture.md).

[Unreleased]: https://github.com/alarv/lethe/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/alarv/lethe/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/alarv/lethe/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/alarv/lethe/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/alarv/lethe/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/alarv/lethe/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/alarv/lethe/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/alarv/lethe/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/alarv/lethe/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/alarv/lethe/compare/v0.0.2...v0.1.0
[0.0.2]: https://github.com/alarv/lethe/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/alarv/lethe/releases/tag/v0.0.1
