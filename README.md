<p align="center">
  <img src="plugin/assets/icon.png" alt="" width="112">
</p>

# Gadfly

**An adversarial review system for plans: a second model checks your plan against the real code before you approve it.**

Claude Code writes a plan with you. Before you approve it, this plugin can send it to a reviewer from another vendor — Google's Gemini through Antigravity, or OpenAI through Codex — or to a second, headless Claude. The reviewer opens your repository read-only, checks the plan's claims against the code, and comes back with a verdict and a list of points. Claude proposes what to do with each point, you choose which to take, and Claude rewrites the plan on those points only.

It is not a gate. It never blocks you, never starts a review you did not ask for, and never picks a reviewer for you.

## At a glance

```mermaid
flowchart TD
    A["You and Claude write a plan,<br/>in plan mode or in a sidebar"] --> B{"The plan is ready.<br/>Send it to a reviewer?"}
    B -- "Approve without review" --> Z["You approve the plan"]
    B -- "Antigravity / Codex / Claude" --> C["The reviewer reads the plan and the repo,<br/>read-only"]
    C --> D["Verdict PASS / FAIL,<br/>each point BLOCKING, SHOULD-FIX or NOTE"]
    D -- "no points" --> Z
    D --> E["Claude proposes ACCEPT or REJECT<br/>for each point"]
    E --> F["You choose which points to take"]
    F --> G["Claude rewrites the plan on those points<br/>and stamps the outcome under its title"]
    G -- "another pass" --> C
    G -- "approve" --> Z
```

- **Three reviewers, none the default.** Antigravity, Codex or headless Claude Code; you pick one each time. A model from another vendor does not share Claude's blind spots. A second Claude does, but it checks a plan against the code just as carefully.
- **Read-only.** The reviewer cannot change anything. Each one is locked down in its own way: Antigravity runs in plan mode, with six read-only commands and nothing else allowed, Claude starts with three tools that only read and none of your settings or hooks, Codex inside the operating system's sandbox.
- **Evidence, not opinions.** A point about existing code cites a `file:line`; in a document that is not about this code, it quotes the passage it criticizes. An omission has nothing to cite: it names what is missing and what breaks without it. Every point carries a label: `[BLOCKING]`, `[SHOULD-FIX]` or `[NOTE]`. The verdict is `FAIL` if and only if at least one point is blocking.
- **A trace in the plan.** Claude is told to write a `> **Review**:` line under the plan's title, saying whether the review ran, failed or was skipped. It stays in the plan you approve.

## Install

**Requires Claude Code** on your own machine. The reviewers are command line tools that the plugin runs in your local shell, and the review loop runs in Claude Code's plan mode, or on a plan your client keeps in a sidebar. In claude.ai chat it has nothing to run them with.

```
/plugin marketplace add giuseppelanzi/gadfly
/plugin install gadfly@gadfly
```

Up to 1.4.1 the plugin was called `adversarial-plan-reviewer`. If you have it, remove it first, or every question will come twice:

```
/plugin uninstall adversarial-plan-reviewer@adversarial-plan-reviewer-marketplace
/plugin marketplace remove adversarial-plan-reviewer-marketplace
```

Then set up at least one reviewer. You only need the ones you plan to use.

| Reviewer | Command line tool | One-time setup |
|---|---|---|
| Antigravity | `agy` 1.6.1 or later (`agy update`) | Log in once by running `agy` in a terminal. |
| Codex | `codex` 0.180.0 or later (`codex update`), plus `timeout` or `gtimeout` | `codex login` |
| Claude | `claude`, already there | none |

All three also need `jq`. On macOS, `brew install jq coreutils` installs `jq` and `gtimeout`. The command the plugin runs Codex with needs a git repository: anywhere else, Codex refuses to start.

If you installed the Antigravity reviewer agent for version 1.4.0 or earlier, you can delete `~/.gemini/config/agents/plan-reviewer.md`. The plugin no longer uses it, and does not touch it.

## What changes once it is installed

The plugin is active in every repository you open with Claude Code, not only the one you install it from. It writes nothing into your projects. Three things change:

- **A question on every non-trivial plan.** When a plan is ready, Claude sums it up in a few lines — what it does, the files it touches, its algorithms or design choices — and asks: *The plan is ready. Send it to a reviewer before approving it?*, with `Antigravity`, `Codex`, `Claude` and `Approve without review`. Trivial plans get no question: a rename, a one-line fix, a mechanical edit to one file. If your client opens plans in a sidebar, the question comes in words, in the reply that announces the plan, without the summary: answer it, or start the plan and pick from the options there.
- **Plan mode, proposed.** Outside plan mode, before a non-trivial change, Claude proposes switching to plan mode. If you decline, it carries on as you asked, without a review. If you have already told it to go ahead without a plan, it does not propose it.

