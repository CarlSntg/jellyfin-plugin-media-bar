# Installing this fork on a Jellyfin server

This fork (CarlSntg/jellyfin-plugin-media-bar, branch `feat/admin-config-lock`) is
upstream IAmParadox27/jellyfin-plugin-media-bar plus:

- admin-enforced config for the per-user settings panel (since 3.0.1.0)
- **3.0.2.1:** synced with upstream 3.0.2.0 (MakD v6.1.3), and the home rows no longer slide up under the slideshow while
  scrolling on mobile (see "What the 3.0.2.1 fix changes" below)

## Requirements

- Jellyfin **12.4.x** (the build targets ABI 12.4.0.0)
- **File Transformation 3.x** installed and enabled (the Media Bar depends on it)

## 1. Install or update the plugin

Pick one of the two routes.

### Route A: from the fork's plugin repository (recommended)

1. Dashboard > Plugins > **Repositories** (on older dashboards: Catalog > the gear icon).
2. If it is not there yet, add a repository:
   - Name: `Media Bar (CarlSntg)`
   - URL: `https://raw.githubusercontent.com/CarlSntg/jellyfin-plugin-media-bar/manifest/manifest.json`
3. If the official `iamparadox.dev` repository is also listed, its Media Bar has
   the same plugin GUID. Whichever repository publishes the higher version wins, so
   the next official release (e.g. 3.0.3.0) will replace this fork when it auto-updates. Either remove
   that repository, or turn off auto-update for Media Bar after installing.
4. Catalog > **Media Bar** > choose **3.0.2.1** > Install.
5. **Restart Jellyfin.**

### Route B: manual install from the zip

1. Get `Release-12.4.0.zip` from the GitHub release
   (or `dist/Release-12.4.0-3.0.2.1.zip` from a local build).
2. Stop Jellyfin.
3. Open the plugins folder:
   - Windows: `C:\ProgramData\Jellyfin\Server\plugins\`
   - Linux (package): `/var/lib/jellyfin/plugins/`
   - Docker: `<your /config volume>/plugins/`
4. Delete the old `Media Bar_<version>` folder (e.g. `Media Bar_3.0.2.0`), so two versions don't both load.
5. Create `Media Bar_3.0.2.1` and extract the zip into it, so the folder holds
   `Jellyfin.Plugin.MediaBar.dll`, `.deps.json`, `.pdb` and `logo.png`.
   On Linux or Docker, make sure the folder is owned by the user Jellyfin runs as
   (`chown -R jellyfin:jellyfin ...`).
6. Start Jellyfin. Dashboard > Plugins should now show Media Bar **3.0.2.1** as *Active*.

## 2. Make sure the server uses the embedded frontend

The fix is in the `slideshowpure.js` that is **embedded in the plugin DLL**. The
plugin can also load the frontend from jsDelivr (upstream IAmParadox27), and that
copy **does not have this fix**.

Dashboard > Plugins > Media Bar > settings, **Version String** field:

| Value                     | Result                                   |
|---------------------------|------------------------------------------|
| `embedded` (the default)  | Uses the fork's embedded JS: **has the fix** |
| `3.0.2.1`                 | Same as embedded                         |
| `latest`, `main`, a tag…  | Loads upstream from the CDN: **no fix**  |

Set it to `embedded` and Save.

## 3. Remove the standalone scroll-fix script, if you added one

If you pasted `mediabar-scroll-fix.js` into **JavaScript Injector** (Dashboard >
Plugins > JavaScript Injector) or a similar plugin as a stopgap, delete that entry
and save. The plugin now contains the same fix. Leaving it in is harmless, because
it replaces `LayoutSync.update()` with equivalent code, but it is redundant.

## 4. Clear client caches

Jellyfin web clients cache the old script aggressively.

- **Desktop browser:** hard refresh (Ctrl+Shift+R / Cmd+Shift+R). If that isn't
  enough: DevTools > Network > tick *Disable cache* > reload.
- **iOS Safari / home-screen app:** close every Jellyfin tab. Then Settings >
  Safari > Advanced > Website Data > delete your server's entry. For a home-screen
  app, delete it and add it again.
- **Android Chrome:** Site settings > your server > Clear & reset.
- **Jellyfin mobile apps (wrapping the web UI):** force-close the app; if needed,
  clear its cache or storage.

## 5. Check that it works

1. Open the server's home page on a phone and scroll the home rows up and down.
   Also scroll fast enough to collapse the Safari toolbar, and wait for lazy rows
   to load. The rows should stay below the slideshow and not jump up.
2. To confirm the right script is being served, open
   `https://<your-server>/MediaBar/slideshowpure.js` and search for `documentTop`.
   If it is missing, the old script is still served: recheck steps 1–2 and restart
   Jellyfin.
3. Optional, from a desktop DevTools console on the home page:

   ```js
   getComputedStyle(document.documentElement).getPropertyValue("--slideshow-page-offset")
   ```

   Run it at the top of the page and again after scrolling. The value should be
   the same both times. Before the fix it grew with the scroll distance.

## What the 3.0.2.1 fix changes

`LayoutSync.update()` in `slideshowpure.js` measured the page offset as
`getBoundingClientRect().top + scrollTop` on the **first** `.page` in the DOM.
Jellyfin keeps hidden pages (`.page.hide`, `display: none`) around, and a hidden
page's `rect.top` is 0, so the "offset" became the current scroll distance and
was subtracted from the rows' `margin-top`. `update()` re-runs on window resize
(the iOS toolbar collapsing) and on ResizeObserver ticks (lazy-loaded rows), so
it fired mid-scroll and pulled the rows up under the slideshow.

It now measures the visible page (`.page:not(.hide)`) with `offsetTop`, which
does not depend on scroll position, and the ResizeObserver watches the page that
holds the rows rather than the first `.page`.

## Building a release yourself

```sh
# bump <Version> in the .csproj and AssemblyVersion in Properties/AssemblyInfo.cs, then:
dotnet publish src/Jellyfin.Plugin.MediaBar/Jellyfin.Plugin.MediaBar.csproj \
  -c Release -p:JellyfinVersion=12.4.0 -o build/
# zip these four files: Jellyfin.Plugin.MediaBar.dll, .deps.json, .pdb, logo.png
md5sum Release-12.4.0.zip   # the manifest "checksum" (uppercase)
```

Keep the fork's version above the official one you'd otherwise get (official
3.0.2.0 -> fork 3.0.2.1), or Jellyfin treats the fork as a downgrade.

Upload the zip as `Release-12.4.0.zip` to a GitHub release tagged with the
version. Then add a version entry at the top of `versions` in `manifest.json` on
the `manifest` branch, with the new `sourceUrl`, `checksum` and `timestamp`.
