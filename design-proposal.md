# Burst CI runners — design proposal

**Status: DESIGN APPROVED (James, 2026-08-08); nothing built yet.** Every architectural axis is
decided — see the §6 decision log. §8 holds only tunable defaults; nothing there blocks
implementation.

## 1. Requirements

The motivating setup (concrete but not special): one fast persistent self-hosted GitHub Actions
runner at home. Everyday CI fits it; heavy-but-parallelizable work (browser-benchmark matrices,
static-toolchain builds) is forced serial by it. Wanted: **one command** that launches cloud VMs
as extra runners, lets them drain the job queue, then terminates and cleans up everything.

Hard requirements:
- **Scale to zero** — nothing runs and nothing bills (beyond pennies of storage) at idle.
- **Cleanup guaranteed, not best-effort** — no leaked VMs, regardless of what fails mid-run.
- **Operationally simple and durable** — solo maintainer, understandable in one sitting, must
  still work in two years untouched.
- **Zero AWS account pre-setup** — works given only AWS + GitHub credentials; everything else the
  tool creates itself. Configuration beyond credentials is optional.
- **Genuinely open source** — find it or write it. A tool whose server/agent is a closed or
  source-available binary does not qualify, however good; OSI-licensed source for everything that
  runs.
- **No Terraform/Ansible dependency** (available in the homelab, disfavored).
- AWS first; cross-cloud a bonus. Prefer a mature existing tool over invention — but a small owned
  tool beats an enterprise system.

Background research lives in `research/` (two ecosystem surveys and a first-principles design);
this doc supersedes them where they disagree.

## 2. Landscape verdict: build; RunsOn is the buy-fallback

Every serious system below is internally built on the same core mechanism — ephemeral runners +
prebaked image + instance self-termination + independent kill switch — which is what makes a
small owned implementation of it safe. Every existing *package* of it fails a hard requirement:

| Option | What it is | Why not |
|---|---|---|
| **actions-runner-controller** (GitHub-official) | k8s controller, runner pods | Needs a k8s cluster running 24/7. |
| **terraform-aws-github-runner** (ex-philips-labs) | Lambda+SQS webhook autoscaler | Standing multi-Lambda control plane, Terraform-based, built for sustained team volume; repo archived/migrated orgs in 2025. |
| **GARM** (cloudbase) | Multi-cloud pool daemon | An always-on service to babysit, automating a demand signal the human already has. |
| **machulav/ec2-github-runner**, **ubergeek77/aws-ec2-spot-runner** | Workflow steps that start/stop EC2 | Zero standing infra (right spirit), but runner lifetime is tied to one workflow run and cleanup rides on a `stop` job a cancelled run can skip. Kept as reference implementations. |
| **RunsOn** (runs-on.com) | CloudFormation stack in your own account; per-job ephemeral VMs; free for non-commercial | The credible buy option: no k8s, actively maintained, no vendor-hosted control plane. **Rejected on the open-source requirement**: only its CloudFormation assets are MIT — the server and agent are closed commercial binaries (source access is a €3,600/yr tier). Secondary: standing webhook stack (API GW + Lambda + Fargate task), and its cleanup paths depend on that closed server being alive — unauditable, where our layer 1 is provable. An adversarial review (2026-08-08) confirmed these are the load-bearing objections; on cost, maturity, and setup it would otherwise win. **Fallback if licensing posture ever changes.** |
| **CloudSnorkel/cdk-github-runners** | CDK app: GitHub webhook → Lambda → Step Functions → ephemeral EC2 per job | The closest genuinely-OSS system (Apache-2.0, active, EC2-native, no k8s, serverless control plane with zero idle compute). Rejected: it is an always-armed webhook autoscaler, not an on-demand burst command; pulls in CDK/CloudFormation; and documents no VM-independent kill switch for a hung runner (README: failed *starts* retry 24 h — nothing shown for crashed/hung instances). **Best reference reading for our edge cases** — its history is actively fighting the same races (e.g. launch-time tagging because instances can die before the agent installs). |
| **fireactions** (Hostinger), **testflows-github-hetzner-runners**, **ForgeMT** (Cisco) | Firecracker pool daemon; Hetzner one-VM-per-job service; multi-tenant EC2 control plane | All genuinely OSS, all fail hard requirements (no EC2 support / wrong cloud / standing control plane for platform teams). Kept as design reading: microVM lifecycle, single-process operational simplicity, tenant-scoped IAM respectively. |
| Hosted vendors (WarpBuild, Namespace, …) | Rent their fleet | Vendor-existential risk (BuildJet and Cirrus CI both died H1 2026); spot EC2 is ~2.7× cheaper than GitHub's hosted large runners. |

