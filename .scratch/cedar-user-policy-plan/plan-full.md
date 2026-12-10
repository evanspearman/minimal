<!-- plan:v1 spec=docs/specs/32-spec-cedar-user-policy/32-spec-cedar-user-policy.md repo=gominimal/minimal epic=gominimal/inbox#1231 commit=c4db878956e482a1ccd25fdff69c9e779548bd9a -->
## Survey
- repo: gominimal/minimal (origin)
- one test: just test, just test-one, just test-archive, just test-installer
- verify commands: just test-one, none, the release notes exist only when the release is cut, and no file in the tree holds them before then (gominimal/inbox#1231, none, the release notes exist only when the release is cut, and no file in the tree holds them before then, none, no test can see a future change to the hash computation today (gominimal/inbox#1231
- missing crates: none
- lanes: kani, proptest
- gated: * (.github/CODEOWNERS)
- frozen: ? (AGENTS.md:160), .github/workflows/ (AGENTS.md:245), .github/workflows/ (CONTRIBUTING.md:53), .github/ (CONTRIBUTING.md:55)
- spikes dir: docs/spikes (6 findings)
- specs dir: docs/specs (33 documents)
- diagnostics: diagnostics (crates/diagnostics), diag (crates/minimal/src/diag), 10-spec-diagnostics (docs/specs)
- observability: tracing (opentelemetry, opentelemetry-otlp, opentelemetry-semantic-conventions, opentelemetry_sdk, tracing, tracing-opentelemetry), logs (tracing-appender, tracing-subscriber)
## Constraints
None.
## Open questions
None.
## Slices
- S0 — Decide host variables: `min` reads `user_policy.cedar` and decides each host variable that a project inherits as a `readHostVariable` request, with the four outcomes, the prompt and the headless refusal. This slice follows the epic's order of work up to its first gate. The order is the file (S1), the outcomes (S2), the principals (S3) and one gate (S6).
- S1 — Host files, box variables and box files: Patch in a host file, set a variable or place a file in a box, and see the same four outcomes.
- S2 — Pin a rule to a hash: Run min policy hash on a project, change one of its files, and be asked again.
- S3 — Coexist: A loadout that holds a secret refuses a box that also reads a host file.
- S4 — Packages from other upstreams: Approve or ignore a package from another upstream and see the box start without it.
- S5 — Lifecycle hooks by name: Approve a lifecycle hook by name and see an unapproved hook skipped.
- S6 — Prompts and trust: Answer a prompt permanently, trust a project, or see a ready-to-paste rule when no prompt is possible.
- S7 — Loadouts: Trust a loadout, and create a box with no loadout and no built-in one.
- S8 — See what the policy ignored: Run min box show and see each item the policy ignored, with the rule that decided it.
- S9 — Tasks: Run min task run and see the same decisions, prompts and refusals as a session box.
- S10 — Convert and default policy: Run min policy convert on a TOML policy and get a Cedar file, and see a default policy on a new install.
- S11 — Ask rules and credentials: Write an ask rule to keep a question, and approve a credential for one project.
- S12 — Network and certificates: Open egress to a host, publish a port, share the host network or trust a CA certificate, and see each one decided.
## Spikes
None.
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
### T21 — Decide packages from other upstreams
  slice: S4
  kind: task
  covers: UPOL-057, UPOL-058, UPOL-059, UPOL-060, UPOL-061, UPOL-062
  size: L
  est: 360 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial says the box did not start and names the package, its upstream and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - packages:
      - crates/user-policy/src/entities.rs: adds Package entities from the upstream url and package name
      - crates/boxes/src/daemon/composer.rs: sends min every package from a non-default upstream with its locked commit
      - crates/boxes/src/client/handler.rs: decides an installPackage request for each listed package and each dependency
      test: just test-one upol_package_entity
      test: just test-one upol_daemon_names_non_default_packages
      test: just test-one upol_default_upstream_makes_no_request
      test: just test-one upol_install_package_request
      test: just test-one upol_install_dependency_request
      test: just test-one upol_install_denied_fails
  produces: none
  consumes: none
  proof: A package from another upstream is installed only when the policy allows it.
  depends on:
    - blocked by T7
    - blocked by T20
### T22 — Leave out an ignored package and ask about the rest
  slice: S4
  kind: task
  covers: UPOL-063, UPOL-180, UPOL-160, UPOL-161, UPOL-162
  size: L
  est: 280 code, 350 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the prompt names the upstream, the package and the locked commit
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - packages:
      - crates/boxes/src/client/handler.rs: leaves out an ignored package, or exits when another package depends on it
      - crates/minimal/src/prompt.rs: asks about a package and writes a rule pinned to its locked commit
      test: just test-one upol_install_ignored_left_out
      test: just test-one upol_install_ignored_dependency_fails
      test: just test-one upol_package_prompt_shows_locked_commit
      test: just test-one upol_permanent_answer_pins_locked_commit
      test: just test-one upol_permanent_answer_pins_resource_commit
  produces: none
  consumes: none
  proof: A package that a rule ignores is missing from the box, and the box starts.
  depends on:
    - blocked by T21
### T23 — Print a rule for a package request
  slice: S4
  kind: task
  covers: UPOL-103, UPOL-181
  size: M
  est: 120 code, 140 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the printed rule includes the locked commit
  observability: one log line for each printed rule
  layers:
    - prompt:
      - crates/minimal/src/prompt.rs: asks about a package only with the request prompt, and prints a rule that pins the locked commit
      test: just test-one upol_no_trust_prompt_for_packages
      test: just test-one upol_printed_install_rule_pins_commits
  produces: none
  consumes: none
  proof: A headless run prints a rule for a package that pins the package to its locked commit.
  depends on:
    - blocked by T21
### T24 — Prove package decisions end to end
  slice: S4
  kind: integration
  covers: none
  size: S
  est: 100 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the package and the outcome
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: a case with a package from a second upstream
      test: just test-one upol_s4_end_to_end
  produces: none
  consumes: none
  proof: Approve or ignore a package from another upstream and see the box start without it.
  depends on:
    - blocked by T21
    - blocked by T22
    - blocked by T23
### T25 — Require a name on every lifecycle hook
  slice: S5
  kind: task
  covers: UPOL-064, UPOL-065, UPOL-066, UPOL-067
  size: M
  est: 160 code, 210 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the parse error names the file and the line of the hook
  observability: one log line for each refused hook declaration, with the file and the hook name
  layers:
    - parse:
      - crates/boxes/src/core/lifecyclehook.rs: refuses a hook with no name or a repeated name, with exit 3
      - crates/boxes/src/core/hooks.rs: carries the hook name into the request
      - docs/reference/loadouts.md: shows the required name key
      test: just test-one upol_hook_without_name_fails
      test: just test-one upol_duplicate_hook_name_fails
      test: just test-one upol_docs_show_hook_name
  produces: none
  consumes: none
  proof: A hook with no name stops the parse and the message names the file and the hook.
  depends on:
    - blocked by T7
    - blocked by T20
### T26 — Decide each hook and event
  slice: S5
  kind: task
  covers: UPOL-068, UPOL-069, UPOL-070, UPOL-071, UPOL-072, UPOL-073
  size: L
  est: 340 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial names the hook, the event and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - hooks:
      - crates/boxes/src/client/handler.rs: gate_pending_hooks decides one executeLifecycleHook request for each hook and event
      - crates/boxes/src/wire/policy.rs: the hook verdict has one entry for each event
      - crates/minimald/src/box_manager/handle.rs: runs a hook for an event only when its outcome is Allowed
      test: just test-one upol_hook_request_per_event
      test: just test-one upol_later_hook_events_use_activation_outcome
      test: just test-one upol_hook_verdict_per_event
      test: just test-one upol_hook_runs_only_when_allowed
      test: just test-one upol_hook_denied_fails
      test: just test-one upol_hook_ignored_skipped
  produces: none
  consumes: none
  proof: A hook that the policy ignores is skipped for that event, and the others run.
  depends on:
    - blocked by T25
### T27 — Approve hooks by name at the prompt
  slice: S5
  kind: task
  covers: UPOL-074, UPOL-075, UPOL-175
  size: M
  est: 240 code, 210 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: the prompt lists each hook and event that it covers
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - prompt:
      - crates/minimal/src/prompt.rs: asks once for each principal with Undecided hooks, and writes one rule for each listed hook and event
      - docs/specs/11-spec-lifecycle-hooks/11-spec-lifecycle-hooks.md: states that the user policy decides every hook
      test: just test-one upol_hook_prompt_once_per_principal
      test: just test-one upol_hook_permanent_answer_rule_per_hook
      test: just test-one upol_specs_10_11_follow_policy
  produces: none
  consumes: none
  proof: A user approves a project hook once by name and is not asked again for that hook.
  depends on:
    - blocked by T26
### T28 — Prove hook decisions end to end
  slice: S5
  kind: integration
  covers: none
  size: S
  est: 100 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the hook, the event and the outcome
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: a case with an approved, an ignored and an unapproved hook
      test: just test-one upol_s5_end_to_end
  produces: none
  consumes: none
  proof: Approve a lifecycle hook by name and see an unapproved hook skipped.
  depends on:
    - blocked by T25
    - blocked by T26
    - blocked by T27
### T29 — Offer the scope and the pin on a permanent answer
  slice: S6
  kind: task
  covers: UPOL-087, UPOL-089, UPOL-090, UPOL-092, UPOL-093, UPOL-094
  size: L
  est: 360 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the prompt says the earlier approval no longer matches because the principal changed
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - prompt:
      - crates/minimal/src/prompt.rs: asks for the scope, adds a sha256 pin and the box name, and offers no rule wider than the request
      - crates/user-policy/src/rules.rs (new): finds a rule that nearly matches an Undecided request except for its pin
      - crates/user-policy/src/lib.rs: declares the rules module
      test: just test-one upol_permanent_answer_pins_hash
      test: just test-one upol_permanent_answer_scope_question
      test: just test-one upol_only_this_box_rule
      test: just test-one upol_prompt_offers_no_wider_rule
      test: just test-one upol_prompt_says_principal_changed
      test: just test-one upol_prompt_first_request
  produces: none
  consumes: none
  proof: A user pins an approval to the hash of a project and is asked again after the project changes.
  depends on:
    - blocked by T7
    - blocked by T17
### T30 — Ask once whether to trust a principal
  slice: S6
  kind: task
  covers: UPOL-095, UPOL-096, UPOL-097, UPOL-098, UPOL-099, UPOL-100
  size: L
  est: 340 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the prompt says the rule permits every action for the scope and names the boxes it covers
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - trust:
      - crates/minimal/src/prompt.rs: asks about the principal before the request, with three choices
      - crates/user-policy/src/rules.rs: writes permit(principal == <principal>, action, resource) with an id
      test: just test-one upol_trust_prompt_for_new_principal
      test: just test-one upol_trust_prompt_for_changed_principal
      test: just test-one upol_trust_prompt_project_scope
      test: just test-one upol_trust_prompt_choices
      test: just test-one upol_trust_rule_written
      test: just test-one upol_pinned_trust_rule_written
  produces: none
  consumes: none
  proof: A user trusts a project once and every later request from it is allowed.
  depends on:
    - blocked by T29
### T31 — Follow up on a trust answer
  slice: S6
  kind: task
  covers: UPOL-101, UPOL-102, UPOL-104, UPOL-105
  size: L
  est: 240 code, 280 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the first two trust choices say that the rule permits every action
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - trust:
      - crates/minimal/src/prompt.rs: continues with request prompts when the user picks no blanket approval, and decides again under the new rule
      - crates/user-policy/src/rules.rs: finds and replaces a stale pinned trust rule with the same scope
      test: just test-one upol_no_blanket_approval_continues
      test: just test-one upol_stale_trust_rule_replaced
      test: just test-one upol_trust_prompt_states_effect
      test: just test-one upol_trust_choice_redecides
  produces: none
  consumes: none
  proof: A user who trusts a project at its current contents sees the old pinned rule replaced.
  depends on:
    - blocked by T30
### T32 — Print rules for a headless run and refuse in the dashboard
  slice: S6
  kind: task
  covers: UPOL-109, UPOL-110, UPOL-111
  size: M
  est: 200 code, 210 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the dashboard error says the request needs a decision and names the command to run
  observability: one log line for each refused request
  layers:
    - print:
      - crates/minimal/src/prompt.rs: limits a printed project rule to the box, and gives each rule a cli- id with the UTC time
      - crates/minimal/src/dash/app.rs: refuses an Undecided request with a one-line error and asks nothing
      test: just test-one upol_printed_rule_box_limited
      test: just test-one upol_printed_rule_ids_unique
      test: just test-one upol_dash_refuses_undecided
  produces: none
  consumes: none
  proof: A headless run prints rules that the user can paste into the file as they are.
  depends on:
    - blocked by T29
### T33 — Prove prompts and trust end to end
  slice: S6
  kind: integration
  covers: none
  size: S
  est: 120 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the prompt text and the rule written
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: cases for a permanent answer, a trust answer and a headless refusal
      test: just test-one upol_s6_end_to_end
  produces: none
  consumes: none
  proof: Answer a prompt permanently, trust a project, or see a ready-to-paste rule when no prompt is possible.
  depends on:
    - blocked by T29
    - blocked by T30
    - blocked by T31
    - blocked by T32
### T34 — Identify a loadout
  slice: S7
  kind: task
  covers: UPOL-015, UPOL-016, UPOL-019, UPOL-021
  size: L
  est: 240 code, 280 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a prompt names the loadout by its root path
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - entities:
      - crates/user-policy/src/entities.rs: adds Loadout entities with path, sha256, packages, name and a tag for each variable
      - crates/minimal/src/loadouts.rs: passes the canonical root of a directory or flat loadout
      test: just test-one upol_loadout_entity_id
      test: just test-one upol_flat_loadout_entity_id
      test: just test-one upol_loadout_attributes
      test: just test-one upol_loadout_variable_tags
  produces: none
  consumes: none
  proof: A rule that names one loadout decides no request from another loadout.
  depends on:
    - blocked by T7
    - blocked by T33
### T35 — Decide every loadout through the policy
  slice: S7
  kind: task
  covers: UPOL-076, UPOL-077, UPOL-078, UPOL-079, UPOL-080, UPOL-081
  size: L
  est: 260 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the orientation banner shows without a request when no loadout is selected
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - reading:
      - crates/minimal/src/loadouts.rs: reads loadouts only from <config>/minimal/loadouts and decides all of their requests
      - crates/boxes/src/core/loadout.rs: composes no built-in loadout
      - docs/reference/user-policy.md: shows the loadout trust rule with and without a sha256 pin
      test: just test-one upol_one_loadouts_directory
      test: just test-one upol_no_loadout_skips_gate
      test: just test-one upol_loadout_trust_rule
      test: just test-one upol_docs_show_trust_rule
      test: just test-one upol_no_builtin_loadout
      test: just test-one upol_banner_without_loadout
  produces: none
  consumes: none
  proof: A rule that permits a loadout allows every request that the loadout makes.
  depends on:
    - blocked by T34
### T36 — Keep the banner and the prompt with no built-in loadout
  slice: S7
  kind: task
  covers: UPOL-082, UPOL-083, UPOL-084
  size: M
  est: 160 code, 210 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the shell shows the orientation banner with no prompt before it
  observability: one log line when the banner is shown, with the box entry name
  layers:
    - banner:
      - crates/minimal/src/loadouts.rs: leaves default (built-in) out of MINIMAL_LOADOUTS and the banner
      - crates/boxes/src/core/loadout.rs: uses PS1 and PROMPT_COMMAND from a loadout when its request is Allowed
      test: just test-one upol_no_builtin_in_loadouts_env
      test: just test-one upol_loadout_prompt_override
      test: just test-one upol_empty_project_no_input_succeeds
  produces: none
  consumes: none
  proof: A box with no loadout shows the banner and the prompt, and min asks nothing.
  depends on:
    - blocked by T35
### T37 — Prove loadout trust end to end
  slice: S7
  kind: integration
  covers: none
  size: S
  est: 100 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the loadout and the outcome
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: cases for a trusted loadout and a box with no loadout
      test: just test-one upol_s7_end_to_end
  produces: none
  consumes: none
  proof: Trust a loadout, and create a box with no loadout and no built-in one.
  depends on:
    - blocked by T34
    - blocked by T35
    - blocked by T36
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
### T50 — Add the ask effect
  slice: S11
  kind: task
  covers: UPOL-182, UPOL-183, UPOL-184, UPOL-185, UPOL-186, UPOL-187
  size: L
  est: 300 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the headless error names the id of each ask rule, or its position, and says the user can change the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - outcome:
      - crates/user-policy/src/outcome.rs: accepts @effect("ask") on a forbid; ask beats ignore, and a plain forbid beats ask
      - crates/minimal/src/prompt.rs: offers only allow once, ignore once, abort and deny permanently for an ask rule, and names the rule
      - crates/minimal/src/cmd/boxes/create.rs: fails with exit 2 naming the ask rule when there is no prompt and prints no rule
      test: just test-one upol_ask_effect_accepted
      test: just test-one upol_outcome_ask_beats_ignore
      test: just test-one upol_ask_rule_prompt_choices
      test: just test-one upol_ask_rule_prompt_names_rule
      test: just test-one upol_ask_rule_headless_fails_naming_rule
      test: just test-one upol_ask_rule_headless_prints_no_rule
  produces: none
  consumes: none
  proof: A user writes an ask rule and is asked every time, with no way to allow it for good.
  depends on:
    - blocked by T20
    - blocked by T33
    - blocked by T40
    - blocked by T49
### T51 — Decide whether a box can access a credential
  slice: S11
  kind: task
  covers: UPOL-188, UPOL-189, UPOL-190, UPOL-191, UPOL-226, UPOL-227
  size: L
  est: 360 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal names the project and the credential
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - credential:
      - crates/user-policy/src/entities.rs: adds BoxCredential entities for a broker grant, a store item and a client_env value
      - crates/minimal/src/credential_approval.rs: decides accessBoxCredential with the project as principal, after the check that the user holds the credential
      - crates/minimal/src/mint.rs: mints a sealed member or sends a store reference only when every request is Allowed
      test: just test-one upol_credential_entity_ids_and_attributes
      test: just test-one upol_credential_access_request_project_principal
      test: just test-one upol_client_env_credential_no_read_host_variable
      test: just test-one upol_missing_credential_refused_before_decision
      test: just test-one upol_ignored_credential_in_box_record
      test: just test-one upol_credential_minted_only_when_allowed
  produces: none
  consumes: none
  proof: A project that is not approved for a credential gets no credential in its box.
  depends on:
    - blocked by T50
### T52 — Decide the request and the coexist requests of an item together
  slice: S11
  kind: task
  covers: UPOL-195, UPOL-196, UPOL-197, UPOL-198, UPOL-199, UPOL-229
  size: L
  est: 340 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the question names the item and the principal of each request that it covers
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - lifecycle:
      - crates/boxes/src/client/handler.rs: decides a coexist request for each principal when a credential or network request is Allowed, and takes effect only when all are Allowed
      - crates/minimal/src/prompt.rs: asks one question for the item and each Undecided request that it covers
      test: just test-one upol_network_credential_coexist_requests_for_every_principal
      test: just test-one upol_network_credential_needs_request_and_coexist
      test: just test-one upol_network_credential_denied_names
      test: just test-one upol_network_credential_ignored_left_out
      test: just test-one upol_network_credential_prompt_names_principal_and_item
      test: just test-one upol_network_credential_one_prompt_per_item
  produces: none
  consumes: none
  proof: One question approves an item for its request and for every principal that must coexist with it.
  depends on:
    - blocked by T51
### T53 — Ask about a credential and combine with the organization table
  slice: S11
  kind: task
  covers: UPOL-192, UPOL-200, UPOL-234, UPOL-235
  size: L
  est: 300 code, 280 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the question says which project and which credential, and what an approval lets the code in the box do
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - combine:
      - crates/minimal/src/credential_approval.rs: consults the organization table when the user outcome is Undecided, and asks only when the combined decision is ask
      - crates/client-config/src/credential_rules.rs: denies, then asks, then allows across the two sources
      - crates/minimal/src/prompt.rs: says which project and which credential, and what an approval lets the code do; offers no permanent allow under an organization ask
      test: just test-one upol_yes_flag_does_not_answer_credential_prompt
      test: just test-one upol_credential_prompt_states_project_credential_and_effect
      test: just test-one upol_undecided_credential_consults_organization_table
      test: just test-one upol_organization_ask_prompt_choices
  produces: none
  consumes: none
  proof: A credential that the organization allows needs no question, and one that it asks about cannot be allowed for good.
  depends on:
    - blocked by T51
### T54 — Convert credential rules to Cedar
  slice: S11
  kind: task
  covers: UPOL-219, UPOL-220, UPOL-221
  size: M
  est: 200 code, 210 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the comment for an ask default says that an organization allow default decides an unmatched request
  observability: one log line for each converted credential rule
  layers:
    - convert:
      - crates/user-policy/src/convert.rs: writes accessBoxCredential rules for a [credential-rules] table, and a comment for an ask default
      - crates/client-config/src/credential_rules.rs: exposes the rules for conversion
      test: just test-one upol_convert_credential_rule_with_project
      test: just test-one upol_convert_credential_rule_without_project
      test: just test-one upol_convert_unspecified_ask_writes_comment
  produces: none
  consumes: none
  proof: Running min policy convert keeps each approved project approved for its credential.
  depends on:
    - blocked by T51
### T55 — Prove ask rules and credentials end to end
  slice: S11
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
      - crates/minimal/tests/cli.rs: cases for an ask rule, an approved credential and an organization allow
      test: just test-one upol_s11_end_to_end
  produces: none
  consumes: none
  proof: Write an ask rule to keep a question, and approve a credential for one project.
  depends on:
    - blocked by T50
    - blocked by T51
    - blocked by T52
    - blocked by T53
    - blocked by T54
### T56 — Decide egress hosts and subnets
  slice: S12
  kind: task
  covers: UPOL-201, UPOL-202, UPOL-203, UPOL-204, UPOL-205, UPOL-206
  size: L
  est: 340 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial names the host or subnet, the principal and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - egress:
      - crates/user-policy/src/entities.rs: adds BoxEgress entities for a host and a subnet, with kind and value
      - crates/mfile/src/expand.rs: decides a setBoxEgress request for each added host, and none for a flag, [upstream] or a default
      - crates/boxes/src/core/egress.rs: leaves out an Ignored host only, and keeps the service credential
      test: just test-one upol_egress_entity_ids_and_attributes
      test: just test-one upol_egress_item_set_request
      test: just test-one upol_service_host_set_request
      test: just test-one upol_loadout_egress_decided_before_join
      test: just test-one upol_ignored_service_host_leaves_rest
      test: just test-one upol_principal_less_values_make_no_request
  produces: none
  consumes: none
  proof: A project that opens egress to a host is asked, and an ignored host leaves the rest of its service in place.
  depends on:
    - blocked by T45
    - blocked by T55
### T57 — Decide ingress ports and the host network mode
  slice: S12
  kind: task
  covers: UPOL-207, UPOL-208, UPOL-209, UPOL-210, UPOL-211, UPOL-212
  size: L
  est: 300 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial names the port or the mode, the project and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - network:
      - crates/user-policy/src/entities.rs: adds BoxIngress and BoxNetworkMode entities
      - crates/mfile/src/expand.rs: decides setBoxIngress for a mapping and a dynamic range, and setBoxNetworkMode for host_ip only
      test: just test-one upol_ingress_entity_ids_and_attributes
      test: just test-one upol_ingress_mapping_set_request
      test: just test-one upol_ingress_dynamic_range_set_request
      test: just test-one upol_network_mode_entity
      test: just test-one upol_host_ip_mode_set_request
      test: just test-one upol_narrower_modes_make_no_request
  produces: none
  consumes: none
  proof: A project that publishes a port or shares the host network is asked first.
  depends on:
    - blocked by T45
    - blocked by T55
### T58 — Decide the CA certificates a box trusts
  slice: S12
  kind: task
  covers: UPOL-213, UPOL-214, UPOL-215, UPOL-216, UPOL-228
  size: L
  est: 260 code, 350 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial names the certificate subject and fingerprint and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - certs:
      - crates/user-policy/src/entities.rs: adds BoxCertificate entities by SHA-256 fingerprint
      - crates/minimal/src/trusted_cas.rs: decides setBoxCertificate for each entry, and a readHostFile request first for a file source
      test: just test-one upol_certificate_entity_and_attributes
      test: just test-one upol_trusted_ca_set_request
      test: just test-one upol_trusted_ca_file_read_request
      test: just test-one upol_ignored_network_items_in_verdict_and_record
      test: just test-one upol_trusted_ca_keychain_and_pem_make_no_extra_request
  produces: none
  consumes: none
  proof: A certificate enters the box only when its request is Allowed.
  depends on:
    - blocked by T45
    - blocked by T55
### T59 — Send network and certificate verdicts to the daemon
  slice: S12
  kind: task
  covers: UPOL-217, UPOL-218
  size: M
  est: 240 code, 140 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: the refusal names the item that the verdict left out
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - verdict:
      - crates/boxes/src/wire/policy.rs: one verdict entry for each egress item, ingress item, network mode and certificate
      - crates/boxes/src/daemon/composer.rs: refuses a box whose verdict has no entry for a declared item
      test: just test-one upol_verdict_covers_network_and_certificate_items
      test: just test-one upol_network_verdict_fails_closed
  produces: none
  consumes: none
  proof: The daemon refuses a box that declares an egress item the verdict did not name.
  depends on:
    - blocked by T56
    - blocked by T57
    - blocked by T58
### T60 — Give a task box the same requests and describe the change
  slice: S12
  kind: task
  covers: UPOL-193, UPOL-222, UPOL-225
  size: M
  est: 200 code, 140 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the release note says a project with these settings asks once for each item
  observability: one log line for each request of a task box, as for a session box
  layers:
    - task:
      - crates/minimal/src/task.rs: decides the same credential and network requests for a task box
      - crates/user-policy/src/default_policy.cedar: adds commented examples for credentials, egress, ingress and host_ip
      - docs/reference/user-policy.md: describes the new actions, resources and the ask annotation
      test: just test-one upol_task_box_gets_same_network_and_credential_requests
      test: just test-one upol_default_policy_network_credential_examples
  produces: none
  consumes: none
  proof: A task that opens egress to a host is asked the same question as a session box.
  depends on:
    - blocked by T59
### T61 — Let --yes answer network requests once
  slice: S12
  kind: task
  covers: UPOL-230, UPOL-231, UPOL-232, UPOL-233
  size: M
  est: 200 code, 280 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: the refusal for an ask rule names the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - yes:
      - crates/minimal/src/prompt.rs: with --yes, answers an Undecided egress, ingress, mode or certificate request as allow once, skips the trust prompt, and writes no rule
      - crates/minimal/src/cmd/boxes/create.rs: fails with exit 2 for an ask rule, and lets --no-prompt win
      test: just test-one upol_yes_flag_answers_network_prompts_once
      test: just test-one upol_yes_flag_does_not_answer_ask_rule
      test: just test-one upol_yes_flag_skips_trust_prompt
      test: just test-one upol_no_prompt_overrides_yes_flag
  produces: none
  consumes: none
  proof: A script that passes --yes opens a host in the box once and writes no rule.
  depends on:
    - blocked by T59
### T62 — Prove network and certificates end to end
  slice: S12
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
      - crates/minimal/tests/cli.rs: cases for egress, ingress, host_ip, a certificate and --yes
      test: just test-one upol_s12_end_to_end
  produces: none
  consumes: none
  proof: Open egress to a host, publish a port, share the host network or trust a CA certificate, and see each one decided.
  depends on:
    - blocked by T56
    - blocked by T57
    - blocked by T58
    - blocked by T59
    - blocked by T60
    - blocked by T61
## Already exists
None.
## Residue
None.
