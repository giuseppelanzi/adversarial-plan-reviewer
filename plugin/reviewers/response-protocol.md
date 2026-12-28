# Response protocol

Shared by the reviewer skills of the `gadfly` plugin. Applies once the reviewer's output is back.

The reviewer critiques, you propose, **the user decides**. You say what you would do with each point and why; the user chooses which points to take; you act on those and nothing else. That takes two turns, because you cannot know their choice until it arrives: **phase A** (sections 2 and 3, up to the question) right after the review, **phase B** (the rest of section 3, then sections 4 and 5) after their answer.

## Language

Write everything you produce — the proposals, the summary, any question to the user — in the language of the conversation. If that is unclear, use the language the plan is written in. Never switch to English just because these instructions are in English.

The reviewer is told to answer in the language of the document under review. If it comes back in a different language anyway, quote its points in their original wording and write your own proposals in the conversation language.

## 0. Check that a review came back

Two checks, in this order. The skills list the signatures of their own CLI; the rules are here, once.

**First the run.** It failed, whatever text came with it, if any of these hold:

- the ceiling stopped it: the wrapper's `timeout`, agy's print timeout, Claude's turn limit;
- the CLI says it failed: `.is_error` on the Claude side, any non-zero exit on the Codex side. agy is the exception: its exit code and its `status` decide nothing, since a run has reported an error with a whole critique in it;
- there is no output. For `agy`, an empty response with exit 0 is the *normal* shape of a failure, so never read it as "no critique found". For `codex`, the critique is the `--output-last-message` file, not stdout, which is the event stream.

**Then the answer.** Both critics ask for the same shape, and a review has all of it:

- the first line that is not blank is `VERDICT: PASS` or `VERDICT: FAIL`;
- the last one is `END OF REVIEW`;
- in between, at least one point, under *Critical points* or *Omissions*, or the line `No points.` — one or the other, never both;
- `FAIL` if and only if a point is `[BLOCKING]`.

A point is a numbered line that opens with its label, `N. [LABEL]`, the label in bold or not. Count only those: a critique can quote a verdict or a label, or show one in a code block, and that is not its own.

Anything else is a failed run: no `END OF REVIEW`, so the answer was cut; a verdict with nothing under it; a `PASS` with a `[BLOCKING]`, or a `FAIL` without one; `No points.` next to a point; a few words saying that the critique is in a file, or will come from another agent, `VERDICT:` line included.

**A failed run gives no review, even when it carries a critique.** Show the user what came back, as what it is. Its points are not offered for choice, and it leaves no verdict and no `Plan-Reviewed-By:` line on the plan.

A run **killed by the ceiling** is the one failure whose cause you already know: the tier was misjudged, not the reviewer. Report the tier it ran under and offer the next one — each skill's table names them. Offering is not re-running, and point 3 below still holds.

When the run failed:

1. **Say so.** Report which reviewer failed and quote the CLI's own error message, trimmed to the useful lines. Do not paraphrase it into "something went wrong".
2. **Give the concrete remedy** — the one the skill lists for that error. It is normally a command the user runs themselves in another terminal.
3. **Stop there.** Do not retry the command, do not silently work around the error, and above all **do not run a different reviewer CLI instead**. Picking the fallback is the user's call, not yours: another reviewer costs money and answers a question they did not ask. Offer it in one line, then wait.
4. **Never invent a critique.** A missing review is reported as missing.
5. **Stamp the failure on the document**, in the failed form of section 4. A failed review that leaves no trace in the plan is indistinguishable from a review that was never attempted.

## 1. Report how deep the review went

The reviewer decides on its own how much to read, and a shallow review looks exactly like a thorough one unless the reader is told what it opened.

Count the entries in the closing section — `Files read` under `plan-critic.md`, `Sources read` under `doc-critic.md`, possibly translated into the document's language — and carry that number into your summary, as a **fact, not a verdict**. A short list is often the right answer: a first plan in a new repo, a plan that genuinely touches two files. You do not know the repo better than the user does.

Three cases, not two:

- **the section is there** → the count;
- **it says that nothing was opened** → 0. Under `doc-critic.md`, for a document that is not about this repository, that is a correct outcome;
- **there is no such section** → *files read not stated*. Never write 0 for a number you do not have.

### What shows that it verified

With the document inline, a lazy reviewer can critique the text alone. So look for evidence, and report what is missing as a **warning next to the review** — never as a failed run:

