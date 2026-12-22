# Changelog

## 0.3.2 — 2026-12-22

### Changed
- The Epson Perfection 4870 Photo is now `supported`: prescans and full
  transparency scans confirmed by its owner (#10). It is installed by default.
- `install` registers connected scanners first, so `run` prefers them when no
  scanner is switched on yet.

### Fixed
- The SANE section of reports lists only scanners: no stray binary data
  printed by SANE backends, and no network devices or cameras (#10).

## 0.3.1 — 2026-12-22

### Added
- Experimental catalog entry for the Epson Perfection 4870 Photo (`04b8:0128`),
  generated from Epson's Windows driver (#10).

### Fixed
- `report` and `try-scanner` no longer crash when a tool such as `scanimage`
  prints text that is not valid UTF-8 (#10).

## 0.3.0 — 2026-10-30

### Added
- Experimental catalog entries for more Epson scanners that SilverFast 9
  supports on Windows 10/11, generated from Epson's Windows drivers (not yet
  confirmed with hardware; installed only when connected).
- `sfl-report.py --driver-ids` and `--draft-only`: list the USB IDs a driver
  package covers and build a catalog entry without the scanner attached.
- Packaging: AUR packages (`silverfast-linux`, `silverfast-linux-bin`) and a
  Flatpak (`io.github.sepgh.silverfast_linux`) built on Flathub's Wine, with
  a first-start setup dialog.

### Changed
- `install` does not write a desktop entry inside a Flatpak.
- `run` refreshes the prefix's `sti.dll` when the installed one changed, so
  upgrades no longer need a re-install for that.

### Fixed
- `sti.dll` no longer picks up native hardening flags from the build
  environment (Flatpak/distro `CFLAGS`), which made it import `libssp-0.dll`
  and stopped SilverFast from starting. The build now fails if `sti.dll`
  imports anything Windows does not provide.

## 0.2.0 — 2026-10-28

### Added
- **Scanner catalog** (`models/*.json`): every scanner is a data file with its
  USB ID, driver download, pinned SHA-256s, interpreter, firmware and registry
  values. Format: [models/README.md](models/README.md).
- `silverfast-linux scanners`: list the catalog and connected scanners.
- `silverfast-linux drivers`: driver sources for a scanner — the catalog and
  the Microsoft Update Catalog (searched by USB hardware ID); `--download`
  fetches an entry.
- `silverfast-linux report`: scanner report for adding support (system, USB
  descriptors, SANE, analysis of the vendor's Windows driver) ending with a
  draft catalog entry.
- `silverfast-linux try-scanner` (experimental): try an unsupported scanner in
  SilverFast with full USB logging and get a report with the session logs.
- GitHub issue templates for new scanners and bugs;
  [docs/adding-a-scanner.md](docs/adding-a-scanner.md).
- `install --scanner ID` and `run --scanner ID`.

### Changed
- `install` sets up every supported model plus any connected catalog scanner.
- `silverfast-usbd` takes `--device`, `--name` and `--firmware` and reads
  endpoints from the USB descriptors; it no longer has a built-in model table.
- `udev` generates rules for all catalog scanners (the static rules file is gone).
- `doctor` checks each installed scanner.

### Upgrading
Install the new release, then run `silverfast-linux install
--accept-vendor-licenses` again (cached downloads, about two minutes).

## 0.1.0 — 2026-10-27

First release: SilverFast 9 under Wine with the Epson Perfection V600.
- `sti.dll` replacement for Wine's still-image layer.
- `silverfast-usbd` Linux USB helper with automatic V600 firmware loading,
  reached over a Unix socket (Wine Staging) or token-protected loopback TCP.
- `silverfast-linux install | run | doctor | udev | uninstall`.
