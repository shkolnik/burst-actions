# 0.2.2 Field Feedback Remediation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Close the three unambiguous findings from driving burst against a
private repository — a non-interactive detach, a local user-data size preflight, and a
doc comment that misdescribes concurrency.

**Architecture:** Three independent, small changes. `--detach` reuses the existing Ctrl-C detach
machinery by arming the same flag before the first poll, so the message and exit path have one
authoring site. The size preflight moves an EC2-side rejection to `image::prepare`, where both
operands are already in hand, behind a dedicated `Error` variant. The doc fix touches comments
only.

**Tech Stack:** Rust, clap, thiserror, `assert_cmd` for CLI tests.

**Source:** the 0.2.2 field-feedback review (kept outside the repository), items 1, 2 and 5. Items 3
(`status --json`) and 4 (refilling `--auto`) are deliberately **out of scope** — 4 is a §6
decision-7 change reserved for James, 3 is a forever-format contract needing a schema
discussion first.

## Global Constraints

- Branch `field-feedback-0.2.2`, cut from `main` at 8058bd7. Do not merge; do not push.
- Before every commit, all four must pass: `cargo build`, `cargo test`,
  `cargo clippy --all-targets -- -D warnings`, `cargo fmt --check`.
- `wildcard_enum_match_arm` is denied project-wide: never add a `_` arm to a match on an enum.
- No AI attribution in any commit message — no `Co-Authored-By`, no `Claude-Session`, no
  "Generated with Claude Code". Check the message before committing.
- One verified change per commit; honest messages (a failing test is reported failing).
- **Never** touch AWS. Every task here is offline-testable; no task may create an instance, AMI,
  snapshot, IAM resource, or schedule.
- Errors are authored once, in `src/error.rs`, as a dedicated `Error` variant when the condition
  is specific and actionable. Never two spellings of one condition.
- A new config key requires the same commit to update `config.example.toml` (a drift test
  enforces this). None of these tasks add a config key.
- Comments cache slow-changing external facts at the point of need. They never narrate history.

---

### Task 1: `--detach` flag on `burst up`

Launch, report, and exit — instead of watching the fleet drain. The field workaround was
`timeout -s INT 600 burst up N`, a caller guessing at boot time because Ctrl-C was the only
door to behaviour decision 7 already sanctions.

**Files:**
- Modify: `src/commands/up.rs` (`UpArgs` struct ~line 18; `run` ~line 329)
- Modify: `src/main.rs` (`Cmd::Up` variant ~line 24; the `Cmd::Up` match arm ~line 105)
- Test: `tests/cli.rs`

**Interfaces:**
- Consumes: nothing from other tasks.
- Produces: `UpArgs { n, auto, spot, yes, ssh_key, detach: bool }` — Task 2 and 3 do not touch it.

**Naming decision, already made — do not revisit:** the flag is `--detach`, not `--no-wait` or
`--no-watch`. It matches the existing `WatchOutcome::Detached` variant, the `DETACH` static, and
the wording of the message it produces. One spelling.

- [ ] **Step 1: Write the failing CLI test**

Add to `tests/cli.rs`:

```rust
/// `--detach` is the non-interactive spelling of Ctrl-C. This asserts the
/// flag parses and reaches the command (the run fails later, on credentials);
/// a parse rejection would exit 2 with a clap usage error instead.
#[test]
fn up_accepts_detach() {
    burst()
        .env_remove("BURST_GITHUB_TOKEN")
        .env_remove("GITHUB_TOKEN")
        .env_remove("AWS_ACCESS_KEY_ID")
        .env_remove("AWS_SECRET_ACCESS_KEY")
        .env_remove("AWS_SESSION_TOKEN")
        .env_remove("AWS_PROFILE")
        .env_remove("AWS_REGION")
        .env_remove("AWS_DEFAULT_REGION")
        .env("AWS_CONFIG_FILE", "/nonexistent/config")
        .env("AWS_SHARED_CREDENTIALS_FILE", "/nonexistent/credentials")
        .args(["up", "1", "--detach", "--repo", "octo/widgets"])
        .assert()
        .code(1)
        .stderr(predicate::str::contains("error:"));
}
```