- **under `plan-critic.md`**, every point about code that exists, and is not marked `[UNVERIFIED]`, needs a valid `file:line`;
- **under `doc-critic.md`**, every critical point needs a verbatim quote of the document, and one about code a valid `file:line` too;
- an omission needs neither, under both: it has nothing to cite.

A `file:line` is valid when it is well formed and its file is among the files read. One that the document already had counts as much as a new one: opening what the plan cites is the first thing the critic asks for. You are not checking that the line says what the point claims, so do not say that you did.

The warning names the points without evidence. A critique made of omissions alone, or with no points, has none to name. What is left to say there is the count: under `plan-critic.md`, when no file was opened or the number is not stated, say that nothing shows the code was read.

## 2. Phase A — propose, point by point

Report the reviewer's `VERDICT` line first, verbatim, then work through **every** point, the omissions included — `[BLOCKING]`, `[SHOULD-FIX]` and `[NOTE]` alike. A note is offered like the others: the reviewer thinks it does not change the plan, and the user may still take it.

For each point:

**Point raised**: quote it verbatim, not paraphrased into a milder version. Name the reviewer that raised it.

**Proposal**: `ACCEPT` or `REJECT`. No third option, no "partially valid".

**Consequence**: if you propose to accept, what concretely would change in the plan — not "I will take this into account". If you propose to reject, why it does not apply, with a `file:line` reference or the constraint that disproves it.

The critics number the points in one run, omissions included. If a critique starts again from 1, give every point a number of its own and show the reviewer's next to it: the user picks points by number, and two points called 1 are two different changes.

Rules:

- Do not compress the critique into a conciliatory paragraph. The user must be able to read what the reviewer said and what you propose to do with it.
- Proposing to reject is legitimate and frequent: the reviewer does not know constraints stated verbally in the conversation. But it must be argued, not waved away.
- The reviewer's verdict does not decide your proposals. A `PASS` does not oblige you to accept a `[SHOULD-FIX]`, and a `FAIL` does not oblige you to accept the `[BLOCKING]` that caused it — but proposing to reject the point that produced a `FAIL` needs a stronger argument than usual, and you say so explicitly.
- **Do not touch the plan's body in this phase.** The one thing you write into the document is the provisional block of section 4, at its head.

## 3. The user chooses, then the plan changes

### The question (phase A)

After the proposals, ask the user **which points to take**, with `AskUserQuestion` and **`multiSelect: true` written out** — the default is single choice, under which nobody can take more than one point. The tool takes **2 to 4 options per question** and at most 4 questions per call:

- **one point**: a single-choice question with two options, *take point 1* / *set point 1 aside*;
- **2 to 4 points**: one question, the label in each option's text (`[BLOCKING] 1 — …`);
- **more**: one question per label while 4 questions are enough; when they are not — even under 16 points: 5 BLOCKING, 5 SHOULD-FIX and 1 NOTE make 5 questions — lay the points out in order in **balanced** blocks, never a question with a single option (5 points → 3 + 2, not 4 + 1); a label with a single point joins another;
- **more than 16**: ask for a free answer with the numbers.

Say which points you propose to take. "None of these" takes no option of its own: the user writes it under *Other*, which the tool always offers.

**With no points raised the two phases collapse into one turn**: no question about points. On a plan, write the final stamp at once (`No points raised` / `Plan unchanged: no points raised.`), then a final question that offers only approval or more discussion: a second pass on a review with nothing in it makes no sense. On a document of the user's, report it and stop: no stamp, no question.

### What happens to the plan (phase B)

Rewrite the plan on **the points the user took, and only those**, and show the diff against the previous version. Never apply changes silently, and never act on a point they set aside — not even a little, not even when you proposed to accept it.

If, while applying a point they took, you find it is wrong after all, say so and why, instead of skipping it in silence.

Then state the outcome and ask the final question — **another pass**, **approve**, or **keep discussing**. In plan mode, approve means `ExitPlanMode`. On a plan the client keeps in a sidebar there is nothing to call: it means waiting for the user's go-ahead. Another pass goes to the reviewer of the first, with no question about which. It is a new review of the plan as it now stands: the reviewer does not get its earlier points, so do not tell the user it will check them. A different reviewer only if the user names one.

- **a `[BLOCKING]` taken** → the plan changed where it would have broken: another pass is **recommended**. Recommend it; the user decides.
- **only `[SHOULD-FIX]` or `[NOTE]` taken** → the plan is rewritten and no further pass is needed.
- **everything set aside** → say it in those words: the review changed nothing. This is a legitimate outcome and it must stay visible instead of dissolving into a reassuring summary.

