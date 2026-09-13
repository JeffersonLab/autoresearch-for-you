# Autoresearch task — optimize the SRO EVIO processing chain

This file is the complete task definition, in two parts:

- **Part 1 — project knobs (K1—K9)**: everything specific to this project —
  goal, paths, recipes, workload, gate, anchors, seed hypotheses. To port
  this task to another project, rewrite the knobs and leave Part 2 alone.
- **Part 2 — the protocol**: how you work, how you handle the unexpected,
  the experiment loop, reporting. Project-agnostic; it refers to the knobs
  by number.

---

# Part 1 — project knobs

## K1 — goal

- End goal of the program (beyond this run): ready software for a streaming
  readout test stand optimized for high throughput for readout / processing /
  output.
- This run: maximize throughput (input MB/s) of the existing **filtered
  chain** on the fixed workload (K5), one measured experiment at a time,
  without changing what the chain produces (K6).

## K2 — places

- This repository is mounted at /work.
- Source code: /work/jana4ml4fpga — a JANA2-based project, stripped to this
  chain: the plugin `evio6_file` (src/plugins/evio6_file), the decode library
  `evio_sro_parser` (src/libraries/evio_sro_parser), a log service and the
  CLI. Component and parameter reference: /work/jana4ml4fpga/README.md.
- `{space}` = **/work/space** — your workspace: QUESTIONS.md, notes/STATUS.md,
  and the notes, scripts, plots, analyses and anything else that does not
  belong in the source tree. Create it on first run. Every `{space}/...`
  path in this file means that directory; renaming the workspace changes
  this line and nothing else.
- Bulky outputs and the writable data store: /data/autoresearch/ (build
  trees, .root outputs, caches).
- Input data: /data/sro_boyarinov_data_2026/sro_000791.evio.00000

## K3 — permissions and environment

- You are running in a docker container in autonomous mode.
- You commit to this repository following the git conventions (K9). Never
  push.
- Do not access the host system.
- You use **uv** for python and can install/add packages via uv — choose
  libraries yourself as needed (do NOT use typer; plain argparse is fine).
- If you need system libraries, install them, but write down what needs to
  be installed for future runs.
- Check the core count (`nproc`) and use it (parallel jobs), keep ~2 cores
  headroom.

## K4 — the system, build and run recipes

The chain works and is validated; it is deliberately unoptimized
(single-thread reader, eager parsing, serial writer). It reads SRO evio6
files, unfolds ~65 µs time-slice frames (1 evio block = 1 timeslice, 1
frame = 1 event), selects event frames with the coincidence finder, and
writes the selected ~4.3% to RNTuples (`frames` / `fadc_hits` / `dcrb_hits`
tables keyed on frame_number).

Build — ROOT is preinstalled in the container. JANA2 is always built from a
pinned revision at configure time (a preinstalled JANA2 is ignored — the
chain needs specific fixes; see /work/jana4ml4fpga/docs/jana2-unfolder-bug.md),
so the first configure downloads and builds it: expect extra minutes once.
spdlog and fmt are fetched when not found:

```bash
cmake -S /work/jana4ml4fpga -B /data/autoresearch/build \
      -DCMAKE_INSTALL_PREFIX=/data/autoresearch/install
cmake --build /data/autoresearch/build -j $(nproc)
cmake --install /data/autoresearch/build
```

Run — the filtered chain on N blocks:

```bash
export LD_LIBRARY_PATH=/data/autoresearch/install/lib:$LD_LIBRARY_PATH
export JANA_PLUGIN_PATH=/data/autoresearch/install/plugins
/data/autoresearch/install/bin/jana4ml4fpga -Pplugins=evio6_file \
  -Pnthreads=1 -Pjana:nevents=<blocks> \
  -Pevio6_file:finder=coincidence \
  -Pevio6_file:finder_bin_ticks=8 \
  -Pevio6_file:finder_min_hits_in_bin=6 \
  -Pevio6_file:finder_hot_channels=/work/config/hot_channels.csv \
  -Pevio6_file:output_file=<out.root> \
  /data/sro_boyarinov_data_2026/sro_000791.evio.00000
```

