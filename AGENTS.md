# Agent instructions

You are helping a user dual-boot Windows and Linux **without a USB stick**, using this repo.

Read these first: `llms.txt` (one-file brief), `SKILL.md` (when/how to use), `docs/SAFETY.md`.

## Before anything

1. Run `usbless-dualboot probe` (read-only) and show the user the result.
2. Run `usbless-dualboot plan ...` and show the exact sizes/partitions. Get confirmation.
3. Do **not** run any mutating phase (`shrink`, `stage`, `repair-carrier`, `cleanup`, `boot`, `windows`, `secureboot`) until
   the plan is confirmed.

## Rules

- Resolve device names from `probe --json`; never hardcode `/dev/nvme0n1pX`.
- Mutating phases need root: run them in a **visible terminal** so the user types the password;
  never capture or transmit the password.
- Back up GPT and the LUKS header before any partition/encryption change (the tool does this).
- Shrink order is filesystem -> LUKS -> partition. Never the reverse.
- If Windows may be BitLocker/Device-Encryption encrypted, warn the user to have the 48-digit
  recovery key before changing Secure Boot keys or state.
- If Secure Boot blocks an unsigned loader, disabling it in firmware can help. It does not
  repair filesystem or partition damage; inspect `docs/RECOVERY.md`.

## Direction `add-windows` (proven)

`probe` -> `plan --add windows --iso ... --linux-new-size ... --write` -> `shrink` ->
reboot -> `stage` -> `boot --installer` -> (install Windows) -> `boot --restore` ->
`windows --add` -> `secureboot --prep` -> (Setup Mode) -> `secureboot --enroll` ->
(enable Secure Boot) -> `secureboot --verify`.

## Direction `add-linux` (beta)

`plan --add linux --iso ... --write` -> `stage --os linux` -> `boot --installer`.
Uses GRUB loopback from an internal FAT32/exFAT carrier. Distro support is best-effort; the
generated GRUB is unsigned, so Secure Boot must be off or the GRUB signed first.

## Machine-readable interface

- `probe --json` for detection.
- `plan` writes the config used by later phases (`--write`).
- All phases accept `--dry-run` where meaningful and exit non-zero on failure.
- Use `doctor --json` before storage operations, `verify --sha256` for publisher verification,
  `status --json` across reboots, and `guide` for the installer choices tied to the plan.
- Use the same `USBDB_CONFIG` in all phases. Non-root `plan --write` saves a local file;
  root uses `/var/lib/usbless-dualboot/config.json` by default.
- An interrupted shrink/stage blocks retry. Inspect the actual disk and backups before
  clearing `phase_in_progress`. Never reset a completion marker to repeat a destructive phase.
- `boot --cancel` removes BootNext only. `cleanup --installer-only --dry-run` reviews
  removal of a carrier with a saved ownership record. Mutating cleanup additionally needs
  `--confirm-both-booted`; it retains recovery metadata and does not grow OS filesystems.
  Never infer ownership from a label or reset an interrupted phase to retry cleanup.
- For a completed owned exFAT Linux carrier that Casper cannot discover, review
  `repair-carrier --dry-run [--iso VERIFIED-RELOCATED-SOURCE]`. Actual NTFS migration
  needs `--confirm-rebuild-installer`; it preserves GPT/OS/EFI and completed phases.
  Do not repeat stage or clear a repair interruption marker. See `docs/RECOVERY.md`.
- This Bash CLI runs on Linux. The Windows-native implementation is under `platforms/windows`.
  Validation results must remain specific to the platform, release and tested operation.

## Docs write rules

The docs index is `docs/README.md`: it owns doc status, ownership and
precedence (code and live tool output > current runbook > plan > archived
snapshot). A doc with no status header, date or index row is unverified.

- One canonical owner per fact. Validated versus pending coverage is owned by
  `docs/COVERAGE.md`; README, `llms.txt` and release notes point there and
  never restate results, counts or pending lists. Windows-platform facts are
  owned by `platforms/windows/README.md` and never merged into Linux claims.
- A new doc needs, in the same PR: an index row in `docs/README.md`, a
  `Status:` header, an owner line, and a supersedes or expiry line. No new
  top-level doc when an existing canonical doc owns the topic.
- Snapshots (handoff, session status, audit, dated plan) are born historical
  with a date in the title. When the session ends, archive them under
  `docs/archive/` with a banner and a pointer stub at the old path. Never
  label a dated snapshot `Status: current`, and never point README or
  `llms.txt` at one as current status.
- Entry points (README, `llms.txt`, this file) point at the docs index and
  `docs/COVERAGE.md`, never at a dated snapshot.
- `SKILL.md` and `integrations/cli-anything/SKILL.md` are agent-loaded
  skills, exempt from status headers; `docs/case-studies/TEMPLATE.md` is a
  copy template. `docs/validation/` records are evidence, not guidance, and
  are never hand-edited to match a doc claim.
- Fix or flag a wrong doc in the PR that found it.
