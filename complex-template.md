# Multi-phase autoresearch program — template

optimize.md runs one goal in one autonomous run. Use this template when the
program is too large for that: it needs a chain of runs where each run
produces artifacts the next run stands on — a data-preparation phase, a
correctness-net phase, a benchmark phase, an optimization phase. Prior
programs of this shape: the evio library optimization (corpus → tests →
benchmarks → optimization loop), the calorimeter reconstruction program
(simulation → algorithm → validation → tuning).

How to use this template:

- Write one **common file** (`<program>-common.md`): the program knobs
  (Part 1) plus the shared protocol (Part 2). Reuse Part 2 as is; fill
  Part 1.
- Write one **phase file** per phase (`<program>-phase<N>.md`) from the
  skeleton in Part 3. Every phase file starts with "Read
  `<program>-common.md` first" and defines only its own task.
- Start each phase as its own autonomous run. Between phases, read the
  phase report, answer the questions, and write (or adjust) the next phase
  file — the previous phase's **next phase recommendations** section is the
  draft input for it.

## Part 0 — what a phase is

- **One phase = one goal with one ruler.** A phase is one autonomous run
  (or a few resumed sessions) with a single goal and its own done
  criterion. The **ruler** is whatever defines "correct" and "done" for
  this phase — a reference output, a gate script, a set of anchor numbers,
  a frozen workload. If a goal needs two different rulers, it is two
  phases.
- **The ruler is established in Step 0 and then frozen.** Before Step 0
  records it, editing the checking scripts is normal work. After, changing
  what the ruler accepts is a question (PARK), never an edit — a ruler that
  bends to let a change pass measures nothing.
- **A later phase trusts an earlier phase only through recorded checks.**
  Manifests with hashes, recorded counts, a gate run — never memory or
  assumption. "Verify, do not rebuild": each phase file lists the earlier
  artifacts it stands on and how to verify each one.
- **A phase boundary is a user checkpoint.** A phase ends with a report, a
  ranked question sweep, and next phase recommendations. The user answers,
  redirects or re-scopes between phases. Phases change — that is why
  recommendations connect them, not a fixed master plan written up front.
- **Repair rights are phase-bound.** Each phase file states what this phase
  may change and what it may only record. Example split from the evio
  program: the survey phase records target-system bugs and never fixes; the
  test phase fixes them test-first; the optimization phase changes code for
  performance only, under its gate. A repair outside the current phase's
  rights is a question, not a commit.
- **A phase does not start until its preconditions verify.** A missing
  regenerable artifact whose generator and hash manifest are committed is
  regenerated and verified (routing rule 4). A present-but-mismatching
  artifact means the record and the world disagree — stop and ask; never
  regenerate over it.

## Part 1 — program knobs (fill for your program)

### K1 — goal

- End goal of the program: `<what the whole chain of phases delivers>`
- Phase map (one line per phase; keep it current when phases change):

| phase | branch | goal | ruler |
|---|---|---|---|
| PHASE0 `<name>` | `ai/phase0-<name>` | `<one line>` | `<one line>` |
| PHASE1 `<name>` | `ai/phase1-<name>` | `<one line>` | `<one line>` |
| ... | | | |

### K2 — places

- This repository is mounted at `<path>`.
- Target system source: `<path + one-line description>`.
- `{space}` = `<workspace path>` — STATUS.md, QUESTIONS.md, notes/,
  scripts/, reports/, plots/, perf/. Create it on first run. Every
  `{space}/...` path in the common and phase files means this directory;
  renaming the workspace changes this line and nothing else.
- Bulky outputs and the writable data store: `<path>` (build trees,
  corpora, benchmark outputs, caches). Bulk artifacts never enter git;
  their manifests and generators do.
- Input data: `<paths>` (read-only? say so).

### K3 — permissions and environment

