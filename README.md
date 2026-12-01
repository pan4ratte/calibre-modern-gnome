<div align="center">
  <img src="images/calibre.png" width="128" height="128" alt="Calibre Modern GNOME logo">
  <h1>Calibre Modern GNOME</h1>
  <p>Modern, clean icon theme for calibre<br>in the style of Ubuntu's Yaru icons</p>
</div>

This is a Calibre icon theme, a modern and a clean one. All themes, that are currently available in the Calibre icon store, are morally deprecated and should be replaced with some modern alternative. This is that alternative. See [CHANGELOG.md](CHANGELOG.md) for the changes in each release.

## Installation

The theme is not in calibre's icon theme list yet, so for now it is installed by hand:

1. Download this repository (Code → Download ZIP) and unpack it.
2. In calibre, open Preferences → Advanced → Miscellaneous → Open calibre configuration directory.
3. Copy the `images` folder from the download into the `resources` folder there (create `resources` if it does not exist).
4. Restart calibre.

Icons in that folder are used instead of any icon theme chosen in calibre. To go back to the default icons, delete `resources/images` and restart calibre.

## Development

This repository is meant to be cloned as calibre's `resources` folder, so calibre uses the icons in `images/` directly. Icons drawn for this project follow the [Yaru style guide](docs/yaru-style.md). `tools\theme.cmd` runs calibre's own icon theme tools on them (it needs calibre installed):

- `tools\theme.cmd check` lists calibre icons the theme does not have, icons calibre no longer uses, broken images and README tables that do not match the `images` folder.
- `tools\theme.cmd render` turns the icons drawn for this project, kept as SVG files in `src/`, into the 256×256 PNG files in `images/` that calibre uses (`src/mimetypes/` goes to `images/mimetypes/`). Edit the SVG, never the PNG. `src/archive/` keeps drafts that the theme doesn't use but might later; `render` skips them.
- `tools\theme.cmd preview` closes calibre, builds the theme, installs it in calibre and starts calibre again, so you see exactly what a release would look like. Close calibre jobs first, the restart stops them.
- `tools\theme.cmd build` saves the theme as a calibre icon theme `.zip` in `dist/`, named after the newest version in [CHANGELOG.md](CHANGELOG.md). This is the file to send for inclusion in calibre's icon theme list.

## Key Principles

1. Use Ubuntu GNOME Yaru icons, particularly the Yaru-Blue version. I really like the GNOME iteration of Ubuntu Linux in terms of UI, and Yaru-Blue feels the most fitting in the calibre interface. If Yaru has a good icon for a certain UI element in calibre, use it.

2. If Yaru has no icon that fits, draw a new one in Yaru style. A Yaru icon with a similar meaning, changed or combined with other Yaru elements, is a good starting point.

3. No icons from other themes, websites or icon packs. Every icon in the theme is either a Yaru icon or drawn for this project, so the whole theme has one style and one license.

The goal is to replace every calibre icon this way. Icons that still come from other sources, including calibre's original icons, are listed under "Needs an update" until they are replaced.

## About the author

