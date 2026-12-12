# LTF Jellyfin Themes

Custom CSS themes for the Jellyfin web client. No plugins, no JavaScript, no external assets.

## Themes

### LTF Azure 1.7.0

Dark, blue-accent theme: opaque surfaces, compact detail page, episode grid, uniform hover states, restyled navbar, styled Intro Skipper button.
Target: **Jellyfin Web 12.4**.

## Install

1. Open **Dashboard → General → Branding → Custom CSS**.
2. Paste the import line below, replacing whatever is in the field.
3. Save and hard-reload the page.

```css
@import url("https://cdn.jsdelivr.net/gh/LatinoF/LTF-Jellyfin-Themes@main/LTF-Azure/theme.css");
```

Uninstall: empty the Custom CSS field and save.

## Pinned version

`@main` always serves the newest commit. To freeze what you installed, use the tag:

```css
@import url("https://cdn.jsdelivr.net/gh/LatinoF/LTF-Jellyfin-Themes@v1.7.0/LTF-Azure/theme.css");
```

## Updating

jsDelivr caches branches for up to 12 hours. If a new version does not appear, purge the cache:

```
https://purge.jsdelivr.net/gh/LatinoF/LTF-Jellyfin-Themes@main/LTF-Azure/theme.css
```

Tags are cached permanently, which is why the pinned line never changes.

## Customization

Every color and size is a custom property declared at the top of `theme.css`. Override them after the import:

```css
@import url("https://cdn.jsdelivr.net/gh/LatinoF/LTF-Jellyfin-Themes@main/LTF-Azure/theme.css");

:root {
    --az-blue: #5794ff;
    --az-bg: #111318;
    --az-panel: #191b20;
    --az-radius: 9px;
}
```

## Compatibility

Custom CSS affects the Jellyfin **web client only**. Native apps ignore it.

Themes are built against a specific Jellyfin Web release. Jellyfin's DOM changes between releases, so a theme may need adjustment after a server upgrade.

## Themes index

| Folder | Theme | Version |
|---|---|---|
| `LTF-Azure/` | LTF Azure | 1.7.0 |

## License

MIT. See [LICENSE](LICENSE).
