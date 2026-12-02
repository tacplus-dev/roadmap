# Exchange the project version when a client and a server connect: log it, never refuse

- **Status:** held
- **Owner:** Jody
- **Opened:** 2026-12-02
- **Held on:** Jody's go. A note, not a feature yet: no issue, no ROADMAP line, nothing to build.
- **Gets more expensive while held:** nothing before the first external release (3.0). After it, a mixed-version
  fleet is harder to see without this.
- **Records:** `decisions/project-versioning-2026-12-02.md`

## What

When a client and a server set up a connection, each tells the other its version (the project's MAJOR.MINOR and
its own PATCH). Both sides log what the other said. Neither side refuses on it.

## Why held / why now

Jody, 2026-12-02: "We should exchange the version on client server setup, not to refuse it, but to log it. There
are legitimate situations where the major minor might differ in a upgrade, like in a canary release upgrade. So we
would have momentarily different versions. So we can't say that's completely denied."

Everything keys on MAJOR.MINOR and the patch floats, so in steady state every component of a fleet is on the same
MAJOR.MINOR. During an upgrade (a canary first) two MAJOR.MINORs run side by side for a while. That is legitimate,
so a mismatch is something to see, not something to block.

## Minimal path

Not designed. Open when it is taken up: where the version rides (connection metadata is the obvious place, in the
generated clients and server wrappers, so no service writes it by hand); whether a mismatch logs once per
connection or is also counted; whether S2S and client-to-gateway both carry it.

## Later: Admiral flags a mixed-version fleet (Jody, 2026-12-02)

Once Admiral exists (`items/skipper-admiral.md`), it is the one that makes this visible. When the components of a
cluster are not all on the same MAJOR.MINOR, Admiral flags the cluster as being in an inconsistent version state.
That state may be fine: Admiral says in effect "we are operating on different MAJOR.MINORs for a while, we know
this, and we are moving towards realigning". It notes when the state began, keeps the flag up for as long as it
lasts, and the flag has to clear eventually: a mixed state that never clears is the problem, not the mix itself.

The version exchange above is what gives Admiral the facts. Open when taken up: how long a mixed state may last
before Admiral raises it from "known" to "wrong", and who it tells.
