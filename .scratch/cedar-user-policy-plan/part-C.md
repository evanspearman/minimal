# Part C — Verdict, tasks and convert

## Waits on other parts

- T38 "Send the verdict and keep ignored items" waits on T12 "Prove file and variable decisions end to end" (slice S1, Part A)
- T38 "Send the verdict and keep ignored items" waits on T24 "Prove package decisions end to end" (slice S4, Part B)
- T41 "Decide the variables of a task" waits on T20 "Prove coexist end to end" (slice S3, Part A)
- T41 "Decide the variables of a task" waits on T24 "Prove package decisions end to end" (slice S4, Part B)
- T41 "Decide the variables of a task" waits on T12 "Prove file and variable decisions end to end" (slice S1, Part A)
- T46 "Convert a TOML policy to Cedar" waits on T6 "Refuse when no prompt is possible" (slice S0, Part A)
- T46 "Convert a TOML policy to Cedar" waits on T7 "Prove host variable decisions end to end" (slice S0, Part A)

## Slices

- S8 — See what the policy ignored: Run min box show and see each item the policy ignored, with the rule that decided it.
- S9 — Tasks: Run min task run and see the same decisions, prompts and refusals as a session box.
- S10 — Convert and default policy: Run min policy convert on a TOML policy and get a Cedar file, and see a default policy on a new install.

## Tasks

### T38 — Send the verdict and keep ignored items
  slice: S8
  kind: task
  covers: UPOL-113, UPOL-114, UPOL-115, UPOL-116, UPOL-117
  size: L
  est: 320 code, 350 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: min box show names each ignored item, its principal and the rule
  observability: one log line for each verdict sent, with the count of Ignored items
  layers:
    - record:
      - crates/boxes/src/wire/policy.rs: each verdict carries what decided it
      - crates/boxes/src/core/record.rs: keeps each Ignored item with its principal, resource and deciding rule
      - crates/minimal/src/cmd/boxes/show.rs: lists the Ignored items in a user-policy section
      - docs/specs/29-spec-box-local-first/29-spec-box-local-first.md: states that the box record lists the Ignored items
      test: just test-one upol_verdict_carries_rule_id
      test: just test-one upol_ignored_loadout_item_sent_without_value
      test: just test-one upol_box_record_keeps_ignored_items
      test: just test-one upol_box_show_lists_ignored_items
      test: just test-one upol_specs_carry_ignored_items
  produces: none
  consumes: none
  proof: A user runs min box show and reads which rule left each item out of the box.
  depends on:
    - blocked by T12
    - blocked by T24
### T39 — Refuse a box that has no verdict
  slice: S8
  kind: task
  covers: UPOL-174, UPOL-176
  size: M
  est: 240 code, 140 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: the refusal names the item that the verdict left out
  observability: one log line for each refusal, with the item kind and name
  layers:
    - daemon:
      - crates/boxes/src/daemon/composer.rs: refuses to activate a box when the verdict omits an item it declares, or names a different commit
      - crates/boxes/src/client/handler.rs: returns one entry for each hook, package and patch file the daemon names
      test: just test-one upol_session_verdict_fails_closed
      test: just test-one upol_session_verdict_covers_every_item
  produces: none
  consumes: none
  proof: The daemon refuses a box whose verdict leaves out a hook, a package or a patch file.
  depends on:
    - blocked by T38
### T40 — Prove the verdict end to end
  slice: S8
  kind: integration
  covers: none
  size: S
  est: 100 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the verdict entries
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: a case that ignores an item and reads it back in min box show
      test: just test-one upol_s8_end_to_end
  produces: none
  consumes: none
  proof: Run min box show and see each item the policy ignored, with the rule that decided it.
  depends on:
    - blocked by T38
    - blocked by T39
