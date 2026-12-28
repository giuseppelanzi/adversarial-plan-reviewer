---
name: claude
description: "Submits a plan, or any document — an analysis, a specification, a proposal, a decision note — to a separate headless Claude Code instance as an adversarial reviewer with read-only access to the repo; you then propose what to do with each point and the user chooses which points to take. Use this skill only when the user names Claude as the reviewer — \"a second Claude\", Claude Code itself — in the request, or by picking it in a question of /gadfly:antigravity. With no reviewer named, ask that question first. On a plan, this runs before the user approves it: in plan mode before ExitPlanMode, or on the plan a sidebar shows, before its go-ahead. Requests may come in any language."
---

# Plan review — headless Claude Code

A second Claude Code process reviews the plan with read-only tools. Do not prepare context: it reads the repo itself.

Note the trade-off, and mention it if the user seems to expect otherwise: the reviewer shares your model family. It starts without the user's settings, hooks and `CLAUDE.md` — it can open the repository's `CLAUDE.md`, as something to check the plan against — and it verifies the plan against the code well, but it is a weaker adversary than a different vendor's model: it tends to share your blind spots. Prefer it when the value is repo-grounded verification rather than genuine disagreement.

## 0. When to run it

Only when the user names Claude as the reviewer — in the request, or by picking `Claude` in one of the two questions of `/gadfly:antigravity`. For an unnamed review, ask that skill's `Reviewer` question first: there is no default reviewer.

**Sum the plan up first, for the user.** On the first review of a plan whose summary the user has not had — they asked for the review together with the plan, or in plan mode before the `Review` question of `/gadfly:antigravity` came — give it before anything else, the preflight included. Not for a plan the client shows in a sidebar: it is open in front of them. In a few lines and in the language of the conversation, say what it does, the files it touches, its algorithms or design choices:

- **what** — the change and what it is for;
- **where** — the files it touches, and the modules or components they belong to;
- **how** — the algorithms, data structures or design choices it rests on, or that there are none worth naming.

Write it from the plan document as it stands, not from memory of the discussion. It goes to the user only: the reviewer still gets the document and nothing else. Not on another pass, where the user has the diff.

The trace rule is the same one the other skills carry: whatever the outcome, the plan document ends up with a `> **Review**: …` line right after its title — section 4 of the response protocol.

This reviewer never starts on its own. Picked in a question, it is named: that answer says which reviewer. The command itself still needs the user's go-ahead, once per conversation: *Ask before starting it*, section 1. Another pass stays with it, unless the user names a different reviewer. The rest follows the response protocol like the other reviewers: you propose `ACCEPT` / `REJECT` for each point, the user chooses which points to take, and the plan changes on those alone.

The timing is the same as the other reviewers': *inside* plan mode, on the plan document, **before** proposing it with `ExitPlanMode`; or, where the client keeps the plan in a sidebar, before the user's go-ahead. Plan mode blocks writes, not reads, and the plan document is the one file you may edit — so the *review → choose → revise → propose* loop closes inside plan mode rather than forcing the user to reject a plan just to get it reviewed.

## 1. Preflight — the user's go-ahead, and a read of this repo

### Ask before starting it

This skill starts a second Claude Code on the user's machine, so **the user approves the commands before anything runs**. Before the first `claude` call of a conversation, show both as they will run, with a placeholder for the prompts:

```
timeout 180 claude -p --permission-mode plan --tools "Read,Grep,Glob" --strict-mcp-config --setting-sources "" --no-session-persistence --max-turns 5 --output-format json "<list this folder>"
timeout 900 claude -p --permission-mode plan --tools "Read,Grep,Glob" --strict-mcp-config --setting-sources "" --no-session-persistence --max-turns 40 --output-format json "<critic + document>"
```

As they will run means filling in what this machine and this request set. One command prints the first two:

