[English](UserGuide.Configuration.en) | **简体中文**

# 配置全解

本文档是 Ultimate Scaler 配置系统的完整技术参考。它旨在为以下读者提供准确、详尽的配置说明：

- 希望深入理解模组工作机制的高级用户
- 需要进行复杂、非标准配置的场景
- 开发者和潜在贡献者
- 在使用过程中遇到具体问题、需要查阅参数细节的用户

若你需要快速上手，或希望了解常见使用场景的配置示例，请期待重构完成后的《用户指南》。本文档将作为它的技术支撑和参考手册。

## 开始修改

如果安装了 _Cloth Config_，则可以在游戏内按下快捷键（默认是 `Ctrl+U`），或是在 _Mod Menu_ 的菜单中点击此模组图标来打开配置界面。

不论是否安装了 _Cloth Config_，你都可以通过修改配置文件来修改设置。默认情况下，配置文件为
`.minecraft/config/ultimate_scaler.toml`。修改完成后，可通过执行 `/reload` 或重启游戏来应用修改。

> **强烈推荐**新手使用配置界面来修改设置，因为配置界面有着更友好的引导、人性化的布局、简略的注释和提示，而且配合导航和搜索功能可以方便地找到你要修改的设置。

---

## 所有配置项

默认按照配置界面上的顺序排列。每一项的名称为配置文件中的键名，冒号后为配置界面上的显示名称（若有）。

### 常规

