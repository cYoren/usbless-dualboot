# Archived: SESSION-STATUS.md

Status: archived (historical snapshot, 2026-11-09).
Archived 2026-12-25 in the docs cleanup batch. This is a dated snapshot, not current guidance: lab state, next commands and pending lists below describe that session only. Current validated versus pending state lives in `../COVERAGE.md`; read `../README.md` (the docs index) first.

---

# Active development status: 2026-11-09

Status: current

## Breadth chain in progress (2026-11-09, end of session)

`tools/lab/chain.py` plus per-distro seeds drive the 18-distro sweep. One case was carried
through `plan -> shrink --offline -> stage -> boot`: the Ubuntu 26.04.1 installer started
from the internal 12 GiB NTFS carrier with no ISO attached to QEMU. The unattended seed was
not fetched because the lab boot parameters lost the trailing slash on the nocloud-net URL;
the installer opened interactively. That is fixed in `chain.py` and the attempt is recorded
as `installer-booted` only (`../validation/chain-ubuntu-26.04.json`). A staged carrier cannot
be re-staged, so the next run starts with the product's `cleanup --installer-only`.

All 18 publisher ISOs are verified locally in `.lab/cache/isos` (70 GB, `fetch_isos.py`
reports 18/18 reused, no re-download). `docs/HANDOFF.md` carries the exact disk layout,
firmware entries, lab-media free space, the bug, the next commands and the lab rules learned
today (agent hash restart, agent swallowing keys, password prompt ordering, plan ISO
relocation, offline ext4 across the reboot).

## Installed ext4 shrink and second disk (2026-11-09)

The installed-system ext4 path is now validated on a real install, not only on loop
fixtures. With Kubuntu 26.10 installed on ext4, a plan was written from that system,
the other installed system (Fedora) was booted so the target was unmounted, and
`shrink --offline` took the partition from 117.8 GiB to 40 GiB and the filesystem from
30,874,880 to 10,485,760 blocks. Kubuntu then booted normally with its sentinel
`198e3747…28bbe177` unchanged; recovery metadata was retained under
`/mnt/usbdb-lab-media/state-windows/backups/`. A repeat plan at the current size is
refused ("Linux size must be positive and smaller than the current partition").
Record: `../validation/linux-ext4-installed-shrink.json`.

A separate read-only case attached a 32 GiB data disk. `probe` reported every disk and
the correct system root, the dry plan selected only `/dev/sda`, and the data disk stayed
partitionless. The Linux engine has no cross-disk target selector; installing onto a
second disk exists on the Windows side and still needs its own evidence.
Record: `../validation/linux-second-disk.json`.

Still pending: baseline distro coverage, Secure Boot, Windows encryption, failure/recovery
dimensions, Windows-side second-disk evidence.

## Kubuntu 26.10 Linux-hosted case completed

The large-ISO Linux path is now validated end to end on its disposable clone, not just to
the live desktop. Canonical media `kubuntu-26.10-desktop-amd64.iso` (SHA-256
`8160b1d6…f50b6f785`) booted from the owned NTFS carrier into Calamares, installed Kubuntu
26.10 onto a new 120605 MiB ext4 root at `/dev/sda7` in the planned region while keeping
the existing ESP unformatted, and the installed system booted to a graphical session
(kernel `7.3.0-9-generic`).

The incumbent Fedora KDE 44 was preserved: same Btrfs root `/dev/sda5[/root]`, identical
data sentinel `55b7f19a…f2c1a2`, intact `fedora` and `Microsoft` EFI loaders. Both systems
booted **after** the reviewed `cleanup --installer-only` removed only the owned 12 GiB
carrier, its `EFI/usbless` loader and firmware entry 0003; recovery metadata was retained
and Kubuntu's sentinel `198e3747…28bbe177` was unchanged.

Record: `../validation/kubuntu-26.10-linux-install.json` with install, finished and installed
desktop screenshots. The catalog entry for Kubuntu (Linux platform) now reports
`preservation-recovery-validated`.

