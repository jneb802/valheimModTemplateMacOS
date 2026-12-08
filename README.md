# Valheim macOS Mod Template

A minimal template for creating Valheim mods with BepInEx on macOS.

## Prerequisites

- macOS with Valheim installed via Steam
- .NET SDK 8.0+ (`brew install dotnet`)
- [BepInEx for macOS](https://github.com/BepInEx/BepInEx/releases) installed in Valheim

## Quick Start

```bash
cd Template
./rename-mod.sh YourModName YourAuthorName
dotnet build
```

The built DLL will be in `bin/Debug/`. Copy it to `Valheim/BepInEx/plugins/`.

## Publicized Assemblies

Much of Valheim's code is private. A publicized assembly is a copy of a game DLL with everything made public, so your mod can use that code.

This template uses [BepInEx.AssemblyPublicizer.MSBuild](https://github.com/BepInEx/BepInEx.AssemblyPublicizer). Each build reads `assembly_valheim.dll`, `assembly_guiutils.dll`, `assembly_utils.dll` and `SoftReferenceableAssets.dll` from the game's `Managed` folder and writes public copies into `obj/`. The build does not change your game files. After a Valheim update, the next build uses the new DLLs. You do not need a `publicized_assemblies` folder. The first build downloads the package from NuGet, so it needs an internet connection.

## Configuration

Edit `Environment.props` if your Steam library is in a non-standard location. By default it uses `$HOME/Library/Application Support/Steam/steamapps/common/Valheim`.

## License

MIT
