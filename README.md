# Wox Random Password Generator

A Windows plugin for the Wox launcher that generates text passwords on request and copies the selected result to the clipboard. This is a legacy utility, not a password manager; use a maintained password manager for real credentials.

## Try the plugin

- `pw 16` requests one 16-character result.
- `pw 16 3` requests three results of that length.
- Select a result in Wox to copy it. Use positive whole numbers; the example implementation does not validate all inputs.

## Build from source

Open [Random.Password.Generator.sln](Random.Password.Generator/Random.Password.Generator.sln) in Visual Studio on Windows. The [project](Random.Password.Generator/Wox.Plugin.Random.Password.Generator/Random.Password.Generator.csproj) targets .NET Framework 3.5 and references `Wox.Plugin.dll` at a machine-specific location. Point the reference to the assembly for your compatible Wox installation before building. The [plugin manifest](Random.Password.Generator/Wox.Plugin.Random.Password.Generator/plugin.json) specifies the action keyword and the output DLL. Compatibility with current launcher releases and a clean Windows build were not verified in this review.
