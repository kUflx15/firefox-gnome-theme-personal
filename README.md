<img src="icon.svg" alt="Firefox GNOME theme" width="128" align="left"/>

# Firefox GNOME theme

[![GitHub](https://img.shields.io/github/license/rafaelmardojai/firefox-gnome-theme.svg)](https://github.com/rafaelmardojai/firefox-gnome-theme/blob/master/LICENSE)
[![Donate](https://img.shields.io/badge/PayPal-Donate-gray.svg?style=flat&logo=paypal&colorA=0071bb&logoColor=fff)](https://paypal.me/RafaelMardojaiCM)
[![Liberapay](https://img.shields.io/liberapay/receives/rafaelmardojai.svg?logo=liberapay)](https://liberapay.com/rafaelmardojai/donate)

<br>

**A Yaru-inspired GNOME theme for Firefox**

This experimental fork retains the original GNOME integration while adopting Yaru's more compact geometry, neutral light/dark surfaces, and flatter component styling. Accent-dependent states continue to use the user's system accent color rather than hard-coding Ubuntu orange.

> [!WARNING]
> **Personal, experimental, vibe-coded branch.** `demo/yaru-inspired-firefox-162` is an informal, AI-assisted visual experiment for personal use. It is not an official Yaru theme or a supported upstream release, and it has not received systematic testing or review. I, kUflx15, may or may not make further fixes; there is no maintenance or compatibility guarantee.
>
> See [the Yaru demo documentation](docs/YARU-PERSONAL-DEMO.md) for the design goals, implemented changes, installation notes, and known limitations.


> [!WARNING]
> ### Disclaimer:
> Be aware that this theme might do things that are not supported by upstream Firefox. If you face an issue while using this theme, report it here first or test if it is reproducible in vanilla Firefox.
>
> If you are a software distribution maintainer, please do not ship these changes by default to your users unless you make it extremely clear that they are using a modified version of the Firefox UI.

## Screenshots

![Firefox with the Yaru-inspired theme, showing the browser window and DuckDuckGo home page](docs/screenshots/browser-window.webp)

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="docs/screenshots/context-menu.webp" alt="Firefox page context menu" width="220" />
        <br />
        <sub>Page context menu</sub>
      </td>
      <td align="center">
        <img src="docs/screenshots/application-menu.webp" alt="Firefox application menu" width="220" />
        <br />
        <sub>Application menu</sub>
      </td>
    </tr>
  </table>
</div>

### Address bar suggestions

![Firefox address bar showing search suggestions](docs/screenshots/address-bar-suggestions.webp)

## Description

This is a bunch of CSS code to make Firefox look closer to Ubuntu's Yaru GTK Theme and integrate Firefox better with the OS.

### Getting in Touch

You could message me in discord: mzko_ (Don't expect quick answers, I don't use discord often anymore.)

### Firefox versions support

The `demo/yaru-inspired-firefox-162` branch targets the Firefox 162-era browser UI. It has been tried informally in LibreWolf by me, but has no automated browser-chrome tests and is not guaranteed to work across releases. See [the Yaru demo documentation](docs/YARU-PERSONAL-DEMO.md).

Theme versions compatible with older Firefox releases are preserved as git tags.

# Installation

Download the branch as a .zip,  go to ```about:support``` and search for the Profile Directory button. Open it, create a chrome folder inside your profile folder and then unzip the archive inside. Then click the "Clear startup cache..." button. If done succesfully, Firefox should look more Yaru-y.


## Required Firefox preferences
We provide a **user.js** configuration file in `configuration/user.js` that enables some preferences required by this theme to work.

You should already have this file installed if you followed one of the installation methods, but in any case be sure this preferences are enabled under `about:config`:

- `toolkit.legacyUserProfileCustomizations.stylesheets`

	This preference is required to load the custom CSS in Firefox, otherwise the theme wouldn't work.

- `svg.context-properties.content.enabled`

	This preference is required to recolor the icons, otherwise you will get black icons everywhere.

> For other non essential preferences checkout `configuration/user.js`.

### Features

- **Main menu icons**

	Restore symbolic icons in Firefox's application menu. Uses this theme's GNOME/Yaru icon set and follows the `gnomeTheme.systemIcons` preference when enabled.

- **Hide single tab** `gnomeTheme.hideSingleTab`

	Hide the tab bar when only one tab is open.

	> **Note:** You should move the new tab button out of the tabbar or it will be hidden when there is only one tab. You can rearrange the toolbars doing a right-click on any toolbar and selecting "Customize Toolbar…".

- **Normal width tabs** `gnomeTheme.normalWidthTabs`

	Use normal width tabs as default Firefox.

- **Swap tab close button position** `gnomeTheme.swapTabClose`

	By default the tab close buttons follows the position of the window controls, this preference reverts that behavior.

- **Bookmarks toolbar under tabs** `gnomeTheme.bookmarksToolbarUnderTabs`

	Move Bookmarks toolbar under tabs.

- **Active tab contrast** `gnomeTheme.activeTabContrast`

	Add more contrast to the active tab.

- **Close only selected tabs** `gnomeTheme.closeOnlySelectedTabs`

	Show the close button on the selected tab only.

- **System icons** `gnomeTheme.systemIcons`

	Use system theme icons instead of Adwaita icons included by theme.

	> **Note:** This feature has a [known color bug](#icons-color-broken-with-system-icons).


- **No themed Icons** `gnomeTheme.noThemedIcons`

	Use default Firefox icons instead of the included icons.


- **Symbolic tab icons** `gnomeTheme.symbolicTabIcons`

	Make all tab icons look kinda like symbolic icons.

- **Hide WebRTC indicator** `gnomeTheme.hideWebrtcIndicator`

	Hide redundant WebRTC indicator since GNOME provides their own privacy icons in the top right.

- **Hide unified extensions button** `gnomeTheme.hideUnifiedExtensions`

	Hide unified extensions button from the navbar, you can also use `extensions.unifiedExtensions.enabled` instead, which is only going to work till Firefox 111.

- **Drag window from headerbar buttons** `gnomeTheme.dragWindowHeaderbarButtons`

	Allow dragging the window from headerbar buttons.

	> **Note:** This feature is BUGGED. It can activate the button with unpleasant behavior.

- **Tabs as headerbar** `gnomeTheme.tabsAsHeaderbar`

	Place the tabs on the top of the window, and use the tabs bar to hold the window controls, like Firefox's standard tab bar.
	
	> **Note:** Enabling with `gnomeTheme.hideSingleTab` will replace the single tab with a title bar.

- **OLED black theme** `gnomeTheme.oledBlack`

	Change the dark theme into the black variant.
	
- **Show "List All Tabs" button on overflow** `gnomeTheme.allTabsButtonOnOverflow`

	Show the `List All Tabs` button when the tabs bar is overflowing (when you have too many tabs that the width of the tabs no longer shrinks when new tabs are added).

- **Show "List All Tabs" button** `gnomeTheme.allTabsButton`

	Show the `List All Tabs` button all the time, like stock Firefox.
    
- **Align tab title and icon to left** `gnomeTheme.tabAlignLeft`

	Align the tab title and favicon to left of tab in place of center.
	
- **Bookmarks bar in fullscreen** `gnomeTheme.bookmarksOnFullscreen`

	 Show the bookmarks bar while in fullscreen.

### Extensions support

We also have optional features to enable support for some Firefox extensions.

> [!WARNING]
> Note that extension support is maintained by the community, so requests to support new extensions are not allowed, and the included extensions may be broken until someone shows up to fix them.

- **Adaptive Tab Bar Colour support** `gnomeTheme.extensions.adaptiveTabBarColour`

	> **Note:** Adaptive Tab Bar Colour presently hard-codes the colours for the home page (both normal as well as private windows). When navigating from the home page to any other page, the colour of the UI might momentarily switch to the original firefox home page colour before switching back to the expected colour (this is especially noticeable in private windows). This only happens when navigating from the homepage to another page, subsequent navigations should be unaffected.
	
## Known bugs

### CSD have sharp corners
See upstream [bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1408360).

#### Wayland fix:
1. Go to the `about:config` page
2. Search for the `layers.acceleration.force-enabled` preference and set it to true.
3. Now restart Firefox, and it should look good!

#### X11 fix:
1. Go to the `about:config` page
2. Type `mozilla.widget.use-argb-visuals`
3. Set it as a `boolean` and click on the add button
4. Now restart Firefox, and it should look good!

### Icons color broken with System icons
Icons might appear black where they should be white on some systems. I have no idea why, but you can adjust them directly in the `system-icons.css` file, look for `--gnome-icons-hack-filter` & `--gnome-window-icons-hack-filter` vars and play with css filters.

## Development

If you wanna mess around the styles and change something, you might find these
things useful.

To use the Inspector to debug the UI, open the developer tools (F12) on any
page, go to options, check both of those:

- Enable browser chrome and add-on debugging toolboxes
- Enable remote debugging

Now you can close those tools and press Ctrl+Alt+Shift+I to Inspect the browser
UI.

Also you can inspect any GTK3 application, for example type this into a terminal
and it will run Epiphany with the GTK Inspector, so you can check the CSS styles
of its elements too.

```sh
GTK_DEBUG=interactive epiphany
```

Feel free to use any parts of my code to develop your own themes, I don't force
any specific license on your code.

## Credits

The application-menu icon restoration in `theme/parts/app-menu-icons.css` is adapted from [MrOtherGuy's firefox-csshacks](https://github.com/MrOtherGuy/firefox-csshacks), also used by [WaveFox](https://github.com/QNetITQ/WaveFox). That file is licensed under MPL-2.0; see `LICENSES/MPL-2.0.txt`. Its icon mappings have been adapted to this theme's GNOME/Yaru symbolic icons.

The original GNOME Theme this was based on was developed by **[Rafael Mardojai CM](https://github.com/rafaelmardojai)** and [contributors](https://github.com/rafaelmardojai/firefox-gnome-theme/graphs/contributors). Based on **[Luna Kurame](https://github.com/lunakurame/firefox-gnome-theme)**'s original work.

## Donate
If you want to support development, consider donating to Rafael Mardojai CM via [PayPal](https://paypal.me/RafaelMardojaiCM). Also consider donating upstream, [Firefox](https://donate.mozilla.org/) & [GNOME](https://www.gnome.org/donate/).

PLEASE, Donate to them, their amazing work should be supported.