```bash
echo "wrapper=$(command -v timeout || command -v gtimeout || echo none)  timeout override=${PLAN_REVIEW_TIMEOUT:-none}  turns override=${PLAN_REVIEW_MAX_TURNS:-none}"
```

- **the wrapper**, `timeout` or `gtimeout`; with none, show the commands without it and say that only the turns bound the run;
- **the numbers of the review**, from the tier section 3 gives; an override takes the place of its number;
- **`--model <model>`**, in both, if the user asked for one.

Say what they mean in a line or two: a second Claude Code, in plan mode, with three tools that only read and none of the user's settings or hooks; a short probe goes first; what comes back goes to a file in the temporary folder. Then ask with `AskUserQuestion`:

- question: `Start this second Claude Code?`
- header: `Start`
- options, single choice: `Start it` / `Don't start it`

Picking `Claude` in another question, or naming it in the request, chooses the reviewer; it is not this go-ahead. The answer holds for the conversation: the probe, the review and later passes, whose tier may differ. Any other change — another `--model`, for instance — is a new command: ask again, and run the probe again with it.

**`Don't start it` → nothing runs, the probe included.** Stamp the plan, offer `/gadfly:antigravity` or `/gadfly:codex` in one line, and wait:

```
> **Review**: Claude Code not run — the user did not approve the command — state: not-run
> Plan NOT verified.
```

### Say what is sent, and to whom

Before the read probe, so once per conversation, working directory and model like the probe itself, tell the user in one line, in the language of the conversation, what goes where:

> The second Claude Code (Anthropic) gets the names of the files and folders in `<working directory>`, hidden ones included, the document, every file it opens and the output of its searches.

Write the path the blocks use, which can be a subfolder of the repository: `echo "${CLAUDE_PROJECT_DIR:-$PWD}"` prints it. Anthropic is where Claude Code sends by default: if you know that the user routes it through another provider, name that one. Say it however the reviewer was picked: in a question, by name, or as the alternative offered after another one failed. The first time, put it next to the `Start` question above. In another directory of the same conversation it comes back with the probe, while the go-ahead still holds.

### The read probe

**Once per conversation, working directory and model, before the first review.** Not before every review: once it has passed, say so and move on.

The probe is a **dress rehearsal of the review**: same transport, same permission mode, same tool set, same isolation — only the prompt is shorter and the two ceilings lower. Keep it that way, or it stops predicting anything about the run it is meant to protect.

```bash
cd "${CLAUDE_PROJECT_DIR:-$PWD}" || exit 1
TO=$(command -v timeout || command -v gtimeout || true)
RUN_DIR=$(mktemp -d "${TMPDIR:-/tmp}/plan-review-probe-claude.XXXXXX") || { echo "!! NOT STARTED (probe): no temporary folder"; exit 1; }
OUT="$RUN_DIR/result.json"
ERR="$RUN_DIR/stderr.log"
REVIEW_MODEL=""   # a model the user asked for, or empty: the same in the review
PROBE="List the names of the files and directories at the root of your working directory, one per line, hidden ones included, nothing else — no commentary, no code fences."

echo "=== the real root ==="; ls -A
${TO:+"$TO"} ${TO:+180} claude -p --permission-mode plan --tools "Read,Grep,Glob" --strict-mcp-config \
  --setting-sources "" --no-session-persistence ${REVIEW_MODEL:+--model} ${REVIEW_MODEL:+"$REVIEW_MODEL"} \
  --max-turns 5 --output-format json "$PROBE" <"/dev/null" >"$OUT" 2>"$ERR"
RC=$?
echo "=== exit $RC ===   ($RUN_DIR)"
case "$RC" in 124|143) echo "!! THE CLOCK STOPPED THE RUN: 180 seconds" ;; esac
[ -s "$OUT" ] || echo "!! no output"
jq -r '"is_error=\(.is_error)  subtype=\(.subtype // "-")  model=\((.modelUsage // {}) | keys | join("+") | if . == "" then "-" else . end)", ([.result, .error] | map(select(. != null and . != "")) | .[0] // empty)' "$OUT" 2>/dev/null || { echo "!! output is not JSON, raw:"; head -c 500 "$OUT"; echo; }
echo "=== stderr ==="; head -c 600 "$ERR"
```