## 3. Design

### Shape

One standalone Rust binary, `burst` (on `aws-sdk-rust`), plus ~120 lines of bash and a handful of
systemd units baked into the AMI (the VM-side runner service and the watchdog timers of cleanup
layer 3). Subcommands: `up [N|--auto] [--spot]`, `bake`, `status`, `down`, `sweep`.
**One invocation serves one GitHub repo**; the repo and its project-specific CI provisioning
config are required inputs (the tool is project-agnostic — many repos use it, one at a time).

**At idle there exists:** one AMI + its EBS snapshot, two IAM roles (instance profile; EventBridge
Scheduler execution role), one security group, an opt-in budget alarm, and — phase 2 — one S3
cache bucket. Nothing executes. Cost ≈ the snapshot: ~$1.25–2/month (§ image).

**Zero pre-setup:** every standing resource is get-or-create under deterministic `burst-actions-*`
names — `ensure_substrate()` runs at the start of every invocation, so a fresh AWS account and the
thousandth run are the same code path. A fresh account simply has no AMI, which is an image-cache
miss: the first `burst up` bakes, then launches. Required inputs: AWS credentials (env/profile)
and a GitHub fine-grained PAT (self-hosted-runners:write on the target repo). Optional `[burst]`
TOML block for instance type, timeouts, max fleet, region — all with working defaults.

### Invariants

1. **Scale to zero.** No daemon, webhook receiver, Lambda, or warm pool. Ever.
2. **Tag or it doesn't exist.** Every instance carries `burst-actions=1`,
   `burst-actions-repo=<owner/repo>`, and `burst-actions-expires=<ISO8601>`, applied atomically inside
   `RunInstances`. Anything tagged and past expiry is terminable by anyone without inspection.
   The cloud is the state; tags are the schema; the local statefile (below) is a manifest for UX
   and adoption, never a source of truth that can disagree with reality (also why no Terraform).
3. **Termination needs no cooperation.** No cleanup path requires the VM's OS, the GitHub API, or
   the launching CLI to be alive.
4. **A VM never holds a credential that outlives it or exceeds it.** Its only GitHub material is
   a single-use JIT config; its instance profile is scoped to (eventually) one S3 prefix.
5. **Untrusted code never reaches a runner.** Labels route jobs but are not a trust boundary — a
   fork can edit `runs-on:`. The repo's Actions setting must require approval for outside
   collaborators' workflows; `burst up` hard-errors if it's weaker. A private repository has no
   such setting (GitHub answers it with a 422); there, fork pull-request workflows must be off or
   require approval, and `burst up` hard-errors otherwise.

### Registration: JIT + ephemeral, one VM per job

Each runner is registered via GitHub's `generate-jitconfig` API: the CLI (holding the PAT, which
never leaves the dev machine) mints one single-use blob per VM; the runner starts as
`run.sh --jitconfig <blob>`, makes zero registration API calls, executes **exactly one job**, and
GitHub deregisters it automatically. One VM = one runner = one job = one boot (~60–90s from a
prebaked AMI — the cost that makes this trade acceptable).

Rejected alternatives: a classic registration token with multi-job runners (carries a ≤1h token
on the VM that could register rogue runners against the repo); JIT with on-VM re-minting (puts a
minting credential on a machine that executes CI code — worse than what JIT avoids).

What this buys beyond the credential story: GitHub-side registration GC is automatic (the sweep
only covers runners that never connected), and every job gets a fresh filesystem.

### Lifecycle

```
burst up N:
  take repo lock; read/adopt statefile   # concurrency — see below
  ensure_substrate()              # get-or-create roles / SG / alarm (idempotent)
  sweep()                         # reap anything expired — rent paid on entry
  check fork-approval setting     # invariant 5 (private repo: fork-workflow settings)
  ensure AMI (image-cache key)    # hit → proceed; miss → bake inline
  mint N JIT configs
  RunInstances × N                # tags in TagSpecifications (no untagged window),
                                  #   instance-initiated-shutdown-behavior=terminate,
                                  #   JIT config in user-data, IMDSv2 required
  arm N EventBridge Scheduler one-shots: TerminateInstances(id) at launch+TTL
                                  #   (TTL = hard instance lifetime, default 6 h — §8),
                                  #   ActionAfterCompletion=DELETE
  record instances in statefile
  watch                           # poll until every watched instance is gone, reporting
                                  #   progress; then final tidy (never-connected
                                  #   registrations, orphan schedules), delete statefile
```