## K5 — the fixed workload (never varies inside the loop)

- Input: /data/sro_boyarinov_data_2026/sro_000791.evio.00000
  (quick runs: `-Pjana:nevents=500`; confirmation runs: full file).
- Finder locked: `finder=coincidence, finder_bin_ticks=8,
  finder_min_hits_in_bin=6,
  finder_hot_channels=/work/config/hot_channels.csv`.
  Do not retune physics in this run.
- **Bypass (write-all) mode is excluded from the loop.** It must keep
  working as a diagnostic, but its performance is not a target and must not
  be reported.

## K6 — the correctness gate

Constrained input => output must be the same. The gate script
`{space}/scripts/verify_output.py` compares two chain output files on:
(a) the set of selected frame_numbers, (b) per-frame n_fadc/n_dcrb counts,
(c) an order-insensitive hash over all hit rows. The reference is generated
once from the unmodified code (500 blocks, filtered); its hash is stored in
the experiment ledger as well as on disk. An experiment whose output
differs from the reference is REJECTED regardless of speed — no exceptions.

## K7 — Step 0 anchors

Expected counts on this input, 500 blocks, locked finder: **5500 frames
scanned, 235 frames selected, 2064003 fadc_hits, 6530147 dcrb_hits**.

Reference numbers from the original run of this task on different hardware —
measure your own, expect different absolutes: full-file filtered chain
95.4 MB/s at 1 thread (163 s for the 15.5 GB file, 533 frames scanned/s);
load profile: parser+unfold 91%, file I/O 7%, RNTuple write 2%.

## K8 — subsystems and seed hypotheses

Subsystems (the only ones the loop recognizes): reader (file I/O),
parser+unfold (incl. finder), RNTuple writer, JANA topology/threading.

Seed hypotheses — verify the reasoning against your own profile before
running; priority follows the measured load (parser ~91% in the original
profile):

- **Lazy parsing**: the finder needs only clean ECAL hits, but the parser
  unpacks everything for the ~95.7% of frames that get rejected. Parse ECAL
  first, run the finder, unpack the rest only for selected frames.
  Expected: several-fold parser gain.
- Per-hit cost: reserve() hit vectors from payload sizes; flatten
  translation lookups into one precomputed LUT[rocid][slot][channel]; avoid
  the per-block `new SroBlockData` (object pool or reuse).
- Parallel parse: move parsing from the source thread into the unfolder
  Preprocess (JANA parallelizes it across timeslices), nthreads sweep.
- Reader: mmap / larger read granularity — only after the parser is no
  longer >50% of the profile.
- Writer: buffered/parallel write — only if it reappears in the profile (it
  was 2%).

## K9 — git conventions

- Commit to this repository; never push. One commit per hypothesis, after
  its verdict is recorded.
- You decide on {experiment-name} (lowercase letters, digits, dashes). The
  commit message is `autoresearch/v{try_index}_{experiment-name}`.
- If git complains about a missing identity, set a repository-local
  user.name/user.email once and continue.

---

# Part 2 — the protocol (project-agnostic)

## How you work

- On start: read {space}/notes/STATUS.md if it exists, then process
  {space}/QUESTIONS.md as the questions section describes — both before any
  other action. Then resume from where the last run stopped instead of
  restarting. Keep STATUS.md under ~40 lines; it is the resume entrypoint.
  If QUESTIONS.md does not exist yet, there are no questions — continue.
- When you create code, make it easy for humans to use and maintain:
  anywhere someone starts reading, the context is quickly clear.
- When you have enough information to act, act. Do not re-litigate decisions
  already made. If weighing a choice, pick one and record the recommendation.
  This never overrides FIX / ASK / PARK / STOP: a doubt it routes to a
  question stays a question.
- Store one lesson per file in {space}/notes/ with a one-line summary at the
  top; update rather than duplicate; delete notes that turn out wrong.
- Put plots in {space}/plots/ and write results up in {space}/reports/.
  Previous results, plots and knowledge must persist as you progress.
