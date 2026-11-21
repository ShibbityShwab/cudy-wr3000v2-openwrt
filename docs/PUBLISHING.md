# Publishing notes for cudy-wr3000v2-openwrt

This repository is a **curated, fresh-history publication** of the host-validated OpenWrt/Linux
port work for the Cudy WR3000 v2.0 (HiSilicon Hi5671Y "luofu", board R116). This page records
what was taken from where, what was deliberately left out, how the licenses are split, how the
material was sanitized, and how to verify the publication claims.

## Source and snapshot pin

- Source tree: the research lab notebook's `opensource/` subtree
  ([cudy-wr3000v2](https://github.com/ShibbityShwab/cudy-wr3000v2) at its `opensource`
  submodule), **commit `7475fc5`** ("upstream: extend review-form series to 001-026 and
  revalidate", 2026-11-19; kernel-patch series `001`-`026` and the upstream review form for
  001-026, 26 patches validated). It adds the final `024`-`026` follow-ups (PIE RX
  completion/TX descriptor decode, gated LSW W4 egress/init stage, read-only bdinfo-MAC nvmem)
  on top of the previous curated snapshots at source commits `8bb7f2e` (2026-11-19: 23-patch
  review form, persistent `rootfs_data` overlay volume, connectivity drafts `022`/`023`),
  `12eb48c` (2026-11-19: first-boot bring-up machinery, series 001-021) and `9d5005c`
  (2026-11-18: 21-patch review form).
  The **fifth sync (2026-11-21)** moves the pin to the release-line consolidation:
  `opensource` submodule commit `a6b46a9` (notebook parent `a66a14f`), which adds the
  53-patch release line, the DTS-only loader hand-off SMP fix, DTS-0001, the canonical
  2-CPU image `974e6ca6` and the updated docs - see the fifth-sync section below.
  The **sixth sync (2026-11-21)** moves it again to the board-feature refresh:
  `opensource` submodule commit `f136cf3` (notebook parent `ab0d3cb`), which adds the
  stock board_id=3 LED/keys nodes, the base-DTB `pad-dtb` alignment fix, the W17/W19
  `dev_dbg` quieting, the refreshed DTS-0001 and the retained read-only feature-inventory
  and Wi-Fi recon reports - see the sixth-sync section below.
  The **seventh sync (2026-11-21)** moves it to the DTS/install follow-up:
  `opensource` submodule commit `d6db2e1` (notebook parent `0983229`), which adds the
  conservative comment-only board-DTS cleanup (active content byte-identical to the
  hardware-verified known-good DTB), the verified automated stock-telnet install path, the
  multi-port Ethernet plan, the DTS cleanup/regression record and the feature-inventory update
  - see the seventh-sync section below.
  The **eighth sync (2026-11-21)** moves it to the submission-package follow-up:
  `opensource` submodule commit `c931c74` (notebook parent `fa76c97`), which adds the
  **documentation-only upstream submission package** (`submission/`), the bench-only multi-port
  source-port probe patch 066 + prepared probe image `a91ebcf0`, and the final validation
  records - see the eighth-sync section below.
  The **ninth sync (2026-11-21)** records the **measured result of the multi-port source-port
  experiment: NEGATIVE** (`opensource` submodule commit `117ea55`, notebook parent
  `75a4d8c`) - CPU-copy completions carry no source-port identity, so multi-port LAN/WAN
  requires the native L2/VLAN hardware bridge - see the ninth-sync section below.
  A following documentation-only commit (**`baa9aa3`**, notebook parent `c8106dd`) adds the
  physical feature-check record (all six LEDs visually confirmed; RESET press captured;
  WPS pending) - see the tenth-sync note below.
  The **eleventh sync (2026-11-21)** moves it to the **TWD-adoption follow-up**: `opensource`
  submodule commit `95c4502` (notebook parent `371c1b1`) - the boot-tested TWD level-high
  delta adopted in the DTS, refreshed DTS-0001/release validation/submission artifacts (five
  remaining blockers), the retained upstream blocker-reduction drafts, and the notebook-side
  owner-only history-purge runbook (not published) - see the eleventh-sync section below.
  The **twelfth sync (2026-11-21)** moves it to the **final-delta adoption**: `opensource`
  submodule commit `691254f` (notebook parent `bd4ab3e`) - the MAC-nvmem removal, switch
  MMIO-first `reg`/`reg-names` and `cudy,wr3000-v2`-first compatible deltas were boot-tested
  on image `c3ef2a50` and adopted (DTS 681 lines `9d96ac31...`; DTS-0001 `c029fd44...`;
  DTB `a0af2899...` / pad `01b74561...`), the upstream artifacts/submission were refreshed
  (**two remaining blockers**), and the native-forwarding plan package (incl. the negative E0-a
  result) was retained - see the twelfth-sync section below.
  The **thirteenth sync (2026-11-21)** moves it to the **zero-blocker final state**: `opensource`
  submodule `5a6309c` (notebook parent `fb93ff1`; flashinfo adoption `123ca0a`; E0-b
  results doc `5a6309c`) - the last upstream blocker (flashinfo loader hand-off binding) was
  boot-tested on image `6e9c54d0` and adopted (`compatible = "hisilicon,luofu-flashinfo",
  "hsan,flashinfo_reserved"`), the in-series binding patch 0021 was reordered MMIO-first with a
  clean review-form rerun, all upstream artifacts/submission were refreshed (DTS 681 lines
  `381b2e8c...`; DTS-0001 `886f3ad0...`; DTB `62574b11...` / pad `8d79794e...`; release-line
  manifest sha256 `1e00b568...`; **ZERO remaining blockers**), the native-forwarding E0-a/E0-b
  results were retained, and the bench install/recovery lessons were added - see the
  thirteenth-sync section below.
  The **fourteenth sync (2026-11-21)** moves it to the **W22 release-integration state**:
  `opensource` submodule `5a6d29d` (notebook parent `8558465`) - the **W22 native
  forwarding is release-integrated**: patches **059** (PFE NAPT/flow-engine init, gate
  `luofu_switch.naptinit` default on) and **060** (PIE native exception-class delivery, retires
  `accepterr`) are now in L0/L1 (L0 **64** files 001-060 + 062-065, **L1 53** patches, manifest
  sha256 `619eb15a...`); the canonical cmdline uses `naptinit=1` with **no** mirror/accepterr/
  cpucopy tokens (mirror patches 054-057 retained only as the documented fallback); the W22
  canonical image is **`50023446`** and M1a was proven with `5800c9ab`. **W22 is release-line
  only - the L2 upstream review form/submission is unchanged (26 patches)**; **M1b
  (per-port/LAN-to-LAN), the fallback-image rebuild and the soak were pending bench steps at that
  point (closed in the fifteenth sync)**. The
  m1a/napt-init, w22, m1b, E0B docs were retained and the release-line validation logs refreshed;
  host paths in the validation logs were sanitized to `~` for this curated copy - see the
  fourteenth-sync section below.
  The **fifteenth sync (2026-11-22)** moves it to the **M1b bench close-out**: `opensource`
  submodule `fa36d9b` (notebook parent `210548b`) - **native per-port CPU delivery on all
  four jacks** (M1b-1) and **LAN-to-LAN forwarding proven in both directions on both tested LAN
  pairs** (M1b-3: eth2<->eth0 and eth2<->eth1, broadcast + learned unicast through the software
  bridge - **no hardware L2 offload required**), with a **15-minute soak PASS 900/900 0% loss**;
  the **fallback-image test is retired as untested-by-design** (source option `naptinit=0`
  remains, known limitation); the **WAN L3 path was then also verified** (host dnsmasq DHCP server
  on eth3/WAN: lease 192.168.50.115/24, default route via 192.168.50.1, ICMP both directions; host
  ufw UDP 67/68 gotcha recorded) - **no bench items remain**. The
  hardened installer (refuses active-pair flashes; `f188360`) and the two-stage post-recovery
  pair rule were synced into `tools/` and `docs/INSTALL-RECOVERY-LESSONS.md`. The release line/submission
  are unchanged (53 patches/L0 64, manifest `619eb15a...`; curated submission MANIFEST still
  102/102) - see the fifteenth-sync section below.
  The **sixteenth sync (2026-11-22)** moves it to the **W23 thermal / full-reversal state**:
  `opensource` submodule `a0aa6b1` (notebook parent `c0dbf70`) - **W23 thermal** patches
  **066** (tvsensor hwver-3/v1 driver, gated enable/trim, gate default 0) and **067** (binding 0x408
  window + vendor properties) are release-line **L0 66 / L1 55** (manifest sha256 `2bb7413e...`),
  bench-proven (gate off `ENODATA`; enable raw `0x25e` = 59000 mC idle, 63000 mC under load;
  registers exact; no IRQ; image `5aeca548...`). The release DTS gains the thermal properties -
  a **release-line-only delta: DTS-0001 is intentionally not regenerated**, so the validator reports
  the expected DTS-series difference while PASSing 55/55. The four **reversal lanes' text-only
  reports** were retained (`docs/incoming/wifi-thermal-re/`, `vendor-userspace/`, `loader-re/` and
  `lsw-forwarding/cfe/`) and the **CFE reversal closed M2-A** (the stock vendor never populates the DDR
  flow cache; M2-B is documentation only). The notebook's validation logs/sha256sums were stale in
  this sync; the curated copy **regenerated the release-line logs (55/55) and the sha256sums
  (93 entries)** against its own tree. See the sixteenth-sync section below.
- This repository was created fresh: `git init`, curated copy, new initial commit(s). **No git
  history was copied from the source repositories**, so no object that ever existed there
  (including the ten vendor `.o` files that were removed from the old repository's HEAD on
  2026-11-17) exists here.
- Curated copies may differ from the source tree only by: (a) added publication/provenance
  pages (`README.md`, `NOTICE.md`, `docs/PUBLISHING.md`, this index, licenses, `.gitignore`),
  (b) absolute host paths sanitized to `~` and the project SSH-key filename genericised,
  (c) tool SPDX headers changed to MIT per the license split in [`NOTICE.md`](../NOTICE.md),
  (d) one documentation copy under `docs/` whose relative links were adjusted,
  (e) in `upstream/series-6.18/`, the repo-layout adaptation for this repository: the series
  generator (`tools/gen-series.py`) locates `target-skeleton/` in either layout and its
  mapping table, the review-form README and the `validation/sha256sums.txt` comment name
  `target-skeleton/...` (in the notebook this tree is `opensource/target-skeleton/`).  The
  generated `series/` patches are byte-identical to the source tree and the validation logs
  are copied verbatim apart from that `sha256sums.txt` comment;
  (f) the second sync from source commit `12eb48c` (2026-11-19) brought the first-boot
      configuration/image/tools changes, the TARGET-DESIGN/SKELETON-SMOKE/DTS updates and one
      new MIT-licensed host tool (`target-skeleton/tools/ubi-volume-check.py`, SPDX header
      added and usage genericised for this repository);
  (g) the third sync from source commit `8bb7f2e` (2026-11-19) brings the final full-series
      state: the persistent `rootfs_data` overlay volume in the image recipe/tool, kernel
      patches `022`/`023` and the regenerated 23-patch review form, the port-notes overlay/net
      lane records (converted from incoming-only packages to durable integration records),
      the TARGET-DESIGN/LSW-SPEC/PIE-DATAPATH/SKELETON-SMOKE updates and the final host-only
      image facts; the same curation rules as the earlier syncs apply (host paths to `~`, MIT
      headers for tools, the `target-skeleton/` layout adaptation in the series
      generator/README/checksums, no incoming/lane-private material); and
  (h) short curated status notes at the top of `docs/SKELETON-SMOKE.md`, the review-form
      README and `target-skeleton/README.md` so snapshot-time statements are not read as
      current. The 2026-11-19 CPU-count correction the curated copy previously carried locally
      is now in the source tree itself (commit `4030e86`), so this sync has no such
      divergence;
  (i) the fourth sync from source commit `7475fc5` (2026-11-19) brings the final review-form
      state: kernel patches `024` (PIE RX completion + normal non-TSO TX descriptor decode and
      delivery), `025` (gated LSW W4 R1/R3/R5 egress/init write stage) and `026` (read-only
      bdinfo-MAC MTD nvmem source + guarded LAN/WAN board.d map), the corresponding board DTS
      `hisilicon,port`/nvmem wiring, `luofu-netdev.sh`, `test-mac-nvmem.sh`, the
      LSW-SPEC/PIE-DATAPATH/MISC-SOC-BLOCKS/TARGET-DESIGN/SKELETON-SMOKE updates, the
      `pie-decode`/`lsw-egress`/`mac-nvmem` port-note records (converted from incoming
      packages to durable integration records), and the regenerated 26-patch review form
      (cover letter, mapping, MAINTAINERS, rationale, validation logs and hashes). The same
      curation rules as the earlier syncs apply; the curated README additionally records the
      final host-only `001`-`026` image rebuild (6,205,742 B, sha256 `26dde6fe...`) from the
      lab notebook's status/ledger, which post-dates this source snapshot and is not part of
      its session log.

## What is included (and why)

| Content | Why it is published |
| --- | --- |
| `README.md` | showcase: hardware, honest status table, series summary, target/image and A/B path, safety/legal |
| `docs/` (16 engineering documents plus the index and this policy) | the design, RE specifications, the measured read-only silicon inventory and its procedure, GPL request provenance, the consolidated reversal report, the trailer-format doc including the base-DTB alignment section, the multi-port plan (incl. the prepared probe image), and the validation records through the 2026-11-21 board-feature/quiet-image, DTS/install and submission-package follow-up passes |
| `target-skeleton/` | the OpenWrt target, board DTS with the loader hand-off contract, **the stock board_id=3 LED/keys nodes and the conservative comment-only cleanup** (active content byte-identical to the known-good DTB), the 66 L0 patch files (001-060 + 062-067; the release line is the 55 include patches, including
W22 patches 059 NAPT/flow-engine init and 060 PIE native exception-class delivery plus W23 patches
066 tvsensor hwver-3/v1 driver and 067 binding 0x408 window/vendor properties), image recipe (squashfs + empty dynamic `rootfs_data` overlay volume) **including the `Build/luofu-pad-dtb` base-DTB alignment step**, base-files (MAC provisioning, guarded LAN/WAN map, boot-pair recorder, heartbeat), tools (incl. `pad-dtb.py`) and mocked host tests — the actual deliverable. It also carries the **retained read-only device reports** under `docs/incoming/` (feature inventory + its 2026-11-21 update, Wi-Fi recon; curated notes explain superseded findings and the install/multi-port follow-ups) |
| `upstream/series-6.18/` | the 26-patch review-form submission series (cover letter, per-patch commit messages, MAINTAINERS proposal, tree/order rationale, validation logs); patches `020`-`026` are carried as do-not-merge drafts. It now also carries the **release line** (`release-line/manifest.tsv`: **55 include** / 11 exclude, L0 66 files, manifest sha256 `2bb7413e...`; W22/W23 records in `05-release-line.md` sections 7 and `04-validation.md` sections 29-30), the **DTS-0001** DTS-series entry (`dts-series/`, sha256 `886f3ad0...`, **intentionally unchanged by W23** because the thermal DTS delta is release-line only; `06-dts-series-dependency.md`) and the `tools/check-release-line.sh` validator (which also exercises the pad-dtb step) with `validation/release-line/` raw logs (host paths sanitized to `~` in this curated copy), plus `07-dts-upstream-bindings.md` (the DTS cleanup/hardware-regression record and the closed blocker list) |
| `docs/incoming/upstream-blockers/` | **retained upstream review documents** - **ZERO remaining blockers**: the last (flashinfo loader hand-off binding) was boot-tested on image `6e9c54d0` and adopted; the retained files are maintainer-facing RFC/review material (driver/YAML items incl. the adopted in-series binding reorder, and the drafted reserved-memory binding). Text-only; not the release series, not applied; any new active delta needs its own hardware boot-test |
| `docs/incoming/lsw-forwarding/` | **retained native L2/VLAN forwarding lane**: implementation plan, E0-a/E0-b analyses + results (negative mirror-off run; read-only stock-vs-ours captures that found the IFC->NAPT unicast path), the reviewed **M1a probes and proof** (`m1a/napt-init/proof-image/RESULT.md`; image `5800c9ab`), the **W22 release-integration drafts** (`w22/`; now release-line patches 059/060, canonical image `50023446`) the **M1b plan + results** (`m1b/M1B-PLAN.md`, `m1b/M1B-RESULTS.md`: native per-port delivery on all four jacks; **LAN-to-LAN PASS both directions on eth2<->eth0 and eth2<->eth1** through the software bridge, no hardware L2 offload; **WAN L3 PASS** - host DHCP lease 192.168.50.115/24, default route, ICMP both ways) and the **full stock-CFE reversal** (`cfe/`: read-only dump request/collector, host decoders, flow model, stock/W22 validation and the **final M2 verdict - M2-A CLOSED, M2-B documentation only**), plus read-only capture/diff tools and a print-only write planner. The on-box probe scripts are gated (attended + recovery-armed); planning and bench records only - nothing was run by this repository; the host NIC MACs in the results were redacted to the documentation prefix |
| `docs/incoming/{wifi-thermal-re,vendor-userspace,loader-re}/` | **retained full-reversal lane reports** (text-only, each with a curated note): `wifi-thermal-re/` - Wi-Fi Hi5622V100 feasibility and the thermal correction that became W23; `vendor-userspace/` - all 323 LuaQ bytecode files decompiled (LuCI/RPC/auth, cmagent MQTT mesh, cmsd cloud, bdinfo, init chain, upgrade tooling + security-relevant findings); `loader-re/` - boot chain (esbc/U-Boot), `hboot1tag` header, vendor FIT/`hi_upgrade` container, RSA-2048/SHA-1 recovery gate (vendor public-key material only), `bootfip` handoff and stock verification paths. No vendor binary/blob is included; per-unit values and private keys are excluded; the userspace report reproduces only **firmware-wide protocol constants** required to understand the protocols; host paths/MACs were sanitized/redacted |
| `upstream/series-6.18/submission/` | the **documentation-only upstream submission package** (RFC form, dry run): package README/status/artifact checklist, one-page cover-email draft, explicit no-Tested-by policy and `MANIFEST.sha256`. Nothing has been sent; no transport/account/list subscription. It reflects the **ZERO-blocker** L2 state; **the package is unchanged by the W22/W23 release-line extensions** (059/060/066/067 are release-line only, and the L2 form stays W22/W23-free), so its documented artifact hashes remain the L2/W22-era ones (DTS `381b2e8c...`; DTS-0001 `886f3ad0...`; DTB `62574b11...` / pad `8d79794e...`) while this curated tree's release line is now L0 66 / L1 55, manifest `2bb7413e...`. The manifest is regenerated against this curated tree and verifies `sha256sum -c` (102/102) |
| `docs/incoming/multi-port-probe/` | retained **bench-only** multi-port source-port probe record: patch 066 (GPL-2.0-only kernel diff, not part of the release line) plus its README; the probe image `a91ebcf0` is documented in the multi-port plan. The experiment was run on 2026-11-21 and was **negative**; native L2/VLAN bridge required |
| `tools/` | the verified bench **stock-telnet installer** (`stock-telnet-install.sh` + `telnet-exec.py`) and its `README.md`. Fail-closed, **pair-b only**, **refuses active-pair flashes** (stock running from rootfsb / env `bootflag=b`; guard `f188360`) and env/cell disagreement; published for evidence/reproducibility, not as a general install/recovery guide. Read-only inspect default; `--apply` needs `--attended --recovery-armed`. MIT SPDX headers in this repository (the source GPL header was re-applied as MIT per the license split) |
| `docs/INSTALL-RECOVERY-LESSONS.md` | the **bench-verified install/recovery lessons** (telnet installer end-to-end PASS, pair-b-only rule, **active-pair flashes refused** - guard `f188360`, the **two-stage post-recovery pair rule**, env-`bootflag`/`selector` coupling, the mixed-pair diagnosis, physical recovery) - derived from the notebook's 2026-11-21/22 bench updates and its RUNBOOK. Bench-only record; explicitly **not** a general install or recovery guide |
| `LICENSE-MIT`, `LICENSE-GPL-2.0`, `NOTICE.md` | licenses and provenance |
| `upstream/series-6.18/validation/` | raw host-only validation evidence (apply logs, checkpatch, hashes) |

### The 2026-11-19 syncs: hardware result and final host-only rebuild

A second curated sync brought this repository to source commit `12eb48c` (2026-11-19):

| Path | Change |
| --- | --- |
| `target-skeleton/target/linux/hisilicon/luofu/config-6.18` | built-in command line (`CONFIG_CMDLINE` + `CONFIG_CMDLINE_FORCE`) and `CONFIG_XZ_DEC_ARM=y` |
| `target-skeleton/target/linux/hisilicon/image/luofu.mk` | `--pad-align 4096` for the squashfs payload before ubinize |
| `target-skeleton/tools/luofu-image.py` | `rootfs-ubi --pad-align` implementation |
| `target-skeleton/tools/ubi-volume-check.py` | **new** semantic UBI-volume read-back verifier (MIT SPDX header added for this repository) |
| `target-skeleton/dts/luofu-r116.dts` | command-line comment updated to the measured stock-loader behaviour |
| `docs/TARGET-DESIGN.md` | sections 5.5/5.6 updated: the first-install path executed on hardware and the boot-argument question closed |
| `docs/SKELETON-SMOKE.md` | 2026-11-19 attended hardware bring-up session added |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | milestone status, honest remaining gaps, snapshot pin |

That sync carries the repository's **only hardware result**: a 6.18.60 kernel + OpenWrt
rootfs build booted to a userspace console in an attended bench session on 2026-11-19, behind
an armed recovery door and with a read-only UART capture. The image running on the unit is the
debug build, built from patches `001`-`017`; the clean rebuild (sha256 `e893c388...`) was not
re-flashed, and there was still no network, no persistent overlay and no A/B sysupgrade run.
See `README.md`.

A third curated sync brought this repository to source commit `8bb7f2e` (2026-11-19), the
final full-series state:

| Path | Change |
| --- | --- |
| `target-skeleton/target/linux/hisilicon/image/luofu-ubinize.cfg` | second UBI volume `rootfs_data`: dynamic, empty, `vol_size=1MiB`, `vol_flags=autoresize` (the persistent overlay) |
| `target-skeleton/target/linux/hisilicon/image/luofu.mk` | two-volume rootfs UBI description, `LUOFU_ROOTFS_DATA_VOLUME_NAME` and a fail-closed `/etc/board.d` helper guard |
| `target-skeleton/tools/luofu-image.py` | v0.2-overlay: two-volume cfg parser/validator (flags, reserved PEBs, empty-overlay enforcement, `vol_size` cross-check, reserve-vs-slot budget) and the `BOOT-VERIFIED RECIPE / NOT FLASHABLE-UNTIL-INSTALLED` marker |
| `target-skeleton/target/linux/hisilicon/patches-6.18/022-...`, `023-...` | gated LSW qid-map write path (W3/W4/W5 behind `luofu_lsw.arm`/`qidmap`) and GEMAC netdev readiness |
| `target-skeleton/dts/luofu-r116.dts`, `.../luofu/config-6.18` | net-lane DTS node/port-number and config provenance updates |
| `target-skeleton/docs/port-notes/overlay/SUMMARY.md` | **new** durable lane record for the persistent overlay + full-series image rebuild |
| `target-skeleton/docs/port-notes/net/SUMMARY.md` | connectivity-lane record, converted from an incoming package to a durable integration record |
| `docs/TARGET-DESIGN.md`, `docs/LSW-SPEC.md`, `docs/PIE-DATAPATH.md`, `docs/SKELETON-SMOKE.md` | overlay design sections 5.1/5.3/5.4/5.5, gated write path, netdev readiness, afternoon rebuild + connectivity session |
| `upstream/series-6.18/` | regenerated 23-patch review form: `0022`/`0023` messages + patches, updated cover letter/rationale/validation, raw logs re-run (23/23 apply, 0 errors, 56 warnings, 46/46 hashes) |
| `target-skeleton/README.md`, `README.md`, `NOTICE.md`, `docs/README.md`, this page | status, final image facts, connectivity gate plan, snapshot pin |

The third sync carries the repository's **final host-side artifact**: the full-series `001`-`023`
sysupgrade image, **6,205,742 B**, sha256 `15dae772...`, with kernel slice `6c99aa3d...` and
rootfs UBI `81d04951...` carrying the static `squashfs` volume plus the empty dynamic
`rootfs_data` overlay volume. The container is marked
`BOOT-VERIFIED RECIPE / NOT FLASHABLE-UNTIL-INSTALLED`: the marker records the earlier
`001`-`017` userspace boot and states that **this exact rebuild was neither flashed nor
booted**. No network has ever run and no A/B sysupgrade has been executed. See `README.md`.

The intermediate source commit `12eb48c` had also added one Python bytecode cache
(`target-skeleton/tools/__pycache__/*.pyc`); the source tree dropped it again in `4030e86`,
this repository's `.gitignore` excludes build products and caches in any case, and the curated
tree contains no caches.

A fourth curated sync brought this repository to source commit `7475fc5` (2026-11-19), the
final review-form state:

| Path | Change |
| --- | --- |
| `target-skeleton/target/linux/hisilicon/patches-6.18/024-...`, `025-...`, `026-...` | **new** group-4 do-not-merge drafts: PIE RX completion + normal non-TSO TX descriptor decode/delivery (024), gated LSW W4 egress/init write stage (025), read-only bdinfo-MAC MTD nvmem + guarded LAN/WAN board.d map (026) |
| `target-skeleton/dts/luofu-r116.dts` | required `hisilicon,port` (8..12) on the five MAC nodes, read-only `bdinfo` partition with a `fixed-layout`/`mac-base` cell at `+0xde00`, `nvmem-cells` on gmac1-4 |
| `target-skeleton/target/linux/hisilicon/base-files/lib/functions/luofu-netdev.sh` | **new** guarded LAN/WAN interface map (activates only when all four GEMAC netdevs exist) |
| `target-skeleton/target/linux/hisilicon/base-files/etc/board.d/02_network` | calls the guarded map before the unchanged factory-MAC provisioning |
| `target-skeleton/tools/test-mac-nvmem.sh` | **new** host test for the nvmem wiring + interface map (82/82 assertions without a kernel tree, 96/96 with the compiled-DTS checks); SPDX changed to MIT per the license split |
| `target-skeleton/docs/port-notes/pie-decode`, `lsw-egress`, `mac-nvmem`/`SUMMARY.md` | **new** durable lane records (converted from incoming packages; absolute host paths sanitized to `~`) |
| `docs/PIE-DATAPATH.md`, `docs/LSW-SPEC.md`, `docs/MISC-SOC-BLOCKS.md`, `docs/TARGET-DESIGN.md`, `docs/SKELETON-SMOKE.md` | recovered v250 RX completion/TX descriptor tables and flows; W4 egress stage, EQM indirect command word, `port_bitmap` and the TX-egress split; kernel-side bdinfo-MAC nvmem plan (§1.4a); open question 5 kernel half; the 024/025/026 sessions |
| `target-skeleton/README.md`, `docs/README.md`, `README.md`, `NOTICE.md`, this page | status, group-4 gate plan and the final host-only `001`-`026` image facts |
| `upstream/series-6.18/` | regenerated 26-patch review form: `0024`-`0026` messages + patches, updated cover letter/mapping/MAINTAINERS/rationale/validation, raw logs re-run (26/26 apply with `patch(1)` and `git am`, 0 rejects, 0 checkpatch errors / 58 warnings, 52/52 hashes) |

The fourth sync also carries the repository's **final host-side artifact**: the full-series
`001`-`026` sysupgrade image, **6,205,742 B**, sha256
`26dde6fe14b3b3c9b9141efce019cd3e0d0993b41d09ea644e68d480ed420bb0`, with kernel slice
3,307,134 B carrying the shared `hisilicon,port` properties and a 2,883,584 B rootfs UBI
holding the static `squashfs` volume plus the empty dynamic `rootfs_data` overlay volume;
`check-container` PASS and host harnesses 144/144 (first-install), 100/100 (A/B install),
103/103 (factory-MAC provisioning) and 82/82 (MAC nvmem, without the compiled-DTS checks). It
supersedes the third sync's `15dae772...` image and the intermediate `aa642862...` build. The
container remains marked `BOOT-VERIFIED RECIPE / NOT FLASHABLE-UNTIL-INSTALLED`: **nothing has
been flashed or booted** since the `001`-`017` bring-up, and no network path, SMP release,
persistent overlay or A/B sysupgrade has ever run. The final image facts come from the lab
notebook's dated ledger/STATUS (they post-date the pinned `7475fc5` source snapshot), and the
rebuild evidence stays private lab evidence; this repository records the facts, not the logs.

## The fifth sync (2026-11-21): the 6.18 release line and the bench-verified 2-CPU baseline

Source pin: **`a6b46a9`**, the notebook's `opensource` submodule at the 6.18 release-line
consolidation (notebook parent `a66a14f`; release-line commits `c7ffeeb`,
`2052b7e`, `9e17d5c`, `5a1b5b3`, and the 2026-11-20 net/bench patches `027`-`058`). It
post-dates the fourth snapshot by two days of bench work. The curated copies are still
byte-identical to the source apart from the curation rules listed above, plus the
repository-layout adaptation of the new release-line checker.

| Path | Change |
| --- | --- |
| `target-skeleton/target/linux/hisilicon/patches-6.18/` | 36 new patch files: `027`-`058` (bench/network campaign, canonical config, boot-pair recorder, SMP diagnostics) and the renumbered SMP diagnostics `062`-`065` - the L0 stack is now **62 files, 001-058 + 062-065** |
| `target-skeleton/dts/luofu-r116.dts` | the release-critical **loader hand-off contract**: stock `/aliases/console` and `/reserved-memory/flashinfo@80600000` (`compatible = "hsan,flashinfo_reserved"`, `reg = <0x80600000 0x4000>`, `atag-offset = <0x1000>`) - the DTS-only SMP fix |
| `target-skeleton/target/linux/hisilicon/luofu/config-6.18` | canonical command line (`maxcpus=2 nr_cpus=2 additional_cpus=1`) and the canonical bench configuration |
| `target-skeleton/.../base-files/` | boot-pair recorder (`luofu-pair-record` plus rc.d links; fixes the vendor-slot reboot fallback) and a userspace heartbeat |
| `target-skeleton/RELEASE-NOTES.md` | **new**: the one-page 2026-11-21 release status (verified baseline, DTS-only SMP fix, canonical configuration, what works and what is not claimed) |
| `target-skeleton/README.md`, `target-skeleton/docs/port-notes/` | 2026-11-21 status block; new/updated lane records `smp-decode` (the final SMP diagnosis), `qm-decode`, `firstinstall`, `overlay`, `net` |
| `docs/` | `TARGET-SKELETON.md` added; TARGET-DESIGN / ROADMAP-OPENWRT / LSW-SPEC / PIE-DATAPATH / MISC-SOC-BLOCKS / SMP-RE / SKELETON-SMOKE / TRAILER-FORMAT updated - including SMP-RE sections 21-24 (the final root cause) and the W3-W20 bench record |
| `upstream/series-6.18/` | the review form revalidated for the 0018 DTS dependency (26/26 apply, checkpatch 0 errors / 58 warnings); **new release line**: `release-line/manifest.tsv` (62 patches: 51 include, 11 exclude), `INCLUDED.txt`, `EXCLUDED.txt`; **new docs** `05-release-line.md` and `06-dts-series-dependency.md`; **new DTS-series entry** `dts-series/0001-arm-dts-hisilicon-luofu-r116-loader-handoff.patch`; **new tools** `check-release-line.sh` (layout-adapted) and `gen-dts-series-patch.py`; refreshed `validation/` logs plus `validation/release-line/`; sha256sums regenerated - **89/89** entries |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | current status, the fifth-sync provenance and the updated publication claims |

Curation rules applied to this sync (the same split as before): absolute host paths sanitized
to `~`; the project SSH key is referred to generically; no incoming/lane-private staging
packages are copied; the host-only tools added or touched here (`check-release-line.sh`,
`gen-dts-series-patch.py`) carry the **MIT** SPDX header per the license split, while the
kernel patch series, DTS and `base-files/` stay GPL-2.0-only; the release-line checker locates
`target-skeleton/` in either the curated or the notebook layout, and its `sha256sums` comment
names this repository's paths; the validation logs are copied verbatim apart from those path
adaptations.

### What this sync changes about the repository's honest status

The previous snapshot said the only hardware result was the 2026-11-19 userspace boot of a
patches `001`-`017` build. That is now **history, not the current status**: a second attended
session (2026-11-20/21) brought up the wired LAN (documented CPU-copy mirror workaround), SSH
and the persistent overlay, and then solved SMP (DTS-only loader hand-off fix). The canonical
image **`974e6ca6`** is bench-verified with 2 CPUs, LAN, SSH, a ubifs overlay, a 15-minute soak
with 0 failures and reboot persistence. It is still **not** a flashable/public release: the
install path has never run on a device, Wi-Fi and native switch forwarding remain absent, and
nothing is upstream-reviewed. The earlier "only hardware result" wording in the sections above
is left in place as history.

### Checks run for this sync (2026-11-21)

- `python3 upstream/series-6.18/tools/gen-series.py --check` - **PASS** (26 patches, no drift);
- `(cd upstream/series-6.18 && sha256sum -c validation/sha256sums.txt)` - **89/89 OK**;
- `upstream/series-6.18/tools/check-release-line.sh <linux-6.18.60.tar.xz> <workdir>` -
  **PASS**: 51/51 include patches apply with `patch(1)` RC=0 (146 file events, 3 offset
  hunks, 0 fuzz, 0 rejects), strict `git apply` clean, the board DTS compiles to DTB
  12,296 B sha256 `50daf3d0...` with the loader hand-off contract, and DTS-0001 applies
  with its board DTS byte-identical to the target DTS;
- repository hygiene: no binary objects in the tree or history, no credentials/keys, no
  per-unit identifiers (the same scans as before).

## The sixth sync (2026-11-21): board features, base-DTB padding and the quiet image

Source pin: **`f136cf3`**, the notebook's `opensource/` submodule after the board-feature
pass (notebook parent `ab0d3cb`; commits `a8914d8` (read-only feature inventory),
`aff7e27` (LED/keys DTS, pad-dtb, watchdog sysfs) and `f136cf3` (release-line/DTS-0001
refresh, quiet image)). It post-dates the release-line consolidation by the same day's bench
work and is the current pin.

| Path | Change |
| --- | --- |
| `target-skeleton/dts/luofu-r116.dts` | stock **board_id=3** overlay nodes: gpio-keys-polled (reset = GPIO22, WPS = GPIO23, active-low, 20 ms, `KEY_RESTART`/`KEY_WPS_BUTTON`) and six `oem:green:*` gpio-leds (status=GPIO24, wan=25, lan=3, internet=2, wifi=0, wifi5g=1) |
| `target-skeleton/target/linux/hisilicon/luofu/config-6.18` | built-in cmdline now bakes the canonical module gates plus `oops=panic panic=0`; adds `CONFIG_DEVMEM`/`CONFIG_STRICT_DEVMEM=n` and `LEDS_GPIO`, `INPUT`/`INPUT_EVDEV`/`INPUT_KEYBOARD`, `KEYBOARD_GPIO_POLLED`, `WATCHDOG_SYSFS` (`INPUT_HISI_POWERKEY` off) |
| `target-skeleton/target/linux/hisilicon/image/luofu.mk` | new `Build/luofu-pad-dtb` step before `append-dtb` |
| `target-skeleton/tools/pad-dtb.py` | **new** MIT host tool: pads the compiled base DTB to an 8-byte FDT totalsize, folds the padding into the header and asserts `len(dtb) == totalsize` / `totalsize % 8 == 0`. Measured 13,041 B -> 13,048 B: the unaligned `bootfip` gate-word load data-aborted, reset the CPU and fell back to the stock pair before the fix (TRAILER-FORMAT.md section 11) |
| patches 054 / 056 | periodic W17/W19 logs quieted `dev_warn`/`dev_info` -> `dev_dbg` (release-line hashes refreshed) |
| `base-files/etc/init.d/heartbeat` | interval 5 s -> 60 s |
| `target-skeleton/docs/incoming/feature-inventory/{SUMMARY,REPORT}.md` | **new retained read-only reports**: the 2-CPU device feature matrix and gaps; the curated note records the later LED/keys/watchdog fixes, the thermal root cause and the withdrawn MAC-duplication concern |
| `target-skeleton/docs/incoming/wifi-recon/{SUMMARY,REPORT}.md` | **new retained host-only reports**: Hi5622V100 vendor-binary stack, no 6.18 driver, option C (unsupported) recommended, hybrid 5.10 as the only Wi-Fi-capable system |
| `target-skeleton/RELEASE-NOTES.md` | updated: board-feature baseline `7f270b8c`, quiet image `7421bb7a`, thermal unsupported, the pad-dtb requirement |
| `target-skeleton/README.md` | re-synced status page (curated note updated for the board-feature pass) |
| `docs/TRAILER-FORMAT.md` | section 11 (base-DTB 8-byte totalsize alignment) folded into this repository's canonical and `docs/` copies from the notebook's standalone TRAILER-FORMAT note |
| `upstream/series-6.18/` | **DTS-0001 regenerated** for the board nodes (sha256 `8ee4b8e71...`, 1,329-line board DTS); manifest 054/056 hashes refreshed (manifest sha256 `4da8b960...`, still **51 include / 11 exclude**); 00-cover-letter / 04-validation / 05-release-line / 06-dts-series-dependency / README updated; `check-release-line.sh` now exercises the pad-dtb step; validation logs and `sha256sums.txt` refreshed (**89 entries**) |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | current status, sixth-sync provenance, retained reports, thermal/Wi-Fi/MAC statements |

Curation rules applied to this sync: absolute host paths sanitized to `~`; the host-only
`pad-dtb.py` carries the MIT SPDX header per the license split (the DTS/config/image/base-files
content stays GPL-2.0-only); no vendor binaries, firmware blobs, credentials or secrets are
added; the retained reports are text-only and their per-unit MAC placeholder was redacted to
the documentation prefix `02:00:00:xx:xx:xx` (the real unit OUI is removed); the two reports are
a deliberate, documented exception to the "no incoming/staging material" rule (curated notes in
their `SUMMARY.md` files mark superseded rows). The DTS-0001 hash, release-line manifest hash and
`sha256sums.txt` match the source notebook.

### What this sync changes about the repository's honest status

The previous snapshot recorded two bench sessions and host-only board features. Now the
stock board_id=3 features are **verified on hardware** (image `7f270b8c`: six writable LEDs,
`event0` gpio-keys-polled, `watchdog0` sysfs; image `7421bb7a`: same plus the periodic dmesg
spam removed), the base-DTB alignment bug is found and guarded, and **thermal** and **Wi-Fi** are
recorded as unsupported on this board/6.18 target (with the reasons in the retained reports).
The earlier "duplicate MAC" concern is **withdrawn**: LAN ports share the vendor base MAC and
WAN = base+1 by design. Still **not** a release: the install path has never run on a device,
native switch forwarding is a separate project, and nothing is upstream-reviewed.

### Checks run for this sync (2026-11-21)

- `python3 upstream/series-6.18/tools/gen-series.py --check` - **PASS** (26 review-form patches, no drift);
- `(cd upstream/series-6.18 && sha256sum -c validation/sha256sums.txt)` - **89/89 OK**;
- `upstream/series-6.18/tools/check-release-line.sh <linux-6.18.60.tar.xz> <workdir>` -
  **PASS**: 51/51 include patches apply with `patch(1)` RC=0 (146 file events, 3 offset hunks,
  0 fuzz, 0 rejects), strict `git apply` clean, the board DTS compiles to DTB 13,041 B
  sha256 `49fe5c47...` with the loader hand-off contract, the unaligned totalsize triggers
  `pad-dtb.py` on a copy (13,048 B, contract preserved), and DTS-0001 applies with its board
  DTS byte-identical to the target DTS;
- mocked host tests: first-install **94/94**, factory-MAC **103/103**; the `test-mac-nvmem.sh`
  harness reports **64/82** - its 18 failures are the obsolete raw-DTS nvmem-wiring assertions
  for the cells removed by the adopted final DTS (6.18 MAC provisioning is the userspace/vendor
  path, boot-tested on image c3ef2a50); that follow-up landed in the thirteenth sync - the test
  was rewritten for the adopted userspace MAC path and passes 77/77;
- `pad-dtb.py` guard smoke test on a copy of the compiled DTB (pads, folds totalsize, refuses a
  non-FDT / size-mismatch input);
- repository hygiene: no binary objects in the tree or history, no credentials/keys, no
  per-unit identifiers, no host paths; link checks clean; working tree clean.

## The seventh sync (2026-11-21): conservative DTS cleanup, verified install path and the regression record

Source pin: **`d6db2e1`**, the notebook's `opensource/` submodule after the DTS/install
follow-up (notebook parent `0983229`; commits `77dff89`, `ba3b3e8`,
`ddeaa63`, `538377c`, `7dcb745`, `7ae18f2`, `8e73c0f`, `d6db2e1`). It
post-dates the board-feature sync by the same day's bench work and is the current pin.

| Path | Change |
| --- | --- |
| `target-skeleton/dts/luofu-r116.dts` | **conservative comment-only cleanup**: 1,329 -> **691 lines**; every active node name, unit address, property order/value, `reg` order, status, label, phandle, child name and alias unchanged; the compiled DTB is the **byte-identical known-good DTB** (13,041 B sha256 `49fe5c47...`; padded by `Build/luofu-pad-dtb` to 13,048 B sha256 `402e4f71...`) |
| `upstream/series-6.18/dts-series/` | DTS-0001 regenerated from the conservative single source: **sha256 `072d0b8b...`**, 704 lines, board DTS byte-identical to the target DTS |
| `upstream/series-6.18/{00,04,05,06,07}*.md`, `README.md` | the DTS cleanup record: `04-validation.md` sections 22 (superseded active cleanup, with the regression warning) and 23 (conservative re-validation), `05-release-line.md` updated (three verified baselines, DTB/pad hashes, 07 reference), `06-dts-series-dependency.md` updated (DTS-0001 hash/lines, regression refs), **new `07-dts-upstream-bindings.md`** (hardware regression, conservative cleanup, optional hardware-tested deltas, manual binding review, remaining blockers), `README.md` updated; `validation/git-log.txt` refreshed |
| `target-skeleton/RELEASE-NOTES.md` | install-path status (manual repeats + the stock-telnet tool), the **active-DTS hardware-regression record**, the multi-port status and the known-good baseline/byte-identical rebuild facts |
| `target-skeleton/docs/incoming/feature-inventory/UPDATE-2026-11-21.md` | **new retained update**: matrix corrections (LEDs/keys/watchdog fixed, thermal root-caused, MAC concern withdrawn), the install-path finding and the verified automated stock-telnet follow-up, and the multi-port follow-up |
| `docs/MULTI-PORT-PLAN.md` | **new**: multi-port Ethernet limit (only eth2 works; CPU-copy completions report port 0/no source id; the far-right jack is a LAN port), the attended source-port experiment and the decision gate |
| `tools/` | **new published bench tooling**: `stock-telnet-install.sh` (fail-closed, inactive-pair only, verified end-to-end) + `telnet-exec.py` + `README.md`. Staging path sanitized to `$HOME/staging-fi`; MIT SPDX per the project-tool split |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | known-good baseline (`7421bb7a`), verified install path, the DTS regression record, the multi-port limit and the updated layout/license/scope text |

Curation rules applied to this sync: host paths sanitized to `~` (the installer's staging
path became `$HOME/staging-fi`); the two published bench tools carry the MIT SPDX header per
the license split while the DTS/patch/base-files content stays GPL-2.0-only; no vendor
binaries, firmware blobs, credentials, keys or per-unit identifiers are added; the retained
feature-inventory update is text-only and reuses the redacted documentation MAC prefix; the
notebook's bench helpers (`bench-link.sh`/`recovery-card.sh`) and the image build are
**not** published (the installer refuses without their preflight; documented in
`tools/README.md`). DTS-0001 and the release-line hashes match the source notebook.

### What this sync changes about the repository's honest status

- The **known-good hardware baseline is image `7421bb7a`** (sha256
  `7421bb7ace41e2e03613a0314874fabfcd16aeef60dbdd713ebc6c2b735cd4b3`); the conservative
  comment-only DTS rebuild reproduces it **byte-for-byte**, so the devicetree semantics are the
  hardware-verified ones.
- The **install path is verified end-to-end** with the published stock-telnet installer: from
  the vendor stock firmware, only the inactive pair is written, the active pair is verified
  unchanged, the selector is verified and our 2-CPU image boots. No install image is published
  and no recovery procedure is included.
- The **superseded aggressive DTS cleanup (image `6f19c6d6`) is documented as a boot
  regression**: it passed every host check but MTD partition registration stalled and the
  U-Boot watchdog reset the unit (stock fallback). The lesson is recorded: host checks are
  necessary but not sufficient; every active-DTS change must be boot-tested.
- **Multi-port Ethernet is explicitly limited** today: only eth2 works through the CPU-copy
  mirror; the CPU-copy completion reports port 0 with no confirmed source-port identifier, so
  multi-port needs the attended source-port experiment or the native L2/VLAN bridge. The plan
  and decision gate are published.
- Still **not** a release: `platform_do_upgrade` has never run on a device, per-slot A/B
  trailer handling and the loader env re-stamp remain open, Wi-Fi and thermal are unsupported,
  and nothing is upstream-reviewed.

### Checks run for this sync (2026-11-21)

- `python3 upstream/series-6.18/tools/gen-series.py --check` - **PASS** (26 review-form patches, no drift);
- `(cd upstream/series-6.18 && sha256sum -c validation/sha256sums.txt)` - **89/89 OK**;
- `upstream/series-6.18/tools/check-release-line.sh <linux-6.18.60.tar.xz> <workdir>` -
  **PASS**: 51/51 include patches with `patch(1)` RC=0 (146 file events, 3 offset hunks, 0 fuzz,
  0 rejects), strict `git apply` clean, the conservative board DTS compiles to DTB **13,041 B
  sha256 `49fe5c47...`** with the loader hand-off contract, the unaligned totalsize triggers
  `pad-dtb.py` on a copy (**13,048 B sha256 `402e4f71...`**, contract preserved), and
  DTS-0001 (sha256 `072d0b8b...`) applies with its board DTS byte-identical to the target DTS;
- mocked host tests: first-install **94/94**, factory-MAC **103/103**, MAC-nvmem **82/82**;
- new tools: `bash -n` and `py_compile` pass; `stock-telnet-install.sh` with no image exits
  non-zero ("--image is required") and refuses `--apply` without the attended/recovery flags;
- repository hygiene: no binary objects in the tree or history, no credentials/keys, no per-unit
  identifiers, no host paths; link checks clean; working tree clean.

## The eighth sync (2026-11-21): documentation-only submission package and the prepared multi-port probe

Source pin: **`c931c74`**, the notebook's `opensource/` submodule after the submission-package
follow-up (notebook parent `fa76c97`; commits `4640631` - multi-port source-port probe
patch + prepared experiment image - and `c931c74` - documentation-only upstream submission
package + final validation records). It is the current pin.

| Path | Change |
| --- | --- |
| `docs/MULTI-PORT-PLAN.md` | updated with the **prepared experiment image `a91ebcf0`** (save copy sha256 `a91ebcf04892ac9d5128c6ae5144eb9d6e09674b98938aac0aa8af289b3bc653`): the known-good `7421bb7a` userspace/kernel plus the source-mask probe patch and built-in probe tokens `luofu_pie.rxdiag=1 luofu_switch.mirror_src_mask=0x1e00`; run plan and restore step included. Bench-only. The experiment was subsequently **run and was negative** (see the ninth sync): the CPU-copy completions carry no source-port identity |
| `docs/incoming/multi-port-probe/` | **new retained bench-only record**: `066-net-lsw-mirror-src-mask.patch` (adds the `luofu_switch.mirror_src_mask` module parameter, default `0x800`; GPL-2.0-only kernel diff) plus a curated README. Not part of the release line, review form or submission package |
| `upstream/series-6.18/submission/` | **new documentation-only upstream submission package**: `README.md` (status, artifact checklist, reproduction commands, six merge-intent blockers, out-of-scope list), `cover-email-draft.md` (one-page v3 RFC draft, **not sent**), `TESTED-BY-POLICY.md` (no upstream Tested-by/Reviewed-by; target-image bench evidence only) and `MANIFEST.sha256` (102 entries, regenerated against this curated tree; `sha256sum -c` passes 102/102) |
| `upstream/series-6.18/{04-validation,05-release-line,07-dts-upstream-bindings,README}.md`, `validation/git-log.txt` | final records: `04-validation.md` section 24 (submission-package validation run: release line 51/51, DTB 13,041 B `49fe5c47...`, pad 13,048 B `402e4f71...`, review form 26/26, checkpatch 0/58, hash checks 89/89), conservative-final references (`7ae18f2`), the six upstream blockers, and the README pointer to the submission package; the review-form git log was regenerated |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | submission package, prepared multi-port probe, manifest-regeneration note and the updated documentation index |

Curation rules applied to this sync: host paths sanitized to `~` (none were new); no vendor
binaries, firmware blobs, credentials, keys or per-unit identifiers; the submission package's
`MANIFEST.sha256` was **regenerated against this curated tree** (8 entries differ from the
notebook package because of curation: review-form README curated note, path-adapted
`01-commit-messages.md`, MIT SPDX headers on the host tools) and its README carries a curated
note explaining this - `sha256sum -c MANIFEST.sha256` passes 102/102 from inside the package;
the bench-only probe patch 066 is kept verbatim with a curated README and is not part of the
release line or upstream series; the package contains no email transport, account, list
subscription, secret or Tested-by claim.

### What this sync adds to the honest status

- The upstream path now has a **reviewable dry-run package**, but **nothing has been submitted**
  and no third-party review/Tested-by exists; the six merge-intent blockers are recorded in the
  package and in `07-dts-upstream-bindings.md`.
- The multi-port work has a **prepared experiment** (image `a91ebcf0` + patch 066); it was
  subsequently **run and was negative** (no source-port identity in the CPU-copy completions) -
  see the ninth sync. No multi-port claim is made; the native L2/VLAN bridge is the required
  path.
- Everything else (known-good `7421bb7a` baseline, verified install path, conservative DTS,
  thermal/Wi-Fi non-support, single-jack LAN workaround) is unchanged from the seventh sync.

### Checks run for this sync (2026-11-21)

- `python3 upstream/series-6.18/tools/gen-series.py --check` - **PASS** (26 review-form patches, no drift);
- `(cd upstream/series-6.18 && sha256sum -c validation/sha256sums.txt)` - **89/89 OK**;
- `upstream/series-6.18/tools/check-release-line.sh <linux-6.18.60.tar.xz> <home-workdir>` -
  **PASS**: 51/51 include patches with `patch(1)` RC=0 (146 file events, 3 offset hunks, 0 fuzz,
  0 rejects), strict `git apply` clean, DTB 13,041 B sha256 `49fe5c47...`, pad-dtb exercised
  to 13,048 B sha256 `402e4f71...` with the contract preserved, DTS-0001 (`072d0b8b...`)
  applies with its board DTS byte-identical to the target DTS;
- `(cd upstream/series-6.18/submission && sha256sum -c MANIFEST.sha256)` - **102/102 OK**;
- mocked host tests: first-install **94/94**, factory-MAC **103/103**, MAC-nvmem **82/82**;
- bench tools: `bash -n` / `py_compile` pass and the fail-closed `--apply` gates are intact;
- repository hygiene: no binary objects in the tree or history, no credentials/keys, no per-unit
  identifiers, no host paths; link checks clean; working tree clean.

## The ninth sync (2026-11-21): the multi-port source-port experiment result (negative)

Source pin: **`117ea55`** (notebook parent `75a4d8c`), the commit that records the
multi-port source-port experiment result. The only changes are two documentation files; no code,
DTS, series, tooling or manifest entries change.

| Path | Change |
| --- | --- |
| `docs/MULTI-PORT-PLAN.md` | **new section "Measured result of the source-port experiment"**: probe image `a91ebcf0` was installed (active stock pair untouched, selector `0x11` verified), the far-right LAN jack was exercised with the extended mirror mask (ports 9-12), and the captured descriptors are **field-for-field identical** to the eth2 baseline - `port=0`, `vport=0`, only descriptor words 0/1 populated, no source-port field. The mirror mask does cover the other jacks, but the CPU cannot tell them apart. Conclusion: CPU-copy multi-port is **not feasible**; the native L2/VLAN hardware bridge (LSW-SPEC) is required; do not fake port identity by MAC heuristics. The board was restored to known-good `7421bb7a` |
| `target-skeleton/RELEASE-NOTES.md` | **new section "Multi-port source-port experiment: negative"**: the single-port CPU-copy bench workaround stands; multi-port LAN/WAN requires the native L2/VLAN bridge (separate project) |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | the multi-port status is updated from prepared/not-run to the measured **negative** result and the native-bridge conclusion |

### What this sync changes about the repository's honest status

The multi-port question is now **closed for the CPU-copy path**: the experiment was run on the
unit and the CPU-copy completions carry no source-port/vport identifier (identical descriptors
across jacks), so the CPU cannot distinguish LAN jacks. The repository therefore records
multi-port LAN/WAN as requiring the **native L2/VLAN hardware bridge** (separate project,
`docs/LSW-SPEC.md`), not the single-port bench workaround; the verified bench topology remains
host on the eth2 jack. No code, image or DTS change is implied by this sync.

### Checks run for this sync (2026-11-21)

- documentation-only sync: no code/DTS/series/tooling change, so the release-line validation,
  `sha256sum -c validation/sha256sums.txt` (89/89) and the submission manifest (102/102) are
  unchanged from the eighth sync and were re-verified;
- `python3 upstream/series-6.18/tools/gen-series.py --check` - **PASS** (26 patches, no drift);
- link checks clean (only the documented notebook-only links unresolved); hygiene scans clean
  (no binaries/secrets/per-unit identifiers/host paths); the pushed-remote fresh clone verified.

## The tenth sync (2026-11-21): physical feature checks

Documentation-only commit **`baa9aa3`** (notebook parent `c8106dd`) adds a "Physical feature
checks" section to `target-skeleton/RELEASE-NOTES.md`: the user visually confirmed all six
`oem:green:*` LEDs lit when driven to brightness 1 (then set back to off), and a RESET press was
captured on `/dev/input/event0` as EV_KEY `KEY_RESTART` (0x198) press+release. The WPS
`KEY_WPS_BUTTON` (0x211) press is still pending; the physical LED/button status is therefore
partially closed ([V] LEDs + RESET, [U] WPS). No code, DTS, series, tooling or manifest entries
change; the release-line validation (51/51), 89/89 validation hashes and 102/102 submission
manifest are unchanged and were re-verified. The README board-feature rows were updated to
record the physical result.

## The eleventh sync (2026-11-21): TWD adoption, refreshed upstream artifacts and the blocker drafts

Source pin: **`95c4502`**, the notebook's `opensource/` submodule after the TWD-adoption follow-up
(notebook parent `371c1b1`; commits: TWD level-high adoption, upstream artifact refresh, retained
blocker-reduction drafts, publish runbook + hygiene re-check). It is the current pin.

| Path | Change |
| --- | --- |
| `target-skeleton/dts/luofu-r116.dts` | **boot-tested TWD level-high delta**: local-timer interrupts now `<GIC_PPI 13 (GIC_CPU_MASK_SIMPLE(2) | IRQ_TYPE_LEVEL_HIGH)>` (0x304, up from the measured vendor `<1 13 0x301>`), with `arm-gic.h`/`irq.h` includes and a comment recording the measured read-only GICD_ICFGR1 `0b11` value; DTS now **700 lines** sha256 `13427d8e...` |
| `target-skeleton/RELEASE-NOTES.md` | buttons fully verified (RESET and WPS both captured on `event0`; LEDs visually confirmed) and the TWD-timer measured/boot-tested record (blocker 6 closed; image `f6685b80`) |
| `upstream/series-6.18/` | **DTS-0001 regenerated** (sha256 `e9c9ed58...`, 713 lines); current DTB **`4fde76df...`**, padded **`4b50de73...`** (13,041 -> 13,048 B); release-line validator PASS; `00/04/05/06/07/README` refreshed (blocker list now **five**, TWD closed with the boot-test evidence; `04-validation` adds the TWD-acceptance/pad records, `07` records the adoption and hardware evidence); `validation/release-line/summary.txt` and `validation/sha256sums.txt` refreshed |
| `upstream/series-6.18/submission/` | package README / TESTED-BY-POLICY / cover-email draft updated to the TWD adoption, **five remaining blockers** and current artifact hashes; `MANIFEST.sha256` regenerated against this curated tree and verified **102/102** |
| `docs/incoming/upstream-blockers/` | **new retained blocker-reduction drafts** (16 text/diff files): one package per remaining blocker (flashinfo binding, 6.18 MAC provisioning, switch MMIO-first reorder, compatible ordering/OpenWrt metadata, driver/YAML review) plus the closed TWD record. Documentation + patch drafts only, not applied, not the release series; each active delta needs its own boot-test |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | TWD adoption, five blockers, TWD-purpose baseline `f6685b80`, buttons fully verified, retained blocker drafts and the notebook-side purge-runbook pointer/status |
| **not copied (publication decision)** | the **owner-only legacy history-purge runbook** (`PUBLISH-PURGE-RUNBOOK.md`, 821 lines) and the `PUBLISH-PREP.md`/`PUBLISH-READINESS.md` updates stay **notebook-side**: they describe destructive operations on the legacy repository (795-commit rewrite, eleven blob paths incl. an accidental `fip-slice` pyc, force-with-lease push, branch rewrite/delete, cache purge) that are owner-only and not executed. This repository publishes only the pointer/status; `PUBLISH-READINESS.md` item 1 remains unchecked |

Curation rules applied to this sync: host paths sanitized to `~` (none were new); no vendor binaries,
firmware blobs, credentials, keys or per-unit identifiers; the retained blocker drafts are
text-only and contain no secrets/MACs/host paths; the submission `MANIFEST.sha256` was
regenerated against this curated tree (7 entries changed due to curation) and verifies
`sha256sum -c` 102/102. The notebook-side hygiene fix (host paths -> `~`, per-unit MACs redacted
in tracked text) was re-verified against this repository: 250 tracked files, zero binary blobs
in tree/history, no host paths and no real MACs.

### What this sync changes about the repository's honest status

- **Upstream blocker 6 (TWD timer interrupt flags) is closed** by measurement + boot-test: the
  GIC-400 PPI configuration is read-only/SoC-fixed (measured GICD_ICFGR1 PPI13 field `0b11`), so
  the standard `GIC_PPI 13 (GIC_CPU_MASK_SIMPLE(2) | IRQ_TYPE_LEVEL_HIGH)` encoding was adopted and
  boot-tested PASS on image `f6685b80` (`/proc/interrupts` `GIC-0 29 Level twd`, both CPUs
  ~100 Hz, ping 20/20, no errors). **Five upstream blockers remain**, each with a retained
  draft and a documented hardware-dependency (three active DTS deltas need boot-tests).
- **Physical input/status is now fully verified**: all six `oem:green:*` LEDs were seen lit and both
  RESET (`KEY_RESTART` 0x198) and WPS (`KEY_WPS_BUTTON` 0x211) presses were captured on `event0`.
- The current **DTS-purpose hardware baseline is `f6685b80`** (TWD level-high); `7421bb7a` remains
  the previous verified baseline. The install path, multi-port negative result, thermal/Wi-Fi
  non-support and all earlier caveats are unchanged.
- **History-purge item remains OPEN**: the runbook is prepared and dry-run validated (795
  commits preserved; all eleven old blob ids unreachable/absent after reflog+gc in throwaway
  clones; both branch options, force-with-lease and a fresh-clone gate simulated) but **not
  executed** - no push, branch operation or cache purge. The legacy repo is still public and
  unarchived; `PUBLISH-READINESS.md` item 1 stays unchecked. The curated repositories are
  unaffected (fresh histories, zero binary blobs).

### Checks run for this sync (2026-11-21, /home workdirs)

- `tools/check-release-line.sh <linux-6.18.60.tar.xz> /home/.../tmp-release-line-check` -
  **PASS**: 51/51 include patches with `patch(1)` RC=0 (146 file events, 3 offset hunks, 0 fuzz,
  0 rejects), strict `git apply` clean, DTB **13,041 B sha256 `4fde76df...`**, unaligned totalsize
  detected and `pad-dtb.py` pads to **13,048 B sha256 `4b50de73...`** with the loader hand-off
  contract preserved; DTS-0001 (**`e9c9ed58...`**) applies and its board DTS is byte-identical to
  the target DTS;
- `python3 upstream/series-6.18/tools/gen-series.py --check` - **PASS** (26 review-form patches, no drift);
- `(cd upstream/series-6.18 && sha256sum -c validation/sha256sums.txt)` - **89/89 OK**;
- `(cd upstream/series-6.18/submission && sha256sum -c MANIFEST.sha256)` - **102/102 OK**;
- mocked host tests: first-install **94/94**, factory-MAC **103/103**, MAC-nvmem **82/82**;
- link checks clean (only the documented notebook-only links unresolved); repository hygiene:
  zero binary objects in tree/history, no credentials/keys, no per-unit identifiers, no host
  paths; fresh clone of the pushed remote verified.

## The twelfth sync (2026-11-21): final devicetree-delta adoption, two remaining blockers and the E0-a result

Source pin: **`691254f`** (final boot-tested-delta adoption) plus **`a98d8d7`** (E0-a result appendix), the notebook's `opensource` submodule after the final boot-tested-delta
adoption (notebook parents `bd4ab3e`..`c957794`; commits: native-forwarding plan package, final deltas
adopted after the c3ef2a50 boot-test, upstream artifacts regenerated). It is the current pin.

| Path | Change |
| --- | --- |
| `target-skeleton/dts/luofu-r116.dts` | **final boot-tested deltas adopted**: MAC-nvmem cells removed (userspace/vendor MAC provisioning), switch `reg`/`reg-names` reordered MMIO-first (15 MMIO windows then the two DDR regions), root compatible now starts `cudy,wr3000-v2`, on top of the conservative cleanup + TWD level-high; DTS **681 lines** sha256 `9d96ac31...` |
| `target-skeleton/target/linux/hisilicon/image/luofu.mk` | OpenWrt `SUPPORTED_DEVICES += cudy,wr3000-v2` added |
| `upstream/series-6.18/` | **DTS-0001 regenerated** (sha256 `c029fd44...`, 694 lines); DTB **12,650 B sha256 `a0af2899...`**, padded **12,656 B sha256 `01b74561...`**; release-line validator PASS; 00/04/05/06/07/README refreshed: blockers 3/4/5 closed by the **c3ef2a50** boot-test (2 CPUs, `GIC-0 29 Level twd`, `board_name=cudy,wr3000-v2`, MACs ...:73/...:74, br-lan up, ping 15/15), **two blockers remain** (draft drivers/YAMLs incl. the in-series binding reorder, flashinfo binding), baselines now **c3ef2a50 current / f6685b80 previous / 7421bb7a original**; `validation/release-line/pad-dtb.log`, `summary.txt` and `sha256sums.txt` refreshed |
| `upstream/series-6.18/submission/` | package README / TESTED-BY-POLICY / cover-email draft updated to the final-delta adoption and **two remaining blockers**; `MANIFEST.sha256` regenerated against this curated tree and verified **102/102** |
| `docs/incoming/upstream-blockers/` | updated to the adopted state: the three active-DTS blockers are closed by the c3ef2a50 boot-test and only the two remaining drafts stay open; text-only, not applied |
| `docs/incoming/lsw-forwarding/` | **new retained native L2/VLAN forwarding plan**: implementation plan (38 KB), minimal-experiment record (incl. the negative **E0-a** result), unknown/read list, a device read-only capture script, a host read-only diff script and a host write-*planner* that defaults to print-only and executes only with explicit attended/recovery flags. Planning/instrumentation only; the host NIC MAC was redacted; nothing was executed as part of this repository |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | final deltas, two remaining blockers, new baselines/hashes, E0-a result and the retained forwarding plan |

### E0-a native-delivery experiment (negative; mirror workaround still required)

Image **990c5cab** (adopted target DTS, cmdline `luofu_switch.cpu_mirror=0 luofu_pie.rxdiag=1
luofu_pie.accepterr=1`) was installed on pair b and booted: the unit boots 2 CPUs, LEDs and
`event0` are present, but there is **no usable IP path**. UART shows eth2 link down then up
(1 Gbps), and repeated `pie-trace RXDIAG ch=0 port=11 len=60 status=37 err=1` - native-path
completions **do** arrive on port 11 without the mirror, but every frame is error-flagged and
dropped (the stock CPU-punt/IFC/tagact classification is not in our init). **Conclusion: the
CPU-copy mirror workaround remains required**; the next step is the E0-b read-only stock-vs-ours
classifier capture in the retained forwarding plan, then a W21 design. [V]

### Curation rules applied to this sync

Host paths sanitized to `~`; no vendor binaries, firmware blobs, credentials, keys or per-unit
identifiers in the published tree. The retained forwarding plan/source scripts are text-only
(non-executable in this repository) and contain no host paths; its one full host NIC MAC was
redacted to the documentation prefix `02:00:00:xx:xx:xx`, and only truncated last octets (`...:73`/`...:74`)
appear in the upstream validation prose. The submission `MANIFEST.sha256` was regenerated against
this curated tree (7 entries differ due to curation) and verifies 102/102. The notebook-side
hygiene fix (host paths -> `~`, per-unit MAC redaction) was re-verified against this repository:
266 tracked files, zero binary blobs in tree/history, no host paths and no full MACs.

### What this sync changes about the repository's honest status

- **Upstream blockers 3, 4 and 5 are closed** by the c3ef2a50 hardware boot-test (MAC-nvmem
  removal, switch MMIO-first order, cudy-first compatible + OpenWrt metadata), on top of the
  earlier TWD closure: **two blockers remain** (draft drivers/YAMLs including the in-series
  binding reorder, and the flashinfo binding). The current DTS-purpose hardware baseline is
  **c3ef2a50** (previous f6685b80; original verified 7421bb7a).
- The **native CPU-delivery path (E0-a) is not usable yet**: the mirror-off image boots but its
  native completions are `status=37 err=1` and IP is dead, so the CPU-copy mirror workaround
  remains the only working data path; native forwarding is a planned separate project with its
  plan and read-only/print-only instruments retained.
- The multi-port source-port result (negative), the install path, thermal/Wi-Fi non-support and
  all earlier caveats are unchanged. **History-purge item remains OPEN**: the owner-only runbook
  is prepared/dry-run validated notebook-side but not executed; `PUBLISH-READINESS.md` item 1
  stays unchecked and the curated repositories are unaffected (fresh histories, no binaries).

### Checks run for this sync (2026-11-21, /home workdirs)

- `tools/check-release-line.sh <linux-6.18.60.tar.xz> /home/.../tmp-release-line-check` -
  **PASS**: 51/51 include patches with `patch(1)` RC=0 (146 file events, 3 offset hunks, 0 fuzz,
  0 rejects), strict `git apply` clean, target DTS cpp+dtc RC=0 producing DTB **12,650 B sha256
  `a0af2899...`**, unaligned totalsize detected and `pad-dtb.py` pads to **12,656 B sha256
  `01b74561...` with the loader hand-off contract preserved; **DTS-0001 `c029fd44...` applies
  and its board DTS is byte-identical** to the target DTS;
- `python3 upstream/series-6.18/tools/gen-series.py --check` - **PASS** (26 patches, no drift);
- `(cd upstream/series-6.18 && sha256sum -c validation/sha256sums.txt)` - **89/89 OK**;
- `(cd upstream/series-6.18/submission && sha256sum -c MANIFEST.sha256)` - **102/102 OK**;
- mocked host tests: first-install **94/94**, factory-MAC **103/103**, MAC-nvmem **82/82**;
- link checks clean (only the documented notebook-only links unresolved); repository hygiene:
  zero binary objects in tree/history, no credentials/keys, no full MACs, no host paths;
- fresh clone of the pushed remote verified (266 files, checksums/series/manifest and artifact
  hashes match).

## The thirteenth sync (2026-11-21): last upstream blocker closed - zero blockers, E0-b results and install/recovery lessons

Source pin: **`5a6309c`**, the notebook's `opensource/` submodule at the zero-blocker final state
(notebook parent `fb93ff1`; flashinfo adoption `123ca0a`; E0-b results `5a6309c`). It is the
current pin.

| Path | Change |
| --- | --- |
| `target-skeleton/dts/luofu-r116.dts` | **last upstream blocker closed**: the reserved-memory flashinfo node now uses `compatible = "hisilicon,luofu-flashinfo", "hsan,flashinfo_reserved"` - the documented upstream string first, the vendor fallback string second; boot-tested on image **6e9c54d0** (stock loader `bootfip` staging PASS, device-tree compatible readback, 2 CPUs, `GIC-0 29 Level twd`, cmdline `ubi.mtd=rootfsb` + marker). DTS **681 lines** sha256 `381b2e8c...` |
| `target-skeleton/target/linux/hisilicon/patches-6.18/021-net-lsw-init-luofu.patch` + review-form `series/0021` + commit message | switch binding reordered **MMIO-first** to match the boot-tested DTS (driver looks resources up by name; no driver change); review form rerun: 26/26 `patch(1)` + `git am`, 0 fuzz, checkpatch 0 errors / 58 warnings |
| `target-skeleton/tools/test-mac-nvmem.sh` | rewritten for the adopted 6.18 userspace/vendor MAC path after the nvmem-cell removal: **77/77** (the previous 64/82 obsolete-assertion state is gone) |
| `target-skeleton/RELEASE-NOTES.md` | corrected install-path status (verified telnet transport, pair-b-only rule, env-`bootflag`/selector coupling, mixed-pair diagnosis, physical recovery) and the zero-blocker final state |
| `upstream/series-6.18/` | **DTS-0001 regenerated** (sha256 `886f3ad0...`, 694 lines, byte-identical single-source regeneration); DTB **12,678 B sha256 `62574b11...`**, padded **12,680 B sha256 `8d79794e...`**; validator updated so the loader hand-off contract **expects the adopted compatible pair** and PASSes (51/51, 0 fuzz); release-line manifest sha256 **`1e00b568...`**; `00/01/04/05/06/07/README` refreshed (section 26/27/28: binding adoption, review-form rerun, last-blocker boot-test; **zero remaining blockers**); checkpatch/git-log/release-line validation logs refreshed; `validation/sha256sums.txt` 89 entries |
| `upstream/series-6.18/submission/` | package README / TESTED-BY-POLICY / cover-email draft updated to the **ZERO-blocker** state and current hashes (DTS `381b2e8c...`; DTS-0001 `886f3ad0...`; release-line manifest `1e00b568...`); `MANIFEST.sha256` regenerated against this curated tree and verified **102/102** |
| `docs/incoming/upstream-blockers/` | updated to the zero-blocker state: the last blocker's record contains the 6e9c54d0 boot-test evidence; the remaining files are maintainer-facing RFC/review material (driver/YAML items, drafted reserved-memory binding), not blocker tasks |
| `docs/incoming/lsw-forwarding/` | **E0A-ANALYSIS.md** and **E0B-RESULTS.md** added; implementation plan, minimal-experiment record, unknowns/read list, capture script and write planner updated. E0-b took read-only stock-vs-ours runtime captures (9,488 words each, 0 read failures) and identified the stock-only classifier/punt candidates (tagact entry 1, `pfe_glb+0x2c` high16 0x1000, EQM/NAPT/L2/PIE differences); the next M1a step writes only justified words under attended/recovery gates. Planning + read-only experiments only; the retained plan's host NIC MAC was redacted |
| `docs/INSTALL-RECOVERY-LESSONS.md` | **new curated record** of the bench-verified install/recovery lessons (telnet installer end-to-end PASS, pair-b-only, env-bootflag/selector coupling, mixed-pair diagnosis, physical recovery), derived from the notebook's 2026-11-21 FIRST-INSTALL bench update, RELEASE-NOTES and the parent ledger. Bench-only; explicitly not a general install/recovery guide |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | zero remaining blockers, flashinfo compatible pair/baselines (6e9c54d0 current; c3ef2a50/f6685b80/7421bb7a earlier), current hashes/manifest, E0-b results, install/recovery lessons and `test-mac-nvmem` 77/77 |

### What this sync changes about the repository's honest status

- **ZERO documented upstream blockers remain.** The last one - the `hsan,flashinfo_reserved`/
  loader hand-off binding - was closed by hardware: the stock loader accepted the documented
  `hisilicon,luofu-flashinfo` compatible as the first entry with the vendor string as fallback
  (image **6e9c54d0**, pair b, selector 0x11, cmdline `ubi.mtd=rootfsb` + project marker, 2 CPUs,
  `GIC-0 29 Level twd`). The in-series binding was reordered MMIO-first to match the DTS and the
  review form re-ran clean. The driver/YAML review items and the drafted reserved-memory binding
  are maintainer-facing RFC content now, not blockers.
- **Current DTS-purpose hardware baseline is 6e9c54d0** (supersedes c3ef2a50; f6685b80 and
  7421bb7a earlier). DTS `381b2e8c...`; DTS-0001 `886f3ad0...`; DTB `62574b11...` / pad `8d79794e...`;
  release-line manifest `1e00b568...`.
- **The E0-b read-only captures** (both sides captured consistently with 0 read failures) now
  pin down the missing stock classifier/punt state and scope a fail-closed M1a write test; the
  mirror workaround is still the only working data path and nothing has been replayed blindly.
- **Install/recovery lessons are recorded** (env-bootflag/selector coupling, pair-b-only image,
  broker channel only on a consistent vendor pair, physical RESET-hold+TFTP recovery) - the
  installer was verified end-to-end again on the final image.
- **History-purge item remains OPEN**: the owner-only runbook is prepared/dry-run validated
  notebook-side but **not executed**; `PUBLISH-READINESS.md` item 1 stays unchecked. The curated
  repositories are unaffected (fresh histories, zero binary blobs). The upstream submission
  package is unchanged in status: documentation-only dry run, **nothing sent, no Tested-by**.

### Checks run for this sync (2026-11-21, /home workdirs)

- `tools/check-release-line.sh <linux-6.18.60.tar.xz> /home/.../tmp-release-line-check` -
  **PASS**: 51/51 include patches with `patch(1)` RC=0 (146 file events, 3 offset hunks, 0 fuzz,
  0 rejects), strict `git apply` clean; target DTS cpp+dtc RC=0 producing DTB **12,678 B sha256
  `62574b11...`**, unaligned totalsize detected and `pad-dtb.py` pads to **12,680 B sha256
  `8d79794e...` with the loader hand-off contract preserved, the contract now expecting
  `hisilicon,luofu-flashinfo hsan,flashinfo_reserved`; **DTS-0001 `886f3ad0...` applies and its board
  DTS is byte-identical** to the target DTS;
- `python3 upstream/series-6.18/tools/gen-series.py --check` - **PASS** (26 review-form patches, no
  drift; generated `series/0021` matches the notebook's file sha256);
- `(cd upstream/series-6.18 && sha256sum -c validation/sha256sums.txt)` - **89/89 OK**;
- `(cd upstream/series-6.18/submission && sha256sum -c MANIFEST.sha256)` - **102/102 OK** (6 entries
  changed due to curation);
- mocked host tests: first-install **94/94**, factory-MAC **103/103**, MAC-nvmem **77/77**
  (rewritten for the adopted userspace MAC path);
- link checks clean (only the documented notebook-only links unresolved); repository hygiene:
  zero binary objects in tree/history, no credentials/keys, no full MACs, no host paths (the
  retained forwarding plan's host NIC MAC is redacted to a documentation prefix);
- fresh clone of the pushed remote verified (hashes/series/manifest/artifacts match).

## The fourteenth sync (2026-11-21): W22 native forwarding release-integrated

Source pin: **`5a6d29d`**, the notebook's `opensource` submodule at the W22 release-integration
state (notebook parent `8558465`). It is the current pin.

| Path | Change |
| --- | --- |
| `target-skeleton/target/linux/hisilicon/patches-6.18/059-net-lsw-napt-init.patch` | **W22 patch 059** - PFE NAPT/flow-engine init (vendor `hi_pfe_napt_init` sequence with stock-captured values, gate `luofu_switch.naptinit` default on, self-verifying); sha256 `cfd7debc...` |
| `target-skeleton/target/linux/hisilicon/patches-6.18/060-net-pie-exception-delivery.patch` | **W22 patch 060** - PIE native exception-class delivery, retires the experimental `accepterr` gate; sha256 `8c748061...` |
| `target-skeleton/target/linux/hisilicon/luofu/config-6.18` | canonical cmdline now `luofu_switch.naptinit=1` and **no** `cpu_mirror`/`mirror_dst`/`accepterr`/`cpucopy_*` tokens; the mirror command line is documented only for the fallback image (`naptinit=0` + mirror tokens) |
| `target-skeleton/RELEASE-NOTES.md`, `target-skeleton/README.md`, `docs/incoming/feature-inventory/REPORT.md`, `docs/port-notes/qm-decode/SUMMARY.md` | W22 truth updates: eth2 wired LAN is native via the driver NAPT init (no mirror), mirror patches 054-057 retained only as the documented fallback, M1b/soak not claimed; historical mirror records kept with a native-forwarding note |
| `upstream/series-6.18/` | release line extended: L0 **64** files (001-060 + 062-065), **L1 53** include patches, manifest sha256 **`619eb15a...`** (53 include / 11 exclude); `00-cover-letter` (row 16 manifest sha), `04-validation` section 29 (W22 record + bench evidence), `05-release-line` (W22 section 7), `06` (manifest sha) refreshed; `release-line/INCLUDED.txt` + manifest rows added; `validation/release-line/` logs refreshed (validator PASS 53/53, 149 file events, 0 fuzz/rejects; DTS contract and DTS-0001 identity unchanged: DTB 12,678 B `62574b11...` / pad 12,680 B `8d79794e...`; DTS-0001 `886f3ad0...`). **Host paths in the copied logs were sanitized to `~`** |
| `upstream/series-6.18/submission/` | **unchanged** by W22 - the L2 review form and submission package stay at 26 patches and the notebook manifest is unchanged (102/102); the curated manifest was regenerated against this curated tree (12 entries differ because of curation) and verifies 102/102 |
| `docs/incoming/lsw-forwarding/` | retained native-forwarding lane expanded: `m1a/` (session record, reviewed probe plans/scripts, read-only observer), `m1a/napt-init/` (proposal, fail-closed on-box script, read-only observers, **proof-image/RESULT.md** for image `5800c9ab`), `w22/` (W22-DESIGN, RELEASE-INTEGRATION, the two patch drafts, README), `m1b/M1B-PLAN.md` (next experiment), new `E0B-ANALYSIS.md` and updated E0B-RESULTS/plan/unknowns/README. The on-box scripts are attended/recovery-gated; the plan's host NIC MAC was redacted; private capture tarballs are not published; nothing was run by this repository |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | W22 release-integration state: 53-patch line/64 L0 files, manifest `619eb15a...`, canonical cmdline, image `50023446` (+ M1a proof `5800c9ab`), mirror fallback, "release-line only, not in the L2 review form", pending M1b/fallback-image/soak |

### What this sync changes about the repository's honest status

- **W22 native forwarding is now in the release line and bench-verified.** Canonical image
  **`50023446`** (sha256 `500234462bdc2e62d963067f00ba580e639a82c10b05323533684f8536ca8c9f`) boots 6.18.60,
  2 CPUs, `GIC-0 29 Level twd`, no Oops/BUG/panic; dmesg shows `W22: NAPT/flow engine initialized
  and verified`; the command line carries **no** mirror/accepterr/cpucopy tokens; host ping
  200/200 0% loss + SSH work; reboot determinism PASS. M1a was first proven with image
  **`5800c9ab`** (userspace NAPT-init replay; native port=11 deliveries in the status-77 class).
- **Scope limit:** W22 is **release-line only - it is not in the L2 upstream review form** (still
  26 patches; the submission package is unchanged). At the time of this sync, M1b (per-port native
  delivery, LAN-to-LAN), the fallback-image rebuild and the soak were pending bench steps; they were
  closed in the fifteenth sync (LAN-to-LAN and WAN L3 PASS; fallback retired). The clock constraint is respected as before (the known-good 7421bb7a baseline is
  the pre-W22 one; no claim is made about exceeding the earlier verified boot).
- The CPU-copy mirror patches **054-057 remain in the line only as the documented fallback**
  (`naptinit=0` + mirror tokens); the mirror workaround is no longer the canonical path for eth2.
- Unchanged: zero upstream blockers; install/recovery lessons; multi-port source-port experiment
  negative; Wi-Fi/thermal unsupported; history-purge item open (owner-only runbook notebook-side,
  not executed, `PUBLISH-READINESS.md` item 1 unchecked; curated repos unaffected).

### Checks run for this sync (2026-11-21, /home workdirs)

- `tools/check-release-line.sh <linux-6.18.60.tar.xz> /home/.../tmp-release-line-check` -
  **PASS**: 53/53 include patches `patch(1)` RC=0 (149 file events, 3 offset hunks, 0 fuzz,
  0 rejects), strict `git apply` clean; DTS contract unchanged (DTB **12,678 B sha256
  `62574b11...`**, pad **12,680 B sha256 `8d79794e...`**); DTS-0001 **`886f3ad0...`** applies and
  its board DTS is byte-identical;
- `gen-series.py --check` - **PASS** (26 review-form patches, no drift; the review form is unchanged
  by W22);
- `sha256sum -c validation/sha256sums.txt` - **89/89 OK**; release-line manifest sha256
  **`619eb15a...`** (53 include / 11 exclude);
- `sha256sum -c submission/MANIFEST.sha256` - **102/102 OK** (curated-tree manifest; 12 entries differ
  from the notebook's);
- mocked host tests: first-install **94/94**, factory-MAC **103/103**, MAC-nvmem **77/77**;
- link checks clean (only the documented notebook-only links unresolved); repository hygiene:
  zero binary objects in tree/history, no credentials/keys, no full MACs, no host paths (the
  refreshed validation logs were sanitized to `~`);
- fresh clone of the pushed remote verified (hashes/series/manifest/artifacts match).

## The fifteenth sync (2026-11-22): M1b bench close-out - native per-port delivery, LAN-to-LAN on both tested pairs, soak PASS

Source pin: **`5cf46b5`**, the notebook's `opensource` submodule at the multi-port networking close-out
(notebook parent `c38863f`), on top of the W22 release integration. It is the current pin.

| Path | Change |
| --- | --- |
| `target-skeleton/RELEASE-NOTES.md` | wired-LAN row updated by the notebook: native LAN on **all four jacks** via W22, **LAN-to-LAN forwarding proven in both directions on eth2<->eth0 AND eth2<->eth1**, no CPU-copy mirror and **no hardware L2 offload required**; **WAN L3 path verified too** (DHCP lease from a host server, default route, ICMP both ways). A curated addendum records the parent-side bench details (M1b-1/M1b-3, WAN L3, soak 900/900, two-stage install/recovery, fallback retired) |
| `docs/incoming/lsw-forwarding/m1b/M1B-RESULTS.md` | final M1b results: jack map for all four ports; **LAN-to-LAN PASS on both tested LAN pairs** (broadcast + learned unicast both directions; bridge FDB on the correct ports; second host USB-Ethernet adapter); **WAN L3 PASS** (host dnsmasq DHCP server gave lease 192.168.50.115/24, eth3 default route via 192.168.50.1, ICMP both ways; host ufw UDP 67/68 gotcha recorded); evidence names recorded. The two full host MACs were redacted to the documentation prefix for publication |
| `tools/stock-telnet-install.sh` + `tools/README.md` | synced the **hardened installer**: pair-b only, **refuses active-pair flashes** (stock running from rootfsb / env `bootflag=b`; guard `f188360`) and env/cell disagreement, with the two-stage instructions in the error path. The source GPL SPDX header was re-applied as **MIT** and the staging path re-adapted to `$HOME/staging-fi` for this curated copy; the README safety/verification row was updated |
| `docs/INSTALL-RECOVERY-LESSONS.md` | added the **two-stage post-recovery pair rule** (switch recovered stock to pair a first, then write inactive pair b atomically - avoids the mixed our-kernel/stock-rootfs state), the active-pair refusal, and the updated verification record (W22 image `50023446` after recovery #5; 15-min soak PASS); sources now also cite the notebook RUNBOOK section |
| `docs/incoming/lsw-forwarding/README.md`, `docs/MULTI-PORT-PLAN.md`, `target-skeleton/README.md` | M1b close-out notes: all four jacks deliver natively; LAN-to-LAN PASS on both tested pairs; **WAN L3 PASS** (DHCP lease/default route/ICMP both ways); no hardware L2/VLAN offload required; **no bench items remain**; fallback-image test retired as untested-by-design |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | final multi-port state: W22 image `50023446`, native per-port delivery on all four jacks, LAN-to-LAN on eth2<->eth0 and eth2<->eth1 through the software bridge (no L2 offload), **WAN L3 verified** (DHCP lease/route/ICMP), 15-min soak PASS 900/900, two-stage install rule; W22 still release-line only (L2 form unchanged); fallback-image test retired; **no bench items remain** |
| **unchanged** | release line 53 patches / L0 64, manifest `619eb15a...`; DTS/DTS-0001/DTB hashes; review form 26 patches; submission package (notebook manifest unchanged; curated MANIFEST still 102/102) |

### What this sync changes about the repository's honest status

- **The LAN is feature-complete on the tested ports.** Native per-port CPU delivery works on all
  four switch ports (eth0/port9, eth1/port10, eth2/port11, eth3/port12 WAN) with the W22 image and
  no CPU-copy mirror, and the software bridge forwards **LAN-to-LAN in both directions on both
  tested LAN pairs** (eth2<->eth0 and eth2<->eth1; broadcast + learned unicast; bridge FDB shows
  the host MACs on the correct ports). **No hardware L2/VLAN offload is required** for multi-port
  LAN forwarding through the tested ports.
- **Stability and install:** the W22 image passed a **15-minute soak (900/900 pings, 0% loss)** and
  was re-installed after recovery #5 with the corrected **two-stage pair procedure** (stock pair a
  first, then inactive pair b atomically; installer guard `f188360` refuses active-pair flashes).
- **Not claimed / remaining:** the WAN port (eth3) is verified end-to-end at L3 too - a host DHCP
  server gave the box WAN lease 192.168.50.115/24, eth3 came up with a default route and ICMP passed
  both ways (host ufw UDP 67/68 gotcha recorded) - **no bench items remain**. The hardware L2/VLAN
  offload (M2) is not needed for the tested LAN forwarding and is not implemented. Wi-Fi/thermal remain unsupported; the submission package
  is still a dry run (**nothing sent, no Tested-by**); the history-purge item remains owner-only and
  open (`PUBLISH-READINESS.md` item 1 unchecked; curated repo unaffected).
- **Fallback-image test retired as untested-by-design:** a build cmdline-cache mistake invalidated
  it; the mirror fallback remains a **source option** (`naptinit=0` + mirror tokens) and is documented
  as a known limitation - no further fallback cycles.

### Checks run for this sync (2026-11-22, /home workdirs)

- `tools/check-release-line.sh` - **PASS**: 53/53 include patches `patch(1)` RC=0 (149 file events,
  3 offset hunks, 0 fuzz, 0 rejects), strict `git apply` clean; DTS contract unchanged (DTB
  12,678 B `62574b11...` / pad 12,680 B `8d79794e...`); DTS-0001 `886f3ad0...` byte-identical;
- `gen-series.py --check` - **PASS** (26 review-form patches, no drift - the L2 form is unchanged);
- `sha256sum -c validation/sha256sums.txt` - **89/89 OK**; release-line manifest `619eb15a...`
  (53 include / 11 exclude);
- `sha256sum -c submission/MANIFEST.sha256` - **102/102 OK** (unchanged curated tree/package);
- mocked host tests: first-install **94/94**, factory-MAC **103/103**, MAC-nvmem **77/77**;
- link checks clean (only the documented notebook-only links unresolved); repository hygiene:
  zero binary objects in tree/history, no credentials/keys, no full MACs (the two host MACs in the
  retained M1b results were redacted), no host paths (the release-line logs remain `~`-sanitized);
- fresh clone of the pushed remote verified (hashes/series/manifest/artifacts match).

## The sixteenth sync (2026-11-22): W23 thermal release-line fix and the full-reversal lane reports

Source pin: **`a0aa6b1`**, the notebook's `opensource` submodule at the W23 thermal / full-reversal
state (notebook parent `c0dbf70`). It is the current pin.

| Path | Change |
| --- | --- |
| `target-skeleton/target/linux/hisilicon/patches-6.18/066-thermal-luofu-tvsensor-w23.patch` | **W23 patch 066** - tvsensor driver rewrite: vendor hwver-3/v1 read path (`base+0x04[9:0]`), formula `((165*raw-20625)/797)*1000-40000` mC, vendor-order gated enable/trim sequence, module gate `luofu_tvsensor.enable` default 0, read-only `raw`/`regs` sysfs, no IRQ handler; sha256 `c2a46975...` |
| `target-skeleton/target/linux/hisilicon/patches-6.18/067-dt-bindings-thermal-luofu-tvsensor-w23.patch` | **W23 patch 067** - binding: **0x408** register window plus vendor properties (`hwver`, `trim`, `int-base-offset`, `addition-en`, `efuse-trim-en`); sha256 `197bb74a...` |
| `target-skeleton/dts/luofu-r116.dts` | release DTS gains the thermal node properties (**693 lines**, sha256 `3b8727f5...`; DTB **12,846 B** `296b838d...` / pad **12,848 B** `37b58643...`). **This is a release-line-only DTS delta: DTS-0001 is intentionally not regenerated** (the L2 form stays W22/W23-free; the validator reports the expected DTS-series difference) |
| `target-skeleton/RELEASE-NOTES.md`, `target-skeleton/README.md` | W23 thermal section and corrected capability rows; a curated addendum records the published W23/M2/networking state and the "measurement, not a policy" caveat |
| `upstream/series-6.18/` | release line **L0 66 / L1 55** (manifest sha256 **`2bb7413e...`**); `00-cover-letter` row 18 (W23), `04-validation` section 30 (W23 host/bench record), `05-release-line` (L0/L1 counts, patch class counts, W23 section), `06-dts-series-dependency` (manifest sha) refreshed; `release-line/INCLUDED.txt` + manifest rows added. The notebook's validation logs were stale at this pin; the curated copy **re-ran the validator** (PASS 55/55, 152 file events, 3 offsets, 0 fuzz/rejects) and refreshed `validation/release-line/` and `validation/sha256sums.txt` (93 entries, `sha256sum -c` passes) |
| `docs/incoming/wifi-thermal-re/` | **new retained lane report**: Wi-Fi Hi5622V100 feasibility (closed firmware/vendor userspace ABI; no 6.18 Wi-Fi path without vendor GPL source) and the thermal correction that produced W23 (+ W23 drafts/design/integration plan). The thermal findings are adopted; Wi-Fi remains unsupported |
| `docs/incoming/vendor-userspace/` | **new retained lane report**: all **323 LuaQ bytecode files** decompiled; LuCI/RPC/auth, cmagent MQTT mesh, cmsd cloud, bdinfo/partition format, init chain, upgrade tooling and the security-relevant findings list. Firmware-wide protocol constants only; per-unit values (secret/hmac/fuuid/MACs) excluded; the private analysis rootfs path was sanitized to `~` |
| `docs/incoming/loader-re/` | **new retained lane report**: boot chain (esbc -> U-Boot 2022.07), `hboot1tag` header, vendor recovery/sysupgrade container (FIT + `hi_upgrade`), RSA-2048/SHA-1 recovery gate (vendor public-key material only), `bootfip` handoff, selector semantics and stock verification paths + a host decode script; it explicitly does not provide a custom recovery route |
| `docs/incoming/lsw-forwarding/cfe/` | **new retained CFE/switch reversal record**: exact read-only stock dump request/collector, host decoders, static flow model, our-image validation, stock dump/routed/forwarded phase analyses and the optional M2 design. **Final M2 verdict: M2-A CLOSED** (even true forwarded NAT leaves all NAPT DDR arenas/counters empty - the stock vendor never populates the DDR flow cache; slot/engine contract unvalidatable) and **M2-B documentation only** |
| `upstream/series-6.18/submission/` | submission package content unchanged (the L2 form stays W22/W23-free); the curated `MANIFEST.sha256` was regenerated against this tree (13 entries changed due to the updated package docs) and verifies **102/102** |
| `README.md`, `NOTICE.md`, `docs/README.md`, this page | W23 thermal, L0 66/L1 55, manifest `2bb7413e...`, validator 55/55, DTS/DTB/pad hashes, DTS-0001 intentional lag, the four retained reversal-lane reports, the **M2-A closed / M2-B documentation** verdict, and the bench close-out (thermal measurement not a policy; Wi-Fi unsupported) |

### What this sync changes about the repository's honest status

- **W23 thermal is release-integrated and bench-proven.** Image **`5aeca548...`** boots 6.18.60 on
  2 CPUs with no Oops/BUG; the driver registers `hwver=3 enable=0`; with the gate off the thermal
  zone returns `ENODATA`; with the gate on the raw value `0x25e` maps to **59000 mC**, registers
  0x00/0x04/0x08/0x400 match the decoded sequence, the devmem cross-check matches, **no IRQ** is
  registered and no warnings appear; a 2-CPU load moved it to **63000 mC** with cool-down. The
  canonical image ships the gate **off** - a bench-validated measurement, not a thermal policy.
- **Scope limit unchanged:** W22/W23 are **release-line only** - not in the L2 upstream review form
  (still 26 patches); **DTS-0001 intentionally lags the W23 release DTS** (release-line-only delta).
  The upstream submission package is unchanged in status: documentation-only dry run, **nothing
  sent, no Tested-by**.
- **The hardware-offload question is closed:** the read-only stock-CFE reversal shows the vendor
  never populates the DDR NAPT flow cache even under true forwarded LAN->WAN NAT (only
  l3intf/nhp/tagact tables are programmed). **M2-A is closed; M2-B remains documentation only.**
  W22/M1b is the release path and needs no hardware L2/VLAN offload for the tested LAN forwarding.
- **Full-reversal lane reports retained** (text-only): Wi-Fi/thermal, vendor userspace, loader/
  recovery, and the CFE/switch lane. No vendor binaries/blobs; per-unit values and private keys
  excluded; firmware-wide protocol constants documented; host paths/MACs redacted.
- **Notebook vs curated artifact gap recorded:** at this pin the notebook's validator logs and
  `sha256sums.txt` were stale and DTS-0001 was intentionally not regenerated; the curated copy
  re-ran the validator and regenerated the logs/sums against its own tree (93 entries). This does
  not change the release line or the source patches - it makes the published evidence consistent
  with the published tree.
- History-purge item remains owner-only and open (`PUBLISH-READINESS.md` item 1 unchecked; curated
  repo unaffected). Data-path/networking and thermal bench work is complete for the tested scope;
  Wi-Fi remains unsupported by design.

### Checks run for this sync (2026-11-22, /home workdirs)

- `tools/check-release-line.sh` - **PASS**: 55/55 include patches `patch(1)` RC=0 (152 file
  events, 3 offset hunks, 0 fuzz, 0 rejects), strict `git apply` clean; target DTS compiles to DTB
  **12,846 B sha256 `296b838d...`** (pad **12,848 B sha256 `37b58643...`**) with the loader hand-off
  contract; DTS-0001 applies and compiles but (by design) differs from the W23 target DTS - the
  validator reports that expected difference;
- `gen-series.py --check` - **PASS** (26 review-form patches, no drift - the L2 form is unchanged);
- `sha256sum -c validation/sha256sums.txt` - **93/93 OK** (26 review-form + 66 L0 patches + DTS-0001);
- `sha256sum -c submission/MANIFEST.sha256` - **102/102 OK** (curated manifest; 13 entries changed for
  curation);
- mocked host tests: first-install **94/94**, factory-MAC **103/103**, MAC-nvmem **77/77**;
- link checks clean (only the documented notebook-only links unresolved); repository hygiene:
  zero binary objects in tree/history, no credentials/keys, no full MACs, no host paths in the new
  reports (redacted/sanitized), no vendor binaries;
- fresh clone of the pushed remote verified (hashes/series/manifest/artifacts match).

## What is excluded (and why)

| Excluded | Reason |
| --- | --- |
| vendor firmware images, sysupgrade containers | third-party binaries; not ours to redistribute |
| vendor kernel modules/objects (`.ko`, `.o`, BSP objects), U-Boot images | vendor binary code; contradicts the no-vendor-code policy |
| Wi-Fi firmware blob (`FIRMWARE.bin`) and calibration data | closed vendor blob; radio-calibration data may be unit-specific |
| extracted vendor DTBs/DTBOs and DTS dumps | vendor-derived binary content; our own DTS is included instead |
| NAND/rootfs/U-Boot dumps, register dumps, `dumps/` | local evidence, large, and partly vendor-derived |
| build trees, toolchains, kernel/tarball caches, `build/` | build artifacts; reproducible by the reader from the recipe |
| Python bytecode caches and UART/boot evidence logs | build/evidence artifacts from the lab; the intermediate source commit `12eb48c` had a `__pycache__/*.pyc` file that is deliberately not synced (the source tree removed it in `4030e86`), and the 2026-11-19 boot/rebuild logs - including the final `001`-`026` image rebuild - stay private lab evidence described only in prose |
| per-unit identifiers (MAC/serial/PIN/efuse/`secret`/UUID values) | privacy and responsible disclosure; the docs name the offset instead of printing the value |
| credentials, keys, tokens, Lab/bench secrets | never published (and never committed to the source tree either) |
| the notebook bench helpers the installer calls (`tools/bench-link.sh`, `tools/recovery-card.sh`), the image build and the physical recovery procedure | they are live-lab instruments, not publication content; the published installer refuses without their preflight and `tools/README.md` states the dependency. No recovery procedure is published |
| the owner-only legacy history-purge runbook and the publication-policy pages (`PUBLISH-PURGE-RUNBOOK.md`, `PUBLISH-PREP.md`, `PUBLISH-READINESS.md`) | they describe destructive operations on the **legacy** repository and remain notebook-side; this repository publishes only the pointer/status. `PUBLISH-READINESS.md` item 1 (vendor-object history purge) is **still unchecked**; no rewrite, force-push or cache purge has run. The curated repos are unaffected (fresh history, zero binary blobs) |
| the `lab/` programs and vendor-module analysis fixtures | out of scope for the OpenWrt port repo; the relevant specifications are in `docs/` |
| incoming/lane staging packages, **except** the retained read-only reports and the bench-only probe record | a deliberate exception: `target-skeleton/docs/incoming/feature-inventory/` and `target-skeleton/docs/incoming/wifi-recon/` are text-only, read-only device/Wi-Fi reports needed to explain the current status (curated notes; no vendor binaries, secrets or per-unit identifiers; the one MAC placeholder uses the documentation prefix `02:00:00:xx:xx:xx`), and `docs/incoming/multi-port-probe/` retains the bench-only probe patch 066 + note because the multi-port experiment plan references it. None is part of the release line or upstream series |

The tooling and documentation are written so that an owner of the unit can re-derive the
private inputs locally; nothing in this repository depends on redistributing vendor binaries.

## History policy and the no-vendor-binaries claim

This repository's **entire history** is the curated commits on `main` (initial curation
2026-11-18, plus the sync commits since). There is no remote history, no imported refs and no
submodule pointing at a repository that contains vendor objects.

Verify locally:

```sh
# every object in every ref (this repository has only this history)
git rev-list --objects --all | grep -Ei '\.(o|ko|bin|img|dtb|dtbo|elf|ubi|a|so)$' || echo "no binary objects"

# tracked tree check
git ls-tree -r HEAD --name-only | grep -Ei '\.(o|ko|bin|img|dtb|dtbo|elf|ubi)$' || echo "clean"

# size check: the whole repository is a few MB of text
du -sh .git
```

Verify from the GitHub API after publication:

```sh
gh api repos/ShibbityShwab/cudy-wr3000v2-openwrt/git/trees/main?recursive=1 \
  --jq '.tree[].path' | grep -Ei '\.(o|ko|bin|img|dtb|dtbo|elf|ubi)$' || echo "remote tree clean"
gh api repos/ShibbityShwab/cudy-wr3000v2-openwrt --jq '{private, default_branch, license}'
```

## License split

| Content | License |
| --- | --- |
| Documentation (`README.md`, `NOTICE.md`, `docs/`, `target-skeleton/README.md`, `target-skeleton/docs/`) | **MIT** (`LICENSE-MIT`) |
| Tools/scripts (`target-skeleton/tools/`, `upstream/series-6.18/tools/`) | **MIT** (`LICENSE-MIT`; SPDX `MIT` header in each file) |
| Kernel code: the target patch stack (001-058 + 062-065), DTS-0001, draft DTS/DTBO, OpenWrt target, image recipe, `base-files/` | **GPL-2.0-only** (`LICENSE-GPL-2.0`; SPDX header in each file) |

The GPL-2.0-only choice is deliberate provenance: the drivers were derived by documenting the
interface of the vendor's GPL-declared binaries (see [NOTICE.md](../NOTICE.md)). The MIT/GPL
split follows the content, not the directory. In the source lab tree some of the tools carried
`GPL-2.0-only` SPDX headers; they are the project's own code and are published here under MIT,
which is compatible with this repository's use. Kernel code licensing is unchanged from the lab
tree.

## Sanitization performed

- **Absolute host paths** (`/home/<user>/...`) were replaced with `~` in all copied
  documentation. Relative evidence paths (`build/...`, `dumps/...`, `firmware/...`,
  `rootfs-*/...`, `parent:...`) are kept because they identify how a claim was produced; they
  are **not** published content and are explicitly labelled private lab evidence in
  [NOTICE.md](../NOTICE.md).
- **Per-unit data** was checked and none is present: the docs name offsets (for example the
  factory-MAC location `bdinfo+0xde00`), never the values. `MISC-SOC-BLOCKS.md` states the
  redaction rule it follows.
- **Secrets/keys/tokens** were checked and none are present; the source tree keeps live values
  in a gitignored directory. The one procedure document that names the project's bench SSH key
  file refers to it as "the project SSH key" in this curated copy; no key material is published.
- **No vendor binaries or dumps** were copied in any form (verified by extension scan, by
  `file(1)` type scan — every file is text — and by the repository size).
- **The retained device reports' MAC placeholder** was redacted to the documentation prefix
  `02:00:00:xx:xx:xx`; the unit's real OUI does not appear (the reports are otherwise reproduced
  with curated status notes only).
- **The bench installer's staging path** was sanitized from the author's home directory to
  `$HOME/staging-fi`; the project host tools published under `tools/` carry the MIT SPDX
  header per the license split (their notebook copies are GPL-2.0-only project code).
- **The submission package's `MANIFEST.sha256` was regenerated for this curated tree** (the
  notebook manifest hashes cover the notebook layout and original files; this repository's
  review-form README carries a curated note, `01-commit-messages.md` uses this repository's path
  layout, and the host tools carry MIT SPDX headers). The submission README carries a curated
  note describing this; `sha256sum -c MANIFEST.sha256` passes 102/102 from inside the package.
  The package is documentation-only - no account, list subscription or email transport is
  included, and nothing has been sent. The thirteenth sync's zero-blocker refresh regenerated
  the manifest again (8 entries changed because of curation, including the final hashes and
  curated notes); `sha256sum -c MANIFEST.sha256` passes 102/102. The retained blocker-review
  documents and the native-forwarding lane package are text-only (prose + patch/script drafts),
  contain no vendor binaries, credentials, per-unit identifiers or host paths (the forwarding
  plan's host NIC MAC was redacted to a documentation prefix), and are not applied to any tree.
  The new E0-a/E0-b analysis documents are read-only experiment records (no capture tarballs or
  per-unit data are published); the instruments are read-only/print-only by design and nothing in
  them was executed by this repository. The updated `test-mac-nvmem.sh` (77/77) now matches the
  adopted 6.18 userspace MAC path. The **fourteenth sync** sanitized host paths in the refreshed
  release-line validation logs to `~` (they were generated in the notebook's private lab tree) and
  regenerated the curated submission manifest (12 entries differ from the notebook's because of
  curation). The **fifteenth sync** re-based `target-skeleton/RELEASE-NOTES.md` onto the notebook's
  updated wired-LAN row and re-added the curated addendum, synced the hardened installer
  (`tools/stock-telnet-install.sh`: source GPL header re-applied as MIT, staging path re-adapted to
  `$HOME/staging-fi`), added the two-stage rule to `docs/INSTALL-RECOVERY-LESSONS.md`, and redacted
  the two full host MACs in the retained `m1b/M1B-RESULTS.md` to `02:00:00:xx:xx:xx`. Nothing in the release
  line or submission package changed, so the curated submission MANIFEST remains valid at
  102/102 with the same curated hash. The **sixteenth sync** synced the four reversal-lane reports
  and W23; host paths and MACs in the new/text-updated reports were sanitized/redacted, and the
  userspace report's firmware-wide protocol constants are kept only as the documented RE finding
  (per-unit values/credentials excluded). Because the notebook's **validation logs and
  sha256sums were stale** at this pin and its **DTS-0001 intentionally lags the W23 release DTS**,
  the curated copy **re-ran the release-line validator and regenerated `validation/release-line/` logs plus
  `validation/sha256sums.txt` (93 entries: 26 review-form + 66 L0 patches + DTS-0001)** against its own tree;
  the submission manifest was regenerated again (13 entries changed due to the updated package
  docs) and verifies 102/102.
- **The multi-port probe patch 066** is kept verbatim from the notebook (a GPL-2.0-only kernel
  diff, our own code) with a curated README; it is not part of the release line, the review form
  or the submission package, and the prepared image `a91ebcf0` is a bench instrument only.
- The kernel patches and validation logs are the author's host output; they contain no device
  state.

## Documentation status and link conventions

The copied documents are **snapshots** written inside the lab notebook between 2026-11-18 and
2026-11-21 (with the attended bring-up session, the host-only full-series rebuild and the
connectivity session appended to `SKELETON-SMOKE.md` in the second and third syncs, the
LSW-egress, bdinfo-MAC-nvmem and PIE-completion sessions added in the fourth sync, the
release-line consolidation in the fifth, and the 2026-11-21 board-feature/pad-dtb/quiet-image
pass in the sixth; TARGET-DESIGN.md sections 5.1/5.3/5.5/5.6 updated). The two retained device
reports under `target-skeleton/docs/incoming/` are the only copied "incoming" material and
carry curated status notes; their per-unit MAC placeholder was redacted to the documentation
prefix. Some of
them describe the *old* `opensource/` repository as "not publishable" because ten vendor
`.o` files were removed from its HEAD but remained in its history. **That statement does not
apply to this repository**, which never had that history. Where a document says "publication
NOT READY", read it as history of the old repository, not as a statement about this curated
tree; the current honest status of the work is in [`../README.md`](../README.md) and
[`README.md`](README.md).

Link conventions used by the copied documents:

- `parent:` and bare names such as `STATUS.md`, `BENCH-FACTS.md`, `EVIDENCE-INDEX.md`,
  `mem-entries.md` refer to the lab notebook
  ([cudy-wr3000v2](https://github.com/ShibbityShwab/cudy-wr3000v2)).
- `opensource/docs/...` and files not curated here (for example `FIRST-INSTALL.md`,
  `VENDOR-SKB-BRIDGE-PORT.md`, `PUBLISH-READINESS.md`, `HAZARDS.md`, `FLASH-PLAN.md`, phase
  reports) also resolve in the lab notebook's source subtree.
- `~/openwrt-lab*` paths were the author's host build clones (sanitized); `build/`, `dumps/`,
  `firmware/`, `rootfs-*/*` are private local evidence, not part of this repository.

## Relationship to the sibling repositories

- **[cudy-wr3000v2](https://github.com/ShibbityShwab/cudy-wr3000v2)** — the research lab
  notebook: live status, evidence, tools, the bench-reversal track. This repository is the
  curated OpenWrt-port subset of it.
- **[cudy-wr3000v2-cve](https://github.com/ShibbityShwab/cudy-wr3000v2-cve)** — sanitized
  security research from the same project (CVE write-ups, affected versions, disclosure
  status, responsible-use notes).
- An earlier publication attempt (`cudy-wr3000v2-open-firmware`) was superseded by this
  curated repository; its history is **not** a basis for this one.

## Publication intent

This work is **intentionally public** (owner decision, for portfolio/career purposes). The
repositories are curated so that no vendor binary, no per-unit secret and no private lab
evidence is published. If you find something that should not be public, please open an issue
and it will be removed promptly; corrections are welcome.

## Scope reminder

Three bench phases are recorded. The 2026-11-19 phase booted a build of this tree (patches
`001`-`017`) to a userspace console - console only, no network, tmpfs overlay - and was the
first hardware result. The 2026-11-21 canonical phase ran image `974e6ca6` built from the L0
stack (001-058 + 062-065; numbered 001-061 at the time) plus the DTS loader hand-off fix: 2
CPUs, LAN through the documented CPU-copy mirror workaround, SSH, persistent ubifs overlay,
15-minute soak with 0 failures and reboot persistence. The same-day board-feature phase ran
`7f270b8c` (six writable `oem:green:*` LEDs, `event0` gpio-keys-polled, `watchdog0` sysfs)
and the quiet image **`7421bb7a` (known-good baseline, sha256
`7421bb7ace41e2e03613a0314874fabfcd16aeef60dbdd713ebc6c2b735cd4b3`; periodic W17/W19/heartbeat
dmesg spam removed)**, and it required the base-DTB `pad-dtb` alignment step. On the same day
the **automated stock-telnet install path** was verified end-to-end (inactive pair only, active
pair unchanged, selector verified, 2-CPU image booted), and the superseded aggressive active-DTS
cleanup (image `6f19c6d6`) was documented as a **hardware boot regression** and reverted; the
accepted conservative cleanup is comment-only and compiles to the known-good DTB. Thermal
telemetry is unsupported on this board (temperature register reads 0, vendor DT disables the
sensor), Wi-Fi is unsupported on the 6.18 target, the eth2 jack now works **natively** (W22
driver NAPT init, no CPU-copy mirror) and multi-port LAN is **complete on the tested ports** (all
four jacks deliver natively; LAN-to-LAN works on both tested LAN pairs through the software bridge,
no hardware L2 offload needed), and the earlier
MAC-duplication concern is withdrawn (LAN ports share the vendor base MAC, WAN = base+1 by
design). The intermediate host-only full-series rebuilds (001-023 with the persistent
`rootfs_data` volume, and the 001-026 image with the PIE completion, LSW egress and bdinfo-MAC
nvmem follow-ups) were never flashed or booted. No install image is published, `platform_do_upgrade`
has never run on a device, and the bench installer in `tools/` is published for evidence, not
as a general install/recovery guide. The devicetree final now adopts **all five boot-tested deltas** (TWD level-high, MAC-nvmem
removal, switch MMIO-first order, `cudy,wr3000-v2`-first compatible and the final flashinfo
compatible pair `hisilicon,luofu-flashinfo hsan,flashinfo_reserved`; last boot-test on image
**6e9c54d0** - DTS `381b2e8c...`, DTS-0001 `886f3ad0...`, DTB `62574b11...` / pad `8d79794e...`,
stock loader staging PASS, 2 CPUs, `GIC-0 29 Level twd`, cmdline ubi.mtd=rootfsb + marker;
previous DTS-purpose baselines c3ef2a50/f6685b80; original verified 7421bb7a). **All documented
upstream blockers are now closed (zero remain)**; the retained review documents under
`docs/incoming/upstream-blockers/` are maintainer-facing RFC material. LEDs and both RESET/WPS buttons
are physically verified. The **E0-a mirror-off experiment was negative** (native completions were
`status=37 err=1` exception/punt-class, IP dead); the **read-only E0-b captures** then identified the
missing IFC->NAPT unicast path, and **M1a was proven** with proof image `5800c9ab`. The **W22
kernel implementation is now release-integrated** (patches 059/060; canonical image
**`50023446`** - native eth2 CPU delivery, no mirror tokens, 2 CPUs, ping 200/200, SSH, reboot
determinism PASS) with the CPU-copy mirror patches 054-057 retained only as the documented
fallback (`naptinit=0`). **W22 is release-line only - not in the L2 upstream review form**. **M1b is closed on the tested
ports**: native per-port CPU delivery on all four jacks and **LAN-to-LAN forwarding proven in both
directions on both tested LAN pairs** (eth2<->eth0 and eth2<->eth1) through the box's software
bridge - **no hardware L2/VLAN offload is required**; the W22 image passed a **15-minute soak PASS
900/900 0% loss**, the two-stage post-recovery install rule is documented, and the **WAN L3 path is
verified too** (host DHCP lease 192.168.50.115/24, default route via 192.168.50.1, ICMP both
directions; host ufw UDP 67/68 gotcha recorded) - **no bench items remain**. **W23 thermal is
release-integrated and bench-proven** (patches 066/067: hwver-3/v1 driver, gated enable/trim, gate
default off, 0x408 binding; image `5aeca548...` - gate off `ENODATA`, enable 59000 mC idle /
63000 mC load, registers exact, no IRQ; the release DTS delta is release-line-only and DTS-0001
intentionally lags it). The **CFE/switch reversal closed M2-A** (the stock vendor never populates
the DDR flow cache; M2-B is documentation only), so no hardware L2/VLAN offload is needed for the
tested LAN forwarding. The fallback-image
test is retired as untested-by-design (known limitation). The **upstream submission package** is a documentation-only dry run
- **nothing sent, no Tested-by** - and the **multi-port source-port experiment** (patch 066 /
image `a91ebcf0`) was **negative** - the CPU-copy path cannot identify jacks, so multi-port
LAN/WAN requires the native bridge. The bench **install/recovery lessons** are recorded in
`docs/INSTALL-RECOVERY-LESSONS.md` (pair-b only, env-bootflag/selector coupling, mixed-pair
diagnosis, physical recovery; not a general guide). The owner-only **legacy history-purge runbook**
is prepared/dry-run validated notebook-side but **not executed**; `PUBLISH-READINESS.md` item 1
remains unchecked. The repository remains curated research material, not a firmware release. See the safety and legal section of [`../README.md`](../README.md) and
[`../NOTICE.md`](../NOTICE.md).