- **A look at the plan before it starts.** When you give a plan its go-ahead, Claude checks the line under its title. If the plan has no line, or its review failed or never started, Claude asks the question then. If you never chose the points of a review, it asks for those. A plan you chose not to review, or a trivial one, just starts.

These are instructions to Claude, not checks the plugin enforces, so Claude can miss one. If the question does not come, ask for the review yourself.

To turn all of this off for a while, disable the plugin from `/plugin`.

## What each reviewer runs

Each review is one command in your local shell. Once per conversation, folder and model, before the first review, Claude tells you what is sent and to whom, and a short check asks the reviewer to list the files in the folder Claude is working in, under the same permissions. None of these commands turns permission prompts off. A review has nobody to answer a prompt, so whatever would need one is refused. On Antigravity 1.6.4 a refused read or command also ends the review, with an empty answer: Claude reports it as failed and names what was refused.

The numbers below are the middle of three time limits (see *Customization*); the check has lower ones and, on Antigravity, a faster model. `timeout` is `gtimeout` where that is the name you have. Without either, Codex does not run and Claude runs with its limit on turns alone.

**Claude** starts a second Claude Code. The first time in a conversation, Claude shows you this command and the one of the check, and asks before running them:

```
timeout 900 claude -p --permission-mode plan --tools "Read,Grep,Glob" --strict-mcp-config \
  --setting-sources "" --no-session-persistence --max-turns 40 --output-format json "<critic + document>" </dev/null
```

It has three tools, `Read`, `Grep` and `Glob`, and none of your MCP servers. It reads no settings file, yours or the project's, so none of their hooks runs. Only what an organization manages on your machine still applies. The check has the same flags, with `timeout 180` and `--max-turns 5`.

**Codex** runs in a read-only sandbox, with approvals on and your account's connectors off:

```
timeout 900 codex exec --sandbox read-only --cd <working directory> --model gpt-6.3-astra \
  --effort xhigh --web-search disabled -c approval_policy="on-request" \
  --ignore-user-config --ignore-rules \
  --disable apps --disable plugins --disable goals --disable image_generation --disable hooks \
  --json --color never --output-last-message <file> "<critic + document>" </dev/null
```

**Antigravity** runs in plan mode and in a sandbox, as a reviewer agent that can read files and run commands:

```
agy --mode plan --sandbox --agent plan-reviewer-<random> \
  --add-dir <working directory> --add-dir <temporary folder> \
  --settings '{"permissions":{"allow":["command(ls)","command(grep)","command(cat)","command(head)","command(tail)","command(wc)"]}}' \
  --model gemini-4-neon-xhigh --print-timeout 1800s --output-format stream-json -p "<critic + document>" </dev/null
```

`--settings` allows six commands that only read, `ls`, `grep`, `cat`, `head`, `tail` and `wc`, so the reviewer can look around your repository. The list holds for that run alone, in place of your own agy list, and your agy settings are not touched. In plan mode, any other command is refused.

The agent is a small file that ships with the plugin. Each run writes it to a temporary folder, under a random name so that a repository cannot put its own in its place, and removes it at the end. If the removal fails, the command prints the path that is left.

The critic is the reviewer's instructions. It ships with the plugin in `plugin/reviewers/`, and each skill adds a few lines on how to treat the document and deliver the answer. The document is the plan, or the file, you asked to review.

## Where your data goes

The plugin has no server and collects nothing. The reviewer is a command line tool you installed, and it runs under your own account with that vendor:

- **What is sent:** the plan or document under review; the names of the files and folders in the folder Claude is working in, hidden ones included, which the first check lists whatever the document is about; and what the reviewer reads: the files it opens and the output of its searches and commands. It goes to Google for Antigravity, OpenAI for Codex, Anthropic for Claude, under the terms of your account with them. If you set one of these tools to go through another provider, it goes there.
- **What comes back to Claude Code:** from a review, the critique, the commands or reads that failed or were refused, and the start of the tool's error output. From the first check, the list of names, and on Antigravity the start of the output of each command it ran. All of it enters your conversation, and so reaches the provider your Claude Code uses, whichever reviewer you pick.
- **Where the reviewer can read:** Antigravity cannot read your home folder outside the folder Claude is working in, but it can read temporary and system folders such as `/tmp` and `/etc`. Codex can read anywhere: its sandbox blocks writes, not reads. Claude is not confined to the repository either. Beyond that, only the critic's instructions keep a reviewer inside the repository, and the first check runs without them.
- **What stays on your machine:** the reviewer's output and its event log, in a folder for each run inside your temporary folder, under names that start with `plan-review`. The plugin does not delete them, and a later review could read them. Codex and Antigravity may also keep a history of their own: Codex saves the session.
- **Repository instructions:** Codex takes the repository's `AGENTS.md` as instructions, and Antigravity `AGENTS.md` and `GEMINI.md`. The second Claude takes none: it can still open `CLAUDE.md`, as something to check the plan against.

