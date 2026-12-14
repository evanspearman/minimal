# Part 0 — Rename patches to attachments

This part comes before part A. It is not in `plan-full.md` and the plan check
has not seen it. It covers no requirement of the spec, and the plan format
allows that only in a join task. The tasks here carry `covers: none`.

## Waits on other parts

None. Parts A to D wait on this part. See "What the other parts need" at the end.

## What the rename covers

Only the box meaning of "patch": the files and directories that a loadout, a
project or a task copies or mounts from the host. The word has three other
meanings in the tree. This part does not touch them.

| keeps the name | why |
|---|---|
| The package patch ledger: `patches[]` in a build spec, `revision`, the `kind`, `cve` and `sha256` fields, and `.patch` files (`crates/stdlib/minimal-ncl`, `crates/common`) | A build spec patches source code. A box attachment copies a host file. |
| `PatchedBuild` and `patched_slot` (`crates/op/src/patched.rs`, `crates/common/src/spec_hash.rs`) | A development build against edited dependencies. |
| `vendor/*/patches`, the Cargo `[patch]` table, and the word "dispatch" | Not this concept. |
| The `[patches]` table of the 0.8 `user_policy.toml` | It is the 0.8 file format. The convert command in slice S10 reads it by that name. |


## Decisions

Decided by the author. None is open.

- **Old key name.** The config key is `attachments`. `patches` and `patch` stay accepted as aliases with no warning, because the user-facing text rule forbids a new line before the box shell on a healthy start. A later change removes the aliases.
- **Wire names.** The serialised names change with the Rust names: `patches` becomes `attachments`, and the `Wire…Patch…` names become `Wire…Attachment…`. The repository does not support a client and a daemon of different versions, so the wire keeps no old name and no alias.
- **Task key.** The canonical key of a task is `attachments`. `attachment`, `patches` and `patch` stay aliases, as for the other config files.
- **Stored records.** A box record on disk and a stored spec use the new serialised name when written. They accept the old name when read, so a box that was created before the change still shows its files. This is the planner's choice and the one place where an old name survives outside a config file.

## Slices

- R1 — Write attachments in config: A loadout, a project or a task that writes `attachments` gets the same files as one that writes `patches`, and the old key still works.
- R2 — Say attachment in the code: The Rust names, the file names and the printed messages say attachment, and no behaviour changes.
- R3 — Say attachment in the documents: The reference pages, the concept pages and the specs say attachment, and a check keeps the old word out.

Order: R1 first, then R2, then R3. R2 and R3 are renames and each task here is
its own pull request, as the repository rule on renames requires.

## Tasks

### T63 — Accept attachments as the config key
  slice: R1
  kind: task
  covers: none
  size: M
  est: 90 code, 170 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: a file that sets two names of the key fails with the parser's duplicate-field error, and the error names the file
  observability: none: the key is read at parse time and the parser logs nothing today
  layers:
    - config-key:
      - crates/mfile/src/tasks.rs: the task key `patch` gets the name `attachments` and keeps `attachment`, `patches` and `patch` as aliases (the alias line is near line 38)
      - crates/mfile/src/lib.rs: the project and defaults tables accept `attachments` for the same field
      - crates/boxes/src/core/loadout.rs: the loadout field is read as `attachments` and as `patches`
      - crates/boxes/src/core/policy.rs: the policy field that holds the expanded rows reads both names
      test: just test-one attachments_key_in_loadout
      test: just test-one attachments_key_in_project_defaults
      test: just test-one attachments_key_in_task
      test: just test-one patches_key_still_accepted
      test: just test-one both_key_names_set_fails
  produces: none
  consumes: none
  proof: A loadout that writes `attachments = [ … ]` puts the same files in a box as one that writes `patches = [ … ]`.

### T64 — Prove the key end to end
  slice: R1
  kind: integration
  covers: none
  size: S
  est: 140 code, 60 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed block prints the config it wrote and the file it expected in the box
  observability: the block reads the box's setup log
  layers:
    - e2e:
      - scripts/session-e2e.sh: the hooks, loadouts and shells block writes the key as `attachments`, and one case keeps the old key `patches`
      test: just test-one attachments_e2e_both_keys
  produces: none
  consumes: none
  proof: A loadout with `attachments` and a loadout with `patches` both put their file in the session home.
  depends on:
    - blocked by T63

