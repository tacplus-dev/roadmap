# Roadmap: tacplus-dev (platform)

Owned by Jody; changed only by an agent at Jody's request. Loopers propose in PROPOSALS.md.

This file covers what spans repositories or has no repository yet. Each repository's own direction is in its
`tacplus-dev/<repo>:ROADMAP.md`. tacplus-dev must work by itself, without SeaBeam.

## Now

- **tacplus 2.6.x is the current line** (v2.6.0 2026-11-05, latest patch v2.6.6 2026-11-10; the older lines
  still get patches). The services declare the **2.6 floor** in `tacplus.yaml`, and those the fleets deploy have a `v0.1.x` source tag;
  `tacplus fleet build` on 2.6 locks each release to its published image, which most don't have yet (Next 2).
- **fleet-seatrials is not deployed now**: its old clusters are gone (`seatrials` 2026-10-29, `tacplus`
  2026-11-05). Its GitLab deploy and test pipeline targets tacplus-dev/cloud's `dev` cluster in seabeam.net
  (tacplus-dev/fleet-seatrials#39); the first deploy there waits on the pins (tacplus-dev/fleet-seatrials#1, Next 2
  and 3) and the move to `tac-seatrials` (tacplus-dev/fleet-seatrials#4). When it was live, sign-in worked with
  Google (routed to `alpha`), Microsoft (routed to `beta`) and Apple.
- **The loopers** run on the tacplus-dev GitLab group (`gitlab.com/tacplus-dev/looper`): **one job per issue**, a
  report working one `approved` issue on its own branch, up to each repository's cap, and a manager per repository
  that alone merges to main on green gates (`decisions/looper-job-per-issue-2026-11-03.md`;
  `tacplus-dev/looper:ROADMAP.md`).
- Planning files in every repository: `decisions/repo-roadmap-files-2026-10-27.md`.
- **The agentic development flow** (Jody, 2026-11-25; `decisions/agentic-dev-flow-2026-11-25.md`, approved after a panel review) replaces the merge train: loopers build for themselves on their project's VM and open merge requests; a small fixed merger merges clean ones unbuilt; a rolling check keeps `main-green` and reverts what breaks main; release builds run by branch (main nightly and on demand), and only a green release build is deployed. Order: gates first (tacplus-dev/tacplus#976, #977), then tacplus-dev/looper#248 to #252 and tacplus-dev/cloud#111. The model panel on merge requests comes after the first release. Until its parts are live, the merge train stays.

## Next
- **The bar for "SeaBeam can start"** (top priority after throughput; `decisions/seabeam-can-start-2026-11-12.md`):
  A, service release images and the fleets' pins (2 and 3 below); B, fleet-seatrials deployed on `dev` with sign-in
  (tacplus-dev/fleet-seatrials#4); C, a basic end-to-end run on fleet-dev (tacplus-dev/fleet-dev#3). Stratum with
  redo (1 below) follows the bar; no new feature outside it starts until it is met. (Jody, 2026-11-12)
- **seatrials first deploy (top goal, Jody 2026-11-22):** `tacplus fleet build` locks a release by its tag commit when the fleet builds its own images (`images: source`), so services without a published image deploy from their tags (tacplus-dev/tacplus#950; `decisions/ci-on-gitlab-2026-10-27.md`, 2026-11-22 addendum); then a v2.6.x patch, fleet-seatrials#1 (relock) and #4 (namespaces), and the first deploy on `dev`.
- **fleetbox (Jody 2026-11-22, in parallel, not on the seatrials path):** a whole fleet in one container, every service's release binary and a real kernel under a supervisor (tacplus-dev/fleetbox#1-#3); `tacplus fleet build` builds it for a fleet with `box: true` (tacplus-dev/tacplus#951). `decisions/fleetbox-2026-11-22.md`.
- **loopers and builds leave the cluster: one spot VM per project (Jody 2026-11-24, top priority beside seatrials; pilot = tacplus):** a never-blocking parent with unlimited child trees, many issues at once, local builds through the container socket (tacplus-dev/looper#238); its image (tacplus-dev/looper#239); a per-project `looper.yaml` spec, right-sized from measured use (tacplus-dev/looper#240); the VMs in tacplus-ci on stock Container-Optimized OS with one generic cloud-init (tacplus-dev/cloud#108); the kicker starts a project's VM (tacplus-dev/looper#241). Then roll-out, then the cluster shrinks to 3 small VMs. `decisions/looper-build-vms-2026-11-24.md`.
- **security gates block on what ships (Jody 2026-11-23):** a land fails only on findings in shipped code, dependencies and images; CI-tooling findings are reported, not blocking (tacplus-dev/looper#225); build images rebuilt nightly with immutable dated tags (tacplus-dev/tacplus#966); a nightly job re-pins CI images and fixes tool advisories, one land a repository (tacplus-dev/looper#226). Each repository's own `ci/security.sh` follows the same scope: tacplus-dev/cloud#101, tacplus-dev/cluster#55, tacplus-dev/fleet-seatrials#72. `decisions/security-gates-ship-only-2026-11-23.md`.
- **every public repository has main's ruleset from day one (hub 2026-11-24, accepted suggestion):** `looper-ruleset apply` run for admiral, skipper and fleetbox (check passes for all 33); the kicker refuses a public repository without it and the nightly files it (tacplus-dev/looper#233).
- **release image bases pinned by digest (hub 2026-11-24, under security-gates-ship-only point 2):** every release Dockerfile `FROM` by digest, one bug a repository (redo#16, oauth#36, opa#21, coop#20, pigeon#17, tenantecho#15, doppelganger#25, blobstore#25, mailbox#25, messaging#24, deploymentproxy#32, eventbus#38, stratum#45); nightly maintenance moves the digests and looper-scan files an unpinned `FROM` (tacplus-dev/looper#234).
- **seatrials' root credential by pipeline (hub 2026-11-24, under secrets-by-pipeline):** `init-secrets` makes the root pair into Secret Manager `fleet-root-cred-seatrials`, and a client-steps job makes tenants alpha and beta; no laptop (tacplus-dev/fleet-seatrials#77, tacplus-dev/cloud#105).
- **seatrials applies through the in-cluster operator (hub 2026-11-24, under deploymentproxy-2026-11-02):** the fleet's `apply` hands the render to the operator in `tac-seatrials`, which makes the TenantNamespaces and applies (tacplus-dev/fleet-seatrials#76); the operator's Role and a TenantNamespaces read for the deploy account move into the cluster's per-deployment render (tacplus-dev/cluster#59), and the fleet drops its stopgap Role for it (tacplus-dev/fleet-seatrials#78).
- **managers never wait behind reports (hub 2026-11-24, under the looper placement rule):** a `manager` runner of its own on the always-on pool, sized for every repository's manager (tacplus-dev/cluster#60; registration cloud#106, manager jobs' tag looper#236).
- **the looper pool to 4 (Jody's yes, 2026-11-24):** `looper` node pool max_nodes 2 -> 4, c4a-standard-2 on demand from 0 (tacplus-dev/cloud#107), then the cluster counts it (tacplus-dev/cluster#61). `decisions/cluster-node-pools-2026-11-03.md`.
- **a refused build is not red (hub 2026-11-24):** GitLab's free-plan job activity limit refused 46 of 82 failed build child pipelines on 11-24; the manager keeps the land queued and rebuilds, and a build uses at most 4 jobs (tacplus-dev/looper#237).
- **Skipper and Admiral as tacplus platform components** (high; moved from SeaBeam): survey, huddle, then the skipper and admiral repos (`items/skipper-admiral.md`, `decisions/skipper-and-admiral-2026-11-01.md`) (Jody, 2026-11-01)

In priority order.

1. **Stratum: per tenant, in memory, durable through the redo service** (highest priority;
   `decisions/stratum-per-tenant-2026-10-25.md`). Done: the records write surface (tacplus-dev/tacplus#163),
   routing by target tenant (tacplus-dev/tacplus#170) and per-tenant, in-memory Stratum (tacplus-dev/stratum#2), all
   2026-10-28. The critical path from here:
   1. tacplus-dev/redo#1: the redo service, **a `/system` service** (Jody, 2026-11-07, on the issue): every tenant's
      stratum calls it, and it keeps each tenant's log apart by the caller's tid, never calling into a tenant. Not
      tenant-owned and not in the `restore` tenant; `pinned_tenant` and `RPC_FLAG_ANY_TENANT` go
      (tacplus-dev/tacplus#258). Its local step is on main; the second-site copy is parked on tacplus-dev/tacplus#204
      (cross-deployment, Later). `/system` stays the platform only (`decisions/products-layer-2026-11-08.md`).
   2. tacplus-dev/operator#2: render per-tenant Stratum and redo, redo as one `/system` instance; waits on
      tacplus-dev/stratum#26 and tacplus-dev/kernel#34 (each tenant's Stratum seed members).
   3. tacplus-dev/people#1 (done, 2026-10-29) and tacplus-dev/kernel#2: the identity graph stays in kernel as
      `scope: FLEET` roots; kernel#2 waits on tacplus-dev/tacplus#206 (flock state).
   4. tacplus-dev/letsencrypt#2: certificates written to Stratum directly (done, 2026-11-03).
   5. tacplus-dev/fleet-seatrials#3: seatrials adopts all of it.
   Roadmaps: `tacplus-dev/tacplus:ROADMAP.md`, `tacplus-dev/redo:ROADMAP.md`, `tacplus-dev/stratum:ROADMAP.md`,
   `tacplus-dev/people:ROADMAP.md`.
2. **Service releases**: every service tags `vMAJOR.MINOR.PATCH` (from `v0.1.0`, `0.x` until 2026-12-01) and
   publishes its image ("Release: ..." on each repo, e.g. tacplus-dev/kernel#7). Every service the fleets deploy has its `v0.1.x`
   source tag (Jody, 2026-11-07). What releases wait on now is the image: a tag-triggered `release.yml`
   publishes it to ghcr, public (`decisions/ci-on-gitlab-2026-10-27.md`, 2026-11-07 addendum; llmproxy is done;
   kmaker is retired, 2026-11-10). tacplus-dev/gateway#6 is first (priority high, seatrials' first deploy needs it), then the other open
   "Release:" issues (kernel#7, oauth#5, opa#2, eventbus#2, stratum#3, redo#2, doppelganger#2, tenantecho#2, coop#2,
   pigeon#2). tacplus-dev/looper#17 can take releases over later.
3. **Fleets pin by release line** (MAJOR.MINOR → latest patch, image by digest): done in tacplus
   (tacplus-dev/tacplus#180) and the fleets (tacplus-dev/fleet-seatrials#8, tacplus-dev/fleet-dev#2). **The pins**
   themselves, each fleet on tacplus 2.6 with every service at `0.1` (tacplus-dev/fleet-seatrials#1,
   tacplus-dev/fleet-dev#1), wait on those images (2).
4. **fleet-dev as the test fleet**: every service, an ephemeral cluster per run, a test IdP, end-to-end tests on
   every release: tacplus-dev/fleet-dev#3 (`tacplus-dev/fleet-dev:ROADMAP.md`).
5. **Tenant deletion is complete** (`decisions/tenant-deletion-2026-10-27.md`): tacplus-dev/oauth#11 (providers
   leave nothing behind). Done: tacplus-dev/kernel#19 (no new AT/ST, memberships removed, XIDs kept) and
   tacplus-dev/kernel#20 (age out XIDs idle for about a year).
6. **Several deployments per cluster** (`decisions/deployments-per-cluster-2026-10-26.md`):
   tacplus-dev/operator#3 is done (`tac-<deployment>` and `tac-<deployment>-<tid>` namespaces, tenant namespaces
   through deploymentproxy, formerly nsproxy); next tacplus-dev/fleet-seatrials#4 (seatrials moves, with a runbook).
   `tacplus-dev/operator:ROADMAP.md`, `tacplus-dev/deploymentproxy:ROADMAP.md` (renamed 2026-11-02, `decisions/deploymentproxy-2026-11-02.md`).

- **The cluster pipeline** (tacplus-dev/cluster#1, built 2026-11-02): the only holder of cluster-admin on `tacplus`. It installs deploymentproxy,
  creates each deployment's namespace and namespace-only roles, runs `plan` on every change, and leaves `apply` to Jody
  alone. It's on the critical path to tacplus.dev, ahead of fleet-seatrials#4 (`decisions/cluster-pipeline-2026-11-02.md`;
  approved by Jody 2026-11-02, roadmap#1). Agent, at Jody's request.
- issue-flow decision: a dated note that a looper follow-up inherits its parent's approval (#5; tacplus-dev/looper#264). Hub, on its recommendation with Jody's standing agreement (tp-act-on-recommendations), 2026-11-26.
- Project looper: one long-lived parent for the whole org, sole committer, driven by a goal file ([tacplus-dev/looper#373](https://github.com/tacplus-dev/looper/issues/373)). Jody, 2026-12-02 (decisions/project-looper-2026-12-02.md).
- Project VM for tac.plus: one always-on standard machine with a persistent disk, the hub and the project looper on it ([tacplus-dev/cloud#157](https://github.com/tacplus-dev/cloud/issues/157)). Jody, 2026-12-02 (decisions/project-looper-2026-12-02.md).

- **Approved from Jody's feature list (2026-12-02):** llmproxy live on OpenAI and Google (tacplus-dev/llmproxy#15), an
  output-schema field on its completion request (tacplus-dev/llmproxy#2), budget lanes out of llmproxy
  (tacplus-dev/llmproxy#1); the per-tenant accounting store (tacplus-dev/stratum#24); event trace as Jody described it
  on 2026-11-01, with the fleet CLI (tacplus-dev/tacplus#265).
- **Multi-cluster, as soon as possible but never blocking 3.0** (Jody 2026-12-02: "We will support multi cluster ASAP. I
  just don't want it to block getting us to the first release."): generated S2S clients to another cluster or
  deployment (tacplus-dev/tacplus#204, approved). redo's second-site copy follows it; redo's local durability is 3.0's.
- **What 3.0 needs first** (the hub's split, Jody may change it): seatrials passing end to end; sign-in and identity
  (tacplus-dev/kernel#26, #2, tacplus-dev/oauth#15, tacplus-dev/gateway#19); the uni-config and configs in kernel
  state (tacplus-dev/operator#17, tacplus-dev/kernel#35, #70, #71); redo, local (tacplus-dev/redo#1); the fleet
  builder (tacplus-dev/tacplus#195, #1038); kernel's Raft traffic on the member port (tacplus-dev/kernel#42, #47,
  tacplus-dev/tacplus#1222); SeaBeam's services ported (tacplus-dev/eventbus#3, tacplus-dev/oauth#6,
  tacplus-dev/stratum#5). Everything else approved is built behind these, not ahead of them.

- **Kernel may declare a member port with its own certificate** (Jody 2026-12-02: "We can allow kernel to do that"):
  kernel, and only kernel (it is the certificate authority, so it has no `auto_tls`), may declare
  `(spec.member_port)` and supply its own server certificate. Server TLS and the member token checks are unchanged;
  the gate still refuses every other service without `auto_tls`. Kernel does not construct the class outside the
  gate. For the in-process byte session, tacplus-dev/tacplus#1222 (child of tacplus-dev/kernel#42).
- **3.0 ships the Java kernel; the Rust kernel replaces it in 3.1** (Jody 2026-12-02, on the hub's recommendation):
  the Raft work on the member port (tacplus-dev/kernel#42, tacplus-dev/tacplus#1222) is 3.0's, because it closes an
  unauthenticated port in the kernel that ships. The Rust rewrite (tacplus-dev/kernel#90) runs in parallel, behind
  the 3.0 set.
- **Kernel is being rewritten in Rust and Hazelcast is going away** (Jody 2026-12-02; tacplus-dev/kernel#90). Work
  that only tidies the Java kernel's Hazelcast (tacplus-dev/kernel#47) is not ahead of anything.

- **Security blocks the release, not the change** (Jody 2026-12-02; `decisions/security-at-the-release-2026-12-02.md`):
  the gates' security job reports and does not fail (a real secret still fails), one project security list, a daily
  patch batch, a release check (tacplus-dev/looper#382, approved by Jody in the huddle).
- **Redact across packages** (tacplus-dev/tacplus#929): finishes the approved Redact feature (tacplus-dev/tacplus#274);
  tacplus-dev/kernel#71 waits on it.

- **The project machine is 32 CPUs** (Jody 2026-12-02; `decisions/project-looper-2026-12-02.md`, addendum): the C4A
  quota of tacplus-ci goes 24 → 32 by a quota preference in the ci stack, then the machine is sized c4a-standard-32
  (tacplus-dev/cloud, the issue "request the C4A CPU quota 24 → 32 from the pipeline").

- **Review by a different vendor's model** (Jody 2026-12-02: "We will need to add codex because we are going to want to
  get code review from a different vendor model. I have had much success using this pattern in other matters."): Codex
  as a second engine in the looper, first for reviewing each change before the project looper commits it (tacplus-dev/looper#385).
  After the cut-over; it does not hold it.

## Later
- **Native-messaging C2D transport** (Jody, 2026-11-03, after tacplus.dev is up): browser extensions reach a local daemon over native messaging (stdio framing, Chrome's 1 MB limit) as another C2D transport, generated for every C2D language. Host manifests and their per-OS install locations are fleet artifacts generated from the types, with an allowlist of extension IDs. First consumer: SeaBeam's Scotty browser extension. Needs a design issue, approval and a line in Next.
- **One agent across tenants, the platform side** (Jody, 2026-11-03, after tacplus.dev is up): an agent principal bound to a user's XID that holds one session per tenant; implicit deliveries in messaging to the sender's and human recipients' agents, tagged with the tenant; mailbox reads gated by the user's tenant session; an XID-owned personal scratch pad in the people tenant's Stratum and per-tenant pads in each tenant's Stratum. Generic tacplus pieces under the producer/consumer split; Scotty's behaviour stays SeaBeam's. Needs a design issue and approval.
- **Automatic security remediation with canary rollout** (Jody, 2026-11-01, "eventually"): any security vulnerability whose fix doesn't disrupt anything else is fixed, released and deployed automatically, first as a **canary** and then to 100% once the canary is healthy. Builds on: the nightly and deterministic scans (looper#49), the bug → fix → patch flow, the fleet canary design (`decisions/fleets-and-canary-huddle-2026-10-22.md`), and the post-deploy suite (fleet-seatrials#17). "Without disrupting anything else" needs a written test (contract unchanged, gates green, login continuity), designed before it's built. Chaos monkey runs in production too (Jody, 2026-11-01), so **a container being killed is not a disruption**. Failures matched to a chaos fault that recovered are logged and ignored; unrecovered ones, and ones with no matching fault, are triaged as real.
- Re-enable amd64 (x86_64) image builds for tacplus.dev once the change rate settles; arm64 only until then (decisions/deployments-per-cluster-2026-10-26.md, 2026-10-29 addendum)

- Convergent replicated state as proto annotations: tacplus generates the store, merge and gossip; first user the fleet-wide people store; eventually replaces Hazelcast in kernel; transparent behind generated interfaces (tacplus-dev/roadmap:items/people-fleet-wide-store.md; design, no hurry)
- **Multi-cluster** and region failover: three regions, active/passive with a witness, the tenant placement
  resolver (`items/multi-cluster.md`; "Kept for later" in `decisions/stratum-per-tenant-2026-10-25.md`; "Tabled"
  in `decisions/deployments-per-cluster-2026-10-26.md`).
- **Stratum transactions** across maps, server and generated client (`items/stratum-transactions.md`).
- **Data export before tenant deletion** ("download your data", perhaps required first;
  `decisions/tenant-deletion-2026-10-27.md`).
- The identity graph's remaining steps (`items/identity-graph.md`), the looper hierarchy's project looper
  (`items/looper-hierarchy.md`), doppelganger as a fleet service (`items/doppelganger-fleet-service.md`).
- Explorations, not plans: protos living with their owners (`items/explore-proto-ownership.md`), the application
  sensor (`items/tacplus-application-sensor.md`).
- Ongoing: the tacplus security sweep (`items/tacplus-security-sweep.md`) and the per-repo advisory issues.

## Not doing
- **We are not an identity provider, and will never become one** (Jody, 2026-10-29). No passwords, password resets, MFA enrolment, magic links, email or SMS codes, or user directories of our own. People sign in only through external OIDC IdPs (Apple, Google, Microsoft, or a company's own). Anyone who wants a self-hosted IdP can use one of the free ones (Keycloak, Authentik, Zitadel, …) and connect it as their OIDC IdP. If asked "will you implement passwords/…", the answer is no.

- **More SeaBeam services**: nothing else comes over that is not already in tacplus-dev, except stratum. Every
  other SeaBeam source is retired, never ported (Jody, 2026-10-27; tacplus-dev/looper#5, `ports.yaml`).
- **SeaBeam's test harness**: testing uses fleet-dev (tacplus-dev/looper#5; tacplus-dev/fleet-dev#3).
- **The `linked` claim**: retired; XIDs and request-named routing replace it (Jody, 2026-10-26;
  tacplus-dev/kernel#4, tacplus-dev/tacplus#171; `decisions/tenant-routing-2026-10-26.md`).
- **A grace period on tenant-namespace deletion**: deletion is immediate; keeping data is the caller's job
  (`decisions/deployments-per-cluster-2026-10-26.md` item 4; tacplus-dev/nsproxy#1).
- **Durable state in Stratum** (volumes, its own redo log, checkpoints) and **eventbus as a database**: durability
  is the redo service; eventbus is messaging only (`decisions/stratum-per-tenant-2026-10-25.md` items 3, 5).
- **Replacing Hazelcast** (it stays in Stratum) and **the reflector** (`decisions/fleets-and-canary-huddle-2026-10-22.md`).
- **Automatic region failover now**: resilience at the active site plus a backup at a second site only
  (`decisions/stratum-per-tenant-2026-10-25.md`, "Scope now").