- `optionMenuKeyCode` / `optionMenuModifierValue`：打开配置菜单的快捷键
    - 类型：均为 `int`
    - 默认值：`85`（`U`）和 `2`（`Ctrl`）

  顾名思义，这个配置项设置了打开配置菜单的快捷键。在配置界面内，点击按钮并按下你想要的快捷键即可更改，支持 `Ctrl`、`Alt`、
  `Shift` 的组合键。

  其中，`optionMenuKeyCode` 对应主快捷键（不含组合键）的 GLFW
  键控代码，完整的列表可以在 [GLFW 文档](https://www.glfw.org/docs/latest/group__keys.html)中找到。

  而 `optionMenuModifierValue` 对应快捷键修饰键的代码，将其写成 3 位二进制数后，从低位到高位分别对应 `Alt`、`Ctrl`、
  `Shift`，例如 `5` 对应 `Alt+Shift`。


- `showTerrainPos`：在调试屏幕中显示偏移后的地形坐标
    - 类型：`boolean`
    - 默认值：`true`

  若开启，则会在调试屏幕（F3）的左侧中 `XYZ` 行和 `Block` 行之间添加一行 `TerrainXYZ` ，显示玩家所在位置经过缩放和偏移后对应的地形坐标，格式与原版的
  `XYZ` 行相同，且可能存在精度损失。

  若 `BigIntegerRewrite` 也开启，则 `TerrainXYZ` 会显示为无精度损失的 `BigInteger` 值，同时原本的行会变为
  `TerrainXYZ (double)`。

  ![](images/Configuration.showTerrainPos.png)
  _`showTerrainPos` 开启时的调试屏幕示例。左侧为开启 `BigIntegerRewrite` 时的行，右侧为关闭时的。_

### 世界生成设置

- `farLandsPos`：边境之地位置
    - 类型：`String`
    - 默认值：`"DEFAULT"`

  这个配置项通过更改 `maintainPrecision` 方法来更改允许的噪声采样溢出坐标，进而控制边境之地的位置。接受以下值：

  | 值        | 描述                                                                               | 噪声溢出坐标     | 边境之地位置（鼠标悬停以显示完整坐标）                    |
        |-----------|------------------------------------------------------------------------------------|------------------|-----------------------------------------------------------|
  | `B-1.7.3` | Java 版 Infdev 20100327 至 Beta 1.7.3 以及基岩版的“经典的”边境之地的位置           | 2<sup>31</sup>   | 12550824                                                  |
  | `RELEASE` | Java 版 Beta 1.8 至正式版 1.13.2 的“早期正式版”边境之地的位置                      | 2<sup>63</sup>   | <span title="53905378859530568">5.3905e+16</span>         |
  | `DEFAULT` | Java 版 1.14 至今的“默认”边境之地的位置                                            | 2<sup>88</sup>   | <span title="1808764368955220359643137">1.8088e+24</span> |
  | `REMOVED` | 移除传统意义上的边境之地和所有噪声溢出                                             | 2<sup>1024</sup> | N/A                                                       |
  | `CUSTOM`  | 通过更改方法中的除数来自定义边境之地和噪声采样最大坐标，可能影响正常地形，详情见下 | ?                | ?                                                         |

  若 `farLandsPos` 为 `CUSTOM`，则可以通过 `maintainPrecisionCustomDivisor` 配置项（详见下一配置项）来设置除数。通常情况下，各层边境之地的位置将变为
  `(2^63 * 除数 + 2^31) / 坐标比例`，若除数小于 2^9、大于 2^32 或不是 2 的整数倍都会影响正常地形生成。

  关于此配置项和 `maintainPrecision` 方法的深入研究，请参考文章 [maintainPrecision 方法](Reference.MaintainPrecision.zh)。


- `maintainPrecisionCustomDivisor`：maintainPrecision方法除数
    - 类型：`double`
    - 默认值：`3.3554432E7D`
    - 需要：`farLandsPos == "CUSTOM"`

  若 `farLandsPos` 为 `CUSTOM`，则可以通过此配置项来设置除数。详见上文。


- `limitReturnValue`：限制maintainPrecision方法返回值
    - 类型：`boolean`
    - 默认值：`false`

  若开启，则会限制 `maintainPrecision` 方法的返回值范围，详见下一项。


- `maxNoiseLogarithmValue`：最大返回值（10^n）
    - 类型：`int`
    - 默认值：`7`
    - 需要：`limitReturnValue == true`

  若 `limitReturnValue` 开启，则会限制 `maintainPrecision` 方法的返回值范围，使其绝对值不超过 `10^maxNoiseLogarithmValue`。

  此值小于 26 将阻止边缘之地生成（这是其设计用途），小于 9
  则会阻止噪声溢出（即边境之地不再生成），过小的值同样会导致正常地形出现问题，详见 [maintainPrecision 方法](Reference.MaintainPrecision.zh#限制返回值范围)
  中的“限制返回值范围”部分。


- `globalBigDecimalOffset`：全局坐标偏移 (X, Y, Z)
    - 类型：`String[3]`
    - 默认值：`["0", "0", "0"]`

  将世界生成平移指定的距离，单位为方块，详见下文。


- `globalBigDecimaScale`：全局坐标缩放 (X, Y, Z)
    - 类型：`String[3]`
    - 默认值：`["1", "1", "1"]`

  以世界原点为中心，将世界生成缩放指定的倍数。

  同上一项，这两项的三个元素从左到右（在配置界面为从上到下）分别对应 X、Y、Z 轴的分量。其中任何一项都必须是一个能被转换为
  `BigDecimal` 值的字符串，支持的格式包括纯数字（如 `123.123`）和科学记数法（如 `1.23e4`）。

  有关世界生成重定位（缩放和偏移）功能的详细说明，请参考[世界生成重定位功能详解](UserGuide.WorldgenReposition.zh)。


- `replaceDefaultFluid` / `replaceDefaultFluidBlock`：替换默认流体
    - 类型：`boolean` / `String`
    - 默认值：`false` / `"minecraft:air"`
    - 需要：无 / `replaceDefaultFluid == true`

  若 `replaceDefaultFluid` 开启，则将各维度的默认流体（主世界的水和下界的熔岩）替换成 `replaceDefaultFluidBlock`
  ，通常替换成空气，以防止流体过多导致游戏卡顿。目前仅能替换海洋和含水层中的流体。

  其中，`replaceDefaultFluidBlock` 需要填写方块的 ID，例如 `"minecraft:water"`，可以省略前缀 `"minecraft:"`。

#### 实验性设置

- `bigIntegerRewrite`：使用BigInteger生成地形
    - 类型：`boolean`
    - 默认值：`false`

  若开启，则会在重定位时使用高精度数据类型来计算坐标，以避免精度损失。同时使得偏移和缩放功能可以被应用到更多的生成器上。

  开启后还会导致调试屏幕中的 `TerrainXYZ` 行的显示格式发生变化，详见上文。

  有关此选项对于重定位功能的具体影响，请参考[世界生成重定位功能详解](UserGuide.WorldgenReposition.zh#精度损失和-biginteger-重写)
  中的“精度损失和 BigInteger 重写”部分。


- `extraYOffset`：Y轴扩展偏移
    - 类型：`boolean`
    - 默认值：`false`

  若开启，则会使偏移与缩放功能可以影响更多的、与 Y 轴密切相关的地形生成算法，例如地形的海拔、海平面等。

  有关此选项对于重定位功能的具体影响，请参考[世界生成重定位功能详解](UserGuide.WorldgenReposition.zh#Y-轴扩展偏移)中的“Y
  轴扩展偏移”部分。


- `replaceUndergroundLava` / `replaceUndergroundLavaBlock`：替换地底熔岩
    - 类型：`boolean` / `String`
    - 默认值：`false` / `"minecraft:air"`
    - 需要：无 / `replaceUndergroundLava == true`

  在生成含水层时，所有位置高度低于 -54 并且低于本维度的海平面高度的空气都会被填充为熔岩（坐标和填充的方块都是硬编码的），这些熔岩被称为地底熔岩。

  类似于 `replaceDefaultFluid`，若 `replaceUndergroundLava` 开启，则会将地底的熔岩替换成 `replaceUndergroundLavaBlock`
  。由于含水层生成机制复杂，本功能目前存在较多 bug，请谨慎使用。

### 实用调整

- `fixEndRings`：修复“末地环”
    - 类型：`boolean`
    - 默认值：`false`

  “末地环”是一种存在于末地中的距离现象。由于整数溢出，末地的地形会在以世界原点为中心的若干个圆形区域中缺失（[MC-159283](https://bugs.mojang.com/browse/MC-159283)
  ），这些区域被称为“末地环”；该现象从 X/Z = ±370,720 至 524,287 开始出现，直到 X 和 Z 都为 ±30,000,317 时在世界界限范围内发生最后一次，共发生
  6,549 次。（本段摘自 Minecraft Wiki）

  开启此选项后，“末地环”将被修复（不再生成）。


- `fixChunkGenerationOutOfBound`：修复在远处生成区块时的崩溃
    - 类型：`boolean`
    - 默认值：`false`

  从 1.21.2 开始，Minecraft 添加了一个人为的限制，在生成区块前会检查将要生成的区块的 X/Z 坐标是否超过
  ±33552992（方块坐标），若是，则会抛出 `IllegalStateException("Trying to create chunk out of reasonable bounds: " + pos)`
  异常并导致游戏崩溃。

  开启此选项后，该限制将被移除，生成器可以在更远处生成区块。


- `expandDatapackValueRange`：扩展数据包字面量取值范围
    - 类型：`boolean`
    - 默认值：`false`
    - 需要重启游戏以生效

  在数据包的密度函数定义文件中，许多字面量的取值范围都受到人为限制。包括常数取值以及密度函数 `minecraft:old_blended_noise`
  中各参数的取值。开启此选项后，这些限制将被解除。


- `expandWorldBorder`：扩展世界边界
    - 类型：`boolean`
    - 默认值：`false`
    - 需要重启游戏以生效

  移除 X/Z = ±30000000 处的空气墙，玩家可以在更远处进行探索，世界生成也可以在这之外进行。同时，`tp`、`worldborder`
  等命令中坐标参数的范围限制也会被移除。

  世界边界本身仍然存在，但可以通过 `worldborder` 命令来将其边长设置为非常大的值，效果类似于移除。


- `fixMineshaftCannotGenerate`：修复废弃矿井无法生成导致崩溃
    - 类型：`boolean`
    - 默认值：`false`

  从 1.21.x 开始，由于整数溢出，试图在 X/Z 坐标超过 ±1073741824 的位置生成废弃矿井时，会导致游戏崩溃。开启此选项后，废弃矿井的正常生成范围将被扩展到
  32 位整数的范围。

### 不在配置界面中的配置项

- `CONFIG_VERSION`
    - 类型：`int`
    - 默认值：`3`

  配置文件版本号，用于检查是否需要更新。通常不需要手动修改。


- `publicTerrainPos`
    - 类型：`boolean`
    - 默认值：`false`

  （尚未实现，目前无效果）在服务器上开启后，服务器内的所有玩家都可以看到调试屏幕中的 `TerrainXYZ` 行，其数据来源与服务器同步。