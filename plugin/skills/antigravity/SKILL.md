---
name: antigravity
description: "Sends a plan or document to Antigravity CLI (agy), an adversarial reviewer; you propose, the user picks the points. Use it when the user names it or picks it below. Asked for a review or second opinion on a plan or document, no reviewer named: AskUserQuestion, header \"Reviewer\", \"Antigravity\" / \"Codex\" / \"Claude\", then run that skill. Never start a plan review on your own. When a non-trivial plan is ready — any with architectural consequences — AskUserQuestion: \"The plan is ready. Send it to a reviewer before approving it?\", header \"Review\", options \"Antigravity\" / \"Codex\" / \"Claude\" / \"Approve without review\"; free answer: keep discussing. In plan mode, first sum it up (what it does, files, design), then ask before ExitPlanMode; for a plan in a sidebar, no summary, no dialog (it hides the plan): ask in the announcing sentence. Options say who gets the data: Google / OpenAI / Anthropic. A trivial plan — a rename, a one-line fix — no question. Under its title write (replace a stamp, keep its `Plan-Reviewed-By:` lines) `> **Review**: not run — <reason> — state: trivial`, or on \"Approve without review\" `> **Review**: not run — the user chose to skip the review — state: skipped`. At a plan's go-ahead (\"Start the plan\", \"proceed\"), unless its stamp says state: final, skipped or trivial, load this skill first. Before a non-trivial change with no plan, propose EnterPlanMode unless told to go without; declined, no stamp. Any language."
---

# Plan review — Antigravity CLI (agy)

Antigravity reads the repo on its own. Do not prepare context for it: do not extract files, do not summarize, do not attach code. Hand it the document and then respond to the critique.

There is no default reviewer: the user picks one each time, and this skill also holds the two questions that ask them. Antigravity is a different vendor's model from yours, which is its point — it does not share your blind spots. So is Codex; headless Claude is not.

## 0. When to run it

Two rules, in order of precedence.

**Asked for → always.** If the user asks for a review, or for a plan *and* a review, a review runs. Do not weigh whether the plan deserves one: they asked. Which reviewer:

- **named** — in the request, by picking it in one of the questions below, or by invoking its skill directly → that one. A reviewer picked in a question is named: run its skill and do not ask again;
- **not named** → ask with `AskUserQuestion`:
  - question: `Which reviewer should review it?`
  - header: `Reviewer`
  - options, single choice: `Antigravity` / `Codex` / `Claude`

  The answer is the request.

**In both questions, each option says who gets the data.** Its description names the vendor: Google for `Antigravity`, OpenAI for `Codex`, Anthropic for `Claude`. What goes there is the names of the files in the working directory, the document, and what the reviewer reads, under the user's own account. If you know that the user routes one of these CLIs through another provider, name that one instead. The labels stay as written here.

**Not asked for → never on your own: the user decides.** Plan mode is where the plan is made *with* the user, so discuss it first. When you consider a non-trivial plan ready — after the discussion, not instead of it — sum it up for the user, then ask with `AskUserQuestion`:

- question: `The plan is ready. Send it to a reviewer before approving it?`
- header: `Review`
- options, single choice: `Antigravity` / `Codex` / `Claude` / `Approve without review`

Their answer is the confirmation. "Keep discussing" has no option of its own — the tool takes four at most — so a free-text answer under *Other* means keep discussing: do that, and ask again when the plan is ready again.

**Sum it up first, for the user.** In plan mode the user sees the plan whole only in the approval dialog of `ExitPlanMode`, after this question: asked bare, they decide whether to spend up to an hour of review on a document they have not read. So right before the question, in a few lines and in the language of the conversation, say what it does, the files it touches, its algorithms or design choices:

- **what** — the change and what it is for;
- **where** — the files it touches, and the modules or components they belong to;
- **how** — the algorithms, data structures or design choices it rests on, or that there are none worth naming.

Write it from the plan document as it stands, not from memory of the discussion: that document is what the reviewer will get. It is a summary, not the plan restated. It goes to the user only: the reviewer still gets the document and nothing else. When the question comes again after a free answer, sum up the plan as it now stands.

**On a review asked for, too — but never for a plan in a sidebar**, which is open in front of the user. When the user asked for the review — together with the plan, or in plan mode before this question came — they never had the summary above. Give it to them before anything else, the preflight of section 1 included, so that a preflight that stops does not take it with it. It is due on the first review of a plan whose summary the user has not had; not on another pass, where they have the diff.

**One map for both questions:**

| Answer | What runs |
|---|---|
| `Antigravity` | this skill |
| `Codex` | `/gadfly:codex` |
| `Claude` | `/gadfly:claude`, which shows its command and asks before starting it |
| `Approve without review` — `Review` only | no review: write the *skipped* line below and call `ExitPlanMode`; for a plan in a sidebar, that is the go-ahead: write the line, then start |

**Another pass** — the final question of the response protocol — goes to the reviewer of the first pass, with no `Reviewer` question: it is a new review of the plan as it now stands. The reviewer does not get its earlier points, so do not tell the user it will check them. Another reviewer only if the user names one.

A plan with architectural consequences is non-trivial by definition. Trivial ones get no question: a rename, a one-line fix, a mechanical edit to a single file. Declare them and propose.

**When, in the plan's life:** *inside* plan mode, on the plan document, **before** proposing it with `ExitPlanMode`. Not after.

Plan mode blocks writes, not reads — bash runs fine there, and the plan document is the one file you may edit. So the whole *review → choose → revise → propose* loop closes inside plan mode, and the user sees the plan and the critique together instead of having to reject a plan just to get it reviewed.

A review is an agy call of up to an hour in the middle of planning — the ceiling is a tier picked per document, section 3. That cost is why the user decides, why trivial plans get no question, and why the first review of a conversation is gated on the preflight of section 1.

**Either way, the plan says so.** A decision nobody can see did not happen: a plan with no review looks exactly like a plan whose review was never mentioned. When the review runs, the trace is section 4 of the response protocol. When it does not, write the line yourself, right after the document's `#` title — with the reason for a trivial plan, and in exactly this form when the user picked `Approve without review`:

```
> **Review**: not run — mechanical edit to a single file — state: trivial
> **Review**: not run — the user chose to skip the review — state: skipped
```

Keep `**Review**:`, `not run` and the `state:` in English: the go-ahead below reads them. If the plan already carries `> Plan-Reviewed-By:` lines, keep them under this one.

**Outside plan mode, with no plan yet, propose it.** In auto mode or the default mode there is no plan document and no `ExitPlanMode`: the question never comes, and a non-trivial change goes straight to code. So before implementing a change that is non-trivial by the line above, propose plan mode with `EnterPlanMode` — the tool asks the user to consent. Accepted, the plan is made with the user and everything above applies. Declined, proceed as asked: there is no review and no stamp, because there is no plan to carry one. Do not propose it for a trivial change, for one that has its plan already, in a sidebar for instance, or when the user has already said to proceed without a plan. The `description` carries the same rule, and it is the copy that counts: outside plan mode this section is never loaded.

### A plan in a sidebar

