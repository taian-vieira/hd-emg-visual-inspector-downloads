# HD-EMG Visual Inspector

A desktop application for inspecting high-density surface EMG recordings from **MEACs (32-channel)** and **BAM (64-channel)** probes, inspecting **GAM biomechanical recordings**, identifying synchronization events, and recording channel-quality decisions in an Excel workbook.

Developed by **Taian Martins Vieira**, **LISiN — Politecnico di Torino**.

This public repository provides application downloads, documentation, and release history. The source code is maintained in a separate private repository.

## Downloads and installation

Download the application and the updated **illustrated PDF user guide** from the [Releases page](https://github.com/taian-vieira/hd-emg-visual-inspector-downloads/releases).

| Platform | Release | Download |
| --- | --- | --- |
| macOS Intel (`x86_64`) | 0.3.0 | `HD-EMG-Visual-Inspector-0.3.0-macOS-Intel.dmg` |
| Windows x64 | 0.3.0 | `HD-EMG-Visual-Inspector-0.3.0-Windows-x64-Setup.exe` |

**The features described below reflect v0.3.0 for Windows and macOS.** GAM processing and persistent preferences are new in this version. Earlier releases remain available.

The packaged application includes its Python runtime and dependencies. **Python, Flet, Flutter, and development tools are not required.** Public downloads do not require an invitation to the private source repository.

### Windows

1. Download the **Windows x64 Setup.exe** installer from the appropriate release.
2. Run the installer and follow its instructions.
3. Launch **HD-EMG Visual Inspector** from the Start menu or the desktop shortcut, if selected during installation.
4. Click **Open** and select the workbook in your data folder.

**Known limitation:** The first application launch after restarting Windows may take noticeably longer than subsequent launches. A **Starting…** indicator is displayed during initialization. Startup performance remains a subject for future improvement.

### macOS

1. Download and open the **macOS Intel DMG**.
2. Drag **HD-EMG Visual Inspector** onto the **Applications** shortcut.
3. Eject the mounted disk image and launch the app from **Applications**.
4. Click **Open** and select the workbook in your data folder.

The v0.3.0 package has been tested by the developer on an **Intel Mac** running macOS 26.6.2. It is not a universal build; compatibility with Apple Silicon has not been validated.

The Mac application is not yet signed with a Developer ID certificate or notarized. If macOS prevents it from opening, send the exact message to the developer so the cause can be checked.

### User guide and example data

Download the **updated PDF user guide** as a separate attachment on the release page. It provides illustrated instructions for inspection, synchronization, channel decisions, saving, and keyboard shortcuts.

Example data are shared separately by the developer. The example dataset contains a workbook with the full trial table, but recordings for **six trials only**. See the guide for the included subjects and trials. Selecting other rows is expected to report missing recordings. Preserve all subject, recording-folder, and file names, and use a copy of the workbook when testing changes.

**Participant workbooks and raw recordings are not included in the GitHub downloads.**

## New in v0.3.0

- **GAM synchronization:** inspect trigger and feedback signals, adjust the detection threshold, edit events, and process trials in batch.
- **Persistent preferences:** restore previously saved application preferences when reopening the app, including visualization and GAM-processing settings.

Preferences are stored separately from the workbook. **Saving preferences does not save channel decisions or synchronization events:** use the main **Save** button to write those changes to the workbook.

**Updating an existing workbook:** All twelve columns listed below are required. If your older workbook lacks **Gam Filename** or **Gam Sync Events**, add these headers to row 1. Their cells may remain blank for trials without GAM data. Keep a backup before editing the workbook.

## Workbook and recordings

Keep participant data in a separate data folder, outside the installed application and any GitHub repository. The workbook must be inside the directory containing the subject folders:

```text
data/
├── workbook.xlsx
└── SubjectCode/
    ├── emg/
    │   └── DataFolder/
    │       ├── DataFolder_ProbeID_EMG_raw.sig
    │       └── DataFolder_ProbeID_AUX_raw.sig  (optional GAM file)
    └── gam/
        └── GamFilename.sig                     (optional MATLAB-interface GAM file)
```

The parent directory and workbook may have other names. Recording paths are resolved relative to the selected workbook, not to the application folder.

For each probe listed in `Sensors`, the application requires this exact pattern:

```text
<workbook directory>/<Subject Code>/emg/<Data Folder>/<Data Folder>_<probe>_EMG_raw.sig
```

For example, the synthetic values `Subject Code = ViTa`, `Data Folder = ViTa22052023_161753`, and `Sensors = M02BA1 M02BD4` require:

```text
data/ViTa/emg/ViTa22052023_161753/ViTa22052023_161753_M02BA1_EMG_raw.sig
data/ViTa/emg/ViTa22052023_161753/ViTa22052023_161753_M02BD4_EMG_raw.sig
```

The acquisition system creates the folder and file names automatically. Match folder names, probe identifiers, and capitalization exactly.

### Workbook columns

Use an `.xlsx` workbook. The application selects the sheet named exactly **EMG**, if present; otherwise, it uses the first worksheet. Put headers in row 1 and one trial per subsequent row.

All twelve columns below must exist, in any order. Header matching ignores capitalization, leading/trailing whitespace, and repeated whitespace between words. Duplicate headers after normalization are rejected. Extra metadata columns are permitted and displayed in the details panel.

| Required header | Content |
| --- | --- |
| Subject Code | Text matching the subject folder, e.g. `ViTa`. Store numeric-looking codes as text. |
| Trial Number | Trial identifier. Rows without a subject code or trial number are skipped. |
| Trial Comment | Optional descriptive text; the column itself is required. |
| Data Folder | Text matching the recording subfolder, e.g. `ViTa22052023_161753`. |
| Gam Filename | Required column; its cell may be blank. If filled, enter the GAM file name without `.sig`; the file is expected under `<workbook directory>/<Subject Code>/gam/`. If blank, trial inspection and batch GAM synchronization look for a file matching `*_AUX_raw*` in the EMG trial folder. |
| Sensors | Probe identifiers separated by spaces, e.g. `M02BA1 M02BD4`; their order determines concatenated channel numbering. |
| Electrodes Order | One-based acquisition-channel numbers in display order, entered as text. Supports space-separated numbers and MATLAB-style ranges such as `1:32` or `32:-1:1`. |
| Grid Columns | Positive integer number of grid columns. The electrode count must be divisible by this number. |
| EMG Chs to Interpolate | Blank or one-based acquisition-channel numbers, separated by spaces or commas, e.g. `3 7 12`. Ranges are not supported here. |
| EMG Chs to Exclude | Blank or one-based acquisition-channel numbers, separated by spaces or commas. Ranges are not supported here. |
| EMG Sync Events | Stored trigger events as JSON text, grouped by the probe identifiers used in `Sensors`. |
| Gam Sync Events | Stored GAM `trigger` and `feedback` event sample indices as JSON text. |

`Electrodes Order` fills each display column from top to bottom, then advances to the next column. Channel IDs must exist in the loaded recordings. With two 32-channel probes, the first probe supplies channels 1–32 and the second supplies 33–64. Decision columns use those acquisition-channel IDs, not positions in the reordered display. Keep interpolation and exclusion lists disjoint.

### Supported recording assumptions

The current reader expects headerless binary `.sig` files containing **little-endian unsigned 16-bit values**, arranged as successive samples of **32 channels per probe** (MEACs) or of **64 channels per probe** (BAM): see *https://recbioengineering.com/*. It assumes a sampling frequency of **2048 Hz** and applies the fixed conversion factor `2000 / 183 / (2**16 - 1)` mV per count after removing each channel's mean.

GAM files are also headerless little-endian unsigned 16-bit data, arranged as successive samples of 14 channels. The current reader applies the fixed conversion `1.77 - count × 13.37 / (2**16 - 1)` and assumes the same 2048 Hz sampling frequency. Verify these settings for recordings made with a different acquisition configuration.

These acquisition settings are fixed in the application; additional workbook metadata does not override them. Other acquisition formats require explicit code adaptation and validation. Multiple probe files should be synchronized; if their lengths differ, only the length of the shortest file is read from each.

## Inspection workflow

1. Click **Open** and choose the workbook.
2. Select a subject and trial from **Load trial**.
3. Inspect the grid using **Processing** and **Visualization**: monopolar or differential signals, optional 10–400 Hz band-pass filtering, notch filtering off/50/60 Hz, amplitude scale, channel numbers, zoom, and pan.
4. Use **H-SYNCH** to inspect probe AUX signals and their synchronization events. Use **GAM** to inspect GAM trigger/feedback channels and adjust their event markers. The GAM dialog can also display another GAM channel.
5. In **monopolar** mode, use the channel controls to toggle interpolation or exclusion decisions. Assigning one removes the other for that channel.
6. Click **Save** to write pending decisions and synchronization events to the selected workbook.

Interpolation previews the mean of available surrounding grid electrodes, omitting neighbours marked for interpolation or exclusion. If no eligible neighbour exists, the original signal is retained. Differential signals are calculated between adjacent rows within each grid column.

**Save overwrites the opened workbook** and writes sorted, space-separated channel IDs into the two decision columns for edited trials. Keep a backup and close the workbook in Excel before saving. Save before opening another workbook or closing the application; decisions are not automatically saved. Trial switching within the same workbook retains pending decisions in memory.

Raw `.sig` acquisition files are never modified. Filtering and interpolation affect the display only. The batch DEMUSE export writes separate files containing raw samples from the selected intervals; it does not apply the display filters or interpolate channels.

### Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| **Ctrl+Z** (Windows) / **Cmd+Z** (macOS) | Toggle zoom; this is **not an undo command**. |
| **Ctrl+D** (Windows) / **Cmd+D** (macOS) | Toggle pan. |
| **D** | Select the differential spatial filter. |
| **M** | Select the monopolar spatial filter. |
| **↑ / ↓** | Change the amplitude scale. |
| **S** | Show or hide channel numbers. |

## Synchronization and batch processing

### Inspecting and correcting synchronization events

#### H-SYNCH: probe AUX events

Open a trial and use **H-SYNCH** to inspect the auxiliary trigger signal associated with each probe. Select the probe to display. Event markers and the event list show the identified changes in state. An optional EMG channel can be displayed alongside the auxiliary signal to help assess the recording.

Automatic detection uses a threshold to identify both rising and falling transitions; these are stored simply as events, without edge labels. Always inspect the results before using them to align recordings for export.

Mouse controls in the synchronization dialog:

- Left-click and drag horizontally to zoom in time. This does not add or remove events.
- Double-click to restore the full recording interval.
- Move the pointer over the plot to inspect its time position.
- Right-click near an event to remove it, or away from existing events to add an event at that instant. Zoom in when precise placement is needed.

Closing the dialog accepts its current event definitions and updates the active trial and workbook in memory. This also applies when dismissing the dialog with Escape or by clicking outside it, where allowed. Use the main **Save** button to write changes to the Excel workbook.

#### GAM trigger and feedback events

Use **GAM** to inspect the GAM recording associated with the selected trial. The default trigger and feedback channels are 6 and 5, respectively; these assignments and the automatic-detection threshold can be changed under **Processing → GAM Options**. Use the channel chips to show or hide trigger and feedback traces, and **Inspect GAM** to display another GAM channel.

In the GAM dialog, left-click to add or remove a trigger event, right-click to add or remove a feedback event, and left-click-drag to zoom in time. Double-click to restore the full interval. Scroll to adjust the relative detection threshold, then use the compute-events control to run automatic detection. Inspect detected events before using them for synchronization or export.

### Workbook synchronization information

The workbook requires `EMG Sync Events` for probe AUX events and `Gam Sync Events` for GAM events. EMG events are grouped by probe identifier. GAM events are stored under `trigger` and `feedback`. For example, an `EMG Sync Events` cell may contain:

```json
{"M01D34": [2048, 122880], "M01D35": [2176, 123008]}
```

```json
{"trigger": [2048], "feedback": [4096, 8192]}
```

The second example is for a `Gam Sync Events` cell.

All stored values are zero-based sample indices: sample 0 is the first sample. An event marks the first sample after a state change. The dialogs display event times in seconds. The same external trigger can occur at different sample indices in different probe recordings.

A blank `EMG Sync Events` or `Gam Sync Events` cell means automatic detection should be attempted during the corresponding batch process. If detection finds no transitions, the report shows empty lists for the affected channels. Inspect these recordings. Stored event data, including empty lists, are retained by later batch runs.

GAM event indices refer to samples in the GAM recording. The trigger list retains the first detected or manually defined trigger event; feedback may contain multiple threshold transitions.

### Batch synchronization detection

Use **HSync Aux** to process probe AUX events and **GAM Sync** to process GAM trigger and feedback events across the loaded workbook. Trials with stored results are retained; trials without stored results are processed automatically.

The bottom sheet reports the results and any unavailable directories or recordings. Its header remains fixed while the trial list scrolls. Use the load button beside a trial to open it for inspection and correction.

Batch detection updates the workbook in memory. Use **Save** to save the workbook to retain the results on disk.

### Batch export for DEMUSE decomposition

The decomposition export reorganizes recordings beneath a common export folder, with one subfolder per subject and the trial files directly inside each subject folder. This prepares the recordings for the DEMUSE batch-decomposition workflow using the supplied MATLAB CKC reader.

Each exported trial contains a binary `.sig` recording and a matching `.mat` metadata file. A MATLAB reader named `CKC_reader_<workbook_name>.m` is placed in the common export folder.

When a GAM file is found through the workbook's `Gam Filename` entry, the metadata also includes the feedback-channel signal and feedback event indices relative to the GAM trigger event. The current CKC exporter does not yet use the `_AUX_raw` fallback when `Gam Filename` is blank; in that case, GAM feedback metadata are omitted even if such a file is present beside the EMG recordings.

For trials with several probes, their channels are joined into one recording in the order specified in `Sensors`. Stored events determine the interval taken from each probe:

- Two or more events: begin at the first event and stop before the second event.
- One event: begin at that event and continue through the available recording.
- No events: begin at sample zero.

The exporter retains the same number of time samples from every probe, using the shortest available interval. Each probe can begin at a different original sample index. The alignment assumes that their first events represent the same external transition. Without usable events, retaining equal lengths alone does not establish synchronization.

Metadata describe acquisition scaling, sampling frequency, recording dimensions, subject and trial information, sensor identifiers, electrode arrangement, and channel interpolation and exclusion decisions.

The exported samples retain the original signal values within the selected intervals. The CKC reader preserves those signals; it does not interpolate channels. Interpolation decisions are supplied as metadata so that the reader can be amended to apply them if required. Channel exclusion is likewise recorded as metadata; do not assume that flagged channels have been removed from the binary recording. Display filters and spatial-filter settings are not applied by this raw-data export.

The interface prepares the files; DEMUSE performs the decomposition separately. The original acquisition files remain unchanged.

Recommended workflow:

1. Load the workbook and run batch synchronization detection.
2. Review the report and inspect trials needing correction.
3. Close each inspection dialog to accept its events, then save the workbook.
4. Run the decomposition export and review its report.
5. Use the supplied CKC reader for the exported recordings in DEMUSE.

## Reporting a problem

Contact **taian.martins@polito.it** with the application version, operating system, processor architecture if known, the steps that caused the problem, and the exact error message or a screenshot.

Do not post participant workbooks, raw recordings, or screenshots containing identifying information in public issues. If a data sample is needed for troubleshooting, arrange how to share it separately with the developer.

## Release history

See the [CHANGELOG](CHANGELOG.md) for version-by-version changes and the [Releases page](https://github.com/taian-vieira/hd-emg-visual-inspector-downloads/releases) for downloads.

Version **0.3.0** provides a **Windows x64 installer** and a **macOS Intel DMG**.

## Licence

This software is distributed under the [MIT License](LICENSE).
Third-party dependencies retain their respective licences.
Participant workbooks and raw recordings are not covered by this software licence.
