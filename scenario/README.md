# GTIOT — one machine, one code, verified offline

**Status: LIVE demonstration sample (2026-12-22).** This document describes one vertical scenario built on the horizontal two-pillar base. The early Aicent Stack narrative in [`../archive/frozen-genesis.md`](../archive/frozen-genesis.md) remains frozen and is not claimed here.

## What is declared

A root-authorized `robot/*` scoped key seals each declaration of a device's dynamic software, model, authorization and service state. The static anchor is an input, not generated or verified by us; a seal proves the declaration was signed inside the declared scope and was not altered after signing.

## Public material

The root public key is `80d93f1f86f0c5ce2d96cb6b8de758db749fcc3eaea5e6fab74b09a10507fd08` (root fingerprint `f8374788dde0036a`, root epoch `2026-12`). The Organ Authorization credential for this scenario is `robot-2026-12-22-01` with scope `robot/*`, scoped public key `b2b26f47688939b0a2d8becbd0342940356ca8c3cfa075d91cfc1798b6fd12a1`, valid 2026-12-22T00:00:00Z to 2027-06-22T00:00:00Z. The full public directory is at [azuli.com/materials/index.json](https://azuli.com/materials/index.json).

## Public entry points

https://robot.gtiot.com/ · https://robot.gtiot.com/verify · https://iqa.org/robot-identity/ · https://gtiot.com/

The declaration page signs canonical bytes with the scoped key; the offline verifier recomputes the four steps locally: the root public key verifies the Organ Authorization credential, the scope and scoped fingerprint gate the subject, the scoped key verifies the canonical record, and the `iqa://` address is re-derived from the record bytes. The mechanism is specified in [draft-li-rttp-iqa-addressing-04](https://datatracker.ietf.org/doc/html/draft-li-rttp-iqa-addressing-04) (§8.2.1, §8.2.2 and §6.5), an Independent Submission under ISE review, not an IETF standard. Any scoped receipt can also be rechecked at the [AZULI open root verification station](https://azuli.com/verify), which is a convenience layer rather than the authority.

## Boundary

This is a demonstration on example inputs, not an operated device registry, and it does not certify a device, a manufacturer, or compliance with any regime. This entry asserts no standardization, adoption, or joint ownership, and carries no trademark mark.