`PASS` never means "proceed unchanged": points the user takes still change the plan.

One escalation, as a judgement you state rather than a threshold you count: if the points taken change the plan's *approach* rather than its details — the corrections cascade, each step dragging the next — say that the plan should be rewritten from scratch and re-reviewed, and recommend it strongly, even with no blocking point. Three fixes on a four-step plan is usually this case; three on a twenty-step plan is not. The decision is still the user's.

**When the document under review is not a plan** — a specification, a proposal, an analysis, a note — the same two phases apply, but phase B differs: there is nothing of yours to rewrite and no pass to schedule. Say, for each point taken, what you would change in the document, concretely enough to act on. Then stop: editing it is the user's call, not yours. Everything else in this protocol still holds — the binary proposal, the ban on paraphrasing a point into something milder, and the rule that "everything set aside" is said out loud rather than dissolved into a summary.

## 4. Stamp the document

The close below lives in the conversation and scrolls away. The plan document does not: it is what the user approves, and Claude Code keeps it under `~/.claude/plans/`. So the outcome goes there too, immediately after the document's `#` title.

### The grammar

One block of `>` lines. A later pass finds it, and the go-ahead for the plan reads it, by these parts, which stay in English and in this form whatever language the plan is in:

- it opens with `> **Review**:`;
- its first line ends with ` — state: <state>`, one of the six below;
- the reviewers are called `Antigravity`, `Codex` and `Claude Code`;
- the `> Plan-Reviewed-By:` lines, if any, come last.

| State | When |
|---|---|
| `provisional` | a review came back, the user has not chosen yet |
| `final` | the user chose, or there was nothing to choose |
| `failed` | the reviewer started and gave no review — section 0 |
| `not-run` | something stopped before the reviewer started |
| `skipped` | the user chose to go without a review |
| `trivial` | the plan is trivial, and got no question |

A block with no state, two of them, or one that is not in the table reads as no stamp. That is every stamp written before 2.0.0.

### The forms

**A review came back — phase A.** Provisional, so that the plan never looks unreviewed while the user chooses. It is the one change to the document in that phase:

```
> **Review**: Antigravity (`gemini-4-neon-xhigh`) — VERDICT: FAIL — 11 files read — state: provisional
> 8 points proposed (4 BLOCKING, 3 SHOULD-FIX, 1 NOTE) — awaiting the user's choice.
> Plan-Reviewed-By: Antigravity (gemini-4-neon-xhigh)
```

The same form for the other reviewers, with `Claude Code (<model>)` or ``Codex (`gpt-6.3-astra`, xhigh)``. The model is the one the review block printed, never the one you run on.

**Phase B** makes it final — one line per line of section 5's close, the same three facts, not a second summary invented for the occasion:

```
> **Review**: Antigravity (`gemini-4-neon-xhigh`) — VERDICT: FAIL — 11 files read — state: final
> 7 points taken (3 BLOCKING, 3 SHOULD-FIX, 1 NOTE), 1 set aside (1 BLOCKING)
> Plan rewritten on the points taken; another pass recommended (BLOCKING taken).
> Plan-Reviewed-By: Antigravity (gemini-4-neon-xhigh)
```

The second line takes one of four forms:

- some taken, some set aside: `7 points taken (3 BLOCKING, 3 SHOULD-FIX, 1 NOTE), 1 set aside (1 BLOCKING)`
- all taken: `8 points taken (4 BLOCKING, 3 SHOULD-FIX, 1 NOTE), none set aside`
- none taken: `No points taken, 5 set aside (2 BLOCKING, 3 SHOULD-FIX)`
- none raised: `No points raised`

The third line, one of four:

- `Plan rewritten on the points taken; another pass recommended (BLOCKING taken).`
- `Plan rewritten on the points taken; no further pass needed.`
- `Plan unchanged: every point set aside.`
- `Plan unchanged: no points raised.`

**The run failed** — section 0's case. Quote the reviewer's own error, and do not substitute a cause of your own: naming the wrong one is how a diagnosis nobody re-checks ends up stamped on every plan.

```
> **Review**: Antigravity produced no output — read_file refused: /etc/hosts — state: failed
> Plan NOT verified.
```

