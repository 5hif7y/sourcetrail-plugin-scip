# Sourcetrail plugin: SCIP (Rust and C#)

The SCIP language plugin of [Sourcetrail](https://github.com/5hif7y/sourcetrail):
Rust through rust-analyzer and C# through scip-dotnet, both via SCIP indexes.
Sourcetrail checks it out as the submodule `plugins/scip`.

## Contents

| Path | What |
|---|---|
| `src/` | `sourcetrail_plugin_scip`: the Rust and C# source group settings, their factory module and the plugin manifest (`makeScipPluginManifest`). It registers both with the core through reversible effects. |
| `converter/` | `scip2sourcetrail` (Rust): converts a SCIP index into a Sourcetrail database through the writer (`src/writer` of the Sourcetrail checkout). |

## Building

The plugin library builds inside a Sourcetrail checkout; Sourcetrail's
`CMakeLists.txt` adds it with `add_subdirectory(plugins/scip)`.

The converter:

```powershell
cmake -S <sourcetrail>/src/writer -B <sourcetrail>/build/writer
cmake --build <sourcetrail>/build/writer --config Release
cd converter
cargo test
.\build.ps1 -AppDir <folder of sourcetrail_cli.exe>
```

`build.rs` and `build.ps1` find the Sourcetrail checkout by walking up from the
plugin. On its own, set `SOURCETRAIL_ROOT` (or `SODB_WRITER_DIR` for the
writer), or pass `-Sourcetrail <path>` to `build.ps1`.

## Tests and CI

The Sourcetrail repository's CI builds and tests the plugin with the core it
belongs to (job `scip2sourcetrail`).

## License

GPL-3.0, like Sourcetrail.
