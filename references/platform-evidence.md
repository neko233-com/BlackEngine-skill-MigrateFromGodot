# Export and Device Evidence

Record build, install, and runtime evidence separately. An export preset or successful compilation is not proof that the artifact runs.

| Target | Build command and tool version | Artifact and digest | Install or launch target | Input tested | Pause/restart tested | Offline/permissions checked | Result |
|---|---|---|---|---|---|---|---|
| Desktop | | | | | | | |
| Android emulator/device | | | | | | | |
| iOS simulator/device | | | | | | | |
| Browser | | | | | | | |

## Evidence rules

- Label host-only Wang tests, native builds, browser runs, emulator runs, and physical-device runs distinctly.
- Record the emulator name, OS/API level, architecture, and renderer when applicable.
- Verify package ID and upgrade behavior before claiming data continuity between Godot and BlackEngine packages.
- Inspect the built artifact for permissions and packaged resources.
- For offline games, disconnect networking and perform a fresh launch and restart.
- Store screenshots, logs, and artifacts under a project build/evidence directory; do not commit signing keys, credentials, or large generated binaries.
- Mark unsupported exports as unsupported. Do not infer iOS runtime support from an Xcode source export or successful code generation.
