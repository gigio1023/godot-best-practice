# Version and Official Sources

## Project version

Use the project's pinned version even when a newer stable release exists. Read the version-like feature in `application/config/features`, CI and editor pins, `.csproj`/`.sln`, addon and GDExtension constraints, and the intended editor's `--version`. Godot's project manager uses the first version-like feature to display the project version; it does not establish a patch or custom build. `config_version=5` identifies the Godot 4 settings format.

Resolve disagreements before importing. Opening a project with a guessed newer editor can rewrite imports, metadata, and serialized files. Confirm unfamiliar flags with that binary's `--help`, since unknown arguments can be ignored.

## Evidence selection

Use the target's repository conventions and matching official docs first, the matching engine tag for implementation details, and release notes plus migration guides for upgrades. Prefer versioned URLs such as `/en/4.7/`. Resolve `stable` before recording it as evidence; `latest` and `master` describe development material.

Search for the relevant guide, class, and implementation rather than loading whole trees. An existing official checkout can speed this up: inspect its status and exact commit before using it. Honor configured `GODOT_SOURCE` and `GODOT_DOCS` paths. Do not fetch, switch, or clean a user's checkout merely to read sources; use a pinned web source when its ref does not match.

## Version references

Check the [official archive](https://godotengine.org/download/archive/) for current releases. The [4.7.2](https://github.com/godotengine/godot/releases/tag/4.7.2-stable) and [4.8](https://github.com/godotengine/godot-builds/releases/tag/4.8-stable) editor runs cover [specific validation cases](validation.md#observed-editor-results). Use the project's exact binary for other builds.

### Godot 4.7 to 4.8

Use the [4.8 migration guide](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html) to identify affected code before importing.

- Check script class discovery. `ClassDB.can_instantiate()` no longer considers global script classes. Look up registered scripts with `ProjectSettings.get_global_class_list()`.
- Move `Node3D._enter_world()` and `_exit_world()` logic to `_notification()` with `NOTIFICATION_ENTER_WORLD` and `NOTIFICATION_EXIT_WORLD`. Exercise both transitions.
- Check custom fullscreen handlers against the new built-in `ui_toggle_fullscreen` action. Keep one handler per shortcut and confirm one toggle per keypress.
- If a GDExtension fails to register an inherited member name, check whether the base class supports a virtual override. Otherwise rename the member and update callers.

### Earlier migration changes

Read the full guide for the project's source and target versions. These changes commonly affect existing assumptions:

- Godot 4.6 stopped writing deprecated TSCN `load_steps` and introduced node `unique_id` serialization. Editor saves can produce expected scene diffs.
- New 3D projects use Jolt; existing projects retain their selected physics engine.
- Godot 4.7 packed-array element assignment no longer invokes the whole property's setter.
- Overrides of methods with typed returns inherit the return type and need explicit return paths.
- Mouse and keyboard have dedicated device-ID constants; do not assume `0`.
- Newly created 4.7 projects default to `canvas_items` stretch mode and `expand` aspect. Existing project settings are not silently rewritten.

Sources: [4.6 migration](https://docs.godotengine.org/en/4.7/tutorials/migrating/upgrading_to_godot_4.6.html), [4.7 migration](https://docs.godotengine.org/en/4.7/tutorials/migrating/upgrading_to_godot_4.7.html).

## Upgrade procedure

1. Confirm upgrade scope and preserve a recoverable checkout, including existing work.
2. Record source and target versions, language, addons, GDExtensions, render/physics settings, and export targets.
3. Read every intervening migration guide. Separate API changes, behavior changes, and new-project defaults.
4. Update required engine, SDK, and addon constraints. Import with the target editor and review the resulting diffs.
5. Exercise affected scripts/builds, scenes, gameplay, visuals, physics, input, and export targets. Report targets that were not exercised.

Godot 3-to-4 conversion is a separate migration path. Its converter does not establish gameplay, rendering, physics, shader, or addon equivalence.

## Source map

Paths are relative to the matching official docs or engine checkout.

| Question | Documentation | Engine implementation |
| --- | --- | --- |
| Release policy | `about/release_policy.rst` | `version.py`, `CHANGELOG.md` |
| Project version | `tutorials/editor/project_settings.rst` | `core/config/project_settings.cpp`, `editor/project_manager/project_list.cpp` |
| CLI | `tutorials/editor/command_line_tutorial.rst` | `main/main.cpp` |
| TSCN/TRES | `engine_details/file_formats/tscn.rst` | `scene/resources/resource_format_text.cpp`, `scene/resources/packed_scene.cpp` |
| GDScript | `tutorials/scripting/gdscript/` | `modules/gdscript/` |
| C#/.NET | `tutorials/scripting/c_sharp/` | `modules/mono/` |
| Imports | `tutorials/assets_pipeline/import_process.rst` | `editor/import/` |
| Export | `tutorials/export/exporting_projects.rst` | `editor/export/` |
