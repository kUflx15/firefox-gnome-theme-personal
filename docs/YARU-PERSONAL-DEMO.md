# Yaru-inspired personal demo

**Branch:** `demo/yaru-inspired-firefox-162`  
**Base:** [Firefox GNOME Theme](https://github.com/rafaelmardojai/firefox-gnome-theme)  
**Intended environment:** Yaru-themed Ubuntu desktops, especially Ubuntu 26.10; Firefox 162-era UI and LibreWolf are the main testing targets.

## What this branch is

This is a personal visual experiment built on top of Firefox GNOME Theme. It keeps the original project's GNOME-oriented Firefox integration, but changes parts of its visual language to look closer to Ubuntu's **Yaru** theme.

The goal is not to reproduce every GTK Yaru detail exactly. Firefox's browser interface is styled through Firefox chrome CSS (principally `userChrome.css`), not by GTK styling every internal browser widget. The work therefore adapts Yaru's colors, dimensions, corner radii, shadows, and symbolic-icon approach to Firefox's own UI.

This branch is **vibe-coded**: changes have been developed iteratively with AI assistance, source inspection, and visual feedback from manual LibreWolf screenshots. It has not had the kind of systematic engineering review, automated regression testing, or broad platform testing expected of a maintained upstream project.

It is intended **for personal use and experimentation**. It is not an official Yaru theme, an official Firefox GNOME Theme release, or an endorsed/maintained product of Mozilla, GNOME, Ubuntu, or the upstream theme authors. Do not treat it as production-ready or package it for other users without independently reviewing and testing it.

The maintainer may or may not investigate or fix additional issues in the future. There is **no promise of ongoing maintenance, compatibility updates, or support**.

## Design goals

- **Yaru-inspired neutral surfaces:** warm, restrained light surfaces and charcoal dark surfaces, rather than simply recoloring the interface orange.
- **User-selected accent color:** accent-dependent states use Firefox's `AccentColor` plumbing where available. Ubuntu orange is not hard-coded as the universal accent; a user's blue, purple, green, or other configured accent should remain the accent.
- **Compact, consistent geometry:** button, menu, popover, and tab dimensions are tuned separately so changing one component does not unintentionally alter another.
- **Symbolic application-menu icons:** restore icons in Firefox's application menu using this theme's icon variables and Firefox's own packaged tab-group icon where appropriate.
- **Preserve Firefox identity:** website favicons remain website-specific. The personal LibreWolf new-tab favicon override belongs in the user's own profile CSS, not in this theme repository.

## Current changes

The list below describes the main differences in this branch relative to the fork's untouched `master` branch. It is a summary of the current demo, not a promise that every detail is a pixel-perfect Yaru port.

| Area | Files | What changed |
|---|---|---|
| Light, dark, and OLED-black palettes | `theme/colors/light.css`, `dark.css`, `black.css` | Yaru-inspired neutral window, view, sidebar, menu, and headerbar surfaces. The OLED variant no longer forces its own blue accent over the user's accent. |
| Design tokens and geometry | `theme/variables.css` | Separate button, tab, menu, popover, and dialog radii/sizes. Current key values include 6px button corners, 9px tab corners, 34px tabs, 8px menu corners, 15px popover corners, and 32px controls. |
| Tab bar | `theme/parts/tabsbar.css` | Tabs use dedicated `--gnome-tab-radius` and `--gnome-tab-height` tokens rather than inheriting button geometry. The existing `gnomeTheme.hideSingleTab` option remains available. |
| URL-bar autocomplete | `theme/parts/urlbar.css` | Firefox 158+ autocomplete results receive an opaque themed surface; the native Firefox 162 anchored-popup positioning is retained; results and rows are constrained to avoid hover overflow; popup elevation and row states are themed. A small background-colored corner-cap workaround masks a remaining cosmetic edge artifact in some Firefox/LibreWolf builds. |
| Application-menu icons | `theme/parts/app-menu-icons.css`, `theme/icons/*.svg`, `theme/icons/icons.css`, `theme/system-icons.css` | Symbolic icons are restored for Firefox's main application menu. The create-profile icon can use the system `contact-new-symbolic`; the tab-groups entry uses Firefox's packaged `chrome://browser/skin/tabs.svg`. |
| Theme integration and attribution | `theme/gnome-theme.css`, `README.md`, `LICENSES/MPL-2.0.txt` | Load the menu-icon stylesheet and document the adaptation from the iconized-main-menu technique in `firefox-csshacks`. |

### URL-bar artifact: known cosmetic workaround

The URL-bar autocomplete popup has had a persistent thin edge artifact around its upper corners in the LibreWolf testing screenshots. Several attempts to correct the underlying geometry were inconclusive. The current branch intentionally stops changing the popup's anchor-positioning model and instead overlays small caps in the popup's own background color at its upper corners.

This is a **visual masking workaround**, not a confirmed fix to Firefox's underlying rendering. It may need adjustment or removal if Firefox changes the popup's internal markup or styling. The rest of the autocomplete popup should remain functional; the workaround is only intended to conceal a few pixels at the corners.

The theme also constrains `.urlbarView-results` to the popup width because Firefox's native results container expands by its row gutters. This helps prevent suggestion hover backgrounds from escaping the surface.

## Preferences and optional features

The theme's standard required preferences are documented in the main README and `configuration/user.js`. Two optional preferences that are particularly relevant to this branch are:

- `gnomeTheme.systemIcons` — use icons supplied by the system icon theme for supported mappings. The actual result depends on the installed icon theme and Firefox/LibreWolf's `moz-icon://stock/` handling.
- `gnomeTheme.hideSingleTab` — hide the tab strip when only one tab is open. Move the New Tab button to another toolbar if you enable this.

The existing `gnomeTheme.noThemedIcons` preference can disable the theme's custom icon styling. Other optional features remain documented in the main README.

## Manual test installation

For a first test, use a **separate Firefox/LibreWolf profile** or back up the profile's `chrome` directory first. Avoid the upstream curl installer for this branch: it downloads the upstream project's release and is not a branch-specific installer.

1. Open the profile directory from `about:profiles` or `about:support`.
2. Inside that profile, create or open the `chrome` directory.
3. Clone this branch into a subdirectory:

   ```sh
   git clone --single-branch --branch demo/yaru-inspired-firefox-162 \
     https://github.com/kUflx15/firefox-gnome-theme-personal.git \
     firefox-gnome-theme-personal
   ```

4. At the beginning of the profile's `chrome/userChrome.css`, import the theme:

   ```css
   @import "firefox-gnome-theme-personal/userChrome.css";
   ```

5. Do the same for `chrome/userContent.css`:

   ```css
   @import "firefox-gnome-theme-personal/userContent.css";
   ```

6. Keep personal CSS rules **after** the theme import. This lets them override the theme and keeps them outside the cloned repository. In particular, a personal LibreWolf new-tab favicon rule can remain in the profile's own `userChrome.css`, with its SVG kept at the path referenced by that rule.
7. In `about:config`, ensure `toolkit.legacyUserProfileCustomizations.stylesheets` is `true`. The theme also relies on `svg.context-properties.content.enabled` for recolorable SVG icons.
8. Restart the browser.

When updating the demo clone, enter its directory and run `git pull`. Back up your profile-level CSS before changing imports. Removing the clone and its two import lines is sufficient to stop loading this theme; it does not require deleting unrelated profile CSS.

## Testing status and limitations

- Manual visual feedback has been provided from a LibreWolf installation on a Yaru-themed Ubuntu desktop.
- No automated browser-chrome test suite has been added for this branch.
- The theme has not been verified across all Firefox/LibreWolf versions, GTK themes, display scales, desktop environments, or operating systems.
- Firefox internal UI selectors and CSS variables can change between releases. A rule that works in one browser build may need revision in another.
- The current URL-bar corner mask is a known cosmetic compromise.
- System icon rendering and icon recoloring depend on the installed icon theme and browser implementation.

## Future work

There is no fixed roadmap. The maintainer may choose to polish existing components, investigate reported issues, update compatibility, or leave the branch as it is. Future fixes are possible, but not guaranteed.

## Credits and upstream relationship

This work is based on [Firefox GNOME Theme](https://github.com/rafaelmardojai/firefox-gnome-theme). The main-menu icon restoration is adapted from [MrOtherGuy's firefox-csshacks](https://github.com/MrOtherGuy/firefox-csshacks), also used by [WaveFox](https://github.com/QNetITQ/WaveFox); the applicable stylesheet is distributed under MPL-2.0, with a copy in `LICENSES/MPL-2.0.txt`.

This branch is a personal fork. Changes here should not be assumed to represent the direction, code, or support policy of the upstream Firefox GNOME Theme project.