### T65 — Rename the names in mfile, mctx and mip
  slice: R2
  kind: task
  covers: none
  size: L
  est: 380 code, 320 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: a rename that misses a use fails to compile and names the old identifier
  observability: none: a rename adds no runtime behaviour
  layers:
    - mfile:
      - crates/mfile/src/lib.rs: EnvPatches, PatchSetting and PatchHomeError become EnvAttachments, AttachmentSetting and AttachmentHomeError
      - crates/mfile/src/spec.rs: the `patches` export field in the stored spec is renamed to `attachments` in Rust and in the serialised form, and the reader accepts `patches` as an alias
      - crates/mfile/src/package_composable.rs: uses the new names
      - crates/mfile/src/project_composable.rs: uses the new names
    - mctx:
      - crates/mctx/src/patch_hook.rs: the file becomes attachment_hook.rs, and TaskPatchGate and TaskPatchPolicy become TaskAttachmentGate and TaskAttachmentPolicy
      - crates/mctx/src/env.rs: uses the new names
      - crates/mctx/src/config.rs: uses the new names
      - crates/mctx/src/lib.rs: declares the renamed module
    - mip:
      - crates/mip/src/patch_gate.rs: the file becomes attachment_gate.rs, and the `[patches]` policy table it reads keeps its name
      - crates/mip/src/main.rs: declares the renamed module
      - crates/mip/src/cmd_run.rs: uses the new names
      test: just test-one attachment_gate
      test: just test-one attachment_hook
  produces:
    - crates/mip/src/attachment_gate.rs
    - crates/mctx/src/attachment_hook.rs
  consumes: none
  proof: `just ci` passes with no change to any test result, and `git grep -n "EnvPatches"` finds nothing.

### T66 — Rename the names in the boxes core
  slice: R2
  kind: task
  covers: none
  size: L
  est: 420 code, 470 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: a rename that misses a use fails to compile and names the old identifier
  observability: none: a rename adds no runtime behaviour
  layers:
    - core:
      - crates/boxes/src/core/primitives.rs: Patch, Patches and the destination types become Attachment, Attachments and the matching names, and the serialised names change with them
      - crates/boxes/src/core/compose.rs: the composition of attachments, its errors and its conflict type are renamed
      - crates/boxes/src/core/compose/conflict.rs: uses the new names
      - crates/boxes/src/core/enumerate.rs: the enumeration of attachment files is renamed
      - crates/boxes/src/core/loadout.rs: the field is renamed in Rust and in the serialised form
      - crates/boxes/src/core/policy.rs: the policy that holds the expanded rows is renamed
      - crates/boxes/docs/COMPOSITION.md: the composition note says attachment
      test: just test-one compose_attachment_conflict
      test: just test-one compose_attachment_destination_rules
  produces: none
  consumes: none
  proof: `just ci` passes with no change to any test result, and the composition note names attachments.
  depends on:
    - blocked by T65

### T67 — Rename the names in the boxes wire, client and daemon
  slice: R2
  kind: task
  covers: none
  size: L
  est: 360 code, 420 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: a wire test that fails shows the serialised JSON next to the expected JSON
  observability: none: a rename adds no runtime behaviour
  layers:
    - wire:
      - crates/boxes/src/wire/request.rs: WireSessionPatch, WirePendingPatch and WirePatchVerdict become WireSessionAttachment and the matching names, and the serialised names change with them, with no `rename` that keeps the old name and no alias
      - crates/boxes/src/wire/policy.rs: uses the new names
      - crates/boxes/src/store.rs: the stored field is renamed in Rust and written as `attachments`, and the reader accepts `patches` as an alias
      test: just test-one wire_attachment_serialised_names
      test: just test-one store_reads_old_patches_field
    - client-daemon:
      - crates/boxes/src/client/handler.rs: gate_pending_patches and classify_patch_file are renamed
      - crates/boxes/src/client/composer.rs: uses the new names
      - crates/boxes/src/daemon/composer.rs: uses the new names
      - crates/boxes/tests/client_flow1.rs: uses the new names
      - crates/boxes/tests/client_flow2.rs: uses the new names
      - crates/minimal-client/src/lib.rs: uses the new names
      - crates/minimal-client/src/file_upload.rs: uses the new names
      test: just test-one client_flow_attachments
  produces: none
  consumes: none
  proof: A request, a verdict and a box record carry the name attachments on the wire and on disk, and a box record written before the change still shows its files.
  depends on:
    - blocked by T66

