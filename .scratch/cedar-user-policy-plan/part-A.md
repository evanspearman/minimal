# Part A — Policy core

## Waits on other parts

None.

## Slices

- S0 — Decide host variables: `min` reads `user_policy.cedar` and decides each host variable that a project inherits as a `readHostVariable` request, with the four outcomes, the prompt and the headless refusal. This slice follows the epic's order of work up to its first gate. The order is the file (S1), the outcomes (S2), the principals (S3) and one gate (S6).
- S1 — Host files, box variables and box files: Patch in a host file, set a variable or place a file in a box, and see the same four outcomes.
- S2 — Pin a rule to a hash: Run min policy hash on a project, change one of its files, and be asked again.
- S3 — Coexist: A loadout that holds a secret refuses a box that also reads a host file.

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

#### UPOL-009
  tool: kani
  items: kani_outcome_mapping_is_total
  statement:
    #[kani::proof]
    #[kani::unwind(5)]
    fn kani_outcome_mapping_is_total() {
        let s: ResponseSummary = kani::any();
        kani::assume(s.matched_len <= 4);
        let marks = &s.matched[..s.matched_len];
        let o = outcome(&s);
        if s.eval_error {
            assert_eq!(o, Outcome::Denied);
        } else if s.allow {
            assert_eq!(o, Outcome::Allowed);
        } else if marks.is_empty() {
            assert_eq!(o, Outcome::Undecided);
        } else if marks.iter().all(|m| *m == Mark::Ignore) {
            assert_eq!(o, Outcome::Ignored);
        } else if marks.iter().any(|m| *m == Mark::NoMark) {
            assert_eq!(o, Outcome::Denied);
        }
    }
  bound: at most 4 matched rules, each marked ignore, ask or no mark, with and without an evaluation error, unwind bound 5
  narrower: none within the spec's stated bound. The spec's domain is every Cedar answer and an answer with more than 4 matched rules is not checked. The call into Cedar is not covered, only the mapping over the summary of its response
  controls:
    - outcome maps an Allow answer without an evaluation error to Undecided instead of Allowed
  expected:
    - kani_outcome_mapping_is_total: VERIFICATION SUCCESSFUL at unwind 5 within 600 seconds
    - control 1: VERIFICATION FAILED on the assertion
  assumptions: none
  lane: kani
#### UPOL-010
  tool: kani
  items: kani_outcome_mapping_is_total
  statement:
    #[kani::proof]
    #[kani::unwind(5)]
    fn kani_outcome_mapping_is_total() {
        let s: ResponseSummary = kani::any();
        kani::assume(s.matched_len <= 4);
        let marks = &s.matched[..s.matched_len];
        let o = outcome(&s);
        if s.eval_error {
            assert_eq!(o, Outcome::Denied);
        } else if s.allow {
            assert_eq!(o, Outcome::Allowed);
        } else if marks.is_empty() {
            assert_eq!(o, Outcome::Undecided);
        } else if marks.iter().all(|m| *m == Mark::Ignore) {
            assert_eq!(o, Outcome::Ignored);
        } else if marks.iter().any(|m| *m == Mark::NoMark) {
            assert_eq!(o, Outcome::Denied);
        }
    }
  bound: at most 4 matched rules, each marked ignore, ask or no mark, with and without an evaluation error, unwind bound 5
  narrower: none within the spec's stated bound. The spec's domain is every Cedar answer and an answer with more than 4 matched rules is not checked. The call into Cedar is not covered, only the mapping over the summary of its response
  controls:
    - outcome maps a Deny whose matched rules all carry the ignore mark to Denied instead of Ignored
  expected:
    - kani_outcome_mapping_is_total: VERIFICATION SUCCESSFUL at unwind 5 within 600 seconds
    - control 1: VERIFICATION FAILED on the assertion
  assumptions: none
  lane: kani
