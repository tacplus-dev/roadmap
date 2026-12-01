Suggestion: The platform ROADMAP's Now still says a manager per repository alone merges to main and that the merge train stays until the agentic flow's parts are live: the merger, the rolling check and the VM reports are live and the managers were retired on 2026-11-30
Type: Documentation
Summary: ROADMAP.md's Now describes the loopers as 'one job per issue, a report working one approved issue on its own branch, up to each repository's cap, and a manager per repository that alone merges to main on green gates', and its agentic-flow bullet ends 'Until its parts are live, the merge train stays.' Since 2026-11-29 the merger (tacplus-merger[bot]) merges clean merge requests unbuilt behind the rolling check (tacplus-check[bot]), reports run on the two looper VMs and open merge requests, and on 2026-11-30 Jody promoted looper#273 ('yes to both') whose step 1 is on main: 'no manager, verdict or report job is planned or kicked in GitLab' (looper STATE 2026-12-01). The ROADMAP's 'Order: gates first ..., then looper#248 to #252 and cloud#111' is done but for step 6 (retire, #273 step 2; cloud#114, cluster#74). A looper or agent reading Now today plans around managers that do not run and a cap that went on 2026-11-08 (looper#107; the open suggestion of 2026-11-13 names the cap line in STATE.md). One agent pass at Jody's request: Now says the agentic flow is the merge path (merger, rolling check, main-green, VM reports and merge requests; the GitLab land builds and managers behind LOOPER_MANAGERS until #273 step 2), names what is still interim (the status build looper/gates in tacplus-dev/build, the nightly and release builds there; the managers' retirement's cut-over), and the loopers bullet drops the cap and the manager
Why: ROADMAP.md is the file a looper may not change and must read first (repo-roadmap-files-2026-10-27; issue-flow: a feature is built only when a ROADMAP.md links it), so a wrong Now misdirects every design the loopers write this week, the cut-over's own issues included (looper#273 step 2, cloud#114, cluster#74, cloud#130 are all designed against 'the merge train stays'). The change is Jody's decision of 2026-11-30 already made; only the record lags. Also serves Developer experience (the first page anyone reads says how a change lands today)

## Evidence
- https://github.com/tacplus-dev/roadmap/blob/main/ROADMAP.md (Now: 'The loopers ... up to each repository's cap, and a manager per repository that alone merges to main on green gates'; 'The agentic development flow ... Until its parts are live, the merge train stays'; read 2026-12-01)
- https://github.com/tacplus-dev/looper/blob/main/STATE.md (2026-12-01, #315: 'The managers are retired (#273, step 1 of 2; Jody, 2026-11-30): no manager, verdict or report job is planned or kicked in GitLab ... on one it opens a merge request ... and the merger merges it')
- https://github.com/tacplus-dev/looper/blob/main/PROPOSALS.md ('Retire the managers, then the merge train and the GitLab land builds' (2026-11-30, #273): 'promoted 2026-11-30 (ROADMAP.md 2ac6521, Jody: yes to both, the merger verified live)'; 'Step 1 built (2026-11-30, #273's merge request)')
- https://github.com/tacplus-dev/looper/pull/321 (merged by tacplus-merger[bot] 2026-12-01 08:56Z) and https://github.com/tacplus-dev/looper/commit/4cb4c27e248b (looper/rolling-check by tacplus-check[bot] 2026-12-01 06:56Z): the flow's parts live

## Cost
An hour: one agent pass on ROADMAP.md at Jody's request (its Now paragraph on the loopers and the agentic-flow bullet), landed as the roadmap's other agent edits are (repo-roadmap-files-2026-10-27)

## Touches
decisions/repo-roadmap-files-2026-10-27.md (ROADMAP.md changed only by an agent at Jody's request), decisions/issue-flow-2026-10-27.md (a looper builds what a ROADMAP.md links), decisions/agentic-dev-flow-2026-11-25.md (migration steps 2 to 6), decisions/looper-job-per-issue-2026-11-03.md and merge-train-2026-11-04.md (the superseded placement), looper#273, the open suggestion of 2026-11-13 (the platform STATE.md's own stale lines)

## Reuse considered
The accepted suggestion of 2026-11-10 ('The platform ROADMAP's critical path and STATE as they stand') and of 2026-11-04 (looper's roadmap brought up to the redesign) were this same one-pass fix for earlier moves; the hub's promotion of looper#273 (2ac6521 on looper's ROADMAP) carries the words for the platform's Now. The open suggestion of 2026-11-13 holds STATE.md's side and is not repeated here

## Status
open
Rank: 5
Filed: 2026-12-01 by the roadmap scan (https://gitlab.com/tacplus-dev/looper/-/jobs/18521025454)