**The watcher is an observer, never a required participant** (invariant 3 is untouched): cleanup
layers 1–3 run without it, so SIGKILLing the watcher at any instruction leaks nothing — the fleet
finishes and self-terminates, and the leftover statefile is the adoptable-residue signal for the
next invocation. **Ctrl-C detaches, it does not tear down** — jobs are the valuable thing; the
watcher exits with "fleet still running — re-run to re-attach, `burst down` to kill." Teardown is
only ever the explicit `burst down`.

**Concurrency and resumption (per-repo lock + statefile):** two files under
`~/.local/state/burst/<owner>-<repo>/` — a lockfile held under an OS advisory lock (`flock`) for
the process lifetime, and a JSON statefile listing spawned instance IDs, updated by
write-then-rename so a concurrent reader never sees a torn state. A second invocation while the
lock is held **fails fast**. A crashed/killed process's flock evaporates with it, so "statefile
present + lock acquirable" *is* the abandoned-run signal — no PID heuristics. The next invocation
then adopts: take the lock, reconcile the statefile against the cloud (file entries no longer
alive → drop; instances tagged `burst-actions-repo=<repo>` but absent from the file → adopt anyway —
tags stay authoritative), resume watching, then execute its own command if compatible (`up N`
composes: watch the adopted fleet AND launch N more). If incompatible, warn and keep the resumed
watch.

**Cross-host concurrency is advisory, not locked:** the hard lock is
deliberately per-machine — broad adoption routes invocations through one automation environment
anyway, and direct human/agent use is on small projects where collisions are rare and cheap.
The startup cloud query that already drives adoption doubles as the cross-host signal:
live instances tagged for this repo that aren't in this host's statefile → prompt "someone else
appears to be running burst workers for this repo from another host — continue?" (`--yes` for
automation). No new marker and no new permissions — and unlike a "running" flag planted anywhere,
instances are self-cleaning, so the signal can never go stale into false positives. Accepted gap:
another host mid-invocation that hasn't launched yet (baking/minting, a couple of minutes) is
invisible; the collision outcome is the benign one (over-provisioned VMs die on the idle timeout,
worst case a wasteful double-bake).

On the VM, cloud-init arms watchdogs BEFORE starting the runner: an absolute-lifetime poweroff at
the hard TTL and a 10-minute registered-or-poweroff bootstrap deadline. Then the runner runs its one
job and exits → poweroff. A VM that boots into an already-drained queue (or whose labels match
nothing) is caught by the never-assigned idle timeout → poweroff. Because of
shutdown-behavior=terminate, **poweroff IS termination**: billing stops, and self-cleanup needs
zero IAM permissions on the VM.

The queue is never polled to decide shutdown: the fleet is sized to the queue at launch, each VM
dies with its job, and a GitHub-unreachable partition is indistinguishable from an empty queue —
same correct outcome, the VM dies. (Why self-managing: an external decider must stay alive, reach
both APIs, and infer remote state — three failure surfaces, one violating scale-to-zero. The VM
needs local facts and a syscall.)

### Cleanup: defense in depth, ranked by reliability

1. **EventBridge Scheduler one-shot kill at launch+TTL** — pure AWS control plane; survives
   kernel hang, GitHub outage, CLI death, vacation; self-deletes after firing. (A standing
   scheduled reaper is the conventional tool here; the per-instance one-shot gives the same
   guarantee with nothing standing.)
2. **`instance-initiated-shutdown-behavior=terminate`** — set before boot; the instance profile
   can't call ModifyInstanceAttribute, so nothing on the VM can undo it.
3. **On-VM systemd timers** — bootstrap deadline, never-assigned idle timeout, TTL cap.
4. **Sweep on every invocation** — terminate tagged-and-expired instances, delete orphan
   schedules, delete never-connected runner registrations. Idempotent; driven entirely by tags.
5. **Budget alarm (opt-in, ~$15/mo threshold)** — not a cleanup layer; the tripwire ensuring a
   bug in all four costs days of pennies, not a month of silence.