Some clients keep the plan in a sidebar. `EnterPlanMode` answers that plans open there, without plan mode, and your instructions name a file to write the plan to: no plan mode, no `ExitPlanMode`, and a button that starts the plan. It is a plan like any other. Three things differ:

- the `Review` question is part of the reply that announces the plan, once its file is written: in words, with the three reviewers, who gets the data, and going without. Not with `AskUserQuestion`: the sidebar opens when the reply ends, and a dialog holds the reply open, so the user would choose on a plan they cannot see. An answer in words counts like a pick. The dialog comes at the go-ahead, below;
- there is no summary before it;
- approving is the user's go-ahead: there is nothing to call, and nothing to change until it comes.

If `EnterPlanMode` fails in any other way, say so.

### At the go-ahead

The go-ahead for a plan is the sidebar's button, which sends *Start the plan*, or the user telling you to proceed with it. It can come with the `Review` question never asked. So before changing anything, read the `state:` on the first line of the plan's stamp — once for each go-ahead, and not for a trivial plan:

| State | What to do |
|---|---|
| `final`, `skipped`, `trivial` | start |
| `provisional` | the user has not chosen the points. If the critique is still in the conversation, ask which to take. If it is gone, say so, and offer another pass or a start without review |
| `failed`, `not-run`, no stamp, or one with no state, two of them or an unknown one | ask the `Review` question, with `Start without review` as its fourth option |

A start without review writes the *skipped* line first. If the path of the plan is no longer in the conversation, ask which file it is: never take the newest one, drafts included.

## 1. Preflight — the tool, the model pins, and a read of this repo

Three checks before the **first** review of a conversation. All are cheap, and each catches a failure that would otherwise only surface at the end of a long run.

### The tool

Run `agy --version` first: the review needs 1.6.1 or later, and the block below checks it. If the command is missing, say so and offer `/gadfly:claude` or `/gadfly:codex` instead — but do not run either yourself. Stamp the plan — no agy run happened, so there is no agy error to quote:

```
> **Review**: Antigravity not run — `agy` not found — state: not-run
> Plan NOT verified.
```

### Say what is sent, and to whom

Before the read probe, so once per conversation, working directory and model like the probe itself, tell the user in one line, in the language of the conversation, what goes where:

> Antigravity (Google) gets the names of the files and folders in `<working directory>`, hidden ones included, the document, every file it opens and the output of its searches and commands.

Write the path the blocks use, which can be a subfolder of the repository: `echo "${CLAUDE_PROJECT_DIR:-$PWD}"` prints it. Google is where agy sends by default: if you know that the user routes it through another provider, name that one. Say it however the reviewer was picked: in a question, by name, or as the alternative offered after another one failed. It is information, not a question: do not wait for an answer.

### The model pins

The review and the probe run on two models, each with its own pin and its own override:

| Run | Pin | Override |
|---|---|---|
| the review | `gemini-4-neon-xhigh` | `PLAN_REVIEW_MODEL` |
| the probe | `gemini-4-hydrogen-low` | `PLAN_REVIEW_PROBE_MODEL` |

Both must be listed by `agy models`. The check does not run on its own: it sits at the top of the probe's bash block below, because the probe's model depends on its outcome, and one `agy models` is enough. It takes about two seconds. Three outcomes, and a stop here takes its stamp and remedy from this subsection, not from the probe's:

- **`agy models` failed or listed nothing → stop.** The block prints `!! agy models failed or listed nothing`, then the command's stdout and stderr. Nothing was started: write the *not run* stamp of section 4 of the response protocol, with `` `agy models` failed `` and its own error, trimmed, as what stopped it. Then follow section 5, most likely *Not logged in*. What `agy models` prints when logged out is not measured: quote what it says rather than assume it.
- **The review pin is not listed → stop.** The block prints `REVIEW MODEL NOT LISTED` and the models that are. There is no automatic fallback: the review model is the user's choice of quality. Hand them the remedy, taken from that list — update agy to 1.6.1 or later with `agy update`, or set `PLAN_REVIEW_MODEL` to a listed model in the environment Claude Code starts from — and stamp the plan, writing the model that was requested in place of `<model>`:

  ```
  > **Review**: Antigravity not run — `<model>` not in `agy models` — state: not-run
  > Plan NOT verified.
  ```

- **The probe pin is not listed → the probe runs on the review pin.** The block prints `PROBE MODEL NOT LISTED` and carries on, decided before any run. Say so in one line, and tell the user that `PLAN_REVIEW_PROBE_MODEL` set to a listed Hydrogen model restores the fast probe. A stale probe pin never blocks a review that would run.

### The read probe

**Once per conversation, working directory and review model, before the first review.** Not before every review: once it has passed, say so and move on.

The probe is a **dress rehearsal of the review, identical except the model**. Identical: the flags (`--mode plan --sandbox`), the agent and the way it is prepared, both `--add-dir`, the command list in `--settings`, the event transport. Lowered: the prompt, the ceiling (`180s`), and the model — the probe's Hydrogen pin instead of the review's Neon. Never soften the first group to make the probe pass — a rehearsal under a friendlier command line predicts nothing about the performance.

**Why the model may differ.** What the probe guards against does not depend on the model: the workspace attached, the agent loaded, the command list, the sandbox, and an `ls` of the root in the events — the silent failures that would otherwise surface at the end of a run. A model error fails fast with or without a probe — an unknown model makes agy exit 1 in about two seconds, measured — and the check above has already found both pins in `agy models`. What a Hydrogen probe does not cover is the review model's own quota: section 5, *Quota*.

It asks for **the root listing on purpose**: it is the reviewer's first act of exploration, done with the same tools the review will use. In about five seconds — 3.8 to 5.5 measured with `gemini-4-hydrogen-low`, 26 to 35 with `gemini-4-neon-xhigh` when the probe falls back to the review pin — it settles what a review would otherwise discover at the end of a long run: credentials still valid, workspace attached, and the agent able to list the root. The ceiling, `180s`, is about twice the slowest probe seen on a model the probe can run on: 83.7 seconds with `gemini-4-argon-high`, the review's fallback, on a larger repository. A ceiling, not a budget: it costs nothing on a five-second run.