Half a minute, and it settles in one turn what otherwise fails at the end of a long run: credentials and quota, the flags this CLI version accepts, and whether the reviewer can see this directory at all.

**Reading the result.** `ls -A` prints the real root for free — compare against it. It **passes** when the names are the ones of *this* directory, including at least one a model could not have guessed. It **fails** on an exit of `124` or `143`, on an empty or missing `.result`, on `is_error=true`, on prose instead of names, or on a plausible generic project — `src/`, `package.json` — that is not this one.

**If it fails, the review does not run.** Report the CLI's own error with the remedy section 4 of this skill gives for it, write the *failed* stamp of section 4 of the response protocol onto the plan naming the probe as the cause, and stop.

**The probe is not a review.** No critic, no verdict, and it never counts toward files read.

**Why this side has nothing to forward.** On the agy transport the tool set is fixed too, by the agent each run carries and the command list it runs under, and what can still stop a review there is a refused read outside the workspace, which that skill reports with `--add-dir` as the remedy, or a command outside the list. Here the tool set is decided on the command line — `--tools "Read,Grep,Glob"`, with `--strict-mcp-config` — so the reviewer starts with three tools that read and nothing it would have to ask for: it reads, or the run fails for a reason that has nothing to do with permissions. That is also why this probe is cheaper to trust and why a failure here points at credentials, quota or the turn ceiling instead.

## 2. Locate the document, then pick the critic

### The document

Find it in this order:

1. the path the user gave, if any;
2. **the plan document of the current plan mode session** — the path named in your plan mode instructions, typically under `~/.claude/plans/`. This is the authoritative version while you are planning;
3. **the plan the client keeps in a sidebar** — the file its instructions told you to write the plan to, typically under `~/.claude/plans/` in a folder of this session's;
4. **the plan document of this conversation's last plan mode session** — for a review asked for *after* leaving plan mode. It is the same path the plan mode instructions named: Claude Code keeps the file under `~/.claude/plans/` after approval. Never take the newest file in that folder instead, drafts included: it can belong to another session.

If none exists, or the path is no longer in the conversation — after a compaction, for instance — stop and ask. Do not reconstruct the plan from memory of the conversation.

For any other document — an analysis, a specification, a proposal, a note — same mechanism with that document's path.

### The critic

Same rule as the other skills, and the two critics live in the same `${CLAUDE_PLUGIN_ROOT}/reviewers/`:

1. **a plan document** — a plan mode session's, during or after plan mode, or a sidebar's → **always** `plan-critic.md`;
2. otherwise, **are the document's claims verifiable against this repository?** An analysis of this codebase, an ADR, a post-mortem on it → `plan-critic.md`. A specification, a proposal, a note, anything whose subject is not this code → `doc-critic.md`;
3. **if the user names the critic, they win.** Say which one you used either way.

`plan-critic.md` requires a `file:line` on every point about code that exists; pointed at a text that is not about code it invents them. `doc-critic.md` anchors its critical points to a verbatim quote of the document instead. The framing line in the prompt is chosen with the critic, not separately — section 3 shows both pairs.

## 3. Run the review

The document goes **inline in the prompt**, not as a path: the plan document usually lives outside the repo, and in plan mode you cannot copy it in — the plan file is the only thing you may write.

This does not contradict "do not prepare context". That rule is about context **on the repository** — summaries, extracted code, a curated file list. The document is not context: it is the **object under review**. What the reviewer is told to do with the repository is the `FRAMING` line, and it follows the critic.

### The ceiling

