# The release cycle: components built in parallel, brought together for the release (2026-12-01)

Decided by Jody, 2026-12-01. It replaces "one service at a time, in an order where nothing ever breaks" for the
whole org until it is changed here. Where an older decision disagrees, this one is newer.

## Jody's words

> We need to stop treating this as if every service must be worked on one at a time and in an order so that nothing
> ever breaks. We need to focus on a release cycle. So each component is working towards its goals of the release and
> fixing its problems when the problem is with it. If the problem is with another and the other has already agreed to
> do whatever then that's okay. We want the release to work together. We are building a car (for example). We don't
> build one component at a time. We have standards and interfaces. We build in parallel and bring them together for
> the release.

The same day: "We have no external releases yet that I am aware of. We don't need to waste time patching internal
releases that are obsolete." "SeaBeam should never use a release not externally released." "Throw everything we've
got at tacplus … as fast as possible and practical." The launch date was a goal, not a constraint.

## Why

On 2026-12-01, of 302 approved open issues, 11 were being worked and 212 were blocked. Of 158 blocked behind another
open issue, about 75 waited for a release, relock or floor move elsewhere and about 31 for a security-gate fix in
another repository; about 72 were real code dependencies. 390 pull requests were open into release branches, 357 of
them 71 tacplus fixes copied to up to seven lines nobody runs. Internally every repository treated the others as an
outside vendor: fix, tag, publish, raise the floor, release, relock, one hop at a time, each hop an issue blocking the
next.

## The rules

1. **One release, built in parallel.** The cycle's goal is tacplus-dev's first external release: the first tacplus
   release on which fleet-seatrials passes end to end, with the services' matching releases. Jody declares it.
   Every component works toward its part of that at the same time.
2. **A component fixes what is its own.** When a problem is in another component and that component has an open issue
   for it, the dependent work **notes it and goes on** (`Depends-on: owner/repo#N`, informational). It is not parked.
3. **`Blocked-by:` only for "cannot be written without".** An issue is blocked only when its work cannot be done at
   all until another change exists (an interface that is not defined yet). Waiting for a tag, a release, a relock, a
   floor move, a backport or another repository's security fix is never a block.
4. **Standards and interfaces are the contract.** tacplus's generated interfaces, the registry, and the fleet's
   functional suite are what components build against. A component that needs an interface changed files it on the
   interface's owner and builds to the agreed shape.
5. **Everything follows main until the external release.** Services and the fleet pin a tacplus main build by digest
   (reproducible, never a floating tag) and relock automatically. No floors, no per-service release ceremony, no
   backports: only main and the line the fleet runs are patched; obsolete lines are retired in `release-lines.yaml`.
6. **Brought together continuously, judged at the release.** fleet-seatrials builds the components' heads together
   and runs its suite; a failure is filed on the component that owns it. Integration red does not stop a component's
   own merges; the release does not happen until integration is green.
7. **Security: reported always, blocking at the release.** Until the external release, a finding is reported and
   gets an issue on its owner, and a merge is blocked only by a finding its own change introduces in its own code
   (and always by a leaked secret). A finding that lives in another component, a base image or generated code does
   not block the consumer. The release gate must be clean: no unaccepted finding ships. (Jody, asked whether to
   loosen the gate this way: "Do what you think is best.")
8. **After the first external release** the released line is patched for those outside (docs/VERSIONING.md), and
   SeaBeam consumes only external releases.

## What changes, and where

- tacplus-dev/looper: the readiness rule (3), `Depends-on:` (2), the security gate's pre-release mode (7), no
  backports or floor issues (5), integration failures filed on their owner (6).
- tacplus-dev/tacplus: pinning a main build by digest and automatic relock (5); docs/VERSIONING.md (tacplus#1151).
- tacplus-dev/fleet-seatrials: heads built together on a schedule, results filed by owner (6).
- The hub: strips `Blocked-by:` lines that rule 3 does not allow once the looper honours it, and reports the flow
  (worked, blocked, why) daily.