### T41 — Decide the variables of a task
  slice: S9
  kind: task
  covers: UPOL-132, UPOL-133, UPOL-134, UPOL-135, UPOL-136, UPOL-137
  size: L
  est: 340 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal says the task did not start and names the variable
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - task:
      - crates/minimal/src/task.rs: decides readHostVariable and setBoxVariable requests for a task, with the project hash pins
      - crates/minimal/src/prompt.rs: shows a task the same prompts and refusals as a session
      - crates/mip/src/cmd_run.rs: refuses a task with inherited host values when run inside a box
      test: just test-one upol_task_host_variable_request
      test: just test-one upol_task_literal_variable_request
      test: just test-one upol_task_variable_coexist
      test: just test-one upol_task_pinned_rules
      test: just test-one upol_in_box_run_refuses_host_variables
      test: just test-one upol_task_path_same_gate
  produces: none
  consumes: none
  proof: A task that inherits a host variable gets it only when the policy allows it.
  depends on:
    - blocked by T12
    - blocked by T20
    - blocked by T24
    - blocked by T40
### T42 — Decide the read-only patch keys of a task
  slice: S9
  kind: task
  covers: UPOL-138, UPOL-140, UPOL-158, UPOL-159, UPOL-163, UPOL-166
  size: L
  est: 300 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal names the file under the directory that the policy denied
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - patches:
      - crates/minimal/src/task.rs: decides a readHostFile request for a key and for each file under a directory key; a key under ~/ makes none
      - docs/reference/user-policy.md: describes the writeBoxFile gate on the path where each key is placed
      test: just test-one upol_task_patch_read_request
      test: just test-one upol_task_home_patch_no_request
      test: just test-one upol_task_patch_dir_descendant_requests
      test: just test-one upol_task_patch_dir_descendant_denied
      test: just test-one upol_task_patch_dir_only_allowed_files
      test: just test-one upol_reference_describes_write_box_file
  produces: none
  consumes: none
  proof: A task reads only the files under a patch directory that the policy allows.
  depends on:
    - blocked by T41
### T43 — Decide the read-write patch keys of a task
  slice: S9
  kind: task
  covers: UPOL-139, UPOL-157, UPOL-172, UPOL-173, UPOL-177, UPOL-179
  size: L
  est: 320 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal names the path and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - patches:
      - crates/minimal/src/task.rs: decides read and write requests for a read-write key, and creates a file only at an allowed path
      - crates/boxes/src/wire/policy.rs: the verdict for a file key carries the canonical path
      test: just test-one upol_task_patch_read_write_requests
      test: just test-one upol_task_patch_write_box_file_request
      test: just test-one upol_task_patch_rw_dir_descendant_requests
      test: just test-one upol_task_patch_rw_dir_new_file_gated
      test: just test-one upol_task_patch_rw_dir_only_allowed_reads
      test: just test-one upol_task_file_key_bound_to_verdict_path
  produces: none
  consumes: none
  proof: A task can create a file under a read-write key directory only where the policy allows.
  depends on:
    - blocked by T41
### T44 — Mount and install only what the verdict allows
  slice: S9
  kind: task
  covers: UPOL-141, UPOL-142, UPOL-143, UPOL-144, UPOL-145, UPOL-146
  size: L
  est: 300 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the refusal says the daemon had no verdict or the key is not in the verdict
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - verdict:
      - crates/minimal/src/task.rs: sends the daemon a verdict for the patches and packages of a task
      - crates/minimald/src/exec/process.rs: mounts only the keys that the verdict allows, and installs only the allowed packages
      - crates/mip/src/cmd_run.rs: refuses an in-box run of a task that declares patches, with exit 2
      test: just test-one upol_task_patch_verdict_sent
      test: just test-one upol_task_mounts_only_allowed_keys
      test: just test-one upol_task_patch_verdict_fails_closed
      test: just test-one upol_in_box_run_refuses_patches
      test: just test-one upol_task_install_package_request
      test: just test-one upol_task_installs_only_allowed_packages
  produces: none
  consumes: none
  proof: A task with a denied patch key does not start and the refusal names the key.
  depends on:
    - blocked by T42
    - blocked by T43
### T45 — Prove task decisions end to end
  slice: S9
  kind: integration
  covers: none
  size: S
  est: 120 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the task, the request and the outcome
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: cases that run a task with a variable, a patch key and a package
      test: just test-one upol_s9_end_to_end
  produces: none
  consumes: none
  proof: Run min task run and see the same decisions, prompts and refusals as a session box.
  depends on:
    - blocked by T41
    - blocked by T42
    - blocked by T43
    - blocked by T44
