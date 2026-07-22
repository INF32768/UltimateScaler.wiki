**English** | [简体中文](UserGuide.OffsetAndScaling.zh)

# Detailed Explanation of World Offset and Scaling Function

Offsetting and scaling world generation is one of the core features of this mod. The mechanism of this function is
relatively complex and will be explained in detail below.

## What Can This Function Do?

- Enlarge or shrink the generation scale of the entire world (e.g., turning mountains into small hills);
- Move all terrain as a whole (e.g., shifting an entire forest to the right);
- This is an important tool for exploring distance effect (e.g., moving the far lands into the world boundaries).

## Configuration

Offset and scaling need to be configured in the configuration file. In the configuration interface, they are under
"World Generation Settings" as "Global Coordinate Offset (X, Y, Z)" and "Global Coordinate Scale (X, Y, Z)". In the
configuration file, they correspond to the `globalBigDecimalOffset` and `globalBigDecimalScale` fields. The "offset" and
"scaling factor" mentioned below refer to the specific values of these two configuration items.

Additionally, the "BigInteger Rewrite" and "Extra Y-axis offset" mentioned below have independent configuration items,
with fields as follows: `bigIntegerRewrite` and `extraYOffset`.

For details on how to configure, please refer to [Configuration Reference](UserGuide.Configuration.en).

## Principle

First, we need to introduce a concept— **"World Generation Coordinates"** (referred to as "generation coordinates" or
"terrain coordinates"), which is distinct from the common "world coordinates". World coordinates (or more specifically,
block coordinates) refer to the position of blocks in the world, while world generation coordinates refer to the
coordinates used for generating biomes, terrain, structures, features and initial entities during world generation.
Normally, these two are consistent. The offset and scaling function changes the correspondence between world coordinates
and world generation coordinates by transforming the world generation coordinates, thereby generating a more expansive
world while preserving the original world boundaries.

So, how do the two configuration items mentioned above affect the generated world? Let's break down the coordinate
system into the X, Y, and Z axes. On each axis, we have:

```
Generation Coordinates = World Coordinates × Scaling Factor + Offset
```

From this, we can derive:

| Setting | Positive Value Effect                       | Negative Value Effect                       |
|---------|---------------------------------------------|---------------------------------------------|
| Offset  | Shift in the negative direction of the axis | Shift in the positive direction of the axis |
| Scale   | Compress along the axis                     | Stretch along the axis                      |

The order is: first offset the original world generation, then scale centered on the world coordinate origin.

💡 **Example Explanation** (see the image below):

![](images/OffsetAndScale.example.png)

The center of all three screens is at world coordinates (0, y, 0), with the top of the screen being the positive X-axis
direction (east).

- Middle screen: Original unmodified world.
- Left screen: X-axis offset is 10 (all terrain shifted 10 blocks west).
- Right screen: X-axis scale is 2 (terrain is more compact).

## Additional Information

### Supported World Generation Content

- Most generative density functions, including:
    - `old_blended_noise`
    - `noise`
    - `shifted_noise`
    - `shift_A`
    - `shift_B`
    - `shift`
    - `weird_scaled_sampler`
    - `y_clamped_gradient` (requires Extra Y-axis offset enabled)
    - `end_island` (requires BigInteger Rewrite enabled)

- Sea level and underground lava layers in each dimension (requires Extra Y-axis offset enabled, currently buggy).

### Precision Loss and BigInteger Rewrite

Normally, the input values in the configuration items are first converted to double-precision floating-point numbers
before being used in calculations. When the input values are large, precision loss can occur, most typically manifested
as inaccurate offsets (e.g., you know the exact coordinates of a terrain feature, but after inputting the coordinates,
you find that no matter how you fine-tune them, you cannot move it to the correct position). Additionally, some
generators use integer coordinate calculations, which are incompatible with floating-point offsets and scaling, making
offset and scaling impossible.

Therefore, to solve this problem, the mod provides the BigInteger Rewrite function. When enabled, the mod converts
coordinates and offset/scale input values into BigDecimal type and performs calculations using BigDecimal, thereby
avoiding the aforementioned precision loss and offset inaccuracy issues. At the same time, those generators that use
integer calculations will automatically switch to the BigInteger Rewrite calculation method, making them compatible with
offset and scaling. ~~(Yes, I know this name is misleading; it will be changed later.)~~

However, please note that enabling this function will significantly increase CPU load and memory consumption, so it is
recommended to enable it only when necessary (e.g., when the absolute offset value exceeds 2^53).

### Extra Y-axis offset

Extra Y-axis offset is another feature of the mod that allows the scaling and offset functions to affect the density
function `y_clamped_gradient`, as well as the Y-coordinates of sea level and underground lava layers in each dimension.
Simply put, when this function is enabled, the overall altitude of terrain and the height range of cave generation will
be affected by offset and scaling.

The reason for having independent switches for these functions is that `y_clamped_gradient` limits the height range of
almost all terrain. If this density function is offset, without modifying noise settings, the sky far lands and the void
far lands will no longer generate, which could be inconvenient for many scenarios.

### Why Have Offset and Scaling Functions?

The introduction of offset and scaling functions is mainly to meet the needs of exploring distance effect. In vanilla
Minecraft, the integer limit restricts the explorable distance to a relatively small range, while most distance effect
related to world generation exist outside this range. Although there are ways to break these limits by modifying the
code, it usually involves significant effort (requiring modifications to almost all coordinate-related code),
compatibility issues (typically distributed as independent modified versions and unable to coexist with mod loaders),
and poor performance (larger data types require more memory and computational resources, especially when used
extensively). In contrast, offset and scaling technology dynamically modifies coordinates at key generation steps. While
sacrificing some freedom, it achieves similar results without any of the aforementioned problems.