- [ ] **Step 2: Run it and confirm it fails**

Run: `cargo test --test cli up_accepts_detach`
Expected: FAIL — clap rejects the unknown argument `--detach`, so the process exits 2, not 1.

- [ ] **Step 3: Add the field to `UpArgs`**

In `src/commands/up.rs`, extend the struct (add the field, change nothing else):

```rust
pub struct UpArgs {
    pub n: Option<u32>,
    pub auto: bool,
    pub spot: bool,
    pub yes: bool,
    pub ssh_key: Option<String>,
    pub detach: bool,
}
```

- [ ] **Step 4: Arm the existing detach flag in `run`**

In `src/commands/up.rs`, find step 10 of `run`:

```rust
    // 10. Watch — observer only (invariant 3).
    let _ = ctrlc::set_handler(|| DETACH.store(true, Ordering::SeqCst));
```

Replace those two lines with:

```rust
    // 10. Watch — observer only (invariant 3).
    let _ = ctrlc::set_handler(|| DETACH.store(true, Ordering::SeqCst));
    // --detach is the non-interactive spelling of Ctrl-C: arming the same
    // flag before the first poll gives it the same exit path and the same
    // message, so there is one authoring site for both.
    if args.detach {
        DETACH.store(true, Ordering::SeqCst);
    }
```

Nothing else in `run` changes. `watch` already lists the fleet once, prints `fleet: N live`, and
returns `Detached { live }` on its first sleep — and returns `FleetGone` instead if the fleet is
already empty, which stays correct.

- [ ] **Step 5: Add the clap flag**

In `src/main.rs`, inside the `Up { .. }` variant, after the `ssh_key` field:

```rust
        /// Launch and exit instead of watching the fleet drain
        #[arg(long)]
        detach: bool,
```

Then update the destructuring match arm so it stays exhaustive:

```rust
        Cmd::Up {
            n,
            auto,
            spot,
            yes,
            ssh_key,
            detach,
        } => match burst::commands::up::run(
            &config,
            &burst::commands::up::UpArgs {
                n,
                auto,
                spot,
                yes,
                ssh_key,
                detach,
            },
        ) {
```

- [ ] **Step 6: Fix every other `UpArgs` construction**

Run: `cargo build 2>&1 | head -40`
Any other site constructing `UpArgs` now fails to compile — add `detach: false` to each. Expected:
the build names them, or is already clean.

- [ ] **Step 7: Run the full gate**

Run: `cargo test && cargo clippy --all-targets -- -D warnings && cargo fmt --check`
Expected: all pass, including `up_accepts_detach` and the pre-existing
`watch_detaches_on_the_first_check_when_the_flag_is_already_set` (which is what proves the
semantics of the armed flag — do not modify it).

- [ ] **Step 8: Prove the new test has teeth**

Temporarily comment out the `#[arg(long)] detach: bool` clap field (and whatever that breaks),
confirm `up_accepts_detach` goes red, then restore. Report what you saw.

- [ ] **Step 9: Commit**

```bash
git add src/commands/up.rs src/main.rs tests/cli.rs
git commit -m "feat: --detach launches the fleet and exits instead of watching

Detaching existed but only via Ctrl-C, so a non-interactive caller driving
successive waves had to spell it `timeout -s INT 600 burst up N` — guessing
at boot time with no signal to key off. --detach arms the same flag before
the first poll, so the exit path and the message are unchanged."
```

---

### Task 2: Refuse an over-long `provision` script locally

EC2 caps user-data at 16384 raw bytes. burst's own bake payload is ~9.3 KB, so the custom
`provision` script has ~7 KB. Today an over-long script is discovered by a failed
`RunInstances` during bake; both operands are known in `image::prepare` before any AWS call.

**Files:**
- Modify: `src/error.rs` (add one variant)
- Modify: `src/payload.rs` (add `EC2_USER_DATA_MAX` and `check_bake_user_data_fits`, plus tests)
- Modify: `src/commands/image.rs` (call it in `prepare`)