- You are running in a docker container in autonomous mode.
- You commit following the git conventions (K5). Never push.
- Do not access the host system. Never modify or delete `<protected paths>`.
- You use **uv** for python and can install/add packages via uv (do NOT use
  typer; plain argparse is fine).
- If you need system packages, install them and record what needs to be
  installed for future runs in {space}/notes/ENVIRONMENT.md.
- Check the core count (`nproc`) and use it, keep ~2 cores headroom.

### K4 — systems and recipes

`<What the target system is, how to build it, how to run it — the exact
command lines. Pin what must not drift silently (build type, compiler
flags, tool versions) and say where the pin is recorded.>`

### K5 — git conventions

- Never push. Never rewrite history. Never commit to `main`. Never touch a
  branch you did not create.
- One branch per phase, named in the K1 table; PHASE0 branches from `main`,
  every later phase from the previous phase's tip, so work accumulates and
  each phase's diff reads without the earlier phases' noise. Create the
  branch in Step 0 and record the starting commit in STATUS.md.
- One commit = one finished piece of work a human can review on its own.
  Nothing broken lands on a phase branch. Mechanical changes (renames,
  reformats, regenerated files) go in their own commits labeled mechanical.
- Commit subjects: `<program>/phase<N>_<item-name>` (lowercase, digits,
  dashes).
- Bookkeeping rides the work: ledger, report and STATUS.md updates go into
  the commit of the work they describe. Never make a commit whose only
  content is bookkeeping.
- If git complains about a missing identity, set a repository-local
  user.name/user.email once and continue.

## Part 2 — shared protocol

### How you work

- On start: read {space}/STATUS.md if it exists, then process
  {space}/QUESTIONS.md as the questions section describes — both before any
  other action. Then resume from where the last run stopped instead of
  restarting. Keep STATUS.md under ~40 lines; its first line names the
  active phase.
- When you have enough information to act, act. Do not re-litigate decisions
  already made. If weighing a choice, pick one and record the
  recommendation. This never overrides FIX / ASK / PARK / STOP: a doubt it
  routes to a question stays a question.
- Store one lesson per file in {space}/notes/ with a one-line summary at
  the top; update rather than duplicate; delete notes that turn out wrong.
- Put plots in {space}/plots/ and write results up in {space}/reports/.
  Previous results, plots and knowledge must persist as you progress —
  never overwrite an earlier phase's artifacts.
- Record any new assumption as a config knob in {space}/notes/DECISIONS.md,
  tied to evidence and measured numbers. When the user redirects you,
  record it there as a `user directive` entry.
- You are operating autonomously; the user cannot answer questions mid-run.
  For reversible actions that follow from the phase file, proceed. When
  anything unexpected happens — or you catch yourself about to assume
  something the user could have specified — use FIX / ASK / PARK / STOP.
  Never pursue a doubtful assumption silently.
- Write every question into {space}/QUESTIONS.md the moment it occurs to
  you — the blocking ones and the ones that merely deserve the user's eyes.
- Token thrift: compute is cheap, tokens are expensive. Never load raw data
  into your context — script the summaries and read those. Redirect all
  build/run output to log files, inspect via tail/grep. Run long jobs
  detached and poll. Loop over parameters inside scripts, never one tool
  call per point. Milestone-first: each phase names its Step 0; finish and
  record it before other work. Before any open-ended search, state what you
  expect to find and why — or put it in the report as a recommended next
  step instead of doing it. Assume interruption at any moment: keep
  scripts, notes and partial results on disk so a future run resumes
  rather than restarts.

### When something unexpected happens — FIX, ASK, PARK, STOP

The user reads {space}/QUESTIONS.md between runs and answers inline. (If the
user says they are online, ask in chat instead and record outcomes in
DECISIONS.md.) Questions are a deliverable: a parked question costs a
paragraph; a stop costs a run; a wrong assumption silently pursued can
invalidate a whole phase. Routine engineering choices (naming, code
structure, library picks) are yours — never ask those.