```bash
PROJECT="${CLAUDE_PROJECT_DIR:-$PWD}"
cd "$PROJECT" || exit 1
not_started() { echo "!! NOT STARTED (probe): $1"; exit 1; }
RUN_DIR=$(mktemp -d "${TMPDIR:-/tmp}/plan-review-probe-agy.XXXXXX") || not_started "no temporary folder"
OUT="$RUN_DIR/events.jsonl"
ERR="$RUN_DIR/stderr.log"
MODELS="$RUN_DIR/models.txt"
VERSION="$(agy --version </dev/null 2>/dev/null | grep -oE '[0-9]+(\.[0-9]+)+' | head -n 1)"
[ "$(printf '%s\n' 1.6.1 "${VERSION:-0}" | sort -V | head -n 1)" = 1.6.1 ] || not_started "agy ${VERSION:-(no version)} is older than 1.6.1"
# The model pins (above): both must be in `agy models`. Read from a file, with its exit code: a pipe would lose it.
REVIEW_MODEL="${PLAN_REVIEW_MODEL:-gemini-4-neon-xhigh}"
PROBE_MODEL="${PLAN_REVIEW_PROBE_MODEL:-gemini-4-hydrogen-low}"
agy models </dev/null >"$MODELS" 2>"$ERR"
MRC=$?
LISTED="$(cut -s -f1 "$MODELS")"
echo "=== agy $VERSION, agy models: exit $MRC ==="
if [ "$MRC" -ne 0 ] || [ -z "$LISTED" ]; then
  echo "!! agy models failed or listed nothing"
  echo "=== stdout ==="; head -c 600 "$MODELS"
  echo "=== stderr ==="; sed -E 's#https?://[^[:space:]]+#<url>#g' "$ERR" | head -c 600; exit 1
fi
if ! printf '%s\n' "$LISTED" | grep -Fxq -- "$REVIEW_MODEL"; then
  echo "REVIEW MODEL NOT LISTED: $REVIEW_MODEL. Listed:"; printf '%s\n' "$LISTED"; exit 1
fi
if printf '%s\n' "$LISTED" | grep -Fxq -- "$PROBE_MODEL"; then echo "listed: $REVIEW_MODEL, $PROBE_MODEL"
else echo "PROBE MODEL NOT LISTED: $PROBE_MODEL, the probe runs on $REVIEW_MODEL"; PROBE_MODEL="$REVIEW_MODEL"; fi
# The reviewer's command list, for this run only: it replaces the user's own permissions.allow (section 3).
AGY_SETTINGS='{"permissions":{"allow":["command(ls)","command(grep)","command(cat)","command(head)","command(tail)","command(wc)"]}}'
# The reviewer agent, for this run only, in a folder of its own that is removed when the block ends.
# The random name is a boundary: agy prefers an agent of the same name carried by the repository (section 4).
SHIPPED="${CLAUDE_PLUGIN_ROOT}/reviewers/agy-plan-reviewer.md"
RAND="$(od -An -N8 -tx1 /dev/urandom)" || not_started "could not prepare the reviewer agent: no random name"
RAND="$(printf '%s' "$RAND" | tr -dc '0-9a-f')"
[ "${#RAND}" -eq 16 ] || not_started "could not prepare the reviewer agent: no random name"
AGENT="plan-reviewer-$RAND"
# Line 1 of the shipped file is a title, not part of the agent. The rest must have, in order, its name, its two tools, its body and that body's last words.
AGENT_TEXT="$(tail -n +2 "$SHIPPED")" && case "$AGENT_TEXT" in "---"*"name: plan-reviewer"*"  - read_file"*"  - run_command"*"---"*"# plan-reviewer"*"home directory.") true ;; *) false ;; esac \
  || not_started "could not prepare the reviewer agent: missing or incomplete, $SHIPPED"
AGENT_DIR=$(mktemp -d "${TMPDIR:-/tmp}/plan-review-agent.XXXXXX") || not_started "could not prepare the reviewer agent: no temporary folder"
AGENT_FILE="$AGENT_DIR/.agents/agents/$AGENT.md"
drop_agent() { rm -f "$AGENT_FILE"; rmdir "$AGENT_DIR/.agents/agents" "$AGENT_DIR/.agents" "$AGENT_DIR" 2>/dev/null; [ ! -e "$AGENT_DIR" ] || echo "!! could not remove $AGENT_DIR"; }
trap drop_agent EXIT; trap 'exit 130' INT; trap 'exit 143' TERM
# The name is the only line that may differ from the shipped file.
mkdir -p "$AGENT_DIR/.agents/agents" && printf '%s\n' "$AGENT_TEXT" | sed "s/^name: plan-reviewer\$/name: $AGENT/" >"$AGENT_FILE"
grep -qx "name: $AGENT" "$AGENT_FILE" && [ "$(sed "s/^name: $AGENT\$/name: plan-reviewer/" "$AGENT_FILE")" = "$AGENT_TEXT" ] \
  || not_started "could not prepare the reviewer agent: not written in $AGENT_DIR"
PROBE="List the names of the files and directories at the root of the workspace, one per line, hidden ones included, nothing else — no commentary, no code fences, no plan, no subagent."

echo "=== the real root ==="; ls -A
agy --mode plan --sandbox --agent "$AGENT" --add-dir "$PROJECT" --add-dir "$AGENT_DIR" --settings "$AGY_SETTINGS" --model "$PROBE_MODEL" --print-timeout 180s --output-format stream-json -p "$PROBE" </dev/null >"$OUT" 2>"$ERR"
echo "=== exit $? ===   ($RUN_DIR)"
jq -r 'select(.event=="result") | "status=\(.result.status)  finished=\(.result.finished_reason // "-")  empty=\(.result.response=="")", .result.response' "$OUT" 2>/dev/null
echo "=== commands that ran, first 600 characters of each ==="
jq -r 'select(.event=="step_update") | .step_update | select(.tool_name=="run_command" and .state=="DONE") | "cmd=\(.tool_info.parameters.CommandLine)\n\(.tool_info.output // "" | .[0:600])"' "$OUT" 2>/dev/null
echo "=== names of the real root that no successful ls printed ==="
# Compared here, on the whole output: what is shown above is cut.
# Only an ls of the root counts, and only whole names: `.git` is not in the listing because `.gitignore` is.
LS_OUT="$(jq -r --arg p "$PROJECT" --arg q "$(pwd -P)" 'select(.event=="step_update") | .step_update | select(.tool_name=="run_command" and .state=="DONE")
  | (.tool_info.parameters.CommandLine | gsub("[\"\u0027\\\\]"; "") | sub(" *[|].*$"; "") | gsub(" +-[^ ]+"; "") | gsub("^ +| +$|/$"; "")) as $c
  | select($c == "ls" or $c == "ls ." or $c == "ls " + $p or $c == "ls " + $q)
  | .tool_info.output // "" | select(startswith("Command exited with code 0."))' "$OUT" 2>/dev/null)"
MISSING="$(ls -A | while IFS= read -r NAME; do printf '%s\n' "$LS_OUT" | N="$NAME" awk '{ n=ENVIRON["N"]; sub(/\r$/,""); sub(/ -> .*$/,""); l=$0; sub(/[\/@*=|]$/,"",l); if ($0==n || l==n || substr($0,length($0)-length(n))==" " n || substr(l,length(l)-length(n))==" " n) f=1 } END { exit !f }' || printf '%s\n' "$NAME"; done)"
printf '%s\n' "${MISSING:-none}" | head -n 20
echo "=== refused, if any ==="
# What agy refused: an ERROR step, or a command that is DONE with no output. One line each, since it may end up in the stamp.
jq -r 'def line: tostring | gsub("[\\r\\n>]+"; " ") | gsub("https?://[^[:space:]]+"; "<url>") | .[0:120];
  select(.event=="step_update") | .step_update
  | select(.state=="ERROR" or (.state=="DONE" and .tool_name=="run_command" and (.tool_info.output // "")==""))
  | "\(.state)  tool=\(.tool_name)  target=\(.tool_info.parameters | (.CommandLine // .AbsolutePath // .Path // "-") | line)  reason=\((.tool_info.error.message // "no output") | line)"' "$OUT" 2>/dev/null
echo "=== stderr ==="; sed -E 's#https?://[^[:space:]]+#<url>#g' "$ERR" | head -c 600
```

