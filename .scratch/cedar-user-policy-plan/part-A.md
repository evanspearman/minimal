# Part A — Policy core

## Waits on other parts

None.

## Slices

- S0 — Decide host variables: `min` reads `user_policy.cedar` and decides each host variable that a project inherits as a `readHostVariable` request, with the four outcomes, the prompt and the headless refusal. This slice follows the epic's order of work up to its first gate. The order is the file (S1), the outcomes (S2), the principals (S3) and one gate (S6).
- S1 — Host files, box variables and box files: Patch in a host file, set a variable or place a file in a box, and see the same four outcomes.
- S2 — Pin a rule to a hash: Run min policy hash on a project, change one of its files, and be asked again.
- S3 — Coexist: A loadout that holds a secret refuses a box that also reads a host file.

## Tasks

### T1 — Read and check user_policy.cedar
  slice: S0
  kind: task
  covers: UPOL-001, UPOL-002, UPOL-003, UPOL-005, UPOL-006, UPOL-007
  size: L
  est: 420 code, 420 tests
  executor: agent
  difficulty: unknown ground
  model: strongest
  diagnostics: a failed load names the file, the line and what is wrong, with exit 3
  observability: one log line for each load, with the path read and whether it parsed
  layers:
    - policy-crate:
      - Cargo.toml: adds crates/user-policy and the cedar-policy dependency
      - Cargo.lock: records the new dependency
      - crates/user-policy/Cargo.toml (new): declares the crate and its dependencies
      - crates/user-policy/src/lib.rs (new): loads the file from the config directory and checks it against the embedded schema
      - crates/user-policy/schema/user_policy.cedarschema (new): the one schema file: principals, actions, resources and their attributes
      - crates/minimal/src/config.rs: resolves the policy path from the config directory and the --config-dir flag
      - crates/minimal/src/cmd/boxes/create.rs: stops every box-starting command with exit 3 when the file fails to load
      test: just test-one upol_policy_read_from_config_dir
      test: just test-one upol_policy_follows_config_dir_flag
      test: just test-one upol_policy_validated_against_embedded_schema
      test: just test-one upol_resource_string_attributes
      test: just test-one upol_invalid_policy_fails_activation
      test: just test-one upol_unknown_effect_fails_load
  produces:
    - crates/user-policy/src/lib.rs
  consumes: none
  proof: A user who writes a bad rule sees min refuse to start a box and name the file, the line and the problem.
### T2 — Map Cedar answers to the four outcomes
  slice: S0
  kind: task
  covers: UPOL-009, UPOL-010, UPOL-011, UPOL-012, UPOL-013, UPOL-014
  size: L
  est: 260 code, 490 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a failed policy evaluation names the policy by its id in the error
  observability: one log line for each evaluation, with the outcome and the ids of the rules that matched
  layers:
    - outcome:
      - crates/user-policy/src/outcome.rs (new): a pure function from a summary of the Cedar answer to Allowed, Ignored, Denied or Undecided
      - crates/user-policy/src/lib.rs: declares the outcome module
      test: just test-one upol_outcome_allow
      test: just test-one upol_outcome_ignored
      test: just test-one upol_outcome_denied
      test: just test-one upol_outcome_undecided
      test: just test-one upol_evaluation_error_denies
      test: just test-one upol_evaluation_error_names_id
      test (deferred: kani): just test-one kani_outcome_mapping_is_total
  produces: none
  consumes:
    - crates/user-policy/src/lib.rs
  proof: A rule marked ignore leaves an item out, and a plain forbid refuses the box and names the rule.
  depends on:
    - blocked by T1
### T3 — Identify a project and give each request a box context
  slice: S0
  kind: task
  covers: UPOL-017, UPOL-018, UPOL-020, UPOL-022, UPOL-023, UPOL-024
  size: L
  est: 300 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the prompt and the refusal name the project by its path and the box by its entry name
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - entities:
      - crates/user-policy/src/entities.rs (new): builds Project entities with path, sha256, upstream_url and upstream_commit, and the request context.box
      - crates/user-policy/src/lib.rs: declares the entities module
      - crates/minimal/src/cmd/boxes/create.rs: passes the canonical project root and the box entry name to the policy
      test: just test-one upol_project_entity_id_canonical
      test: just test-one upol_project_owns_expanded_entry_items
      test: just test-one upol_project_attributes
      test: just test-one upol_request_context_box
      test: just test-one upol_box_limited_rule_decides_only_its_box
      test: just test-one upol_implicit_entry_box_name
  produces: none
  consumes:
    - crates/user-policy/src/lib.rs
  proof: A rule that names one box of a project decides no request from any other box.
  depends on:
    - blocked by T1
