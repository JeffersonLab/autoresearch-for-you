# Overseer: current-file template

The template of the overseer's current file. Copy everything below the line to `overseer-current.md`, fill every
`<...>` and delete the "Example:" lines. The overseer rewrites this file at every check; the rules of the role stay
in `overseer-common.md`. The examples come from the invented program `pulse-time` of `worker-specific.md`.

---

# Overseer: current state

Written `<date -u stamp>`, check `<n>`. Under 150 lines, no state sentence over 30 words; history goes to the timelines.

## Assignment

- Programs overseen: `<name; folder; worker session; the protocol files to read at a full re-read>`
- `{overseer-space}` = `<overseer-space/ in the project folder; a folder of its own for several programs>`
- Wake: every `<interval>`, or at the time of the next expected result. The user sets the timer
- How the overseer reaches a worker: `<the harness's message tool to that session, or a file {space}/inbox.md that the
  worker reads at each start>`
- Combined read command: `<one command that prints, for every program, the head of STATUS.md, the times of the state
  files, the last timeline lines and the job list>`
- Example: `pulse-time`; `~/work/pulse-time`; session "pulse worker"; files `pulse-time-loop.md`, `worker-common.md`;
  wake every hour while a job runs and every six hours otherwise.

## The user's orders in force

Verbatim, with the time. The overseer's reading stands apart and the user can change it. An order longer than 30
words keeps its full text in `{overseer-space}/DECISIONS.md`; this list quotes the sentence a check needs.

- `O-user-<n>` `<time>`: "`<the user's words>`"
  - Overseer's reading: `<...>`. Passed on to: `<session, time>`
- Example: `O-user-3` 2030-01-12T14:05Z: "low amplitude first, the rest can wait"
  - Overseer's reading: batches aim at pulses under 20 mV until the user says otherwise. Passed on to: pulse worker,
    14:09Z.

## Limits

- Budgets: `<what; limit; used; source of the number; as of>`
- Stays the user's in this assignment, beyond `overseer-common.md`: `<list>`
- Autonomous mode: `<off | on until <time>, with the user's words>`
- Example: 40 GPU-hours; 11.5 used; the batch system's accounting; 2030-01-12T13:50Z.

## State per program

### `<program>`

- The one question: `<one sentence from the program file>`
- Phase and state: `<phase; what runs; what the worker owes next>`
- Last result: `<number; sample; "checked in <file>" or "from its message, not yet opened">`
- Stamped expectation for the next result: `<file; interval; what a miss will mean>`
- State files, time of each against the last event: `<STATUS, ledger, table, questions, findings>`
- Open deviations: `<rule; since when; worker told at>`
- Alone for a stretch, one short line each:
  - done looks like `<...>`
  - it checks itself by `<...>`
  - it may touch `<...>`
  - it stops on `<...>`
  - `<who>` signs off
- Example: Phase 2, batch 4 (a pulse: neighbour channels as input) trains until about 16:30Z; expectation
  `expectations/B4.md`, resolution 41 to 44 ps against the parent's 46, a miss closes the neighbour-input family; no
  open deviation.

## Relays owed

- `<from; to; what; since>`

## Waiting for the user

- `<question id>`: `<one line>`. Options: A) `<recommended>` B) `<...>`. Asked `<time>`.

## Decided while the user was away

- `O-default-<n>` `<time>`: `<what was decided, why, how to undo it>`

## Loop measurement and pruning

- Last daily row: `<date>`. Last trend figure: `<date>`. Metrics that moved: `<...>`
- Last pruning pass: `<date>`; next due: `<date or phase end>`. Retired rules under watch: `<list>`
- Files over their cap: `<list or none>`

## Next check

- At `<time>`: `<what it must look at, in order>`
- Example: at 16:40Z: batch 4 finished? Open `perf/table.csv` and `expectations/B4.md` before reporting; then the
  time of STATUS.md.
