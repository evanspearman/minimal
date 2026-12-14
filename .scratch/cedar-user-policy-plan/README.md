# Cedar user policy: draft plan

Draft plan for `docs/specs/32-spec-cedar-user-policy/32-spec-cedar-user-policy.md`
(spec as of commit `1bf2e5ca`). It is for 0.9. Nothing here is posted or created on GitHub.

## Files

| file | what it holds |
|---|---|
| `plan-full.md` | The whole plan in the plan format. The plan check (plan skill 1.4.0) reports 0 findings. It has a `## Design` section with notes and 32 evidence entries for the requirements at T1 and T2. It is 117 KB, which is over GitHub's 65,536 character comment limit, so it cannot be posted whole. |
| `part-0.md` | The rename of "patches" to "attachments", 11 tasks (T63 to T73) in three slices (R1 to R3). It comes before part A. It is outside `plan-full.md` and the plan check has not seen it, because it covers no requirement. |
| `part-A.md` to `part-D.md` | The same tasks, grouped into four parts that each fit in one comment (24 to 46 KB, each with the design notes and the evidence entries of its own requirements). Each part lists what it waits on in other parts. |

The task keys (`T1` to `T62`) are the same in the full plan and in the parts.
When the spec is split, each part gets its own numbering from `T1`. The
"Waits on other parts" list in each file then becomes `blocked by org/repo#N`
lines.

## The parts

| part | slices | requirements | tasks |
|---|---|---|---|
| A Policy core | S0 host variables, S1 host files and box files, S2 hash pins, S3 coexist | 74 | 20 |
| B Principals and prompts | S4 packages, S5 hooks, S6 prompts and trust, S7 loadouts | 58 | 17 |
| C Verdict, tasks and convert | S8 see what was ignored, S9 tasks, S10 convert and default | 49 | 12 |
| D Credentials and network | S11 ask rules and credentials, S12 network and certificates | 51 | 13 |

Parts wait on each other in this order: 0, then A, then B and C, then D. Part B waits on
the first and hash slices of A. Part C waits on A and B. Part D waits on A, B
and C.

## Choices I made that you can change

- **Moved out of S6 into S0:** UPOL-085, 086, 088 and 091. The first slice offers permanent answers, so it
  needs the rule writer.
- **UPOL-004** (the schema link in the reference page) is in the headless-refusal task, T6.
- **A new crate** `crates/user-policy` holds the schema, the loader, the outcome mapping, the entities, the
  hash, the rules writer and the convert code. No spec names a crate.
- **The test names** are the spec's own `verify:` names. The join task of each slice runs a name I made up,
  `upol_s<N>_end_to_end`.
- **The kani harness** `kani_outcome_mapping_is_total` is a deferred test line in T2, because the coder's
  sandbox has no model checker.

## What to check before you use it

- **Layer files and their notes** come from file names and function lists in the tree. I did not read the
  bodies. Confirm each note against the code before you give a task to anyone.
- **Estimates and sizes** are my guesses. The test numbers use the plan format's minimum for each test line.
- **0.8 and 0.9.** Credential approval ships in 0.8 as the TOML `[credential-rules]` table. Spec 24 now
  describes the 0.9 result. A reader of spec 24 for 0.8 behaviour will find the wrong text.
- **Part 0** renames only the box meaning of "patch". The package patch ledger, `PatchedBuild`, and the 0.8 `[patches]` table keep their names. The wire names change with the Rust names (decided), and the config keys `patches` and `patch` stay as aliases. Parts A to D still say "patch" until part 0 lands. `part-0.md` lists the names to change then.
- **Spec 29 and spec 11** have documentation requirements in tasks T9 and T27. They edit those specs.

## Updated for the plan skill 1.4.0

- The survey block is the script's output again, and the sentinel carries the commit of the spec that was planned.
- `## Design` is new. It holds the design notes and one evidence entry for each requirement at T1 or T2. The entries were drafted, not compiled, so check each statement before a harness is written.
- The spec added UPOL-223 (the reference page), made UPOL-225 a T0 check and renamed the UPOL-234 check, so T53 and T60 carry the new test lines and T60 prices its tests at 260 lines.
- Run the check with `plan-lint --spec docs/specs/32-spec-cedar-user-policy/32-spec-cedar-user-policy.md --repo gominimal/minimal --repo-root . .scratch/cedar-user-policy-plan/plan-full.md`.