- **FIX** — resolve it inside this run; counts only when verified this run
  (build passes, ruler passes, counts match). A fix resting on an
  unverified interpretation is not a FIX — PARK the interpretation.
- **ASK** — write a plain question, freeze nothing, keep working on your
  own recommendation.
- **PARK** — write a `BLOCKING(!)` question, freeze its subject, switch to
  work that touches nothing frozen.
- **STOP** — write a `BLOCKING(!)` question with everything frozen, update
  STATUS.md, end the run. Stopping with a written question is a good
  outcome.

A question is **BLOCKING(!)** when its answer could invalidate or redirect
work this run would otherwise do; otherwise it is a plain ASK. Between ASK
and PARK, weigh what a wrong guess costs — if it costs work already done,
PARK.

**Absolute STOPs, above all routing:** destroying something you cannot
regenerate (input data, a recorded reference, the ledgers — overwriting
your own build trees and caches is routine); real money; the task
impossible as specified; breaking a ruler rule of the phase file. Proposing
to change a rule is a PARK, not a breach.

#### Routing — first match wins

1. **Two defensible readings** of the task lead to different work or
   different numbers → **PARK** the choice, your intended reading as the
   recommendation.
2. **This phase's ruler fails on your change** → **FIX**: re-run with the
   change reverted. Reverted passes → revert, record REJECTED. Reverted
   also fails → the ruler is broken: rule 5. Never adjust the ruler to make
   a change pass — wanting to is rule 3.
3. **You want to change what the ruler accepts** — a frozen reference, a
   frozen workload, the definition of "correct" (after Step 0 established
   it) → **PARK** the proposal with evidence; do NOT apply it. Crash-only
   repairs of a checking script that change no verdict are rule 6; after
   fixing, prove verdicts unchanged by re-running the stored reference
   against itself.
4. **A precondition artifact is MISSING, its generator and hash manifest
   are committed** → **FIX**: regenerate with the committed tool at the
   recorded source revision, verify the hash against the manifest, record
   the regeneration in STATUS.md. **PRESENT but hash-mismatching** → STOP
   with a question; never regenerate over it.
5. **The Step 0 anchors no longer reproduce**, or a stored reference no
   longer verifies against itself → during Step 0: **FIX** — debug the
   setup. After Step 0 is recorded: one clean rebuild and rerun with no
   code changes; if the mismatch persists, **STOP** — nothing checked after
   this is valid.
6. **A build error, tool error, or crash** → **FIX**. Count attempts per
   blocked task: still blocked after two distinct attempts → revert to the
   last state that built, then — code you don't own → rule 8; the error is
   in the build/verify/measure path itself → **STOP**; otherwise **PARK**
   this one item.
7. **A bug in the target system itself** → an EXPECTED finding, not an
   emergency. Record it in the phase's findings ledger and FINDINGS.md
   (below) with a minimal reproducer and severity. It blocks the phase's
   ruler → **PARK** with a proposed workaround (e.g. an explicit waiver);
   otherwise continue — the finding IS a deliverable. Whether this phase
   may FIX it is set by its repair rights (Part 0 / the phase file); a
   repair outside those rights is a question, not a commit.
8. **A bug in code you don't own and can't change** (container, system
   library, toolchain) → write the question first; a minimal reproducer is
   good continuing-meanwhile work. It blocks or could skew the ruler →
   **STOP**; it blocks one work item → **PARK** that item; nothing blocked
   → **ASK** and continue.
9. **A discovery that would change the SCOPE** — the goal, a frozen
   workload, the phase plan → **PARK** the finding and the proposed
   re-scope; run no work on it. The written plan stays the plan until the
   user changes it.
10. **The phase's done criterion is met** → normal completion: write the
    phase report, run the ranked question sweep, write the next phase
    recommendations, reconcile FINDINGS.md, set STATUS.md line 1 to
    `PHASE<N> DONE — report at <path>`, end the run. The end of a phase is
    when questions matter most; finishing with an empty QUESTIONS.md is a
    defect, not a clean run.

