# Windows Animations Plus

[RU](README.md) · **EN**

Windows Animations Plus builds on [Windows Animations](https://windhawk.net/mods/windows-animations), the original mod by ReDrag. FRe1ze maintains this fork and contributed selectable targets for Genie and Windows 10, taskbar positioning fixes and Russian settings.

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

On a classic taskbar, the mod searches the application button list. Tray icon targeting uses the Windows 11 notification area. If no eligible target is found, the animation uses a fallback position on the taskbar. The application decides when to hide its window to the tray. To animate that action, use **Close → Animate windows hidden to the tray**.

> ## ⚠️ **`PLEASE READ THESE NOTES:`**
> * **Packaged & System Apps:** Some protected or system-hosted windows, such as parts of Settings, Microsoft Store, and Windows shell surfaces, will not be animated because they bypass the mod's interception and use native Windows transitions instead.
> * **Browsers & Tray Apps:** Enable **"Animate windows hidden to the tray"** if you want close animations for apps such as Chrome, Edge, Discord, and Windhawk, because clicking the 'X' button may only hide their window or leave the app running instead of actually closing it.
> * **MMC Consoles:** Services, Task Scheduler, Event Viewer, and other `mmc.exe` snap-ins are excluded and use native Windows transitions.
> * **Excel:** Close animations use an unobscured screen snapshot, never `PrintWindow`. If the workbook window can't be captured safely, its close uses the native transition instead. When another workbook window remains open, Excel can finish closing while the captured image continues animating.

---
## Hybrid Renderer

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

A full-GPU prototype was tested before this hybrid design was chosen. Restores
benefited strongly, but ordinary minimizes and closes became slower because
their GPU output still had to synchronize with a layered window. A
DirectComposition minimize prototype removed that cost, but Windows' final
native taskbar handoff could intermittently flicker, so it was not shipped.

## More Information

ReDrag wrote the original Windows Animations mod on which this project is based. [ReDrag](https://github.com/redrag2105)

## Support

- FRe1ze — [DonationAlerts](https://www.donationalerts.com/r/ggcmrfreeze)
- ReDrag, original mod author — [Ko-fi](https://ko-fi.com/redrag2105)