A timeout is a **ceiling, not a budget**: a review that needs four minutes finishes in four minutes whatever the ceiling is. Raising it costs nothing on a healthy run — it costs wall clock only on a run that hangs, inside plan mode. So it answers **how long do you wait before concluding something is broken**, and you err high: too low costs the whole run plus the next one, where 5 then 15 makes 20 minutes against 15 for starting there.

Here the tier is **two numbers, and they are one unit.** `--max-turns` bounds the agent loop independently of the clock, so raising the timeout alone buys no depth — the run still ends at turn 20, with no critique at all. Move both or neither.

| Tier | `timeout` | `--max-turns` |
|---|---|---|
| **short** | `300` | `20` |
| **standard** | `900` | `40` |
| **deep** | `1800` | `60` |

Pick one as **a judgement you state, not a threshold you count**:

- **short** — a short, contained document: a plan over a handful of files in one component, a note of two pages. The **floor, not the default**.
- **standard** — the ordinary case: a plan with architectural consequences, several modules touched, a document past ~10 KB, a repo of some hundreds of files. **In doubt, take the higher tier.**
- **deep** — a review in depth was asked for; or a previous run hit a ceiling; or the plan rewrites something structural across a large repo.

The signals are free and in hand: the size of the document, how many distinct files and modules the plan names, `git ls-files | wc -l` for the repo. The floor is deliberately not the default — this reviewer runs only when the user names or picks it, and trivial plans get no question, so its runs start above the floor. Say which tier you ran under when it is not the floor: section 5 of the response protocol.

### The command

```bash
# Write the absolute path. A relative one is taken from here, and an earlier block may have moved here.
PLAN="<PLAN_PATH>"
case "$PLAN" in /*) ;; "~/"*) PLAN="$HOME/${PLAN#??}" ;; *) PLAN="$PWD/$PLAN" ;; esac
cd "${CLAUDE_PROJECT_DIR:-$PWD}" || exit 1
not_started() { echo "!! NOT STARTED (review): $1"; exit 1; }
TO=$(command -v timeout || command -v gtimeout || true)
RUN_DIR=$(mktemp -d "${TMPDIR:-/tmp}/plan-review-claude.XXXXXX") || not_started "no temporary folder"
OUT="$RUN_DIR/result.json"
ERR="$RUN_DIR/stderr.log"
REVIEW_MODEL=""   # a model the user asked for, or empty: the same in the probe
# The tier chosen above goes here, both of its numbers. Raising one alone is the trap below.
REVIEW_TIMEOUT="${PLAN_REVIEW_TIMEOUT:-900}"
REVIEW_TURNS="${PLAN_REVIEW_MAX_TURNS:-40}"

# Section 2 chose these two together. They are one unit: see the constraint below.
CRITIC="${CLAUDE_PLUGIN_ROOT}/reviewers/plan-critic.md"
FRAMING="The document to critique follows in full between the markers. It is the object under review, not a description of the code: verify every claim it makes by reading this repository yourself."

# Each part is read with its own exit code: a failed read inside the prompt would send the rest without it.
CRITIC_TEXT="$(cat "$CRITIC")" && case "$CRITIC_TEXT" in *"END OF REVIEW"*"# Constraints"*) true ;; *) false ;; esac \
  || not_started "could not read the critic, or not to its end: $CRITIC"
PLAN_TEXT="$(cat "$PLAN")" && [ -n "$PLAN_TEXT" ] || { echo "!! NO DOCUMENT: $PLAN is missing, empty or unreadable"; exit 1; }
# A command line ends at the first NUL byte: what follows it would never reach the reviewer.
[ "$(LC_ALL=C tr -d '\000' <"$PLAN" | wc -c)" = "$(wc -c <"$PLAN")" ] || { echo "!! NO DOCUMENT: $PLAN is not UTF-8 text: it holds NUL bytes, as UTF-16 does"; exit 1; }

PROMPT="$CRITIC_TEXT

$FRAMING

--- BEGIN DOCUMENT UNDER REVIEW ---
$PLAN_TEXT
--- END DOCUMENT UNDER REVIEW ---"

${TO:+"$TO"} ${TO:+"$REVIEW_TIMEOUT"} claude -p \
  --permission-mode plan \
  --tools "Read,Grep,Glob" \
  --strict-mcp-config \
  --setting-sources "" \
  --no-session-persistence \
  ${REVIEW_MODEL:+--model} ${REVIEW_MODEL:+"$REVIEW_MODEL"} \
  --max-turns "$REVIEW_TURNS" \
  --output-format json \
  "$PROMPT" \
  <"/dev/null" >"$OUT" 2>"$ERR"
RC=$?

echo "=== exit $RC ===   ($RUN_DIR)"
case "$RC" in 124|143) echo "!! THE CLOCK STOPPED THE RUN: $REVIEW_TIMEOUT seconds" ;; esac
[ -s "$OUT" ] || echo "!! no output"
# is_error and subtype decide first; the model is the stamp's.
jq -r '"is_error=\(.is_error)  subtype=\(.subtype // "-")  model=\((.modelUsage // {}) | keys | join("+") | if . == "" then "-" else . end)", "=== the critique ===", ([.result, .error] | map(select(. != null and . != "")) | .[0] // empty)' "$OUT" 2>/dev/null \
  || { echo "!! output is not JSON, raw:"; head -c 2000 "$OUT"; echo; }
echo "=== stderr ==="
head -c 2000 "$ERR"
```

