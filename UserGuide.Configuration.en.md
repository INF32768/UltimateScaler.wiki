**English** | [简体中文](UserGuide.Configuration.zh)

# Configuration Reference

This document is a complete technical reference for the Ultimate Scaler configuration system. It aims to provide
accurate and detailed configuration instructions for:

- Advanced users who wish to gain a deeper understanding of the mod's inner workings
- Scenarios requiring complex, non-standard configurations
- Developers and potential contributors
- Users who encounter specific issues and need to consult parameter details

If you're looking for a quick start or configuration examples for common use cases, please look forward to the *User
Guide* (to be completed after the refactoring). This document will serve as its technical foundation and reference
manual.

## Getting Started with Modifications

If *Cloth Config* is installed, you can open the configuration screen in-game by pressing the default hotkey (`Ctrl+U`)
or by clicking the mod's icon in the *Mod Menu*.

Regardless of whether *Cloth Config* is installed, you can modify settings by editing the configuration file directly.
By default, the configuration file is located at `.minecraft/config/ultimate_scaler.toml`. After making changes, you can
apply them by executing `/reload` or restarting the game.

> **It is highly recommended** that new users use the configuration screen to modify settings. It offers more intuitive
> guidance, a user-friendly layout, concise tooltips, easy navigation and search functionality.

---

## All Configuration Options

Listed in the default order as they appear in the configuration screen. Each item shows the key name used in the config
file, followed by the display name (if any) as shown in the GUI, separated by a colon.

### General settings