## Usage

```
> [plan mode] design the multi-tenant schema migration
> [you and Claude discuss the plan]
> [Claude sums up the plan: what it does, the files it touches, its algorithms or design choices]
> [Claude: "The plan is ready. Send it to a reviewer before approving it?"]
> Codex
> [the critique, Claude's proposal for each point, and "which points do we take?"]
> [you pick the points; Claude rewrites the plan and asks: another pass, approve, or keep discussing]
```

You can also ask at any moment and name the reviewer: *"ask Antigravity about this plan"*, *"have Codex review the plan"*. If you ask without naming one (*"review the plan"*), Claude asks which reviewer to use. Another pass is a new review by the same reviewer, on the plan as it now stands. It does not get its earlier points: of the previous passes it sees only the lines under the plan's title. So it can raise again a point you set aside.

It works on any document, not only plans: *"review docs/auth-analysis.md"*, *"dai un'occhiata a questa specifica"*. The critic adapts to what it is reading:

| The document | What a point cites |
|---|---|
| a plan, or an analysis of this code | a `file:line` in the repository, where it is about existing code |
| a specification, a proposal, a note not about this code | a verbatim quote from the document, plus a `file:line` where it is about code |

An omission cites neither. If points come back without the evidence they need, Claude tells you which, next to the review: it checks that the evidence is there, not that it is right. You can also name the critic you want, and yours wins.

Only a plan gets the `> **Review**:` line. When you review one of your own files, the outcome is reported in the chat and nothing is written to the file. The answer comes back in the language of your conversation or document.

## The trace in the plan

A review that nobody can see might as well not have happened. So Claude is told to write the outcome into the plan itself, right under its title:

```
> **Review**: Antigravity (`gemini-4-neon-xhigh`) — VERDICT: FAIL — 11 files read — state: final
> 7 points taken (3 BLOCKING, 3 SHOULD-FIX, 1 NOTE), 1 set aside (1 BLOCKING)
> Plan rewritten on the points taken; another pass recommended (BLOCKING taken).
> Plan-Reviewed-By: Antigravity (gemini-4-neon-xhigh)
```

The `state:` says how it went:

| State | What it means |
|---|---|
| `provisional` | the review is back, you have not chosen the points yet |
| `final` | you have chosen |
| `failed` | the reviewer started and gave no review |
| `not-run` | it never started: its tool is missing, for example |
| `skipped` | you chose to go without a review |
| `trivial` | the plan was too small for the question |

`Plan-Reviewed-By:` keeps one line for each reviewer that has reviewed some version of the plan. If a reviewer fails, the plugin reports the error and stops. It never retries on its own, and it never switches to another reviewer without asking you.

Two limits. Nothing checks that Claude wrote the line: a plan without it does not tell you whether it was reviewed. And the line does not follow later changes: if you change the plan after a review, it still speaks of the version that was reviewed. Ask for another pass when the change matters.

## Customization

- **Critic prompts:** `plugin/reviewers/plan-critic.md` and `plugin/reviewers/doc-critic.md`. Every reviewer uses the same two, so you can compare reviewers on the same document. To change them, edit them in a clone or a fork and add that as the marketplace ([how](docs/internals.md#developing-it-locally)): an install from GitHub is a copy, and an update replaces it.
- **Models:** Antigravity reviews with `gemini-4-neon-xhigh` and runs its first check on the faster `gemini-4-hydrogen-low`. Codex uses `gpt-6.3-astra` at `xhigh` effort. Override them with `PLAN_REVIEW_MODEL` (for example `gemini-4-neon-high` if you are short on time), `PLAN_REVIEW_PROBE_MODEL` and `PLAN_REVIEW_CODEX_MODEL`. Claude has no model set here, and does not read your settings: it runs on Claude Code's own default, which may not be the one in your conversation. `PLAN_REVIEW_MODEL` does not apply to it; to use another model, ask for it when you ask for the review.
- **Time limits:** an Antigravity review gets 10, 30 or 60 minutes, a Codex or Claude review 5, 15 or 30, chosen from the size of the document and of the repository. Antigravity takes a prompt of 180,000 bytes at most, the critic included: over that, the review does not start. Override with `PLAN_REVIEW_TIMEOUT`, in seconds, and on the Claude side `PLAN_REVIEW_MAX_TURNS`.

Set the variables in the environment you start Claude Code from.

## Going deeper

[`docs/internals.md`](docs/internals.md) explains how it works and why:

- the review loop, and the three reviewers with their exact flags;
- the known traps, each measured on a real run;
- the design choices you might disagree with;
- how to install without the plugin system, and how to develop it locally.

## License

[MIT](LICENSE) © Giuseppe Lanzi
