# Cedar user policy: draft plan

Draft plan for `docs/specs/32-spec-cedar-user-policy/32-spec-cedar-user-policy.md`
(spec as of commit `1bf2e5ca`). It is for 0.9. Nothing here is posted or created on GitHub.

## Files

| file | what it holds |
|---|---|
| `plan-full.md` | The whole plan in the plan format. The plan check (plan skill 1.4.0) reports 0 findings. It has a `## Design` section with notes and 32 evidence entries for the requirements at T1 and T2. It is 117 KB, which is over GitHub's 65,536 character comment limit, so it cannot be posted whole. |
| `part-0.md` | The rename of "patches" to "attachments", 11 tasks (T63 to T73) in three slices (R1 to R3). It comes before part A. It is outside `plan-full.md` and the plan check has not seen it, because it covers no requirement. |
| `part-A.md` to `part-D.md` | The same tasks, grouped into four parts that each fit in one comment (22 to 49 KB, each with the design notes and the evidence entries of its own requirements). Each part lists what it waits on in other parts. |

The task keys (`T1` to `T62` and `T74` to `T80`) are the same in the full plan and in the parts.
When the spec is split, each part gets its own numbering from `T1`. The
"Waits on other parts" list in each file then becomes `blocked by org/repo#N`
lines.

## The parts

| part | slices | requirements | tasks |
|---|---|---|---|
| A Policy core | S0 host variables, S1 host files and box files, S2 hash pins, S3 coexist | 82 | 23 |
| B Principals and prompts | S4 packages, S5 hooks, S6 prompts and trust, S7 loadouts | 58 | 17 |
| C Verdict, mounted paths and convert | S8 see what was ignored, S9 one start path and mounted host paths, S10 convert and default | 31 | 10 |
| D Credentials and network | S11 ask rules and credentials, S12 network and certificates, S13 decide again at restart and resume | 54 | 18 |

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

## One start path for every box

Spec 32 no longer names a session or a task in a requirement. A requirement states a setting of the box and applies to every box that has it (AGENTS.md, "Naming: box, Box Type, sandbox").

- Retired requirements: UPOL-132 to 135, 141 to 146 and 193. Each restated for a task what another requirement states for any box. UPOL-174 and 176 now carry one verdict check and one verdict shape for hooks, packages, patch files and mounted host paths. UPOL-137 now says every command that starts a box accepts `--no-prompt`.
- Slice S9 is "One start path and mounted host paths". T41 makes `min task run` start its box through the shared gate and drop the gate of its own. It now sits in slice S0, so no box command skips the gate. T42 and T43 decide the patches that mount a host path, in a new `box_mounts.rs` that any box uses. T44 and the second verdict check are gone. T60 lost its `task.rs` wiring.
- Part 0 still says "patch" until it lands. The spec's requirement names for mounted patches are `upol_mounted_patch_*`.
- Open question for the author: T60's `observability:` is `none`, and the tree has a signal it could use (the plan check asks about it at checkpoint 2).

## After Bryan's review of 2026-12-12

- UPOL-238 (new): a restart and a resume decide the requests again, so an allow once holds for one run. T75 is the new task, in slice S13.
- An organization's default is a vote (BEP-107), and UPOL-225 says so in the release notes. No task changes for it.
- An Ignored network item stays declared and the verdict marks it. T56 keeps the host in the expanded spec.
- UPOL-236 (new): T74 says what an approval of a certificate, a wide subnet or host_ip allows. UPOL-237 (new): T60 amends spec 28 for the two flags.
- UPOL-067 and UPOL-225 now name release-note checks, UPOL-221 covers all three defaults, and UPOL-192 covers a coexist request of a credential.

## After the adversarial review of 2026-12-15

Three reviewers read the plan: one for spec fidelity, one against the tree, one for order and delivery risk. The plan now follows one rule: it says where a change goes and which requirement it serves, and the spec says what the change does. About 130 layer notes that restated a behaviour now name the symbol and the requirement ids, and the Design notes keep only structure.

- Credentials: T79 (new) combines the user outcome with the organization's table (UPOL-234, BEP-107) before T52 and T53 read it. T53 no longer carries its own, narrower rule.
- Callers: T77 (new) hands the Cedar policy to the code that read the TOML policy (`config.rs`, `task.rs`, the `mip` gate) and adds the dependency lines. T1 stays in the policy crate.
- Order: T41 (one start path) and T46 (`min policy convert`) moved into slice S0, so `min task run` is gated from the first slice and the convert command exists before the TOML policy stops being read.
- Layers: T9 and T42 name `minimald/src/env.rs`, not `exec/process.rs`. Tasks that change the verdict type list the files that match it. T15 has its own command file. T41 adds `--no-prompt` in `cli.rs`.
- Mounts and the verdict: T39 checks hooks, packages and patch files. T42 extends the check to mounted paths and T59 to network items. T78 (new) holds a create under a read-write mount until `min` answers (UPOL-173, 177, 179).
- Network: T56 to T58 run in order, and `box_network.rs` (new) decides the requests, so `mfile` only reports them. T59 owns UPOL-216.
- Restart: T75 tests resume, each category and the principals from the box record. T76 (new) covers the credential that is not Allowed. T80 (new) joins slice S13.
- Loadouts: T35 and T36 now split by requirement, so the built-in loadout goes in the task that restores the banner.
- Tests: the exceptions of UPOL-012, 056 and 151, the `--yes` coexist branches, the verdict checks, UPOL-206 for ingress and certificates, and the Kani harness of UPOL-183 (renamed, with a deferred test line in T50).
- T60 now waits on T61, so the flag exists before the page describes it.

Not changed: tasks that edit the same file now follow each other where I saw it (T8 to T11, T56 to T58), but the walk is still close to a line. `consumes:` stays `none` for files that exist today.
