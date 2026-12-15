<!-- plan:v1 spec=docs/specs/32-spec-cedar-user-policy/32-spec-cedar-user-policy.md repo=gominimal/minimal epic=gominimal/inbox#1231 commit=f3064328354564abc8f8ad67b5124d571a4581a2 -->
## Survey
- repo: gominimal/minimal (origin)
- one test: just test, just test-one, just test-archive, just test-installer
- verify commands: just test-one, none, no test can see a future change to the hash computation today (gominimal/inbox#1231
- missing crates: none
- lanes: kani, proptest, verus
- gated: * (.github/CODEOWNERS)
- frozen: ? (AGENTS.md:162), .github/workflows/ (AGENTS.md:240), .github/workflows/ (CONTRIBUTING.md:123), .github/ (CONTRIBUTING.md:125)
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
- S9 — One start path and mounted host paths: Run min task run with a patch that mounts a host path, and see the same decisions, prompts and refusals as any other box.
- S10 — Convert and default policy: Run min policy convert on a TOML policy and get a Cedar file, and see a default policy on a new install.
- S11 — Ask rules and credentials: Write an ask rule to keep a question, and approve a credential for one project.
- S12 — Network and certificates: Open egress to a host, publish a port, share the host network or trust a CA certificate, and see each one decided.
- S13 — Decide again at restart and resume: Change the policy for a stopped box, start it again, and see its mounts, network items, credentials and start hooks decided under the new policy, while a file copied into the box earlier is still there.
## Spikes
None.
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
#### UPOL-174
  tool: kani
  items: kani_box_verdict_fails_closed
  statement:
    #[kani::proof]
    #[kani::unwind(4)]
    fn kani_box_verdict_fails_closed() {
        let declared: BoundedVec<DeclaredItem, 3> = kani::any();
        let verdict: Option<BoundedVec<VerdictEntry, 3>> = kani::any();
        match check_box_verdict(&declared, verdict.as_ref()) {
            Ok(applied) => {
                let v = verdict.as_ref().unwrap();
                for d in declared.iter() {
                    let e = v.iter().find(|e| e.item == *d).unwrap();
                    assert!(e.kind == d.kind());
                    assert!(e.mode == d.mode());
                    assert!(e.outcome != Outcome::Denied);
                    if let DeclaredItem::Package(p) = d {
                        assert!(e.locked_commit == Some(p.locked_commit.clone()));
                    }
                    assert_eq!(applied.contains(d), e.outcome == Outcome::Allowed);
                }
            }
            Err(_) => {}
        }
        if verdict.is_none() {
            assert!(check_box_verdict(&declared, None).is_err());
        }
    }
  bound: up to 3 declared items and 3 verdict entries, each of any kind and mount mode, unwind bound 4
  narrower: the spec's domain is any number of declared items, and a set of more than 3 items or entries is not checked. The refusal of the real activation and the error text are left to the example tests
  controls:
    - check_box_verdict compares a package by id alone and ignores the locked_commit
    - check_box_verdict applies a declared item that has no verdict entry
    - check_box_verdict compares the kind of a mounted path and ignores its mode
  expected:
    - kani_box_verdict_fails_closed: VERIFICATION SUCCESSFUL at unwind 4 within 600 seconds
    - control 1: VERIFICATION FAILED on the assertion
    - control 2: VERIFICATION FAILED on the assertion
    - control 3: VERIFICATION FAILED on the assertion
  assumptions:
    - the daemon calls check_box_verdict before it applies any item
  lane: kani
#### UPOL-163
  tool: proptest
  items: upol_mounted_patch_dir_only_allowed_files
  statement:
    proptest! {
        #![proptest_config(ProptestConfig::with_cases(256))]
        #[test]
        fn upol_mounted_patch_dir_only_allowed_files(initial in file_set(), allowed in subset_of(&initial), changes in prop::collection::vec(any_dir_change(), 0..8)) {
            let mut dir = DirModel::from(initial);
            for c in &changes { dir.apply(c); }
            for f in readable_files(&dir, &allowed) {
                prop_assert!(allowed.contains(&f));
            }
        }
    }
  bound: proptest default 256 cases, up to 8 files at the decision and up to 7 later changes that add, replace or link a file
  narrower: the statement covers the pure model of the readable set, the real mount and the kernel behaviour for a link are left to the example tests
  controls:
    - readable_files returns every file that is in the directory at read time and does not intersect with the allowed set
  expected:
    - upol_mounted_patch_dir_only_allowed_files: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-173
  tool: proptest
  items: upol_mounted_patch_rw_dir_new_file_gated
  statement:
    proptest! {
        #![proptest_config(ProptestConfig::with_cases(256))]
        #[test]
        fn upol_mounted_patch_rw_dir_new_file_gated(path in rel_path(), host in any_outcome(), boxed in any_outcome(), swap in prop::option::of(any_entry_swap(&path))) {
            let decision = WriteDecision { path: path.clone(), host, boxed };
            let entries = entries_at_write(&path, swap.as_ref());
            match write_target(&decision, &path, &entries) {
                Ok(target) => {
                    prop_assert_eq!(target, path.clone());
                    prop_assert!(host == Outcome::Allowed && boxed == Outcome::Allowed);
                    prop_assert!(entries.iter().all(|e| e.is_directory_named_by(&decision)));
                }
                Err(_) => {}
            }
            if host != Outcome::Allowed || boxed != Outcome::Allowed || swap.is_some() {
                prop_assert!(write_target(&decision, &path, &entries).is_err());
            }
        }
    }
  bound: proptest default 256 cases, relative paths of 1 to 6 components, one entry swapped for a symlink or another directory
  narrower: the statement covers the pure decision on the path and its entries, the request to min, the hold of the write while min answers, the refusal when min does not answer and the openat resolution without following a symlink are left to the example tests
  controls:
    - write_target does not check the last directory entry on the path, so a symlink there is followed
    - write_target accepts the write when only the writeHostFile outcome is Allowed
  expected:
    - upol_mounted_patch_rw_dir_new_file_gated: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-177
  tool: proptest
  items: upol_mounted_patch_rw_dir_only_allowed_reads
  statement:
    proptest! {
        #![proptest_config(ProptestConfig::with_cases(256))]
        #[test]
        fn upol_mounted_patch_rw_dir_only_allowed_reads(initial in file_set(), read_allowed in subset_of(&initial), created in file_set(), changes in prop::collection::vec(any_dir_change(), 0..8)) {
            let mut dir = DirModel::from(initial);
            for c in &changes { dir.apply(c); }
            for f in readable_files_rw(&dir, &read_allowed, &created) {
                prop_assert!(read_allowed.contains(&f) || created.contains(&f));
            }
        }
    }
  bound: proptest default 256 cases, up to 8 files at the decision, up to 8 files that a process in the box created and up to 7 later changes
  narrower: the statement covers the pure model of the readable set, the real mount and the kernel behaviour for a link are left to the example tests
  controls:
    - readable_files_rw returns every file in the directory at read time and does not intersect with the allowed and created sets
  expected:
    - upol_mounted_patch_rw_dir_only_allowed_reads: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-179
  tool: proptest
  items: upol_mounted_file_bound_to_verdict_path
  statement:
    proptest! {
        #![proptest_config(ProptestConfig::with_cases(256))]
        #[test]
        fn upol_mounted_file_bound_to_verdict_path(verdict in any_file_verdict(), opened in any_opened_file(&verdict)) {
            match bind_file_key(&verdict, &opened) {
                Ok(mount) => {
                    prop_assert_eq!(mount.canonical, verdict.canonical.clone());
                    prop_assert_eq!((mount.dev, mount.ino), (verdict.dev, verdict.ino));
                    prop_assert!(mount.from_opened_handle);
                }
                Err(_) => {
                    prop_assert!(opened.canonical != verdict.canonical || (opened.dev, opened.ino) != (verdict.dev, verdict.ino));
                }
            }
        }
    }
  bound: proptest default 256 cases, the opened file equals the verdict in each of the three fields or differs in one or more of them
  narrower: the statement covers the pure comparison of the opened file with the verdict, the open without following a symlink and the race against a change on the path are left to the example tests
  controls:
    - bind_file_key compares the inode and ignores the device
    - bind_file_key mounts the path again instead of the file it opened
  expected:
    - upol_mounted_file_bound_to_verdict_path: ok after 256 cases, seed fixed in the test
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
#### UPOL-125
  tool: proptest
  items: upol_convert_hooks_root_glob
  statement:
    proptest! {
        #![proptest_config(ProptestConfig::with_cases(256))]
        #[test]
        fn upol_convert_hooks_root_glob(glob in convertible_glob(), path in absolute_path(), home in home_dir()) {
            let rule = convert_hooks_root_glob(&glob, &home).unwrap();
            prop_assert_eq!(rule.principal_type.as_str(), "Project");
            let expanded = expand_tilde(&glob, &home);
            let by_glob = globset::Glob::new(&expanded).unwrap().compile_matcher().is_match(&path);
            prop_assert_eq!(by_glob, cedar_like_matches(&rule.principal_path_pattern, &path));
        }
    }
  bound: proptest default 256 cases, globs from the convertible set with up to 6 segments and paths of up to 6 components over a small alphabet that includes the glob metacharacters
  narrower: a glob outside the convertible set is not generated, and the rest of the converted hooks rule is left to the example tests
  controls:
    - convert_hooks_root_glob writes the principal as Loadout and not as Project
    - convert_hooks_root_glob turns a star into a pattern that stops at a slash
  expected:
    - upol_convert_hooks_root_glob: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
    - control 2: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-183
  tool: kani
  items: kani_ask_outcome_mapping_is_total
  statement:
    #[kani::proof]
    #[kani::unwind(5)]
    fn kani_ask_outcome_mapping_is_total() {
        let s: ResponseSummary = kani::any();
        kani::assume(s.matched.len() <= 4);
        kani::assume(s.decision == CedarDecision::Deny);
        kani::assume(!s.has_evaluation_error);
        kani::assume(s.matched.iter().any(|m| *m == Mark::Ask));
        kani::assume(s.matched.iter().all(|m| *m != Mark::None));
        assert_eq!(map_outcome(&s), Outcome::Undecided);
    }
  bound: up to 4 matched rules, each with the ignore mark, the ask mark or no mark, with and without an evaluation error, unwind bound 5
  narrower: the spec's domain is any number of matched rules, and a response with more than 4 is not checked. The call into Cedar and the reading of the annotations are left to the example tests
  controls:
    - map_outcome returns Ignored when any matched rule carries the ignore mark, whatever else is matched
  expected:
    - kani_ask_outcome_mapping_is_total: VERIFICATION SUCCESSFUL at unwind 5 within 600 seconds
    - control 1: VERIFICATION FAILED on the assertion
  assumptions:
    - the summary holds one mark for each matched forbid rule, built from the Cedar response
  lane: kani
#### UPOL-227
  tool: proptest
  items: upol_credential_minted_only_when_allowed
  statement:
    proptest! {
        #![proptest_config(ProptestConfig::with_cases(256))]
        #[test]
        fn upol_credential_minted_only_when_allowed(request in any_outcome(), coexist in prop::collection::vec(any_outcome(), 0..64)) {
            let mints = may_mint_member(request, &coexist);
            let all_allowed = request == Outcome::Allowed && coexist.iter().all(|o| *o == Outcome::Allowed);
            prop_assert_eq!(mints, all_allowed);
        }
    }
  bound: proptest default 256 cases, coexist lists of 0 to 63 outcomes
  narrower: lists of 64 or more outcomes are not generated. The minting of the sealed member and the sending of the store reference are left to the example tests
  controls:
    - may_mint_member ignores the coexist outcomes and reads the request outcome alone
  expected:
    - upol_credential_minted_only_when_allowed: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-195
  tool: proptest
  items: upol_network_credential_coexist_requests_for_every_principal
  statement:
    proptest! {
        #![proptest_config(ProptestConfig::with_cases(256))]
        #[test]
        fn upol_network_credential_coexist_requests_for_every_principal(b in any_box(), items in prop::collection::vec(any_item_with_outcome(), 0..16)) {
            let reqs = coexist_requests(&b, &items);
            for item in items.iter().filter(|i| i.outcome == Outcome::Allowed) {
                for p in b.principals() {
                    let n = reqs.iter().filter(|r| r.item == item.id && r.principal == p && r.action == coexist_action(item.kind)).count();
                    prop_assert_eq!(n, 1);
                }
            }
        }
    }
  bound: proptest default 256 cases, boxes with a project, up to 4 loadouts and up to 4 packages from a non-default upstream, and up to 15 items of the five kinds
  narrower: boxes with more than 4 loadouts or packages and lists of 16 or more items are not generated. The decision of each coexist request is left to the example tests
  controls:
    - coexist_requests leaves out the last loadout of the box
  expected:
    - upol_network_credential_coexist_requests_for_every_principal: ok after 256 cases, seed fixed in the test
    - control 1: fails with a shrunk counterexample
  assumptions: none
  lane: proptest
#### UPOL-196
  tool: proptest
  items: upol_network_credential_needs_request_and_coexist
  statement:
    proptest! {
        #![proptest_config(ProptestConfig::with_cases(256))]
        #[test]
        fn upol_network_credential_needs_request_and_coexist(request in any_outcome(), coexist in prop::collection::vec(any_outcome(), 0..64)) {
            let all_allowed = request == Outcome::Allowed && coexist.iter().all(|o| *o == Outcome::Allowed);
            prop_assert_eq!(item_takes_effect(request, &coexist), all_allowed);
            let any_denied = request == Outcome::Denied || coexist.iter().any(|o| *o == Outcome::Denied);
            if any_denied {
                prop_assert!(activation_result(request, &coexist).is_err());
            }
        }
    }
  bound: proptest default 256 cases, coexist lists of 0 to 63 outcomes
  narrower: lists of 64 or more outcomes are not generated. The effect of the item in a running box and the use of the effective outcome of UPOL-234 for a credential are left to the example tests
  controls:
    - item_takes_effect ignores the coexist outcomes and reads the request outcome alone
    - activation_result succeeds when a coexist outcome is Denied and the request outcome is Allowed
  expected:
    - upol_network_credential_needs_request_and_coexist: ok after 256 cases, seed fixed in the test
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
      - crates/boxes/src/wire/policy.rs: the verdict content (UPOL-113)
      - crates/boxes/src/core/record.rs: the Ignored items in the record (UPOL-115)
      - crates/minimal/src/cmd/boxes/show.rs: the user-policy section (UPOL-116)
      - docs/specs/29-spec-box-local-first/29-spec-box-local-first.md: the box record (UPOL-117)
      - crates/boxes/src/wire/request.rs: follows the changed verdict type
      - crates/boxes/tests/client_flow2.rs: fixtures follow the changed verdict type
      - crates/minimald/src/box_manager/tests.rs: fixtures follow the changed verdict type
      - crates/minimal/src/tests.rs: fixtures follow the changed verdict type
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
  size: L
  est: 240 code, 360 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: the refusal names the item that the verdict left out
  observability: one log line for each refusal, with the item kind and name
  layers:
    - daemon:
      - crates/boxes/src/daemon/composer.rs: the verdict check (UPOL-174, UPOL-176)
      - crates/boxes/src/client/handler.rs: the verdict entries (UPOL-174, UPOL-176)
      test: just test-one upol_box_verdict_fails_closed
      test: just test-one upol_box_verdict_covers_every_item
      test: just test-one upol_box_verdict_kind_or_mode_mismatch_refused
      test: just test-one upol_box_verdict_commit_mismatch_refused
      test: just test-one upol_daemon_checks_verdict_before_applying
      test (deferred: kani): just test-one kani_box_verdict_fails_closed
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
      - crates/minimal/tests/cli.rs: the end-to-end case for the verdict
      test: just test-one upol_s8_end_to_end
  produces: none
  consumes: none
  proof: Run min box show and see each item the policy ignored, with the rule that decided it.
  depends on:
    - blocked by T38
    - blocked by T39
### T42 — Decide the read-only host paths that a box mounts
  slice: S9
  kind: task
  covers: UPOL-138, UPOL-140, UPOL-158, UPOL-159, UPOL-163, UPOL-166
  size: L
  est: 340 code, 540 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal names the file under the directory that the policy denied
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - mounts:
      - crates/minimal/src/lib.rs: declares the box_mounts module
      - crates/minimal/src/box_mounts.rs (new): the read-only patch requests (UPOL-138, UPOL-158, UPOL-159, UPOL-166)
      - crates/minimald/src/env.rs: where the daemon mounts a patch (UPOL-138, UPOL-163)
      - crates/boxes/src/client/handler.rs: the verdict entries for mounted host paths (UPOL-174)
      - crates/boxes/src/daemon/composer.rs: the verdict check covers mounted host paths (UPOL-174)
      - docs/reference/user-policy.md: the writeBoxFile gate description (UPOL-166)
      test: just test-one upol_mounted_patch_read_request
      test: just test-one upol_mounted_home_patch_no_request
      test: just test-one upol_mounted_patch_dir_descendant_requests
      test: just test-one upol_mounted_patch_dir_descendant_denied
      test: just test-one upol_mounted_patch_dir_only_allowed_files
      test: just test-one upol_reference_describes_write_box_file
      test: just test-one upol_box_verdict_covers_mounted_paths
      test: just test-one upol_mounted_file_added_after_decision_unreadable
      test: just test-one upol_mounted_patch_ro_write_box_file_request
  produces:
    - crates/minimal/src/box_mounts.rs
  consumes: none
  proof: A box reads only the files under a mounted patch directory that the policy allows.
  depends on:
    - blocked by T41
### T43 — Decide the read-write host paths that a box mounts
  slice: S9
  kind: task
  covers: UPOL-139, UPOL-157, UPOL-172
  size: L
  est: 320 code, 300 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal names the path and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - mounts:
      - crates/minimal/src/box_mounts.rs: the read-write patch requests (UPOL-139, UPOL-157, UPOL-172)
      test: just test-one upol_mounted_patch_read_write_requests
      test: just test-one upol_mounted_patch_write_box_file_request
      test: just test-one upol_mounted_patch_rw_dir_descendant_requests
  produces: none
  consumes:
    - crates/minimal/src/box_mounts.rs
  proof: A box with a read-write mounted host path is refused until the policy allows its reads and its writes.
  depends on:
    - blocked by T42
### T78 — Hold a create under a read-write mount until min answers
  slice: S9
  kind: task
  covers: UPOL-173, UPOL-177, UPOL-179
  size: L
  est: 320 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal names the path and says whether min did not answer or the path changed
  observability: one log line for each answer min gives the daemon, with the path and the outcome
  layers:
    - hold:
      - crates/minimal/src/box_mounts.rs: the answer for a create (UPOL-173)
      - crates/boxes/src/wire/policy.rs: the verdict for a mounted file (UPOL-177, UPOL-179)
      - crates/minimald/src/env.rs: the held create and the opened path check (UPOL-173, UPOL-177, UPOL-179)
      - crates/boxes/src/wire/request.rs: follows the changed verdict type
      - crates/boxes/tests/client_flow2.rs: fixtures follow the changed verdict type
      - crates/minimald/src/box_manager/tests.rs: fixtures follow the changed verdict type
      - crates/minimal/src/tests.rs: fixtures follow the changed verdict type
      test: just test-one upol_mounted_create_held_until_answer
      test: just test-one upol_mounted_create_refused_without_answer
      test: just test-one upol_mounted_swap_symlink_refused
      test: just test-one upol_mounted_patch_rw_dir_new_file_gated
      test: just test-one upol_mounted_patch_rw_dir_only_allowed_reads
      test: just test-one upol_mounted_file_bound_to_verdict_path
  produces: none
  consumes:
    - crates/minimal/src/box_mounts.rs
  proof: A process in a box can create a file under a read-write mounted directory only where the policy allows.
  depends on:
    - blocked by T43
    - blocked by T42
### T45 — Prove one start path and mounted host paths end to end
  slice: S9
  kind: integration
  covers: none
  size: S
  est: 120 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the box, the request and the outcome
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: the end-to-end cases for one start path and mounted host paths
      test: just test-one upol_s9_end_to_end
  produces: none
  consumes: none
  proof: Run min task run with a patch that mounts a host path, and see the same decisions, prompts and refusals as any other box.
  depends on:
    - blocked by T41
    - blocked by T42
    - blocked by T43
    - blocked by T78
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
      - crates/user-policy/src/convert.rs: [hooks] conversion and the unreviewed mark (UPOL-124, UPOL-125, UPOL-164)
      - crates/minimal/src/cmd/boxes/create.rs: the unreviewed mark check (UPOL-165)
      test: just test-one upol_convert_prints_counts
      test: just test-one upol_convert_rule_kinds
      test: just test-one upol_convert_hooks_exact_root
      test: just test-one upol_convert_hooks_root_glob
      test: just test-one upol_convert_marks_file_unreviewed
      test: just test-one upol_unreviewed_policy_refuses
      test: just test-one upol_unreviewed_error_names_marker_removal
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
      - crates/user-policy/src/default_policy.cedar (new): the default policy (UPOL-128 to UPOL-131)
      - crates/user-policy/src/lib.rs: the default policy write (UPOL-127)
      - crates/minimal/src/cmd/boxes/create.rs: policy convert and policy hash with an invalid file (UPOL-150)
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
      - crates/minimal/tests/cli.rs: the end-to-end cases for convert and the default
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
      - crates/user-policy/src/outcome.rs: the ask effect (UPOL-182, UPOL-183)
      - crates/minimal/src/prompt.rs: the ask-rule prompt (UPOL-184, UPOL-185)
      - crates/minimal/src/cmd/boxes/create.rs: the ask-rule refusal (UPOL-186, UPOL-187)
      test: just test-one upol_ask_effect_accepted
      test: just test-one upol_outcome_ask_beats_ignore
      test: just test-one upol_ask_rule_prompt_choices
      test: just test-one upol_ask_rule_prompt_names_rule
      test: just test-one upol_ask_rule_headless_fails_naming_rule
      test: just test-one upol_ask_rule_headless_prints_no_rule
      test (deferred: kani): just test-one kani_ask_outcome_mapping_is_total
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
      - crates/user-policy/src/entities.rs: BoxCredential entities (UPOL-188)
      - crates/minimal/src/credential_approval.rs: the accessBoxCredential request (UPOL-188, UPOL-189, UPOL-191)
      - crates/minimal/src/mint.rs: the mint and the store reference (UPOL-227)
      test: just test-one upol_credential_entity_ids_and_attributes
      test: just test-one upol_credential_access_request_project_principal
      test: just test-one upol_client_env_credential_no_read_host_variable
      test: just test-one upol_missing_credential_refused_before_decision
      test: just test-one upol_ignored_credential_in_box_record
      test: just test-one upol_credential_minted_only_when_allowed
      test: just test-one upol_principal_less_credential_still_requests
  produces: none
  consumes: none
  proof: A project that is not approved for a credential gets no credential in its box.
  depends on:
    - blocked by T50
### T79 — Combine a credential decision with the organization's table
  slice: S11
  kind: task
  covers: UPOL-234
  size: L
  est: 300 code, 540 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal names whether the user policy or the organization's table decided it
  observability: one log line for each combined decision, with the user outcome, the organization's decision and the effective outcome
  layers:
    - combine:
      - crates/minimal/src/credential_approval.rs: the effective outcome (UPOL-234)
      - crates/client-config/src/credential_rules.rs: the organization's decision (UPOL-234)
      test: just test-one upol_org_deny_gives_denied_over_user_allow
      test: just test-one upol_org_ask_gives_undecided_over_user_allow
      test: just test-one upol_org_allow_leaves_user_outcome
      test: just test-one upol_org_allow_resolves_unmatched_undecided
      test: just test-one upol_matching_ask_rule_stays_undecided_under_org_allow
      test: just test-one upol_org_deny_over_ignored_credential
      test: just test-one upol_org_default_is_a_vote
      test: just test-one upol_credential_effective_outcome_consults_organization_table
      test: just test-one upol_credential_minted_only_when_effective_allowed
  produces: none
  consumes:
    - crates/minimal/src/credential_approval.rs
  proof: A credential that the organization denies is not minted for a project that the user policy allows.
  depends on:
    - blocked by T51
### T52 — Decide the request and the coexist requests of an item together
  slice: S11
  kind: task
  covers: UPOL-195, UPOL-196, UPOL-197, UPOL-198, UPOL-199, UPOL-229
  size: L
  est: 340 code, 480 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the question names the item and the principal of each request that it covers
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - lifecycle:
      - crates/boxes/src/client/handler.rs: the coexist requests of a credential or network item (UPOL-195 to UPOL-198)
      - crates/minimal/src/prompt.rs: the combined question (UPOL-199, UPOL-229)
      test: just test-one upol_network_credential_coexist_requests_for_every_principal
      test: just test-one upol_network_credential_needs_request_and_coexist
      test: just test-one upol_network_credential_denied_names
      test: just test-one upol_network_credential_ignored_left_out
      test: just test-one upol_network_credential_prompt_names_principal_and_item
      test: just test-one upol_network_credential_one_prompt_per_item
      test: just test-one upol_covered_request_treated_as_allowed_guard
      test: just test-one upol_ask_rule_or_org_ask_restricts_choices
  produces: none
  consumes: none
  proof: One question approves an item for its request and for every principal that must coexist with it.
  depends on:
    - blocked by T79
### T53 — Ask about a credential and combine with the organization table
  slice: S11
  kind: task
  covers: UPOL-192, UPOL-200, UPOL-234, UPOL-235
  size: L
  est: 200 code, 300 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: the question says which project and which credential, and what an approval lets the code in the box do
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - combine:
      - crates/minimal/src/credential_approval.rs: the organization table (UPOL-234, UPOL-235)
      - crates/minimal/src/prompt.rs: the credential question (UPOL-192, UPOL-200, UPOL-235)
      test: just test-one upol_yes_flag_does_not_answer_credential_prompt
      test: just test-one upol_credential_prompt_states_project_credential_and_effect
      test: just test-one upol_yes_flag_org_ask_fails
      test: just test-one upol_yes_flag_undecided_coexist_on_credential_fails
      test: just test-one upol_organization_ask_prompt_choices
  produces: none
  consumes: none
  proof: A credential that the organization allows needs no question, and one that it asks about cannot be allowed for good.
  depends on:
    - blocked by T79
### T54 — Convert credential rules to Cedar
  slice: S11
  kind: task
  covers: UPOL-219, UPOL-220, UPOL-221
  size: M
  est: 200 code, 210 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the comment for a default says what the suggested rule does and what the old default did
  observability: one log line for each converted credential rule
  layers:
    - convert:
      - crates/user-policy/src/convert.rs: the [credential-rules] conversion (UPOL-219 to UPOL-221)
      - crates/client-config/src/credential_rules.rs: exposes the rules for conversion
      test: just test-one upol_convert_credential_rule_with_project
      test: just test-one upol_convert_credential_rule_without_project
      test: just test-one upol_convert_unspecified_default_writes_comment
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
      - crates/minimal/tests/cli.rs: the end-to-end cases for ask rules and credentials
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
    - blocked by T79
### T56 — Decide egress hosts and subnets
  slice: S12
  kind: task
  covers: UPOL-201, UPOL-202, UPOL-203, UPOL-204, UPOL-205, UPOL-206
  size: L
  est: 380 code, 480 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial names the host or subnet, the principal and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - egress:
      - crates/user-policy/src/entities.rs: BoxEgress entities (UPOL-201)
      - crates/mfile/src/expand.rs: the report of each added host (UPOL-201, UPOL-206)
      - crates/minimal/src/box_network.rs (new): decides the egress requests (UPOL-201 to UPOL-206)
      - crates/minimal/src/lib.rs: declares the box_network module
      - crates/boxes/src/core/egress.rs: the Ignored host in the expanded spec (UPOL-204, UPOL-205)
      test: just test-one upol_egress_entity_ids_and_attributes
      test: just test-one upol_egress_item_set_request
      test: just test-one upol_service_host_set_request
      test: just test-one upol_loadout_egress_decided_before_start
      test: just test-one upol_ignored_service_host_leaves_rest
      test: just test-one upol_principal_less_values_make_no_request
      test: just test-one upol_ignored_subnet_stays_declared
  produces:
    - crates/minimal/src/box_network.rs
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
  est: 340 code, 480 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial names the port or the mode, the project and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - network:
      - crates/user-policy/src/entities.rs: BoxIngress and BoxNetworkMode entities (UPOL-207, UPOL-210)
      - crates/mfile/src/expand.rs: the report of ingress mappings, ranges and the network mode (UPOL-207 to UPOL-212)
      - crates/minimal/src/box_network.rs: the ingress and network mode requests (UPOL-207 to UPOL-212)
      test: just test-one upol_ingress_entity_ids_and_attributes
      test: just test-one upol_ingress_mapping_set_request
      test: just test-one upol_ingress_dynamic_range_set_request
      test: just test-one upol_network_mode_entity
      test: just test-one upol_host_ip_mode_set_request
      test: just test-one upol_narrower_modes_make_no_request
      test: just test-one upol_principal_less_ingress_makes_no_request
      test: just test-one upol_ignored_ingress_and_mode_stay_declared
  produces: none
  consumes:
    - crates/minimal/src/box_network.rs
  proof: A project that publishes a port or shares the host network is asked first.
  depends on:
    - blocked by T45
    - blocked by T55
    - blocked by T56
### T58 — Decide the CA certificates a box trusts
  slice: S12
  kind: task
  covers: UPOL-213, UPOL-214, UPOL-215, UPOL-228
  size: L
  est: 260 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a denial names the certificate subject and fingerprint and the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - certs:
      - crates/user-policy/src/entities.rs: BoxCertificate entities (UPOL-213)
      - crates/minimal/src/trusted_cas.rs: the setBoxCertificate request and the file source request (UPOL-214, UPOL-215, UPOL-228)
      test: just test-one upol_certificate_entity_and_attributes
      test: just test-one upol_trusted_ca_set_request
      test: just test-one upol_trusted_ca_file_read_request
      test: just test-one upol_principal_less_certificate_makes_no_request
      test: just test-one upol_ignored_certificate_stays_declared
      test: just test-one upol_trusted_ca_keychain_and_pem_make_no_extra_request
  produces: none
  consumes: none
  proof: A certificate enters the box only when its request is Allowed.
  depends on:
    - blocked by T45
    - blocked by T55
    - blocked by T57
### T59 — Send network and certificate verdicts to the daemon
  slice: S12
  kind: task
  covers: UPOL-216, UPOL-217, UPOL-218
  size: L
  est: 280 code, 420 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: the refusal names the item that the verdict left out
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - verdict:
      - crates/boxes/src/wire/policy.rs: the network and certificate verdict entries (UPOL-217)
      - crates/boxes/src/daemon/composer.rs: the verdict check (UPOL-218)
      - crates/boxes/src/core/record.rs: the Ignored network items (UPOL-216)
      - crates/boxes/src/wire/request.rs: follows the changed verdict type
      - crates/boxes/tests/client_flow2.rs: fixtures follow the changed verdict type
      - crates/minimald/src/box_manager/tests.rs: fixtures follow the changed verdict type
      - crates/minimal/src/tests.rs: fixtures follow the changed verdict type
      test: just test-one upol_verdict_covers_network_and_certificate_items
      test: just test-one upol_network_verdict_fails_closed
      test: just test-one upol_ignored_network_items_in_verdict_and_record
      test: just test-one upol_network_verdict_fails_closed_ingress
      test: just test-one upol_network_verdict_fails_closed_mode
      test: just test-one upol_network_verdict_fails_closed_certificate
  produces: none
  consumes: none
  proof: The daemon refuses a box that declares an egress item the verdict did not name.
  depends on:
    - blocked by T56
    - blocked by T57
    - blocked by T58
### T60 — Add the default examples and describe the change
  slice: S12
  kind: task
  covers: UPOL-222, UPOL-223, UPOL-225, UPOL-237
  size: M
  est: 120 code, 260 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the release note says a project with these settings asks once for each item
  observability: none: the examples and the pages add no behaviour at run time
  layers:
    - docs:
      - crates/user-policy/src/default_policy.cedar: the commented examples (UPOL-222)
      - docs/reference/user-policy.md: the new actions, resources and ask annotation (UPOL-223)
      - docs/specs/28-spec-box-cli/28-spec-box-cli.md: the --yes and --no-prompt flags (UPOL-237)
      test: just test-one upol_default_policy_network_credential_examples
      test: just test-one upol_reference_describes_network_credential_actions
      test: just test-one upol_release_notes_state_network_approvals
      test: just test-one upol_spec28_describes_yes_and_no_prompt_flags
  produces: none
  consumes: none
  proof: A new install has commented examples of a credential rule and a network rule, and the reference page names the new actions.
  depends on:
    - blocked by T59
    - blocked by T61
### T61 — Let --yes answer network requests once
  slice: S12
  kind: task
  covers: UPOL-230, UPOL-231, UPOL-232, UPOL-233
  size: L
  est: 200 code, 300 tests
  executor: agent
  difficulty: needs care
  model: standard
  diagnostics: the refusal for an ask rule names the rule
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - yes:
      - crates/minimal/src/prompt.rs: the --yes answer (UPOL-230 to UPOL-232)
      - crates/minimal/src/cmd/boxes/create.rs: the ask rule and --no-prompt under --yes (UPOL-231, UPOL-233)
      test: just test-one upol_yes_flag_answers_network_prompts_once
      test: just test-one upol_yes_flag_does_not_answer_ask_rule
      test: just test-one upol_yes_flag_skips_trust_prompt
      test: just test-one upol_no_prompt_overrides_yes_flag
      test: just test-one upol_yes_flag_undecided_coexist_request_fails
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
      - crates/minimal/tests/cli.rs: the end-to-end cases for network and certificates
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
    - blocked by T74
### T74 — Say what an approval of a certificate, a wide subnet or host_ip allows
  slice: S12
  kind: task
  covers: UPOL-236
  size: M
  est: 100 code, 240 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the prompt shows the item and what approving it lets the box do, so a person can tell why it asked
  observability: none: the prompt text adds no behaviour at run time
  layers:
    - prompt:
      - crates/minimal/src/prompt.rs: the approval text for a certificate, a subnet that covers every address and the host_ip mode (UPOL-236). It says that the holder of the certificate's key can pass for any site to code in the box, that the box can reach every address, or that the box shares the host's network. The test pins the exact text.
      test: just test-one upol_prompt_states_what_certificate_subnet_and_host_ip_allow
      test: just test-one upol_prompt_narrow_subnet_has_no_warning
      test: just test-one upol_prompt_ipv6_wide_subnet_warns
  produces: none
  consumes: none
  proof: A question about a CA certificate, about every address or about the host network says what an approval lets the box do.
  depends on:
    - blocked by T56
    - blocked by T57
    - blocked by T58
### T75 — Decide the requests again at restart and resume
  slice: S13
  kind: task
  covers: UPOL-238
  size: L
  est: 300 code, 420 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal at restart names the item, the principal and the rule, as at creation
  observability: one log line for each decision at restart, with the principal, the action, the resource and the outcome
  layers:
    - lifecycle:
      - crates/minimal/src/cmd/boxes/lifecycle.rs: the restart gate (UPOL-238)
      - crates/minimal/src/cmd/boxes/attach.rs: the resume gate (UPOL-238)
      test: just test-one upol_restart_decides_requests_again
      test: just test-one upol_resume_decides_requests_again
      test: just test-one upol_restart_decides_each_start_category
      test: just test-one upol_allow_once_holds_one_run
      test: just test-one upol_restart_principals_from_box_record
      test: just test-one upol_restart_ignored_network_item
      test: just test-one upol_restart_keeps_copied_and_installed_items
  produces: none
  consumes: none
  proof: Restart a stopped box after a policy change and see its mounts, network items and start hooks decided again.
  depends on:
    - blocked by T62
### T76 — Take no effect from a credential that is not Allowed at restart
  slice: S13
  kind: task
  covers: UPOL-238
  size: M
  est: 200 code, 180 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a credential that took no effect names the project, the credential and the outcome
  observability: one log line for each credential decided at restart, with the outcome
  layers:
    - credential:
      - crates/minimal/src/credential_approval.rs: the credential at restart (UPOL-238)
      test: just test-one upol_restart_credential_not_allowed_takes_no_effect
      test: just test-one upol_restart_does_not_reuse_sealed_values
  produces: none
  consumes: none
  proof: Deny a credential in the policy for a stopped box, start it again, and see the box without that credential.
  depends on:
    - blocked by T75
### T80 — Prove the restart and resume gate end to end
  slice: S13
  kind: integration
  covers: none
  size: S
  est: 120 code, 70 tests
  executor: agent
  difficulty: routine
  model: light
  diagnostics: a failed case prints the box, the request and the outcome at each start
  observability: the case reads the decision log lines
  layers:
    - e2e:
      - crates/minimal/tests/cli.rs: the end-to-end case for restart and resume
      test: just test-one upol_s13_end_to_end
  produces: none
  consumes: none
  proof: Change the policy for a stopped box, start it again, and see its mounts, network items, credentials and start hooks decided under the new policy, while a file copied into the box earlier is still there.
  depends on:
    - blocked by T75
    - blocked by T76
## Already exists
None.
## Residue
None.
