# The Rust kernel's dependencies: nothing big imported for something small

- **Status:** held
- **Owner:** Jody
- **Opened:** 2026-12-04
- **Held on:** the Claude reset (2026-12-05) and the kernel work resuming (tacplus-dev/kernel#90; the Rust kernel
  replaces the Java one in 3.1). A design note, not an issue.
- **Gets more expensive while held:** every dependency the first slice (tacplus-dev/kernel#92) already took is
  harder to remove once code is built on it.
- **Records:** this note; `items/post-quantum.md` (algorithm agility in the same design).

## The rule

Jody, 2026-12-04: "I am okay with the dependencies that rust provides and with the ones we generate. I just want to
be careful about importing a library for something small and exposing ourselves to a massive code base that we
might not even really be using." And before it: "Ideally we will handle most of the stuff in our own code with
minimal external library support."

- **Fine:** Rust's own (the standard library and what ships with the toolchain) and what tacplus generates (the
  gRPC server and clients, auth, tokens, state: never duplicated by hand).
- **Not fine:** a library brought in for a small job that drags in a large code base we mostly do not use.
- So each further dependency is a decision: what it is for, how much code comes with it (its own and what it pulls
  in), how much of that we use, and what writing the small part ourselves would cost.

## The hub's thoughts (2026-12-04, for the design; not decided)

- Write ourselves: consensus (Raft) and its state machine, the log and snapshots under it, token building and
  checking, the tenant registry, config handling, identity names, policy checks, certificate issuing for the few
  certificate shapes we issue. Consensus needs simulated-failure testing, not only unit tests.
- Do not write ourselves: cryptographic primitives, TLS, HTTP/2, the async runtime. One audited library each.
- The libraries the generated code brings are tacplus's dependencies: trimming them is a tacplus decision, for every
  Rust service.
- Keeping it honest: a list of dependencies with the reason for each; only the features used switched on; versions
  pinned; a count of the crates in the build, reported, so growth is seen.
- First step when the work resumes: list what kernel#92's first slice already depends on, and what each is used for.

## Decided 2026-12-04: Rust stays; one external crypto library, chosen carefully and watched closely

Rust's standard library has no cryptography, so "the language's own crypto" does not exist for Rust; Go's does.
Jody: "No I don't want to use go. We will use an external library then. We should just carefully chose and watch
closely." And: the kernel "is also very special. If it is compromised everything is compromised."

So, for the kernel (and by the same rule every Rust service):
- **One** external cryptography library, not two (measured 2026-12-04: tacplus-dev/gateway builds 347 packages from
  35 direct dependencies and carries two crypto libraries at once).
- **Chosen carefully**: who maintains it, its audits and certification, how much code it is and in what language,
  whether it carries the standard post-quantum algorithms (`items/post-quantum.md`). The choice is written down with
  its reasons. Not chosen yet.
- **Watched closely**: pinned to an exact version, its advisories and releases followed, an upgrade a reviewed
  change of its own, and used only behind one narrow interface of ours, so replacing it is one place.

Still open, for the design: the inventory of a Rust service's packages (what each is for, how much code); whether
kernel members talk to each other over a small protocol of our own; whether tacplus should generate a minimal gRPC
server for Rust services.

## Pure Rust over wrappers (Jody, 2026-12-04)

Jody: "I prefer pure rust over wrappers. I am extremely skeptical of c and highly skeptical of c++."

- A dependency that is Rust all the way down is preferred to one that wraps a C or C++ library. That goes for the
  crypto library first, and for everything else in a Rust service's build.
- What it costs, to weigh when choosing the crypto library (the hub's note, not verified): the best-audited and
  certified implementations today are the C ones behind wrappers; pure-Rust cryptography is younger, its audits
  cover some parts and not others, and timing-safe code is harder to guarantee without hand-written assembly. So
  "carefully chosen" here means reading what has actually been audited in the pure-Rust candidates, part by part.
- For the inventory: mark every package that compiles or links C or C++ (a `-sys` crate, a build script that runs a
  C compiler), so they are seen and counted.

Clarified the same day: this is a preference, not a purge. Jody: "I am also not saying we necessarily remove them by
any means. There are tradeoffs." Where C or C++ stays, its code is scanned by us, not only checked against published
advisories: `items/dependency-source-scanning.md`.
