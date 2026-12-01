# Instructions for Claude

## Icon sources

The theme only uses two kinds of icons:

- icons from the Ubuntu Yaru icon theme (Yaru-Blue version), as they are or customized;
- icons drawn for this project in Yaru style.

Never add icons from other themes, websites or icon packs, even if their license allows it. Everything in the theme is licensed CC BY-SA 4.0 (see the License section in `README.md`), so every new icon must be shareable under it.

Use one of these values in the README "Source" column:

- `Yaru-Blue`
- `Yaru-Blue (customized)`
- `Mark Ingrem` (drawn for this project)

## Drawing icons

- Every icon drawn for this project has its source in `src/<icon-name>.svg`. `tools\theme.cmd render` turns it into `images/<icon-name>.png` (256×256; only `scene-divider` and `default_cover`, which aren't square, keep their sources' 600×30 and 1200×1600); file type icons go in `src/mimetypes/` and render to `images/mimetypes/`, device icons in `src/devices/` and render to `images/devices/`, plugin icons in `src/plugins/` and render to `images/plugins/`. Never edit those PNG files by hand. `src/archive/` keeps drafts set aside for later use; they aren't rendered and have no README row.
- Read `docs/yaru-style.md` before drawing. Yaru's general design drives every icon: match the closest Yaru icons of the same kind, build from Yaru's sources and templates, use Yaru's palette. If Yaru already has the icon, use Yaru's PNG. The guide's rules for a family of icons (such as text formatting) apply only to that family.
- When it isn't clear which approach fits an icon (which Yaru icons to match, Yaru's symbol or calibre's idea, color or neutral, code or Illustrator), ask the user before drawing and show the options.
- Add to the guide when a new rule is agreed with the user.
- Simple icons are written as SVG code. Icons with detailed artwork are made with the user in Adobe Illustrator: draft the SVG, open it in Illustrator by script, let the user refine it, then export and clean it (see "Working in Illustrator" in the guide).
- Check every new icon on light and dark backgrounds and at small sizes (16 to 48 px) before calling it done.

## Icon tables in README.md

The "Icons and Their Sources" section of `README.md` lists every icon in the theme, in these tables:

- "Icons without dark mode versions", with one "Icon" column;
- "Glyph icons with dark mode versions", with "Light theme" and "Dark theme" columns, for icons that have a `-for-dark-theme` version;
- "Icons in subfolders": one table for each subfolder of `images/` (`devices/`, `mimetypes/`, `plugins/`), in that order, with no headings or text between them, each with columns "File name" (the path, such as `mimetypes/pdf.png`), "Icon" and "Source".

Rules for the tables:

- Never keep the same icon in two tables. Move its row when it gets or loses a dark mode version.
- Update the row's "Source" column if the icon comes from a different source.
- Keep each table in alphabetical order by file name.
- Show icons as `<img src="images/<file>" width="96">` in centered columns, so the "Light theme" and "Dark theme" columns have the same width.

Calibre's `textures/` and its empty `blank.png` are not part of the theme (calibre leaves them out of icon themes): don't add them.

### New icons in calibre

All of calibre's icons are replaced, so the README has no status info. When a new calibre version adds icons (`tools\theme.cmd check` lists them as "calibre icons this theme does not have"):

1. Copy calibre's original icons into `images/`, so they can be seen in the README. This is the only exception to the icon sources above, and only until they are replaced.
2. Put them in a table of their own in the README, under the heading "### Waiting for an update" right after the introduction of "Icons and Their Sources" (add the heading if it isn't there), with columns "File name", "Icon" and "Source", the source being `Calibre original icon`. New icons in subfolders go there too, with their path.
3. While that table exists, say in the README's License section, and in the "license" of `images/metadata.json`, that the icons in it keep calibre's own license.
4. Tell the user about them.

When an icon is replaced, move its row to the table it belongs to. When the last one is, remove the heading, its table and the license notes.

## Tools

- Run `tools\theme.cmd check` after changing icons or the README tables, and fix every error it reports.
- After changing icons, run `tools\theme.cmd preview` yourself so the user sees them in calibre; don't ask the user to run it. It restarts calibre and stops running calibre jobs. It builds in memory and never touches `dist/`.
- Never run calibre's `read_theme_from_folder` on `images/` itself: it writes `.png` copies of the `.svg` icons into the folder it reads. `tools/theme.py` always works on a temporary copy.
- `tools\theme.cmd build` writes the release `.zip` to `dist/`, which is not committed. The theme version calibre sees is the number of released versions in `CHANGELOG.md`.

## Screenshots

`screenshots/` holds the README's screenshots: `main-light.png`, `main-dark.png`, `preferences-light.png` and `preferences-dark.png`. They follow the routine of the `calibre-lectrix-themes` repo's screenshots. To retake them:

1. Check that calibre has no running jobs. Back up `gui.json` and `global.py.json` from calibre's configuration folder.
2. Close calibre (`calibre-debug -s`) and wait until it has closed. Set `"language"` to `"en"` in `global.py.json` and `"color_palette"` to `"light"` in `gui.json`, then start calibre.
3. Use the user's main library, with the Lectrix themes plugin on. Place the main window with `SetWindowPos` at 160, 70, size 2240×1400 physical pixels (the capture is 2222×1391), select The Oxford Classical Dictionary and expand Tags in the Tag browser.
4. Bring each window to the front and grab it from the screen at its DWM frame bounds, with the pointer outside the window, so its border is included. Cut the corners to a 12 px radius with transparency. Take the main window and Preferences (its start page, at its own size).
5. Click Lectrix themes on the toolbar to switch to dark, and take both again.
6. Post clicks to calibre's window (`PostMessage`) instead of using the real mouse and keyboard, as the user may be working. Compare each grab with a `PrintWindow` capture (flag 2) to be sure no popup covers it; don't use that capture itself, as it draws the border black.
7. Look at every screenshot, then save it as an optimized PNG under the same name.
8. Put calibre back: main window maximized, calibre closed, `"language"` and `"color_palette"` as they were, calibre started again.

Tell the user about book titles that weren't in the earlier screenshots, and let them look before committing. Screenshots need no changelog entry.

## Changelog

Add an entry to `CHANGELOG.md` for every user-visible change (new or replaced icons, license, theme details), under a `## Unreleased` heading at the top. A release renames that heading to the version and date, for example `## 1.1.0 (2026-12-01)`.
