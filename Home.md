# imgui-godot 5 (beta)

There are two plugins now: `imgui-godot` is always required, `imgui-godot-native` is optional and adds several features.

| Plugin | Engine | Details |
|--------|--------|---------|
| imgui-godot | Godot 4.0+ | Always required<br>Pure C# (with a little GDScript)<br>Supports C# only |
| imgui-godot-native | Godot 4.1+ | Optional<br>Native binaries (Windows x64, macOS universal, Linux x86-64)<br>Adds support for [[GDScript]] and [[C++]]<br>FreeType<br>[[In‐editor GUI]]<br>Better performance? |

`imgui-godot` alone will have some forward compatibility with newer versions of ImGui.NET, until there's a breaking change.

`imgui-godot-native` requires the *exact same version* of Dear ImGui to be used throughout. For example, if the native binaries were built with ImGui 1.89.7, then it's only compatible with ImGui.NET 1.89.7.x. If a new version of ImGui.NET is available and I haven't yet released new binaries, please submit an issue!