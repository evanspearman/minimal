# Part D — Credentials and network

## Waits on other parts

- T50 "Add the ask effect" waits on T49 "Prove convert and the default end to end" (slice S10, Part C)
- T50 "Add the ask effect" waits on T33 "Prove prompts and trust end to end" (slice S6, Part B)
- T50 "Add the ask effect" waits on T40 "Prove the verdict end to end" (slice S8, Part C)
- T50 "Add the ask effect" waits on T20 "Prove coexist end to end" (slice S3, Part A)
- T56 "Decide egress hosts and subnets" waits on T45 "Prove task decisions end to end" (slice S9, Part C)
- T57 "Decide ingress ports and the host network mode" waits on T45 "Prove task decisions end to end" (slice S9, Part C)
- T58 "Decide the CA certificates a box trusts" waits on T45 "Prove task decisions end to end" (slice S9, Part C)

## Slices

- S11 — Ask rules and credentials: Write an ask rule to keep a question, and approve a credential for one project.
- S12 — Network and certificates: Open egress to a host, publish a port, share the host network or trust a CA certificate, and see each one decided.
- S13 — Decide again at restart and resume: Change the policy for a stopped box, start it again, and see its mounts, network items, credentials and start hooks decided under the new policy, while a file copied into the box earlier is still there.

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

#### UPOL-183
  tool: kani
  items: kani_outcome_mapping_is_total
  statement:
    #[kani::proof]
    #[kani::unwind(5)]
    fn kani_outcome_mapping_is_total() {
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
    - kani_outcome_mapping_is_total: VERIFICATION SUCCESSFUL at unwind 5 within 600 seconds
    - control 1: VERIFICATION FAILED on the assertion
  assumptions:
    - the summary holds one mark for each matched forbid rule, built from the Cedar response
  lane: kani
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

## Tasks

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
      test: just test-one upol_credential_effective_outcome_consults_organization_table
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
  diagnostics: the comment for a default says what the suggested rule does and what the old default did
  observability: one log line for each converted credential rule
  layers:
    - convert:
      - crates/user-policy/src/convert.rs: writes accessBoxCredential rules for a [credential-rules] table, and a comment for each unspecified default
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
      - crates/boxes/src/core/egress.rs: keeps an Ignored host in the expanded spec and marks it Ignored in the verdict, and keeps the service credential
      test: just test-one upol_egress_entity_ids_and_attributes
      test: just test-one upol_egress_item_set_request
      test: just test-one upol_service_host_set_request
      test: just test-one upol_loadout_egress_decided_before_start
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
      - crates/user-policy/src/default_policy.cedar: adds commented examples for credentials, egress, ingress and host_ip
      - docs/reference/user-policy.md: describes the new actions, resources and the ask annotation, and warns that only the fingerprint identifies a certificate
      - docs/specs/28-spec-box-cli/28-spec-box-cli.md: states the --yes and --no-prompt flags on box start, box run and session start
      test: just test-one upol_default_policy_network_credential_examples
      test: just test-one upol_reference_describes_network_credential_actions
      test: just test-one upol_release_notes_state_network_approvals
      test: just test-one upol_spec28_describes_yes_and_no_prompt_flags
  produces: none
  consumes: none
  proof: A new install has commented examples of a credential rule and a network rule, and the reference page names the new actions.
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
    - blocked by T74
### T74 — Say what an approval of a certificate, a wide subnet or host_ip allows
  slice: S12
  kind: task
  covers: UPOL-236
  size: M
  est: 80 code, 120 tests
  executor: agent
  difficulty: routine
  model: standard
  diagnostics: the prompt shows the item and what approving it lets the box do, so a person can tell why it asked
  observability: none: the prompt text adds no behaviour at run time
  layers:
    - prompt:
      - crates/minimal/src/prompt.rs: when the question is about a certificate, a subnet that covers every address or the host_ip mode, the prompt says what an approval lets the box do. It says that the holder of the certificate's key can pass for any site to code in the box, that the box can reach every address, or that the box shares the host's network. It prints on the question, only while min runs interactively, and the test pins the exact text.
      test: just test-one upol_prompt_states_what_certificate_subnet_and_host_ip_allow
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
  est: 300 code, 360 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal at restart names the item, the principal and the rule, as at creation
  observability: one log line for each decision at restart, with the principal, the action, the resource and the outcome
  layers:
    - lifecycle:
      - crates/minimal/src/cmd/boxes/lifecycle.rs: a restart runs the same gate as a creation, with the principals that the box record names, before it sends the RPC
      - crates/minimal/src/cmd/boxes/attach.rs: a resume runs the same gate
      - crates/minimal/src/credential_approval.rs: a credential whose request is not Allowed in the run does not take effect, and the sealed values of an earlier run are not used
      test: just test-one upol_restart_decides_requests_again
      test: just test-one upol_restart_keeps_copied_and_installed_items
  produces: none
  consumes: none
  proof: Change the policy for a stopped box, start it again, and see its mounts, network items, credentials and start hooks decided under the new policy, while a file copied into the box earlier is still there.
  depends on:
    - blocked by T62
