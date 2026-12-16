# iPadOS 27 on Xiaomi Pad 7 (uke) — the complete history of what we did

Anchors: **[CI]** GitHub Actions run id · **[C]** commit · **[H]** hash/size ·
**[L]** local command on the tablet · **[Q]** local QEMU run · **[V]** independent verifier.

---

## Part 1. Starting point

The project is a port of iPadOS 27 (XNU) to the Xiaomi Pad 7 (`uke`, SM7675,
Adreno 732, 8 GB). The upstream is Allenwdk's UniXNU + UniXNU-uke. At the start
of this session a complete December image set existed (boot/vendor_boot/payload/
userdata), verified by hash [H], and it was known to stop at root-mount waiting
for the OS volume. The goal set: produce a January (current) image set that goes
further, with Wi-Fi, Bluetooth, Metal/Adreno and touch, and verify the userland
in a QEMU TCG VM before flashing.

Device facts (all [L]): userdata 113,657,229,312 B; active slot `_b`; bootloader
orange/unlocked; vbmeta_b verification disabled (flags 0x3); all 8 boot-family
partitions identical to the rollback snapshot; battery, RAM ~7.3 GiB, cores
3xA520 + 4xA720 + 1xX4.

## Part 2. Method

The operator mandated an LLM council: 12-15 subagents hunting blind spots in
parallel, evidence-only voting (guesses count as UNCERTAIN), all-12 opinions per
bug, tie re-enumeration, fix-proposal rounds, repeat until 8-10 vote CLEAN. The
council's biggest decisions:

- **Route (12-0 fix vote): Package A** - use the bring-up `NativeUfs` driver
  (unverified personality, `native-ufs-allow-unverified=1`) built by a NEW
  builder without `NATIVE_VERIFIED_BLOCK`; probe boot first. Package C (re-sign
  the verified-root policies with a fresh keypair) kept as fallback.
- **Crypto fix form (10-2):** compile-time `OSKext.cpo -U` + object eviction,
  not linker `-Wl,-U`.
- **Cache form:** `CACHE_SCHEMA` bump (split-save withdrawn after fetched
  actions/cache docs showed saves are already success-gated).

## Part 3. The hardware kernel track (chronological, abridged but complete)

Every run below failed at a named gate; each fix was verified by two independent
agents before dispatch. Key runs:

1. **[CI 49528709512]** First full run on the fork. Toolchain OK, all staging OK,
   archives 01-16 OK. Main link failed on `_source_corecrypto14_*`. Discovery: the
   crypto pair is defined only in pass-1 `prng_random.o`; prelinked mode strips the
   macro from that object while OSKext keeps the reference.
2. **[CI 49535530338]** With crypto-source mode: pair resolved. New undefined set:
   NativeUfs API + Adreno/SMMU families. Discovery: Adreno archive contains the
   SMMU objects; `NATIVE_ADRENO=y` force-loads them.
3. **[CI 49544522664]** Adreno gate + NativeUfs stubs: 43 remaining data symbols.
   Discovery: `ArmCpu` archive built but not force-loaded (`ARMCPU=0`).
4. **[CI 49559439603]** Boot-log compile failed on guard-mismatched identifiers in
   `UkeLastLog.c`. Fixed by count-asserted extern hoist.
5. **[CI 49605067789]** `BootReset.c` `kern/sched.h` not found; the osfmk include
   was relative to the wrong cwd, then raw osfmk headers broke on `ast_t`.
   Final: keep absolute bsd include; patch `BootReset.c` to drop the include and
   declare only `ml_io_unmap`.
6. **[CI 49621455476]** Bring-up builder compiled `<tree>/drivers/ShengUfs` but
   the ShengUfs component is stripped from the tree. Fix: compile from
   `$UNIXNU_DEVICE`.
7. **[CI 49633071923]** clang-24 crashed compiling NativeUfs (+assertions build);
   added a bounded retry matrix with simplified flags and crash capture.
8. **[CI 49635230543]** The crash persisted; capture showed only warnings.
   Later runs showed the *fatal* failure was elsewhere: prelink.
9. **[CI 49640132698 / 49642231945]** `timerTicks` and `native_ufs_read_ticks`
   undeclared in the unverified compile (they sit inside the verified guard).
   Relocated above the guard (count-asserted, semantics-preserving).
10. **[CI 49654367354]** Archives 01-19 all built (including the bring-up archive
    and legacy display). Main link missed `_uke_boot_stage*`,
    `_uke_platform_sleep_ready`. Diagnostics proved the archive was in the final
    link list and exported the symbols.
11. **[CI 49658342050]** Cancelled as *pending* by a QEMU dispatch sharing the
    concurrency group (0 jobs ever ran). Fixed with per-defconfig groups.
12. **[CI 49659928970 / 49662087938 / 49662063741]** Further narrowing; the
    `auth_ptr` analysis [V] proved the failing link was the TOLERATED bootstrap
    pass, and that `$auth_ptr$` slots (strong relocations for `extern_weak`) can
    never be satisfied by flag-matching definitions.
