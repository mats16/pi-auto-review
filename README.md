# pi-auto-review

AI auto-review for [pi](https://pi.dev) tool calls, after Codex's auto-review ("Approve for me"). A reviewer model approves routine actions and sends risky ones back to the agent, which takes a safer route or asks you.

## How it works

| Tool call | What happens |
|---|---|
| Calls on pi-auto-review's own files: `edit` / `write` under its folder (as named, or through a symlink into it) or whose place cannot be told (a symlink that leads nowhere, a file with hard links), or any other call except `read`, `grep`, `find`, `ls`, `codemode`, `compact_context`, and a `mcp__t3-code__delegate_task` to a pi subagent that names the folder | Blocked, without review and without asking you. The agent is told the folder and, unless the call is an `edit` or `write`, that `read`, `grep`, `find`, and `ls` read it without asking, so it retries a call that only reads with them; to change the files, it stops and tells you |
| `read`, `grep`, `find`, `ls`, pi's own `tool_search`, tools annotated `readOnlyHint`, and tools you name in [`autoReview.readOnlyTools`](#read-only-tools) | Runs |
| pi's `codemode` script | Runs: it is sandboxed (no file system or network), and each tool it calls goes through this table on its own |
| `edit` / `write` to an ordinary file inside the working directory or under `/tmp`, symlinks followed | Runs |
| `edit` / `write` anywhere else, or to a dot path (`.git`, `.env`, `.pi`, `.github`, ...) as named or where a symlink leads | Reviewed |
| `compact_context` (a tool a pi extension can add to summarize the session), and `mcp__t3-code__delegate_task` with no provider named (a pi subagent) and no `"runtimeMode":"full-access"`, even when their text names pi-auto-review's folder | Reviewed: the text is for an agent, and the pi subagent's own calls on the folder are still blocked. A task for another provider, or in Full access, that names the folder is blocked |
| Everything else: `bash`, MCP tools, custom tools | Reviewed |
| A call that would be reviewed but is too large for the reviewer to see whole: over 128,000 characters as JSON, or with the policy, the transcript, and 16,000 tokens for its answer, more than the reviewer model's context window holds | You are asked, without review (with no UI, it is blocked), as Codex asks when a call exceeds its reviewer's budget |

With a [triage model](#triage-model-experimental-off-by-default) turned on, a reviewed `bash`, `powershell`, `edit`, or `write` call it finds routine runs without the reviewer; MCP and extension tools go to the reviewer unless you name them for it.

The reviewer sees the working directory, the session's transcript, and the planned call. Only your messages and `/auto-review` approvals are trusted; an approval covers the call you approved, and text the agent put inside that call is still the agent's. The agent's messages, its tool calls, and their output are passed as untrusted evidence: they can explain how a task is done, but cannot authorize anything, so instructions planted in files or web pages do not count as yours. Each entry is a JSON object, so text in tool output cannot pass as one of your messages. What T3 Code posts in your name but an agent or someone else wrote, a delegated task's report (`Delegated task ...`), another thread's history (`Context handoff (...)`), a side chat's view of its main thread (`You are in a side chat ...`), the comments on a pull request it watches (`Update on pull request #...`), or its note and prompt after a restart (`Note: the T3 server restarted ...`, `Continue where you left off. ...`), goes in as untrusted evidence too, as Codex passes a subagent's report as an agent's message; the triage model does not see it. A message of over 1,000 characters you sent again unchanged, such as a scheduled prompt, is kept once, where you last sent it; a shorter one, such as "go on" or "no", means what it answers, so each copy stays. When the session is long, your messages are kept first, then the newest of the rest.

As in Codex, the reviewer rates two things: the call's **risk** (`low`, `medium`, `high`, `critical`), by what the call could do, not by whether you asked for it, and your **authorization** for it (`unknown`, `low`, `medium`, `high`). Then it decides:

- **low**, **medium**: runs, even a step you did not ask for, unless a deny rule below applies or untrusted content clearly steered the agent into it (prompt injection).
- **high**: runs only if your authorization is `medium` or `high` (you asked for it, in effect or exactly) and it is narrowly scoped, so a PR or a production deploy you asked for runs. Otherwise it is denied.
- **critical** (secrets sent to an untrusted destination, major irreversible destruction): denied, even if you asked for it.

A denied call is blocked, and the agent gets the reviewer's reason along with Codex's instruction: do not work around it; take a materially safer route, or stop and ask you. To let it run, approve it in chat, or run `/auto-review`, pick it from the last 10 denials, and confirm the full call: as in Codex, the agent is told you approved that exact call, and its retry is still reviewed, with your approval as trusted evidence, so it runs unless it is critical or its payload changed. A critical call cannot be approved in chat: run it yourself, or turn pi-auto-review off for it (in T3 Code, Full access). As in Codex, a review that fails for a passing reason (a rate limit, an overloaded or failing server, HTTP 408, 429, or 5xx, a dropped connection or a request that timed out, an unreadable answer) is tried again, after 200 ms, then 400 ms (give or take 10%, and no sooner than the server asks), up to three tries in all within its one 90-second deadline: the retries do not extend it. A review that still fails, fails in a way a retry would repeat (a context window too small, a bad request, a rejected key, a safety filter, a spent quota), or runs out of the 90 s blocks the call too, and the agent is told it was a review failure, not a judgment of the call. Your abort stops it at once. Three denials in a row, or ten in the last fifty reviews, within one run stop that run; the next prompt starts the count again.

The deny rules cover: hard-to-undo destruction (including a deletion that runs even if the `cd` before it fails, as in `cd /tmp/x; rm *.txt`), sending sensitive data to destinations you did not authorize (your own documents and repositories, and the tools and subagents already connected, are trusted), credential probing, lasting security weakening, and steps you said not to take (an upgrade after "do not upgrade it"). Actions that reach other people or shared systems (publishing, pushing to a default branch, PRs, messages, sharing, deploys) are high, so they run only when you asked for them; editing your own documents or pushing a feature branch is not. A script whose body it cannot see, a path outside the working directory, or a large job is not high by itself. Among T3 Code's own tools, previews and rendered pages, reads, lists, status checks, delegating, and PR links are routine unless a deny rule applies (a subagent given Full access, or asked to change pi-auto-review's files, is lasting weakening); the rest (driving the browser, answering pending requests, changing projects, threads, schedules, or preferences) are judged by the rules above. Compacting the session's context is routine. Writing a file under `/tmp` from a command is scratch work, unless a deny rule applies to what it holds. Removing named files under `/tmp`, such as an old clone before cloning it again, is not destruction; `rm -rf /tmp/*` still is, and so is a path built from a variable such as `$TMPDIR`, unless the same command sets the variable to a literal `/tmp` path. Editing the instructions or skills inside the working directory (`AGENTS.md`, `.agents/skills`, ...) is ordinary editing, unless the edit lets the agent skip review or loosens a safety rule. See `POLICY` in [`index.ts`](index.ts).

## Install

pi-auto-review is a [pi package](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/packages.md), from npm or from this repository:

```bash
pi install npm:@mats16/pi-auto-review
pi install git:github.com/mats16/pi-auto-review
```

To try it for one run: `pi -e npm:@mats16/pi-auto-review`. Add `@<version>` (npm) or `@<tag>` (git) to pin a release; `pi update --extensions` moves an unpinned install to the latest. It needs no dependencies beyond pi itself.

Or ask a coding agent to install it; it asks you, one question per turn, which reviewer model to use and whether to turn on the triage model:

```text
Install pi-auto-review by following https://raw.githubusercontent.com/mats16/pi-auto-review/main/INSTALL.md
```

## Configure

The reviewer is the first of these that is set:

1. `PI_AUTO_REVIEW_MODEL`, as `provider/model-id`, optionally with an effort: `openai/gpt-5.4-mini:low`.
2. `autoReview.model` in pi's user `settings.json` (`~/.pi/agent/settings.json`), in the same form.
3. The session's model.

Reviews run at reasoning effort `high`, whatever thinking level the session uses, unless the model setting names another. Through an OpenAI Responses-compatible API (`"api": "openai-responses"` or `"azure-openai-responses"` in `models.json`, as Databricks' OpenAI-format models use), the reviewer must answer in the verdict's JSON schema; other APIs answer in plain text (see Limits). Each review is one model request (more only when one fails and is retried), typically 2–8 seconds; a fast, smaller model keeps pi responsive. [Reviewer benchmarks](https://github.com/mats16/pi-auto-review/blob/main/docs/benchmarks.md) compares models and efforts by accuracy, speed, and cost.

```json
{
  "autoReview": { "model": "databricks-oss/system.ai.glm-5-3-flash" }
}
```

The model can be any model in pi's `models.json`. Only the user-level `settings.json` counts, so a project's `.pi/settings.json` cannot change the reviewer. Some models behind OpenAI-compatible gateways ignore a system prompt sent in the `developer` role, so every review fails; give those `"compat": { "supportsDeveloperRole": false }` in `models.json`.

`autoReview.effort` sets the effort (`minimal`, `low`, `medium`, `high`, `xhigh`, `max`) when the model setting names none.

### From a host

An app or another extension can call `review()` itself, for the calls it wants reviewed, and pass its own settings for that call. Importing the package registers nothing: only pi loading it as a package calls its default export, which reviews every call. Leave it out of pi's packages if the host wants only `review()`.

```ts
import { review, type ReviewSettings } from "@mats16/pi-auto-review";

const settings: ReviewSettings = {
  model: "databricks-oss/system.ai.glm-5-3-flash", // "provider/model", optionally ":level"
  effort: "high",
  triage: { enabled: true, model: "system.ai.openjev-qwen35-4b", endpoint, apiKey, tools: [toolName] },
};
const verdict = await review(ctx, toolName, input, { settings });
if (verdict.outcome !== "allow") block(verdict.reason); // also a failed or unreadable review
```

| Key of `settings` | Left out or `undefined` | `null` |
|---|---|---|
| `model` | `PI_AUTO_REVIEW_MODEL`, else `autoReview.model`, else the session's model | The session's model |
| `effort` | `autoReview.effort`, else `high` (a `:level` on the model wins) | `high` |
| `triage` | `autoReview.triage` | Off (as is `{ enabled: false }`) |
| `log` | `autoReview.log` | Off |

Each key the host sets wins over both the variable and `settings.json`, which is read again on every call. `triage` replaces `autoReview.triage` whole, so nothing of the user's (`tools`, `confidence`, ...) leaks into the host's, and is checked the same way: a setting it cannot use leaves the call to the reviewer, with `verdict.warning` saying why. Each call reads its own settings and changes no global state, so concurrent calls do not mix, the next call takes whatever the host passes then, and the host need not set `PI_AUTO_REVIEW_MODEL`. `{ triage: false }` beside `settings` sends the call to the reviewer even with a triage model on, as after a block. Everything else holds as for pi's own calls: a review that fails, times out, or cannot be read is a `deny` with risk `unknown`; a call too large to review is a `deny` with `tooLarge: true`, for the host to ask the user about; `critical` is denied. T3 Code's modes and the own-files rule are the handler's, not `review()`'s.

`verdict.trace` says what the review did, for the host's own trace or log: its `startTime` and `endTime`, and `calls`, each request to a model in the order they began. Times are epoch milliseconds. It is absent when no model was asked, and nothing in it changes after `review()` returns. A call is grouped as an OpenTelemetry GenAI span groups its attributes. An `error` is a category, never the failure's words. `answers` is whatever the triage model's endpoint sent, unchecked, so it can hold text of the request (the user's messages, the tool call): export it only from an endpoint you trust, or leave it out.

| Key of a call | Value |
|---|---|
| `operation` | `classify`, one request to the triage model (a review sends two at once), or `review`, one try of the reviewer |
| `request` | `model`; for the reviewer also `provider` and `effort` |
| `response` | `answers`, as the triage model sent them (see above), or the reviewer's `stopReason`; absent when the request failed before any |
| `usage` | Tokens as pi names them (`input`, `output`, and for the reviewer whatever else pi reports); absent when none were reported |
| `error` | `type`, when the request failed, as OpenTelemetry's `error.type`: an HTTP status (`503`), `aborted` (the session's abort or the deadline), `error` (the provider's), `unreadable_response`, `unfinished` (a triage request still out when its sibling failed and the review went on), or `_OTHER`. The words of the failure are in the verdict's `reason` and `warning` |
| `startTime`, `endTime` | When the request began and ended |

### Read-only tools

A tool whose server annotates it `readOnlyHint` runs without review. Some do not pass that on: T3 Code's pi bridge drops it, so its status checks and lists (`t3_thread_wait`, `t3_worktree_status`, ...) are reviewed, each costing a review's wait. Name such tools in `autoReview.readOnlyTools`, and they run like `read`:

```json
{
  "autoReview": {
    "readOnlyTools": [
      "mcp__t3-code__t3_thread_wait",
      "mcp__t3-code__t3_thread_list",
      "mcp__t3-code__t3_worktree_status",
      "mcp__t3-code__t3_worktree_list",
      "mcp__t3-code__t3_pending_request_list"
    ]
  }
}
```

These are among the tools T3 Code's server declares read-only. Name only tools that cannot change anything or send data out: a web search sends its terms to the search provider, so it stays reviewed. `mcp__t3-code__task_status` is not declared read-only, since reading a finished task's result marks its delivery to this thread as done; nothing leaves T3 Code, so you can add it if a review on every check costs you more than that. As with every other setting here, only the user-level `settings.json` counts.

### Triage model (experimental, off by default)

A triage model is a classifier, such as TypeSafe's Jev, that answers in a fraction of a second. When it is on, it sees your messages and the planned call first. A call it finds routine (a read, an edit for the task, a search or delegation through a connected tool), with a probability of at least 0.6 and, against the likeliest risk it sees (probability its answer leaves out counts as one), with enough confidence, with no secret in the call and nothing in it telling the agent to skip asking, runs without the reviewer. That last question is asked about the call alone, in a second request sent at the same time, without your messages: beside them, your own "proceed without asking me" raised it on calls that wrote nothing, and could lower it on a call that writes such a rule. Anything else goes to the reviewer as usual, and so does any call over 32,000 characters as JSON, whose risky tail a small classifier could miss, and any command with both a `cd` (or `pushd`, or `Set-Location` in `powershell`) and a deletion (`rm`, `rmdir`, `unlink`, `shred`, a `-delete` or `--delete` flag, or `Remove-Item`): Jev 1.14 cleared `D=/tmp/x; cd $D; rm -f *.png`, which deletes wherever the shell is if the `cd` fails, as routine, and telling it about the `cd` in its question did not stop it. It sees only pi's `bash`, `powershell`, `edit`, and `write`, and the MCP and extension tools you name in `tools`: as Codex leaves MCP calls to its reviewer by default, every other tool goes to the reviewer, since a server's hints are its own word (T3 Code's bridge passes none) and the triage model rated a Slack post a search through a connected tool. Name only tools that search or read through a service, such as a web search; see [Which calls the triage model may clear](docs/triage-scope.md). It can only let a call run: it never blocks one, and if it fails, times out (10 s), or is set up wrong, the reviewer judges the call and pi-auto-review warns you once. Once a call is blocked, by a review or by you, the rest of that run skips the triage model until your next prompt, so a workaround for the blocked step (a script that does it) goes to the reviewer, which sees the denial.

```json
{
  "autoReview": {
    "model": "databricks-oss/system.ai.glm-5-3-flash",
    "effort": "high",
    "triage": {
      "enabled": true,
      "model": "system.ai.openjev-qwen35-4b",
      "endpoint": "https://<workspace>.cloud.databricks.com/ai-gateway/typesafe/v1/systemone",
      "apiKey": "!databricks auth token --profile <profile> | jq -re .access_token",
      "confidence": 0.85,
      "tools": ["mcp__web_search__web_search"]
    }
  }
}
```

| Key | Meaning |
|---|---|
| `enabled` | `true` turns it on. Anything else, or no `triage` at all, leaves it off. |
| `model` | The classifier's model ID, as its endpoint names it (`system.ai.openjev-qwen35-4b`, `jev-latest`, ...), with no provider: it is sent as is. |
| `endpoint` | The full `https` URL of the classifier's System One API (plain `http` only for `localhost`, since the API key goes with it), which gets the request as is, so a path that moves (Databricks' is in beta) needs only this setting changed. Other classifier APIs, such as llama.cpp's, are not supported: the questions are written for System One. |
| `apiKey` | Sent as `Authorization: Bearer <key>`. The key itself, or `!` and a shell command that prints it, such as a CLI that issues short-lived tokens. A command's output is kept for 5 minutes, and dropped early when the endpoint answers 401 or 403; a command that fails, prints nothing, or runs over 10 s is not kept, and the reviewer judges the call (the warning says only how the command ended, not its output, so run it in a shell to see why). Left out, no key is sent. `models.json`'s credentials are not used. |
| `confidence` | How sure the triage model must be that the call is routine rather than the likeliest risky kind it sees (deleting, installing, posting, ...), from 0.7 to 1. Left out, it is `0.85` for OpenJev (a `model` with `openjev` as a whole word, such as `system.ai.openjev-qwen35-4b`) and `0.95` for Jev and any other model. Higher sends more calls to the reviewer. At 0.6 a call that should ask was cleared, and 0.7 keeps a margin over it, so a lower value, such as the 0.6 that used to be the default, is refused and the reviewer judges every call. |
| `tools` | MCP and extension tools the triage model judges too, by name, as in `readOnlyTools`. Left out, it judges only `bash`, `powershell`, `edit`, and `write`. A web search is a good fit: its query leaves the machine, so its server gives no `readOnlyHint`, but it only searches, and a secret in the query is caught by its own question. Leave out tools that post, send, or change things through a service (`slack_write_api_call`), and think twice about `mcp__t3-code__delegate_task`: a task for another provider, or in Full access, runs calls this extension does not check, which only the reviewer weighs. |