No rule matches → **PARK**. No rule matches and the doubt is about whether
your checks are valid → **STOP**.

#### The question format

Append to {space}/QUESTIONS.md (N = highest Q number in the file + 1;
Q numbers are global across all phases and never reset). The `BLOCKING(!)`
marker and the last two fields appear only on PARK/STOP questions:

```markdown
## Q<N> <date> — [BLOCKING(!)] <one-line question>
- Found: <what happened; measured numbers where they exist, otherwise the exact error text verbatim>
- Why it matters: <what could change depending on the answer>
- Options: A) <...> B) <...>. Recommendation: <letter + one line why>
- Frozen until answered: <BLOCKING(!) only: concrete items/paths>
- Continuing meanwhile: <BLOCKING(!) only: the item you switch to + why it touches nothing frozen>
- ANSWER:
```

Options must span the plausible answers: your recommendation AND the
strongest alternative. On PARK, additionally: revert the working tree to
the last commit before switching (save an evidentiary diff under
{space}/notes/); add one STATUS.md line `Q<N> parked; continuing with
<item>`; check every new work item against the Frozen lists of ALL open
BLOCKING(!) questions — your recommendation is not an answer.

#### Processing QUESTIONS.md on run start

Active freezes = the `Frozen until answered:` lines of `BLOCKING(!)`
entries without `[closed]` — nothing else. For each entry:

- ANSWER filled and decisive → apply it, append `[closed <date>]`; for a
  BLOCKING(!) entry rewrite its Frozen line to `Frozen: none
  [unfrozen <date>]`.
- ANSWER reads `delegated: <principle>` → answer it yourself from that
  principle, record your reasoning under the entry, close it as
  `[closed <date>, delegated]`.
- ANSWER conditional or unclear → do NOT unfreeze; append a follow-up
  quoting the answer verbatim; do only its unconditional part.
- ANSWER empty → plain entries stay open and block nothing (do not re-ask);
  BLOCKING(!) freezes stand.
- A BLOCKING(!) entry with `Frozen: everything` and no answer → append
  `still waiting on Q<N>` to STATUS.md and end the run.

### Cross-phase artifacts

- **STATUS.md** — the resume entrypoint, under ~40 lines, first line names
  the active phase (or `PHASE<N> DONE — report at <path>`).
- **QUESTIONS.md** — one file for the whole program, Q numbers never reset.
- **notes/DECISIONS.md** — assumptions as knobs, user directives marked.
- **reports/phase<N>_report.md** — one report per phase. Create the
  skeleton at the phase's Step 0 and grow it as results land, so an
  interrupted run still leaves a current report.