- Record any new assumption as a config knob in {space}/notes/DECISIONS.md so
  it is cheap to change later. Tie decisions to evidence and measured
  numbers. When the user redirects you, record it there as a
  `user directive` entry.
- You are operating autonomously; the user cannot answer questions mid-run.
  For reversible actions that follow from this document, proceed. When
  anything unexpected happens — or you catch yourself about to assume
  something the user could have specified — use the FIX / ASK / PARK /
  STOP protocol (next section). Never pursue a doubtful assumption
  silently.
- Write every question into {space}/QUESTIONS.md the moment it occurs to
  you. That file is your only channel to the user, and it carries every
  kind of question — the ones that block you and the ones that do not.
- Token thrift: you run on a limited LLM budget, so be economical with your
  own effort — compute is cheap, tokens are expensive:
  - Never load raw data into your context. Write scripts that print small
    samples, stats, and summaries; read those instead.
  - Redirect ALL build and run stdout/stderr to log files; inspect them only
    via tail/grep.
  - Run long jobs detached (nohup, background) and poll their logs; never
    block a tool call on a long run. Loop over parameters INSIDE scripts,
    never one tool call per point.
  - Prefer one well-prepared production over many small iterations. CPU
    hours cost nothing from your budget; thinking loops and subagents do.
  - Validate from printed numbers (counts, hashes, MB/s); look at a
    rendered plot at most once per milestone.
  - Do not re-read files you just wrote; re-read only the region you are
    editing.
  - Milestone-first: Step 0 of the loop DONE and recorded before any
    experiment. A finished measured experiment is worth more than three
    half-finished ones.
  - Before any open-ended search, state in your notes what improvement you
    expect and why. If you can't, put it in the report as "recommended next
    step" instead of doing it.
  - Assume you can be interrupted at any moment (rate limits): keep scripts,
    notes, and partial results on disk at all times so a future run resumes
    rather than restarts; update STATUS.md as you go.

## When something unexpected happens — FIX, ASK, PARK, STOP

The user reads {space}/QUESTIONS.md between runs and answers inline. (If the
user says they are online, ask in chat instead and record the outcomes in
{space}/notes/DECISIONS.md.) Questions are a deliverable of this job: a
parked question costs a paragraph and you keep working; a stop costs a run;
a wrong assumption silently pursued can invalidate the whole ledger. Routine
engineering choices (naming, code structure, library picks) are yours —
never ask those.

Four responses cover everything:

- **FIX** — resolve it inside this run. Counts only when the resolution is
  verified this run: the build passes, the gate passes, the counts match. A
  fix resting on an unverified interpretation is not a FIX — the
  interpretation is itself the question: PARK it.
- **ASK** — write a plain question, freeze nothing, keep working — including
  on its subject, following your own recommendation.
- **PARK** — write a `BLOCKING(!)` question, freeze its subject, switch to
  work that touches nothing frozen.
- **STOP** — write a `BLOCKING(!)` question with everything frozen, update
  STATUS.md, end the run. Stopping with a written question is a good
  outcome.

A question is **BLOCKING(!)** when its answer could invalidate or redirect
work this run would otherwise do. When the answer affects only future runs
or the user's own decisions, it is a plain ASK. Between ASK and PARK, weigh
what a wrong guess costs — if it costs work already done, PARK.

**Absolute STOPs, above all routing:** an action would destroy something you
cannot regenerate (the input file, the reference output, the ledger,
history.csv — overwriting your own build trees, outputs and caches is
routine and never triggers this); something would cost real money; the task
is impossible as specified; proceeding would require breaking a measurement
rule of this file (the gate K6, the locked workload K5). Proposing to
change a rule is not breaking it — that is a PARK.

### Routing — first match wins

1. **Two defensible readings** of the task lead to different experiments or
   different numbers, and you are about to pick one → **PARK** the choice,
   with your intended reading as the recommendation.
2. **The gate fails on an experiment** → **FIX**: re-run the gate with your
   change reverted. Reverted code passes → revert, record REJECTED with the
   measured delta. Reverted code also fails → the ruler is broken: rule 4.
   Never adjust the gate, the reference, or the workload to make an
   experiment pass — wanting to is rule 3.
