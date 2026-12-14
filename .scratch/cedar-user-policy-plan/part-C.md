# Part C — Verdict, mounted paths and convert

## Waits on other parts

- T38 "Send the verdict and keep ignored items" waits on T12 "Prove file and variable decisions end to end" (slice S1, Part A)
- T38 "Send the verdict and keep ignored items" waits on T24 "Prove package decisions end to end" (slice S4, Part B)
- T41 "Start every box through one gate" waits on T20 "Prove coexist end to end" (slice S3, Part A)
- T41 "Start every box through one gate" waits on T24 "Prove package decisions end to end" (slice S4, Part B)
- T41 "Start every box through one gate" waits on T12 "Prove file and variable decisions end to end" (slice S1, Part A)
- T46 "Convert a TOML policy to Cedar" waits on T6 "Refuse when no prompt is possible" (slice S0, Part A)
- T46 "Convert a TOML policy to Cedar" waits on T7 "Prove host variable decisions end to end" (slice S0, Part A)

## Slices

- S8 — See what the policy ignored: Run min box show and see each item the policy ignored, with the rule that decided it.
- S9 — One start path and mounted host paths: Run min task run with a patch that mounts a host path, and see the same decisions, prompts and refusals as any other box.
- S10 — Convert and default policy: Run min policy convert on a TOML policy and get a Cedar file, and see a default policy on a new install.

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
      - crates/boxes/src/client/handler.rs: returns one entry for each hook, package, patch file and mounted host path the daemon names, with the kind and mode of a mounted path
      test: just test-one upol_box_verdict_fails_closed
      test: just test-one upol_box_verdict_covers_every_item
  produces: none
  consumes: none
  proof: The daemon refuses a box whose verdict leaves out a hook, a package, a patch file or a mounted host path.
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
### T41 — Start every box through one gate
  slice: S9
  kind: task
  covers: UPOL-136, UPOL-137
  size: L
  est: 220 code, 300 tests
  executor: agent
  difficulty: needs care
  model: strongest
  diagnostics: a refusal from inside a box names the item that needs the host and the command to run on the host
  observability: one log line for each decision, with the principal, the action, the resource and the outcome
  layers:
    - start:
      - crates/minimal/src/task.rs: starts the box of min task run through the same gate as every other command that starts a box, and drops the gate of its own; accepts --no-prompt
      - crates/mip/src/cmd_run.rs: refuses an in-box run of a box that inherits a host value or declares a patch that mounts a host path, with exit 2
      test: just test-one upol_in_box_run_refuses_host_items
      test: just test-one upol_every_box_command_accepts_no_prompt
  produces: none
  consumes: none
  proof: Run min task run under a policy with no rule for a host variable and with the --no-prompt flag, and see the same refusal that min box create prints.
  depends on:
    - blocked by T12
    - blocked by T20
    - blocked by T24
    - blocked by T40
### T42 — Decide the read-only host paths that a box mounts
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
    - mounts:
      - crates/minimal/src/lib.rs: declares the box_mounts module
      - crates/minimal/src/box_mounts.rs (new): decides a readHostFile request for a read-only patch that mounts a host path and for each file under a directory, for any box that declares one; a path under ~/ makes none
      - crates/minimald/src/exec/process.rs: mounts only the patches that the verdict allows, with the same kind and mode
      - docs/reference/user-policy.md: describes the writeBoxFile gate on the path where each patch is placed
      test: just test-one upol_mounted_patch_read_request
      test: just test-one upol_mounted_home_patch_no_request
      test: just test-one upol_mounted_patch_dir_descendant_requests
      test: just test-one upol_mounted_patch_dir_descendant_denied
      test: just test-one upol_mounted_patch_dir_only_allowed_files
      test: just test-one upol_reference_describes_write_box_file
  produces:
    - crates/minimal/src/box_mounts.rs
  consumes: none
  proof: A box reads only the files under a mounted patch directory that the policy allows.
  depends on:
    - blocked by T41
### T43 — Decide the read-write host paths that a box mounts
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
    - mounts:
      - crates/minimal/src/box_mounts.rs: decides read and write requests for a read-write patch, and answers the daemon when a process in the box creates a file under it, so a file is created only at an allowed path
      - crates/boxes/src/wire/policy.rs: the verdict for a mounted file carries the canonical path, the device and the inode
      test: just test-one upol_mounted_patch_read_write_requests
      test: just test-one upol_mounted_patch_write_box_file_request
      test: just test-one upol_mounted_patch_rw_dir_descendant_requests
      test: just test-one upol_mounted_patch_rw_dir_new_file_gated
      test: just test-one upol_mounted_patch_rw_dir_only_allowed_reads
      test: just test-one upol_mounted_file_bound_to_verdict_path
  produces: none
  consumes:
    - crates/minimal/src/box_mounts.rs
  proof: A process in a box can create a file under a read-write mounted directory only where the policy allows.
  depends on:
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
      - crates/minimal/tests/cli.rs: cases that run min task run with a variable and a mounted path, and a session box with the same settings, and compare the decisions
      test: just test-one upol_s9_end_to_end
  produces: none
  consumes: none
  proof: Run min task run with a patch that mounts a host path, and see the same decisions, prompts and refusals as any other box.
  depends on:
    - blocked by T41
    - blocked by T42
    - blocked by T43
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