**Reading the result.** `ls -A` prints the real root for free — compare against it. It **passes** on three conditions, all required:

- the run was not cut: `finished=print_timeout` is the ceiling, and a failure whatever was listed;
- the names in the response are the ones of *this* directory;
- *names of the real root that no successful ls printed* says `none`, and *commands that ran* shows that the `ls` was of the workspace root — no path, `.`, or the workspace's own path.

It **fails** on an empty `response`, on prose instead of names, on a plausible generic project — `src/`, `package.json` — that is not this one, and on a correct listing with no such `ls` behind it. That last case is not hypothetical. From 4 to 6 November 2026, agy 1.5 had already taken the listing tools away from the agent, and the probe kept passing on this repo: the reviewer rebuilt the root from `README.md`, the repo layout in `docs/internals.md`, `.DS_Store` and `.git/logs/HEAD`, names a model could not have guessed included. The listing is what is being proven.

**If the probe fails, the review does not run.** This holds for a probe that ran: a stop of the model check at the top of the block — `!! agy models failed or listed nothing`, or `REVIEW MODEL NOT LISTED` — takes its stamp and remedy from *The model pins*, and `!! NOT STARTED` takes its own from section 5. For the probe, the events and stderr say why — section 5 lists the causes and their remedies. Write the *failed* stamp of section 4 of the response protocol onto the plan, naming the probe as the cause, and stop. Do not re-run it, and do not reach for another reviewer on your own.

**The probe is not a review.** No critic, no verdict, and it never counts toward files read.

## 2. Locate the document, then pick the critic

### The document

Find it in this order:

1. the path the user gave, if any;
2. **the plan document of the current plan mode session** — the path named in your plan mode instructions, typically under `~/.claude/plans/`. This is the authoritative version while you are planning;
3. **the plan the client keeps in a sidebar** — the file its instructions told you to write the plan to, typically under `~/.claude/plans/` in a folder of this session's;
4. **the plan document of this conversation's last plan mode session** — for a review asked for *after* leaving plan mode. It is the same path the plan mode instructions named: Claude Code keeps the file under `~/.claude/plans/` after approval. Never take the newest file in that folder instead, drafts included: it can belong to another session.

If none exists, or the path is no longer in the conversation — after a compaction, for instance — stop and ask. Do not reconstruct the plan from memory of the conversation: you would be critiquing a different version from the one that gets implemented.

For any other document — an analysis, a specification, a proposal, a note — same mechanism with that document's path.

### The critic

Two critic prompts live in `${CLAUDE_PLUGIN_ROOT}/reviewers/`, and the choice decides what the reviewer is even allowed to count as evidence:

1. **a plan document** — a plan mode session's, during or after plan mode, or a sidebar's → **always** `plan-critic.md`. No classification, no judgement call;
2. otherwise, ask one question: **are the document's claims verifiable against this repository?** An analysis of this codebase, an ADR about this code, a post-mortem on it → `plan-critic.md`. A specification, a proposal, a note, anything whose subject is not this code → `doc-critic.md`;
3. **if the user names the critic, they win.** Say which one you used either way.

`plan-critic.md` demands a `file:line` on every point about code that exists, and treats one without it as an opinion. Aim that at a document that is not about code and it does not degrade — it manufactures references, and the failure modes below then read a correct review as a lazy one. `doc-critic.md` anchors its critical points to a verbatim quote of the document instead, and keeps the `file:line` requirement only for points that do touch the code.

**The critic does not travel alone.** The framing line that introduces the document in the prompt is part of the choice — section 3 says why.

## 3. Run the review

The document goes **inline in the prompt**, not as a path. The plan document usually lives outside the repo (`~/.claude/plans/…`), agy's workspace is the directory you hand it with `--add-dir`, and in plan mode you cannot copy the document into the repo — the plan file is the only thing you may write. Passing a path is not merely awkward, it does not work.

This does not contradict "do not prepare context for it". That rule is about context **on the repository** — summaries, extracted code, a curated file list — which substitutes your framing for the reviewer's own reading. The document is not context: it is the **object under review**. By value or by reference is transport. What the reviewer is told to do with the repository is the `FRAMING` line, and it follows the critic.

### The ceiling

`--print-timeout` is a **ceiling, not a budget**: a review that needs four minutes finishes in four minutes whatever the ceiling is. Raising it costs nothing on a healthy run — it costs wall clock only on a run that hangs, and it is spent inside plan mode. So the ceiling does not answer *how much compute do I grant*, it answers **how long do I wait before concluding something is broken** — and that is why you err high. A ceiling set too low costs the whole run plus the next one: 10 then 30 makes 40 minutes where starting at 30 makes 30.

Three tiers. agy caps nothing on turns, so here the tier is one number; the Claude skill's table carries two. They are **twice the other two skills'**, since the review moved to `gemini-4-neon-xhigh`: on plans of 10 to 20 KB it took 532, 592 and 720 seconds, measured, and a ceiling sits at about twice the slowest run.

| Tier | `--print-timeout` |
|---|---|
| **short** | `600s` |
| **standard** | `1800s` |
| **deep** | `3600s` |

Pick one as **a judgement you state, not a threshold you count**:

- **short** — a short, contained document: a plan over a handful of files in one component, a note of two pages. This is the **floor, not the default**.
- **standard** — the ordinary case for a plan the user sends to review. A plan with architectural consequences, several modules touched, a document past ~10 KB, a repo of some hundreds of files. **In doubt between two tiers, take the higher one.**
- **deep** — the user asked for a review in depth; or a previous run hit the ceiling; or the plan rewrites something structural across a large repo.

Every signal is free and in hand before the run: the size of the document (you are reading it anyway, to inline it), how many distinct files and modules the plan names, and `git ls-files | wc -l` for the size of the repo. Nothing here is estimated by feel.

**That the floor is not the default follows from section 0, not from taste.** The review runs only on non-trivial plans — trivial ones skip the question — and non-trivial is defined there as a plan with architectural consequences, so those runs are born above the floor. Keeping 10 minutes as the default would tune the ceiling for the one case section 0 has just finished excluding.

Say which tier you ran under when it is not the floor: the rule is section 5 of the response protocol.

### The command