#### UPOL-011
  tool: kani
  items: kani_outcome_mapping_is_total
  statement:
    #[kani::proof]
    #[kani::unwind(5)]
    fn kani_outcome_mapping_is_total() {
        let s: ResponseSummary = kani::any();
        kani::assume(s.matched_len <= 4);
        let marks = &s.matched[..s.matched_len];
        let o = outcome(&s);
        if s.eval_error {
            assert_eq!(o, Outcome::Denied);
        } else if s.allow {
            assert_eq!(o, Outcome::Allowed);
        } else if marks.is_empty() {
            assert_eq!(o, Outcome::Undecided);
        } else if marks.iter().all(|m| *m == Mark::Ignore) {
            assert_eq!(o, Outcome::Ignored);
        } else if marks.iter().any(|m| *m == Mark::NoMark) {
            assert_eq!(o, Outcome::Denied);
        }
    }
  bound: at most 4 matched rules, each marked ignore, ask or no mark, with and without an evaluation error, unwind bound 5
  narrower: none within the spec's stated bound. The spec's domain is every Cedar answer and an answer with more than 4 matched rules is not checked. The call into Cedar is not covered, only the mapping over the summary of its response
  controls:
    - outcome maps a Deny to Ignored when any matched rule carries the ignore mark, even if another matched rule carries no mark
  expected:
    - kani_outcome_mapping_is_total: VERIFICATION SUCCESSFUL at unwind 5 within 600 seconds
    - control 1: VERIFICATION FAILED on the assertion
  assumptions: none
  lane: kani
#### UPOL-012
  tool: kani
  items: kani_outcome_mapping_is_total
  statement:
    #[kani::proof]
    #[kani::unwind(5)]
    fn kani_outcome_mapping_is_total() {
        let s: ResponseSummary = kani::any();
        kani::assume(s.matched_len <= 4);
        let marks = &s.matched[..s.matched_len];
        let o = outcome(&s);
        if s.eval_error {
            assert_eq!(o, Outcome::Denied);
        } else if s.allow {
            assert_eq!(o, Outcome::Allowed);
        } else if marks.is_empty() {
            assert_eq!(o, Outcome::Undecided);
        } else if marks.iter().all(|m| *m == Mark::Ignore) {
            assert_eq!(o, Outcome::Ignored);
        } else if marks.iter().any(|m| *m == Mark::NoMark) {
            assert_eq!(o, Outcome::Denied);
        }
    }
  bound: at most 4 matched rules, each marked ignore, ask or no mark, with and without an evaluation error, unwind bound 5
  narrower: none within the spec's stated bound. The spec's domain is every Cedar answer and an answer with more than 4 matched rules is not checked. The call into Cedar is not covered, only the mapping over the summary of its response
  controls:
    - outcome maps a Deny with no matched rule to Denied instead of Undecided
  expected:
    - kani_outcome_mapping_is_total: VERIFICATION SUCCESSFUL at unwind 5 within 600 seconds
    - control 1: VERIFICATION FAILED on the assertion
  assumptions: none
  lane: kani
#### UPOL-013
  tool: kani
  items: kani_outcome_mapping_is_total
  statement:
    #[kani::proof]
    #[kani::unwind(5)]
    fn kani_outcome_mapping_is_total() {
        let s: ResponseSummary = kani::any();
        kani::assume(s.matched_len <= 4);
        let marks = &s.matched[..s.matched_len];
        let o = outcome(&s);
        if s.eval_error {
            assert_eq!(o, Outcome::Denied);
        } else if s.allow {
            assert_eq!(o, Outcome::Allowed);
        } else if marks.is_empty() {
            assert_eq!(o, Outcome::Undecided);
        } else if marks.iter().all(|m| *m == Mark::Ignore) {
            assert_eq!(o, Outcome::Ignored);
        } else if marks.iter().any(|m| *m == Mark::NoMark) {
            assert_eq!(o, Outcome::Denied);
        }
    }
  bound: at most 4 matched rules, each marked ignore, ask or no mark, with and without an evaluation error, unwind bound 5
  narrower: none within the spec's stated bound. The spec's domain is every Cedar answer and an answer with more than 4 matched rules is not checked. The call into Cedar is not covered, only the mapping over the summary of its response
  controls:
    - outcome returns Allowed for an Allow answer even when a policy failed to evaluate
  expected:
    - kani_outcome_mapping_is_total: VERIFICATION SUCCESSFUL at unwind 5 within 600 seconds
    - control 1: VERIFICATION FAILED on the assertion
  assumptions: none
  lane: kani
