# Contributing to Calibre Modern GNOME

Ideas and reports of icons that are unclear, hard to see or out of place are welcome in the [issues](https://github.com/pan4ratte/calibre-modern-gnome/issues) or in the theme's [thread on the MobileRead forum](https://www.mobileread.com/forums/showthread.php?t=376583), ideally with a screenshot. Icons shared with the theme are licensed under CC BY-SA 4.0, like the rest of it (see the [License section](README.md#license) of the README).

## Key Principles

1. Use Ubuntu GNOME Yaru icons, particularly the Yaru-Blue version. I really like the GNOME iteration of Ubuntu Linux in terms of UI, and Yaru-Blue feels the most fitting in the calibre interface. If Yaru has a good icon for a certain UI element in calibre, use it.

2. If Yaru has no icon that fits, draw a new one in Yaru style. A Yaru icon with a similar meaning, changed or combined with other Yaru elements, is a good starting point.

3. No icons from other themes, websites or icon packs. Every icon in the theme is either a Yaru icon or drawn for this project, so the whole theme has one style and one license.

Every calibre icon is replaced this way.

## Development

This repository is meant to be cloned as calibre's `resources` folder, so calibre uses the icons in `images/` directly. Icons drawn for this project follow the [Yaru style guide](docs/yaru-style.md). `tools\theme.cmd` runs calibre's own icon theme tools on them (it needs calibre installed):

- `tools\theme.cmd check` lists calibre icons the theme does not have, icons calibre no longer uses, broken images and README tables that do not match the `images` folder.
- `tools\theme.cmd render` turns the icons drawn for this project, kept as SVG files in `src/`, into the 256×256 PNG files in `images/` that calibre uses (`src/mimetypes/` goes to `images/mimetypes/`). Edit the SVG, never the PNG. `src/archive/` keeps drafts that the theme doesn't use but might later; `render` skips them.
- `tools\theme.cmd preview` closes calibre, builds the theme, installs it in calibre and starts calibre again, so you see exactly what a release would look like. Close calibre jobs first, the restart stops them.
- `tools\theme.cmd build` saves the theme as a calibre icon theme `.zip` in `dist/`, named after the newest version in [CHANGELOG.md](CHANGELOG.md). This is the file to send for calibre's icon theme list.

## Updating the theme in calibre's list

Calibre's developer, Kovid Goyal, adds new versions to the list:

1. Release the new version: give its heading in [CHANGELOG.md](CHANGELOG.md) the version and date. The version number in calibre's list is the number of releases there (1.3.0 is version 4).
2. Run `tools\theme.cmd build`. Keep the title in `images/metadata.json`, "Modern GNOME", so the new version replaces the old one in the list, where the theme has that name.
3. Reply in the theme's [forum thread](https://www.mobileread.com/forums/showthread.php?t=376583) with the new `.zip` attached. Ask Kovid to update the theme, name its version, list the changes, and remind users to pick the theme again to get them. Replace the `.zip` in the first post too.
4. When it is updated, check in Change icon theme that the theme's version went up.