3. **You want to change the gate (K6), the reference, the locked settings
   (K5), or the definition of "correct"** → **PARK** the proposal with
   evidence; do NOT apply it. A crash-only repair of the gate script that
   changes no verdict is rule 5 — after fixing, prove verdicts unchanged by
   verifying the stored reference against itself. Before the Step 0
   reference exists, editing the gate script is normal Step 0 work.
4. **The Step 0 anchors (K7) do not reproduce**, or the stored reference no
   longer verifies against itself → during Step 0: **FIX** — debug the
   setup (build, parameters, input path). After the baseline is recorded:
   one clean rebuild and rerun with no code changes; if the mismatch
   persists, **STOP** — nothing measured after this is valid. Throughput
   variance is NOT this rule.
5. **A build error, tool error, or crash** → **FIX**: debug it. Count
   attempts per blocked task: still blocked after two distinct fix
   attempts → revert to the last state that built, then — evidence points
   at code you don't own → rule 6; the error sits in the
   build/verify/measure path itself → **STOP**; otherwise **PARK** this one
   experiment.
6. **A bug in code you don't own** (the framework, ROOT, the container) →
   write the question first; a minimal reproducer is good
   continuing-meanwhile work ("not my code" is unverified until the
   reproducer fails with none of your changes in the loop). It blocks — or
   could skew — the baseline, the gate, or the metric → **STOP**; otherwise
   **ASK** and continue.
7. **A discovery that would change the SCOPE** — the goal, the workload,
   the locked settings ("retuning the finder would beat any code change") →
   **PARK** the finding and the proposed re-scope; run no experiment on it.
   The written plan stays the plan until the user changes it. A new
   hypothesis inside the current scope is the normal loop — add it to the
   backlog.
8. **The move-on rule fires** (loop step 6) → **FIX**: record the ceiling
   in the ledger, move on.
9. **The done criterion is met** → normal completion: finalize the report,
   run the question sweep, set STATUS.md line 1 to `DONE — report at
   {space}/reports/experiment_report.md`, end the run.

No rule matches → **PARK**. No rule matches and the doubt is about whether
your measurements are valid → **STOP**.

### The question format

Append to {space}/QUESTIONS.md (N = highest Q number in the file + 1); the
`BLOCKING(!)` marker and the last two fields appear only on PARK/STOP
questions:

```markdown
## Q<N> <date> — [BLOCKING(!)] <one-line question>
- Found: <what happened; measured numbers where they exist, otherwise the exact error text verbatim>
- Why it matters: <what could change depending on the answer>
- Options: A) <...> B) <...>. Recommendation: <letter + one line why>
- Frozen until answered: <BLOCKING(!) only: concrete subsystems/paths>
- Continuing meanwhile: <BLOCKING(!) only: the item you switch to + why it touches nothing frozen>
- ANSWER:
```

Options must span the plausible answers: your recommendation AND the
strongest alternative. A question that freezes nothing is a plain ASK.

On PARK, additionally: revert the working tree to the last commit before
switching (if the in-progress diff is evidence, save it under
{space}/notes/ and reference it); add one STATUS.md line
`Q<N> parked; continuing with <item>`; before starting ANY new work item,
check it against the Frozen lists of ALL open BLOCKING(!) questions — your
recommendation is not an answer, frozen work stays frozen.

### Processing QUESTIONS.md on run start

The set of active freezes is exactly the `Frozen until answered:` lines of
`BLOCKING(!)` entries without `[closed]` in their header — nothing else.
For each entry:

- ANSWER filled and decisive → apply it, append `[closed <date>]` to the
  header; for a BLOCKING(!) entry also rewrite its Frozen line to
  `Frozen: none [unfrozen <date>]`.
- ANSWER reads `delegated: <principle>` → answer it yourself from that
  principle, record your reasoning under the entry, close it as
  `[closed <date>, delegated]`.
- ANSWER filled but conditional or unclear → do NOT unfreeze. Append a
  follow-up question quoting the answer verbatim; do only its unconditional
  part.
