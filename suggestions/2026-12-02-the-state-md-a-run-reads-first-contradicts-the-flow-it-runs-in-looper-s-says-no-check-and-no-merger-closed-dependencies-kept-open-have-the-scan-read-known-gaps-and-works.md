Suggestion: The STATE.md a run reads first contradicts the flow it runs in: looper's says the rolling check 'runs nowhere yet' and there is 'no live merger yet', tacplus waits on a gateway release that shipped 2026-11-24, stratum and cluster on kernel#34 and tacplus#315, both closed; have the nightly scan read Known gaps and Works as it reads Blocked on
Type: Documentation
Summary: Every run reads its repository's STATE.md first ('Overwritten to stay current'), and tonight's say what is not so. looper's (updated 2026-12-02 by #348) keeps in Known gaps 'the rolling check (#249) runs nowhere yet' and 'the merge request (#250) has no live merger yet ... nothing merges one', while its own PROPOSALS of 2026-11-30 (#273) says 'the merger verified live' and cloud's STATE records the first green rolling check on tacplus 3b0e395 on 2026-11-29; its Blocked on names looper#17 and cloud#148, both closed 2026-12-02 (looper#360, filed today by looper#132's rule, catches that half alone). tacplus's (2026-12-01) is blocked on '#195's end-to-end gateway build ... waits on a gateway release after v0.2.0', and gateway v0.3.1 was released on 2026-11-24 and is what fleet-seatrials runs. stratum's (2026-12-02): 'kernel does not deliver the slice yet (kernel#34), so until it does no deployed Stratum has seeds and none starts' (kernel#34 closed 2026-11-28, in kernel v0.2.0). cluster's (2026-12-02) is blocked on tacplus#315 (closed 2026-12-01). kernel's (2026-11-29): 'stratum publishes no image yet and the operator does not render a tenant's Stratum', while operator's STATE records per-tenant Stratum rendered since v0.3.0 and fleet-seatrials locks the kernel 0.2.2 that kernel's says is 'to cut'. launcher's says eventbus still sets HEALTH_PORT 8443, which eventbus#46 moved to 8444 on 2026-11-30. These files are rewritten daily, so the 14-day rule of the open suggestion of 2026-11-28 never fires, and they are wrong in the lines a run plans on: a looper that believes no merger exists queues or waits; one that believes kernel#34 is open parks per-tenant Stratum. Extend looper#132's rule: the nightly scan reads every owner/repo#N and vX.Y.Z in Known gaps, Works and Blocked on against the forge (closed, released) and files the stale lines as it files a stale Blocked on; and the run that rewrites STATE.md checks each line it keeps against the day's merges and the issues it names, with the agent instructions saying so
Why: Under the release cycle components move in parallel on what the others publish, so a STATE.md that says a dependency is missing when it shipped parks work the decision says should go on; and the agentic flow's own repository tells every run the flow is not live. Documentation first; Performance (work parked on closed dependencies) beside it.

## Evidence
- https://github.com/tacplus-dev/looper/blob/main/STATE.md (Known gaps: 'the rolling check (#249) runs nowhere yet', 'the merge request (#250) has no live merger yet'; Blocked on: looper#17 and cloud#148, closed 2026-12-02)
- https://github.com/tacplus-dev/tacplus/blob/main/STATE.md ('waits on a gateway release after v0.2.0'); https://github.com/tacplus-dev/gateway/releases/tag/v0.3.1 (2026-11-24)
- https://github.com/tacplus-dev/stratum/blob/main/STATE.md ('kernel does not deliver the slice yet (kernel#34)'); https://github.com/tacplus-dev/kernel/issues/34 (closed 2026-11-28)
- https://github.com/tacplus-dev/cluster/blob/main/STATE.md (Blocked on tacplus#315); https://github.com/tacplus-dev/tacplus/issues/315 (closed 2026-12-01)
- https://github.com/tacplus-dev/kernel/blob/main/STATE.md ('the operator does not render a tenant's Stratum') against https://github.com/tacplus-dev/operator/blob/main/STATE.md; https://github.com/tacplus-dev/launcher/blob/main/STATE.md (eventbus on HEALTH_PORT 8443) against https://github.com/tacplus-dev/eventbus/issues/46
- https://github.com/tacplus-dev/looper/issues/360 (2026-12-02: looper#132's rule catches the Blocked on half)

## Cost
looper: half a day (the scan's rule over Known gaps and Works, with a test; a line in the agent instructions). Today: one STATE.md rewrite each in looper, tacplus, stratum, cluster, kernel and launcher, by their next run.

## Touches
decisions/repo-roadmap-files-2026-10-27.md (STATE.md stays current); decisions/release-cycle-2026-12-01.md (rules 2 and 3: a dependency's state decides whether work goes on); the accepted suggestion of 2026-11-11 (looper#132) and the open one of 2026-11-28

## Reuse considered
looper#132 already reads Blocked on against the issues' states and files a bug: the same reader over Known gaps and Works, with releases checked through gh release view; planning-files-check already refuses a STATE.md with placeholders (the 2026-11-28 suggestion), so the check runs where STATE.md is written.

## Status
open
Rank: 5
Filed: 2026-12-02 by the roadmap scan (https://gitlab.com/tacplus-dev/looper/-/jobs/18561586883)
