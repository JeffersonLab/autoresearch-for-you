# Advanced loop

`optimize.md` runs one goal in one autonomous run. The advanced loop is for a research program that is too large for
that: several phases over days or weeks, batch compute, real or simulated data, and a user who is away most of the
time. It is a set of prompt templates. You give them to your agent with your idea, and the agent writes the loop for
your program.

The loop has three roles:

- **The user** owns the goal, the science, the scope, the data, the budgets and git.
- **A worker** session per program does the work under a fixed protocol and writes its state to files as it goes.
- **An overseer** session wakes on a timer, opens the files behind each claim of a worker, carries the user's words
  between sessions, and runs nothing itself. A program can run without an overseer: the user then reads the state
  files and the reports directly.

## Who talks to whom

```mermaid
flowchart TD
    U["User<br/>goal, science, scope, data, budgets, git"]
    O["Overseer session<br/>wakes on a timer, opens files, runs nothing"]
    W["Worker session, one per program<br/>does the work"]
    S["Program space<br/>STATUS, LEDGER, QUESTIONS, DECISIONS, FINDINGS,<br/>timeline, expectations, the ruler's table"]
    C["Compute<br/>workstation, batch farm, GPUs"]
    R["Fresh agents<br/>cold review, pruning pass, outside models"]
    U -- "orders and answers, in chat" --> O
    O -- "the answer first, lettered questions, loop metrics" --> U
    O -- "the user's words verbatim, its own reading apart" --> W
    W -- "messages (claims)" --> O
    W -- "writes state as it goes" --> S
    S -- "files (evidence)" --> O
    W -- "jobs" --> C
    C -- "tables and logs" --> S
    W -- "a brief with numbers" --> R
    R -- "findings (data)" --> W
    U -. "reads questions and reports between runs" .-> S
```

## The files

- `worker-common.md` - the rules of every run of a worker, the same for every program. Copied unchanged.
- `worker-specific.md` - the template of a program's own file: the question, the data, the ruler, the reference
  rows, the noise and verdict rule, tune and pulse, the instruments, the phases, the budgets. Filled per program.
- `overseer-common.md` - the rules of the overseer. Copied unchanged.
- `overseer-specific.md` - the template of the overseer's current file: the programs, the user's orders verbatim,
  the state per program, what waits for the user, the next check. Rewritten at every check.
- `advanced-loop.md` - this file: what the loop is and how to use it.

A rule is written once, in the file that owns it. Common files hold what every program needs on day one. Real data
and outside models are optional sections of the program file.

## The rules in short

1. **One scoring table.** One script scores every method the same way. Reference rows (today's method, a floor, a
   ceiling) are measured first. Nothing else selects.
2. **A verdict is read in units of measured noise.** Variants and seeds run side by side. Accepted beyond twice the
   noise with the guards holding; inconclusive inside the noise.
3. **The expected gain is written before the run**, as an interval. No stated gain, no run.
4. **Pulsing.** After two tuning batches the next batch must change the structure.
5. **Real data is split** into fit, comparison and blind sets, and every reading of the comparison set is counted.
6. **An expectation file is stamped before the job.** It says what a miss will mean and is only appended to.
7. **Three readers before a decision holds:** the worker's own reading saved first, a cold review by a fresh agent,
   and outside models that get numbers only.
8. **An overseer that opens files.** A worker's message is a claim; a file is evidence. The overseer relays the
   user's words verbatim, apart from its own reading, and runs nothing.
9. **Questions only about the science, the scope and the data.** A doubt about a tool, a threshold, a rule, a budget
   or code is decided, recorded and open to veto: FIX, DECIDE, ASK, PARK, STOP.
10. **Reading proposes, measurement decides.**
11. **The loop must be able to subtract.** A recurring pass by a fresh session gives every rule and memory note one
    verdict: keep, merge, promote into a check, or retire. Files have caps, so an addition costs a removal.
12. **Instruments are tested on a known answer in Phase 0:** a planted change, a damaged input, the exact command on
    a small input. An instrument without these three rows is not read.
13. **The loop itself is measured.** Timeline lines carry tags; one script writes one row per day; one trend figure
    per week.

What always stays with the user: git, anything that leaves the machine, held-out and blind data, the budgets, the
goal, and the common rule files.

## Layout of a program