### T4 — Decide each inherited host variable
  slice: S0
  kind: task
  covers: UPOL-008, UPOL-044, UPOL-045, UPOL-112, UPOL-147
  size: L
  est: 340 code, 350 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial names the id of each matching forbid rule, or its position in the file when it has none
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - gate:
      - crates/boxes/src/client/handler.rs: classify_var and gate_pending_vars ask the Cedar policy for a readHostVariable or setBoxVariable request
      - crates/boxes/src/core/compose.rs: carries the outcome of each variable into the composition
      - crates/boxes/src/wire/policy.rs: the variable verdict carries the rule ids that decided it
      test: just test-one upol_toml_policy_not_read
      test: just test-one upol_inherited_variable_read_request
      test: just test-one upol_default_fallback_is_set_request
      test: just test-one upol_denial_names_rule
      test: just test-one upol_activation_decides_before_reading
  produces: none
  consumes: none
  proof: A project that inherits a host variable gets that variable only when the policy allows it.
  depends on:
    - blocked by T2
    - blocked by T3
### T5 — Ask about an Undecided request and remember the answer
  slice: S0
  kind: task
  covers: UPOL-046, UPOL-085, UPOL-086, UPOL-088, UPOL-091
  size: L
  est: 380 code, 350 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the prompt names the principal, the action and the item, and says what each choice writes
  observability: one log line for each answer, with the choice and the rule id written
  layers:
    - prompt:
      - crates/minimal/src/prompt.rs: offers allow once, ignore once, abort, allow permanently, ignore permanently and deny permanently
      - crates/user-policy/src/lib.rs: appends one rule with a prompt- id to user_policy.cedar and leaves every other byte unchanged
      test: just test-one upol_read_variable_prompt_names
      test: just test-one upol_prompt_choices
      test: just test-one upol_permanent_answer_appends_rule
      test: just test-one upol_ignore_permanently_rule
      test: just test-one upol_append_preserves_file
  produces: none
  consumes: none
  proof: A user who answers allow permanently sees the same request allowed the next time with no question.
  depends on:
    - blocked by T4
### T6 — Refuse when no prompt is possible
  slice: S0
  kind: task
  covers: UPOL-004, UPOL-106, UPOL-107, UPOL-108
  size: M
  est: 200 code, 280 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the refusal says min cannot ask because it has no prompt, prints the rule, and names the file to put it in
  observability: one log line for each refusal, with the count of rules printed
  layers:
    - headless:
      - crates/minimal/src/prompt.rs: with --no-prompt, --no-input or no terminal, fails with exit 2 and prints one ready-to-paste Cedar rule for each Undecided request
      - crates/minimal/src/cmd/boxes/create.rs: names <config>/minimal/user_policy.cedar in the refusal
      - docs/reference/user-policy.md: links to the schema file and keeps no copy of it
      test: just test-one upol_reference_links_schema
      test: just test-one upol_headless_no_trust_prompt
      test: just test-one upol_headless_undecided_fails
      test: just test-one upol_headless_prints_rules
  produces: none
  consumes: none
  proof: A script that runs min with no terminal gets a refusal that holds the rule to paste.
  depends on:
    - blocked by T4
### T7 — Prove host variable decisions end to end
  slice: S0
  kind: integration
  covers: none
  size: S
  est: 120 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the request, the outcome and the rule that decided it
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: a case that runs min with an allowed, an ignored, a denied and an undecided host variable
      test: just test-one upol_s0_end_to_end
  produces: none
  consumes: none
  proof: `min` reads `user_policy.cedar` and decides each host variable that a project inherits as a `readHostVariable` request, with the four outcomes, the prompt and the headless refusal. This slice follows the epic's order of work up to its first gate. The order is the file (S1), the outcomes (S2), the principals (S3) and one gate (S6).
  depends on:
    - blocked by T1
    - blocked by T2
    - blocked by T3
    - blocked by T4
    - blocked by T5
    - blocked by T6
### T8 — Decide the host files that a patch copies
  slice: S1
  kind: task
  covers: UPOL-038, UPOL-039, UPOL-040, UPOL-041, UPOL-042, UPOL-043
  size: L
  est: 360 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal names the file, the project or loadout that asked, and the rule that denied it
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - files:
      - crates/mip/src/patch_gate.rs: decides a readHostFile request for each host file a patch copies, and for each symlink on its path
      - crates/boxes/src/client/handler.rs: gate_pending_patches and classify_patch_file use the Cedar outcome
      - crates/user-policy/src/entities.rs: adds HostFile entities with a path attribute
      test: just test-one upol_patch_file_read_request
      test: just test-one upol_symlink_two_requests
      test: just test-one upol_symlink_needs_both_allowed
      test: just test-one upol_symlink_denied_fails
      test: just test-one upol_symlink_ignored_left_out
      test: just test-one upol_rules_not_expanded
  produces: none
  consumes: none
  proof: A patch that copies a file through a symlink is refused unless both paths are allowed.
  depends on:
    - blocked by T7