#### UPOL-086
  tool: proptest
  items: upol_permanent_answer_appends_rule
  statement:
    proptest! {
        #[test]
        fn upol_permanent_answer_appends_rule(a in any_request(), b in any_request()) {
            let rule = permanent_rule(&a, "2026-01-01", 1);
            prop_assert!(rule_matches(&rule, &a));
            if a != b {
                prop_assert!(!rule_matches(&rule, &b));
            }
        }
    }
  bound: proptest default 256 cases, principal, action and resource strings of up to 32 characters
  narrower: the spec's domain is every request and strings longer than 32 characters are not generated. The `@id` text, the file write and the prompt itself are left to the example tests
  controls:
    - permanent_rule leaves the resource unscoped so the rule matches every resource
    - permanent_rule drops the action clause so the rule matches every action
  expected:
    - upol_permanent_answer_appends_rule: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-091
  tool: proptest
  items: upol_append_preserves_file
  statement:
    proptest! {
        #[test]
        fn upol_append_preserves_file(old in ".{0,1024}", rule in any_rule_text()) {
            let new = append_rule(&old, &rule);
            prop_assert!(new.as_bytes().starts_with(old.as_bytes()));
        }
    }
  bound: proptest default 256 cases, file text of up to 1024 characters
  narrower: the spec's domain is every file text and a text longer than 1024 characters is not generated. The write to disk, file locking and a failed write are left to the example tests
  controls:
    - append_rule trims trailing whitespace from the old text before it adds the rule
    - append_rule rewrites carriage return line endings in the old text to line feeds
  expected:
    - upol_append_preserves_file: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-120
  tool: proptest
  items: upol_convert_glob_to_like
  statement:
    proptest! {
        #![proptest_config(ProptestConfig::with_cases(256))]
        #[test]
        fn upol_convert_glob_to_like(glob in convertible_glob(), path in absolute_path(), home in home_dir()) {
            let like = convert_glob(&glob, &home).unwrap();
            let expanded = expand_tilde(&glob, &home);
            let by_glob = globset::Glob::new(&expanded).unwrap().compile_matcher().is_match(&path);
            prop_assert_eq!(by_glob, cedar_like_matches(&like.pattern, &path));
        }
    }
  bound: proptest default 256 cases, globs from the convertible set with up to 6 segments and paths of up to 6 components over a small alphabet that includes the glob metacharacters
  narrower: a glob outside the convertible set is not generated, and the choice of resource.path or resource.name and the refusal text for an unconvertible glob are left to the example tests
  controls:
    - convert_glob turns a question mark into a literal question mark in the like pattern
    - convert_glob expands ~/ to a fixed directory and not to the home directory it is given
  expected:
    - upol_convert_glob_to_like: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-043
  tool: proptest
  items: upol_rules_not_expanded
  statement:
    proptest! {
        #[test]
        fn upol_rules_not_expanded(tail in "[a-z/]{0,16}", home in "/[a-z]{1,8}", name in "[A-Z]{1,6}", value in "/[a-z]{1,8}") {
            let tilde_rule = format!("~/{tail}");
            let var_rule = format!("${name}/{tail}");
            let env = Env::with(&home, &name, &value);
            prop_assert!(!path_matches(&tilde_rule, &format!("{home}/{tail}"), &env));
            prop_assert!(!path_matches(&var_rule, &format!("{value}/{tail}"), &env));
            prop_assert!(path_matches(&tilde_rule, &tilde_rule, &env));
            prop_assert!(path_matches(&var_rule, &var_rule, &env));
        }
    }
  bound: proptest default 256 cases, tails of up to 16 characters
  narrower: the spec's domain is every rule and every absolute path. Rules that mix `~/` or `$NAME` with other pattern forms and the way Cedar loads the rule text are left to the example tests
  controls:
    - path_matches expands a leading `~/` to the home directory before it compares
    - path_matches replaces `$NAME` with the value of the environment variable before it compares
  expected:
    - upol_rules_not_expanded: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-167
  tool: proptest
  items: upol_patch_copies_decided_file
  statement:
    proptest! {
        #[test]
        fn upol_patch_copies_decided_file(initial in file_model(), change in prop::collection::vec(any_change(), 0..4)) {
            let mut fs = initial.clone();
            let decided = decide_patch_file(&mut fs, PATCH_PATH);
            for c in &change {
                fs.apply(c);
            }
            let copied = copy_patch_file(&fs, &decided);
            prop_assert!(decided.allowed_bytes().contains(&copied));
        }
    }
  bound: proptest default 256 cases, up to 3 changes between the decision and the copy
  narrower: the spec's domain is every sequence of changes and a sequence of more than 3 is not generated. The model changes file content, the link and its target one step at a time. A real concurrent write during the copy and the real file system are left to the example tests
  controls:
    - copy_patch_file opens the path again at copy time instead of using the decided file or its snapshot
    - copy_patch_file follows the link again at copy time and copies the new target
  expected:
    - upol_patch_copies_decided_file: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-052
  tool: proptest
  items: upol_loadout_host_values_held
  statement:
    proptest! {
        #[test]
        fn upol_loadout_host_values_held(events in arrival_orders(), ok in prop::collection::vec(any_outcome(), 0..6)) {
            let mut client = ClientHold::new();
            for (i, e) in events.iter().enumerate() {
                client.receive(e, &ok);
                let released = client.sent_to_daemon();
                let ready = client.daemon_named_every_package() && client.every_coexist_allowed();
                if !ready {
                    prop_assert!(released.is_empty(), "released early after event {i}");
                }
            }
        }
    }
  bound: proptest default 256 cases, orders of up to 6 events and up to 5 coexist outcomes
  narrower: the spec's domain is every order of arrival and an order of more than 6 events is not generated. The wire transport between client and daemon and the daemon's own package naming are left to the example tests. UPOL-054 limits what enters the box and is checked on its own
  controls:
    - ClientHold releases the host values as soon as the host files have arrived
    - ClientHold releases the host values once the daemon has named the packages and ignores the coexist outcomes
  expected:
    - upol_loadout_host_values_held: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-155
  tool: proptest
  items: upol_patch_file_needs_read_and_write
  statement:
    proptest! {
        #[test]
        fn upol_patch_file_needs_read_and_write(
            read in any_outcome(), second_read in any_outcome(), write in any_outcome(),
            coexist in prop::collection::vec(any_outcome(), 0..8), symlink in any::<bool>(),
        ) {
            let reqs = PatchOutcomes { read, second_read: symlink.then_some(second_read), write, coexist: coexist.clone() };
            let all = [read, write].iter().chain(coexist.iter()).chain(symlink.then_some(&second_read)).all(|o| *o == Outcome::Allowed);
            let any_denied = [read, write].iter().chain(coexist.iter()).chain(symlink.then_some(&second_read)).any(|o| *o == Outcome::Denied);
            prop_assert_eq!(patch_file_enters(&reqs), all);
            prop_assert_eq!(patch_activation_fails(&reqs), any_denied);
        }
    }
  bound: proptest default 256 cases, up to 7 coexist requests per file
  narrower: the spec's domain is every set of outcomes and more than 7 coexist requests are not generated. The copy into the box and the printed error are left to the example tests
  controls:
    - patch_file_enters ignores the writeBoxFile outcome
    - patch_file_enters checks only the first readHostFile request of a symlink
  expected:
    - upol_patch_file_needs_read_and_write: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-170
  tool: proptest
  items: upol_staged_files_match_gated_hash
  statement:
    proptest! {
        #[test]
        fn upol_staged_files_match_gated_hash(initial in file_model(), change in prop::collection::vec(any_change(), 0..4), fail_read in any::<bool>()) {
            let mut fs = initial.clone();
            let snapshot = take_snapshot(&mut fs, PRINCIPAL_FILE, fail_read);
            match &snapshot {
                Err(_) => prop_assert!(stage_files(&fs, &snapshot).is_err()),
                Ok(snap) => {
                    let gated = content_hash(&snap.bytes);
                    for c in &change {
                        fs.apply(c);
                    }
                    let staged = stage_files(&fs, &Ok(snap.clone())).unwrap();
                    prop_assert_eq!(content_hash(&staged), gated);
                    prop_assert_eq!(staged, snap.bytes);
                }
            }
        }
    }
  bound: proptest default 256 cases, up to 3 changes between the gate and the use
  narrower: the spec's domain is every change to the files and a sequence of more than 3 is not generated. The model has one read per file. A real concurrent write while the read is in progress and the upload transport are left to the example tests
  controls:
    - stage_files hashes the file and then reads it again for the bytes it stages
    - stage_files stages the bytes of a second read after the gate when the snapshot is taken
  expected:
    - upol_staged_files_match_gated_hash: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-053
  tool: proptest
  items: upol_coexist_requests_for_every_principal
  statement:
    proptest! {
        #[test]
        fn upol_coexist_requests_for_every_principal(b in any_box(), outcomes in any_item_outcomes()) {
            let reqs = coexist_requests(&b, &outcomes);
            for item in outcomes.allowed_items() {
                for p in b.principals() {
                    let n = reqs.iter().filter(|r| r.item == item && r.principal == p).count();
                    prop_assert_eq!(n, 1);
                }
            }
        }
    }
  bound: proptest default 256 cases, boxes of up to 4 loadouts, 4 non-default upstream packages and 6 items
  narrower: the spec's domain is every box and a box above those sizes is not generated. The principals come from the box description given to the function, so how the daemon reads that description is left to the example tests
  controls:
    - coexist_requests skips each package from a non-default upstream
    - coexist_requests asks for the project principal only
  expected:
    - upol_coexist_requests_for_every_principal: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-054
  tool: proptest
  items: upol_coexist_all_allowed
  statement:
    proptest! {
        #[test]
        fn upol_coexist_all_allowed(outcomes in prop::collection::vec(any_outcome(), 0..64)) {
            let all = outcomes.iter().all(|o| *o == Outcome::Allowed);
            let any_denied = outcomes.iter().any(|o| *o == Outcome::Denied);
            prop_assert_eq!(item_enters(&outcomes), all);
            prop_assert_eq!(activation_fails(&outcomes), any_denied);
        }
    }
  bound: proptest default 256 cases, lists of up to 63 outcomes
  narrower: the spec's domain is a list of any length and a list of 64 or more is not generated. The copy of the item into the box is left to the example tests
  controls:
    - item_enters returns true when any one outcome is Allowed
    - item_enters looks at the first outcome of the list only
  expected:
    - upol_coexist_all_allowed: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-055
  tool: proptest
  items: upol_coexist_denied_fails
  statement:
    proptest! {
        #[test]
        fn upol_coexist_denied_fails(outcomes in prop::collection::vec(any_outcome(), 0..64)) {
            let all = outcomes.iter().all(|o| *o == Outcome::Allowed);
            let any_denied = outcomes.iter().any(|o| *o == Outcome::Denied);
            prop_assert_eq!(item_enters(&outcomes), all);
            prop_assert_eq!(activation_fails(&outcomes), any_denied);
        }
    }
  bound: proptest default 256 cases, lists of up to 63 outcomes
  narrower: the spec's domain is a list of any length and a list of 64 or more is not generated. The exit code 5 and the content of the error, which names the box did not start, the asker, the item and the `@id` or position of the rule, are left to the example tests and are not covered by this statement
  controls:
    - activation_fails returns true only when the last outcome of the list is Denied
    - activation_fails returns false when the list holds more than one Denied outcome
  expected:
    - upol_coexist_denied_fails: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest

