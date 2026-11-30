<div align="center">

# Dropit Filer: Automated Rule-Based File Organizer Windows 10 & 11

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://limuelrotante11212006.github.io/dropit-filer/)

[![installs](https://img.shields.io/badge/INSTALLS-1.2K-ec4899?style=social&labelColor=0d1117)]() [![release](https://img.shields.io/badge/RELEASE-STABLE-2ea44f?style=social&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/CHECKS-GREEN-2ea44f?style=social&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/LICENCE-POSTGRESQL-f472b6?style=social&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-SCRIPT-db2777?style=social&labelColor=0d1117)]()

</div>

---

Dropit Filer is a background agent and tray utility for Windows 10/11 that monitors downloads, desktop, and user-defined inbox folders, then routes each incoming file into a rule-based destination tree according to extension, extension class, creation date, or filename token. Its declarative JSON rule engine evaluates matches in explicit priority order with deterministic conflict resolution, a dry-run preview, and configurable collision policies covering rename, skip, overwrite, and quarantine. The installer bundles the watcher agent, the `dropitctl` command-line helper, starter profiles, and a shell extension for ad-hoc routing, while profile export and import support version-controlled or scripted deployment across workstations. Files are debounced against incomplete writes before evaluation, unmatched items fall through to a configurable catch-all policy, and machine-wide class maps plus Group Policy overrides give administrators centralized control over routing behavior.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Rule Precedence Engine**, evaluates rules top-down by explicit priority value and stops at the first match, with a visible dry-run preview so intended moves can be reviewed before any file is touched.

- **Extension and Class Matching**, maps `.pdf`, `.docx`, `.psd`, `.cr2` and similar extensions to semantic classes (Documents, Images, Raw, Archives) via an editable map file, letting a single rule cover a whole family of formats.

- **Date Token Paths**, expands `%Y`, `%m`, `%d`, and `%Y-%m` tokens into destination paths based on file creation or last-write timestamp, producing automatically partitioned archive trees without manual folder creation.

- **Filename Token Splitting**, extracts prefixes and suffixes using configurable delimiters to route files whose names encode project, client, or version identifiers into matching destination branches.

- **Inbox Debounce**, waits for stable file size and closed write handles before moving, avoiding partial moves of files still downloading and preventing truncated transfers into destination folders.

- **Collision Policy**, chooses between rename-with-suffix, skip, overwrite, and move-to-conflict-folder when a destination name already exists, applied independently per rule so quiet folders can skip while archives rename.

- **Profile Export and Import**, serializes the active rule set to JSON for backup, sharing across machines, or scripted deployment through the `dropitctl` helper.

- **Shell Integration**, adds a "Send to Dropit" context menu entry and a tray drop target that applies ad-hoc rules without switching the active profile, plus global hotkeys to pause watchers, trigger a one-shot scan, and toggle dry-run preview.

- **Dry-Run Validation**, reports intended matches and destination paths for an entire folder without modifying the file system, and surfaces profile schema errors before a reload silently halts rule evaluation.

## How It Works

Dropit Filer operates as a persistent background agent paired with a system-tray interface. On launch, the agent registers file system watchers against each configured inbox path, including the default Downloads and Desktop locations and any user-defined folders. Incoming files are held until write activity settles, at which point the rule engine evaluates them against the active profile.

Rules are declarative and evaluated in strict priority order. The first matching rule determines the outcome, and evaluation stops there, so precedence is explicit and reproducible rather than dependent on registration order. Each rule can match on file extension, an extension mapped to a semantic class such as Documents, Images, or Archives, a date token derived from the file's creation or last-write timestamp, or a filename token extracted by configurable delimiters. Destination paths support date-token expansion, letting the engine build partitioned folder trees such as year and month subfolders automatically.

When a destination is resolved, the agent applies the profile's collision policy. Existing names are handled by renaming with a numeric suffix, skipping the move, overwriting, or routing the file to a conflict folder for manual review. Files that match no rule fall through to the profile's catch-all behavior, which either leaves them in place or moves them to a holding folder. Every action is written to a rolling daily log, and match statistics are tracked per rule so profiles can be tuned over time.

Profiles are stored as human-readable JSON under the user application data directory, with a machine-wide extension-to-class map and administrator-pushed policy overrides taking precedence where present. The active profile can be exported for backup or transferred between machines, and a companion command-line helper supports validation, dry-run previews, and one-shot scans of existing folder backlogs. A dry-run mode prints intended moves without touching the file system, which is useful before applying a new or revised profile.

The tray agent exposes global hotkeys for pausing and resuming all watchers, triggering an immediate one-shot scan, toggling dry-run preview, and opening the active profile in the rule editor. Shell integration adds a context-menu entry and a tray drop target, so individual files can be routed through the loaded profile without switching rules or opening the main window.

## Compatibility

Dropit Filer is built for the Windows desktop and integrates directly with the file system events and shell surfaces of the operating system. The compatibility matrix below reflects the configurations validated during release testing; environments outside these bounds may still operate correctly but are not covered by the standard support profile.

| Component | Minimum | Recommended | Notes |
|---|---|---|---|
| Operating system | Windows 10 21H2 (build 19044) | Windows 11 23H2 or later | 64-bit editions only; ARM64 runs under emulation with reduced watcher throughput |
| Architecture | x64 dual-core, 1.0 GHz | x64 quad-core, 2.0 GHz | Rule evaluation is single-threaded per watcher; multiple inboxes benefit from additional cores |
| Memory | 2 GB | 4 GB or more | Increases with the number of active profiles and the size of the preview cache |
| Display | 1024x768 at 100% scaling | 1920x1080 at 125% scaling | Tray UI and rule editor honor per-monitor DPI awareness |
| Storage | 120 MB for the install plus profile space | 500 MB on SSD, with a separate volume for archive targets | Rule profiles and logs are lightweight; archive destinations dominate footprint |
| File system | NTFS on watched and destination volumes | NTFS with long paths enabled; ReFS supported for archive volumes | Watchers rely on change notifications that are unreliable on FAT32 and some network shares |

**Shell and system integration.** Dropit Filer registers a per-user context menu entry for "Send to Dropit," a tray drop target, and optional global hotkeys. These surfaces require an interactive desktop session; the headless service mode omits shell integration by design. Explorer must be restarted or the user session re-established after installation for the context menu to appear.

**Watched folder support.** Local NTFS volumes receive full change-notification coverage. Mapped drives and UNC paths are supported for one-shot scans and for watchers, though SMB latency affects debounce timing and metadata lookups used by date-token rules. Cloud-synced folders that expose placeholder files are evaluated against their on-disk metadata; hydration state is not inspected.

**Profile and policy compatibility.** Rule profiles are forward-compatible within the same major version: a profile written by an older build loads in a newer build, with unknown fields preserved but ignored. Profiles authored by a newer build are rejected at validation time with a schema error rather than silently downgraded. Machine-wide class maps and Group Policy overrides pushed to the program data location supersede user profiles and are honored across all supported builds.

**Known constraints.** Very long paths beyond the configured limit are skipped and logged rather than truncated. Files held open by another process past the debounce window are retried once before being left in place. Antivirus real-time scanning can delay write-completion events; raising the debounce interval resolves the majority of such cases. Environments using folder redirection or non-standard shell folder locations should verify watched paths in the settings before enabling autostart.

## FAQ

### How do I make one rule take priority over another without reordering the whole profile?

Each rule in the profile JSON carries an integer `priority` field, with lower values evaluated first. Duplicate values fall back to the order in which rules appear in the file, so assign distinct priorities whenever precedence matters. Run `dropitctl --validate` against the profile to confirm it loads with the intended ordering before activating it.

### Can Dropit Filer process a backlog of existing files after installation?

Yes. A one-shot scan from the tray menu, the `--scan` flag, or the `hotkey_process_now` global shortcut evaluates every file currently present in a watched folder against the active profile. Pair the scan with `--dry-run` first if you want to review intended moves before any file is touched.

### What happens when two source files resolve to the same destination name?

The profile's collision policy governs the outcome: rename-with-suffix appends a counter, skip leaves the incoming file in the source folder, overwrite replaces the existing file, and move-to-conflict-folder isolates duplicates for manual review. The policy applies independently per rule, so quiet folders can skip while archive targets rename.

### Does the rule engine evaluate watcher events and one-shot scans identically?

Both paths run through the same precedence engine and profile schema, so a rule that matches during a manual scan will also match during live watching. The only behavioral difference is timing: watcher events respect the `debounce_ms` setting to wait for stable file size and closed write handles, while a one-shot scan evaluates files that are already at rest.

### How are extension classes resolved when a file type is not listed in the class map?

Unmapped extensions fall through to any rule whose match input is the raw extension or a regex on the filename. If no rule matches, the profile's catch-all policy decides whether the file stays in place or moves to a holding folder. Administrators can extend the machine-wide class map to cover additional types without editing individual profiles.

### Can I deploy a standardized rule set across multiple workstations?

Profiles serialized with `--export-rules` can be imported on another machine using `--import-rules`, and Group Policy or MDM-pushed overrides placed in the machine-wide policies path supersede user-level profiles. This lets administrators provision a consistent destination layout while still allowing per-user customization where policy permits.

### Why does a file stay in the source folder even though a rule appears to match it?

The most common causes are a missing destination folder, insufficient write access for the account running the agent, or an open write handle on the source file. Check the rolling logs for `MOVE_FAIL` entries at the file's timestamp, confirm the target path exists, and raise `debounce_ms` if the source is a browser download folder that briefly locks files after completion.

### Is telemetry collected by default?

No. Telemetry is opt-in and disabled unless explicitly enabled in `settings.json`. When active, it transmits only rule-match counters with no filenames, paths, or file contents included.

## Disclaimer

Dropit Filer performs deterministic file-system operations against user-designated folders, and its behavior is bounded by the rule profiles that are active at evaluation time. Because rule matching, path expansion, and collision handling all execute with the privileges of the account running the tray agent or the headless service, operators should validate profiles in dry-run mode before enabling live routing on directories that contain production data.

The utility modifies, moves, copies, or links files according to the loaded profile; it does not maintain a transactional journal that can reverse every operation after the fact. Where recovery matters, retain independent backups of source and destination volumes, and prefer the move-to-conflict-folder collision policy so that name collisions remain inspectable rather than overwritten. Group Policy and MDM overrides pushed to the machine-wide policies path supersede user profiles, so administrators should confirm which profile is actually authoritative before attributing observed behavior to a local configuration.

Dropit Filer is supplied as-is for organizational convenience, without warranty of fitness for a particular workflow or guarantee of uninterrupted operation across Windows builds. Rule evaluation depends on file-system metadata that can be stale, locked, or unavailable on network shares, and the utility does not attempt to interpret the contents of the files it routes. Users are responsible for confirming that automated sorting complies with any retention, classification, or records-management obligations that apply to the data on their systems.

Dropit Filer is an independent utility and is not affiliated with, endorsed by, or sponsored by Microsoft Corporation. Windows, Windows 10, Windows 11, and Explorer are trademarks of Microsoft Corporation. All other product and company names referenced in this documentation are the property of their respective owners.

## License

Dropit Filer is distributed under the MIT License, a permissive license that grants broad rights to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject to inclusion of the copyright notice and permission notice in all copies or substantial portions of the software.

### Grant of Rights

The license permits both private and commercial use of the Dropit Filer agent, the `dropitctl` helper, the starter profile set, and the shell extension. You may adapt the rule engine, extend the extension-to-class map, and embed the utility in internal deployment pipelines without additional authorization, provided the original copyright and license notices are preserved.

### Conditions

Redistributions of source code must retain the copyright notice, the permission notice, and this license text. Redistributions in binary form must reproduce the same notices in the documentation or other materials shipped with the distribution. Modified versions must carry prominent notices identifying the changes and may not misrepresent the origin of the software.

### No Warranty

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

### Limitation of Liability

Because Dropit Filer performs file move, copy, and link operations on watched folders, operators are responsible for validating rule profiles against representative data before deploying them to production volumes. Use the dry-run preview and the `--validate` flag to review intended behavior prior to activation.

### Attribution

Windows, Windows 10, Windows 11, and Explorer are trademarks of Microsoft Corporation. Dropit Filer is an independent utility and is not affiliated with or endorsed by Microsoft.