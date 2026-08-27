# Build Setting

A Unity-Build-Settings-style packaging cockpit: pick a platform, manage the maps-to-cook list,
review and apply per-platform render settings, and package -all from one window instead of
hunting through Project Settings across every platform section.

**Unreal Engine 5.3+** · Editor-only module (loads with the Editor, adds nothing to packaged
builds) · Targets whichever platforms your editor install already supports

---

## Contents

- [Build Setting](#build-setting)
  - [Contents](#contents)
  - [Why one window](#why-one-window)
  - [Install](#install)
  - [Opening it](#opening-it)
  - [Platform tabs](#platform-tabs)
  - [Maps to Cook](#maps-to-cook)
  - [Prepare Environment](#prepare-environment)
  - [Build Configuration \& Package](#build-configuration--package)
  - [Restart required](#restart-required)
  - [Gotchas](#gotchas)
  - [Troubleshooting](#troubleshooting)

---

## Why one window

"Build for platform X" in stock Unreal means visiting Project Settings > Platforms, a handful of
per-platform ini sections, and the Packaging page -in whatever order you remember to check them.
Build Setting puts the parts you touch on every build in one place: which maps get cooked, what
render/texture settings that platform should run with, and the actual Package action, with a
platform tab strip across the top so switching targets doesn't mean leaving the window.

## Install

1. Place the `BuildSetting` folder into your project's `Plugins` directory.
2. Rebuild the project, or let the Editor prompt you to compile on next open.
3. Enable **Build Setting** in Edit → Plugins if it isn't already, and restart.

No project settings to configure beforehand -the window reads your project's existing packaging
configuration the first time it opens.

## Opening it

- The **Build Setting** button on the main level editor toolbar, next to the Play controls -always
  visible, no menu digging.
- Or **Tools > Build Setting** from the main menu.

## Platform tabs

The tab strip lists every platform your editor install actually has target-platform support for —
the same list the stock Platforms dropdown and Project Launcher use, not a fixed set baked into the
plugin. A platform whose SDK isn't installed still shows as a tab, just dimmed with a tooltip
explaining why it's unavailable, rather than disappearing and leaving you wondering where it went.

## Maps to Cook

Direct editor for the project's list of maps to include in a packaged build -the same list Project
Settings > Packaging shows, just easier to work with:

- **Add Current Level** -adds whatever map is open in the editor right now.
- **Add Selected** -adds the level(s) currently selected in the Content Browser.
- Each row shows a real level thumbnail and a native asset picker, so you can swap a map without
  removing and re-adding it.
- The delete icon on a row removes it from the list.
- **Right-click a row → Make Default** sets that level as the project's Game Default Map (the map
  that loads when nothing else is specified) -the same field Project Settings > Maps & Modes edits.
  The current default row is outlined in light yellow.

Every change here commits immediately; there's no separate save step.

## Prepare Environment

A per-platform diff/apply step for the render and packaging settings that actually matter for that
platform, so switching from "built for PC" to "built for mobile" doesn't mean hunting down five
different toggles by hand.

Click **Prepare Environment** on a platform tab and it compares your project's current settings
against a curated recommendation for that platform, shown as a checklist:

- Rows already matching the recommendation show as a greyed-out "Already matches recommended" line
  -nothing to do there.
- Rows that differ are checked by default. Uncheck anything you want to leave alone -for example,
  if you've already hand-tuned Lumen for PC and don't want it touched.
- **Check All** / **Uncheck All** for the whole list at once.
- **Apply Checked** writes only the checked rows. Unchecked rows are left exactly as they were.

**Desktop (Windows / Mac / Linux) recommended profile:**

| Setting | Recommended |
|---|---|
| Nanite | On |
| Shading Model | Deferred |
| Dynamic Global Illumination | Lumen |
| Reflection Method | Lumen |
| Shadow Map Method | Virtual Shadow Maps |
| Exclude Editor Content When Cooking | On |
| Texture Encode Speed | Fast |

**Windows only, in addition to the above:**

| Setting | Recommended |
|---|---|
| Target DirectX 12 (SM6) Only | On |

**Mobile (Android / iOS) recommended profile:**

| Setting | Recommended |
|---|---|
| Nanite | Off |
| Shading Model | Forward |
| Dynamic Global Illumination | None |
| Reflection Method | None |
| Shadow Map Method | Shadow Maps |
| Exclude Editor Content When Cooking | On |
| Texture Encode Speed | Fast |

**Android only, in addition to the above:**

| Setting | Recommended |
|---|---|
| Mobile Ambient Occlusion | On |
| Enable Local Lights (Mobile Forward) | On |
| Package Data Inside .apk | On |
| Texture Format | ASTC only (ETC2 / DXT off) |
| Virtual Texture Support | Off |
| Support Vulkan | On |
| Support OpenGL ES3.2 | Off |
| Support Vulkan Desktop [Experimental] | Off |

A platform with no curated profile (consoles, anything not listed above) shows Prepare Environment
disabled with a tooltip, rather than guessing at recommendations for a platform we haven't verified.

Applying here writes real per-platform overrides -Windows and Android (or any two platforms) can
hold different Nanite/Lumen/texture-format settings at the same time. Nothing is lost when the
editor restarts.

## Build Configuration & Package

The pinned footer bar at the bottom of the window, always visible regardless of scrolling:

- **Build Configuration** dropdown -Debug / DebugGame / Development / Test / Shipping, filtered to
  whichever configurations your engine build actually supports.
- **Package** button, showing the active tab's platform icon. Click it to build, cook, and package
  for real -you'll get a confirmation dialog first, then a progress window with live output and a
  Cancel button.

The Package button is disabled with a tooltip if the active platform's SDK isn't installed -no
launching a build that's guaranteed to fail partway through.

## Restart required

A small number of settings Prepare Environment can apply only take effect after an editor restart
(Nanite and Forward Shading are the two you're most likely to hit). If Apply Checked touches one of
these, a notification appears afterward -**Restart Now** restarts the editor immediately; dismissing
it just means the change takes effect next time you restart on your own.

## Gotchas

**Prepare Environment's recommendations are a curated starting point, not a lock.** Uncheck any row
you've deliberately tuned differently before hitting Apply Checked -it only ever touches what's
checked.

**A platform tab showing dimmed with a tooltip means its SDK isn't installed**, not that Build
Setting doesn't support it. Install the platform's SDK/extension through the Editor the normal way,
then reopen the window.

**Per-platform overrides mean the same setting can genuinely differ between platforms on purpose.**
If Nanite looks "on" on your Windows tab and "off" on Android, that's two independent overrides
doing exactly what Prepare Environment applied -not a bug.

## Troubleshooting

**The Package button is greyed out.**
Check the tooltip -it's almost always a missing SDK for the active platform tab. Install it via
Edit → Plugins → [platform] or the Platforms dropdown's own SDK setup flow, then come back.

**Prepare Environment says "no recommended profile for this platform."**
Only Windows, Mac, Linux, and Android currently ship a curated profile. Other platforms need their
settings adjusted through Project Settings directly for now.

**A map I removed from Maps to Cook still shows up in a package.**
Maps to Cook controls what's *explicitly* added; a map referenced by something already in that list
(a level streamed in via World Composition/World Partition, a hard reference from a Blueprint, etc.)
still gets pulled in through that reference regardless of whether it's listed here itself.

**I applied a setting and don't see any difference in-editor.**
Check for the restart notification -a handful of render settings only take effect after an editor
restart. If you dismissed it, restart manually.