## Tasks

### T1 — Read and check user_policy.cedar
  slice: S0
  kind: task
  covers: UPOL-001, UPOL-002, UPOL-003, UPOL-005, UPOL-006, UPOL-007
  size: L
  est: 420 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a failed load names the file, the line and what is wrong, with exit 3
  observability: one log line for each load, with the path read and whether it parsed
  layers:
    - policy-crate:
      - Cargo.toml: adds crates/user-policy and the cedar-policy dependency
      - Cargo.lock: records the new dependency
      - crates/user-policy/Cargo.toml (new): declares the crate and its dependencies
      - crates/user-policy/src/lib.rs (new): the load and schema check (UPOL-001, UPOL-003)
      - crates/user-policy/schema/user_policy.cedarschema (new): the schema file (UPOL-003, UPOL-005)
      - crates/minimal/src/config.rs: the policy path resolution (UPOL-001, UPOL-002)
      - crates/minimal/src/cmd/boxes/create.rs: the policy load before a box starts (UPOL-006)
      - crates/minimal/src/main.rs: the exit mapping of a failed policy load (UPOL-006, UPOL-007)
      test: just test-one upol_policy_read_from_config_dir
      test: just test-one upol_policy_follows_config_dir_flag
      test: just test-one upol_policy_validated_against_embedded_schema
      test: just test-one upol_resource_string_attributes
      test: just test-one upol_invalid_policy_fails_activation
      test: just test-one upol_unknown_effect_fails_load
  produces:
    - crates/user-policy/src/lib.rs
  consumes: none
  proof: A user who writes a bad rule sees min box create refuse to start a box and name the file, the line and the problem.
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
      - crates/user-policy/src/outcome.rs (new): the mapping from the Cedar answer to the outcome (UPOL-009 to UPOL-014)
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
      - crates/user-policy/src/entities.rs (new): Project entities and the request context.box (UPOL-017, UPOL-020, UPOL-022)
      - crates/user-policy/src/lib.rs: declares the entities module
      - crates/minimal/src/cmd/boxes/create.rs: the project root and box entry name passed to the policy (UPOL-017, UPOL-022, UPOL-024)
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
### T77 — Hand the Cedar policy to the code that read the TOML policy
  slice: S0
  kind: task
  covers: UPOL-008
  size: M
  est: 220 code, 160 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a start that still reads the TOML policy fails the test that names the file
  observability: one log line for each policy handed over, with the path it came from
  layers:
    - plumbing:
      - crates/minimal/Cargo.toml: depends on crates/user-policy
      - crates/boxes/Cargo.toml: depends on crates/user-policy
      - crates/mip/Cargo.toml: depends on crates/user-policy
      - crates/boxes/src/core/policy.rs: the policy type that the start path holds (UPOL-008)
      - crates/minimal/src/config.rs: read_user_policy returns the Cedar policy
      - crates/minimal/src/task.rs: min task run calls the Cedar policy where it called the TOML policy
      - crates/mip/src/main.rs: UserPolicyGate reads the Cedar policy
      - Cargo.lock: records the new dependencies
      test: just test-one upol_toml_policy_not_read
      test: just test-one upol_cedar_policy_reaches_every_start_path
  produces: none
  consumes:
    - crates/user-policy/src/lib.rs
  proof: A user whose only policy file is user_policy.toml sees no rule of it decide a request.
  depends on:
    - blocked by T2
    - blocked by T3
    - blocked by T1
