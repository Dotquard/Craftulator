# Craftulator

Craftulator adds a simple calculator directly into Minecraft's vanilla Recipe Book search box.

You can enter mathematical expressions such as:

`13*64+30`

and Craftulator will display:

`= 862`

## Features

- Calculator built directly into the vanilla Recipe Book
- No REI or JEI required
- Supports addition, subtraction, multiplication and division
- Supports parentheses
- Supports decimal numbers
- Normal Minecraft item searches still work normally

## Example

Type:

`13*64+30`

Craftulator calculates the result directly inside the Recipe Book.

## Compatibility

- Minecraft 26.4
- Fabric
- Client-side mod

Download `craftulator-1.1.0+26.4.jar` from the [Releases page](https://github.com/Dotquard/Craftulator/releases) and place it in your Fabric profile's `mods` folder. Fabric API is required.

## Build from source

Use Java 25 and run `./gradlew build` (or `gradlew.bat build` on Windows). The mod jar is written to `build/libs/craftulator-1.1.0+26.4.jar`; the `-sources.jar` file is for developers and should not be installed as a mod.

## License

MIT License