One folder per program. Every program made from these templates has the same layout, so a person or a fresh session
finds a file without asking. A folder appears with its first file: the set-up creates no empty folder.

```text
<project>/               {repo}
  README.md              for people: the question, where the state is, this layout, the start lines
  CLAUDE.md              for the harness: a map of under 40 lines (another harness has its own file name)
  <program>-loop.md      the program file, yours to review and edit
  worker-common.md       the worker's rules, an unchanged copy
  overseer-common.md     the overseer's rules, an unchanged copy
  overseer-current.md    the overseer's assignment and state
  .gitignore             environments and caches
  configs/local.yaml     machine facts: paths, the split, caps
  docs/design-notes.md   why the loop has this shape, and what the data showed at set-up
  scripts/               numbered by stage: 1xx data, 2xx reference rows, 3xx training, 4xx scoring, 7xx figures
  <package>/, tests/     code that several scripts share, and its tests
  space/                 {space}: the state of the program, listed below
  overseer-space/        {overseer-space}: the overseer's decisions, questions, timeline, loop metrics, pruning
{data}                   outside the project: converted data, models, logs; never in git
```

The set-up writes the files from `README.md` to `docs/design-notes.md` and the state files. Phase 0 writes the first
scripts, the shared code and the environment. `overseer-current.md` and `overseer-space/` exist only with an overseer;
an overseer of several programs keeps both in a folder of its own. The clone of this repository stays outside the
project: the two copied rule files belong to the program from then on.

Under `{space}`:

- `STATUS.md` - where to resume: what runs now, what is next, what waits on the user. Under 40 lines.
- `LEDGER.md` - every phase and variant: the hypothesis before the work, the outcome after. Append-only.
- `QUESTIONS.md` - every question to the user, with options, a recommendation and an `ANSWER:` line.
- `notes/DECISIONS.md` - the user's decisions in the user's words, and the defaults the agent took.
- `FINDINGS.md` - bugs and contradictions found on the way, one line each, status first.
- `timeline.yaml` - one tagged line per event: who did what, when, with which file as evidence.
- `backlog.md` - the changes still to try, ranked by expected gain. `budget.yaml` - each limit and its use.
- `inbox.md` - the overseer's briefs to the worker, when the harness has no message tool between sessions.
- `expectations/` - the stamped expectation of each batch.
- `instruments.md` - each instrument with its three tests.
- `perf/` - the ruler's table, the data manifest, `pulses.json`.
- `reports/` and `plots/` - the measured numbers and the figures, per phase.
- `notes/` - the run log, lessons (one trap per file), the retired rules.

## How to use

### What you supply

Only you know these. The agent decides everything else and records it where you can veto it.

- **The goal:** one question with a measurable answer, and what should exist at the end.
- **The data:** where it is, simulation or real, and what must stay unread (test, held-out, blind).
- **What "better" means:** the one number that says a method beats another, and what must not get worse.
- **Today's method:** what exists now. It is measured first. Say "none" for a quantity that has no method yet.
- **Budgets:** machines, compute hours (GPU-hours, core-hours), disk, a deadline.
- **What stays yours:** beyond git and everything that leaves the machine.

### The prompt

Clone this repository beside your project folder, outside it. In the project folder (a new, empty folder will do),
type:

```text
Take worker-common.md, worker-specific.md, overseer-common.md, overseer-specific.md and advanced-loop.md in
<path of the clone> as templates and write a loop for my idea in this folder.

Idea and goal: <what you want to find out or build, and who will use the result>
Data: <where it is, simulation or real, what must stay unread>
Better means: <the number that says one method beats another, and what must not get worse>
Today's method: <what exists now, or "none">
Compute and budgets: <machines, GPU-hours or core-hours, disk, deadline>
Stays mine: <additions to git and everything that leaves the machine>
Overseer: <yes or no>
```

### What the agent produces

This section addresses the agent that received the prompt above.

1. Read the five files in full before writing anything.
2. Look before you write: the project folder, and of the data the listing, the column names and one file. That file
   belongs to the training part from then on. A file that may become test, held-out or blind data is counted from the
   listing and stays unopened. Write what you opened and what it showed to `docs/design-notes.md`, with the reasons
   for the shape you give the loop.
