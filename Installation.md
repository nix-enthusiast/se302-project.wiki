# Installation

## System requirements

| Requirement | Detail |
|---|---|
| Operating system | Windows 10 or Windows 11, 64-bit |
| Java runtime | **Not required.** The installer bundles its own JDK 21 runtime. |
| Disk space | Approximately 200–300 MB after installation |
| Privileges | Administrator rights are required during installation (standard Inno Setup requirement) |

## Installing AESS

1. Download `AESS-Setup-1.0.0.exe` from the [Releases page](https://github.com/nix-enthusiast/se302-project/releases).
2. Double-click the installer. Windows may show a User Account Control prompt — click **Yes**.
3. Follow the setup wizard. The default installation folder is:
   ```
   C:\Program Files\AESS\
   ```
4. On the **Additional Tasks** page you can optionally create a desktop shortcut (unchecked by default).
5. Click **Install**, then optionally tick **Launch AESS** and click **Finish**.

The installer also registers an entry in **Apps & Features** (Settings → Apps) for clean removal.

## Uninstalling

Open **Settings → Apps** (or **Control Panel → Programs and Features**), find **Automated Exam Scheduling System**, and click **Uninstall**. Alternatively, run `Uninstall AESS` from the Start menu folder.

Uninstalling removes the program files but does **not** delete your saved timetable files or application data (see below).

## File locations

| Location | Purpose |
|---|---|
| `C:\Program Files\AESS\` | Application binaries, bundled runtime, offline Help, sample files. Read-only for standard user accounts — do not save output files here. |
| `%LOCALAPPDATA%\AESS\` | Application data and log files written at runtime. |
| `%USERPROFILE%\Documents\` | Default folder that the Save and Export dialogs open in. You can choose any writable folder. |

The offline Help manual is bundled at `C:\Program Files\AESS\docs\help\index.html` and is also accessible from inside the application at **Help → AESS Help**.

Sample input files are bundled at `C:\Program Files\AESS\samples\` and can be used as templates.

## Portable app image

If you built AESS from source, a portable (no-installer) app image is available at `target\jpackage\AESS\AESS.exe` after running the packaging script. This image requires no installation but must be run from its own directory so the bundled runtime and Help files are found correctly.