Failure modes and which layer catches them: CLI killed mid-launch → 2/3/4 (and tagging is atomic
with launch, so no untagged window); cloud-init or registration failure → bootstrap deadline;
kernel wedge → 1; hung job → TTL cap, then 1 (GitHub marks the job failed when the runner
vanishes — correct for a hung job); cancelled workflow → runner exits jobless → idle timeout;
GitHub API down at launch → JIT minting fails before any instance exists, clean abort; spot
reclaim → job fails visibly, instance terminates natively; sweep API errors → retried next
invocation, layer 1 is per-instance and independent; user never runs burst again → 1–3 are all
user-independent. Orphaned runner *registrations* are cosmetic, never billing; the sweep deletes
them and GitHub ages them out anyway.

### The image: a content-addressed cache, one generation

Boot-time dependency install would add 5–10 min to every VM — exactly the latency this tool
exists to remove — so CI dependencies are baked into an AMI, built by the tool itself (no
Packer/Ansible): launch a builder from stock Debian stable, run the version-controlled
provisioning script (toolchain, runner agent, browsers, X stack, VM agent + units), optionally
warm `target/` via `cargo build` against main, `CreateImage`, terminate the builder. The builder
carries the same tags and kill-schedule as any fleet VM.

**The AMI persists between runs and rebakes only when its inputs change:**

- **Key** = hash(provisioning script ∥ base image ID ∥ arch ∥ runner agent version), stamped as a
  tag on the AMI.
- **`burst up`**: key hit → launch (~90s to registered workers, the common case); miss → bake
  inline (10–20 min), tag, launch, delete the superseded AMI + snapshot. `burst bake` forces it.
- **One generation kept** (config is versioned, so the image is reproducible; a rollback copy
  would insure only against extremes like an apt package vanishing upstream — don't pay until it
  happens). Idle cost: $0.05/GB-month × ~25–40 GB written blocks ≈ **$1.25–2/month**.
  Delete-after-run was rejected: it saves that ~$2/month by putting a serial bake in front of
  every burst.
- **The agent-version key term doubles as the staleness guard**: GitHub stops dispatching to
  runner agents ≳30 days old, and the image bakes `--disableupdate`. The CLI resolves the current
  agent release at `up` time, so each release (~monthly) is a cache miss and the fleet self-heals
  with a rebake — staleness never needs a warning.
- **Known decay the key won't notice**: the baked `target/` drifts stale against main without
  changing the key; builds slow gradually until the next natural rebake. Properly fixed by the
  phase-2 sccache tier; an explicit `burst bake` is the interim lever.

**Phase 2 — shared sccache (S3 backend, used by home runner and fleet):** keeps compile caches
warm between bakes and across the fleet. Deferred until fleet build times are measured, but the
one-job-per-VM model raises its expected value: there is no job-to-job cache reuse on a VM, so
every job starts from the baked `target/` alone.

### Fleet sizing and economics

**N independent VMs, one runner each — never one big box:** GitHub parallelism is per-runner
anyway; browser benchmarks fight over displays, ports, and CPU when co-tenanted; N common-size
instances launch more reliably than one rare 64-vCPU one; one failure costs 1/N.

With one job per VM, N is the number of queued jobs: `burst up --auto` counts queued
jobs a fleet runner's labels can take (capped at `max_fleet`, default 12) — the primary UX; `burst up N` covers
launching ahead of a push. No mid-flight rescaling: grow by running `up` again; shrink is
automatic. Under-provisioning is benign — leftover jobs fall to the home runner or a second `up`.
`burst up` checks the account's on-demand (or spot) vCPU quota and warns when it caps the fleet
below the request, rather than half-launching silently.

**On-demand by default, `--spot` opt-in:** loop latency is the stated priority, and a spot
reclaim mid-benchmark taxes the loop to save single-digit dollars a month. `--spot` fits long
parametric sweeps where a lost shard is cheap to re-run.

### Routing and coexistence with the home runner

Jobs route themselves by label (decision 13). A runner registers with `burst.toml`'s `labels`,
exactly as written; the default `["self-hosted", "burst"]` serves jobs that declare
`runs-on: [self-hosted, burst]`, and a home runner that also carries `burst` keeps such a job from
stranding when no fleet is up. A consumer may instead give fleet runners the labels of its own
persistent runners (for example `["self-hosted", "Linux", "X64"]`): a job asking only for those
runs on whichever runner takes it first, so the fleet and the home runners share one pool and
jobs must not depend on which host they get. `--auto` counts every queued job a fleet runner
could take; with shared labels that includes jobs a home runner may take first, and a VM that
loses the race idles out and powers off — bounded, deliberate over-provisioning. Under the
default labels the same holds for a job asking for `self-hosted` alone. Runners stay
single-use either way (invariant 4, decision 2). Labels only; runner groups are org-scoped and
add nothing here.