**Interfaces:**
- Consumes: `payload::wrap_provision_for_bake(&str) -> Result<String, Error>` (existing).
- Produces: `payload::EC2_USER_DATA_MAX: usize`,
  `payload::check_bake_user_data_fits(rendered: &str, custom_bytes: usize) -> Result<(), Error>`,
  and `Error::UserDataTooLarge { total, limit, burst_bytes, custom_bytes, over }`.

**External fact worth a comment, and only this one:** the 16384-byte cap is on the **raw** bytes,
before the SDK base64-encodes them. Field evidence corroborates: with burst's payload at ~9.3 KB,
a 5971-byte custom script launched and a 6949-byte one was rejected — the failing total lands
within a few dozen bytes of 16384 raw, which a base64-side limit could not produce.

- [ ] **Step 1: Write the failing tests**

Add to the `#[cfg(test)] mod tests` block in `src/payload.rs`:

```rust
    #[test]
    fn bake_user_data_over_the_cap_is_refused_with_the_numbers() {
        let custom = "#\n".repeat(4000); // 8000 bytes, over the ~7 KB headroom
        let rendered = render_provision("2.320.0", Some(custom.as_str())).unwrap();
        let err = check_bake_user_data_fits(&rendered, custom.len())
            .expect_err("an 8 KB custom provision script cannot fit");
        let msg = err.to_string();
        for needle in ["16384", "8000", "trim"] {
            assert!(msg.contains(needle), "{needle} missing from: {msg}");
        }
    }

    #[test]
    fn a_custom_script_that_fits_is_accepted() {
        let custom = "#\n".repeat(100);
        let rendered = render_provision("2.320.0", Some(custom.as_str())).unwrap();
        check_bake_user_data_fits(&rendered, custom.len()).unwrap();
    }

    /// burst's own payload must leave real room for a user's provision
    /// script. If this fails, burst grew — that is the bug, not the test.
    #[test]
    fn burst_leaves_at_least_4kb_of_user_data_for_the_custom_script() {
        let rendered = render_provision("2.320.0", None).unwrap();
        let ours = wrap_provision_for_bake(&rendered).unwrap().len();
        let headroom = EC2_USER_DATA_MAX.saturating_sub(ours);
        assert!(
            headroom >= 4096,
            "burst's bake payload is {ours} bytes, leaving only {headroom} for the custom provision script"
        );
    }
```

- [ ] **Step 2: Run them and confirm they fail**

Run: `cargo test --lib payload`
Expected: FAIL to compile — `check_bake_user_data_fits` and `EC2_USER_DATA_MAX` do not exist.

- [ ] **Step 3: Add the error variant**

In `src/error.rs`, append to the `Error` enum:

```rust
    #[error(
        "bake user-data is {total} bytes, over EC2's {limit}-byte limit: burst's own payload is {burst_bytes} and the `provision` script adds {custom_bytes} — trim the provision script by at least {over} bytes, or move the work into the base AMI"
    )]
    UserDataTooLarge {
        total: usize,
        limit: usize,
        burst_bytes: usize,
        custom_bytes: usize,
        over: usize,
    },
```

- [ ] **Step 4: Add the check to `src/payload.rs`**

Place immediately after `wrap_provision_for_bake`:

```rust
/// EC2's user-data cap, on the raw bytes: the SDK base64-encodes them after
/// this limit applies, so the budget is 16384 bytes of script, not of blob.
pub const EC2_USER_DATA_MAX: usize = 16384;

/// Refuse a `provision` script that cannot launch, at the point the sizes are
/// first known. Without this the rejection arrives from `RunInstances` during
/// a bake — an over-long script discovered by a failed boot rather than by a
/// refused edit.
pub fn check_bake_user_data_fits(rendered: &str, custom_bytes: usize) -> Result<(), Error> {
    let total = wrap_provision_for_bake(rendered)?.len();
    if total <= EC2_USER_DATA_MAX {
        return Ok(());
    }
    Err(Error::UserDataTooLarge {
        total,
        limit: EC2_USER_DATA_MAX,
        burst_bytes: total - custom_bytes,
        custom_bytes,
        over: total - EC2_USER_DATA_MAX,
    })
}
```

- [ ] **Step 5: Run the payload tests**