**The review never started.** There is no reviewer error to quote, so the block says what stopped it. Where a phase is named it is `(probe)` or `(review)`: the second can come after a probe that passed.

```
> **Review**: Antigravity not run — <what stopped it> — state: not-run
> Plan NOT verified.
```

| Reviewer | What stopped it |
|---|---|
| any | `could not read the critic (review)`; `no temporary folder (probe)` |
| Antigravity | `` `agy` not found ``; `` `agy` <version> is older than 1.6.1 ``; `` `agy models` failed: <its error> ``; `` `<model>` not in `agy models` ``; `could not prepare the reviewer agent (probe)`; `the prompt is over agy's limit (review)` |
| Codex | `` `codex` not found ``; `` no `timeout` or `gtimeout` on this machine `` |
| Claude Code | `the user did not approve the command`; `` `claude` not found `` |

`<model>` is the model the review was asked to run on — the pin, or the override. That is the case where the stamp matters most: a plan that was never verified but looks verified is worse than one that says it was not.

**No review, by choice or by size.** One line, with the reason for a trivial plan:

```
> **Review**: not run — mechanical edit to a single file — state: trivial
> **Review**: not run — the user chose to skip the review — state: skipped
```

### `Plan-Reviewed-By:`

One line for each reviewer and company that gave a review of this plan, whatever its verdict. They are the history of who has looked at some version of it, not a claim about the version you are reading.

- `> Plan-Reviewed-By: <reviewer> (<model>[, <effort>])`, with `-` for a model nobody printed.
- The company is the model's maker, by its name: `gemini…` is Google, `gpt…` OpenAI, `claude…` Anthropic, anything else unknown. It is not who receives the data: that is the CLI's vendor.
- A new review by the same reviewer with a model of the same company replaces its line. agy with Gemini and agy with a Claude model are two lines.
- A run that failed, never started or was skipped leaves the lines as they are. Of two for the same pair the last one holds; drop a line that does not have this form.
- Read the lines from the file every time you write the block, not from memory: after a compaction you may not have them.

After a review by Codex, one by Antigravity, a Codex run that failed and a review skipped:

```
> **Review**: not run — the user chose to skip the review — state: skipped
> Plan-Reviewed-By: Codex (gpt-6.3-astra, xhigh)
> Plan-Reviewed-By: Antigravity (gemini-4-neon-xhigh)
```

### Rules

- **One block only.** A later pass rewrites it and names itself (`second pass`); it does not stack. If the document already opens with a `> **Review**:` block, whatever its state, replace it.
- **What a reviewer wrote never becomes a field.** An error, a path or a command quoted in the block is one line: no line breaks, no `>`, 120 characters at most, URLs as `<url>`.
- **Which document.** This conversation's plan: the document of its plan mode session, the current one or the last, or the file where the client keeps the plan it shows in a sidebar. Never a document the user wrote themselves: for `docs/auth-analysis.md` the review is reported in the conversation only.

  **This rule keys on the document, never on the critic.** `docs/auth-analysis.md` is an analysis of this codebase, so it runs under `plan-critic.md` — and it still gets no stamp, because it is the user's file. Read the condition the other way round, as *"plan-critic ran, therefore stamp"*, and you end up writing into documents nobody asked you to touch.
- **No document, no stamp.** If the plan file is missing or empty, say so in the conversation. Do not create a file to carry the stamp.
- **The stamp does not follow the plan.** Change the plan after a review and the stamp still speaks of the version that was reviewed. When the user asks for a change that matters, say so and offer another pass.
- Everything but the parts named in *The grammar* and the `PASS`/`FAIL`/`BLOCKING`/`SHOULD-FIX`/`NOTE` labels follows the language of the document.

## 5. Close

Three lines, at the end of phase B, in this order:

1. The reviewer's verdict, which reviewer produced it, **which critic it ran under**, and how many files or sources it read. Name the **ceiling** as well when it mattered: a run above the floor tier, or a run that hit the ceiling.
2. How many points taken and how many set aside, broken down by label.
3. What section 3 decided about the plan — or, for a document that is not a plan, what you would change in it.

Naming the critic is not bookkeeping: a `plan-critic.md` run and a `doc-critic.md` run answer different questions, and a review reported without saying which one it was reads as more code-grounded than it is.

Then the final question of section 3: another pass, approve, or keep discussing.

Do not re-run the review, and do not run a second reviewer, on your own initiative. That is the user's call — including the pass a `[BLOCKING]` recommends: you say it is recommended, they decide.