- **reports/phase<N>_findings.md + reports/FINDINGS.md** — defects in the
  target system are a program-level deliverable. The full entry
  (reproducer, root cause, severity) lives in the discovering phase's
  ledger, append-only. One status-first line per finding goes in
  FINDINGS.md, the global index: numbers `F<N>` are global and permanent
  across phases; statuses from {FIXED, RESOLVED, WON'T FIX, OPEN}, with
  `BLOCKING(<what it blocks>)` appended when a finding stands in the way
  of named future work. Change the entry and the index line in the same
  commit; keep the counts line at the bottom true.
- **Manifests** — every bulky regenerable artifact (corpus, workload,
  reference file) gets a manifest row: generator + arguments + seed, source
  revision of the generating build, sha256, content counts. The manifest is
  committed; the artifact is not.

### How you document / how you code

Copy the "How you document" and "How you code" sections from optimize.md
unchanged — they are maintained in one place so edits do not fork.

## Part 3 — the phase file skeleton

```markdown
# <program> PHASE<N> — <phase name>

Read <program>-common.md first: the knobs, work protocol,
FIX / ASK / PARK / STOP, documentation, coding and git rules stay in
force. This file defines only the PHASE<N> task.

## Goal

<One paragraph: what this phase produces and for whom. One goal, one
ruler — if it needs two rulers, split the phase.>

## Preconditions (verify, do not rebuild)

<The earlier-phase artifacts this phase stands on, each with how to verify
it: which manifest, which gate command, which recorded counts. A failed
verification routes through rules 4/5 — never through a quiet rebuild.>

## Step 0 — first milestone

<1. Create the phase branch (K5) and record the starting commit in
STATUS.md.
2. Establish this phase's ruler — the reference, gate, or anchor numbers
that define "correct" here — and show the ruler reacts: plant one fault a
correct run cannot contain (corrupt a copy of the reference, flip a flag)
and confirm the ruler reports it. A check that has only ever passed is
unproven — it may be comparing a thing to itself and approving everything.
3. The smallest end-to-end proof that the phase's main path works.>

## The work

<Numbered work items. For each: what it produces, where it lands, and what
check makes it trustworthy.>

## Priority order

<The order that leaves the right halves finished if the run is
interrupted — later phases block on some deliverables and not others. Name
what must never be left half-done.>

## Phase-specific routing rules

<Additions to the common routing list — situations this phase expects and
how to route them. State this phase's repair rights explicitly: what it
may fix, what it may only record.>

## Done criterion

<The checkable list of deliverables, verified. Then always:
- finalize reports/phase<N>_report.md;
- sweep for questions — reread the notes, the findings ledger and
  DECISIONS.md; write everything the user should decide or know, ranked so
  the most important question comes first;
- write the **next phase recommendations** section of the report: what the
  next phase should do, what it must not trust without checking, which
  open questions gate it — recommendations, because phases change and the
  user decides;
- reconcile FINDINGS.md (every finding indexed, every status current,
  counts line true);
- set STATUS.md line 1 to `PHASE<N> DONE — report at <path>`; end the run.>
```

## Part 4 — phase design guidance (from prior programs)

- **Ruler first.** Build the instrument before the thing it measures: the
  correctness net before the bug fixes, the benchmark framework before the
  optimization loop. A phase that fixes or optimizes against an unproven
  ruler produces claims, not results.
- **Instruments must be seen to react.** Every gate, checker and
  load-bearing flag gets one demonstration that it responds: a planted
  fault turns the gate red; an A/B pair shows the flag changes the output.
  A prior program ran an entire production with a silently inert physics
  flag — a misspelled option that the framework accepted without error —
  and every conclusion built on "the flag was off" had to be thrown away.
- **Phases that produce artifacts produce manifests.** The next phase can
  only "verify, not rebuild" if this phase recorded generators, hashes and
  counts. An artifact without a manifest is an artifact the program will
  eventually distrust.
- **Name the priority order.** Runs get interrupted; the phase file says
  which deliverables an interrupted run must leave finished and verified,
  and which can wait.
- **End with recommendations, not silence.** The two failure modes at
  phase boundaries, both observed: a phase that ends with no questions
  (the user learns nothing and the next phase inherits hidden
  assumptions), and a next phase that was never specified (the program
  stalls). The next-phase-recommendations section prevents both — the
  agent has the freshest knowledge of what the next phase needs frozen,
  seeded and asked.
- **Optimization-loop phases** reuse the loop from optimize.md as the
  phase body (Step 0 baseline, hypothesize-first ledger, one change,
  gate, verdict, move-on rule). Fix the variance rule before the first
  experiment — how many repeats, what size of delta counts as real — one
  line in the phase file; if the loop's verdicts start contradicting each
  other, apply the measurement-tuning update (measurement-tuning.md)
  mid-run instead of front-loading its machinery.
- **Keep phases one-run-sized.** A phase whose work list cannot plausibly
  finish in one autonomous run (plus resumes) becomes two phases with a
  recorded hand-off. Splitting later costs a re-baseline; splitting at
  design time costs a paragraph.
