# NOTICE

This repository is a **curated, fresh-history publication** of engineering for the Cudy WR3000
v2.0 (HiSilicon Hi5671Y "luofu", board R116): host-validated target, driver, image and install
work, plus **three bench phases** - the first userspace boot on 2026-11-19 (a build from
kernel patches `001`-`017`; console only, no network, tmpfs overlay); the canonical 2-CPU
baseline verified on 2026-11-21 (image `974e6ca6`: 2 CPUs, wired LAN through the documented
CPU-copy mirror workaround, SSH, persistent overlay, 15-minute soak with 0 failures, reboot
persistence); and the same-day board-feature and quiet images (`7f270b8c` / **`7421bb7a`
(known-good)**: six writable `oem:green:*` LEDs, `event0` gpio-keys-polled, `watchdog0`
sysfs, periodic dmesg spam removed), which required the base-DTB `pad-dtb` alignment step.
The **stock-mediated install path is verified** - manually and with the published bench
stock-telnet installer - writing only the inactive pair and booting our 2-CPU image; the
**known-good baseline `7421bb7a` was reproduced byte-for-byte** by the conservative
comment-only DTS cleanup. The superseded aggressive DTS cleanup (image `6f19c6d6`) is a
recorded hardware regression: it passed the host checks but did not boot (MTD partition scan
stalled, U-Boot watchdog reset, stock fallback). It is not a firmware release and not a general
flashing/recovery guide: no install image is published, `platform_do_upgrade` has never run
on a device, the intermediate host-only rebuilds (`001`-`023` and `001`-`026`) were never flashed
or booted, and the image container keeps the
`BOOT-VERIFIED RECIPE / NOT FLASHABLE-UNTIL-INSTALLED` marker. Thermal telemetry is now
implemented via the W23 release-line driver behind a default-off gate (bench-proven measurement,
not a thermal policy) and Wi-Fi is unsupported on the 6.18 target. W22/M1b bench close-out: all four
switch ports deliver natively to the CPU (no mirror), and LAN-to-LAN forwarding is proven in both
directions on both tested LAN pairs (eth2<->eth0 and eth2<->eth1; software bridge, no hardware L2
offload required). A **documentation-only upstream
submission package** (RFC form, artifact checklist, cover-email draft, explicit no-Tested-by
policy, file manifest) is included for owner review; **nothing has been submitted anywhere**.
A **bench-only multi-port source-port probe patch (066)** and probe image (**a91ebcf0**) are
retained as an experiment record - neither is part of the release line or the upstream series.
The experiment was run on 2026-11-21 and was **negative**: the CPU-copy completions carry no
source-port identity (identical descriptors across jacks), so multi-port LAN/WAN requires the
native L2/VLAN hardware bridge; the eth2 single-port data path is now **native (W22)**, with the
CPU-copy mirror retained only as documented fallback. The devicetree final adopts all five
**boot-tested deltas** - TWD level-high, MAC-nvmem removal, switch MMIO-first
`reg`/`reg-names`, `cudy,wr3000-v2` first compatible and the final flashinfo compatible pair
`"hisilicon,luofu-flashinfo", "hsan,flashinfo_reserved"` (image **`6e9c54d0`**; pre-W23 DTS sha256
`381b2e8c...`, 681 lines; **current release DTS** also carries the W23 thermal properties: 693
lines `3b8727f5...`, DTB **12,846 B `296b838d...`** (pad **12,848 B `37b58643...`**); DTS-0001
`886f3ad0...`, 694 lines - intentionally not regenerated for the release-line-only W23 delta;
previous DTS-purpose baselines `c3ef2a50`/`f6685b80`; original verified `7421bb7a`). **All documented upstream blockers are now closed (zero remain)** - the retained
blocker documents are maintainer-facing RFC/review material. The review-form patch 0021 was
reordered MMIO-first and the form re-run clean (26/26, checkpatch 0 errors / 58 warnings).

