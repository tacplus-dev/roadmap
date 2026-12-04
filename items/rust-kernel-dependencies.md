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