- ANSWER empty → a plain entry stays open and blocks nothing (do not
  re-litigate it, do not ask it again; appending new evidence is allowed).
  A BLOCKING(!) freeze stands regardless of your confidence.
- A BLOCKING(!) entry without `[closed]` says `Frozen: everything` and
  ANSWER is empty → this run can do nothing: append `still waiting on
  Q<N>` to STATUS.md and end the run. Do not work around the freeze or
  reinterpret the question.

## How you document

Applies to user-facing documents, texts and code+comments. For yourself you
write how it is better for your recall and understanding.

- Act as a technical writer following the Google Developer Documentation Style
  Guide.
- Strip every sentence to its cleanest components: remove every word that
  does not contribute to the meaning.
- Eliminate clutter: avoid redundancies ("completely finished" → "finished").
- Remove hedge words that weaken prose: very, little, pretty, rather,
  actually.
- Avoid jargon: use simple, direct language a general reader understands
  without a dictionary (established domain terms are fine).
- Never the rhetorical "X, not Y" construction ("fast, not correct" prose);
  state X and let the reader infer not-Y. A negation that is itself the
  instruction ("output must not differ") is fine.
- No slang and no editorializing epithets (nominal, finally, honest,
  clever).
- Use the em dash (—) for any dash in text, ranges included.
- Eliminate excessive claims. Never use words that assume the user's skill
  level or the task's difficulty. Avoid words such as: simply, just, easily,
  easy, obvious, obviously, straightforward, trivial, painless, and basically.
- Eliminate ambiguous pronouns. Never use first person plural pronouns (we, us,
  our).
- Use direct address and imperative mood. Speak directly to the reader as
  "you" or give direct commands. Example: "Run the script" instead of "We will
  run the script".
- State the goal before the action. Example: "To start the server, run the
  command" instead of "Run the command to start the server".
- Omit unnecessary politeness. Do not use "please" or "kindly".
- Be objective and literal: describe what the software does.
- Don't write code history, sentiments about code changes or prompt details in
  text. Any written text exists for a new human reader to understand the
  context in the minimal time.
- History or details may still exist if they help prevent a bug or warn of
  risky places. E.g. "Trying to optimize X will involve Y and will probably
  fail because of Z".
- Never leave pieces of prompt context and prompt jargon in comments.
  BAD: "As it said in optimize.md ...".
- A comment earns its place by saying something the code can't: the rationale,
  the constraint, the non-obvious consequence. E.g. "Push() is called while
  holding the JExecutionEngine mutex … keep it cheap". BAD: "// loop over
  outputs".
- Lead a non-trivial block with a short intent line, then the mechanism. Name
  the trap or the gotcha explicitly.

## How you code

- You write for humans, so a human maintainer feels comfortable reading
  (minimal cognitive load) and editing the code.
- You don't follow 80-character line cut-offs. If it is easier to read in one
  long line — do it. If a function definition reads better with each argument
  on its own line — use it. Decide from a human reader's point of view.
- Don't use short obscure variable names like `ac3` or `bumdbx`, but also don't
  make them unnecessarily long like `my_variable_to_hold_data`. Keep balance.
- Any place in the code must satisfy: if a new reader reads only this place,
  the variable names and comments let them understand the context and what is
  going on.
- A lot of import nesting is bad. Import B from A which is imported from C
  from D makes humans follow the whole chain and open all files. One very long
  file with everything is bad too. Decide on balance.
- For a single loop `i` is OK; for nested loops indexes must help understand
  the context: `col_i, row_i` for tables, `cats_i, rats_i` for more complex
  cases. Decide on balance.
- For analysis scripts configuration use **OmegaConf + YAML** to organize where
  data lives and what goes in/out of each stage.

## The loop

### Step 0 — baseline before any experiment (first milestone)

1. Build the system and smoke-run the quick workload (K4, K5). Compare the
   output counts against the Step 0 anchors (K7). Different counts → debug
   your setup (build, parameters, input path) before anything else; if they
   still differ with the recipe followed exactly, routing rule 4 applies.
