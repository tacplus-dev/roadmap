# One looper per project, the hub on its VM (2026-12-02)

Decided by Jody in a huddle with the hub, 2026-12-02 ("Yes, I agree with you. Let's proceed."). It replaces the
per-repository loopers, the merger and the gate on merge requests of decisions/agentic-dev-flow-2026-11-25.md and
reshapes decisions/looper-build-vms-2026-11-24.md. Where an older decision disagrees, this one is newer.
decisions/release-cycle-2026-12-01.md stands: this is how it is carried out.

## Jody's words

> Should we have a single looper that manages all of tacplus.dev and can do whatever it wants (basically) to get
> stuff done. It can clone multiple (including all) tacplus.dev repos and do whatever it needs in as much parallel it
> wants.

> The looper can run as many child processes as it wants. But it is solely responsible for commits.

> Right now we are not doing a gate on merge request. We will but we need to make forward progress.

> The per project looper is told to do what it needs to do to make quality code fast. We are not telling it what is
> has to do to do that. It needs to make its decision on its own with its own data. Each fresh looper picks up the
> state and code from its previous iteration but if it realizes that a mistake was made that is causing problems it
> can change. It only needs to comply with certain rules. […] Stuff like don't comment out security code to make
> something work. It also should know that the project it works with has a release cycle. And what is important is
> that a release cycle builds.

> Now once we declare a release a new looper will be responsible for maintaining patches for that release. It will
> not add features. It will do this by looking at changes to main and its own code base.

> Yes we will add more resources. tac.plus (formerly tacplus.dev) will have its own right sized VM.

> Everything is running on the VM including you. You are the top level. All you do is run the loopers and
> communicate with me. We will do this by having you start in the VM automatically and creating a code session and
> starting remote control. You will give me the reports.

> You are exclusively tac.plus not SeaBeam. […] we will have another of you that runs [SeaBeam] on its own VM
> […] The best way to do it is through the official tools.

## Why

Over 2026-12-01 and 12-02 the fleet's measure did not move (seatrials: 12 passed, 4 failed, 10 waiting) while about
90 merges landed. A run was one issue in one repository, so anything across repositories became a chain of issues,
each worked alone and each able to park itself behind the next. The machinery between finished work and main (the
merger, the rolling checks, the image builds) broke repeatedly, and a third of a night's merges were made by hand.

## What is decided

1. **One looper per project.** tac.plus is one project: every repository of the organization. Its looper clones what
   it needs, runs as many children as it wants, and is the only committer, straight to main.
2. **Outcome, not procedure.** It is told the goal (quality code, fast; the release builds and works together,
   judged by seatrials end to end) and decides the method from its own data. It inherits its last iteration's state
   and code and may undo a past decision.
3. **A short rulebook** is its whole constitution (never weaken security code or tests to make something pass,
   and the like). The hub drafts one page; Jody cuts it; changing it is Jody's.
4. **No gate on the way into main for now.** The looper builds and tests what it commits. Checks and scans report;
   they hold nothing until the gate returns for the release.
5. **A maintenance looper per declared release.** Patches only, no features. It watches main and its own code and
   dependencies and decides what the released line needs. This replaces backports.
6. **tac.plus gets its own right-sized VM**, and everything runs on it: the hub at the top, the project looper under
   it, its children under that. The hub starts automatically as a Claude Code session with Remote Control and does
   two things: runs the loopers and reports to Jody.
7. **Two hubs.** This hub is tac.plus only. SeaBeam gets its own hub on its own VM. They share no credentials,
   machine or memory and talk only through the official tools: SeaBeam files issues on tac.plus like any user and
   consumes its external releases.

## Order of work

1. This decision; the rulebook's draft for Jody.
2. The VM through the cloud pipeline: steady (not spot), right-sized, a disk that survives restarts, outbound only.
3. The hub's start-up on it with Remote Control; a dedicated identity for the hub (recommended, not yet decided).
4. Cut-over: the per-repository loopers and the merger stop; the project looper starts with seatrials as its goal.
5. SeaBeam's hub, with a written handover of what this hub holds for SeaBeam today.

## Open

- The VM's size, and how soon the cut-over can honestly happen (the hub is reading the looper's code for it).
- Whether Remote Control starts unattended as needed (being checked against the documentation).
- The hub's own GitHub identity on the VM.
- When the gate on main returns, and in what form.

## Decided since

- **The identity that pushes to main (Jody, 2026-12-02): "Yes. Reuse for now. We have no time for days."** The project
  looper pushes as `tacplus-merger`, which already bypasses every main's ruleset; a dedicated identity replaces it
  when the gate returns. The code's rule that no machine running model code holds a key that can write main is
  lifted for the project machine, deliberately (tacplus-dev/looper#373, tacplus-dev/cloud#157).
- **Size:** one `c4a-standard-16`, standard, with a 300 GB data disk, inside the ci project's quota by replacing the
  two looper VMs and the check machines (no quota increase).
- **Remote Control** already works in Jody's other projects; the start-up is copied from there.

## Addendum 2026-12-02 (evening): the project machine is 32 CPUs

Jody, asked "do we need a bigger vm?" and shown the numbers, said yes to c4a-standard-32 instead of c4a-standard-16.
The numbers: the two looper VMs (8 CPUs each) ran at 83-97% and 54-76% for four hours, about 13 of 16 CPUs, with
about 85 builds queued for 2 slots on the first; a 16-CPU machine would start at about 80% busy. It needs the C4A
quota of tacplus-ci raised from 24 to 32 (a request to Google; this is the exception Jody made to "no quota
increase"). CPUS_ALL_REGIONS stays 32: after the cut-over the project machine is the only VM there.