### T9 — Copy a patched file only from what the policy decided
  slice: S1
  kind: task
  covers: UPOL-148, UPOL-167, UPOL-168, UPOL-171
  size: L
  est: 300 code, 280 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refused copy says the file changed after the decision and that min decided again
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - copy:
      - crates/boxes/src/client/handler.rs: copies from a snapshot of the decided file, or decides again when the symlink target changes
      - crates/minimald/src/exec/process.rs: places a file only when the destination and its parents are not symlinks
      - docs/specs/29-spec-box-local-first/29-spec-box-local-first.md: states that loadout patches are readHostFile requests under the user policy
      test: just test-one upol_spec29_follows_policy
      test: just test-one upol_patch_copies_decided_file
      test: just test-one upol_symlink_retarget_decides_again
      test: just test-one upol_patch_refuses_symlink_destination
  produces: none
  consumes: none
  proof: A file that changes between the decision and the copy is decided again before it enters the box.
  depends on:
    - blocked by T8
### T10 — Decide the variables that a project or loadout sets
  slice: S1
  kind: task
  covers: UPOL-047, UPOL-048, UPOL-049, UPOL-050, UPOL-051, UPOL-052
  size: L
  est: 340 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial says the box did not start and names the variable and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - vars:
      - crates/boxes/src/client/handler.rs: decides a setBoxVariable request for each literal variable before loadouts merge
      - crates/boxes/src/core/compose.rs: composes the box with the loadout value when an Ignored rule hides the other
      - crates/minimal/src/prompt.rs: asks about an Undecided setBoxVariable request
      test: just test-one upol_literal_variable_set_request
      test: just test-one upol_set_variable_prompt_shows_value
      test: just test-one upol_set_variable_denied_names
      test: just test-one upol_gate_before_loadout_merge
      test: just test-one upol_ignored_variable_resolves_conflict
      test: just test-one upol_loadout_host_values_held
  produces: none
  consumes: none
  proof: A variable that a rule ignores leaves the box without it, and the other loadout value stays.
  depends on:
    - blocked by T7
### T11 — Decide the files that a patch places in a box
  slice: S1
  kind: task
  covers: UPOL-152, UPOL-153, UPOL-154, UPOL-155, UPOL-156
  size: L
  est: 320 code, 350 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial says the box did not start and names the path in the box and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - write:
      - crates/boxes/src/client/handler.rs: decides a writeBoxFile request on the absolute path in the box
      - crates/minimal/src/prompt.rs: asks about an Undecided writeBoxFile request
      - crates/boxes/src/wire/policy.rs: the patch verdict carries the writeBoxFile outcome
      test: just test-one upol_patch_write_box_file_request
      test: just test-one upol_write_box_file_prompt_shows_path
      test: just test-one upol_write_box_file_denied_names
      test: just test-one upol_patch_file_needs_read_and_write
      test: just test-one upol_write_box_file_ignored_left_out
  produces: none
  consumes: none
  proof: A file whose box path the policy denies stops the box from starting, with the path named.
  depends on:
    - blocked by T8
### T12 — Prove file and variable decisions end to end
  slice: S1
  kind: integration
  covers: none
  size: S
  est: 120 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the request and the outcome
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: cases for a patched host file, a symlinked file, a literal variable and a placed file
      test: just test-one upol_s1_end_to_end
  produces: none
  consumes: none
  proof: Patch in a host file, set a variable or place a file in a box, and see the same four outcomes.
  depends on:
    - blocked by T8
    - blocked by T9
    - blocked by T10
    - blocked by T11
### T13 — Compute the content hash of a principal
  slice: S2
  kind: task
  covers: UPOL-025, UPOL-026, UPOL-027, UPOL-028, UPOL-029, UPOL-030
  size: L
  est: 300 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a hash failure names the file that min could not read
  observability: one log line for each hash, with the principal and the digest
  layers:
    - hash:
      - crates/user-policy/src/hash.rs (new): SHA-256 over the versioned header and the files of a principal, with no git, no ignore file and symlinks as target text
      - crates/user-policy/src/lib.rs: declares the hash module
      test: just test-one upol_content_hash_definition
      test: just test-one upol_content_hash_without_git_repo
      test: just test-one upol_content_hash_file_set
      test: just test-one upol_content_hash_ignores_machine_ignore_files
      test: just test-one upol_content_hash_symlink_as_target_text
      test: just test-one upol_content_hash_matches_git_tree
  produces: none
  consumes: none
  proof: The hash of a clean checkout equals the hash of the same files with no git repository.
  depends on:
    - blocked by T7
    - blocked by T12