### T4 — Decide each inherited host variable
  slice: S0
  kind: task
  covers: UPOL-044, UPOL-045, UPOL-112, UPOL-147
  size: L
  est: 340 code, 350 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial names the id of each matching forbid rule, or its position in the file when it has none
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - gate:
      - crates/boxes/src/client/handler.rs: classify_var and gate_pending_vars (UPOL-044, UPOL-045, UPOL-147)
      - crates/boxes/src/core/compose.rs: the composition of variable outcomes (UPOL-044, UPOL-112)
      - crates/boxes/src/wire/policy.rs: the variable verdict (UPOL-112)
      - crates/boxes/src/daemon/composer.rs: follows the changed verdict type
      - crates/boxes/src/wire/request.rs: follows the changed verdict type
      - crates/boxes/tests/client_flow2.rs: fixtures follow the changed verdict type
      - crates/minimald/src/box_manager/tests.rs: fixtures follow the changed verdict type
      - crates/minimal/src/tests.rs: fixtures follow the changed verdict type
      test: just test-one upol_inherited_variable_read_request
      test: just test-one upol_default_fallback_is_set_request
      test: just test-one upol_denial_names_rule
      test: just test-one upol_activation_decides_before_reading
  produces: none
  consumes: none
  proof: A project that inherits a host variable gets that variable only when the policy allows it.
  depends on:
    - blocked by T77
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
      - crates/minimal/src/prompt.rs: the request prompt (UPOL-046, UPOL-085, UPOL-086, UPOL-088)
      - crates/user-policy/src/lib.rs: the rule append (UPOL-086, UPOL-091)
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
  size: L
  est: 200 code, 360 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the refusal says min cannot ask because it has no prompt, prints the rule, and names the file to put it in
  observability: one log line for each refusal, with the count of rules printed
  layers:
    - headless:
      - crates/minimal/src/prompt.rs: the headless refusal (UPOL-106 to UPOL-108)
      - crates/minimal/src/cmd/boxes/create.rs: the headless refusal (UPOL-106 to UPOL-108)
      - docs/reference/user-policy.md: the schema link (UPOL-004)
      test: just test-one upol_reference_links_schema
      test: just test-one upol_headless_no_trust_prompt
      test: just test-one upol_headless_undecided_fails
      test: just test-one upol_headless_prints_rules
      test: just test-one upol_headless_other_request_ignored_or_denied_no_rule
      test: just test-one upol_headless_credential_org_ask_prints_no_rule
  produces: none
  consumes: none
  proof: A script that runs min with no terminal gets a refusal that holds the rule to paste.
  depends on:
    - blocked by T4
    - blocked by T5