**W22 native forwarding and W23 thermal are release-integrated**: the **release line is 55 patches**
(L0 66 files: 001-060 + 062-067; manifest sha256 `2bb7413e...`), adding W22 patches **059** (PFE
NAPT/flow-engine init, gate `luofu_switch.naptinit` default on) and **060** (PIE native
exception-class delivery, retires `accepterr`), and W23 patches **066** (tvsensor hwver-3/v1
driver, gated enable/trim, module gate `luofu_tvsensor.enable` default 0) and **067** (binding 0x408
window + vendor properties). The canonical command line uses
`luofu_switch.naptinit=1` and carries no `cpu_mirror`/`accepterr`/`cpucopy` tokens; the CPU-copy
mirror patches 054-057 remain in the line only as the documented fallback. **W22/W23 are release-line
only - they are not in the L2 upstream review form (unchanged, 26 patches)**. Bench: canonical image
**`50023446`** boots with native eth2 CPU delivery (dmesg "W22: NAPT/flow engine initialized and
verified", 2 CPUs, ping 200/200 0% loss, SSH, reboot determinism PASS); M1a was first proven with
image `5800c9ab`. The **15-minute W22 soak PASSed 900/900 0% loss** and **M1b-1 PASSed**
(native per-port CPU delivery on all four jacks) and **M1b-3 LAN-to-LAN PASSed on both tested LAN
pairs** (eth2<->eth0, eth2<->eth1; software bridge, no hardware L2 offload). The
fallback-image test was **retired as untested-by-design** (build cmdline-cache mistake; the source
option `naptinit=0` + mirror tokens remains as a documented known limitation). **W23 thermal is bench-proven**
(image `5aeca548...`): gate off -> raw 0 and zone `ENODATA`; enable -> raw `0x25e` = **59000 mC**,
registers exact, devmem cross-check matches, **no IRQ**; a 2-CPU load moved it to **63000 mC**. The
release DTS gains the thermal node properties - **a release-line-only delta: DTS-0001 is
intentionally not regenerated** (the L2 form stays W22/W23-free; the validator reports the expected
DTS-series difference). The **CFE/switch reversal** (`docs/incoming/lsw-forwarding/cfe/`) settled the
hardware-offload question: **M2-A (NAPT hardware flow cache) is CLOSED** - the stock vendor never
populates the DDR flow cache; **M2-B is documentation only**, so W22/M1b remains the release path
and no hardware L2/VLAN offload is needed for the tested LAN forwarding. The E0-a/E0-b experiments,
M1a proof, W22 drafts, M1b plan/results and the full CFE record are retained under
`docs/incoming/lsw-forwarding/`; the Wi-Fi/thermal, vendor-userspace and loader/recovery RE reports are
retained under `docs/incoming/` (text-only; host paths/MACs redacted; firmware-wide protocol constants
only, no per-unit values or private keys). The bench-verified **install/recovery lessons** are in
`docs/INSTALL-RECOVERY-LESSONS.md`. The owner-only legacy
history-purge runbook is prepared/dry-run validated **notebook-side** (not published here) and
`PUBLISH-READINESS.md` item 1 remains unchecked - no history rewrite or push has run.

## What is in this repository

- Our own documentation: OpenWrt target/device-tree/image design, reverse-engineering
  specifications, the roadmap, the consolidated reversal report and the validation logs.
- The **retained read-only device reports**: the 2-CPU feature inventory, its follow-up
  update (`target-skeleton/docs/incoming/feature-inventory/`) and the Hi5622V100 Wi-Fi
  feasibility recon (`target-skeleton/docs/incoming/wifi-recon/`). All are text-only; no vendor
  binary, firmware blob, credential or per-unit identifier is included, and the inventory's one
  MAC placeholder uses the documentation prefix `02:00:00:xx:xx:xx`. Their curated notes record
  which findings were later fixed (LEDs/keys/watchdog), root-caused (thermal) or withdrawn
  (the MAC-duplication concern), the verified install path and the multi-port limit.
- The multi-port Ethernet limit and the attended source-port experiment plan:
  [`docs/MULTI-PORT-PLAN.md`](docs/MULTI-PORT-PLAN.md).
- The **documentation-only upstream submission package** (`upstream/series-6.18/submission/`):
  package README/checklist, one-page v3 RFC cover-email draft, explicit no-Tested-by policy and
  `MANIFEST.sha256` covering the review-form documents, DTS-0001, release-line classification,
  tooling and validation logs. No transport, account or list subscription is included; nothing
  has been sent. The manifest in this repository was regenerated against the curated tree.
- The **retained upstream review documents** (`docs/incoming/upstream-blockers/`):
  documentation + patch drafts only, retained after **all documented blockers were closed** (last:
  flashinfo loader hand-off binding, boot-tested on image `6e9c54d0`). They are
  maintainer-facing RFC/review material (driver/YAML items, the drafted reserved-memory binding),
  not blocker tasks; not the release series, not applied; any new active delta needs its own
  boot-test.
- The **bench-only multi-port probe record** (`docs/incoming/multi-port-probe/`): patch 066
  (a draft kernel diff adding `luofu_switch.mirror_src_mask`) and the prepared probe image
  `a91ebcf0`. It is not part of the release line or review form; the experiment plan, the
  **negative measured result** (no source-port id in the CPU-copy completions; native L2/VLAN
  bridge required) and the decision gate are in `docs/MULTI-PORT-PLAN.md`.
- Our own tooling: FIP image-slicing/trailer tools, the base-DTB `pad-dtb` build guard, image
  builders and mocked host tests, plus the verified bench **stock-telnet installer**
  (`tools/stock-telnet-install.sh` + `tools/telnet-exec.py`; fail-closed, inactive-pair
  only, published for evidence - see `tools/README.md`).
- The **retained native L2/VLAN forwarding lane** (`docs/incoming/lsw-forwarding/`): the
  implementation plan, E0-a/E0-b analyses and results (negative mirror-off run, then read-only
  stock-vs-ours captures that found the IFC->NAPT unicast path), the reviewed **M1a probes and the
  M1a proof** (`m1a/napt-init/proof-image/RESULT.md`; proof image `5800c9ab`), the **W22
  release-integration drafts** (`w22/`; now release-line patches 059/060), the **M1b plan and
  M1b-1 PASS results** (`m1b/M1B-PLAN.md`, `m1b/M1B-RESULTS.md`: native per-port delivery on all
  four jacks; LAN-to-LAN PASS on both tested pairs), plus read-only capture/diff tools
  and a print-only write planner. The on-box probe scripts are gated (attended + recovery-armed);
  nothing there was run by this repository. The plan's host NIC MAC was redacted.

- The **retained reversal-lane reports** (text-only, each with a curated note): `docs/incoming/wifi-thermal-re/`
  (Wi-Fi Hi5622V100 feasibility + the thermal correction that became W23),
  `docs/incoming/vendor-userspace/` (all-323-LuaQ decompile report and findings),
  `docs/incoming/loader-re/` (boot chain, hboot1tag, FIT/`hi_upgrade`, RSA recovery gate) and
  `docs/incoming/lsw-forwarding/cfe/` (read-only stock CFE dumps, flow model, final M2 verdict).
  No vendor binary/blob is included; per-unit identifiers are excluded/redacted; the userspace report
  reproduces only firmware-wide protocol constants (no per-device credentials) and the loader report
  contains vendor public-key material only.
- The **bench-verified install/recovery lessons** (`docs/INSTALL-RECOVERY-LESSONS.md`): the
  telnet-installer end-to-end procedure (pair-b only, **active-pair flashes refused** - guard
  `f188360`; env-`bootflag`/`selector` agreement; the **two-stage post-recovery pair rule**;
  read-backs +
  semantic UBI verify + selector last) and the lessons from the mixed-pair diagnosis (set the env
  `bootflag` together with the selector cell; our image is pair-b-only; the broker channel only works
  on a consistent vendor pair; recovery is physical RESET-hold + TFTP). Bench record only - not a
  general install or recovery guide.
- Our own kernel code (as patches): the 66 L0 patch files of the Linux 6.18 target stack
  (`001-060` + `062-067`), of which the **55 include patches form the release line** (including
  the **W22 native-forwarding patches 059** NAPT/flow-engine init and **060** PIE native
  exception-class delivery, and the **W23 thermal patches 066/067**) and the 11 bench-only SMP
  diagnostics are excluded
  (`upstream/series-6.18/release-line/`); the **26-patch upstream review form** (`001-026`:
  19 merge-intent patches plus the seven fail-closed data-path drafts `020`-`026`, marked
  do-not-merge; patch 0021 reordered MMIO-first to match the boot-tested DTS, form rerun clean;
  **W22/W23 are release-line only and not in this form**); the board DTS with the loader hand-off
  contract, the stock board_id=3 LED/keys nodes, the **conservative comment-only cleanup plus all
  five boot-tested deltas and the W23 thermal properties** (current release DTS 693 lines
  `3b8727f5...`; pre-W23 baseline image `6e9c54d0`) and the DTS-0001 companion entry
  (`886f3ad0...`, 694 lines - intentionally not regenerated for the release-line-only W23 delta);
  and the schematic OpenWrt target/base-files files. The release-line hashes for patches 054/056
  were refreshed after the `dev_dbg` quieting and the W22/W23 extensions (manifest sha256
  `2bb7413e...`). The retained
  [DTS cleanup record](upstream/series-6.18/07-dts-upstream-bindings.md) documents the boot
  regression of the superseded active cleanup, the boot-tested deltas, and the closed blocker
  list (zero remain).
- The image recipe's standard OpenWrt **squashfs + `rootfs_data` UBI layout**: the static
  read-only rootfs volume plus an empty dynamic overlay volume (`vol_size=1MiB`,
  `vol_flags=autoresize`) that the kernel's first read-write UBIFS mount formats.
- The five first-boot fixes found by the 2026-11-19 attended bring-up: built-in kernel
  command line, 4 KiB squashfs payload padding before ubinize, the XZ ARM-BCJ decoder config,
  the semantic UBI-volume read-back verifier, and the single-write selector recipe.
- The release-critical SMP fix (2026-11-21): the board-DTS **loader hand-off contract**
  (`/aliases/console` and `reserved-memory/flashinfo@80600000`, reg `0x80600000`+`0x4000`,
  `atag-offset = <0x1000>`), shipped as the explicit DTS-series entry DTS-0001 (companion to
  kernel patch 0018; see `upstream/series-6.18/06-dts-series-dependency.md`).
- The board-feature work (2026-11-21): gpio-keys-polled (reset/WPS) and six `oem:green:*`
  gpio-leds in the single-source DTS, the matching config additions (LEDs/input/watchdog
  sysfs), and the **base-DTB padding fix** - the stock loader's gate-word load faults on an
  unaligned FDT totalsize, so `Build/luofu-pad-dtb` (`target-skeleton/tools/pad-dtb.py`) pads
  the base DTB to 13,048 B and folds the padding into the totalsize (TRAILER-FORMAT
  section 11).

## What is deliberately **not** in this repository

- vendor firmware images, rootfs blobs or sysupgrade containers,
- vendor kernel modules (`.ko`/`.o`), TR6560 BSP objects, linker objects or build trees,
- the vendor Wi-Fi firmware blob and any extracted vendor DTB/DTBO bytes,
- NAND/rootfs/U-Boot dumps, calibration data or register dumps,
- per-unit identifiers (MAC addresses, serial numbers, PINs, efuse/`secret` values, UUIDs),
- credentials, keys, tokens or any live values from the bench unit,
- build artifacts and local evidence directories.

The tooling is written so that an owner of the unit can re-derive the local inputs themselves;
the repository never needs the vendor's binaries to be useful. Anything referenced in the docs
as a path under `build/`, `dumps/`, `firmware/`, `rootfs-*/` or `parent:` is
private lab evidence and is **not** published here.

## Provenance of the reverse-engineered code

The drivers, device tree and image recipe were produced by **documented reverse engineering**
of the vendor's binaries: disassembly of the vendor's GPL-declared kernel modules, captured
register/hardware behaviour, and the vendor device trees. They are **not** "clean-room" work,
and this repository does not claim they are.

- The vendor ships 58 kernel modules that declare `license=GPL` but publishes no source.
  The derived code is therefore released under **GPL-2.0-only**, with attribution to that
  provenance, so it stays compatible with the vendor's GPL obligations.
- **No vendor code is copied or redistributed here.** The patches contain our own expression
  of the interfaces, encoded from measured values and decoded structures. No vendor bytes
  (firmware, DTBs, object code) are embedded in the tools or documentation.
- The GPLv2 section 3 source request to the vendor was sent on 2026-10-01 and no reply is
  held; the record is [docs/GPL-REQUEST.md](docs/GPL-REQUEST.md). This is a provenance note,
  not a claim that the request has been answered.
- The Wi-Fi stack (Hi5622V100) is vendor-binary only (a closed cfg80211 full-MAC driver, not
  mac80211) and its firmware is closed. No open, mainline or OpenWrt-6.18 Wi-Fi driver exists;
  Wi-Fi is **declared unsupported on the 6.18 target** and only the vendor 5.10 kernel stack is
  Wi-Fi-capable. Thermal telemetry is implemented by the W23 release-line driver behind a
  default-off gate; the bench-validated 59000/63000 mC readings are a measurement, not a thermal
  policy or a cooling guarantee.

## License split

| Content | License | SPDX |
| --- | --- | --- |
| Documentation (`README.md`, `docs/`, `NOTICE.md`, `target-skeleton/README.md`, `target-skeleton/docs/`) | MIT — [LICENSE-MIT](LICENSE-MIT) | `MIT` |
| Tools/scripts (`tools/` bench installer, `target-skeleton/tools/`, `upstream/series-6.18/tools/`) | MIT — [LICENSE-MIT](LICENSE-MIT) | `MIT` (SPDX header in each file) |
| Kernel code: the target patch stack (001-058 + 062-065), DTS-0001, the bench-only probe patch 066, draft DTS/DTBO, OpenWrt target, image recipe and `base-files/` | GPL-2.0-only — [LICENSE-GPL-2.0](LICENSE-GPL-2.0) | `GPL-2.0-only` (SPDX header in each file) |

Notes:

- The MIT/GPL split follows the content, not the directory. New kernel source added by a
  patch carries its `GPL-2.0-only` SPDX header inside the patch hunks; the patch files
  themselves are kernel-code diffs and are GPL-2.0-only.
- In the source lab tree some of these tools carried `GPL-2.0-only` SPDX headers; they are
  the project's own code and are published here under MIT as documented above, which is
  compatible with their use in this repository. The kernel code license is unchanged.
- Copyright (c) 2026 ShibbityShwab, except where a file says otherwise.

## No vendor affiliation

Cudy, HiSilicon and other names are trademarks of their respective owners. This project is
independent research and is not affiliated with, endorsed by, or supported by Cudy or
HiSilicon.

## Safety, radio and legal

- **Three bench phases are recorded.** The 2026-11-19 phase booted a build of this tree (kernel
  patches `001`-`017`) to a userspace console - console only, no network, tmpfs overlay. The
  2026-11-21 canonical phase ran image `974e6ca6` (2 CPUs, wired LAN through the documented
  CPU-copy mirror workaround, SSH, persistent ubifs overlay, 15-minute soak with 0 failures,
  reboot persistence). The same-day board-feature phase ran images `7f270b8c` and
  **`7421bb7a` (known-good)** (six LEDs, `event0` gpio-keys-polled, `watchdog0` sysfs,
  dmesg spam removed; thermal later fixed by W23), then the automated stock-telnet install was verified
  end-to-end (inactive pair only, active pair untouched, selector verified, 2-CPU image booted).
  The intermediate host-only full-series rebuilds (`001`-`023` and `001`-`026`) were not
  flashed and not booted, and no install image is published; the image container keeps the
  `BOOT-VERIFIED RECIPE / NOT FLASHABLE-UNTIL-INSTALLED` marker. The bench installer in
  `tools/` is published for evidence, not as a general install/recovery guide - it needs the
  vendor stock firmware and the notebook's bench-link/recovery helpers. A recovery is physical
  (power-off + RESET through the counter + TFTP) and is not covered here.
- **The upstream submission package is a dry run.** It is documentation for the owner to review
  and send manually if they choose; it contains no transport and no Tested-by/Reviewed-by is
  claimed. Do not present target-image bench evidence as an upstream Test-by.
- **The multi-port probe patch is bench-only.** Image `a91ebcf0` was built for an attended
  experiment (built-in `luofu_pie.rxdiag=1` / `luofu_switch.mirror_src_mask=0x1e00` tokens);
  it is not a release artifact. The experiment was run on 2026-11-21 and was **negative** (the
  CPU-copy completions are field-for-field identical across jacks / carry no source-port id);
  multi-port LAN/WAN therefore requires the native L2/VLAN hardware bridge.
- **The legacy history-purge runbook is notebook-side and owner-only.** The prepared,
  dry-run-validated `PUBLISH-PURGE-RUNBOOK.md` (legacy repo: 795 commits, eleven binary blob
  paths including an accidental bytecode file) is **not published in this repository** and has
  **not been executed**; `PUBLISH-READINESS.md` item 1 stays unchecked until a purge runs and a
  fresh clone of the public remote verifies clean. No force-push or cache purge has been done.
  This curated repository is unaffected (fresh history, zero binary blobs).
- **W22 native forwarding is canonical, but its scope is limited.** The driver now initializes
  the PFE NAPT/flow engine (patch 059) and delivers the native exception class (patch 060), so
  eth2 works with no CPU-copy mirror (image `50023446`; M1a first proven with `5800c9ab`). The
  CPU-copy mirror patches 054-057 remain only as the documented fallback (`naptinit=0` + mirror
  tokens). Bench close-out: the **15-minute soak PASSed 900/900 0% loss** and **M1b-1 PASSed**
  (native per-port CPU delivery on all four jacks) and **LAN-to-LAN is proven on both tested pairs**
  (eth2<->eth0 and eth2<->eth1, software bridge, no hardware L2 offload required); the optional
  **WAN L3 is verified as well** (host DHCP server on eth3/WAN: lease 192.168.50.115/24, default
  route via 192.168.50.1, ICMP both directions; host ufw UDP 67/68 gotcha recorded) - **no bench
  items remain**. The fallback-image test is retired as untested-by-design (known limitation).
- **W23 thermal is a validated measurement, not a policy claim.** The driver implements the vendor
  hwver-3/v1 path behind a default-off module gate (`luofu_tvsensor.enable`); with the gate off the
  zone returns `ENODATA`. With it on, the bench measured 59000 mC (raw `0x25e`) idle and
  63000 mC under 2-CPU load, registers exact, no IRQ, no warnings (image `5aeca548...`). The canonical
  image ships the gate off; no trip/cooling policy is claimed.
- **The hardware flow-offload lane is closed (M2-A).** The read-only stock CFE/switch captures show
  that even true forwarded LAN->WAN NAT traffic leaves all NAPT DDR flow arenas and counters empty;
  the stock userspace never populates the CPU-visible flow cache, and the IFC action engine is
  write-only/undecoded. M2-A is not implemented; M2-B is documented feasibility only. The
  software-bridge/W22 path is the release path and needs no hardware L2/VLAN offload for the tested
  LAN forwarding.
- **The install/recovery record is bench evidence, not an instruction manual.** The published
  installer is fail-closed (pair-b only, env-`bootflag`/`selector` agreement enforced, read-backs,
  selector last) and is not a general install or recovery guide; recovery is physical RESET-hold
  + TFTP with a human present, and UART is read-only on this unit.
- **An active-DTS change must be boot-tested.** The superseded aggressive DTS cleanup (image
  `6f19c6d6`) passed every host check but did not boot (MTD partition registration stalled,
  U-Boot watchdog reset, stock fallback); it was reverted. The accepted conservative cleanup
  is comment-only and compiles to the hardware-verified DTB. Host checks are necessary but not
  sufficient.
- **UART on the bench unit is read-only** (the host→router serial path is physically dead).
  Do not write to a UART on a board whose wiring you have not verified.
- **Do not flash a WR3000 v1 / MediaTek image** to this board; it is the HiSilicon luofu v2
  design and the wrong image is not recoverable without a physical recovery session.
- **Radio regulation:** any experimentation with power tables, calibration values or
  `txpower` must remain inside the regulatory limits of the country of operation. The
  documentation notes where those limits live; it does not authorise exceeding them.
- **No warranty.** Host-validated engineering plus three bench phases on one unit, provided "as is".

## Publication policy

This work is intentionally public (owner decision, for portfolio/career purposes). It is
published as separate, curated repositories so that each contains one coherent, licensable
artifact set and no private lab material:

- **cudy-wr3000v2-openwrt** (this repository) — the host-validated OpenWrt/Linux port work.
- **[cudy-wr3000v2-cve](https://github.com/ShibbityShwab/cudy-wr3000v2-cve)** — sanitized
  security research (CVE write-ups, affected versions, disclosure status, responsible-use
  notes).
- **[cudy-wr3000v2](https://github.com/ShibbityShwab/cudy-wr3000v2)** — the research lab
  notebook (evidence, tools, analysis; no private unit data).

See [docs/PUBLISHING.md](docs/PUBLISHING.md) for the curation rules, the excluded material and
the verification commands.