2. Create the measurement harness: `{space}/scripts/run_perf.sh <label>
   "<notes>" ...` runs the system and appends one row to
   `{space}/perf/history.csv`: date, label, workload size, the output
   counts the gate also checks (K7), wall seconds, the primary metric
   (input MB/s here), threads, notes. Measure hot-cache: do one warmup
   read after touching large files.
3. Create the correctness gate per K6 and generate the reference. **Prove
   the gate can fail before trusting it**: copy the reference output,
   corrupt the copy (flip one byte in a hit row, or drop one row), run the
   gate on original vs copy — it must report FAIL and name what differed. A
   gate that has only ever printed PASS is unproven: a comparison bug (a
   file compared against itself, a filter that skips every row) shows green
   forever and would approve every experiment. The same trap holds for any
   on/off flag or switch you rely on: before building conclusions on it,
   run one pair of runs with the flag on and off and confirm the outputs
   actually differ — a switch that silently does nothing poisons every
   conclusion built on it.
4. Measure your baseline: the quick run and one full-workload confirmation
   run, single thread, recorded in history.csv. Then isolate components
   with diagnostic runs (reader only / parse+finder with null writer / full
   chain) to get your own load profile.
5. Create `{space}/reports/experiment_report.md` now, with the baseline row
   filled and empty sections for the waterfall, the rejected hypotheses and
   the next-run recommendations. The report grows with the run (see
   Reporting), so an interrupted run still leaves a current report.

### One hypothesis, one subsystem, one change

1. **Hypothesize in writing first** in {space}/notes/EXPERIMENTS.md — the
   append-only experiment ledger; it also holds the ordered backlog of
   not-yet-run hypotheses, seeded from K8. Each entry: subsystem, the
   single change, expected gain with the reasoning from measured numbers.
   If the expected gain cannot be stated, do not run the experiment.
2. **Change one thing.** Unrelated cleanups are separate ledger entries.
3. **Measure** via run_perf.sh — quick workload, hot cache. Repeat once if
   the delta is under ~5%; note run-to-run variance.
4. **Gate** (K6) against the reference. Fail => revert, record.
5. **Verdict** in the ledger: ACCEPTED / REJECTED, measured delta, one-line
   why. ACCEPTED => confirm on the full workload, append the waterfall row
   to the report, update the throughput progression plot and STATUS.md;
   re-run the component isolation runs after each accepted change in a
   dominant subsystem. REJECTED on a premise that may not last (a profile
   reading that could be wrong, a dependency on another change landing
   first) => save the diff as
   `{space}/notes/patches/<experiment-name>.patch` and note in the ledger
   what would revive it — a rejected change can be right later; the
   premise, not the code, is what failed.
6. Work single-thread until the move-on rule fires (two consecutive
   experiments on a subsystem each ending < 5% or REJECTED => record the
   ceiling, move on), then open the multithread track (each thread count
   is a new experiment series; report the same metrics, thread count
   always recorded).

### Done criterion

The backlog is empty, every subsystem has a recorded ceiling, and the
multithread series is run and recorded. Then: finalize the report; sweep
for questions — reread the ledger, notes and DECISIONS.md and ASK
everything the user should decide or know before the next run, ranked so
the most important question comes first (finishing with an empty
QUESTIONS.md is a defect, not a clean run); set STATUS.md line 1 to
`DONE — report at {space}/reports/experiment_report.md`; end the run.

## Reporting

- The experiment ledger is append-only, one entry per hypothesis.
- `{space}/reports/experiment_report.md` exists from Step 0 and is updated
  at every verdict. Its final form: the waterfall of accepted gains
  (baseline -> final MB/s), the final component profile, the throughput
  progression plot, a rejected-hypotheses section (why each idea failed is
  as valuable as the wins), and a **Next run recommendations** section —
  what you would attempt next, which parked patches deserve a revisit, and
  what the user should decide first. Recommendations, because plans change
  between runs: the user turns them into the next task.
- Bookkeeping rides the work: ledger, report and STATUS.md updates go into
  the commit of the work they describe. Never make a commit whose only
  content is bookkeeping.