My name is Mark Ingrem. I build various tools for scientific research, and add-ons that make life easier for people using Obsidian and other programs. More of my projects can be found on my [GitHub](https://github.com/pan4ratte) page.

If Calibre Modern GNOME is useful to you, you can [support its development](https://pay.cloudtips.ru/p/c0e8eac4). The page takes cards issued in Russia.

## License

The theme is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](LICENSE) (CC BY-SA 4.0), the same license as the Yaru icons it is based on.

- Yaru icons are made by the [Yaru team](https://github.com/ubuntu/yaru) and licensed under CC BY-SA 4.0. Customized Yaru icons are shared under the same license.
- Icons drawn for this project are licensed under CC BY-SA 4.0.
- Icons that are not replaced yet (the "Needs an update" table, and the empty `blank.png`) keep their original licenses. Most of them are calibre's original icons, which come with calibre under its own licenses. Icons with an unknown source ("???") will be replaced first.

## Icons Update Status and Source

The tables below represent the current update status of each icon in the collection and its source. There is one section per status, and the icons in each table are listed in alphabetical order. Status options:

1. "Updated": icon was replaced with a Yaru icon or an icon drawn in Yaru style;
2. "Needs an update": icon should be replaced with a Yaru icon or an icon drawn in Yaru style.

"Updated" has two tables: icons without a dark mode version, and glyph icons that have one. In the second one, the "Light theme" column shows the icon calibre uses in light mode, and the "Dark theme" column the version it uses in dark mode.

Icons in the subfolders of `images/` (devices, file types, plugins and cover grid textures) are listed in more tables at the end, one per folder, under "Icons in subfolders", which show the status of each icon in their own column.

### Updated

#### Icons without dark mode versions

| File name                 | Icon                                                    | Source                 |
|---------------------------|:-------------------------------------------------------:|------------------------|
| add_book.png              | <img src="images/add_book.png" width="96">              | Yaru-Blue (customized) |
| ai.png                    | <img src="images/ai.png" width="96">                    | Mark Ingrem            |
| apple-touch-icon.png      | <img src="images/apple-touch-icon.png" width="96">      | Mark Ingrem            |
| beautify.png              | <img src="images/beautify.png" width="96">              | Mark Ingrem            |
| blank.png                 | <img src="images/blank.png" width="96">                 | Calibre original icon  |
| book.png                  | <img src="images/book.png" width="96">                  | Yaru-Blue (customized) |
| bookmarks.png             | <img src="images/bookmarks.png" width="96">             | Mark Ingrem            |
| books_in_series.png       | <img src="images/books_in_series.png" width="96">       | Mark Ingrem            |
| bookshelf.png             | <img src="images/bookshelf.png" width="96">             | Mark Ingrem            |
| calibre.png               | <img src="images/calibre.png" width="96">               | Mark Ingrem            |
| character-set.png         | <img src="images/character-set.png" width="96">         | Yaru-Blue              |
| code.png                  | <img src="images/code.png" width="96">                  | Yaru-Blue              |
| column.png                | <img src="images/column.png" width="96">                | Mark Ingrem            |
| config.png                | <img src="images/config.png" width="96">                | Yaru-Blue              |
| connect_share.png         | <img src="images/connect_share.png" width="96">         | Yaru-Blue (customized) |
| connect_share_on.png      | <img src="images/connect_share_on.png" width="96">      | Yaru-Blue              |
| context_menu.png          | <img src="images/context_menu.png" width="96">          | Yaru-Blue              |
| convert.png               | <img src="images/convert.png" width="96">               | Yaru-Blue              |
| cover_flow.png            | <img src="images/cover_flow.png" width="96">            | Mark Ingrem            |
| dialog_error.png          | <img src="images/dialog_error.png" width="96">          | Yaru-Blue              |
| dialog_information.png    | <img src="images/dialog_information.png" width="96">    | Yaru-Blue              |
| dialog_question.png       | <img src="images/dialog_question.png" width="96">       | Yaru-Blue              |
| dialog_warning.png        | <img src="images/dialog_warning.png" width="96">        | Yaru-Blue              |
| dictionary.png            | <img src="images/dictionary.png" width="96">            | Yaru-Blue              |
| document-encrypt.png      | <img src="images/document-encrypt.png" width="96">      | Yaru-Blue              |
| document-import.png       | <img src="images/document-import.png" width="96">       | Yaru-Blue              |
| document-new.png          | <img src="images/document-new.png" width="96">          | Yaru-Blue              |
| document_open.png         | <img src="images/document_open.png" width="96">         | Yaru-Blue              |
| donate.png                | <img src="images/donate.png" width="96">                | Mark Ingrem            |
| dot_green.png             | <img src="images/dot_green.png" width="96">             | Yaru-Blue (customized) |
| dot_red.png               | <img src="images/dot_red.png" width="96">               | Yaru-Blue (customized) |
| download-metadata.png     | <img src="images/download-metadata.png" width="96">     | Yaru-Blue              |
| drm-locked.png            | <img src="images/drm-locked.png" width="96">            | Yaru-Blue (customized) |
| drm-unlocked.png          | <img src="images/drm-unlocked.png" width="96">          | Yaru-Blue (customized) |
| edit-copy.png             | <img src="images/edit-copy.png" width="96">             | Yaru-Blue              |
| edit-cut.png              | <img src="images/edit-cut.png" width="96">              | Yaru-Blue              |
| edit-paste.png            | <img src="images/edit-paste.png" width="96">            | Yaru-Blue              |
| edit-select-all.png       | <img src="images/edit-select-all.png" width="96">       | Yaru-Blue              |
| edit_book.png             | <img src="images/edit_book.png" width="96">             | Yaru-Blue              |
| edit_input.png            | <img src="images/edit_input.png" width="96">            | Yaru-Blue              |
| eject.png                 | <img src="images/eject.png" width="96">                 | Yaru-Blue              |
| embed-fonts.png           | <img src="images/embed-fonts.png" width="96">           | Yaru-Blue              |
| exec.png                  | <img src="images/exec.png" width="96">                  | Yaru-Blue              |
| external-link.png         | <img src="images/external-link.png" width="96">         | Yaru-Blue              |
| favicon-192.png           | <img src="images/favicon-192.png" width="96">           | Mark Ingrem            |
| favicon-512.png           | <img src="images/favicon-512.png" width="96">           | Mark Ingrem            |
| folder_saved_search.png   | <img src="images/folder_saved_search.png" width="96">   | Yaru-Blue              |
| font.png                  | <img src="images/font.png" width="96">                  | Yaru-Blue              |
| format-indent-less.png    | <img src="images/format-indent-less.png" width="96">    | Yaru-Blue              |
| format-indent-more.png    | <img src="images/format-indent-more.png" width="96">    | Yaru-Blue              |
| format-justify-center.png | <img src="images/format-justify-center.png" width="96"> | Yaru-Blue              |
| format-justify-fill.png   | <img src="images/format-justify-fill.png" width="96">   | Yaru-Blue              |
| format-justify-left.png   | <img src="images/format-justify-left.png" width="96">   | Yaru-Blue              |
| format-justify-right.png  | <img src="images/format-justify-right.png" width="96">  | Yaru-Blue              |
| fts.png                   | <img src="images/fts.png" width="96">                   | Yaru-Blue (customized) |
| gmail_logo.png            | <img src="images/gmail_logo.png" width="96">            | Mark Ingrem            |
| grid.png                  | <img src="images/grid.png" width="96">                  | Yaru-Blue              |
| h-ellipsis.png            | <img src="images/h-ellipsis.png" width="96">            | Yaru-Blue              |
| help.png                  | <img src="images/help.png" width="96">                  | Yaru-Blue              |
| heuristics.png            | <img src="images/heuristics.png" width="96">            | Yaru-Blue (customized) |
| hotmail.png               | <img src="images/hotmail.png" width="96">               | Mark Ingrem            |
| html-fix.png              | <img src="images/html-fix.png" width="96">              | Yaru-Blue (customized) |
| icon_choose.png           | <img src="images/icon_choose.png" width="96">           | Yaru-Blue              |
| identifiers.png           | <img src="images/identifiers.png" width="96">           | Mark Ingrem            |
| keyboard-prefs.png        | <img src="images/keyboard-prefs.png" width="96">        | Yaru-Blue              |
| languages.png             | <img src="images/languages.png" width="96">             | Yaru-Blue              |
| layout.png                | <img src="images/layout.png" width="96">                | Yaru-Blue              |
| library.png               | <img src="images/library.png" width="96">               | Mark Ingrem            |
| lookfeel.png              | <img src="images/lookfeel.png" width="96">              | Yaru-Blue              |
| lt.png                    | <img src="images/lt.png" width="96">                    | Mark Ingrem            |
| mail.png                  | <img src="images/mail.png" width="96">                  | Yaru-Blue              |
| network-server.png        | <img src="images/network-server.png" width="96">        | Yaru-Blue              |
| news.png                  | <img src="images/news.png" width="96">                  | Yaru-Blue              |
| plugboard.png             | <img src="images/plugboard.png" width="96">             | Yaru-Blue              |
| plugins.png               | <img src="images/plugins.png" width="96">               | Yaru-Blue              |
| print-preview.png         | <img src="images/print-preview.png" width="96">         | Yaru-Blue              |
| print.png                 | <img src="images/print.png" width="96">                 | Yaru-Blue              |
| publisher.png             | <img src="images/publisher.png" width="96">             | Mark Ingrem            |
| rating.png                | <img src="images/rating.png" width="96">                | Mark Ingrem            |
| reader.png                | <img src="images/reader.png" width="96">                | Yaru-Blue              |
| remove_books.png          | <img src="images/remove_books.png" width="96">          | Yaru-Blue              |
| reports.png               | <img src="images/reports.png" width="96">               | Yaru-Blue              |
| restart.png               | <img src="images/restart.png" width="96">               | Yaru-Blue              |
| save.png                  | <img src="images/save.png" width="96">                  | Yaru-Blue              |
| scheduler.png             | <img src="images/scheduler.png" width="96">             | Yaru-Blue              |
| scroll.png                | <img src="images/scroll.png" width="96">                | Mark Ingrem            |
| sd.png                    | <img src="images/sd.png" width="96">                    | Yaru-Blue              |
| search.png                | <img src="images/search.png" width="96">                | Yaru-Blue              |
| search_add_saved.png      | <img src="images/search_add_saved.png" width="96">      | Yaru-Blue              |
| search_delete_saved.png   | <img src="images/search_delete_saved.png" width="96">   | Yaru-Blue              |
| series.png                | <img src="images/series.png" width="96">                | Mark Ingrem            |
| similar.png               | <img src="images/similar.png" width="96">               | Yaru-Blue (customized) |
| store.png                 | <img src="images/store.png" width="96">                 | Yaru-Blue              |
| sync.png                  | <img src="images/sync.png" width="96">                  | Yaru-Blue              |
| tags.png                  | <img src="images/tags.png" width="96">                  | Mark Ingrem            |
| tb_folder.png             | <img src="images/tb_folder.png" width="96">             | Yaru-Blue              |
| template_funcs.png        | <img src="images/template_funcs.png" width="96">        | Yaru-Blue              |
| trash.png                 | <img src="images/trash.png" width="96">                 | Yaru-Blue              |
| trim.png                  | <img src="images/trim.png" width="96">                  | Yaru-Blue              |
| tweak.png                 | <img src="images/tweak.png" width="96">                 | Yaru-Blue              |
| tweaks.png                | <img src="images/tweaks.png" width="96">                | Yaru-Blue              |
| user_profile.png          | <img src="images/user_profile.png" width="96">          | Yaru-Blue              |
| v-ellipsis.png            | <img src="images/v-ellipsis.png" width="96">            | Yaru-Blue              |
| view-image.png            | <img src="images/view-image.png" width="96">            | Yaru-Blue              |
| view.png                  | <img src="images/view.png" width="96">                  | Yaru-Blue              |
| viewer.png                | <img src="images/viewer.png" width="96">                | Yaru-Blue              |
| vl.png                    | <img src="images/vl.png" width="96">                    | Mark Ingrem            |
| window-close.png          | <img src="images/window-close.png" width="96">          | Yaru-Blue              |
| wizard.png                | <img src="images/wizard.png" width="96">                | Yaru-Blue              |

#### Glyph icons with dark mode versions

| File name                      | Light theme                                                  | Dark theme                                                                 | Source                 |
|--------------------------------|:------------------------------------------------------------:|:--------------------------------------------------------------------------:|------------------------|
| arrow-down.png                 | <img src="images/arrow-down.png" width="96">                 | <img src="images/arrow-down-for-dark-theme.png" width="96">                | Mark Ingrem            |
| arrow-up.png                   | <img src="images/arrow-up.png" width="96">                   | <img src="images/arrow-up-for-dark-theme.png" width="96">                  | Mark Ingrem            |
| auto-reload.png                | <img src="images/auto-reload.png" width="96">                | <img src="images/auto-reload-for-dark-theme.png" width="96">               | Mark Ingrem            |
| auto-scroll.png                | <img src="images/auto-scroll.png" width="96">                | <img src="images/auto-scroll-for-dark-theme.png" width="96">               | Mark Ingrem            |
| auto_author_sort.png           | <img src="images/auto_author_sort.png" width="96">           | <img src="images/auto_author_sort-for-dark-theme.png" width="96">          | Mark Ingrem            |
| back.png                       | <img src="images/back.png" width="96">                       | <img src="images/back-for-dark-theme.png" width="96">                      | Mark Ingrem            |
| bullhorn.png                   | <img src="images/bullhorn.png" width="96">                   | <img src="images/bullhorn-for-dark-theme.png" width="96">                  | Mark Ingrem            |
| catalog.png                    | <img src="images/catalog.png" width="96">                    | <img src="images/catalog-for-dark-theme.png" width="96">                   | Mark Ingrem            |
| chapters.png                   | <img src="images/chapters.png" width="96">                   | <img src="images/chapters-for-dark-theme.png" width="96">                  | Mark Ingrem            |
| clear_left-for-light-theme.png | <img src="images/clear_left-for-light-theme.png" width="96"> | <img src="images/clear_left-for-dark-theme.png" width="96">                | Mark Ingrem            |
| close-for-light-theme.png      | <img src="images/close-for-light-theme.png" width="96">      | <img src="images/close-for-dark-theme.png" width="96">                     | Mark Ingrem            |
| compress-image.png             | <img src="images/compress-image.png" width="96">             | <img src="images/compress-image-for-dark-theme.png" width="96">            | Mark Ingrem            |
| copy-to-library.png            | <img src="images/copy-to-library.png" width="96">            | <img src="images/copy-to-library-for-dark-theme.png" width="96">           | Mark Ingrem            |
| debug.png                      | <img src="images/debug.png" width="96">                      | <img src="images/debug-for-dark-theme.png" width="96">                     | Mark Ingrem            |
| diff.png                       | <img src="images/diff.png" width="96">                       | <img src="images/diff-for-dark-theme.png" width="96">                      | Mark Ingrem            |
| document-split.png             | <img src="images/document-split.png" width="96">             | <img src="images/document-split-for-dark-theme.png" width="96">            | Mark Ingrem            |
| edit-clear.png                 | <img src="images/edit-clear.png" width="96">                 | <img src="images/edit-clear-for-dark-theme.png" width="96">                | Mark Ingrem            |
| edit-redo.png                  | <img src="images/edit-redo.png" width="96">                  | <img src="images/edit-redo-for-dark-theme.png" width="96">                 | Mark Ingrem            |
| edit-undo.png                  | <img src="images/edit-undo.png" width="96">                  | <img src="images/edit-undo-for-dark-theme.png" width="96">                 | Mark Ingrem            |
| filter.png                     | <img src="images/filter.png" width="96">                     | <img src="images/filter-for-dark-theme.png" width="96">                    | Mark Ingrem            |
| font_size_larger.png           | <img src="images/font_size_larger.png" width="96">           | <img src="images/font_size_larger-for-dark-theme.png" width="96">          | Mark Ingrem            |
| font_size_smaller.png          | <img src="images/font_size_smaller.png" width="96">          | <img src="images/font_size_smaller-for-dark-theme.png" width="96">         | Mark Ingrem            |
| format-fill-color.png          | <img src="images/format-fill-color.png" width="96">          | <img src="images/format-fill-color-for-dark-theme.png" width="96">         | Mark Ingrem            |
| format-list-ordered.png        | <img src="images/format-list-ordered.png" width="96">        | <img src="images/format-list-ordered-for-dark-theme.png" width="96">       | Mark Ingrem            |
| format-list-unordered.png      | <img src="images/format-list-unordered.png" width="96">      | <img src="images/format-list-unordered-for-dark-theme.png" width="96">     | Mark Ingrem            |
| format-text-bold.png           | <img src="images/format-text-bold.png" width="96">           | <img src="images/format-text-bold-for-dark-theme.png" width="96">          | Yaru-Blue (customized) |
| format-text-color.png          | <img src="images/format-text-color.png" width="96">          | <img src="images/format-text-color-for-dark-theme.png" width="96">         | Mark Ingrem            |
| format-text-heading.png        | <img src="images/format-text-heading.png" width="96">        | <img src="images/format-text-heading-for-dark-theme.png" width="96">       | Mark Ingrem            |
| format-text-hr.png             | <img src="images/format-text-hr.png" width="96">             | <img src="images/format-text-hr-for-dark-theme.png" width="96">            | Mark Ingrem            |
| format-text-italic.png         | <img src="images/format-text-italic.png" width="96">         | <img src="images/format-text-italic-for-dark-theme.png" width="96">        | Yaru-Blue (customized) |
| format-text-strikethrough.png  | <img src="images/format-text-strikethrough.png" width="96">  | <img src="images/format-text-strikethrough-for-dark-theme.png" width="96"> | Yaru-Blue (customized) |
| format-text-subscript.png      | <img src="images/format-text-subscript.png" width="96">      | <img src="images/format-text-subscript-for-dark-theme.png" width="96">     | Mark Ingrem            |
| format-text-superscript.png    | <img src="images/format-text-superscript.png" width="96">    | <img src="images/format-text-superscript-for-dark-theme.png" width="96">   | Mark Ingrem            |
| format-text-underline.png      | <img src="images/format-text-underline.png" width="96">      | <img src="images/format-text-underline-for-dark-theme.png" width="96">     | Yaru-Blue (customized) |
| forward.png                    | <img src="images/forward.png" width="96">                    | <img src="images/forward-for-dark-theme.png" width="96">                   | Mark Ingrem            |
| gear.png                       | <img src="images/gear.png" width="96">                       | <img src="images/gear-for-dark-theme.png" width="96">                      | Mark Ingrem            |
| generic-library.png            | <img src="images/generic-library.png" width="96">            | <img src="images/generic-library-for-dark-theme.png" width="96">           | Mark Ingrem            |
| highlight.png                  | <img src="images/highlight.png" width="96">                  | <img src="images/highlight-for-dark-theme.png" width="96">                 | Mark Ingrem            |
| highlight_only_off.png         | <img src="images/highlight_only_off.png" width="96">         | <img src="images/highlight_only_off-for-dark-theme.png" width="96">        | Mark Ingrem            |
| highlight_only_on.png          | <img src="images/highlight_only_on.png" width="96">          | <img src="images/highlight_only_on-for-dark-theme.png" width="96">         | Mark Ingrem            |
| insert-link.png                | <img src="images/insert-link.png" width="96">                | <img src="images/insert-link-for-dark-theme.png" width="96">               | Mark Ingrem            |
| jobs.png                       | <img src="images/jobs.png" width="96">                       | <img src="images/jobs-for-dark-theme.png" width="96">                      | Mark Ingrem            |
| list_remove.png                | <img src="images/list_remove.png" width="96">                | <img src="images/list_remove-for-dark-theme.png" width="96">               | Mark Ingrem            |
| marked.png                     | <img src="images/marked.png" width="96">                     | <img src="images/marked-for-dark-theme.png" width="96">                    | Mark Ingrem            |
| merge.png                      | <img src="images/merge.png" width="96">                      | <img src="images/merge-for-dark-theme.png" width="96">                     | Mark Ingrem            |
| merge_books.png                | <img src="images/merge_books.png" width="96">                | <img src="images/merge_books-for-dark-theme.png" width="96">               | Mark Ingrem            |
| metadata.png                   | <img src="images/metadata.png" width="96">                   | <img src="images/metadata-for-dark-theme.png" width="96">                  | Mark Ingrem            |
| minus.png                      | <img src="images/minus.png" width="96">                      | <img src="images/minus-for-dark-theme.png" width="96">                     | Mark Ingrem            |
| minusminus.png                 | <img src="images/minusminus.png" width="96">                 | <img src="images/minusminus-for-dark-theme.png" width="96">                | Mark Ingrem            |
| modified-for-light-theme.png   | <img src="images/modified-for-light-theme.png" width="96">   | <img src="images/modified-for-dark-theme.png" width="96">                  | Mark Ingrem            |
| next.png                       | <img src="images/next.png" width="96">                       | <img src="images/next-for-dark-theme.png" width="96">                      | Mark Ingrem            |
| notes.png                      | <img src="images/notes.png" width="96">                      | <img src="images/notes-for-dark-theme.png" width="96">                     | Mark Ingrem            |
| ok.png                         | <img src="images/ok.png" width="96">                         | <img src="images/ok-for-dark-theme.png" width="96">                        | Mark Ingrem            |
| page.png                       | <img src="images/page.png" width="96">                       | <img src="images/page-for-dark-theme.png" width="96">                      | Mark Ingrem            |
| plus.png                       | <img src="images/plus.png" width="96">                       | <img src="images/plus-for-dark-theme.png" width="96">                      | Mark Ingrem            |
| plusplus.png                   | <img src="images/plusplus.png" width="96">                   | <img src="images/plusplus-for-dark-theme.png" width="96">                  | Mark Ingrem            |
| polish.png                     | <img src="images/polish.png" width="96">                     | <img src="images/polish-for-dark-theme.png" width="96">                    | Mark Ingrem            |
| previous.png                   | <img src="images/previous.png" width="96">                   | <img src="images/previous-for-dark-theme.png" width="96">                  | Mark Ingrem            |
| quickview.png                  | <img src="images/quickview.png" width="96">                  | <img src="images/quickview-for-dark-theme.png" width="96">                 | Mark Ingrem            |
| random.png                     | <img src="images/random.png" width="96">                     | <img src="images/random-for-dark-theme.png" width="96">                    | Mark Ingrem            |
| reference.png                  | <img src="images/reference.png" width="96">                  | <img src="images/reference-for-dark-theme.png" width="96">                 | Mark Ingrem            |
| resize.png                     | <img src="images/resize.png" width="96">                     | <img src="images/resize-for-dark-theme.png" width="96">                    | Mark Ingrem            |
| rotate-right.png               | <img src="images/rotate-right.png" width="96">               | <img src="images/rotate-right-for-dark-theme.png" width="96">              | Mark Ingrem            |
| search_copy_saved.png          | <img src="images/search_copy_saved.png" width="96">          | <img src="images/search_copy_saved-for-dark-theme.png" width="96">         | Mark Ingrem            |
| send.png                       | <img src="images/send.png" width="96">                       | <img src="images/send-for-dark-theme.png" width="96">                      | Mark Ingrem            |
| smarten-punctuation.png        | <img src="images/smarten-punctuation.png" width="96">        | <img src="images/smarten-punctuation-for-dark-theme.png" width="96">       | Mark Ingrem            |
| snippets.png                   | <img src="images/snippets.png" width="96">                   | <img src="images/snippets-for-dark-theme.png" width="96">                  | Mark Ingrem            |
| sort.png                       | <img src="images/sort.png" width="96">                       | <img src="images/sort-for-dark-theme.png" width="96">                      | Mark Ingrem            |
| spell-check.png                | <img src="images/spell-check.png" width="96">                | <img src="images/spell-check-for-dark-theme.png" width="96">               | Mark Ingrem            |
| split.png                      | <img src="images/split.png" width="96">                      | <img src="images/split-for-dark-theme.png" width="96">                     | Mark Ingrem            |
| subset-fonts.png               | <img src="images/subset-fonts.png" width="96">               | <img src="images/subset-fonts-for-dark-theme.png" width="96">              | Mark Ingrem            |
| swap.png                       | <img src="images/swap.png" width="96">                       | <img src="images/swap-for-dark-theme.png" width="96">                      | Mark Ingrem            |
| sync-right.png                 | <img src="images/sync-right.png" width="96">                 | <img src="images/sync-right-for-dark-theme.png" width="96">                | Mark Ingrem            |
| toc.png                        | <img src="images/toc.png" width="96">                        | <img src="images/toc-for-dark-theme.png" width="96">                       | Mark Ingrem            |
| unpack-book.png                | <img src="images/unpack-book.png" width="96">                | <img src="images/unpack-book-for-dark-theme.png" width="96">               | Mark Ingrem            |
| view-refresh.png               | <img src="images/view-refresh.png" width="96">               | <img src="images/view-refresh-for-dark-theme.png" width="96">              | Mark Ingrem            |
| width.png                      | <img src="images/width.png" width="96">                      | <img src="images/width-for-dark-theme.png" width="96">                     | Mark Ingrem            |

### Needs an update

| File name                    | Icon                                                       | Source                |
|------------------------------|:----------------------------------------------------------:|-----------------------|
| cyoa.png                     | <img src="images/cyoa.png" width="96">                     | Calibre original icon |
| default_cover.png            | <img src="images/default_cover.png" width="96">            | Calibre original icon |
| scene-divider.png            | <img src="images/scene-divider.png" width="96">            | Calibre original icon |

### Icons in subfolders

Icons in the `devices`, `mimetypes`, `plugins` and `textures` folders of `images/`, one table per folder, with the status of each in the "Status" column.

| File name                           | Icon                                                              | Status          | Source                 |
|-------------------------------------|:-----------------------------------------------------------------:|-----------------|------------------------|
| devices/bambook.png                 | <img src="images/devices/bambook.png" width="96">                 | Updated         | Mark Ingrem            |
| devices/boox.png                    | <img src="images/devices/boox.png" width="96">                    | Updated         | Mark Ingrem            |
| devices/folder.png                  | <img src="images/devices/folder.png" width="96">                  | Updated         | Yaru-Blue              |
| devices/ipad.png                    | <img src="images/devices/ipad.png" width="96">                    | Updated         | Yaru-Blue              |
| devices/italica.png                 | <img src="images/devices/italica.png" width="96">                 | Updated         | Mark Ingrem            |
| devices/itunes.png                  | <img src="images/devices/itunes.png" width="96">                  | Updated         | Yaru-Blue              |
| devices/kindle.png                  | <img src="images/devices/kindle.png" width="96">                  | Updated         | Mark Ingrem            |
| devices/nook.png                    | <img src="images/devices/nook.png" width="96">                    | Updated         | Mark Ingrem            |
| devices/tablet.png                  | <img src="images/devices/tablet.png" width="96">                  | Updated         | Yaru-Blue              |

| File name                           | Icon                                                              | Status          | Source                 |
|-------------------------------------|:-----------------------------------------------------------------:|-----------------|------------------------|
| mimetypes/azw2.png                  | <img src="images/mimetypes/azw2.png" width="96">                  | Updated         | Mark Ingrem            |
| mimetypes/azw3.png                  | <img src="images/mimetypes/azw3.png" width="96">                  | Updated         | Mark Ingrem            |
| mimetypes/bmp.png                   | <img src="images/mimetypes/bmp.png" width="96">                   | Updated         | Mark Ingrem            |
| mimetypes/cbr.png                   | <img src="images/mimetypes/cbr.png" width="96">                   | Updated         | Yaru-Blue (customized) |
| mimetypes/cbz.png                   | <img src="images/mimetypes/cbz.png" width="96">                   | Updated         | Yaru-Blue (customized) |
| mimetypes/computer.png              | <img src="images/mimetypes/computer.png" width="96">              | Updated         | Yaru-Blue              |
| mimetypes/dir.png                   | <img src="images/mimetypes/dir.png" width="96">                   | Updated         | Yaru-Blue              |
| mimetypes/djvu.png                  | <img src="images/mimetypes/djvu.png" width="96">                  | Updated         | Mark Ingrem            |
| mimetypes/doc.png                   | <img src="images/mimetypes/doc.png" width="96">                   | Updated         | Yaru-Blue              |
| mimetypes/docx.png                  | <img src="images/mimetypes/docx.png" width="96">                  | Updated         | Yaru-Blue              |
| mimetypes/epub.png                  | <img src="images/mimetypes/epub.png" width="96">                  | Updated         | Yaru-Blue              |
| mimetypes/fb2.png                   | <img src="images/mimetypes/fb2.png" width="96">                   | Updated         | Mark Ingrem            |
| mimetypes/gif.png                   | <img src="images/mimetypes/gif.png" width="96">                   | Updated         | Mark Ingrem            |
| mimetypes/html.png                  | <img src="images/mimetypes/html.png" width="96">                  | Updated         | Yaru-Blue              |
| mimetypes/jpeg.png                  | <img src="images/mimetypes/jpeg.png" width="96">                  | Updated         | Mark Ingrem            |
| mimetypes/kepub.png                 | <img src="images/mimetypes/kepub.png" width="96">                 | Updated         | Yaru-Blue (customized) |
| mimetypes/kfx.png                   | <img src="images/mimetypes/kfx.png" width="96">                   | Updated         | Mark Ingrem            |
| mimetypes/lit.png                   | <img src="images/mimetypes/lit.png" width="96">                   | Updated         | Mark Ingrem            |
| mimetypes/lrf.png                   | <img src="images/mimetypes/lrf.png" width="96">                   | Updated         | Mark Ingrem            |
| mimetypes/lrx.png                   | <img src="images/mimetypes/lrx.png" width="96">                   | Updated         | Mark Ingrem            |
| mimetypes/md.png                    | <img src="images/mimetypes/md.png" width="96">                    | Updated         | Yaru-Blue              |
| mimetypes/mobi.png                  | <img src="images/mimetypes/mobi.png" width="96">                  | Updated         | Mark Ingrem            |
| mimetypes/odt.png                   | <img src="images/mimetypes/odt.png" width="96">                   | Updated         | Yaru-Blue              |
| mimetypes/opml.png                  | <img src="images/mimetypes/opml.png" width="96">                  | Updated         | Mark Ingrem            |
| mimetypes/pdf.png                   | <img src="images/mimetypes/pdf.png" width="96">                   | Updated         | Yaru-Blue              |
| mimetypes/png.png                   | <img src="images/mimetypes/png.png" width="96">                   | Updated         | Mark Ingrem            |
| mimetypes/ppt.png                   | <img src="images/mimetypes/ppt.png" width="96">                   | Updated         | Yaru-Blue              |
| mimetypes/pptx.png                  | <img src="images/mimetypes/pptx.png" width="96">                  | Updated         | Yaru-Blue              |
| mimetypes/rar.png                   | <img src="images/mimetypes/rar.png" width="96">                   | Updated         | Yaru-Blue              |
| mimetypes/rtf.png                   | <img src="images/mimetypes/rtf.png" width="96">                   | Updated         | Yaru-Blue              |
| mimetypes/snb.png                   | <img src="images/mimetypes/snb.png" width="96">                   | Updated         | Mark Ingrem            |
| mimetypes/svg.png                   | <img src="images/mimetypes/svg.png" width="96">                   | Updated         | Yaru-Blue (customized) |
| mimetypes/tpz.png                   | <img src="images/mimetypes/tpz.png" width="96">                   | Updated         | Mark Ingrem            |
| mimetypes/txt.png                   | <img src="images/mimetypes/txt.png" width="96">                   | Updated         | Yaru-Blue              |
| mimetypes/unknown.png               | <img src="images/mimetypes/unknown.png" width="96">               | Updated         | Yaru-Blue              |
| mimetypes/xps.png                   | <img src="images/mimetypes/xps.png" width="96">                   | Updated         | Mark Ingrem            |
| mimetypes/zero.png                  | <img src="images/mimetypes/zero.png" width="96">                  | Updated         | Yaru-Blue              |
| mimetypes/zip.png                   | <img src="images/mimetypes/zip.png" width="96">                   | Updated         | Yaru-Blue              |

| File name                           | Icon                                                              | Status          | Source                 |
|-------------------------------------|:-----------------------------------------------------------------:|-----------------|------------------------|
| plugins/mobileread.png              | <img src="images/plugins/mobileread.png" width="96">              | Updated         | Mark Ingrem            |
| plugins/plugin_deprecated.png       | <img src="images/plugins/plugin_deprecated.png" width="96">       | Updated         | Mark Ingrem            |
| plugins/plugin_disabled_invalid.png | <img src="images/plugins/plugin_disabled_invalid.png" width="96"> | Updated         | Mark Ingrem            |
| plugins/plugin_disabled_ok.png      | <img src="images/plugins/plugin_disabled_ok.png" width="96">      | Updated         | Mark Ingrem            |
| plugins/plugin_disabled_valid.png   | <img src="images/plugins/plugin_disabled_valid.png" width="96">   | Updated         | Mark Ingrem            |
| plugins/plugin_new.png              | <img src="images/plugins/plugin_new.png" width="96">              | Updated         | Mark Ingrem            |
| plugins/plugin_new_invalid.png      | <img src="images/plugins/plugin_new_invalid.png" width="96">      | Updated         | Mark Ingrem            |
| plugins/plugin_new_valid.png        | <img src="images/plugins/plugin_new_valid.png" width="96">        | Updated         | Mark Ingrem            |
| plugins/plugin_updater.png          | <img src="images/plugins/plugin_updater.png" width="96">          | Updated         | Mark Ingrem            |
| plugins/plugin_updater_updates.png  | <img src="images/plugins/plugin_updater_updates.png" width="96">  | Updated         | Mark Ingrem            |
| plugins/plugin_upgrade_invalid.png  | <img src="images/plugins/plugin_upgrade_invalid.png" width="96">  | Updated         | Mark Ingrem            |
| plugins/plugin_upgrade_ok.png       | <img src="images/plugins/plugin_upgrade_ok.png" width="96">       | Updated         | Mark Ingrem            |
| plugins/plugin_upgrade_valid.png    | <img src="images/plugins/plugin_upgrade_valid.png" width="96">    | Updated         | Mark Ingrem            |

| File name                           | Icon                                                              | Status          | Source                 |
|-------------------------------------|:-----------------------------------------------------------------:|-----------------|------------------------|
| textures/dark_cloth.png             | <img src="images/textures/dark_cloth.png" width="96">             | Needs an update | Calibre original icon  |
| textures/dark_wood.png              | <img src="images/textures/dark_wood.png" width="96">              | Needs an update | Calibre original icon  |
| textures/grey_wash_wall.png         | <img src="images/textures/grey_wash_wall.png" width="96">         | Needs an update | Calibre original icon  |
| textures/light_wood.png             | <img src="images/textures/light_wood.png" width="96">             | Needs an update | Calibre original icon  |
| textures/subtle_wood.png            | <img src="images/textures/subtle_wood.png" width="96">            | Needs an update | Calibre original icon  |
