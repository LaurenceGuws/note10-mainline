# note10-mainline

System integration for mainline Linux on the Samsung Galaxy Note10+ `SM-N975F` (`d2s`, Exynos 9825).

This repository is the **whole-system composition authority**. It does not vendor Linux itself.

## Ownership

### `note10-mainline` owns

- exact component pins used to assemble the current system;
- the early initramfs and its `/init`;
- uniLoader integration/deltas until they justify their own fork;
- deterministic loader and Android BOOT packaging helpers;
- Debian/rootfs handoff work;
- bring-up evidence and system-level documentation.

### Linux kernel source

The Linux source authority is the sibling repository:

`~/personal/exynos-9825-mainline-linux`

GitHub:

`LaurenceGuws/exynos-9825-mainline-linux`

Its canonical proven branch is `note10-mainline`.

### Hardware truth

`~/personal/note10-platform` owns durable hardware, Samsung/Android, partition, recovery and vendor-platform facts that remain true independently of this Linux implementation.

### Operational laboratory

`~/.local/state/workstreams/note10-mainline` is disposable operational state: build trees, temporary worktrees, review packets, frozen test candidates, rollback images and physical receipts.

It is not a source-code home.

## Boot composition

Roughly:

```text
Samsung ROM / proprietary boot chain
        ↓
Android BOOT partition
        ↓
uniLoader
        ↓
Linux Image + d2s DTB + initramfs
        ↓
Linux kernel
        ↓
initramfs /init (PID 1)
        ↓
eventual real Debian rootfs
```

The exact currently accepted component identities live in `components.lock`.

## Repository layout

- `components.lock` exact accepted source/artifact identities
- `initramfs/` tiny early userspace
- `loader/` uniLoader delta/provenance
- `tools/` deterministic host-side composition helpers
- `docs/` system-level bring-up and proof history
- `diagnostics/` historical exported diagnostic patches/evidence
- `kernel/` historical kernel patch exports only; active kernel development belongs in the kernel fork

Generated binaries and compiler build trees do not belong in Git.

## Current proven kernel boundary

Current proven kernel source: `2568432e4ea0850a4bf523da95b6f59068812cb0`

Current proven BOOT: `8dbe2ad0d58d94a725fdb6ad4065eadfd7898a1734556f86c5872a1bacaef80a`

MM3B8D1 physically passed the accepted complete stable GREEN/BLUE striped
decoder (operator report). Every selected admitted chunk completes the
cumulative C4 validation and genuine zero-bad gate, then the original head
cpupid/private/flags normalization and pre-clear preparation prefix.
The actual last metadata store precedes COMPLETE. At least one positive-order
chunk completed enabled tail validation; the full nonzero traversal,
per-zone managed-page publication, identity/ownership witness and both
outer/public gates remain qualified under the independently reviewed bounded
normal/nonfaulting contract. Global totalram zero, slab unavailable, IRQs
masked, CPU0 continuity and fresh bridge intact. No claim of individual
init/anon/type values, release count, stat value or live memory readback.

D1 stops before physical data-page clearing and all later preparation or
buddy insertion. Disabled prefix hooks are not claimed as executed calls.
No allocator readiness, mem_init, slab initialization or UFS I/O proven.
D2 is the next accepted checkpoint, but its distinct data-PA ownership,
mapping, lifetime, unpoisoned-memory and instruction-access foundation
remains OPEN. No D2 implementation or flash until the pre-clear gates close.

Build-input provenance and exact rollback: `docs/CURRENT.md`.
D1 proof: `docs/2026-11-28-mm-core-init-mm3b8d1-proof.md`.
Decoder: `docs/bring-up-lineage.html#mm3b8d1`.
