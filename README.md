
# Awesome Godot C# [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![Godot Engine logo](godot-logo.svg)](https://godotengine.org)

A curated list of resources for the Godot Engine, that specifically target C# or have explicit and proper C# support.

## Contents

- [Templates](#templates)
- [Testing](#testing)
- [Development Tools / Libraries](#development-tools--libraries)
- [Editor Support](#editor-support)
- [Known Issues](#known-issues)

## Templates

- [ChickenSoft/GodotGame](https://github.com/chickensoft-games/GodotGame)
- [CSharpGodotTools/Template](https://github.com/CSharpGodotTools/Template)

## Testing

- [GoDotTest](https://github.com/chickensoft-games/GoDotTest) - C# test runner for Godot. Run tests from the command line, collect code coverage, and debug tests in VSCode.
- [gdUnit](https://github.com/MikeSchulze/gdUnit4) - Unit testing framework for Godot Engine, with explicit C# support via [GdUnit4Net](https://github.com/MikeSchulze/gdUnit4Net).  

## Development Tools / Libraries

- [Autoinject](https://github.com/chickensoft-games/AutoInject) - Node-based dependency injection for C# Godot scripts at build-time, including utilities for automatic node-binding, additional lifecycle hooks, and .net-inspired notification callbacks.
- [GodotSharp.SourceGenerators](https://github.com/Cat-Lips/GodotSharp.SourceGenerators) - Source generators for Godot C# projects, providing features like automatic property change notifications, signal connections, and more.
- [GDScript2All](https://github.com/Lcbx/GdScript2All) - A python-script for converting GDScript code to C# (or C++).
- [ConsoleCaptureC#](https://github.com/Alia5/Godot-ConsoleCapture-C-) - A C# library/Godot-Node enabling capture of all console output (stdout, stderr) to Godot Nodes.
- [Mirage.Godot](https://github.com/James-Frowen/Mirage.Godot) - High level c# Networking for Godot based on popular open source Unity networking solutions Mirror and Mirage
- [HCoroutines](https://github.com/Inspiaaa/HCoroutines) - HCoroutines is a library that helps you write game logic in an intuitive way by bringing the concept of hierarchical coroutines to Godot for the C# language.
- [Godot Dialogue Manager](https://github.com/nathanhoad/godot_dialogue_manager) - A feature rich, plaintext, branching dialogue manager with explicit C# support.

## Editor Support

- [Godot C# VSCode Extension](https://github.com/godotengine/godot-csharp-vscode) - Deprecated and generally not needed, **however**, it can still be useful to get autocompletions for attribute strings in AnimationPlayers etc.
- [Debugging with Hot-Realding **and** remote Sceene Tree/Editor debugging Tools](./debug_w_hot_reload_AND_editor_remote_debug_tools)

## Known Issues

- [Allocation/GC can cause frametime spikes](https://github.com/godotengine/godot/issues/105750)  
[Related proposal](https://github.com/godotengine/godot-proposals/issues/7842)
- [VSCode C# Autocompletion does not work with Godot 4.X](https://github.com/godotengine/godot-csharp-vscode/issues/66) - Can be easily worked around by using a symlink.  
Issue has been open for over two years, despite a path misconfiguration.  
`mklink /D ".mono" ".godot/mono"` (run in cmd, not powershell)
- [Godot and C# NativeAOT](https://github.com/godotengine/godot-docs/issues/9239)
- [[ModuleInitializer] is not supported](https://github.com/godotengine/godot/issues/78513)