Constraints:

- **`CRITIC` and `FRAMING` are one unit.** The block above carries the plan-critic pair. For a document that is not about this code, both lines change together:

  ```bash
  CRITIC="${CLAUDE_PLUGIN_ROOT}/reviewers/doc-critic.md"
  FRAMING="The document to critique follows in full between the markers. It is the object under review. Where it makes claims about this repository, verify them by reading the code yourself; where it makes none, judge the document on its own terms and say so in the closing section. Do not manufacture code references for a document that is not about code."
  ```

  Swapping the critic and leaving the plan-critic framing in place costs the whole run: *«verify every claim it makes by reading this repository yourself»* is an order to find code behind a text that has none, and the model obeys it by inventing references.
- **Five flags are one unit, and they keep the run read-only:** `--permission-mode plan`, `--tools "Read,Grep,Glob"`, `--strict-mcp-config`, `--setting-sources ""` and `--no-session-persistence`. `--tools` sets which built-in tools exist for the run: measured on Claude Code 2.1.353, the reviewer starts with those three and no other. `--strict-mcp-config` leaves out the user's MCP servers and connectors, some of which can write to outside services. `--setting-sources ""` leaves out every settings file, the user's and the project's, and the hooks in them: without it a `SessionStart` and a `PreToolUse` hook of the repository under review ran, and wrote, under the other flags — measured on 2.1.358, where with it neither ran and `CLAUDE.md` was not loaded, three times out of three. Settings that an organization manages still apply, and so would a hook in them. Never drop one of the five, and never add a flag that widens the tools or turns permission prompts off.
- **The model is the default of Claude Code**, not the one in the user's settings, which the run does not read. `REVIEW_MODEL` takes a model the user asked for; the block prints the one that ran.
- **Reads are not confined to the repository.** Asked to read a file in another temporary directory, it did. The only fence is `plan-critic.md`'s rule that a path outside the repository goes under *What I could not verify*.
- The response lives in `.result`. `.is_error` flags a failed run even when the exit code is 0, whatever `.result` holds.
- **Nothing starts on half a prompt.** Critic and document are read before the command, each with its own exit code: a `cat` that fails inside the prompt leaves the rest of it.
- **A folder for every run.** Two sessions share `$TMPDIR`: with fixed names each could read the other's answer.
- **Redirect to a file, do not pipe into `jq`.** Reading the exit status through a pipe is not portable: `${PIPESTATUS[0]}` is bash-only and expands to nothing under zsh, which is what Claude Code's Bash tool actually runs. Redirecting first keeps `$?` meaningful in either shell.
- **`TO` and its seconds are two expansions, not one.** zsh does not split an unquoted `${TO:+$TO 900}` into words: it would look for a program named `timeout 900` and exit 127.
- `TO` is the portable timeout: GNU `timeout` is absent on a stock macOS, `gtimeout` comes from `brew install coreutils`. If neither exists the commands run unwrapped rather than failing with `command not found` — and then **`--max-turns` is the only ceiling left**, with nothing bounding the clock. At the short tier that was a footnote; at the deep tier it means the half-hour ceiling does not exist on that machine.
- `</dev/null` is not decoration: without it `claude -p` blocks for 3s waiting on stdin and warns `no stdin data received in 3s`. The prompt goes in as an argument, never on stdin.
- **Inlining is safe on size.** A 17 KB document against a 1 MB `ARG_MAX` is under 2%. It would have to reach hundreds of KB to matter.
- **`--max-turns` moves with the timeout, never alone.** It caps the agent loop independently of the clock, so the two numbers *are* the tier and the tier is one unit — the table above. `PLAN_REVIEW_MAX_TURNS` overrides it as `PLAN_REVIEW_TIMEOUT` overrides the clock, and overriding one means deciding about the other. The flag works but is not listed in `claude --help`; if a future version rejects it, see *Unknown flag* in section 4.
- No `@file` syntax here: the document is in the prompt, and the repo is what the reviewer reads on its own.

