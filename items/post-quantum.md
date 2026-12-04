# Post-quantum cryptography

- **Status:** held
- **Owner:** Jody
- **Opened:** 2026-12-04
- **Priority:** low (Jody, 2026-12-04: "This might be something we should do with our new kernel implementation.")
- **Held on:** Jody's go. A note, not a feature: no issue, no ROADMAP line, nothing to build.
- **Gets more expensive while held:** traffic recorded today can be decrypted later by whoever gets a quantum
  computer; anything in the Rust kernel that hard-codes an algorithm is harder to change after it ships.
- **Records:** this note; `decisions/` on the Rust kernel (tacplus-dev/kernel#90).

## What

Where the platform uses public-key cryptography: TLS between services and at the edge; the kernel's token
signatures (its JWKS); the kernel as certificate authority; later, any encryption of identifiers we hand outside
(`items/claims-to-third-parties.md`).

## The hub's thoughts (2026-12-04; not verified against our code or current library versions)

The two uses age differently:

- **Key exchange (confidentiality) is the urgent half**, because of "record now, decrypt later". The answer is a
  hybrid key exchange in TLS (a classical curve plus ML-KEM). It mostly comes from the TLS libraries rather than
  from our code: check what the gateway's and the services' libraries already offer and what is on by default, per
  language. Java is likely the slowest of the three.
- **Signatures (tokens, certificates) are not urgent**: a forged signature needs a quantum computer at the time of
  the attack, and our tokens are short-lived. Post-quantum signatures are also large (kilobytes), which matters for
  a token carried on every call, and the token standards for them are not settled. The CA's long-lived roots are
  the part to plan for first.

So, for the Rust kernel: **build in algorithm agility, not post-quantum algorithms.** No algorithm fixed in code;
the algorithm named in every token header, key and certificate; several keys of different algorithms served at
once; rotation that can change algorithm. And pick a cryptography library that already carries the standard
post-quantum algorithms, so adopting them later is configuration and a rotation, not a rewrite.

## Minimal path

When taken up: (1) an inventory of which key exchanges our TLS endpoints negotiate today; (2) turn on the hybrid key
exchange wherever the library has it; (3) agility as a stated requirement of the Rust kernel's design; (4)
post-quantum signatures for the CA and tokens once the standards and sizes settle.
