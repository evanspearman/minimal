# Part B — Principals and prompts

## Waits on other parts

- T21 "Decide packages from other upstreams" waits on T20 "Prove coexist end to end" (slice S3, Part A)
- T21 "Decide packages from other upstreams" waits on T7 "Prove host variable decisions end to end" (slice S0, Part A)
- T25 "Require a name on every lifecycle hook" waits on T20 "Prove coexist end to end" (slice S3, Part A)
- T25 "Require a name on every lifecycle hook" waits on T7 "Prove host variable decisions end to end" (slice S0, Part A)
- T29 "Offer the scope and the pin on a permanent answer" waits on T17 "Prove pinned rules end to end" (slice S2, Part A)
- T29 "Offer the scope and the pin on a permanent answer" waits on T7 "Prove host variable decisions end to end" (slice S0, Part A)
- T34 "Identify a loadout" waits on T7 "Prove host variable decisions end to end" (slice S0, Part A)

## Slices

- S4 — Packages from other upstreams: Approve or ignore a package from another upstream and see the box start without it.
- S5 — Lifecycle hooks by name: Approve a lifecycle hook by name and see an unapproved hook skipped.
- S6 — Prompts and trust: Answer a prompt permanently, trust a project, or see a ready-to-paste rule when no prompt is possible.
- S7 — Loadouts: Trust a loadout, and create a box with no loadout and no built-in one.

## Design

- A new crate `crates/user-policy` holds the policy engine. `src/lib.rs` loads `user_policy.cedar` from the config directory and checks it against the embedded schema, and `minimal` calls it for every request.
- The outcome mapping is one pure function in `crates/user-policy/src/outcome.rs`. It takes a summary of the Cedar answer, which is the decision, the matching rules and their `@effect` annotations, and returns Allowed, Ignored, Denied or Undecided. Nothing in it reads a file, a clock or global state, so a model checker can read the whole function.
- Entities and the request context are built in `crates/user-policy/src/entities.rs`: Project entities with `path`, `sha256`, `upstream_url` and `upstream_commit`, and `context.box`. The content hash of a principal is `crates/user-policy/src/hash.rs`, a SHA-256 over a versioned header and the principal's files, with no git and no ignore file, and with a symlink hashed as its target text.
- The rules writer, `crates/user-policy/src/rules.rs`, finds a rule that nearly matches an Undecided request except for its pin, and writes the rule that a permanent answer or a headless refusal prints. `crates/user-policy/src/convert.rs` turns allow, deny and ignore rules and globs into `permit` and `forbid` rules that match the schema.
- `crates/minimal` asks and refuses. `crates/minimal/src/prompt.rs` is the one place a question is built and answered, and the headless refusal and the `--yes` answer pass through it. A command never decides a request itself.
- A credential request has one effective outcome. `crates/minimal/src/credential_approval.rs` takes the user policy's outcome for an `accessBoxCredential` request, consults the organization's table in `crates/client-config/src/credential_rules.rs` as the architecture of record states, and returns the outcome that every later step reads: the question, the coexist requests and the mint.
- A restart and a resume run the same gate as a creation, with the principals that the box record names, so an allow once for a mount, a network item, a credential or a start hook holds for one run, and a later forbid reaches those items at the box's next start. The gate covers only what a start applies. A host file copied into the box, a package installed in it and a certificate trusted in it stay on the box's disk until the user removes them, and the gate does not undo them.
- A coexist request is decided after its request is Allowed, for each principal in the box, and a box item takes effect only when the request and every coexist request on it are Allowed.

### Evidence

#### UPOL-071
  tool: proptest
  items: upol_hook_runs_only_when_allowed
  statement:
    proptest! {
        #[test]
        fn upol_hook_runs_only_when_allowed(events in prop::collection::vec((any::<bool>(), any_outcome()), 0..8)) {
            let occurs: Vec<bool> = events.iter().map(|e| e.0).collect();
            let outcomes: Vec<Outcome> = events.iter().map(|e| e.1).collect();
            let runs = hook_runs(&occurs, &outcomes);
            for i in 0..events.len() {
                prop_assert_eq!(runs[i], occurs[i] && outcomes[i] == Outcome::Allowed);
            }
        }
    }
  bound: proptest default 256 cases, hooks of up to 7 events
  narrower: the spec's domain is every hook and a hook of 8 or more events is not generated. The hook process itself is left to the example tests
  controls:
    - hook_runs runs the hook for an event whose outcome is Undecided
    - hook_runs runs the hook for an event whose outcome is Ignored
  expected:
    - upol_hook_runs_only_when_allowed: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-092
  tool: proptest
  items: upol_prompt_offers_no_wider_rule
  statement:
    proptest! {
        #![proptest_config(ProptestConfig::with_cases(256))]
        #[test]
        fn upol_prompt_offers_no_wider_rule(req in any_request(), other in differing_request(&req)) {
            for rule in offered_rules(&req) {
                prop_assert!(rule_matches(&rule, &req));
                prop_assert!(!rule_matches(&rule, &other));
            }
        }
    }
  bound: proptest default 256 cases, the differing request changes the principal, the action or the resource of the first
  narrower: the spec's domain is every request and every other request that differs, and the generator covers requests built from a bounded alphabet of names and paths, so a rule wider in a way that only an unlisted name shows is not reached
  controls:
    - offered_rules drops the resource condition from the rule it offers, so the rule matches every resource
  expected:
    - upol_prompt_offers_no_wider_rule: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-102
  tool: proptest
  items: upol_stale_trust_rule_replaced
  statement:
    proptest! {
        #![proptest_config(ProptestConfig::with_cases(256))]
        #[test]
        fn upol_stale_trust_rule_replaced((before, stale, after) in file_with_stale_trust_rule(), choice in any_trust_choice()) {
            let text = format!("{before}{}{after}", stale.text);
            let out = replace_stale_trust_rule(&text, &stale.principal, &choice).unwrap();
            let new_rule = rule_at(&out, before.len()).unwrap();
            prop_assert_eq!(new_rule.id, stale.id);
            prop_assert!(out.starts_with(&before));
            prop_assert!(out.ends_with(&after));
        }
    }
  bound: proptest default 256 cases, file text built from a prefix and a suffix of up to 8 other rules, comments and blank lines around one stale rule
  narrower: the statement covers a stale rule whose scope equals the chosen scope, the other-scope case and the no-stale-rule case that adds a rule are left to the example tests
  controls:
    - replace_stale_trust_rule rewrites the whole file through the parser and the printer, so comments and spacing outside the rule change
    - replace_stale_trust_rule drops the @id of the stale rule and writes a fresh one
  expected:
    - upol_stale_trust_rule_replaced: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest

## Tasks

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
  est: 160 code, 240 tests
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
      test: just test-one upol_release_notes_state_hook_name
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