### T68 — Rename the names in minimald and min
  slice: R2
  kind: task
  covers: none
  size: L
  est: 330 code, 260 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: a rename that misses a use fails to compile and names the old identifier
  observability: none: a rename adds no runtime behaviour
  layers:
    - minimald:
      - crates/minimald/src/task_patches.rs: the file becomes task_attachments.rs, and its gate type is renamed
      - crates/minimald/src/env.rs: uses the new names
      - crates/minimald/src/rpc.rs: uses the new names
      - crates/minimald/src/box_actor.rs: uses the new names
      - crates/minimald/src/box_actor/setup.rs: uses the new names, and the on-disk marker name stays
      - crates/minimald-rpc/src/lib.rs: the RPC field is renamed in Rust and in the serialised form
    - min:
      - crates/minimal/src/prompt.rs: the prompt types are renamed
      - crates/minimal/src/task.rs: uses the new names
      - crates/minimal/src/loadouts.rs: uses the new names
      - crates/minimal/src/cmd/boxes/create.rs: uses the new names
      - crates/minimal/src/cmd/mod.rs: uses the new names
      - crates/minimal/src/dash/rpc.rs: uses the new names
      test: just test-one task_attachment_gate
      test: just test-one box_actor_attachment_setup
  produces: none
  consumes: none
  proof: `just ci` passes with no change to any test result, and no Rust identifier outside the table at the top names a patch.
  depends on:
    - blocked by T65
    - blocked by T67

### T69 — Say attachment in what the commands print
  slice: R2
  kind: task
  covers: none
  size: M
  est: 70 code, 140 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: a pinned message that changes fails its test and prints both texts
  observability: none: the task changes text and nothing else
  layers:
    - messages:
      - crates/boxes/src/core/primitives.rs: "patch destination must not be empty" becomes "attachment destination must not be empty", and the two other destination errors change the same way
      - crates/boxes/src/core/compose.rs: "patch destination `{dest}` has conflicting sources:" becomes "attachment destination `{dest}` has conflicting sources:", and the three other errors change the same way
      - crates/mctx/src/env.rs: "read-only patch source `{declared}` does not exist" becomes "read-only attachment source `{declared}` does not exist"
      - crates/mip/src/attachment_gate.rs: the refusal that names `patch.dir."<path>"` names `attachments.dir."<path>"`, and the `[patches] allow` snippet keeps its name because it is the 0.8 policy table
      - crates/minimal/src/cmd/mod.rs: "Failed to upload composition patches" becomes "Failed to upload composition attachments"
      - crates/minimal/src/dash/rpc.rs: "uploading composition patches" becomes "uploading composition attachments"
      test: just test-one attachment_destination_errors
      test: just test-one task_refusal_names_attachments_key
      test: just test-one composition_upload_error_text
    - pinned-elsewhere:
      - crates/minimal/tests/cli.rs: cases that read the old texts are updated
      - scripts/session-e2e.sh: greps of the old texts are updated
  produces: none
  consumes: none
  proof: A task that declares a key under a refused path fails with a message that names `attachments.dir` and the path.
  depends on:
    - blocked by T68

### T70 — Prove the rename changes no behaviour
  slice: R2
  kind: integration
  covers: none
  size: M
  est: 150 code, 110 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: the check prints each file and line where an old name remains
  observability: none: the check reads source files
  layers:
    - guard:
      - scripts/check-attachment-names.sh (new): fails when a Rust identifier or a path contains "patch" and the line is not in the list of kept names in the table at the top of this part
      - justfile: a recipe that runs the check, and the pre-pull-request recipe calls it
      test: just test-one attachments_r2_end_to_end
  produces:
    - scripts/check-attachment-names.sh
  consumes: none
  proof: `just ci` and `just e2e` pass, and the check finds no name that it does not list as kept.
  depends on:
    - blocked by T65
    - blocked by T66
    - blocked by T67
    - blocked by T68
    - blocked by T69