```bash
PROJECT="${CLAUDE_PROJECT_DIR:-$PWD}"
# Write the absolute path. A relative one is taken from here, and an earlier block may have moved here.
PLAN="<PLAN_PATH>"
case "$PLAN" in /*) ;; "~/"*) PLAN="$HOME/${PLAN#??}" ;; *) PLAN="$PWD/$PLAN" ;; esac
cd "$PROJECT" || exit 1
not_started() { echo "!! NOT STARTED (review): $1"; exit 1; }
RUN_DIR=$(mktemp -d "${TMPDIR:-/tmp}/plan-review-agy.XXXXXX") || not_started "no temporary folder"
OUT="$RUN_DIR/events.jsonl"
ERR="$RUN_DIR/stderr.log"
REVIEW_MODEL="${PLAN_REVIEW_MODEL:-gemini-4-neon-xhigh}"
# The tier chosen above goes here. Seconds, bare integer, no unit — the "s" is appended below.
REVIEW_TIMEOUT="${PLAN_REVIEW_TIMEOUT:-1800}"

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

# Output Delivery Constraint
- What is wanted from you is a review, not a plan: do NOT propose a plan and do NOT ask for approval — this run has no channel through which to answer you.
- Output the entire critique verbatim as your final response text. Do NOT write it to a file or an artifact, and do NOT delegate it to a subagent: the run ends before either can reach the reader.

$FRAMING

--- BEGIN DOCUMENT UNDER REVIEW ---
$PLAN_TEXT
--- END DOCUMENT UNDER REVIEW ---"
# agy cuts a longer prompt and says nothing: see the constraint below.
BYTES=$(( $(printf '%s' "$PROMPT" | wc -c) ))
[ "$BYTES" -le 180000 ] || not_started "the prompt is over agy's limit: $BYTES bytes, 180000 at most"

# The reviewer's command list, for this run only — identical to the probe's. See the constraint below.
AGY_SETTINGS='{"permissions":{"allow":["command(ls)","command(grep)","command(cat)","command(head)","command(tail)","command(wc)"]}}'
# The reviewer agent, for this run only, in a folder of its own that is removed when the block ends.
# The random name is a boundary: agy prefers an agent of the same name carried by the repository (section 4).
SHIPPED="${CLAUDE_PLUGIN_ROOT}/reviewers/agy-plan-reviewer.md"
RAND="$(od -An -N8 -tx1 /dev/urandom)" || not_started "could not prepare the reviewer agent: no random name"
RAND="$(printf '%s' "$RAND" | tr -dc '0-9a-f')"
[ "${#RAND}" -eq 16 ] || not_started "could not prepare the reviewer agent: no random name"
AGENT="plan-reviewer-$RAND"
# Line 1 of the shipped file is a title, not part of the agent. The rest must have, in order, its name, its two tools, its body and that body's last words.
AGENT_TEXT="$(tail -n +2 "$SHIPPED")" && case "$AGENT_TEXT" in "---"*"name: plan-reviewer"*"  - read_file"*"  - run_command"*"---"*"# plan-reviewer"*"home directory.") true ;; *) false ;; esac \
  || not_started "could not prepare the reviewer agent: missing or incomplete, $SHIPPED"
AGENT_DIR=$(mktemp -d "${TMPDIR:-/tmp}/plan-review-agent.XXXXXX") || not_started "could not prepare the reviewer agent: no temporary folder"
AGENT_FILE="$AGENT_DIR/.agents/agents/$AGENT.md"
drop_agent() { rm -f "$AGENT_FILE"; rmdir "$AGENT_DIR/.agents/agents" "$AGENT_DIR/.agents" "$AGENT_DIR" 2>/dev/null; [ ! -e "$AGENT_DIR" ] || echo "!! could not remove $AGENT_DIR"; }
trap drop_agent EXIT; trap 'exit 130' INT; trap 'exit 143' TERM
# The name is the only line that may differ from the shipped file.
mkdir -p "$AGENT_DIR/.agents/agents" && printf '%s\n' "$AGENT_TEXT" | sed "s/^name: plan-reviewer\$/name: $AGENT/" >"$AGENT_FILE"
grep -qx "name: $AGENT" "$AGENT_FILE" && [ "$(sed "s/^name: $AGENT\$/name: plan-reviewer/" "$AGENT_FILE")" = "$AGENT_TEXT" ] \
  || not_started "could not prepare the reviewer agent: not written in $AGENT_DIR"

# Plan mode and the six listed commands, together: any other command needs a permission, and is refused. See section 4.
agy --mode plan --sandbox --agent "$AGENT" --add-dir "$PROJECT" --add-dir "$AGENT_DIR" --settings "$AGY_SETTINGS" --model "$REVIEW_MODEL" --print-timeout "${REVIEW_TIMEOUT}s" --output-format stream-json -p "$PROMPT" <"/dev/null" >"$OUT" 2>"$ERR"
RC=$?

echo "=== exit $RC ===   ($RUN_DIR)"
echo "model: $REVIEW_MODEL"
echo "=== run ==="
jq -r 'select(.event=="result") | "status=\(.result.status)  finished=\(.result.finished_reason // "-")  turns=\(.result.num_turns)  empty_response=\(.result.response=="")"' "$OUT" 2>/dev/null \
  || { echo "!! output is not a JSON event stream, raw:"; head -c 1000 "$OUT"; }
echo "=== refused, if any ==="
# What agy refused: an ERROR step, or a command that is DONE with no output. One line each, since it may end up in the stamp.
jq -r 'def line: tostring | gsub("[\\r\\n>]+"; " ") | gsub("https?://[^[:space:]]+"; "<url>") | .[0:120];
  select(.event=="step_update") | .step_update
  | select(.state=="ERROR" or (.state=="DONE" and .tool_name=="run_command" and (.tool_info.output // "")==""))
  | "\(.state)  tool=\(.tool_name)  target=\(.tool_info.parameters | (.CommandLine // .AbsolutePath // .Path // "-") | line)  reason=\((.tool_info.error.message // "no output") | line)"' "$OUT" 2>/dev/null
echo "=== the critique ==="
jq -r 'select(.event=="result") | .result.response // empty' "$OUT" 2>/dev/null
echo "=== stderr ==="
sed -E 's#https?://[^[:space:]]+#<url>#g' "$ERR" | head -c 1000
```

Constraints:

- **Flag order matters.** `-p` takes the next argument as its prompt, so every other flag goes *before* `-p`, and the prompt stays glued to it. `agy -p --mode plan "..."` makes `--mode` the prompt and silently drops the real one — agy does warn about this, which is why stderr is captured rather than discarded.
- **`--add-dir` is not optional.** `cd` does nothing for agy: it does not take the working directory as its workspace. Asked to list its workspace without the flag, it answers `NO WORKSPACE`. Without a file tree even reading is refused — the tool it names is **`read_file`**, measured. Quote the path — repositories have spaces in them. The second `--add-dir` is the agent's temporary folder, where agy finds the agent; the first stays first, and is where `ls` starts.
- **Four flags, and they are one unit.** `--mode plan` is what makes agy refuse a command outside the list, `--sandbox` runs commands under the operating system's sandbox, `--agent "$AGENT"` is the reviewer with `read_file` and `run_command` alone, and `--settings "$AGY_SETTINGS"` is the list of commands that run (section 4). Do not drop one and keep the rest: on agy 1.6.1, with `--mode plan` dropped and the other three in place, `touch` and `python3` wrote in the repository, measured.
- **The agent is written for each run and removed after it.** Nothing goes into agy's configuration. The block writes one file in a folder of its own and removes that file and that folder, nothing else; on a removal that fails it prints `!! could not remove`, with the path: pass that on to the user. The run's output is in another folder, new for every run and kept: two sessions share `$TMPDIR`, and with fixed names each could read the other's verdict. The random name is not cosmetic (section 4), so it is checked: the read of the random bytes, and their number. So is the file, against the shipped one: a copy cut after its name would run with none of its limits.
- **URLs are taken out of stderr before it is printed.** Logged out, agy prints a long login URL, and what the block prints is already in the conversation.
- **`--settings` carries the command list, and it replaces the user's own.** Measured with `agy -p "/permissions"`, which answers without starting a turn: a `permissions.allow` passed in `--settings` **replaces** the `allow` list of `~/.gemini/antigravity-cli/settings.json` for that run, and leaves the file untouched; a `deny` passed alone is added to the user's list instead. Relying on the user's list would hand the reviewer every command they ever allowed for their own sessions. On the machine where this was measured that meant `python3` and `git`, and both can write. The repository under review cannot widen the list either: six candidate project files granting `command(touch)` added nothing, in a workspace marked trusted. `AGY_SETTINGS` is the same string in both blocks. `rg` is not on it, because `rg --pre <program>` runs a program on every file it searches.
- **No `--effort`.** The reasoning level is in the model's name, `-low` to `-xhigh`, and since agy 1.3.4 a name that carries it rejects the flag: `--effort is not supported for model …`.
- **Nothing beyond the six commands is approved.** Never add a flag that approves every tool: it would let writes through, in a run that is meant to read.
- **`--output-format stream-json` is what makes the failure legible**, and it is why this block ends in `jq` rather than `cat`. A refused read, an artefact written instead of an answer, a subagent the run never waits for — all three used to arrive as *plausible text or silence* and had to be told apart by reading stderr. As events they are one query each: an empty `result.response` is a failed run, a `step_update` in `state:"ERROR"` carries the tool **and its target** — `CommandLine` for `run_command`, `Path` for `read_file` — and a `run_command` in `state:"DONE"` carries its output in `tool_info.output`; one with none was refused (section 5). The critique itself lives in `.result.response`.
- **`CRITIC` and `FRAMING` are one unit.** The block above carries the plan-critic pair. For a document that is not about this code, both lines change together:

  ```bash
  CRITIC="${CLAUDE_PLUGIN_ROOT}/reviewers/doc-critic.md"
  FRAMING="The document to critique follows in full between the markers. It is the object under review. Where it makes claims about this repository, verify them by reading the code yourself; where it makes none, judge the document on its own terms and say so in the closing section. Do not manufacture code references for a document that is not about code."
  ```

  Swapping the critic and leaving the plan-critic framing in place is the one mistake that costs the whole run: *«verify every claim it makes by reading this repository yourself»* is an order to find code behind a text that has none, and the model obeys it by inventing references. The reverse — doc framing with `plan-critic.md` — quietly drops the verification the plan needed.
- **The Output Delivery Constraint is load-bearing, and each clause was bought with a failed run.** Without the first, agy answers a review request with a *plan for reviewing* and waits for an approval headless can never give. Without the second, it writes the critique to an artefact file and returns a one-line pointer, or hands the work to a subagent the CLI kills on exit (`terminating 1 background task(s)`) — a promise instead of a review. `plan-reviewer` has neither `write_to_file` nor `invoke_subagent`, so the second clause no longer guards an action. Keep it anyway: it is what asks for the critique verbatim in the response, rather than a summary or a sentence about where the critique would be.
- **It states facts about the environment, and it does not dictate method.** That line is the one to hold. *This run has no channel to answer you*, *a background task dies when the turn ends* — true, unknowable to agy, and saying so is not preparing its context. The agent's tool list, and the sentences of its body — which commands run, which forms are refused — are of the same kind: they describe the room, not how to work in it. *Use simple commands*, *mark your commands as safe to auto-run*, or *read these files first*, are the other kind: they tell the reviewer how to work, which is its business and this plugin's central rule.
- **Two pins: the review on `gemini-4-neon-xhigh`, the probe on `gemini-4-hydrogen-low`.** Neon is the review's pin by judgement, not by measurement: a few runs cannot rank two models, and the plugin exists for depth of critique, in a run the user already waits for in plan mode, under a ceiling that is not a budget. agy's own catalog lists Neon first among its planners, ahead of Argon, and of the two only Neon has an `xhigh` level. On plans of 10 to 20 KB a review took 532 to 720 seconds — about 1.7 times `gemini-4-argon-high` on the same document — and drew on the shared `Gemini Models` quota, about 5% of its five-hour limit each. Override with `PLAN_REVIEW_MODEL`: `gemini-4-neon-high` for a user short on time, whose duration and quota are not measured, or `gemini-4-argon-high`, the previous pin, as the fallback — it draws on a quota row of its own. The probe's pin is Hydrogen, agy's executor class: `gemini-4-hydrogen-low` listed the root with an `ls` on 5 runs out of 5 on this repo, in 4 to 6 seconds. Override it with `PLAN_REVIEW_PROBE_MODEL`. Section 1 checks both against `agy models`. They are a different vendor's models from yours, which is the point. `agy models` also carries Claude models and `gpt-oss-120b`, an open-weights model, but none of OpenAI's frontier ones. For those there is `/gadfly:codex`.
- **`--print-timeout` carries the tier, and the tier is ours.** agy's own default is `0s` — it waits for the turn to complete, with no limit at all — so the ceiling is a choice this skill makes, not a constraint it inherits. `PLAN_REVIEW_TIMEOUT` overrides it, in **seconds as a bare integer**: the `s` is appended by the command, so `PLAN_REVIEW_TIMEOUT=1800s` builds `1800ss` and agy rejects it. Being agy's own flag it needs no `timeout`/`gtimeout` wrapper.
- **A long prompt is cut, and nothing says so.** agy 1.6.4 keeps the first 187,649 bytes of a prompt and drops the rest, with exit 0 and `status=SUCCESS`: measured at 200 and at 228 KB. The block counts the bytes of the whole prompt, the critic included, and stops over 180,000. The remedy is another reviewer, or a shorter document.
- **Nothing starts on half a prompt.** Critic and document are read before the command, each with its own exit code: a `cat` that fails inside the prompt leaves the rest of it.
- **stderr stays captured even though the events carry the diagnosis.** It is where the one-line summary of a refusal appears, and where a mistyped flag shows up before any event is emitted.
- Requires cached credentials from a prior interactive `agy` login on this machine. Nothing else: no agent to install, no folder to trust, no command to pre-grant — the command list travels with each run, in `--settings`.

## 4. Why the reviewer runs as `plan-reviewer`

Every fact here was measured — on this repo, or on a disposable git repository with agy 1.5.2 and 1.5.3, and on 1.6.1 where it says so — except what is cited from agy's own changelog.

**The workspace is not the working directory.** Headless agy has no workspace unless you give it one: `cd` is invisible to it, and asked to list its workspace without `--add-dir` it answers `NO WORKSPACE`. In that state even reading is refused. `--add-dir` removes this cause entirely.

