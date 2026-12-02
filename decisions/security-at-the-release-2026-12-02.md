# Security blocks the release, not the change (2026-12-02)

Jody, 2026-12-02: "Security it's important but we can't let it block us from getting features done." Asked whether
security should block at the release instead of at each change: "Yes. And known CVE stuff where the vendor provides
a patch is a release matter. We should probably only run a patch on main once a day."

This goes further than `security-gates-ship-only` (2026-11-23), which still failed a change on any finding in
shipped code. Why: on 2026-12-02, about 17 of 25 changes stuck for up to 60 hours were stopped by the security gate,
almost none on a real security problem of the change (a static-analysis warning in generated code, a missing licence
field, a withdrawn crate version, dependency advisories, a made-up key in a test).

## Decided

1. **Only two things stop a change on its way in:** a real secret in the code, and weakening security code to make
   something work (no commenting out, skipping or stubbing authentication, authorization, TLS checks or their tests).
2. **Everything else is reported and never blocks a change:** dependency advisories, static-analysis findings,
   licence checks, withdrawn versions.
3. **One security list for the project,** one entry per cause, not one issue per repository per finding.
4. **A known CVE with a vendor patch is a release matter.** Dependency and base-image patches are applied to main in
   one batch, at most once a day, across the project. No per-finding issue, no per-finding merge request.
5. **The gate is at the release.** No release is declared (3.0 or later) with an open high or critical finding in
   code that ships.
6. **The daily report carries the count** of open high and critical findings in shipped code, so the pile is seen
   before the release, not at it.

Unchanged: findings in CI tooling are report-only (2026-11-23); no secrets in code, logs or issues.