### T14 — Keep the hash stable across layouts and renames
  slice: S2
  kind: task
  covers: UPOL-031, UPOL-032, UPOL-033, UPOL-034, UPOL-149
  size: L
  est: 260 code, 280 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a failed activation names the unreadable file
  observability: one log line for each hash, with the principal, the action, the resource and the outcome
  layers:
    - hash:
      - crates/user-policy/src/hash.rs: flat and directory loadouts hash alike, a rename or mode change changes the hash, and a read failure fails the activation
      - crates/minimal/src/loadouts.rs: computes the hash before the first gate that needs it
      - crates/minimal/src/task.rs: computes the hash on the task path too
      test: just test-one upol_content_hash_flat_equals_directory
      test: just test-one upol_content_hash_changes_with_files
      test: just test-one upol_content_hash_before_first_gate
      test: just test-one upol_unreadable_file_fails
  produces: none
  consumes: none
  proof: A loadout in a flat layout and the same loadout in a directory give one hash.
  depends on:
    - blocked by T13
### T15 — Print the hash with min policy hash
  slice: S2
  kind: task
  covers: UPOL-035, UPOL-036, UPOL-037
  size: M
  est: 180 code, 210 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: a .toml path is refused with a message that names the directory to give instead
  observability: one log line each time the command prints a hash, with the path it hashed
  layers:
    - cli:
      - crates/minimal/src/cli.rs: adds the policy hash verb
      - crates/minimal/src/cmd/mod.rs: dispatches min policy hash
      - docs/reference/cli-min.md: documents min policy hash
      test: just test-one upol_policy_hash_prints_hash
      test: just test-one upol_policy_hash_flat_loadout
      test: just test-one upol_policy_hash_refuses_toml_path
  produces: none
  consumes: none
  proof: Running min policy hash on a project directory prints one hash that a rule can pin.
  depends on:
    - blocked by T13
### T16 — Stage exactly the bytes that the gate hashed
  slice: S2
  kind: task
  covers: UPOL-170, UPOL-178
  size: M
  est: 200 code, 140 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: a refused upload says which file changed after the decision
  observability: one log line for each upload, with the principal, the action, the resource and the outcome
  layers:
    - stage:
      - crates/minimal/src/loadouts.rs: uploads the hashed bytes, with a symlink as its target text
      - crates/boxes/src/client/handler.rs: stages from the hashed snapshot
      test: just test-one upol_staged_files_match_gated_hash
      test: just test-one upol_staged_symlink_is_target_text
  produces: none
  consumes: none
  proof: A file edited after the hash is not the file that enters the box.
  depends on:
    - blocked by T14
### T17 — Prove pinned rules end to end
  slice: S2
  kind: integration
  covers: none
  size: S
  est: 100 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the old and the new hash
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: a case that pins a rule, edits a file and sees the question again
      test: just test-one upol_s2_end_to_end
  produces: none
  consumes: none
  proof: Run min policy hash on a project, change one of its files, and be asked again.
  depends on:
    - blocked by T13
    - blocked by T14
    - blocked by T15
    - blocked by T16
### T18 — Require every principal to coexist with a host item
  slice: S3
  kind: task
  covers: UPOL-053, UPOL-054, UPOL-055
  size: L
  est: 300 code, 210 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal names the principal that refused and the item
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - gate:
      - crates/boxes/src/client/handler.rs: decides a coexist request for each principal once a read request is Allowed
      - crates/boxes/src/client/composer.rs: lists the project, each loadout and each non-default package
      - crates/user-policy/src/entities.rs: adds the coexist actions to the request builder
      test: just test-one upol_coexist_requests_for_every_principal
      test: just test-one upol_coexist_all_allowed
      test: just test-one upol_coexist_denied_fails
  produces: none
  consumes: none
  proof: A host file enters the box only when every principal in it allows the coexist request.
  depends on:
    - blocked by T12
### T19 — Ask or leave out when a coexist request is not allowed
  slice: S3
  kind: task
  covers: UPOL-056, UPOL-151
  size: M
  est: 200 code, 140 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: the prompt names the principal and the item
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - prompting:
      - crates/minimal/src/prompt.rs: asks about an Undecided coexist request and names the principal
      - crates/boxes/src/client/handler.rs: leaves the item out when a coexist request is Ignored and none is Denied
      test: just test-one upol_coexist_prompt_names_principal
      test: just test-one upol_coexist_ignored_leaves_item_out
  produces: none
  consumes: none
  proof: A principal that ignores the item leaves it out of the box, and the box still starts.
  depends on:
    - blocked by T18
### T20 — Prove coexist end to end
  slice: S3
  kind: integration
  covers: none
  size: S
  est: 100 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the principal and the item
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: a case with a loadout that denies coexistence with a host file
      test: just test-one upol_s3_end_to_end
  produces: none
  consumes: none
  proof: A loadout that holds a secret refuses a box that also reads a host file.
  depends on:
    - blocked by T18
    - blocked by T19