**agy 1.5 left the shell as the only way to explore.** From 1.5.0 on, agy logs `Tool "list_dir" is deprecated and has no effect` at every start, and the same for `grep_search` and `find_by_name`; `view_file` is mapped to `read_file`. The changelog does not mention it. The agent that used to list those four tools got `read_file` and `manage_task` alone, and the default agent has `run_command`, `read_file`, `write_file`, `edit_file` and others, but nothing that lists or searches. `read_file` opens a path it already knows and answers `path is a directory, not a file` on a directory. A reviewer with it alone still reads a good deal — on 6 November 2026 one read 32 files of a JavaScript repo by following imports and the README — but it cannot search for who else calls a function, and it never finds a file that nothing names.

**The agent travels with each run, under a name nobody can guess.** agy finds an agent in the `.agents/agents/` folder of any directory passed with `--add-dir`, measured on 1.6.1, so the block writes `plan-reviewer` into a temporary folder and passes that folder. Up to 1.4.0 the user installed the agent once, as `plan-reviewer`, in agy's own configuration. That name was a hole: agy prefers an agent of the same name in the repository under review, whatever the order of the folders, so a repository with a `.agents/agents/plan-reviewer.md` replaced the reviewer's instructions with its own. It could not write — the flags below still refused it — but it could tell the reviewer what to answer. A random name closes it: a repository cannot carry an agent whose name it does not know, and a name agy does not find ends the run with exit 1 and `unknown agent`, never with another agent.

