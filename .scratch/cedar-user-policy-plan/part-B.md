# Part B — Principals and prompts

## Waits on other parts

- T21 "Decide packages from other upstreams" waits on T7 "Prove host variable decisions end to end" (slice S0, Part A)
- T21 "Decide packages from other upstreams" waits on T20 "Prove coexist end to end" (slice S3, Part A)
- T25 "Require a name on every lifecycle hook" waits on T7 "Prove host variable decisions end to end" (slice S0, Part A)
- T25 "Require a name on every lifecycle hook" waits on T20 "Prove coexist end to end" (slice S3, Part A)
- T29 "Offer the scope and the pin on a permanent answer" waits on T7 "Prove host variable decisions end to end" (slice S0, Part A)
- T29 "Offer the scope and the pin on a permanent answer" waits on T17 "Prove pinned rules end to end" (slice S2, Part A)
- T34 "Identify a loadout" waits on T7 "Prove host variable decisions end to end" (slice S0, Part A)

## Slices

- S4 — Packages from other upstreams: Approve or ignore a package from another upstream and see the box start without it.
- S5 — Lifecycle hooks by name: Approve a lifecycle hook by name and see an unapproved hook skipped.
- S6 — Prompts and trust: Answer a prompt permanently, trust a project, or see a ready-to-paste rule when no prompt is possible.
- S7 — Loadouts: Trust a loadout, and create a box with no loadout and no built-in one.

## Design

- A new crate `crates/user-policy` holds the policy engine. `src/lib.rs` loads `user_policy.cedar` and checks it against the embedded schema, and `minimal` calls it for every request.
- The outcome mapping is one pure function in `crates/user-policy/src/outcome.rs`. It reads no file, clock or global state, so a model checker can read the whole function.
- Entities and the request context are built in `crates/user-policy/src/entities.rs`. The content hash of a principal is in `crates/user-policy/src/hash.rs`.
- `crates/user-policy/src/rules.rs` writes the rules that a permanent answer or a headless refusal prints, and `crates/user-policy/src/convert.rs` converts the TOML policy.
- `crates/minimal` asks and refuses. `crates/minimal/src/prompt.rs` is the one place a question is built and answered. A command never decides a request itself.
- `crates/minimal/src/credential_approval.rs` returns the one effective outcome of an `accessBoxCredential` request (UPOL-234), and every later step reads it.
- The requests for mounted host paths are decided in `crates/minimal/src/box_mounts.rs`, and the requests for network items in `crates/minimal/src/box_network.rs`.
- A restart and a resume run the same gate as a creation (UPOL-238).
- Coexist requests are decided in the same gate as the request that they follow (UPOL-053 to UPOL-056).
- The plan states where each change goes and in what order. The spec states what each change does, and a task note points at a requirement and does not restate it.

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
      - crates/user-policy/src/entities.rs: Package entities (UPOL-057)
      - crates/boxes/src/daemon/composer.rs: the package list sent to min (UPOL-058)
      - crates/boxes/src/client/handler.rs: the installPackage requests (UPOL-060, UPOL-061)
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
      - crates/boxes/src/client/handler.rs: an Ignored package (UPOL-063, UPOL-180)
      - crates/minimal/src/prompt.rs: the package question and its pinned rule (UPOL-160 to UPOL-162)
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
      - crates/minimal/src/prompt.rs: the package prompt and printed rule (UPOL-103, UPOL-181)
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
      - crates/minimal/tests/cli.rs: the end-to-end case for package decisions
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
      - crates/boxes/src/core/lifecyclehook.rs: the hook name checks (UPOL-064, UPOL-065)
      - crates/boxes/src/core/hooks.rs: the hook name in the request (UPOL-068)
      - docs/reference/loadouts.md: the required name key (UPOL-066)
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
      - crates/boxes/src/client/handler.rs: gate_pending_hooks (UPOL-068, UPOL-069)
      - crates/boxes/src/wire/policy.rs: the hook verdict (UPOL-070)
      - crates/minimald/src/box_manager/handle.rs: the hook run (UPOL-071)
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
      - crates/minimal/src/prompt.rs: the hook question and its rules (UPOL-074, UPOL-075)
      - docs/specs/11-spec-lifecycle-hooks/11-spec-lifecycle-hooks.md: the amended User policy section (UPOL-175)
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
      - crates/minimal/tests/cli.rs: the end-to-end case for hook decisions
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
      - crates/minimal/src/prompt.rs: the scope question, the pin and the request prompt (UPOL-087, UPOL-089, UPOL-090, UPOL-092)
      - crates/user-policy/src/rules.rs (new): the near-match search (UPOL-093, UPOL-094)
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
      - crates/minimal/src/prompt.rs: the trust question (UPOL-095 to UPOL-098)
      - crates/user-policy/src/rules.rs: the trust rule (UPOL-099, UPOL-100)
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
      - crates/minimal/src/prompt.rs: the follow-up after a trust answer (UPOL-101, UPOL-105)
      - crates/user-policy/src/rules.rs: the stale trust rule (UPOL-102)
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
      - crates/minimal/src/prompt.rs: the printed rule scope and ids (UPOL-109, UPOL-110)
      - crates/minimal/src/dash/app.rs: the dashboard refusal (UPOL-111)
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
      - crates/minimal/tests/cli.rs: the end-to-end cases for prompts and trust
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
      - crates/user-policy/src/entities.rs: Loadout entities (UPOL-015, UPOL-019, UPOL-021)
      - crates/minimal/src/loadouts.rs: the loadout root (UPOL-015, UPOL-016)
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
  covers: UPOL-076, UPOL-077, UPOL-078, UPOL-079
  size: L
  est: 200 code, 300 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refused loadout request names the loadout, the request and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - reading:
      - crates/minimal/src/loadouts.rs: the loadout directory and requests (UPOL-076, UPOL-077)
      - docs/reference/user-policy.md: the loadout trust rule examples (UPOL-079)
      test: just test-one upol_one_loadouts_directory
      test: just test-one upol_no_loadout_skips_gate
      test: just test-one upol_loadout_trust_rule
      test: just test-one upol_docs_show_trust_rule
  produces: none
  consumes: none
  proof: A rule that permits a loadout allows every request that the loadout makes.
  depends on:
    - blocked by T34
### T36 — Keep the banner and the prompt with no built-in loadout
  slice: S7
  kind: task
  covers: UPOL-080, UPOL-081, UPOL-082, UPOL-083, UPOL-084
  size: L
  est: 240 code, 330 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the shell shows the orientation banner with no prompt before it
  observability: one log line when the banner is shown, with the box entry name
  layers:
    - banner:
      - crates/minimal/src/loadouts.rs: the built-in loadout in MINIMAL_LOADOUTS and the banner (UPOL-082)
      - crates/boxes/src/core/loadout.rs: PS1 and PROMPT_COMMAND (UPOL-083)
      - crates/boxes/src/core/loadout.rs: the built-in loadout (UPOL-080)
      test: just test-one upol_no_builtin_in_loadouts_env
      test: just test-one upol_loadout_prompt_override
      test: just test-one upol_empty_project_no_input_succeeds
      test: just test-one upol_no_builtin_loadout
      test: just test-one upol_banner_without_loadout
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
      - crates/minimal/tests/cli.rs: the end-to-end cases for loadout trust
      test: just test-one upol_s7_end_to_end
  produces: none
  consumes: none
  proof: Trust a loadout, and create a box with no loadout and no built-in one.
  depends on:
    - blocked by T34
    - blocked by T35
    - blocked by T36
