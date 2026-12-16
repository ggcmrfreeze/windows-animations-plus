# Windows Animations Plus

**EN** · [RU](README.ru.md)

Based on [Windows Animations](https://windhawk.net/mods/windows-animations) by ReDrag. FRe1ze added taskbar, adaptive and tray target modes for Genie and Windows 10, refined target positioning on additional monitors and localized mod settings into Russian.

## Install and choose a language

1. Install [Windhawk](https://windhawk.net/).
2. Open the [mod source](windows-animations.wh.cpp) on GitHub and use **Download raw file**.
3. Enable developer mode in Windhawk. Choose **Create a new mod** and replace the template with the downloaded source. If you already have this local mod, open it in the editor and replace its source.
4. Choose **Compile Mod**, then open the mod’s settings.
5. Set the Windhawk interface language to **English** or **Русский**. The mod’s setting labels, descriptions and choices follow that language.

If the original catalog version is enabled, disable it before enabling this local build. Both versions manage the same window transitions.

## Minimize and restore target

For **Genie** and **Windows 10**, open **Minimize, restore, and launch → Minimize and restore target**.

| Mode | Target selection |
| --- | --- |
| Taskbar button | Uses the application’s taskbar button by default. |
| Adaptive | Tries the taskbar button first, then a matching visible tray icon. |
| Prefer tray icon | Tries a matching visible tray icon first, then the taskbar button. |

If no eligible target is found, the animation uses a fallback position on the taskbar. The application decides when to hide its window to the tray. To animate that action, use **Close → Animate windows hidden to the tray**.

> ## ⚠️ **`PLEASE READ THESE NOTES:`**
> * **Packaged & System Apps:** Some protected or system-hosted windows, such as parts of Settings, Microsoft Store, and Windows shell surfaces, will not be animated because they bypass the mod's interception and use native Windows transitions instead.
> * **Browsers & Tray Apps:** Enable **"Animate windows hidden to the tray"** if you want close animations for apps such as Chrome, Edge, Discord, and Windhawk, because clicking the 'X' button may only hide their window or leave the app running instead of actually closing it.
> * **MMC Consoles:** Services, Task Scheduler, Event Viewer, and other `mmc.exe` snap-ins are excluded and use native Windows transitions.
> * **Excel:** Close animations use an unobscured screen snapshot, never `PrintWindow`. If the workbook window can't be captured safely, its close uses the native transition instead. When another workbook window remains open, Excel can finish closing while the captured image continues animating.

---
&nbsp;

# 🏞️ Animation Gallery

### `Close Effects - 6 Styles`

| Animation&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Preview |
| --- | --- |
| **Square Shatter** | ![Square Shatter](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/a7e46c466c7b88552d5d92cad113b652fbd3f10e/shatter_close.gif) |
| **Thanos Snap** | ![Thanos Snap](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/0e0508083d6c3108b2b3da8c5f0140f01cd21e37/close_preview.gif) |
| **Perlin Dissolve** | ![Perlin Dissolve](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/a7e46c466c7b88552d5d92cad113b652fbd3f10e/perlin_close.gif) |
| **Cyber Glitch** | ![Cyber Glitch](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/cyber_glitch.gif) |
| **Retro TV Off** | ![Retro TV Off](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/tv_retro.gif) |
| **Pixel Melt** | ![Pixel Melt](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/pixel_melt.gif) |

---

### `Minimize, Restore and Launch - 8 Styles`

| Animation&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Preview |
| --- | --- |
| **Genie** | ![Genie](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/a7e46c466c7b88552d5d92cad113b652fbd3f10e/genie_preview.gif) |
| **Windows 10** | *Preview coming soon* |
| **Ink Splash** | ![Ink Splash](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/ff3a17e818f2d08e43ee4f79059b4ccb3c663cb0/ink_splash.gif) |
| **Scorch** | ![Scorch](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/scorch.gif) |
| **Splinter** | ![Splinter](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/splinter.gif) |
| **Mirage** | ![Mirage](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/mirage.gif) |
| **Stipple** | ![Stipple](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/stipple.gif) |
| **Swell** | ![Swell](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/b96dea88ab53f4b781e472d3683f645f4e368f8e/swell.gif) |

---

### `Alt+Tab Switch`

| View&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Preview |
| --- | --- |
| Before | ![Alt+Tab before](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/ba4e9efd647c954eb619ec2181d5435a80af7b15/switch_before.gif) |
| After | ![Alt+Tab with Windows Animations](https://raw.githubusercontent.com/redrag2105/windhawk-windows-animations-preview/ba4e9efd647c954eb619ec2181d5435a80af7b15/switch_after.gif) |

Compatible Simple Window Switcher builds also trigger this effect for confirmed
keyboard and touchpad selections. Both mods must support selection notifications;
cancelling the switcher does not trigger an animation.
Minimized selections use the restore animation instead of a second switch
effect. Compatible builds hand restoration to the target window's UI thread;
unsupported targets retain the switcher's native restore path.

---

&nbsp;

# ⚡ Hybrid Renderer  
The GPU toggles allow acceleration where it measured well; they do not force
every effect onto the GPU. Turning a toggle off forces its entire animation
group to use the CPU.

| Animation | Renderer selected | Why |
| --- | --- | --- |
| Normal minimize | CPU layered window | Faster in matched minimize tests and avoids native taskbar-state flicker. |
| Normal restore | D3D11 + DirectComposition | Avoids layered-window synchronization and is consistently faster. Show Desktop uses either the classic sequential mode or Windows' native batch animation, depending on its setting. |
| Animated launch | D3D11 + DirectComposition when warm and compatible; otherwise CPU | Reuses the restore path without making a cold GPU startup block the first window. |
| Close: Thanos or Perlin, 1 px blocks, at least 1.5 million source pixels | D3D11 + layered window | Dense particle work can outweigh the fixed synchronization cost. |
| Other close workloads | CPU layered window | Faster for ordinary windows, larger blocks, and the other four close effects. |
| Alt+Tab switch | Native DWM thumbnail | Independent of both GPU settings. |

A full-GPU prototype was tested before this hybrid design was chosen. Restores
benefited strongly, but ordinary minimizes and closes became slower because
their GPU output still had to synchronize with a layered window. A
DirectComposition minimize prototype removed that cost, but Windows' final
native taskbar handoff could intermittently flicker, so it was not shipped.

### Benchmark snapshot

These are ReDrag’s measurements of the upstream renderer configurations.

Lower frame cost is better. Values in parentheses are speedups over version
1.2.0. Each value is the geometric mean of per-effect median frame cost, with
10 measured animations per effect after two warm-up runs.

| Workload | 1.2.0 CPU | Optimized CPU | Forced-GPU prototype | Frame coverage 1.2/CPU/GPU |
| --- | ---: | ---: | ---: | ---: |
| Taskbar minimize, 8 effects | 1.29 ms | 1.30 ms (0.99x) | 3.71 ms (0.35x) | 100%/100%/100% |
| Taskbar restore, 8 effects | 1.35 ms | 1.39 ms (0.97x) | 0.45 ms (3.02x) | 100%/100%/100% |
| Normal close, 5 px, 6 effects | 1.97 ms | 1.95 ms (1.01x) | 4.78 ms (0.41x) | 100%/100%/100% |
| Full-screen dense close, 1 px, 3 effects | 16.28 ms | 9.97 ms (1.63x) | 9.19 ms (1.77x) | 29%/60%/57% |

[Benchmark notes](BENCHMARKS.md) · [Full upstream report](https://github.com/redrag2105/windhawk-windows-animations-preview/blob/windows-animations-v1.3.0/windows-animations-1.3.0-benchmarks.md)

---

&nbsp;

# ℹ️ More Information

## 📝 Credits
Special thanks to [@Abdullah Masood](https://github.com/Abdullah-Masood-05) for the Classic Genie animation from his [macOS Minimize Animation](https://windhawk.net/mods/macos-minimize-animation) mod.

The source is available under the [MIT license](LICENSE).

## Support

- FRe1ze — [DonationAlerts](https://www.donationalerts.com/r/ggcmrfreeze)
- ReDrag, original mod author — [Ko-fi](https://ko-fi.com/redrag2105)
