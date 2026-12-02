Suggestion: Three merge-path bugs the loopers filed on 2026-11-30 and 12-01 wait unapproved while the hub merges and relabels by hand: a green retry keeps looper/gates red (looper#306), a feature roadmapped on main is proposed as unroadmapped (looper#312) and --build returns another repository's verdict (looper#343); approve the three
Type: Operability
Summary: looper#306 (2026-11-30, bug, unapproved): a gates job whose runner was lost sets looper/gates failure, and when the hub retries the pipeline and the gates pass, the security job that set the status does not run again, so the status stays failure; 'the hub had to merge #305 by hand on the pipeline's result', and 'the merger trusts that status alone'. looper#312 (2026-11-30, bug, unapproved): roadmapped reads ROADMAP.md from the run's checkout, which since looper#249 starts at main-green, so a feature whose ROADMAP line is on main but not yet checked is judged unroadmapped and labelled needs-decision: looper#273, the agentic flow's own priority:high issue, was dispatched twice as unroadmapped on 2026-11-30 and 'each time the hub had to remove needs-decision by hand'; 'docs-only commits on main make the gap common'. looper#343 (2026-12-01, bug, unapproved): on looper-vm-tacplus-dev, repo-looper --build for cluster#88 printed and exited on gateway#88's verdict ('verdict: failure: ... this project needs tacplus 2.7', gateway's build log) while cluster's own build passed: the waiter finds a verdict by issue number alone, so 'a run that trusts the wrong verdict either fixes a failure it does not have or lands on a pass that was never its own'. None has a comment by a person. Each is small and its fix is written in the issue: the gates job re-sets the status on a pass after a failure of the same pipeline (or the security job fails when it set failure for a lost gates job, so a retry re-runs it); roadmapped reads main's ROADMAP.md from the forge as it already does for another repository's; a build's verdict is keyed by repository, commit and gate set. Approve the three today (the hub's standing authority on recommendations), and have a bug a looper files about the merge path (looper/gates, the merger's gate, a build's verdict, roadmapped) filed approved as the flow's own follow-up, since every merge a person makes by hand is a merge past the gate
Why: Jody asked for actionable advice and for things to go faster in parallel; the merger and the check exist for that, and each of these bugs sends a merge back to a person's hand, which is slow and bypasses the gate the flow trusts. Operability first; Correctness (looper#343's verdict) beside it.

## Evidence
- https://github.com/tacplus-dev/looper/issues/306 (2026-11-30 16:03Z: a gates job retried to green leaves its commit's status failure; 'the hub had to merge #305 by hand')
- https://github.com/tacplus-dev/looper/issues/312 (2026-11-30 22:00Z: roadmapped reads ROADMAP.md from main-green; looper#273 dispatched twice as unroadmapped, runs 20261130T191041Z and 20261130T193957Z; 'Each time the hub had to remove needs-decision by hand')
- https://github.com/tacplus-dev/looper/issues/343 (2026-12-01 22:49Z: cluster#88's --build exited on gateway#88's verdict; 'lands on a pass that was never its own')
- https://github.com/tacplus-dev/looper/pull/305 (merged by hand on the pipeline's result, 2026-11-30)

## Cost
looper: half a day for the three fixes with their tests (#306: a lost-then-retried gates job leaves success; #312: main's ROADMAP links the issue, main-green's does not, the issue is built; #343: two repositories' runs of one issue number read their own verdicts), and a line in the filing rule.

## Touches
decisions/agentic-dev-flow-2026-11-25.md (the merger trusts one status; a feature is built when a ROADMAP links it); decisions/issue-flow-2026-10-27.md and the 2026-11-26 addendum (a follow-up inherits approval); the open suggestion of 2026-11-30 (looper/gates as a credential); looper#249, #251, #285

## Reuse considered
forge_file already reads another repository's ROADMAP.md from the forge (#312's fix is one call); looper#237's verdict path already has the security job set the status (#306 adds the re-set); looper-vm's build records are already keyed by run directory and container name (#343 keys the waiter by them).

## Status
open
Rank: 4
Filed: 2026-12-02 by the roadmap scan (https://gitlab.com/tacplus-dev/looper/-/jobs/18561586883)
