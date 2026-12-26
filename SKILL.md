---
name: blackengine-migrate-from-godot
description: Migrate an existing Godot project to BlackEngine and Wang while preserving its implemented behavior. Use when auditing Godot scenes, scripts, resources, input, save services, platform exports, or porting the project and validating parity.
license: MIT
metadata:
  author: neko233-com
  version: "0.1.0"
---

# Migrate from Godot to BlackEngine

Treat the Godot repository as the reference implementation and BlackEngine as the destination. Keep a reviewable plan, preserve the source project's actual behavior, and report evidence separately from assumptions.

## 1. Establish the scope

Read the Godot repository's project instructions and record the exact source revision and engine version. Read the destination's AGENTS.md, BlackEngine project settings, game settings, player identity, Wang entry points, scenes, asset graph, and installed skills before editing.

Ask only about choices that cannot be recovered from the repositories and would change the result. If the user identifies the Godot project as the reference, replicate the behavior implemented by that project. Do not turn an aspirational spec, TODO, unused asset, or missing video into a claimed existing feature. Record those as future work.

Keep the source repository as a read-only reference unless the user explicitly asks to change it. Preserve existing uncommitted work in both repositories.

Use the checklists in:

- [Source and destination audit](references/audit-template.md)
- [Behavior parity matrix](references/parity-matrix.md)
- [Platform evidence](references/platform-evidence.md)

## 2. Capture the Godot baseline

Inventory the project from code and scene files:

- Project settings, autoloads, main scene, process modes, pause behavior, input actions, window and stretch settings.
- Every runtime script and scene dependency, including collision shapes, transforms, camera hierarchy, animation, signals, and resource loading.
- Save data schema, file paths, version handling, error behavior, and callers.
- Export presets, build scripts, signing requirements, package IDs, permissions, architectures, and target OS versions.
- Existing assets, submodules, plugins, generated files, and tests.

For every system, distinguish whether it is implemented and reachable at runtime, implemented but unused, only specified for future work, or blocked by missing material. Record exact paths and line numbers.

When the local Godot version is available, run the source project's supported import, test, and launch checks. Save the commands and outcomes. Do not modify the source project merely to obtain a passing baseline.

## 3. Map behavior before porting

Make one row per source behavior, not one row per Godot node. Record:

1. Godot source path and relevant values or algorithm.
2. User-visible or data-visible behavior.
3. BlackEngine/Wang implementation point.
4. Current engine capability and exact API evidence.
5. Parity gap, planned fix, test, and status.

Map Godot scene composition to BlackEngine scene and asset graph data; map gameplay and state transitions to Wang. Use the destination project's declared Frame API and current BlackEngine libraries. For each feature, use existing BlackEngine API only after checking its current source or docs.

Preserve units, coordinate conventions, update cadence, input edge behavior, pause semantics, collision extents, camera offsets, signal timing, save version semantics, and error results. Test same-input sequences across both engines where practical. Compare floats with an explicit tolerance and explain any unavoidable solver difference.

## 4. Port and close engine gaps

Implement the smallest vertical slice that proves the main scene and one source behavior. Then port systems in dependency order, keeping the project buildable after each phase.

When BlackEngine lacks a capability required by implemented Godot behavior:

- Search the checked-out BlackEngine API, docs, examples, and host code before concluding it is missing.
- Prefer a reusable BlackEngine/Wang capability when multiple projects can use it. Keep platform-specific host code in the engine's host layer and game rules in Wang.
- If a general engine change is needed, work in the trusted BlackEngine checkout on an isolated branch. Add focused tests and documentation, then push the engine change in its own phase when authorized.
- If a project-local workaround is chosen, record why it preserves observable behavior and what other platforms it does not cover.
- Never claim a capability exists because a type or module is present; verify that it is connected to the project's runtime path.

Reuse source assets only when they are present and licensed for the project. Do not substitute unrelated template models or demo gameplay as if they were source assets. Keep placeholder content explicitly labeled.

## 5. Verify in stages

Use separate, reviewable phases for source audit and plan, runtime parity, project configuration and exports, and final cleanup. Keep a private game repository private. Do not publish game builds or create a game release unless the user asks.

For each phase:

- Run focused tests for changed logic and inspect the generated project diff.
- Record the exact command, platform, version, result, and evidence path.
- Do not infer device behavior from a host simulation or a generated APK alone.
- For a platform build, install and launch the artifact in the requested emulator or device, exercise the actual input path, pause/resume, persistence when relevant, and restart behavior.
- Check permissions and offline behavior from the built artifact, not only project settings.

Before declaring completion, compare the source-to-target matrix against the original project and mark every row as verified, source-unimplemented, or explicitly blocked. No row should be silently dropped.

## 6. Report honest limits

Separate:

- Godot source behavior that is implemented and ported.
- Source behavior that is present but not reachable or not called.
- Future design specs without runtime implementation.
- Content blocked by missing source assets, reference video, credentials, or signing identity.
- BlackEngine targets and engine capabilities actually built and tested.

Do not call a migration complete because it compiles. Completion requires behavior evidence for the declared scope and explicit disposition of every source behavior and target platform.
