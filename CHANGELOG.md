# Changelog

Notable changes to HD-EMG Visual Inspector are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 0.3.0 - 2026-12-9

### Added

- Persistent application preferences, restored when the application
  is launched again.
- GAM signal inspection and synchronization-event identification for the
  14-channel biomechanical acquisition module, including threshold-based
  detection and manual event adjustment.
- Batch detection of GAM trigger and feedback events.
- GAM trigger and feedback event fields in the workbook, plus feedback-signal
  and event metadata in CKC exports when the GAM file is located.

### Changed

- Workbooks now require `Gam Filename` and `Gam Sync Events` columns in
  addition to the existing trial and EMG fields. `Gam Filename` may be blank
  when the acquisition software BP saves a matching GAM file beside the EMG
  recordings or when there is no GAM file indeed.
- GAM recordings can be loaded from the subject's `gam` folder using the
  workbook filename (in this case recordings come from the Matlab interface), 
  or from the EMG trial folder using the `_AUX_raw` naming pattern determined 
  by BP for trial inspection and batch GAM synchronization.
- The application has separate controls for probe-level H-SYNCH events and GAM trigger/feedback events.

## 0.2.0 - 2026-11-13

### Added

- Windows installer with a Start menu entry, optional desktop shortcut,
  and uninstaller.
- Support for BAM probes with 64 channels per probe, alongside
  MEACs probes with 32 channels per probe.
- Inspection and manual correction of synchronization events for
  individual probes.
- Batch synchronization-event detection with per-trial feedback.
- Direct trial loading from the batch-processing report.
- Batch export of recordings and metadata for DEMUSE, with a
  generated MATLAB CKC reader.

### Changed

- Updated signal rendering to use images.
- Improved Windows startup performance.
- Expanded documentation for synchronization and batch export.

### Fixed

- Addressed the blank interface encountered on the first Windows launch.
