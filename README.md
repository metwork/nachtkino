# Nachtkino

A dark theme for Jellyfin Web with teal controls, a compact library menu and a home screen that adapts to what you’re watching.

![Ultrawide home screen with Continue Watching on the left, library shortcuts and Next Up on the right, and nine movie posters below](screenshots/home.webp)

## Install

Choose Jellyfin’s **Dark** theme. Paste the following line at the top of **one** Custom CSS field, save and reload Jellyfin.

```css
@import url("https://cdn.jsdelivr.net/gh/metwork/nachtkino@main/Nachtkino.css");
```

| Where to install | Who sees the theme |
| --- | --- |
| **Dashboard → Branding → Custom CSS** | Everyone using the web interface, including the sign-in screen |
| **Settings → Display → Custom CSS** | Only the current web client |

Already using the import above? It follows Stable automatically. If you’re switching from `Nachtkino-WIP.css`, Panorama or a pinned version, replace that import with the line above. Remove any duplicate imports.

For a local installation, paste the contents of [Nachtkino.css](Nachtkino.css) into the field instead. The Moflix wordmark and library icons are embedded in the stylesheet.

## Arrange your home screen

Open **Settings → Home** and put these sections first, in order.

1. **My Media** shows compact shortcuts to your libraries.
2. **Continue Watching** gives the current film or episode its own panel.
3. **Next Up** puts upcoming episodes beside that panel.
4. **Latest Media** adds full-width rows of recent titles.

The desktop layout starts at `70em` (about 1120 CSS pixels at the default font size). Nachtkino uses the positions of the first two sections to place the shortcuts and resume panel. If the wrong content appears in the large panel, check the section order first.

When there’s nothing to resume, the library shortcuts and episode row expand to fill the available width.

![Laptop view with full-width library shortcuts and Next Up above recently added movies](screenshots/laptop.webp)

## Browse and play

On desktop, hovering over a poster zooms the artwork while the episode count and action buttons stay in place. In search results, long movie titles can wrap to a second line.

![Movie details with a title logo, poster, playback controls, overview and track selectors](screenshots/movie.webp)

On an episode page, select the series logo to open the series. Movie logos replace the repeated title and have no click action. If a logo is unavailable, the text title remains. Playback keeps Jellyfin’s standard controls with a teal seek bar.

## Mobile

<table>
  <tr>
    <th>Home</th>
    <th>Sign in</th>
  </tr>
  <tr>
    <td valign="top"><img width="320" src="screenshots/mobile.webp" alt="Mobile library shortcuts above Continue Watching and Next Up"></td>
    <td valign="top"><img width="320" src="screenshots/login.webp" alt="Moflix sign-in screen with nine sample profiles in three columns and manual sign-in options"></td>
  </tr>
</table>

Apply the theme server-wide to style the sign-in screen. Clients that render Jellyfin Web can use custom CSS. Apps with their own native interface may ignore it.

All screenshots come from local previews with sample artwork and profiles. Your library, account names and available controls come from Jellyfin.

## Customize or remove

To change the accent color, put an override **below** the import.

```css
:root {
  --nk-accent: #50e1ce;
}
```

If you still see an older layout, check for a second import and reload with **Ctrl + F5** or restart the app. CDN caches can take time to refresh.

To uninstall, remove the import or pasted stylesheet along with your overrides, save and reload.
