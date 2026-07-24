**English** | [简体中文](UserGuide.FAQ.zh)

# FAQ

Below are some common problems you might encounter when using this mod and their corresponding solutions. Whether you're
a beginner or an advanced user, you can check this page anytime when you run into problems.

Also, before submitting an Issue or asking the author, please **make sure to read this page carefully** to ensure your
question hasn't already been answered, so you can avoid creating unnecessary Issues.

---

## Mod Usage

- Q: I've tried the example and saw something amazing. What should I do next?

- A: Welcome to the unknown! You've now seen what Ultimate Scaler can do. Here are a few ways to go deeper:
    1. Watch how others use it: My collaborators have made some exploration videos using this mod. Watching how they
       configure and use it is a great way to learn.
       > Note: These videos are in Chinese, if you don't understand Chinese, don't worry—you can still observe how the
       config screen is navigated and try mimicking the settings in your own game. I'll update this section if English
       videos become available in the future.
        - [隧穿之角？顶点边境？我们发现了MC当今版本边境之地中隐藏的惊天规律……【SysWOWBrO3&INF32768/边境之地第四季】](https://www.bilibili.com/video/BV15vEqzfEbw)
        - [全网首发！！！MC末地环最全最细研究，结论可能颠覆你的认知！【边境之地第四季·特别篇】](https://www.bilibili.com/video/BV1vK8LzbEcy)

    2. Experiment on your own: Tweak some options in the config screen and see what happens—don't be afraid to break
       things, that's part of the fun. Just remember to back up your worlds.

    3. Read the full configuration guide: If you want to know what each option does, check out
       the [Configuration Guide](UserGuide.Configuration.en).

    4. Visit the Wiki: For deeper technical documentation, head over to the [Project Wiki](Home).

  A user manual is still being written. In the meantime, experimentation is the best teacher!


- Q: How does the worldgen reposition function work? What's the principle behind the calculation?
- A: Please refer to [Worldgen Reposition Explanation](UserGuide.WorldgenReposition.en).


- Q: How does the "Far Lands Position" option work? And how does the divisor of the maintainPrecision method affect the
  position of the far lands?
- A: Please refer to [maintainPrecision Method](Reference.MaintainPrecision.en).


- Q: How to use the `locate pos` command?
- A: Please refer to [/locate pos](UserGuide.LocatePosCommand.en).

## Something Fells Off

- Q: Why are some world-generated content, like End islands, features, carvers, and aquifers, not affected by
  repositioning?
- A: Some worldgen content is completely generated using integer coordinates. Among these, things like End islands need
  specific options enabled to be affected. For more details,
  see [Worldgen Reposition Explanation](UserGuide.WorldgenReposition.en#supported-world-generation-content). However, a
  larger portion, including features, carvers, and aquifers, relies heavily on limited-size integer calculations. Due to
  technical limitations, they are currently almost impossible to reposition. Just stay tuned for future updates.


- Q: After I enabled the expanded boundary feature, I teleported really far away, and then the game froze/crashed/blocks
  stopped rendering/…
- A: Totally normal! Minecraft still has a lot of distance-related phenomena beyond the vanilla boundaries. You can
  check out [Minecraft Wiki/Java Edition Distance Effects[↗]](https://minecraft.wiki/w/Java_Edition_distance_effects) to
  see if what you encountered is listed there. If you’re sure the issue you ran into was caused by this mod, then it can
  basically be considered a bug, and you’re welcome
  to [submit an Issue](https://github.com/INF32768/UltimateScaler/issues/new/choose).


- Q: I set the worldgen shift and scale factor to huge values, and it generated really weird stuff.
- A: Same as above. But since there’s very little documentation on this, it’s hard to tell if it’s a bug introduced by
  the mod. Unless you have other evidence that the world shouldn’t generate this way at real coordinates, just treat it
  as a vanilla distance effect.


- Q: I turned off all modification features of the mod (all options left at default), but the world generated is
  different from a pure vanilla world with the same seed!
- A: This is **very likely** a bug introduced by the mod! But please note, according
  to [MC-55596[↗]](https://bugs.mojang.com/browse/MC/issues/MC-55596), even in vanilla, worlds generated from the same
  seed can have minor differences. If you confirm that the inconsistency you observed is always the same in vanilla,
  you’re also welcome to **submit an Issue**.

## Project Info

- Q: Can I include this mod in my modpack?
- A: Yes. But please note:
    - This mod is still under active development, so features and behavior may change.
    - Users of modpacks assume all risks associated with using this mod (save file corruption, game crashes, etc.)
      themselves.
    - If you include this mod in your modpack, feel free to let me know—I’d be happy to see it being used by more
      people.


- Q: Is there a way to donate?
- A: Not at the moment. I’m a student, and I develop this mod out of passion and curiosity, not for profit. Even if
  donations were available, I wouldn’t update any faster—school is always my top priority. If you really want to support
  me, **give the project a Star on GitHub** or **tell other enthusiasts about my mod**; that’s already the biggest
  encouragement for me.


- Q: Does this mod follow semantic versioning?
- A: Yes. Starting from version 0.4.0, the versioning follows **Semantic Versioning**:
    - **Major version**: significant architecture changes or incompatible updates
    - **Minor version**: new features added (backward compatible)
    - **Patch version**: bug fixes and tweaks

However, since this project is still actively being developed, before the 1.0.0 release, the major version usually won’t
increase even if there are backward-incompatible changes. For specific plans, see
the [Project Roadmap](Project.Roadmap.en).