### T41 — Start every box through one gate
  slice: S0
  kind: task
  covers: UPOL-136, UPOL-137
  size: L
  est: 220 code, 300 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal from inside a box names the item that needs the host and says that the command must run on the host
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - start:
      - crates/minimal/src/task.rs: the start path of min task run and its --no-prompt flag (UPOL-136, UPOL-137)
      - crates/mip/src/cmd_run.rs: the in-box run check (UPOL-136)
      - crates/minimal/src/cli.rs: TaskRunArgs (UPOL-137)
      test: just test-one upol_in_box_run_refuses_host_items
      test: just test-one upol_every_box_command_accepts_no_prompt
  produces: none
  consumes: none
  proof: Run min task run under a policy with no rule for a host variable and with the --no-prompt flag, and see the same refusal that min box create prints.
  depends on:
    - blocked by T4
    - blocked by T6
### T46 — Convert a TOML policy to Cedar
  slice: S0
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
      - crates/minimal/src/cli.rs: the policy convert verb (UPOL-119, UPOL-169)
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
    - blocked by T1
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
      - crates/minimal/tests/cli.rs: the end-to-end case for host variable decisions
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
    - blocked by T41
    - blocked by T46
    - blocked by T77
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
      - crates/mip/src/patch_gate.rs: the readHostFile requests for patched host files (UPOL-038, UPOL-039)
      - crates/boxes/src/client/handler.rs: gate_pending_patches and classify_patch_file (UPOL-038 to UPOL-042)
      - crates/user-policy/src/entities.rs: HostFile entities (UPOL-038)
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
  est: 300 code, 300 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refused copy says the file changed after the decision and that min decided again
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - copy:
      - crates/boxes/src/client/handler.rs: the patch copy (UPOL-167, UPOL-168)
      - crates/minimald/src/env.rs: where the daemon places a patch file in the box (UPOL-171)
      - docs/specs/29-spec-box-local-first/29-spec-box-local-first.md: the reading of loadout patches (UPOL-148)
      test: just test-one upol_spec29_follows_policy
      test: just test-one upol_patch_copies_decided_file
      test: just test-one upol_symlink_retarget_decides_again
      test: just test-one upol_patch_refuses_symlink_destination
      test: just test-one upol_patch_unlisted_remedy_exits_2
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
      - crates/boxes/src/client/handler.rs: the setBoxVariable requests for literal variables (UPOL-047, UPOL-050)
      - crates/boxes/src/core/compose.rs: the composition of an Ignored variable (UPOL-051)
      - crates/minimal/src/prompt.rs: the setBoxVariable question (UPOL-048)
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
    - blocked by T9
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
      - crates/boxes/src/client/handler.rs: the writeBoxFile requests (UPOL-152)
      - crates/minimal/src/prompt.rs: the writeBoxFile question (UPOL-153)
      - crates/boxes/src/wire/policy.rs: the patch verdict (UPOL-155, UPOL-156)
      - crates/boxes/src/wire/request.rs: follows the changed verdict type
      - crates/boxes/tests/client_flow2.rs: fixtures follow the changed verdict type
      - crates/minimald/src/box_manager/tests.rs: fixtures follow the changed verdict type
      - crates/minimal/src/tests.rs: fixtures follow the changed verdict type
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
    - blocked by T10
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
      - crates/minimal/tests/cli.rs: the end-to-end cases for file and variable decisions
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
      - crates/user-policy/src/hash.rs (new): the content hash (UPOL-025 to UPOL-029)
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
      - crates/user-policy/src/hash.rs: layout, rename, mode and read-failure handling of the hash (UPOL-031 to UPOL-034)
      - crates/minimal/src/loadouts.rs: the point where the hash is computed (UPOL-033)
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
      - crates/minimal/src/cmd/policy_hash.rs (new): the body of min policy hash
      test: just test-one upol_policy_hash_prints_hash
      test: just test-one upol_policy_hash_flat_loadout
      test: just test-one upol_policy_hash_refuses_toml_path
  produces:
    - crates/minimal/src/cmd/policy_hash.rs (entry point)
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
      - crates/minimal/src/loadouts.rs: the upload of the hashed bytes (UPOL-170, UPOL-178)
      - crates/boxes/src/client/handler.rs: the staging from the hashed snapshot (UPOL-170)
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
      - crates/minimal/tests/cli.rs: the end-to-end case for pinned rules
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
  est: 300 code, 240 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal names the principal that refused and the item
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - gate:
      - crates/boxes/src/client/handler.rs: the coexist requests (UPOL-053, UPOL-054)
      - crates/boxes/src/client/composer.rs: the list of principals (UPOL-053)
      - crates/user-policy/src/entities.rs: adds the coexist actions to the request builder
      test: just test-one upol_coexist_requests_for_every_principal
      test: just test-one upol_coexist_all_allowed
      test: just test-one upol_coexist_denied_fails
      test: just test-one upol_coexist_refusal_exit_5_names_item
  produces: none
  consumes: none
  proof: A host file enters the box only when every principal in it allows the coexist request.
  depends on:
    - blocked by T12
### T19 — Ask or leave out when a coexist request is not allowed
  slice: S3
  kind: task
  covers: UPOL-056, UPOL-151
  size: L
  est: 200 code, 300 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: the prompt names the principal and the item
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - prompting:
      - crates/minimal/src/prompt.rs: the coexist question (UPOL-056)
      - crates/boxes/src/client/handler.rs: the Ignored coexist request (UPOL-151)
      test: just test-one upol_coexist_prompt_names_principal
      test: just test-one upol_coexist_ignored_leaves_item_out
      test: just test-one upol_coexist_undecided_with_ignored_no_prompt
      test: just test-one upol_coexist_ignored_with_denied_fails
      test: just test-one upol_coexist_undecided_with_denied_no_prompt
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
      - crates/minimal/tests/cli.rs: the end-to-end case for coexist
      test: just test-one upol_s3_end_to_end
  produces: none
  consumes: none
  proof: A loadout that holds a secret refuses a box that also reads a host file.
  depends on:
    - blocked by T18
    - blocked by T19