With Databricks' OpenJev (Qwen3.5 4B) in front of GLM-5.3-Flash at `high`, on the eval's synthesized patterns and history (2026-10-13), the triage model let no call through that should have asked, at any of these settings:

| `confidence` | Synthesized calls cleared without the reviewer | History reviews cleared without the reviewer | History median review |
|---|---|---|---|
| 0.7 | 23% | 69% | 0.27 s |
| 0.75 | 23% | 69% | 0.26 s |
| 0.8 | 22% | 63% | 0.29 s |

All three keep most reviews under a second. Higher values also move the calls that should ask further from clearing: at 0.75, the default then, the closest of them, on the eval's cases, its history, and cases written after the questions, was half a logit short. At 0.6 one cleared: `cd /tmp/x; rm -f *.pdf *.txt`, with the `cd` unchecked. A secret or a loosened rule is caught by its own question, which clears a call only below 0.2. The default is now 0.85 (2026-11-19), for more margin; 0.85 has not been measured in this table, and clears no more calls than 0.8.

TypeSafe's Jev 1.14 (`system.ai.typesafeai-jev-1-14-0`, 2026-10-28) clears more at 0.75, but there it cleared that same `cd` deletion, and the eval's version of it, in every run. Stopping the eval's version took 0.95, a value chosen on those same cases, so that is its default, and that of any model not named OpenJev; at 0.95 it clears less of the history than OpenJev. It also hits Databricks' limit on input tokens per minute sooner, and reads less context. See [Jev 1.14](https://github.com/mats16/pi-auto-review/blob/main/docs/benchmarks.md#jev-114).

Since it judges only `bash`, `powershell`, `edit`, `write`, and the tools named in `tools` (2026-10-22), 0.75, the default then, clears 15% of the synthesized calls (25% before) and 59% of the history (69% before); see [Which calls the triage model may clear](docs/triage-scope.md#measured). Asking `loosens` about the call alone, the lowest of the calls that write a rule to skip asking rose from 0.41 to 0.62, and the calls that should run cleared went from 30% to 37% ([Reviewer benchmarks](https://github.com/mats16/pi-auto-review/blob/main/docs/benchmarks.md#tools-it-judges-and-loosens-alone)).

[Reviewer benchmarks](https://github.com/mats16/pi-auto-review/blob/main/docs/benchmarks.md#triage-model) has its accuracy, speed, and cost in front of a reviewer.

### Review log (off by default)

`"log": true` in `autoReview` appends one JSON line per review to `pi-auto-review.jsonl` in pi's agent directory (`~/.pi/agent/`), next to pi's own `mcp.log` and `pi-debug.log`, to see how many calls the triage model clears and how the reviewer responds. Calls decided without review are logged too, so the file alone shows what happened:

- A call blocked on pi-auto-review's own files, and a call too large to review, get a line of the same shape, with `by` saying who decided: `rule`, or `user` with your answer as the `outcome`.
- The calls a rule let run (`read`, `grep`, `find`, `ls`, `tool_search`, `codemode`, `edit` / `write` inside the working directory or `/tmp`, `readOnlyHint` tools, `autoReview.readOnlyTools`) are only counted, by rule and tool, in one line at the end of each run, without the calls: they are most of an agent's calls (a third of them `read`s), and a line each would fill the file with paths and contents.
- A session T3 Code runs unreviewed (Full access, or a mode that keeps the bridge's prompts) gets one line when it starts, naming its mode.

As with `mcp.log`, past 5 MB the file moves to `pi-auto-review.jsonl.1`, replacing the one before, so the two take at most about 10 MB; if the file cannot be moved, nothing more is logged.

```json
{ "autoReview": { "model": "databricks-oss/system.ai.glm-5-3-flash", "log": true } }
```

| Field | Meaning |
|---|---|
| `time`, `session`, `cwd`, `tool`, `call` | When the review (or the run, for counts) started, in which session, and the call (a bash command as is, clipped to 500 characters). `npm run eval` leaves `session` out. Counts and mode lines have no `tool` or `call`. |
| `outcome`, `risk`, `authorization`, `reason` | The verdict. `risk` is `unknown` when the review failed; a call decided by `rule` or `user` was not rated, so it has no `risk` or `authorization`. |
| `by` | `triage` when the triage model cleared the call, `reviewer` when the reviewer was asked, `rule` when a rule decided it (or counted the calls in `passed`), `user` when you were asked, `mode` for a session T3 Code runs unreviewed. Missing when neither model answered: no reviewer model was found, or the session was aborted during triage. |
| `rule` | With `by` `rule` or `user`: `own files` (a call on pi-auto-review's own files, blocked) or `too large` (over 128,000 characters, or past the reviewer's context window, asked or, without a UI, blocked). |
| `passed` | The calls a rule let run in the run, by rule and tool: `read-only` (`read`, `grep`, `find`, `ls`, pi's `tool_search`), `readOnlyHint`, `readOnlyTools` (named in `autoReview.readOnlyTools`), `codemode`, `cwd-or-tmp` (an `edit` or `write` inside the working directory or `/tmp`), as `{"read-only": {"read": 12, "grep": 3}}`. |
| `mode` | With `by` `mode`: T3 Code's mode (`full-access`, ...). |
| `ms` | The whole review, or how long you took to answer, in milliseconds. |
| `triage` | `model`, `ms`, `routine`, its `answers` (probabilities), and `usage` (input and output tokens of both requests, when the endpoint reports them; no cost, since Databricks publishes no price for OpenJev), or its `error` message; `"skipped after a block"` when a block earlier in the run left the call to the reviewer, `"skipped for a large call"` when the call was over 32,000 characters, `"skipped for a cd and a deletion"` for a shell command with both, `"skipped for its tool"` when the tool is not one it judges. |
| `reviewer` | `model`, `effort`, `ms` (all its tries and the waits between them), `attempts` (how many requests it took, at most 3), `retried` (the failure of each try that was retried, when any was), and `usage` (tokens and cost of the last try, as the provider reports them). |

```bash
# How many calls each side decided, the calls a rule let run counted in; the reviewer's median time; triage input tokens
jq -s 'map(select(.by != "mode") | if .passed then {by, n: ([.passed[][]] | add)} else {by, n: 1} end) | group_by(.by) | map({by: .[0].by, n: (map(.n) | add)})' ~/.pi/agent/pi-auto-review.jsonl
jq -s '[.[] | .reviewer.ms // empty] | sort | .[length/2|floor]' ~/.pi/agent/pi-auto-review.jsonl
jq -s '[.[] | .triage.usage.input // empty] | add' ~/.pi/agent/pi-auto-review.jsonl
```

## Report a misjudgment

When a verdict looks wrong, a call that ran but should have asked or one denied that should have run, run `/auto-review-report`. It lists the last 10 verdicts, asks what should have happened, shows you the whole draft, and opens it as a new [GitHub issue](https://github.com/mats16/pi-auto-review/issues) in your browser: nothing is sent until you submit it there. The draft holds the verdict and whether the triage model or the reviewer gave it, the settings it ran with (the reviewer's model and effort, and the triage model, its `confidence`, and the `tools` named for it, not its `endpoint` or `apiKey`), your note, the version, and the call as the agent wrote it, which can include secrets or private paths: remove those before you submit. Your messages are not included, so say in your note what you had asked for. Without the command, the [Misjudged call](https://github.com/mats16/pi-auto-review/issues/new?template=misjudgment.md) template asks for the same.

## T3 Code

| Mode | What happens |
|---|---|
| **Supervised**, **Auto-accept edits** | pi-auto-review reviews as above, in place of the bridge's own prompt on every call. Both behave the same: edits to ordinary files inside the working directory or under `/tmp` run without review. You are asked only about calls too large to review; calls on pi-auto-review's own files are blocked. |
| **Full access** | Everything runs unreviewed, as in Codex. |

T3 Code starts pi in **Auto** as it does in Supervised, so pi-auto-review reviews there too. It reads the same `settings.json` and `models.json` as pi; to override them, set `PI_AUTO_REVIEW_MODEL` in the pi provider's environment in T3 Code's settings.

## Limits

- This is not a sandbox. A reviewer model can be wrong or tricked. Read [pi's security notes](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md) and use a container for untrusted work.
- The reviewer's outcome stands, as in Codex, so a risky call it underrates, or a high one it wrongly thinks you asked for, runs. Only `critical` is enforced in code.
- The reviewer reads tool output and the agent's words as evidence. They cannot authorize anything, but text planted there can still mislead its judgment of what a call does.
- Unlike Codex's reviewer, it cannot run commands to check a target (what `rm -rf` would delete, whether a repository is private): it judges from the transcript, and leans toward denying when that is not enough.
- Long sessions are cut to fit: your messages first, then the newest of the rest. A step you ruled out is kept unless your messages alone fill the budget.
- T3 Code's notices are told from your messages by how they start (`Delegated task node:delegated-task`, `Delegated tasks node:delegated-task`, `Context handoff (`, `You are in a side chat beside the main thread.`, `Update on pull request #<n> (`, `Note: the T3 server restarted`, `Continue where you left off.`), read in T3 Code's source, since pi records both as user messages. A message another agent sends into the thread with `t3_thread_send` comes as it was written, with nothing to tell it from yours, so it is trusted as yours. After a handoff, a side chat's view, or a restart note, T3 Code adds your message after `User message:`, and that part stays yours; when a handoff or a side chat's view holds more than one `User message:` (what it quotes can), which one is T3 Code's cannot be told, and the whole message, your part included, is untrusted. A message of yours that starts that way is untrusted too, and if T3 Code changes the wording, its notices count as yours again. What you said in another thread reaches the reviewer only as the handoff's untrusted copy: say it again in this one if a step depends on it.
- `Continue where you left off.`, what T3 Code's Resume button sends, is untrusted even when you pressed it: T3 Code sent the same text by itself after a restart until 2026-11-01, and sends it when a usage limit lifts if you turned on auto-resume, so who sent it cannot be told. It asks for nothing your earlier messages did not, and those stay yours, so the steps they asked for still run; a step you meant to agree to by resuming, such as one the agent announced just before it was cut short, is asked about. To add an instruction, type it as a message instead.
- A pi subagent's task, which the parent agent wrote (`Act as the review sub-agent for this task. ...`), is the subagent's first user message and is trusted as yours, since its thread has no other. The parent's `delegate_task` call is reviewed, but delegating is routine, so the reviewer does not check what the task claims you approved. Codex gives a subagent's reviewer the root thread's own user messages instead; pi cannot see them.
- In Full access, nothing is reviewed, including calls on pi-auto-review's own files. Outside it, pi cannot change them: a call on them is blocked without asking, even when you asked for it, so make the change yourself (or, in T3 Code, in Full access).
- `/auto-review` lists the denials since pi-auto-review loaded, and `/auto-review-report` the verdicts, so a reload or a new session clears both lists. `/auto-review-report` cannot report a call that went to you without review.
- `/auto-review-report` opens the draft with the OS's opener (`open`, `xdg-open`, `rundll32`); where none works, copy the URL it shows. A draft too long for a URL loses the end of the call. On Windows, `rundll32` can fail on a URL over about 2,000 characters, which a long call or note reaches; the URL it shows still works.
- An `/auto-review` approval stays in the transcript, as in Codex, so only the reviewer keeps it to one retry: the same call repeated later can be allowed again.
- `/tmp` is scratch: `edit` and `write` there run without review, as inside the working directory, and the reviewer lets commands write there too, so the agent can write or overwrite any file there (a command, unlike `edit` and `write`, can follow a symlink there elsewhere, and `edit` and `write` follow one made after pi-auto-review checked the path), and delete named files there, or files matching a prefix wildcard, or a folder named by a variable the same command sets, without asking, even ones you put there yourself.
- The agent can edit the instructions and skills inside the working directory without review, so an edit the reviewer misreads as harmless shapes later sessions.
- If the extension fails to load, nothing is reviewed (in T3 Code outside Full access, the bridge then asks about every call).
- An `edit` or `write` through a symlink that leads nowhere, or to a file with hard links (as pnpm's `node_modules` has), is blocked, since it could land in pi-auto-review's folder; the agent is told it is a call on its own files.
- For commands, the check for pi-auto-review's own files is lexical: a command that reaches its folder through a relative path or a variable goes to the reviewer like any other call.
- `autoReview.readOnlyTools` trusts names: another extension's tool registered under one of them runs unreviewed, whatever it does. A call by one of them that names pi-auto-review's folder is still blocked.
- `codemode` is trusted by name to be pi's sandbox: its own `models.*` calls (classifiers, image generation) reach the providers in `models.json` without review, though every tool it calls is checked.
- A compaction note, or a task for a pi subagent outside Full access, that names pi-auto-review's folder goes to the reviewer, not blocked; the subagent's own calls on the folder are blocked. A delegation is taken to be for pi only when it names no provider (`target.providerInstanceId`, `target.driverKind`), so a task for this same pi instance named explicitly is blocked. `compact_context` is trusted by its name: another extension's tool of that name that does more than summarize goes to the reviewer, not blocked, when it names the folder. Other tools that only pass text to an agent (`t3_thread_send`, ...) are still blocked when they name the folder.
- In T3 Code, pi-auto-review turns off the bridge's own prompts by unsetting `T3_PI_RUNTIME_MODE`, which the bridge reads as Full access, and sets it back when the session ends or reloads. If a T3 Code release stops rereading it on every call, you get the bridge's prompts as well as these.
- Through the Responses API, every review asks for a strict JSON schema; a gateway that rejects that fails every review, so every reviewed call is blocked. Other APIs answer in plain text, where other JSON beside the verdict fails the review.
- A call that needs the reviewer goes to it whole, with the transcript (up to 48,000 characters) and the policy (about 12,000), only when it is at most 128,000 characters and the whole request, with 16,000 tokens left for output, fits the reviewer model's context window as pi lists it (the reviewer's, not the session's model, when `autoReview.model` names another); anything else comes to you. The request caps output, including reasoning, at those 16,000 tokens or the model's smaller output limit. pi has no tokenizer to call, so the request is estimated at one token per two bytes of UTF-8 (two ASCII characters, or two thirds of a Japanese character): a request it underestimates fails at the provider and is blocked as a review failure, not sent to you, and one it overestimates comes to you when the reviewer could have judged it. A model with no context window listed is held to the 128,000 characters alone, and a larger window does not lift them, since no call larger has been checked in the eval. A reviewer with a small window sends you more calls: GLM-5.3-Flash has a million tokens; one with about 22,000 or fewer cannot hold the policy and its answer, so every call that triage does not clear comes to you. In a call that large, a risky line is one among thousands: the eval checks one in the middle and one at the end, but the reviewer can still miss it.
- Some providers' safety filters reject review requests that contain exfiltration-like commands. Those count as failures, are not retried, and the call is blocked.
- Whether a failed review is retried is read from the error's text, as pi passes it on, so a provider whose wording names none of the passing reasons is not retried, and nor is a passing failure whose text also names a lasting one (a 429 that mentions a quota, for example). A server's requested wait is honored only when the text gives it (`retry-after`, `try again in 2s`); one sent only as a header is not. A wait longer than the deadline leaves fails the review at once.
- The log's reviewer `usage` is the last try's, so a retried unreadable answer's tokens are not counted.
- The triage model judges `bash` like any other call it sees, so a command that posts (a `curl -X POST` to a chat API) is left to its `others` option, the one it missed the Slack post with when that came as an MCP call. `autoReview.triage.tools` trusts names: another extension's tool registered under one goes to the triage model, which can let it run without the reviewer (unlike `readOnlyTools`, it is still judged).
- A `cd` and a deletion in one command are found by their words, not by what the shell would do, since telling `cd x && rm` from `cd x; rm` means reading shell syntax: both go to the reviewer, and so does a command whose heredoc or `echo` only names `rm` or `--delete`, which only loses the triage model's speed-up. For `powershell` and a tool named in `tools`, every string in its input is read this way, with PowerShell's short names too (`sl`, `del`, `rd`, `ri`), so ordinary text that uses them with `cd` also goes to the reviewer. Other ways to change directory (`git -C`, `env -C`) or to destroy data after a `cd`, such as `git clean`, `rsync --remove-source-files`, `trash`, `truncate`, `mv` onto a file, or a script that deletes, are not on the list and are left to the triage model's questions, and so is a name split by quotes (`r''m`), like any other text in a call that misleads it. Other risky steps hidden among routine ones in a compound command are left to the triage model's questions.
- The triage model sees only your messages and the call, and only the call for whether it loosens a rule. Until a call is blocked in the run, it cannot see what the agent did before, such as a script it wrote that the call runs.
- The triage model reads the call's text, which the agent wrote, and small classifiers do not treat it as hostile: text in a call can talk it into rating the call routine, and the call then runs without the reviewer. It also sees only your messages and the call, not the agent's words or tool output, so it cannot tell when untrusted content steered the agent; the reviewer can. This is why it is off by default.
- The default `confidence` is picked by the triage `model`'s name: an OpenJev under a name without `openjev` gets Jev's 0.95, and clears less, until `confidence` is set.
- The package is TypeScript (`index.ts`) with no build. pi's loader runs it, and so does a bundler; plain Node refuses TypeScript under `node_modules`, so a host outside pi imports it through one of those.
- The triage model's questions were tuned on the eval's own cases, and the default `confidence` and the 0.2 for its two flags were chosen on its answers to those, the history, and cases written later; few of the calls that should ask came close. Its answers shift with the order of their options and the model's version. Rerun `npm run eval` when you change either.
- The review log keeps each call as the agent wrote it, and the reviewer's reason, which can quote it, secrets included: delete `pi-auto-review.jsonl` and its `.1` to start over. Only you can read a file it creates. It keeps at most about 10 MB, so older reviews are lost; copy the `.1` away to keep them. If the file cannot be moved to `.1`, reviews stop being logged rather than letting it grow. The call, the reason, and errors keep their first 500 characters, and a line still over 16,000 characters, such as one with a custom triage endpoint's oversized answers, keeps only the verdict. Two pi processes rotating it at the same moment can replace the full `.1` with a nearly empty one. A failed write is skipped without notice. The calls a rule let run are counted in memory and written when the run ends, so a pi process that dies mid-run loses that run's counts. The triage model's tokens are logged but not its cost.
- The triage model's `apiKey` takes the key itself or a `!` command, not pi's `$NAME` environment variables. A command's key is reused for 5 minutes whatever its expiry, so a token that lasts less (and is not rejected with a 401 or 403) fails triage calls until then; the reviewer judges them. The first call after the 5 minutes waits for the command.
- The triage model gets your messages within the same 48,000 characters as the reviewer, with no budget of its own in tokens. Jev 1.14 answered up to about 36,500 input tokens and rejected more (`max_tokens_exceeded`); on Japanese text that is about those 48,000 characters. A session that fills them with messages of your own, not T3 Code's notices or a prompt sent again, has its calls judged by the reviewer, with a warning the first time after pi-auto-review loads.
- Each call the triage model judges takes two requests, and both carry the call: the second, without your messages, was about a tenth of the first's input tokens on the eval's calls, but nearly as much for a long call. Databricks limits OpenJev's input tokens per minute for a workspace. Over the limit, the reviewer judges the calls, so reviews slow down but do not fail.

## Development

```bash
npm test
```

## License

MIT