### T46 — Convert a TOML policy to Cedar
  slice: S10
  kind: task
  covers: UPOL-118, UPOL-119, UPOL-120, UPOL-121, UPOL-126, UPOL-169
  size: L
  est: 380 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the refusal when only the TOML file exists names the command to run, and an existing Cedar file is kept without --force
  observability: one log line for each rule converted or left as a comment
  layers:
    - convert:
      - crates/user-policy/src/convert.rs (new): converts allow, deny and ignore rules and globs into permit and forbid rules that match the schema
      - crates/user-policy/src/lib.rs: declares the convert module
      - crates/boxes/src/core/policy.rs: exposes the old TOML rules for conversion
      - crates/minimal/src/cli.rs: adds the policy convert verb with -f and --force
      test: just test-one upol_toml_without_cedar_refuses
      test: just test-one upol_convert_writes_cedar_keeps_toml
      test: just test-one upol_convert_glob_to_like
      test: just test-one upol_convert_unconvertible_as_comment
      test: just test-one upol_converted_policy_validates
      test: just test-one upol_convert_refuses_to_replace
  produces: none
  consumes: none
  proof: Running min policy convert on a TOML policy writes a Cedar file that min accepts.
  depends on:
    - blocked by T6
    - blocked by T7
### T47 — Convert hook rules and mark an unreviewed file
  slice: S10
  kind: task
  covers: UPOL-122, UPOL-123, UPOL-124, UPOL-125, UPOL-164, UPOL-165
  size: L
  est: 300 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: min convert prints how many rules it converted and how many it left, and the refusal names the file to review
  observability: one log line for each converted rule
  layers:
    - convert:
      - crates/user-policy/src/convert.rs: converts [hooks] rules with an exact root or a root glob, prints the counts, and marks the file unreviewed when a rule cannot convert
      - crates/minimal/src/cmd/boxes/create.rs: stops every box start while the unreviewed mark stays
      test: just test-one upol_convert_prints_counts
      test: just test-one upol_convert_rule_kinds
      test: just test-one upol_convert_hooks_exact_root
      test: just test-one upol_convert_hooks_root_glob
      test: just test-one upol_convert_marks_file_unreviewed
      test: just test-one upol_unreviewed_policy_refuses
  produces: none
  consumes: none
  proof: A converted file with an unconvertible rule stops every box until the user reviews it.
  depends on:
    - blocked by T46
### T48 — Write a default policy for a new install
  slice: S10
  kind: task
  covers: UPOL-127, UPOL-128, UPOL-129, UPOL-130, UPOL-131, UPOL-150
  size: L
  est: 240 code, 420 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the default file has comments that show a trust rule and a pinned rule
  observability: one log line when the default is written
  layers:
    - default:
      - crates/user-policy/src/default_policy.cedar (new): the default policy: no permit, forbid rules for secret paths, ignore for .DS_Store, and commented examples
      - crates/user-policy/src/lib.rs: writes the default when neither policy file exists
      - crates/minimal/src/cmd/boxes/create.rs: keeps policy convert and policy hash usable when the file is invalid
      test: just test-one upol_default_policy_written
      test: just test-one upol_default_policy_validates_no_permit
      test: just test-one upol_default_policy_forbids_secret_dirs
      test: just test-one upol_default_policy_ignores_ds_store
      test: just test-one upol_default_policy_examples
      test: just test-one upol_policy_commands_run_with_broken_policy
  produces: none
  consumes: none
  proof: A new user who runs min gets a default policy that denies the usual secrets and allows nothing.
  depends on:
    - blocked by T46
### T49 — Prove convert and the default end to end
  slice: S10
  kind: integration
  covers: none
  size: S
  est: 100 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the converted file
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: cases for convert and for a first run with no policy file
      test: just test-one upol_s10_end_to_end
  produces: none
  consumes: none
  proof: Run min policy convert on a TOML policy and get a Cedar file, and see a default policy on a new install.
  depends on:
    - blocked by T46
    - blocked by T47
    - blocked by T48
