# Scan our dependencies' code ourselves, not only their published vulnerabilities

- **Status:** held
- **Owner:** Jody
- **Opened:** 2026-12-04
- **Held on:** Jody's go. A note, not an issue: nothing to build yet.
- **Gets more expensive while held:** nothing by itself; it is the unknown in code we already run.
- **Records:** this note; `items/rust-kernel-dependencies.md`; `decisions/security-at-the-release-2026-12-02.md`.

## What

Jody, 2026-12-04, on C and C++ in our dependencies: "I am also not saying we necessarily remove them by any means.
There are tradeoffs. And currently we rely on a kernel written in c. What we should probably do is extend some of
our security scanning to them. Not just look for published vulnerabilities." His example: a flaw found that week
in a C loop handling large responses (DHCP, as he recalled it).

Today our scanning of dependencies asks one question: is there a published advisory for this version? This note is
about asking a second one: what is in the code we actually depend on, whether or not anyone has reported it.

## Why held / why now

C and C++ stay where the trade is worth it (pure Rust is preferred, not required: `items/rust-kernel-dependencies.md`).
Where they stay, an advisory feed only tells us what somebody else already found.

## Minimal path

Not designed. Ideas for when it is taken up, none decided:
- Start from the inventory: the packages of a build that compile or link C or C++, and of those, the parts our code
  actually reaches. Scan those first; the kernel's first of all.
- Kinds of looking: static analysis of the dependency's source; fuzzing the entry points we call (parsers and
  anything that reads lengths from the network, like the example); a model reading the code we reach, by a different
  vendor's model than wrote ours (`tacplus-dev/looper#385`).
- What we do with a finding: report it upstream, and carry it on the project's security list like any other
  (a release matter, per the 2026-12-02 decision).
- The operating system's kernel and base image are in the same position; say where the line is drawn.