- `optionMenuKeyCode` / `optionMenuModifierValue`: The keybinding to open configuration menu
    - Type: `int` / `int`
    - Default: `85` (`U`) and `2` (`Ctrl`)

  These options set the hotkey for opening the configuration menu. To change them in-game, click the corresponding
  button in the configuration screen and press your desired key combination, supporting `Ctrl`, `Alt`, and `Shift`
  modifiers.

  `optionMenuKeyCode` corresponds to the GLFW key code of the main key (without modifiers). A complete list can be found
  in the [GLFW documentation](https://www.glfw.org/docs/latest/group__keys.html).

  `optionMenuModifierValue` is a code representing the modifier keys. It should be treated as a 3-bit binary number.
  From the lowest bit to the highest, the bits represent `Alt`, `Ctrl`, and `Shift` respectively. For example, `5`
  (binary `101`) corresponds to `Alt+Shift`.

- `showTerrainPos`: Display offset terrain coordinates in debug screen
    - Type: `boolean`
    - Default: `true`

  If enabled, adds a `TerrainXYZ` line to the left side of the debug screen (F3), located between the `XYZ` line and the
  `Block` line. This line displays the terrain coordinates corresponding to the player's position after offset and
  scaling are applied, formatted similarly to the vanilla `XYZ` line. Note that precision loss may occur in this
  display.

  If `BigIntegerRewrite` is also enabled, `TerrainXYZ` will display the value as a `BigInteger` without precision loss,
  and the original line will be relabeled `TerrainXYZ (double)`.

  ![](images/Configuration.showTerrainPos.png)
  *Example debug screen with `showTerrainPos` enabled. Left side shows the display when `BigIntegerRewrite` is enabled;
  right side shows it when disabled.*

### World Generation Settings

- `farLandsPos`: Far Lands Position
    - Type: `String`
    - Default: `"DEFAULT"`

  This option controls the position of the Far Lands by modifying the `maintainPrecision` method, which affects the
  overflow coordinates for noise sampling. Accepts the following values:

  | Value     | Description                                                                                                                                            | Noise Overflow Coords | Far Lands Position (hover for full value)                 |
        |-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|-----------------------------------------------------------|
  | `B-1.7.3` | The "classic" Far Lands position from Java Edition Infdev 20100327 to Beta 1.7.3, as well as Bedrock Edition.                                          | 2<sup>31</sup>        | 12550824                                                  |
  | `RELEASE` | The Far Lands position from Java Edition Beta 1.8 to 1.13.2.                                                                                           | 2<sup>63</sup>        | <span title="53905378859530568">5.3905e+16</span>         |
  | `DEFAULT` | The Far Lands position from Java Edition 1.14 onwards.                                                                                                 | 2<sup>88</sup>        | <span title="1808764368955220359643137">1.8088e+24</span> |
  | `REMOVED` | Removes the traditional Far Lands and all noise overflow.                                                                                              | 2<sup>1024</sup>      | N/A                                                       |
  | `CUSTOM`  | Customizes the Far Lands and maximum noise sample coordinates by changing the divisor in the method. May affect normal terrain. See below for details. | ?                     | ?                                                         |

  If `farLandsPos` is set to `CUSTOM`, the divisor can be configured via the `maintainPrecisionCustomDivisor` option
  (see below). Generally, the position of various Far Lands layers will become
  `(2^63 * divisor + 2^31) / coordinate scale`. If the divisor is less than 2^9, greater than 2^32, or not an integer
  multiple of 2, it will affect normal terrain generation.

  For in-depth research on this option and the `maintainPrecision` method, please refer to the
  article: [maintainPrecision Method](Reference.MaintainPrecision.en).

- `maintainPrecisionCustomDivisor`: maintainPrecision divisor
    - Type: `double`
    - Default: `3.3554432E7D`
    - Requires: `farLandsPos == "CUSTOM"`

  If `farLandsPos` is set to `CUSTOM`, this option sets the divisor. See above for details.

- `limitReturnValue`: Limit `maintainPrecision` Return Value
    - Type: `boolean`
    - Default: `false`

  If enabled, limits the return value range of the `maintainPrecision` method. See the next option for details.

- `maxNoiseLogarithmValue`: Max return value of the method (10^n)
    - Type: `int`
    - Default: `7`
    - Requires: `limitReturnValue == true`

  If `limitReturnValue` is enabled, this limits the absolute value of the `maintainPrecision` method's return value to
  not exceed `10^maxNoiseLogarithmValue`.

  Setting this value lower than 26 prevents the Edge Lands from generating (its designed purpose). Setting it lower than
  9 prevents noise overflow entirely (meaning the Far Lands will no longer generate). Values that are too small will
  also cause issues with normal terrain generation. See
  the [maintainPrecision method](Reference.MaintainPrecision.en#limiting-the-return-value-range) for details.

- `globalBigDecimalOffset`: Global Coordinate Offset (X, Y, Z)
    - Type: `String[3]`
    - Default: `["0", "0", "0"]`

  Translates world generation by the specified distance, in blocks. See below for details.

- `globalBigDecimaScale`: Global Coordinate Scale (X, Y, Z)
    - Type: `String[3]`
    - Default: `["1", "1", "1"]`

  Scales world generation by the specified factor, centered on the world origin.

  Similar to the option above, the three elements of these two options correspond to the X, Y, and Z axis components
  respectively (top to bottom in the UI). Any value provided must be a string that can be converted to a `BigDecimal`.
  Supported formats include plain numbers (e.g., `123.123`) and scientific notation (e.g., `1.23e4`).

  For detailed information on worldgen reposition functionality, please refer
  to [Worldgen Reposition Explanation](UserGuide.WorldgenReposition.en).

- `replaceDefaultFluid` / `replaceDefaultFluidBlock`: Replace Default Fluid
    - Type: `boolean` / `String`
    - Default: `false` / `"minecraft:air"`
    - Requires: None / `replaceDefaultFluid == true`

  If `replaceDefaultFluid` is enabled, the default fluid in each dimension (water in the Overworld, lava in the Nether)
  is replaced with the block specified in `replaceDefaultFluidBlock`. This is commonly set to air to prevent excessive
  fluid generation from causing lag. Currently, this only replaces fluids in oceans and aquifers.

  `replaceDefaultFluidBlock` expects a block ID, e.g., `"minecraft:water"`. The `"minecraft:"` prefix can be omitted.

#### Experimental Settings

- `bigIntegerRewrite`: Generate terrain using BigInteger
    - Type: `boolean`
    - Default: `false`

  If enabled, high-precision data types are used for coordinate calculations during offset and scaling to prevent
  precision loss. This also allows offset and scaling functionality to be applied to more generators.

  When enabled, it also changes the display format of the `TerrainXYZ` line in the debug screen, as described above.

  For the specific impact of this option on worldgen reposition functionality, please refer
  to [Worldgen Reposition Explanation](UserGuide.WorldgenReposition.en#precision-loss-and-biginteger-rewrite).

- `extraYOffset`: Extra Y-Axis Offset
    - Type: `boolean`
    - Default: `false`

  If enabled, allows offset and scaling functionality to affect more terrain generation algorithms that are closely
  related to the Y-axis, such as terrain height and sea level.

  For the specific impact of this option on worldgen reposition functionality, please refer
  to [Worldgen Reposition Explanation](UserGuide.WorldgenReposition.en#extra-y-axis-shift).

- `replaceUndergroundLava` / `replaceUndergroundLavaBlock`: Replace Underground Lava
    - Type: `boolean` / `String`
    - Default: `false` / `"minecraft:air"`
    - Requires: None / `replaceUndergroundLava == true`

  During aquifer generation, air blocks below Y=-54 *and* below the dimension's sea level are filled with lava. This
  lava is referred to as "underground lava". Both the coordinates and the filled block are hardcoded.

  Similar to `replaceDefaultFluid`, if `replaceUndergroundLava` is enabled, this underground lava is replaced with the
  block specified in `replaceUndergroundLavaBlock`. Due to the complexity of aquifer generation, this feature currently
  has several bugs and should be used with caution.

### Useful Tweaks

- `fixEndRings`: Fix the "End Rings"
    - Type: `boolean`
    - Default: `false`

  "End Rings" are a distance effect present in the End dimension. Due to integer overflow, terrain in the End is missing
  within several circular rings centered on the world origin ([MC-159283](https://bugs.mojang.com/browse/MC-159283)).
  These missing areas are called "End Rings". The phenomenon first appears between X/Z = ±370,720 and 524,287, and
  occurs 6,549 times in total, with the final occurrence at X and Z = ±30,000,317 within the world border limit.
  (Excerpt adapted from the Minecraft Wiki.)

  Enabling this option repairs the End Rings (they will no longer generate).

- `fixChunkGenerationOutOfBound`: Fix crash when generating chunks out of reasonable bounds
    - Type: `boolean`
    - Default: `false`

  Starting from version 1.21.2, Minecraft introduced an artificial limit that checks if the X/Z coordinates of a chunk
  to be generated exceed ±33552992 (block coordinates). If they do, it throws an
  `IllegalStateException("Trying to create chunk out of reasonable bounds: " + pos)` and crashes the game.

  Enabling this option removes this restriction, allowing the generator to create chunks further away.

- `expandDatapackValueRange`: Expand the range of literal values in datapacks
    - Type: `boolean`
    - Default: `false`
    - Requires game restart

  In datapack density function definition files, the range of many literal values is artificially limited, including
  constant values and the arguments of the density function `minecraft:old_blended_noise`. Enabling this option removes
  these restrictions.

- `expandWorldBorder`: Expand World Border
    - Type: `boolean`
    - Default: `false`
    - Requires game restart

  Removes the invisible wall at X/Z = ±30000000, allowing players to explore further out, and enabling world generation
  beyond this point. Also removes coordinate limits for commands like `/tp` and `/worldborder`.

  The world border itself still exists, but its size can be set to very large values using the `/worldborder` command,
  effectively making it irrelevant.

- `fixMineshaftCannotGenerate`: Fix crash when generating mineshafts at extreme coordinates
    - Type: `boolean`
    - Default: `false`

  Starting from version 1.21.x, due to integer overflow, attempting to generate mineshafts at X/Z coordinates exceeding
  ±1073741824 causes the game to crash. Enabling this option extends the valid generation range for mineshafts to the
  full 32-bit integer range.

### Configuration Options Not in the UI

- `CONFIG_VERSION`
    - Type: `int`
    - Default: `3`

  Configuration file version number. Used to check if an update is needed. Usually does not require manual modification.

- `publicTerrainPos`
    - Type: `boolean`
    - Default: `false`

  (Not yet implemented – currently has no effect.) If enabled on a server, all players on that server can see the
  `TerrainXYZ` line in their debug screen, with data synchronized from the server.