Known limitation carried forward: the live session still stalls on normal shutdown with
repeated `loop0` WRITE I/O errors. The installer had already unmounted and synced the
installed filesystems before that stall, and the installed system booted normally after
the VM was stopped and restarted. This is not a clean live-session shutdown claim.

Still pending across the matrix: installed-system ext4 shrink, remaining baseline distro
coverage, Secure Boot, Windows encryption, a second disk and the failure/recovery
dimensions. `tools/lab/fetch_isos.py` now resolves publisher media and verifies publisher
checksums so those cases do not wait on downloads.

## Experimental development integration (2026-11-05)

Superseded by the 2026-11-09 section above for installation, first boot and cleanup.

The requested scope is merging development progress into the open-source main
branch with limitations recorded, rather than completing the full acceptance
matrix first. See PR #5 and the latest `docs/HANDOFF.md` checkpoint.

Casper's actual ISO scanner excludes exFAT. Large Casper staging now selects NTFS;
an explicit ownership-checked `repair-carrier` migrated the existing installer
without repeating shrink/stage or changing GPT, OS data or EFI. Its real loop-image
fixture and real clone repair passed. Kubuntu reached its live welcome/desktop,
and loop backing major:minor confirmed that the ISO came from the owned NTFS
carrier. At that checkpoint the installation had not been started.

Known issue: normal live shutdown stalled with repeated loop0 WRITE I/O errors.
The disposable clone was paused and stopped, retaining the failed disk state as
`ntfs-live-shutdown-failed-20261105`; this is not a clean shutdown claim. The
original VM, staged checkpoint, verified media and all test evidence are preserved.
Investigate integrity/shutdown before further disk mutations in this case.

Cleanup/repair also now reject active ISO loop references even if their mount is
not visible. Final local `make test` passed lint, smoke, 64 regression checks,
6 filesystem-selection + 4 loop-reference checks, and UI-helper checks. Earlier
unaffected test/build results are reused at their documented revisions.

The seven remaining validation areas below are still pending. No release or
large-artifact cleanup is part of this integration.

## Latest preserved checkpoint (takes precedence over historical results below)

The user requested stopping with the work preserved in draft PR #5. Both VMs are
confirmed stopped; the private payload servers and their TPM helpers were stopped.
All VM disks, staged snapshots, verified media and earlier test evidence are retained.
Resume from `docs/HANDOFF.md`; do not repeat completed shrink/stage operations.

Kubuntu 26.10's signed official 5.1 GB media, guest copy, real Linux plan, Fedora
Btrfs shrink to 22 GiB, post-shrink Fedora boot/sentinel check, exFAT staging and
BootNext selection passed. The internal loader started the kernel, but Casper
could not find the ISO and entered its initramfs shell. The live installer did
not start. The failure screenshot and evidence are in
`docs/validation/kubuntu-26.10-linux-preservation.json` and its linked artifacts.

Seven acceptance areas remain: complete the Kubuntu install/preservation/cleanup
case; installed-system ext4 shrink and boot; remaining baseline distro coverage;
Secure Boot; Windows encryption; a second disk; and failure/recovery dimensions.
Final review follows those validations. PR #5 must remain a draft.

## Historical status (2026-11-03)

Recovered from session `01a19830-f7e2-7cb0-9bf5-22cf65e5d237` after its usage limit
interrupted the requested wrap-up. This is a source checkpoint, not a validated release.

## Completed

- Native Linux Qt Quick interface with raccoon artwork and English/Portuguese copy.
- Windows-native implementation under `platforms/windows`, with independent USBless
  state directories, partition labels and boot markers, plus required third-party notices.
- Shared catalog containing 25 unique entries: 20 baseline editions and five additional
  targets. Catalog presence does not establish working installation support.
- Local QEMU/UEFI disposable test infrastructure under `tools/lab`.
- Product-facing comparison and inherited branding removed; license provenance retained.

## Recorded verification