### T71 — Say attachment in the reference and concept pages
  slice: R3
  kind: task
  covers: none
  size: M
  est: 260 code, 0 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: `just lint-prose` names each alert with its file and line
  observability: none: the task edits documents
  layers:
    - docs:
      - docs/reference/tasks.md: the `patches` section becomes `attachments`, and it says that `patch` and `patches` are aliases
      - docs/reference/loadouts.md: the `patches` section and its anchor become `attachments`
      - docs/reference/minimal-dot-toml.md: the key rows, the example and the session table say attachments
      - docs/reference/user-policy.md: the 0.8 `[patches]` table keeps its name, and the prose around it says which table that is
      - docs/reference/cli-min.md: says attachments where it means box files
      - docs/reference/cli-mip.md: says attachments where it means a task's mounts
      - docs/concepts/loadouts.md: "File patches" becomes "File attachments", and the example config and the list output use the new word
      - docs/concepts/sessions.md: says attachments
      - docs/guide/tasks.md: says attachments
      - docs/guide/dev-shell.md: says attachments
      - docs/guide/agents.md: says attachments
      - docs/guide/box-types.md: says attachments
      - docs/guide/migrate-to-minimal-session.md: says attachments
      test: just lint-prose docs/reference/tasks.md docs/reference/loadouts.md docs/reference/minimal-dot-toml.md docs/reference/user-policy.md docs/concepts/loadouts.md
  produces: none
  consumes: none
  proof: A reader of the loadout page finds `attachments` in every example, and the old key listed as an alias.
  depends on:
    - blocked by T63

### T72 — Say attachment in the specs
  slice: R3
  kind: task
  covers: none
  size: M
  est: 150 code, 0 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: `just lint-prose` and the spec linter name each finding with its file and line
  observability: none: the task edits documents
  layers:
    - specs:
      - docs/specs/32-spec-cedar-user-policy/32-spec-cedar-user-policy.md: "patch" becomes "attachment" where it means a box file, and each `verify:` name `upol_patch_*` and `upol_task_patch_*` becomes `upol_attachment_*` and `upol_task_attachment_*`
      - docs/specs/29-spec-box-local-first/29-spec-box-local-first.md: the loadout and project rows say attachments
      - docs/specs/11-spec-lifecycle-hooks/11-spec-lifecycle-hooks.md: says attachments where it means box files
      - docs/specs/24-spec-box-egress-proxy/24-spec-box-egress-proxy.md: checked for the box meaning, and changed only where it has one
      - docs/specs/28-spec-box-cli/28-spec-box-cli.md: checked in the same way
      test: just lint-prose docs/specs/32-spec-cedar-user-policy/32-spec-cedar-user-policy.md docs/specs/29-spec-box-local-first/29-spec-box-local-first.md docs/specs/11-spec-lifecycle-hooks/11-spec-lifecycle-hooks.md
  produces: none
  consumes: none
  proof: A search of spec 32 for "patch" finds only the 0.8 `[patches]` table and the package patch ledger.
  depends on:
    - blocked by T69

### T73 — Prove the documents are clean
  slice: R3
  kind: integration
  covers: none
  size: S
  est: 40 code, 30 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: the check prints each file and line where an old word remains
  observability: none: the check reads documents
  layers:
    - guard:
      - scripts/check-attachment-names.sh: the check also reads `docs/` and `crates/*/docs`, with a list of kept uses
      test: just test-one attachments_r3_end_to_end
  produces: none
  consumes: none
  proof: `just lint-prose --all` reports no new alert, and the check finds no old word outside the kept list.
  depends on:
    - blocked by T70
    - blocked by T71
    - blocked by T72

## What the other parts need

- **Part A waits on T70 and T73.** Its tasks name `crates/mip/src/patch_gate.rs`.
  After T65 the file is `crates/mip/src/attachment_gate.rs`.
- **Names in parts A to D to change after this part lands:**
  - The files `patch_gate.rs`, `patch_hook.rs` and `task_patches.rs`.
  - The functions `gate_pending_patches`, `classify_patch_file` and `gate_task_patches`.
  - The types `EnvPatches`, `PatchSetting` and `TaskPatchPolicy`.
  - The test names `upol_patch_*` and `upol_task_patch_*`, which T72 renames in the spec.
  - The word "patch" in titles, layer notes and proofs of T8, T9, T11, T42, T43 and the join tasks of S1 and S9.
- **Do not change** the 0.8 `[patches]` table name in the parts that read the old
  `user_policy.toml`, or the convert task in slice S10.
