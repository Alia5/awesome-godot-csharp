# Debug Godot C# with Hot-Reload AND Remote SceneTree

## Overview

Debugging and hot-reloading C# code in your Godot 4 project has worked for a long time with most major IDEs and text editors. However, there are a few caveats:

- VSCode requires extra configuration
- Hot reloading only works if the project has been started via the IDE/text editor, not if the debugger is merely attached (e.g., project started from the Godot Editor)

This leads to the inability to use the embedded game window as well as the remote SceneTree and other debugging tools present in the Godot Editor.

**However**, Godot provides _Remote Debugging_ that can be used to automatically attach the Godot Editor to an externally launched project.  
All that is required is a single command-line argument: `--remote-debug tcp://127.0.0.1:6007` (or whatever port you choose).

When configuring the launched project's window to be always on top, you can get pretty close to the best of both worlds:

<img width="2560" height="1369" alt="image" src="https://github.com/user-attachments/assets/5fa3cd37-43ba-475e-bf77-3ee96523c080" />

## Godot Configuration

<img width="902" height="732" alt="image" src="https://github.com/user-attachments/assets/94fb571f-30c0-43fe-851d-00d2bac1f060" />

<img width="422" height="395" alt="image" src="https://github.com/user-attachments/assets/e64f9c8d-c525-491e-b21f-24bacae513da" />

## Editor configuration

### VSCode

To enable hot reloading

Put into your `user-settings.json`-file
`"csharp.experimental.debug.hotReload": true` 

**Note:**: This will only work when set via user-settings, configuring hot-reload via the workspace-settings (currently) does not work.

launch.json
```json
{
    "version": "2.0.0",
    "configurations": [
        {
            "name": "Play",
            "type": "coreclr",
            "request": "launch",
            "preLaunchTask": "build",
            "program": "${workspaceFolder}/Godot_bin/godot.windows.editor.x86_64.mono.exe",
            "args": [
                "--path",
                "${workspaceRoot}",
                "--remote-debug", // enables remote scene tree and inspector
                "tcp://127.0.0.1:6007"
            ],
            "cwd": "${workspaceFolder}",
            "console": "integratedTerminal",
            "stopAtEntry": false,
            "requireExactSource": false,
            "justMyCode": false,
        },
        {
            "name": "Launch Editor",
            "type": "coreclr",
            "request": "launch",
            "preLaunchTask": "build",
            "program": "${workspaceFolder}/Godot_bin/godot.windows.editor.x86_64.mono.exe",
            "args": [
                "--path",
                "${workspaceRoot}",
                "--editor"
            ],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "console": "integratedTerminal",
            "requireExactSource": false,
            "justMyCode": false,
        },
        {
            "name": "Attach",
            "type": "coreclr",
            "request": "attach",
            "requireExactSource": false,
            "justMyCode": false
        },
    ]
}

```

### Rider

I'm unfamiliar with Rider, just adding the `--remote-debug tcp://127.0.0.1:6007` to your launch configuration should be enough to enable the remote SceneTree, though.  
Hot-Reloading works out of the Box when using Rider, IIRC