13. **[CI 49664358951 / 49666775022 / 49668912562 / 49671033154]** The decisive
    find: the fatal error was **prelink** rejecting the kernel with
    `Native image has no split-segment relocation information` because
    `CONFIG_XNU_KERNEL_CHAINED_FIXUPS` was never set (only `uke_ipados27` set it).
    One-line config fix [V].
14. **[CI 49673703317 / 49676087207 / 49676109409 / 49678725217 / 49679994645 /
    49680907622]** Additional YAML/TOML/config landings (board array corruption,
    concurrency, chained fixups, stub flag experiments). Goal remains the first
    fully successful run; the last run at this write is **[CI 49684039619]**.

Also fixed along the way [V][CI]: the outer crypto gate nesting; the FD pin
(`809a52a0…`, downloaded and hashed); the AES archive override
(`libSoftwareAES27.a`) after CI logs showed `IOAESAccelerator::*` undefined from
`libSoftwareAES.a` and 31 duplicates when both were linked; PMGR unset (wrong
kernelcache pin `f18b4df8` vs `38e6d9fa`); the mockfs builder; the seed decode
grouping bug; stub complement and duplicate audits; toolchain caching (runs
dropped from ~45 min to ~7 min); and the push step's pairing check, orphan
branch, manifest and post-push confirmation.

## Part 4. The local assembly track

Built and verified on the tablet [L][H]:
- payload dry-run with January-form args (987 B): `a5b61e62…`
- boot.img with the January FD: `c966eed2…`
- vendor_boot with `--verify-against`: `41506c75…`
- probe-mode payload: `2c4f0c80…`; probe vendor_boot: `52f1afb0…`
- `assemble-january-local.sh` (root and probe modes, refuses the stand-in kernel
  without a sandbox flag), `assemble-final.sh` branch-mode retrieval (`ecbe1321…`),
  `ldid` (`cfdc5e74…`), firmware-only NGPUADD2 addon (`065a9cfd…`).
- Seed extraction recipe verified: payload FAT -> `scratch-data.img` -> `.dbr`
  (sha and APSB UUID match); the seed is random per run, so local assembly must
  use the run's own seed.

## Part 5. The QEMU/VM track

[Q] Established: firmware boots to EFI shell in ~12 s under TCG; the ESP can be
assembled from prebuilt pieces (UniXNU.efi/DarwinBoot.efi extracted from the FD);
the UniXNU menu renders; DarwinBoot hands off; XNU executes through `arm_init`,
psets, `arm_vm_init`, `pmap_bootstrap`; the next stop is the fileset-unmapped panic
of a prelink candidate. Recovered and worked around under TCG:
`ml-timeout-sched-preemption-scale=1000` (the 5 ms preemption-disable hygiene
timeout, exact panic text recovered over RSP). Core-config A/B measured:
single X4 13.94 s vs A520 38.17 s vs 3xA520 39.78 s -> operator decided all QEMU
work on the single X4 (QEMU-POLICY.md). PL011 console requires a per-object
`-DPL011_UART` (VMAPPLE machine config is the only upstream switch).

## Part 6. Feature tracks (Wi-Fi / Bluetooth / Metal / touch)

- **Wi-Fi** [V]: drivers linked; providers real in the ShengUfs-unverified build;
  firmware is read in place from the modem partition; the WPA supplicant addon
  (binary, launchd cache, trust, Data staging) is missing - building it on Linux
  needs the iPhoneOS SDK for compile and only `libSystem.B.tbd` + ld64.lld for
  link (verified possible; libtapi NOT needed).
- **Bluetooth** [V]: real firmware reader now compiled, stubs removed, 30 s
  bounded addon wait, BT firmware harvested from the unit and staged as secrets
  with pins reconciled; the BT userspace addon is phase 2.
- **Metal** [V]: kernel chain complete (kits+firmware+accelerator); the Metal
  plugin/addon is not in the payload yet; V2 (NativeMetal) source absent.
- **Touch** [V]: TM blob staged at both filenames, driver sources compiled,
  ADT args present; HID path required and now asserted.

## Part 7. Current state and next steps

- No successful kernel run yet; the workflow has been driven to the last link
  composition. Next gate: a run whose Bootstrap AND prelink succeed, producing
  `kernel.macho`, pushed to the private branch.
- Then: local assembly with the run's seed -> probe boot on hardware -> root boot
  -> userland -> SpringBoard, with the radios/Metal addons as phase 2.
- Nothing has been flashed. The tablet still runs its original Android; all
  8 boot partitions match the rollback snapshot.

## Appendix A. Where the evidence lives

- CI: GitHub Dev-Sak/UniXNU-uke (public): every run id above; the workflow file
  is in the repo and its sha is quoted in each revision report.
- Local: `~/uke-work/` (logs `run-*.log`, `verified-january/SHA256SUMS`,
  `rollback/MANIFEST.sha256`, `Download/ipados/SHA256SUMS` readable via sudo).
- Docs: `iPad-handoff.md`, `STATUS.md`, `RUNBOOK.md`, `JANUARY-FIRST-BOOT.md`,
  `LOCAL-ASSEMBLY.md`, `FLASH-PLAN.md`, `QEMU-POLICY.md`, `PHASE2-ADDONS.md`,
  `METAL-CHECKLIST.md`, `PRELINK-LASTCHECK.md`, this file.