## 4. Failure modes

Follow section 0 of the response protocol: report the error, give the remedy, **do not run another reviewer CLI on your own**.

**Turn limit** — measured on 2.1.358: exit `1`, `is_error=true`, `subtype=error_max_turns`, and an empty `.result`. A failed run, whatever text comes with it. It means the tier was too low, so offer the next one with **both** of its numbers — raising the turns under the same clock only changes which ceiling stops the run. Look for this one first: every failure sets `is_error`.

**Authentication or quota** — the message or stderr mentions login, credit balance, or a 429. Report the message and let the user fix the account. Do not retry on your own.

**Unknown flag** — stderr contains `unknown option`. This CLI version does not know a flag the skill relies on. Report `claude --version` and the flag, and stop; the remedy is `claude update`. Never drop a flag to get past it: these flags are the command the user approved and what keeps the reviewer read-only. That includes `--max-turns`: on a machine with no `timeout` it is the only limit there is.

**The block stopped before Claude** — `!! NOT STARTED (probe)` or `(review)`: the temporary folder could not be made, or the critic could not be read. Stamp the plan *not run* with that reason (response protocol, section 4). `!! NO DOCUMENT` means the document itself is missing, empty or not UTF-8 text: say so in the conversation, with no stamp and no new file.

**Hit the clock** — the wrapper kills the process outright, so unlike agy nothing announces it. So the block says it, from the exit code — **`124`** (`timeout` expired) or `143` (`SIGTERM`): `!! THE CLOCK STOPPED THE RUN`, with the seconds. Quote that line in the stamp. What else is there varies: usually nothing at all, `!! no output`, or an envelope cut half way. Report it as a misjudged tier, offer the next one, and do not re-run on your own. The complementary case: with `TO` empty there is no wrapper, so there is no `124` to recognise and the only ceiling that can fire is the one on turns.

**No `claude` command** — exit `127`: nothing was started, so stamp the plan *not run*.

**An empty `.result` with exit 0** — treat as a failed run, not as "no critique found". So is a `.result` that is not empty and not a review: a pointer to a file, a plan for reviewing.

**Not a review, or no sign that the code was read** — the response protocol has both rules, and they are not repeated here: section 0 for what a review is, *What shows that it verified* in section 1 for the evidence. Missing evidence is a warning next to the review, never a failed run.

## 5. Handle the output

Follow `${CLAUDE_PLUGIN_ROOT}/reviewers/response-protocol.md`. Read it before writing anything: the user, not you, chooses which points to take.