The recovered session records passing Linux engine smoke tests, 64 regression checks,
UI privilege-helper checks, 12 Qt tests and 36 Python adapter tests at 18:28 UTC.
It records a successful Windows build with zero compiler warnings/errors at 19:10 UTC.
The executable remains locally at `platforms/windows/bin/Release/usbless.exe`.
These completed checks were recovered rather than repeated during wrap-up.

Wrap-up checked Python syntax for all four lab scripts, parsed the shared catalog,
confirmed unique catalog IDs and checked Git whitespace. No real host disk or firmware
operation was performed.

## Continued VM validation

Windows 11 Pro now installs and logs into the disposable UEFI/TPM VM. The lab agent
responds, the native Windows application renders, and the preservation sentinel is
recorded in `../validation/windows11-vm-baseline.json`. Defender remains enabled.
Versioned, checksum-checked payloads update tests without replacing credentials,
discarding the VM or overwriting a locked executable.

The full Windows suite discovered and executed 594 tests, all passing after correcting
two outdated test expectations. The result and exact payload/executable hashes are in
`../validation/windows-tests-verified.json`. Fedora KDE 44's publisher checksum and actual media layout were checked,
and its read-only Windows preparation plan was recorded. Preparation then succeeded,
Windows rebooted with its sentinel intact, and the internal carrier reached the Fedora
KDE live desktop. Anaconda then completed installation, and the installed system
booted and accepted the temporary lab account. Its root is `/dev/sda7[/root]`, Btrfs,
with kernel `6.19.10-300.fc44.x86_64`. Its storage actions
were checked before starting: the existing EFI is reused and new Linux filesystems
are created in the reserved region. The resulting GRUB menu includes Windows Boot Manager.
The Windows `bootmgfw.efi` SHA-256 also matches its pre-installation value exactly.

## Confirmed preservation

- Fedora KDE 44 now has real preservation and installer-cleanup evidence:
  Windows booted after installation, the native app detected installed Linux and removed
  only its 4 GiB carrier, and both systems subsequently booted with unchanged sentinels.
  The Linux boot/root GUIDs and sizes stayed intact; Windows compacted GPT slot numbers,
  so installed root is now `/dev/sda5[/root]`, with the same persistent partition UUID.
  Microsoft and Fedora EFI directories remain, the USBless directory/entry are absent,
  and the Windows EFI loader hash is unchanged. See `../validation/fedora-kde-44-preservation.json`.
## Unfinished

- Offline ext4 shrink passed real VM loop-disk fixtures directly and inside LUKS2,
  preserving sentinels and neighboring data, saving GPT/LUKS backups and checking
  refusal/dry-run guards. The 64 shared Bash regressions and seven new boundary checks
  passed after implementation. This does not establish an end-to-end live-environment
  transition or installed-OS boot following ext4 shrink; see `OFFLINE-EXT4.md`.
- Linux ownership-based cleanup passed loop-disk and EFI-file fixtures, including identity,
  mounted-volume, ambiguous/foreign firmware and legacy-plan refusals. The native interface
  now reviews a structured removal plan, requires both-system and final consent, and
  supports Konsole. Sixteen Qt tests passed; the consent test was subsequently extended
  to invalidate confirmation if the reviewed target changes and passed on its own.
  Phone/tablet/desktop and Portuguese preview screenshots were inspected after fixing
  a below-fold confirmation. These previews are explicitly sample data, not installations.
- Real Linux installer/firmware cleanup and the remaining coverage acceptance criteria in
  `PARITY-PLAN.md` remain unfinished.

## Preserved local evidence

The test VM is active. Its disk, UEFI variable store, TPM state, serial/QEMU logs and
screenshots remain in `.lab/vms/windows-base/`. Downloaded tools and media remain in
`.lab/`; these files and compiled outputs are intentionally excluded from Git.
Reuse them when resuming. Do not discard the VM or restart completed downloads.

Next work: Linux offline ext4 shrink and ownership-based cleanup, then the remaining
matrix in `COVERAGE.md`. Reuse the completed Fedora case and Windows suite.
Do not push or clean up the lab until the requested acceptance work is complete.