3. Copy `worker-common.md` and `overseer-common.md` into the project folder unchanged, and record the commit of the
   clone in `notes/DECISIONS.md` (the date of the copy, when it is no git clone). The worker's rules point to the
   overseer's section on measuring the loop, also when no overseer runs. Rules change only on the user's word.
4. Choose a short program name from the idea. Write `<program>-loop.md` from `worker-specific.md`. Fill every
   placeholder from the prompt and from step 2. Delete the "Put:" and "Example:" lines and the optional sections the
   program does not need. Do not invent a number that the user must set: write `ASK` in its place and add the
   question. Keep the file under 350 lines: reasons go to `docs/design-notes.md`.
5. Create `{space}` as `space/` with its state files: `STATUS.md` (first line `PHASE0 NOT STARTED`), `LEDGER.md` with
   the Phase 0 entry, `QUESTIONS.md`, `notes/DECISIONS.md` (the user's words from the prompt as `D-user` entries,
   verbatim; each default you took as a `D-default` entry), `FINDINGS.md`, `timeline.yaml` (your lines carry
   `actor: setup`), `instruments.md` with the list of instruments and empty rows, `notes/retired.md`,
   `perf/pulses.json`, `budget.yaml` with the limits known so far and no use, and `backlog.md` with the candidates
   you see, marked unranked: a gain is stated before an entry runs.
6. With an overseer: write `overseer-current.md` from `overseer-specific.md`, and create `overseer-space/` with
   `DECISIONS.md` (the prompt as its first order), `QUESTIONS.md` and `timeline.yaml`. When the harness has no message
   tool between sessions, or you cannot tell, create `{space}/inbox.md` and name it in the program file.
7. Write `configs/local.yaml` (the machine facts the prompt and step 2 gave), `.gitignore`, and `README.md` for a
   person who never saw the chat: the question, the layout, the start lines. For the state it points to
   `space/STATUS.md` and `space/QUESTIONS.md`: a state copied into the README goes stale.
8. Write a short instruction file for the harness (for Claude Code: `CLAUDE.md`) with the start lines, the few rules
   that matter most in this program, and where to look. Keep it under 40 lines: it is a map to the other files.
9. Ask the user only for what the list "What you supply" leaves open: one message, lettered options, the
   recommendation first. A budget the user must set and did not give is a `BLOCKING(!)` question for the work that
   spends it. Decide the rest.
10. Compare the tree you made with section Layout of a program. End with the files written, the defaults taken, the
    open questions and the two start lines. Do not start the run. Do not commit and do not create a git repository:
    git is the user's.

### Start lines

Review the program file first: the question, the headline, the guards, the split and the budgets are yours. Then:

- Worker, in the project folder: `Read <program>-loop.md and worker-common.md. Run.` Add `online` when you will answer
  in chat during the run.
- Overseer, in a second session, on a timer of your harness or of the system (a scheduled task, cron):
  `Read overseer-common.md and overseer-current.md. Check.`

Between runs, read `QUESTIONS.md` and the phase report, answer on the `ANSWER:` lines (`all defaults` accepts every
recommendation), and start the worker again with the same line.

### Smallest setup

A first program needs one worker, simulation or a fixed data set, and Phase 0. Add the overseer when you run more
than one program or leave a run alone for a night. Add outside models and the real-data split when the program
reaches them. With no overseer, the worker writes the loop's own metrics at each phase end; they show what the loop
needs next.

## Background

The loop grew out of physics research programs run with coding agents. Three outside sources stand behind rules 11
to 13 and the size caps; they are summarized here in this file's own words.

- OpenAI, "Harness engineering" (11 February 2026), https://openai.com/index/harness-engineering/ - the instruction
  file an agent always reads is kept short and works as a map into deeper documents; a recurring agent tends those
  documents; a rule that matters is promoted into code.
- Anthropic, Claude Code best practices and memory, https://code.claude.com/docs/en/best-practices and
  https://code.claude.com/docs/en/memory - write down only what the agent cannot learn by reading the repository;
  keep instruction files short, under about 200 lines; what must happen every time becomes a hook.
- "Principles of loop engineering", https://jonathannen.com/principles-of-loop-engineering/ - on pruning ("a loop
  must be able to subtract"), on slow feedback, and on measuring the loop itself.

For timing benchmarks, `measurement-tuning.md` (in this repository) adds pairing and noise rules to the program
file's verdict rule.
