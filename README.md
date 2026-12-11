<p align="center">
  <img src="images/icon.png" alt="ASCII Themes icon" width="88" height="88">
</p>

<h1 align="center">ASCII Themes for Orca</h1>

<p align="center">A little motion. A lot of characters.</p>

<p align="center">
  24 animated designs · 24 app themes · 24 terminal palettes · File and folder icons
</p>

![ASCII Themes: a preview of the collection in Orca](images/cover.png)

Bring your Orca workspace to life with wallpapers drawn in ASCII characters. Watch a clockwork solar system orbit a radiant central sun, a lakeside tree move through all four seasons, koi drift through a pond, northern lights move across the sky, Santa fly past the moon with his reindeer, a character-built Christmas tree rotate above a terminal grid, a night train cross the countryside, a windmill turn on a sunny meadow, ripples spread across a zen garden, hot-air balloons rise over the fields, steam curl up in a sunny café, or the Vietnamese flag wave over Ha Long Bay, with matching app and terminal colors, plus an ASCII file icon theme.

Every design includes a 30–32 second video loop, a still-image fallback, and coordinated application colors chosen for that artwork.

**Find it useful?** Please consider [giving this project a GitHub star](https://github.com/dohaidang/orca-theme-plugin). It helps other Orca users discover the themes and supports the project. Thank you!

## New in v2.0.1

- Reduces the installable plugin package below Orca's 50 MiB catalogue limit.
- Optimizes 21 wallpaper videos while preserving their resolution, frame rate, duration, H.264 compatibility, and silent playback.
- Keeps the original high-detail encodes for Four Seasons, Aurora, and Zen Garden.

## New in v2.0.0

![Helios Orrery ASCII wallpaper with a radiant central sun and orbiting planets](images/helios.png)

- Adds **Helios Orrery**, a new 60 FPS solar-system wallpaper with a central ASCII sun, eight orbiting planets, the Moon, an asteroid belt, Saturn's rings, and a seamless comet pass.
- Gives every Helios planet a brighter, distinct light-and-shadow palette so it remains clear against the deep-space background.
- Rebuilds the collection around smaller ASCII cells and smoother motion, with native 60 FPS animation where supported.
- Redesigns Neon City, Rainy Window, Coral Reef, Snowfall Cabin, Cherry Blossom, Windmill Meadow, Zen Garden, Hot Air Balloons, Lemon Café, Four Seasons, and the seasonal scenes with richer detail and more natural movement.
- Removes duplicated dark/light sidebar variants, leaving one coordinated app theme and one terminal palette for each artwork.
- Expands the catalogue to **24 wallpapers, 24 app themes, and 24 terminal palettes**.
- Refreshes the plugin cover with the complete 24-theme catalogue and Helios Orrery as the featured scene.

## New in v1.9.1

- Adds the complete **Four Seasons** animated wallpaper and matching terminal palette.
- Keeps the Four Seasons H.264 video within Orca's 8 MB plugin-media limit.
- Keeps the plugin catalogue focused on one app theme per artwork.
- Uses supported coordinated colors for Orca's host-owned sidebar surfaces.

> [!NOTE]
> Orca currently paints plugin wallpaper video beneath translucent terminal and chat surfaces only. The left workspace sidebar and right Explorer sidebar remain opaque host surfaces, so they receive coordinated theme colors but not the live video.

## Four Seasons

![Four Seasons ASCII wallpaper: an old tree and swing beside a lake in autumn](images/seasons.png)

**Four Seasons** follows one lakeside tree and its swing through spring blossoms, summer foliage and fireflies, autumn leaves, and winter snow. The scene uses a continuous character dissolve between seasons, then loops smoothly from winter back into spring.

## New in v1.8.0

<table>
  <tr>
    <td width="50%">
      <img src="images/santa.png" alt="Santa Flight ASCII wallpaper with Santa, reindeer, snow and a decorated tree">
    </td>
    <td width="50%">
      <img src="images/christmas.png" alt="Christmas.exe ASCII wallpaper with a rotating decorated tree and presents">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Santa Flight</strong></td>
    <td align="center"><strong>Christmas.exe</strong></td>
  </tr>
</table>

- **Santa Flight** brings the original `santa.py` scene into Orca with Santa, three running reindeer, falling presents, fireworks, layered snow and a moonlit landscape.
- **Christmas.exe** adapts `christmas_ascii.py` into a rotating character-built tree with a five-turn gold garland, depth-aware ornaments, gifts and a terminal-inspired perspective floor.
- Both designs include coordinated app colors, matching terminal palettes, 30-second seamless H.264 loops and still-image fallbacks.

## What's included

- **24 wallpaper designs:** 19 dark designs and five light designs: Cherry Blossom, Windmill Meadow, Zen Garden, Hot Air Balloons and Lemon Café.
- **24 app themes:** exactly one coordinated app theme for each wallpaper design.
- **24 terminal palettes:** a matching color palette for each scene.
- **ASCII · Icons:** a file and folder icon theme to complete the workspace.
- **Still-image fallbacks:** wallpapers remain available when video playback is unsupported or reduced motion is enabled.

The plugin is content only: it provides themes, images, videos, and icons. It runs no plugin code.

## Get started

### Requirements

| Orca version | Wallpaper support |
| --- | --- |
| 1.4.246–1.4.253 | Still wallpapers |
| 1.4.254 or newer | Animated wallpapers and still-image fallbacks |

### Install and choose a theme

1. Open **Settings → Plugins** in Orca and find **ASCII Themes** in the plugin list, then install and enable it. If you cannot find it there, use **Install plugin → Git URL** and enter `https://github.com/dohaidang/orca-theme-plugin` in **Repository URL**.
2. Open **Settings → Appearance → Interface** and select an `ASCII · …` design under **Dark theme** or **Light theme**. You can also use **Use now** on the plugin page.
3. Select **ASCII · Icons** under **Icon theme** in the same section if you want the matching file and folder icons.
4. Under **Settings → Appearance → Terminal → Terminal Themes**, choose the corresponding palette to match your terminal colors to the wallpaper.
5. **Last step: make the wallpaper visible.** Without this step you will not see any wallpaper. Apply the two settings in the note below.

> [!IMPORTANT]
> **⚠️ QUICK SETUP NOTE: DO THIS, OR YOU WILL NOT SEE THE WALLPAPER**
>
> Orca paints a theme's wallpaper only when these **two settings** are right:
>
> | Setting | Where to find it | Set it to |
> | --- | --- | --- |
> | **Background Opacity** | **Settings → Appearance → Interface → Advanced**<br>(also **Settings → Appearance → Terminal → Advanced → Background Opacity**) | **Less than `1`**. Around `0.1`–`0.4` works best |
> | **Reduce Visual Effects** | **Settings → Appearance → Interface → Advanced** | **Off** |
>
> 🪟 **On Windows**, if the wallpaper still does not show up, turn **Transparency effects** on in **Windows Settings → Personalization → Colors**.

Keep the Orca window focused to see the animation. Video playback pauses when Orca loses focus or a modal overlay is open, and your system's reduced-motion setting shows the still wallpaper instead.

## Explore the collection

Theme names in Orca begin with `ASCII ·`.

| Design | Scene |
| --- | --- |
| **Coral Sunburst** | A coral sun with lines of code scrolling past |
| **Cloud Drift** | White clouds moving through a blue sky |
| **Honu Lagoon** | Sea turtles over sand, coral, and swaying seaweed |
| **Koi Pond** | Koi, lotus flowers, lily pads, and spreading ripples |
| **Jellyfish** | Pulsing jellyfish rising with trailing tentacles |
| **Paper Boats** | Paper boats sailing across rolling waves |
| **Fireflies** | Fireflies drifting above tall grass |
| **Moonlit** | A crescent moon, moving clouds, stars, and shooting stars |
| **Aurora** | Northern lights over a mountain ridge |
| **Neon City** | A skyline with flickering windows and flying cars |
| **Rainy Window** | Rain streaks and droplets over blurred city lights |
| **Coral Reef** | Schools of fish, swaying coral, and rising bubbles |
| **Snowfall Cabin** | Falling snow and a cabin with a smoking chimney |
| **Cherry Blossom** | Petals drifting from a blossoming branch; the light design |
| **Việt Nam** | The national flag waving at dawn over Ha Long Bay, with boats and birds |
| **Night Train** | A lit night train crossing the countryside under the stars, with drifting smoke and a shooting star |
| **Windmill Meadow** | A windmill turning beside a tree on a sunny meadow, with clouds, wildflowers and butterflies; a light design |
| **Zen Garden** | Ripples spreading from mossy rocks in raked sand, with a falling maple, swaying bamboo and a glowing stone lantern; a light design |
| **Hot Air Balloons** | Hot-air balloons rising and swaying over patchwork fields and soft hills, with a low sun and drifting clouds; a light design |
| **Lemon Café** | Morning in a small café: leaf shadows swaying on the wall, steam curling from a cup, a bird crossing the window, lemons and a plant; a light design |
| **Santa Flight** | Santa and three reindeer cross a snowy moonlit sky, dropping presents as fireworks bloom above a decorated fir |
| **Christmas.exe** | A character-built Christmas tree slowly rotates with a spiral gold garland, colored ornaments, presents, snow and a terminal-style perspective grid |
| **Four Seasons** | One lakeside tree and swing transition through spring petals, summer fireflies, autumn leaves and winter snow |
| **Helios Orrery** | Eight planets orbit a radiant central sun with a moon, asteroid belt, Saturn's rings and a periodic comet at 60 fps |

## Coordinated application colors

Each wallpaper has one app theme with colors selected for its scene. App themes, terminal palettes, and file icons can still be selected independently.

Animated wallpaper is not rendered inside Orca's left workspace sidebar or right Explorer sidebar. Those host-owned surfaces use the selected theme's coordinated solid colors.

## Troubleshooting

### The wallpaper is missing

Check that an `ASCII · …` app theme is selected, **Background Opacity** is below `1`, and **Reduce Visual Effects** is off. Your system's reduced-transparency setting can also prevent the wallpaper from appearing.

### The wallpaper appears, but it does not move

- Use **Orca 1.4.254 or newer** for video playback.
- Focus the Orca window and return to the workspace from settings or modal dialogs.
- Check whether your system has reduced motion enabled; that setting intentionally keeps the still wallpaper.
- If animation stopped after updating the plugin, use **View → Force Reload**. On Windows, the shortcut is **Ctrl + Shift + R**. This reloads the interface and can clear an earlier video playback failure.

### The wallpaper makes text difficult to read

Increase **Background Opacity** until text is comfortable to read. Keep opacity below `1` to retain the wallpaper.

## Package contents

| Folder | Contents |
| --- | --- |
| `themes/` | 24 app theme files, one for each wallpaper design |
| `terminal/` | 24 terminal color palettes |
| `icons/` | The ASCII file and folder icon theme |
| `images/` | Wallpaper stills, video loops, the plugin icon, and cover image |

Wallpaper stills are **1920 × 1080 PNGs**. Videos are **960 × 540 H.264 MP4**, **20, 30 or 60 fps**, **30–32 seconds**, with no audio. Helios Orrery uses native 60 fps motion; every file remains within Orca's 8 MB plugin-media limit.

## Feedback and contributions

Found a problem or have an idea for a new scene? [Open an issue](https://github.com/dohaidang/orca-theme-plugin/issues). For display or playback issues, include your Orca version, the theme name, and a screenshot if possible.

Pull requests are welcome. Please keep changes focused and describe what they improve.

## License

[MIT](LICENSE)
