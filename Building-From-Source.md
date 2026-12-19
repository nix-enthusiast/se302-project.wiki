# Building From Source

## Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| JDK | 21 | Compile, test, `jpackage` |
| Maven | 3.9+ | Build lifecycle |
| Inno Setup 6 | `ISCC.exe` in PATH | Windows installer only |

The build does not require JavaFX to be pre-installed; the Maven dependencies in `pom.xml` pull in the JavaFX 21 modules automatically.

---

## Compile and run all tests

```bash
mvn clean verify
```

This compiles the project, runs all 203 JUnit 5 tests, and packages the JAR into `target/dist/aess-1.0.0.jar`. Expect the build to take 20–30 seconds on first run (dependency download) and under 30 seconds thereafter (the UI integration tests use a headless JavaFX toolkit).

A passing build ends with:

```
Tests run: 203, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

---

## Run the application in development mode

```bash
mvn javafx:run
```

This launches the full GUI using the JavaFX Maven plugin. The working directory is the project root, so `AppPaths` finds `docs/help/index.html` and the sample files relative to the source tree.

---

## Build the Windows installer

The installer build is a four-stage PowerShell script. Run from the repository root in PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File installer\build-installer.ps1
```

**Stages:**

1. **Maven** — `mvn clean verify` (or `mvn clean package -DskipTests` with `-SkipTests`).
2. **jpackage** — creates a self-contained app image with a bundled JDK 21 runtime at `target\jpackage\AESS\`. JavaFX modules are included if the JDK exposes them (e.g., Liberica Full or Zulu FX), otherwise the Maven-downloaded JavaFX JARs are used.
3. **Copy assets** — copies `docs\help\`, `assets\AESS.ico`, and `samples\` into the app image.
4. **Inno Setup** — compiles `installer\aess-installer.iss` and writes the installer to:
   ```
   target\release\AESS-Setup-1.0.0.exe
   ```

The script searches for `ISCC.exe` in `%ProgramFiles(x86)%\Inno Setup 6\`, `%ProgramFiles%\Inno Setup 6\`, `%LOCALAPPDATA%\Programs\Inno Setup 6\`, and in `PATH`. Install [Inno Setup 6](https://jrsoftware.org/isinfo.php) if it is not present.

---

## Build the source archive

Creates a clean ZIP from the committed HEAD (no build artifacts):

```powershell
powershell -ExecutionPolicy Bypass -File installer\create-source-zip.ps1
```

Output: `target\release\AESS-1.0.0-source.zip` (~202 KB).

The ZIP root is `AESS-1.0.0-source/` and contains: `.github/`, `assets/`, `docs/`, `installer/`, `samples/`, `src/`, `pom.xml`, `README.md`, `CONTRIBUTING.md`, `LICENSE`, and the Nix flake files.

---

## Nix development environment

A `flake.nix` is provided for developers using Nix (Linux / macOS). It pins JDK 21, Maven, and JavaFX and provides a `devShell` with all build dependencies:

```bash
nix develop
mvn clean verify
```

This is not required for the Windows installer build.

---

## Output artifacts

| Path | Description |
|---|---|
| `target/dist/aess-1.0.0.jar` | Fat JAR with all dependencies |
| `target/jpackage/AESS/AESS.exe` | Portable app image (no installer) |
| `target/release/AESS-Setup-1.0.0.exe` | Windows installer |
| `target/release/AESS-1.0.0-source.zip` | Clean source archive |
