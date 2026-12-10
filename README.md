Here is a starter `README.md` for **ThorClean** built with **C# (.NET)**, structured around safe installer execution, process tracking, and non-destructive cleanup.

```markdown
# ThorClean

A lightweight Windows utility built with **C# (.NET)** that runs heavy software installers and automatically cleans up (or recycles) the installer file once setup finishes—freeing gigabytes of disk space without manual hunting in `Downloads`.

## Why ThorClean?

Large Windows installers (games, CAD/3D suites, SDKs, enterprise tools) often take tens of gigabytes and remain on disk long after installation is complete. ThorClean streamlines the lifecycle:

1. **Point to an installer** (`.exe` or `.msi`) or launch it through ThorClean.
2. **Track setup completion** rather than assuming the first process exit means installation is done.
3. **Verify & reclaim space** by moving the installer to the **Recycle Bin** by default (or deleting permanently when explicitly configured).

## Planned Features

* **Safe Cleanup Modes:** Move to Recycle Bin by default so users can recover a large installer on slow/metered connections; optional permanent delete or keep/archive flag.
* **Process & Exit-Code Awareness:** Monitors the installer process, waits for child/elevated setup workers to settle, and checks exit codes before touching the installer file.
* **File-Lock & Pre-Flight Checks:** Verifies the installer is not locked by another process or pending a reboot before removal.
* **Space Reclaimed Report:** Logs the exact bytes freed and displays a clear completion summary.
* **CLI + Desktop UI:** Core engine designed so it can run from the command line or behind a native Windows UI.

## Tech Stack

* **Language & Runtime:** C# on .NET (Windows)
* **Process & File APIs:** `System.Diagnostics` (`Process`), `System.IO`, and Windows shell/restart-manager helpers where needed
* **Testing:** Unit tests for lifecycle state transitions, path validation, and dry-run/safe-delete guards

## Getting Started (Scaffold)

### Prerequisites
* Windows 10 / Windows 11
* .NET SDK installed

### Build & Run
```bash
dotnet restore
dotnet build
dotnet run -- --help

```

## Project Structure

```text
ThorClean/
├── src/
│   ├── ThorClean.Core/      # Installer runner, process tracker, cleanup & safety rules
│   └── ThorClean.Cli/       # Command-line entry point (UI project can plug into Core)
├── tests/
│   └── ThorClean.Core.Tests/
├── README.md
└── LICENSE

```

## Safety & Edge Cases to Handle

* **UAC / Elevation Handoffs:** Many installers hand off work to an elevated child process and exit early—never delete based solely on the initial launcher exiting.
* **Failed or Cancelled Installs:** Do not delete the installer when setup fails, is cancelled, or leaves active locks/pending reboots.
* **Antivirus Heuristics:** Utilities that launch executables and remove files can trigger false positives—test thoroughly and sign release builds when distributing.

## Roadmap

* [ ] Core CLI prototype: launch installer, wait for completion, dry-run mode, and Recycle Bin cleanup
* [ ] Child-process & lock detection for multi-stage installers
* [ ] Optional Windows Explorer context-menu integration ("Install & Clean with ThorClean")
* [ ] Desktop UI with progress/status feed and space-saved summary

```

<FollowUp label="Want me to scaffold the initial C# console project structure and code?" query="Scaffold the initial C# (.NET) project structure and starter code for ThorClean's installer runner and safe-cleanup engine."/>

```
