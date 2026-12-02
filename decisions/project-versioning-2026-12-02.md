# The project is the atomic unit (2026-12-02)

Jody, 2026-12-02: "We were treating repos as atomic units. This is wrong. The project is the atomic unit. The project
releases together. It shares the same major.minor. Patches are free floating as needed. We should probably have a clear
internal vs external versioning. We don't expose internal."

## Decided

1. **The project releases together.** tac.plus (every repository of the organization) is one product with one
   MAJOR.MINOR. A repository is a component of it, not a product of its own.
2. **Patches float.** Each component carries its own PATCH number within the project's MAJOR.MINOR and patches when it
   needs to. Any patch levels of one MAJOR.MINOR work together.
3. **Internal and external versions are different things.**
   - *Internal*: a build of the project is named by its build record: the commit of every repository that was built
     and tested together. It gets no version number, no version tag and no GitHub release.
   - *External*: a version number exists only for a release Jody declares.
4. **Not strict about visibility.** Jody: "Not strict. Someone can run an engineering release but [that's] their
   problem." Internal builds stay where they are (public images by commit). They are engineering builds: unsupported,
   no compatibility promise. Nothing is made private for this.
5. **The first external release is 3.0**, and every repository takes it. Jody, 2026-12-02: "So we can start with
   3.0". (tacplus already has v2.0 through v2.8, other repositories 0.x; 3.0 collides with none.)

6. **The major stays 3 for a long time.** Jody, 2026-12-02: "we will likely stay on 3 for a long time." Releases
   move the minor (3.0, 3.1, 3.2 …). A new major is rare and Jody's call.

## What stops

- Per-repository release lines, floors, relocks ("pinned images behind their lines") and backports as work items.
  Inside the project, components build against each other's heads (release-cycle-2026-12-01.md) and the build record
  says what was built together.
- New version tags and GitHub releases for internal builds, in every repository.

## What follows (the project looper's, tacplus-dev/looper#373)

- One build record per project build, kept with the seatrials result it got.
- At a declared release: tag every repository with the project's MAJOR.MINOR.0 from the build record that passed
  seatrials end to end; the maintenance looper then owns that line's patches.
- SeaBeam consumes external releases only.
