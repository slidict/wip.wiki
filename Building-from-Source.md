# Building from Source

Build the C# solution for development, or publish the Windows x64 executable that wip distributes.

## SDK and tools

Install the exact .NET SDK pinned in [global.json](https://github.com/slidict/wip/blob/main/global.json).
The pin is **10.0.403**. With `rollForward: disable`, another .NET 10 SDK cannot substitute for it.

For the Windows executable, build on Windows with the MSVC build tools installed. Native AOT
compiles and links the executable ahead of time, so publishing needs the native toolchain as well
as the .NET SDK.

## Build the solution

From the repository root:

```console
dotnet build wip.slnx --configuration Release
```

This builds the CLI, core library, and test project. See [Developing wip](Developing-wip) for the
test commands.

## Publish the Windows executable

From the repository root on Windows:

```powershell
dotnet publish src/Wip.Cli/Wip.Cli.csproj --configuration Release --runtime win-x64 --output artifacts/win-x64
```

The executable is `artifacts/win-x64/wip.exe`. If publishing reports a missing native linker or
toolchain, check that the MSVC build tools are installed and available in your build environment,
then retry the publish. For SDK or dependency restore errors, see
[Reproducible builds](https://github.com/slidict/wip/blob/main/docs/reproducible-builds.md).

## Related

- [Getting Started](Getting-Started)
- [Contributing guide](https://github.com/slidict/wip/blob/main/CONTRIBUTING.md)