### Security

- **PAT** on the dev machine only, never on a VM. No rotation machinery: an expired or invalid
  token fails loud with a clear "rotate it" message, nothing more. On a VM: one single-use JIT
  config (in user-data; IMDSv2 enforced) and the near-empty instance profile.
- **Network:** zero-inbound security group (the runner long-polls outbound); no SSH keys by
  default (`--ssh-key` for debug sessions). Egress open: allow-listing was rejected — GitHub's
  CIDRs churn, benchmarks need the real web, and the fork-approval gate (invariant 5) carries the
  trust load. If the operator later adopts an egress policy elsewhere in their infrastructure,
  the fleet should inherit it — flagged as future work, not decided here.
- Perspective: the *home* runner — persistent, on the home LAN, accumulating state across jobs —
  is the scarier machine. Fleet VMs are fresh-imaged, isolated, and dead within hours.

## 4. What we are explicitly NOT building

No webhook autoscaler; no always-on anything; no k8s; no Terraform/Ansible/Packer; no separate
bootstrap step (the tool is its own installer); no mid-flight rescaling; no per-job microVMs; no
dashboard (`burst status` prints text). Multi-cloud stays a seam, not an implementation: a
five-method `Cloud` trait (`launch / terminate / list_tagged / arm_kill / bake`) keeps the door
open — GCP's native `max-run-duration` would even collapse cleanup layer 1 into the launch call —
but a second backend gets written when wanted, not before. The test for every exclusion: does its
failure mode cost more maintainer attention than its absence costs money or risk?

## 5. Implementation notes

Rust, standalone crate in its own repo — **never a workspace member of any consumer project** —
and keep a prebuilt binary at hand: "CI is broken" must never block launching more CI runners. (A Python script was the
considered alternative; its real virtue — always runnable regardless of any repo's build health —
is preserved by those two rules, and a standalone static binary is the more durable form of it:
no interpreter/venv drift, and the failure-ordering logic is where the type system pays rent.)
`aws-sdk-rust` covers everything used: EC2, EventBridge Scheduler, IAM, STS, Budgets.

Known first-run wrinkle: freshly created IAM roles are eventually consistent — a `RunInstances`
or Scheduler call made seconds after `ensure_substrate()` creates a role can fail with an
invalid-role error. Retry that specific error briefly rather than treating it as fatal; it only
ever happens on a fresh account.