Run: `cargo test --lib payload`
Expected: PASS, all three new tests included.

- [ ] **Step 6: Call it from `prepare`**

In `src/commands/image.rs`, find:

```rust
    let rendered = render_provision(&agent_version, custom.as_deref())?;
    let key = image_key(&ImageKeyInputs {
```

Insert the check between them:

```rust
    let rendered = render_provision(&agent_version, custom.as_deref())?;
    crate::payload::check_bake_user_data_fits(&rendered, custom.as_deref().map_or(0, str::len))?;
    let key = image_key(&ImageKeyInputs {
```

Add `check_bake_user_data_fits` to the existing `use crate::payload::render_provision;` import
if that reads better; either spelling is fine, but do not introduce a second import style for
the same module.

- [ ] **Step 7: Run the full gate**

Run: `cargo test && cargo clippy --all-targets -- -D warnings && cargo fmt --check`
Expected: all pass.

- [ ] **Step 8: Prove the guard has teeth**

Temporarily raise `EC2_USER_DATA_MAX` to `1_000_000`, confirm
`bake_user_data_over_the_cap_is_refused_with_the_numbers` goes red, then restore. Report what
you saw — including the exact assertion failure.

- [ ] **Step 9: Commit**

```bash
git add src/error.rs src/payload.rs src/commands/image.rs
git commit -m "fix: refuse an over-long provision script before touching AWS

EC2 caps user-data at 16384 raw bytes and burst's own bake payload takes
~9.3 KB of it. The rejection used to arrive from RunInstances during a bake,
so an over-long .burst/provision.sh was discovered by a failed boot rather
than by a refused edit — both sizes are known in prepare(), before the first
AWS call. Names all three numbers and the shortfall."
```

---

### Task 3: Correct the `watch` doc comment on concurrency

The doc reads as though concurrent invocations are a supported case. The per-repo `flock`
refuses them on one host; cross-host concurrency is advisory only (decision 7). A reader comes
away with the wrong model of what is allowed.

**Files:**
- Modify: `src/commands/up.rs` (the doc comment on `watch`, ~line 151)

**Interfaces:** none — comments only, no signature or behaviour change.

- [ ] **Step 1: Replace the doc comment**

In `src/commands/up.rs`, replace this doc comment on `pub fn watch`:

```rust
/// Watch is scoped to the local manifest: only `ids` (the instances this
/// invocation launched or knowingly adopted) count as fleet. A concurrent
/// invocation's instances — even same repo, same tags — are invisible here,
/// so this watcher exits when *its* fleet is gone, not when the repo
/// quiesces.
```

with:

```rust
/// Watch is scoped to the local manifest: only `ids` (the instances this
/// invocation launched or knowingly adopted) count as fleet, so this watcher
/// exits when *its* fleet is gone, not when the repo quiesces.
///
/// The other invocation whose instances are invisible here is never a second
/// one on this host — the per-repo lock refuses that outright. It is one on
/// another host, which decision 7 permits with a confirm prompt and no
/// cross-host lock.
```

- [ ] **Step 2: Verify nothing else changed**

Run: `git diff --stat`
Expected: `src/commands/up.rs` only, and the diff is comment lines exclusively.

- [ ] **Step 3: Run the full gate**

Run: `cargo test && cargo clippy --all-targets -- -D warnings && cargo fmt --check`
Expected: all pass, unchanged from before this task.

- [ ] **Step 4: Commit**

```bash
git add src/commands/up.rs
git commit -m "docs: watch's invisible fleet is another host's, never another local run

The comment described concurrent invocations without saying the per-repo lock
refuses same-host ones, so a reader could come away believing local
concurrency is supported."
```

---

## Out of scope — do not implement

| Item | Why it is excluded |
|---|---|
| Refilling `--auto` (top up each poll tick) | §6 decision 7 says the watcher stays an observer. Reserved for James. |
| `burst status --json` | Output format is a contract users script against; the schema needs discussion before it ships. |
| "`--auto` produces a number that cannot boot" | Not a defect: `up.rs:283-296` quota-caps before launching. |
| "Supply is per-invocation" | Not a defect: `queued_burst_job_count` is already repo-wide across runs. |
