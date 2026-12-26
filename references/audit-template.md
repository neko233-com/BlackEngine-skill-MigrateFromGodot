# Godot and BlackEngine Audit

Copy this checklist into the destination project's migration plan and replace every prompt with repository-specific evidence.

## Repository baseline

| Item | Godot source | BlackEngine destination |
|---|---|---|
| Repository and revision | | |
| Working tree state | | |
| Engine/compiler version | | |
| Main entry and startup scene | | |
| Project instructions | | |
| Existing skills and tools | | |

## Runtime inventory

| System | Source files / scene nodes | Runtime reachable? | Implemented behavior | Missing content or dependency |
|---|---|---:|---|---|
| App lifecycle and pause | | | | |
| Player and physics | | | | |
| Camera | | | | |
| Input and rebinding | | | | |
| HUD and localization | | | | |
| Resource loading | | | | |
| Save/load | | | | |
| Audio and animation | | | | |
| Levels and gameplay systems | | | | |

Record unused scripts and autoloads too. An unused service is still source code to account for, but do not claim it affects the current play path.

## Assets and dependencies

- Source assets present:
- Asset folders containing only placeholders:
- Plugins and submodules:
- Generated/imported files:
- Missing reference material:
- Licenses or redistribution restrictions:

## Export and build inventory

| Target | Godot preset/script | Required architecture and OS | Package identity | Permissions | Signing dependency | BlackEngine route |
|---|---|---|---|---|---|---|
| Desktop | | | | | | |
| Android | | | | | | |
| iOS | | | | | | |
| Web or other | | | | | | |

## Baseline checks

| Check | Exact command | Version/environment | Result | Evidence |
|---|---|---|---|---|
| Godot import | | | | |
| Godot tests | | | | |
| Godot launch or export | | | | |
| BlackEngine project check | | | | |
| BlackEngine Wang tests | | | | |