`burst up --auto` needs a queued-job count filtered by label. GitHub's API exposes labels only at
the per-job level (list queued workflow runs → list each run's jobs), so the count costs one API
call per queued run — fine at this scale, but the implementation should not assume a single-call
answer exists.

**Reference reading before/while implementing** (found by the landscape sweeps, see `research/`):
**testflows/testflows-github-hetzner-runners** for the single-process one-VM-per-job watcher
model (closest existing tool in spirit — wrong cloud, right shape), and
**CloudSnorkel/cdk-github-runners** for AWS-specific edge cases its history has already fought
(launch-time tagging races, instances dying before the agent installs, retry policy). Read for
lessons; import no code.

## 6. Decision log

All 2026-08-08, James:
1. **Build** the owned tool; RunsOn is the named fallback.
2. **JIT + ephemeral, one VM per job** (boot cost acceptable given a prebaked AMI).
3. **AMI kept between runs**, content-addressed by config hash; **one generation**.
4. **Rust** (`aws-sdk-rust`), standalone crate.
5. Zero AWS pre-setup; no Terraform/Ansible.
6. **One repo per invocation**; repo + project CI config are required inputs. Many repos use the
   tool, one at a time.
7. **Happy-path invocation is a long-running watcher** with a per-repo `flock` lockfile +
   manifest statefile; concurrent invocation fails fast; an abandoned run (statefile present,
   lock acquirable) is adopted and resumed by the next invocation. Watcher remains an observer —
   killing it leaks nothing; Ctrl-C detaches, only `burst down` tears down. Cross-host
   concurrency is advisory only: unrecognized live instances for the repo → confirm prompt
   (`--yes` to skip), no cross-host lock, no new marker or permissions.
8. **PAT expiry/invalidity fails loud** with a clear message; no rotation machinery.
9. **vCPU-quota check**: warn when the account quota caps the fleet below the request.
10. **Genuinely open source is a hard requirement** ("find it or write it") — added after an
    adversarial review of RunsOn surfaced its closed server/agent; a follow-up OSS-only landscape
    sweep (`research/oss-landscape-sweep.md`) found no adoptable alternative, upholding build.
11. **Naming family is `burst-actions`** (2026-08-08, James, during the IAM-policy review):
    project/repo `burst-actions`; tags `burst-actions=1` / `burst-actions-repo` /
    `burst-actions-expires`; AWS resource names `burst-actions-*`. The binary/crate stays
    `burst` (typed constantly; the long form earns nothing at a shell prompt), as does the
    `burst` routing label in `runs-on`. (Since decision 13, `burst` is the default label, no
    longer a requirement.)
12. **Watch is local-manifest scoped** (2026-08-09, James): the watcher counts only instances
    named in its own statefile, and GitHub registration tidy acts only on runner names this
    manifest minted (recorded per instance; adopted instances carry no name and are never
    tidied). This also dissolves the API ambiguity between a concurrent invocation's
    still-booting JIT runner and a never-connected corpse — an unminted registration is simply
    never ours to judge.
13. **Runner labels are configurable; jobs do their own routing** (2026-11-28, James): "I think
    this is simpler and lets the jobs do their own routing. It also encourages us to keep the
    jobs more host agnostic." and "the tags on the workers should be configurable through Burst.
    It shouldn't be hard-coded." Runners stay single-use (invariant 4 and decision 2 unchanged);
    the labels a runner registers with are set by `labels` in `burst.toml`; a consumer may give
    them the labels of its own persistent runners so jobs route themselves; `burst` remains the
    default label, no longer a requirement. Supersedes the earlier routing rule that fleet VMs
    never carry the home runners' labels. Considered and declined for now: a long-lived pool.

## 7. Rollout

1. **`burst bake` v1** — exercises `ensure_substrate()` on the fresh account; verify
   boot-to-registered < 2 min.
2. **`burst up/down/status/sweep` v1** — launch against a synthetic queued matrix, then
   deliberately kill-test every cleanup layer (kill the CLI mid-launch, boot a broken AMI, hang a
   job, cancel a run mid-flight) and watch each layer catch its case. The layers are only real
   once each has been observed firing.
3. **First real burst** — a browser-benchmark matrix on `runs-on: [self-hosted, burst]`, measured
   against the serial baseline.

## 8. Open questions

Starting defaults — **implement as written**; all are cheap to change after first contact, and
none blocks rollout step 1:
1. **Timeouts** — never-assigned idle timeout 10 min; hard TTL 6 h.
2. **Instance type** — lean c7i.2xlarge-class; benchmarks may want bare-metal-ish consistency —
   measure first. Related: root gp3 volume size/IOPS for browser workloads.
3. **sccache tier** — now or after measuring (lean: after, but §3 raises its value).
4. **Arch.** x86_64 (parity with the home runner matters for benchmark comparability);
   Graviton is cheaper if a workload is ever arch-agnostic. The image key already includes arch.
5. **Region.** Default from the AWS profile; the AMI is region-bound, so a region change is a
   full cache miss (fine, just worth knowing). Spot capacity varies by region/AZ if `--spot` is
   used.
6. **Base image pinning.** Base OS: Debian stable (currently 13 "trixie") — matches the CI
   docker images and actions-runner's own base, and its browsers are real debs
   (`chromium`, `firefox-esr`), avoiding Ubuntu's snap-transitional packages. Ubuntu remains
   usable via the `base_ami` pin (tool supports both; Debian is the tested default). The image
   key includes the base image ID — so resolving "latest Debian
   stable" at bake time means every upstream AMI refresh is a surprise rebake, while pinning an ID
   means deliberate bumps (edit the pin in the provisioning config). Default: pin; the config is
   versioned anyway and surprise 15-minute bakes are exactly the latency this tool fights.
7. **Accounts without a default VPC.** `ensure_substrate()` assumes a default VPC exists for the
   subnet and security group. Default: fail loud with instructions — the target account has one,
   and VPC creation drags in subnets/routing/IGW, real surface for a case we don't have.
8. **Warming `target/` needs the repo source on the builder.** Public repos clone anonymously;
   a private repo would put a read credential on the builder VM — tension with invariant 4
   (mitigable: a short-lived fine-grained contents:read token, builder never runs untrusted
   code). Decide when a private repo first uses the tool; until then the warm step is
   public-clone or skip.
