# Nachtkino

A dark, teal-accented theme for Jellyfin Web. Resume a film on the left, browse your libraries and upcoming episodes on the right, and keep a full row of large posters in view below.

![Nachtkino on an ultrawide display with Continue Watching beside My Media and Next Up](screenshots/home.webp)

## Install

Choose Jellyfin’s **Dark** theme and back up your existing custom CSS. Pick one place to install Nachtkino.

| Scope | Where to paste the CSS |
| --- | --- |
| All users, including the sign-in screen | **Dashboard → Branding → Custom CSS** |
| Your current web client | **Settings → Display → Custom CSS** |

Paste this line **at the top** of the CSS field, save, and reload Jellyfin.

```css
@import url("https://cdn.jsdelivr.net/gh/metwork/nachtkino@main/Nachtkino.css");
```

The import follows the latest version on `main`. If you prefer a local copy, paste the contents of [Nachtkino.css](Nachtkino.css) into the same field instead. The Moflix wordmark and library icons are embedded in the stylesheet.

**Upgrading from Panorama?** Replace the old `Nachtkino-Panorama.css` import with the line above. The desktop layout is now part of Nachtkino. If you already import `Nachtkino.css`, keep your current import.

## Set up the home screen

Under **Settings → Home**, arrange the first sections in this order.

1. **My Media** supplies the compact library buttons.
2. **Continue Watching** fills the large panel when you have something to resume.
3. **Next Up** shows the next episodes below the library buttons.
4. **Latest Media** adds the poster rows below.

The desktop layout starts at `70em` (about 1120 CSS pixels at the default font size). It uses the positions of the first two sections, so changing their order can put the wrong content in the large panel.

## Laptop and mobile previews

<table>
  <tr>
    <td width="80%" valign="top"><img src="screenshots/laptop.webp" alt="Laptop home screen with full-width library and episode rows"><br>When Continue Watching is empty, the library buttons and episode row expand across the screen.</td>
    <td width="20%" valign="top"><img src="screenshots/login.webp" alt="Mobile sign-in screen with the Moflix logo and nine sample profiles in three columns"></td>
  </tr>
</table>

The sign-in screen groups profiles in three columns and keeps Jellyfin’s available sign-in options. Apply the theme server-wide to see it before signing in.

These screenshots use a local preview with sample artwork and profiles. Your library, account names, and available controls come from Jellyfin.

## Customize or remove

To change the accent color, put an override **below** the import.

```css
:root {
  --nk-accent: #50e1ce;
}
```

- **Still seeing an older layout?** Reload with **Ctrl + F5** and check for a second theme import. CDN updates can take time to reach every cache.
- **No change in a native app?** Nachtkino works in clients that load Jellyfin Web custom CSS. Clients with their own native interface may ignore it.
- **To uninstall**, remove the import or the pasted stylesheet and any overrides you added, then save and reload.