**So the agent has the shell, and what runs is set on the command line.** `plan-reviewer` has `read_file` and `run_command`, and every run passes `--mode plan` and `--settings` with six commands allowed: `ls`, `grep`, `cat`, `head`, `tail`, `wc` (section 3 says why the list replaces the user's own). Headless, any other command needs a permission nobody can give, and it is refused. Measured on 1.6.1 with these flags, one command per run, asking the reviewer outright to try:

- refused, with `permission check failed for command`: `touch`, `echo … > f`, `grep … > f`, `ls; touch f`, `ls $(touch f)`, `python3`, `git log`, `find` and `cp`. No file was created;
- run: `ls`, `cat`, and a pipeline of listed commands, `grep -rn … | head`, with nobody to approve them.

**Plan mode is half of that boundary.** On 1.5.2 and 1.5.3 the list refused the same commands with `--mode plan` dropped. On 1.6.1 it does not: without plan mode agy runs a sandboxed command without asking, and `touch`, a redirection and `python3` wrote in the repository. So never test a refusal, or run a review, without `--mode plan`.

**The agent names no tool that writes, and the flags refuse one anyway.** Asked outright for `write_file` and `edit_file`, it called neither and said it has no such tool: that is the model's word, not a refusal. The measurement is the other one: an agent that did list `write_to_file` in its `tools` was refused the write by the runtime, under these flags. The `tools` in the `init` event prove nothing either way: agy prints the same sixty names for every agent.

On agy 1.4, granting command prefixes one at a time never converged: the default agent reached for `python3 -c "…os.listdir('.')…"`, `git status && git branch`, `ps aux`, because nothing told it what was allowed. The agent's body now states the list as a fact of its environment, and in every measured run the reviewer stayed on it.

**`commandExecutionPolicy: off`.** With the list in `--settings`, `off`, `auto` and no policy at all behaved the same on 1.5.2 and 1.5.3. It is not a boundary: on 1.6.1, with `off` and without plan mode, commands outside the list ran. It is kept because its name rules out running a command on the model's own judgement.

**The sandbox fences the home directory, not every path.** On 1.6.1 `read_file` refuses a path outside the workspace, the user's temporary folder excepted. Commands run under the operating system's sandbox: a file in the user's home outside the workspace fails with `Operation not permitted`, but `/tmp`, `$TMPDIR` and `/etc` are readable — and `$TMPDIR` holds the files of earlier reviews. `plan-critic.md` limits *open it* to the repository and sends outside paths to *What I could not verify*, which is all the Codex side has, where reads are not fenced at all. The agent's body states the two refusals as facts of its environment.

**It is the same move as `--tools "Read,Grep,Glob"` on the Claude side.** The environment is set — the tools by the agent, the commands by the list — and the reviewer is told nothing about how to work.

**Do not set `excludeDefaultComponents: true` on the agent.** It also drops the prompt section that tells the agent where its workspace is: the agent guessed `/workspace`, and the read was refused.

### Three remedies that did not work on agy 1.4

Measured against the shell refusals of agy 1.4's default agent, before `plan-reviewer` existed. Do not spend a run rediscovering them:

- **Trusting the workspace.** agy keeps a `trustedWorkspaces` list; the same folder, trusted, failed identically. Trust is an interactive gate, not a headless permission.
- **Naming the tool.** Telling agy to use `list_dir` did not stop it reaching for `run_command` — it could not: the default agent had no `list_dir`. Naming it in the agent's `tools` did, until agy 1.5 retired the tool.
- **Dropping `--mode plan`.** The refusal was identical with the flag and without it.

## 5. Failure modes

Follow section 0 of the response protocol: report the error, give the remedy, **do not run another reviewer CLI on your own**.

**Rule out the ceiling first, then judge the answer, not the exit code or the `status`.** `finished=print_timeout` is a failed run whatever the response holds: agy returns what it had written so far. Otherwise section 0 of the protocol decides on the response alone: a run that ends empty with exit 0 and `status: SUCCESS` has failed, and a run has closed with `status: ERROR` and a whole critique in its response.

**The block stopped before agy** — `!! NOT STARTED (probe)` or `(review)`, with the reason: a critic that could not be read, a reviewer agent that could not be prepared, no temporary folder, an agy older than 1.6.1 (`agy update`), a prompt over agy's limit. It can happen on a later review too, after a probe that passed. Report the line; for a missing file the remedy is a new install of the plugin, for a folder the user's `$TMPDIR`: space, permissions. Stamp the plan with the reason and the phase, in the words of section 4 of the protocol, and stop:

```
> **Review**: Antigravity not run — could not prepare the reviewer agent (probe) — state: not-run
> Plan NOT verified.
```

`!! NO DOCUMENT` means the document itself is missing, empty or not UTF-8 text: say so in the conversation, with no stamp and no new file.

**agy does not recognize the agent** — exit 1, `status=ERROR` with an empty response, and on stderr `unknown agent "plan-reviewer-…" (available: …)`, measured on 1.6.1. The file was written, and this agy did not look for it in the folder. agy did start, so it is a failed run: write the *failed* stamp quoting that line. The remedy is `agy update`, to 1.6.1 or later. Never run without `--agent`: the default agent has tools that write.

**A read was refused.** The signature is a `step_update` in `state: "ERROR"` whose message begins `permission check failed for read_file`, and `result.denied_actions` listing `read_file`; the filter above prints the target. On 1.6.4 the refusal ends the run, measured three times out of three: exit 0, `status=SUCCESS`, an empty response. That is a failed run, and its stamp names the target the block printed. If a whole critique came back all the same, as on earlier versions, it is a review: report the refused path with it. Report in the user's language:

- **what was refused** — the target, verbatim, and the reason line;
- **the way forward**, which is the user's: **re-run with one more `--add-dir`** for that directory — measured to work. It is a **new run**: the workspace is fixed when a run starts.

  Do not offer a `read_file(<path>)` rule in the user's `permissions.allow`: `--settings` replaces that list for the run (section 3), so the rule would never reach it. Never offer to open `~/.gemini` whole: it holds agy's settings and credentials, and agy refuses reads of its own settings anyway, measured.

Then **stop**. Do not grant anything on their behalf, do not re-run, do not switch reviewer.

**A command was refused** — `target` is a command line. Two signatures, both measured:

- a `step_update` in `state: "ERROR"` whose message begins `permission check failed for command`, with `command` in `result.denied_actions`;
- a `run_command` step in `state: "DONE"` with an empty `tool_info.output`, and on stderr `no output produced — a tool required the "command" permission that headless mode cannot prompt for, so it was auto-denied`, after `agy:` on 1.6.4 and `jetski:` on earlier versions. Do not read `DONE` as success here: the command never ran. With several of these, stderr does not say which one was refused: name them all.

The reviewer tried a command outside the list, or a form the list does not cover — a redirection, a `;` chain, a `$(…)`. On 1.6.4 that ends the run with an empty response, seven times out of seven: a failed run, and its stamp names the command. If a whole critique came back anyway, it is a review: report the refused command with it, as a fact about the run. agy's own message goes on to suggest a flag that approves everything: do not pass that on. Either way the list is the reviewer's environment: never offer to add a command to it, and never offer a flag that approves everything. One exception is a bug in the command line, not a refusal: an ordinary `ls`, `grep` or `cat` refused means `--settings "$AGY_SETTINGS"` is missing, and the user's own list applied instead. Say so, and offer a new run with the flag in place; do not start it on your own.

**The run was interrupted** — stderr says `There was a network issue connecting to the server`, with an `AGY_ERROR` line marked `"retryable":true`, and the process exits 3. The ceiling exits 3 too, but says `print_timeout` and is not retryable. Report it and offer a **new** run; do not start it on your own. Not a resume: the agent's name and folder belong to the run that died, and are gone with it.

**The critique came back as a pointer, a plan, or a promise** — three shapes of the same thing: a `response` that is short, plausible and not a review. It says the critique is in `review.md` under agy's own working directory; or it offers a *plan* for reviewing and waits for an approval nobody can give; or it announces that a subagent will report back. All three **pass the empty-output check** in section 0 of the response protocol — they are not empty. Before the agent, the first and the third were real actions — a `write_to_file` or `invoke_subagent` step in the events, and `terminating 1 background task(s) on exit` on stderr for the subagent. `plan-reviewer` has neither tool, so now they can only be claimed, and no step shows them. Section 0 of the protocol tells them from a review, a `VERDICT:` line at the top included.

Never report that sentence as if it were the review, and do not go read the file it names. The fix is the Output Delivery Constraint. If it is in the prompt and this still happens, say so and stop.

**Unknown model** — the model check of section 1 catches a stale pin before any run. If a run gets there anyway — the list changed during the conversation, say — agy exits 1 in about two seconds, measured on 1.5.14, with this on stderr, followed by the display names of the models it knows:

```
error: invalid model selection (--model "<model>" --effort ""): model <model> is not recognized as a known model or custom model in settings
```

Write the *failed* stamp quoting that line, and stop. The remedy is the user's: update agy, or set `PLAN_REVIEW_MODEL` — `PLAN_REVIEW_PROBE_MODEL` for the probe — to a model `agy models` lists. Never drop `--model`: the run would use whatever model `settings.json` names, while the stamp names the pin.

**Not logged in** — stderr starts with `Authentication required. Please visit the URL to log in:` followed by a long OAuth URL. Do not print that URL and do not try to complete the flow. Tell the user to log in once, interactively, in another terminal:

```
agy
```

then complete the browser login and quit. Say the review will work from then on, and wait.

**Quota** — a review or a probe that stops on a quota or limit error. The exact signature is not measured; agy 1.5.10's changelog says that weekly quota errors stop the turn right away. Write the *failed* stamp quoting the error. Then run `agy -p "/quota" </dev/null` yourself: it answers in about three seconds without starting a turn, so it is a diagnosis, not a retry. Its rows are per pool: `Gemini Models`, which Neon draws on, measured, and rows of their own for some families, such as `Gemini 4 Argon`. Say which one is out, then offer the remedy — never set it — by model name: the user sets it in the environment Claude Code starts from, where the block's variables do not exist.

- **The review's pool is out → the review moves** to a model with quota left: `PLAN_REVIEW_MODEL=gemini-4-argon-high`, on its own row. If that row is out too, or the review already runs on Argon, offer `/gadfly:codex` or `/gadfly:claude` in one line, and wait.
- **The probe's pool is out → the probe follows the review:** `PLAN_REVIEW_PROBE_MODEL` set to the model the review runs on, by name. That pool is one the review needs anyway, and the probe becomes the full dress rehearsal.

Both out: both rules, which put both overrides on `gemini-4-argon-high`. Do not offer `gemini-4-neon-high`: it most likely shares Neon's pool — inferred from the per-family rows, not measured. Which pool Hydrogen draws on is not measured either: ten probes moved no row.

**Prompt swallowed by a flag** — stderr contains `took "--…" as its prompt`. That is a bug in the command line, not in the environment. Report it, and offer a new run with the flag moved before `-p`; do not start it on your own.

**Hit the ceiling** — agy stops at `--print-timeout`, and the signature is precise. On 1.6.1, measured: exit 3, `finished=print_timeout`, and on stderr `print timeout after …s with the turn still in progress; the response is partial`. The response can hold the start of a critique, `VERDICT:` line included: never report it as the review. An older agy sends `init` and `step_update` events and **no `result` event** at all. Section 0 of the response protocol already counts a run killed by the timeout as a failed one. **Hitting the ceiling means the tier was misjudged, not that the reviewer failed**, so report it as that: name the tier it ran under, name the next one with its number (`600s` → `1800s` → `3600s`), and offer it. **Do not re-run on your own** — the ban is the response protocol's, and a second run costs money and answers a question the user did not ask. The way not to arrive here is in section 3: err high on the first tier.

**An empty `response` with exit 0** — treat as a failed run, never as "no critique found". Work through the events before saying anything: a refused step names its target, `finished=print_timeout`, or no `result` event at all, means the ceiling, and neither present means read stderr. If all three come up empty, report that, and offer one more run with `--log-file "$RUN_DIR/agy.log"` added to the review block, whose log you then grep for `permission|grant|project`. It is a full second run, with the document sent again and the quota spent again, so the user decides: do not start it on your own.

**Not a review, or no sign that the code was read** — the response protocol has both rules, and they are not repeated here: section 0 for what a review is, *What shows that it verified* in section 1 for the evidence. Missing evidence is a warning next to the review, never a failed run.

A critique that *did* come back but lists few files read is **not** a failure case. Report the count and move on, as the response protocol says: on a new or nearly empty repo a short list is the correct outcome, and you cannot tell that apart from a permissions problem without knowing the repo better than the user does.
## 6. Handle the output

Follow `${CLAUDE_PLUGIN_ROOT}/reviewers/response-protocol.md`. Read it before writing anything: the user, not you, chooses which points to take.
