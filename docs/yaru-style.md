# Yaru style guide for this theme

Yaru's own design drives every icon in this theme. This guide has four parts: the general approach, which comes first and applies to every icon; Yaru's palette and sources; rules agreed for particular families of icons, which apply only to icons of that family; and how to work with Illustrator.

## General approach

1. **If Yaru already has the icon, use it.** Take Yaru's 256 px PNG.
2. **Match the closest Yaru icons.** Find the Yaru icons nearest to the new one: the same context (actions, apps, categories, devices, emblems, mimetypes, places, status) and a similar meaning. Draw the new icon the way they are drawn: shape language, colors, shading, size on the canvas, outline. A device icon should look like Yaru's device icons, a folder like its places icons, a toolbar action like its action icons. Yaru builds on the [Suru](https://snwh.org/suru) icons of Ubuntu Touch, so Suru icons are the next reference.
3. **Build it the way Yaru does.** Yaru requires new full-color icons to start from an existing Yaru icon or from one of its templates (`icons/src/fullcolor/`: blank, square, round and oblong app icons, mimetype, legacy action). Its templates are organized in layers: Background (the color), Pictogram (the symbol), Folds, Highlights, Shadows and Emblems.
4. **Pick the idea.** Use Yaru's symbolic icon for the same action when there is one. If not, keep the idea of calibre's original icon. If that doesn't work either, use the most common design for that action (a paint bucket for fill color).
5. **Use Yaru's colors.** Take colors from Yaru's palette (below) or from the Yaru icons being matched.
6. **Make it make sense.** Drawings must be physically plausible: a pouring bucket's liquid is level and reaches the spout the drop comes from; an eraser touches the line it erases.
7. **Ask when unsure.** If it isn't clear which approach fits an icon, ask the user before drawing. For example: which Yaru icons to match, Yaru's symbol or calibre's idea, color or neutral, drawn in code or in Illustrator. Show the options rather than picking one silently.
8. **Check it.** Look at every icon on light and dark backgrounds and at 16, 24, 32 and 48 px before calling it done.

## Yaru's palette

From `icons/src/Yaru.gpl`, Yaru's Inkscape palette. Each family has five shades, 01 darkest to 05 lightest.

| Family | 01 | 02 | 03 | 04 | 05 |
|---|---|---|---|---|---|
| Aubergine | #62237C | #9B33AE | #C43AC4 | #D85ECA | #E97CC8 |
| Purple | #7839B7 | #8C59D9 | #8F76E4 | #A7A7F1 | #C5C9F5 |
| Deep Blue | #234DB8 | #2F5FDD | #5884F4 | #80A3FA | #A2BCFE |
| Blue | #1463A5 | #1A7FD4 | #37A6E6 | #6DC7F1 | #AEE3F8 |
| Turquoise | #2B898F | #2DAAAA | #31C6B7 | #5BDBC1 | #81E9C0 |
| Green | #28851E | #46A926 | #76C22B | #A6D74F | #CBE667 |
| Yellow | #EAB305 | #FDC92B | #FFDA64 | #FEE581 | #FFF4C9 |
| Orange | #D64310 | #F34F17 | #FB7C38 | #FDA463 | #FEC589 |
| Red | #BC1938 | #DA1636 | #F22C42 | #F76363 | #FA9381 |
| Beige | #AEA795 | #C8C4B7 | #E3DFD5 | #F1F0E9 | #FAF8F6 |

Neutrals: Jet #111111, Inkstone #3B3B3B, Slate #5D5D5D, Graphite #666666, Ash #888888, Silk #CDCDCD, Porcelain #F7F7F7, White #FFFFFF. Ubuntu brand colors: Orange #E95420, Blue #19B6EE, Green #3EB34F, Red #ED3146.

## Where Yaru's sources are

All in [github.com/ubuntu/yaru](https://github.com/ubuntu/yaru), licensed CC BY-SA 4.0:

| What | Path | Use it for |
|---|---|---|
| Full-color sources | `icons/src/fullcolor/default/<context>/<name>.svg` | The look: shapes, gradients, outlines. Each file holds the 16, 24, 32, 48 and 256 px versions side by side; the 256 px one is the 256×256 square at x 24, y 28. |
| Full-color PNGs | `icons/Yaru/256x256/<context>/<name>.png` | Icons Yaru already has: use them as they are. |
| Symbolic icons | `icons/src/scalable/default/<context>/<name>-symbolic.svg` | The idea, when Yaru has no full-color icon for it (16 px, one color). |
| Old full-color actions | `icons/src/fullcolor/default/legacy/` | Badges and bullets: `list-add`, `list-remove`. |
| Templates and Yaru's rules | `icons/src/fullcolor/README.md`, `icons/CONTRIBUTING.md` | |
| Palette | `icons/src/Yaru.gpl` | |

Yaru's own rules that matter here: new full-color icons start from a template or an existing Yaru icon; names follow the freedesktop icon naming spec; Yaru draws in Inkscape and warns that other editors add their own elements to SVG files, so anything made elsewhere must be saved as plain SVG (see [Working in Illustrator](#working-in-illustrator)).

## Canvas

- One 256×256 image per icon. calibre takes a single image and scales it, so unlike Yaru there are no separate small-size drawings. Draw in `src/<icon-name>.svg` with `viewBox="0 0 256 256"`; `tools\theme.cmd render` makes the PNG.
- Use the space the Yaru icons being matched use. Yaru's action icons keep their drawing inside about 32..224 px; its letters run from 25 to 231 px without their outline.

## Rules for icon families

These rules were measured from Yaru and agreed with the user for one family of icons each. They apply only to that family. Add a new section here when a new family's rules are agreed.

### Text formatting and editing actions

Toolbar icons for working with text: bold, italic, underline, strikethrough, heading, subscript, superscript, lists, alignment, indent, horizontal rule, text and background color, font size, clear. They match Yaru's 256 px `format-text-*`, `format-justify-*` and `format-indent-*` icons, and its legacy `list-add` and `list-remove`. Working examples: the matching files in `src/`.

- **Neutral by default.** Glyphs and solid shapes use a linear gradient from #4d4d4d at the top left to #151515 at the bottom right (`x1="1" y1="1" x2="0" y2="0"`: stop 0 #151515, stop 1 #4d4d4d).
- **No outlines**, agreed with the user. Yaru's symbolic icons have none; only its full-color bold, italic, underline and strikethrough have a white one, as Yaru uses one PNG for light and dark. The dark mode versions make it unnecessary here. Nor do text lines get a white copy below them.
- **Gaps between overlapping parts** are cut out with a `<mask>`, so the background shows through: the part on top, grown by 8 to 12 px, is cut from the part under it (the A under a badge, the back page in compare, the bug's legs at its body, the crossed-out highlighter). Strikethrough's bar has 8 px on each side.
- **A dark mode version of each icon**, `<name>-for-dark-theme.png`, which calibre uses instead in dark mode. It has the same drawing with the neutral colors inverted: #151515 → #d5d5d5, #4d4d4d → #f7f7f7 (the lighter end of a gradient stays lighter), light surfaces → the dark glyph gradient, and #232629 text lines → #e5e5e5. Colors that mean something (badges, swatch, blue) and the white signs on badges stay as they are. Icons drawn here get a `src/<name>-for-dark-theme.svg` next to the light source. For Yaru's own icons (bold, italic, underline, strikethrough, alignment, indent), the sources are the 256 px drawings from Yaru's full-color sources without the outlines and white copies, and for dark mode with the same color changes. The indent arrows keep Yaru's red and green, lighter in dark mode, as they stand alone: #c7162b → Red 03 #f22c42, #0f8420 → Green 02 #46a926.
- **Text lines.** #232629 bars, 8 px high. In a paragraph they repeat every 24 px; full lines are 192 px long from x 32, shorter ones 160 or 128 px.
- **Light surfaces** (inside of a bucket, an eraser's rubber): a gradient from #f7f7f7 at the top left to #d5d5d5 at the bottom right; next to white, a thin #232629 edge.
- **Letters and digits.** The Ubuntu font, as in Yaru. Ubuntu Bold for letters and digits (heading "H", subscript "x", list numbers). The "A" in the text color and font size icons is the Ubuntu Medium "A" from Yaru's `font-color-symbolic.svg`. Letters that stand alone are as tall as Yaru's B, I, U: about 206 px.
- **Color only where it means something.**

  | Color | Values | Means | Used in |
  |---|---|---|---|
  | Yaru Blue 02 → 03 | gradient #1a7fd4 → #37a6e6 (Yaru's `list-remove` bullets) | the thing the button inserts or moves | list bullets, the "2" in subscript and superscript, the horizontal rule |
  | Yaru Green 02 | #45a925 (Yaru's `list-add`) | add, more | plus badges |
  | Ubuntu red | #c7162b (Yaru's `list-remove`); as a gradient #a51d2d → #e2364c | remove, less; the text color | minus badges, the text color swatch |

  Buttons about color in general (background color) or used in many places (clear) stay neutral.
- **Layout.** Lists have three rows centered at y 52, 124 and 196; the marker column is 32..80 (digits centered in it, bullets are 32 px circles centered at x 56), and the text lines run from x 96 to 224. Yaru's `list-remove` puts its bullets at the same rows. Badges (plus, minus, color swatch) sit at the bottom right, over the main shape, with a 10 px gap cut out around them.

### Basic action symbols

Small generic symbols and buttons that calibre uses in many places: OK, plus, minus, double plus and minus, next, previous, back, forward, up, down, close, remove, clear, refresh, auto reload, rotate, auto scroll, sort, read aloud, link, compare, split, merge, resize, width, debug, snippets, smarten punctuation, spell check, grammar check. Working examples: the matching files in `src/`.

- **Neutral, never colored.** Not Yaru's colored round buttons (`dialog-apply`, `list-add`): draw them the same way as the text formatting glyphs above, with the dark gradient and no outline.
- **A dark mode version of each**, made as for the text formatting icons.
- **Shapes from Yaru's symbolic icons**, scaled up: `object-select` for OK, `list-add` and `list-remove` for plus and minus, `go-next` and `go-previous` (a tall chevron, ends cut flat) for next and previous, and for back and forward too, as in Yaru. `window-close` (a plain X) for close, `edit-clear` (an outlined backspace tag with an X) for clear, `view-refresh` for reload, `emblem-synchronizing` (two arrows round a circle, turned clockwise like reload) for refresh, `object-rotate-right` for rotate, `pan-down` chevrons for scroll, `view-sort-descending` for sort by author, `audio-volume-high` for read aloud, `insert-link` (two links and a bar, set on the diagonal, without the insert triangle) for links. Without a Yaru symbol, keep calibre's idea: two pages for compare, a page cut in two for document split, a bar with arrows pointing away from it for split, a double arrow between two bars for width, a frame open at the corner with a diagonal double arrow (heads with a right angle at the tip, so their sides run along the frame) for resize, braces with a text cursor for snippets, "ABC" with the OK check mark for spell check. Grammar check is Yaru's `tools-check-spelling`, an Ubuntu Bold "A" with a wavy underline (the wave is one filled shape, 24 px thick, its ends cut flat), so it differs from spell check. Three icons follow the user's choice of the idea of Lucide icons, redrawn here in this style with the theme's own geometry (no Lucide paths): merge (an up chevron on a stem that bends to the lower left, and a short stub from the lower right, instead of Yaru's `events-merge`), debug (a bug: an arched head with antennae, a body with a rounded top and a round bottom split by a slit, three legs on each side, 20 px wide) and smarten punctuation (two rounded blocks with tails sweeping down to the left). More icons take the basic forms of Lucide icons the same way, also the user's choice, where a new idea is clearer than calibre's: compress image (a picture between two arrows), swap (two opposite arrows), polish (a sweeping broom, its bristles curved by the motion, and one sparkle, since AI has two) and subset fonts (the pair of compress image, with letters). Full screen (`page`) is Yaru's `view-fullscreen`, its line ends cut flat.
- **Yaru's own paths.** Where Yaru's symbol is solid or its lines are 13 px or more at this size, use its path as it is, scaled to about 208 px (`Yaru (customized)` in the README): `document-edit` for modified, `notes-app` for notes, `ephy-library` for catalog (and three of its books, with an arrow, for copy to library), `format-unordered-list` for the table of contents (Yaru uses it for the outline of a document), `accessories-dictionary` for look up words (`generic-library`), `gambling` for random, `marker` for highlight, `timer-sand` for jobs, `document-send` for send. Pages, the die and the hourglass's glass get a light surface. Adjusted so they stay clear at 16 px: `view-pin` for marked is wider, `visible` for quickview has heavier lines and no ring round its pupil, `dialog-information` for metadata has a heavier ring.
- **Yaru symbols not used**, as the user agreed: `nautilus-search-filters` for filter (too faint at 16 px), `emblem-system` for gear (blurs at 16 px), `mail-send-receive` for swap, `font-select` for subset fonts (it would break the pair with compress image), `format-ordered-list` and `format-unordered-list` for lists (the numerals turn into bars, and the bullets are the table of contents).
- **Letters** are Ubuntu Bold, as in the text formatting icons. The generic sort icon is "A" over "Z" with the sort arrow, so it differs from sort by author (`view-sort-descending`).
- **Arrows stay neutral**, like the rest of the symbol. Only arrows that show content moving on a page (compare, document split) are Yaru blue.
- **Reuse shapes for the same idea.** Up and down are the next chevron turned, remove is the close X (it pairs with the OK check mark as yes / no), sync to the right is the next chevron.
- **Strokes** are 24 to 32 px wide, and a single symbol spans 160 to 192 px. Reload, refresh, rotate, undo, redo and full screen are lighter, agreed with the user: Yaru's shapes with 20 px lines, their heads Yaru's curved ones, spanning about 200 px. Chevrons, plus, minus, OK, close and clear keep the heavier lines, since they fade at 16 px. The double symbols keep calibre's layout, two symbols on a diagonal (centers at 168,88 and 88,168), each 112 px long with 28 px strokes.
- **Filled shapes, sharp corners.** Draw lines as filled shapes (an X is the plus turned 45°, a ring segment is two arcs joined), not as stroked paths. Corners and joins are sharp and line ends are cut flat, as in the chevrons; no round caps. Parts of one object can be drawn as separate shapes with a gap where they meet (such as the parts of a machine).
- **Pages** (compare, split) are Yaru's page: rounded corners (14 px), the top right corner folded (36 px, a solid triangle), a light surface with a 14 px glyph edge. Arrows that show content moving are Yaru blue, as in the formatting icons. With several shapes, the gradient is set on the whole canvas (`gradientUnits="userSpaceOnUse"`, from #4d4d4d at 0,0 to #151515 at 256,256) so it runs evenly across them.
- **Icons calibre has only as a light and dark pair** (`close`, `clear_left`) get a source for each: `<name>-for-light-theme.svg` and `<name>-for-dark-theme.svg`.

### Colorful icons

Icons that keep their colors (service logos, status dots, padlocks, a heart, objects on a Yaru page) are built the way Yaru's square and round app icon templates (`icons/src/fullcolor/`) are. Working examples: `hotmail`, `gmail_logo`, `donate`, `drm-locked`, `drm-unlocked` and the band-aid in `heuristics` in `src/`.

- **Fill**: a gentle gradient between two neighboring shades of one palette family, the darker one at the top (the templates use Deep Blue 03 to 04).
- **Shadow**: two black copies of the shape, 1 px lower: blur 1.12 at 10% and blur 4.48 at 20%.
- **Rims**: a 2 px white rim along the top edges at 30% and a 2 px black rim along the bottom edges at 20%, each the shape minus a copy moved 2 px. They are the only highlight; no white fades or colored bottom bands.
- **White shapes** get Yaru's outline for white icons under them: the shape with a 4 px black stroke at 20%.
- **Objects on a shape** (a padlock on a circle, a band-aid on a page) get their own shadows. Keep them simple and flat, like the padlock; the band-aid, which lies across a whole page, also gets the rims.
- **Pictograms on emblems** stay flat, as on Yaru's emblems: the dots are the emblem circle (two soft shadows, flat fill) without the symbol.
- calibre's SVG renderer draws masks but not clip paths, so rims and cut-outs are made with `<mask>`.

### Book

The single book (`book`) and icons built on it (`similar`, `add_book`). Working examples: the matching files in `src/`.

- **The book is Yaru's `accessories-dictionary`**: its 256 px drawing with the shadows, panels and spine as they are, only recolored.
- **Two covers.** Blue: Yaru's red gradient (Red 01 → 02) becomes Blue 01 → 02 (#1463a5 → #1a7fd4), the family nearest to Yaru-Blue's accent and folders; Deep Blue leans to indigo. White: Yaru's white page (#f2f2f2 → #f9f9f9, as in `text-x-generic` and `document-new`) with Yaru's outline for white icons (`document-new`'s 4 px black stroke at 20%), which keeps it apart from white backgrounds.
- **The letter is Yaru's serif A** from `ebook-reader-app` (DejaVu Serif), Yaru's sign for text to read, in place of the dictionary's "a": scaled to the "a"'s height (67 px), right edge at x 217 and baseline at y 245 in Yaru's coordinates. Shade 05 of the cover's family on blue, Slate on white. Not a B: it reads as bold and stands for "book" only in English. B versions are kept in `src/archive/` (`book-b.svg`, `book-b-white.svg`).
- **Badges** (such as `document-new`'s green plus) go at the bottom right as in Yaru, over the A. The A stays in its place. Add books is the plain blue book, without a badge.

### E-book file types

Mimetype icons for e-book formats, in `images/mimetypes/`. Working examples: `src/mimetypes/`.

- **Yaru's own icon first.** The one exception is MOBI, which the user chose to draw with the other Amazon formats.
- **Every page has the folded corner**, agreed with the user; only archives (RAR, ZIP, CBR, CBZ) keep Yaru's plain card. Yaru draws `application-epub+zip` without it, so EPUB is Yaru's drawing with the corner of `application-pdf` (its shapes, folds and shadows), and the e 18 px lower, clear of the fold.
- **Amazon formats** (AZW2, AZW3, KFX, MOBI, TPZ) share one design in Amazon's colors, agreed with the user: Yaru's PDF page in Jet → Inkstone (#111111 → #3b3b3b; its folded corner 35% toward white, as for the colored pages), the format name in white Ubuntu Bold capitals 34 px tall centered at 152, 164, and under it an orange curved underline (Orange 03 → 04 from left to right, a crescent tapered at both ends from 102, 192 to 202, 192, 10 px thick in the middle). It evokes Amazon's smile without copying its logo: no arrowhead.
- **Variants of a Yaru format** keep its icon and change its color: KEPUB (Kobo's EPUB) is Yaru's EPUB recolored from Green 03 → 04 to Deep Blue 03 → 04 (#5884f4 → #80a3fa), with the same white e and fold.
- **Feed formats** build on Yaru's `application-x-rss+xml` page: OPML, a list of feeds, turns its feed sign into an outline, four rows of small Ubuntu orange feed signs with #999999 text lines (as in `text-x-generic`), the middle two indented under a tree line.
- **Vertical pages only.** Yaru draws some file types as landscape cards (`image-svg+xml`, `image-x-generic`); here every file type is a vertical page. SVG is Yaru's `image-svg+xml` pictogram as it is on Yaru's white `x-office-document` page, moved 16 px down and 4 px left to clear the fold.
- **Formats Yaru has under another name** use Yaru's PNG: ODT is Yaru's `libreoffice-oasis-text`.
- **Document formats with a page idea** keep calibre's idea on Yaru's white `x-office-document` page, in its document blues (lines Blue 03, 4 px high, every 16 px; letters Blue 01): LIT has a Blue 02 → 03 header band, punched holes (Jet at 25%) down the left edge, a DejaVu Serif drop cap L and a small photo with Yaru's hills and sun. Parts of the drawing under the fold are cut by its edge, since the fold turns the page's corner over.
- **Comic book archives** are Yaru's archive icons with a comic speech bubble (an ellipse with a tail to the lower left, one shape) in place of the lettering, in the lettering's 50% white: CBR is `application-x-rar`, CBZ is `application-x-zip`.
- **Formats Yaru doesn't have** are built like Yaru's colored document icons (`application-pdf`, `application-vnd.ms-word`, `application-epub+zip`): Yaru's PDF page with its folds and folded corner, in a palette family of its own, with one large white pictogram that shows what the format is, not a copy of another icon. Cut-outs in the pictogram are filled with the page's own gradient, so the page shows through.
- **Page colors**: shade 02 → 03 of one family, as PDF is Red 02 → 03; the folded corner is the same two shades 35% toward white, as PDF's is. Each format outside the Amazon group has its own family: DjVu Purple, FB2 Blue, SNB Yellow 01 → 02, XPS Aubergine, LRF Orange; LRX, the DRM-locked LRF, shares LRF's page. Red is PDF's, green EPUB's, turquoise ZIP's, deep blue KEPUB's.
- **Pictograms**, about 84..136 px, centered on x 152 below the folded corner (y 108..240 in Yaru's coordinates): SNB calibre's bamboo (two stalks with nodes and four leaves, two to each side, each from a node of its own stalk and none across a stalk) in Green 01, since white is too faint on yellow and bamboo is green; XPS a paper plane, its fold in the page's gradient; LRX a keyhole; FB2 and LRF their names in white Ubuntu Bold capitals 34 px tall, centered at 152, 176, as Yaru writes RAR and ZIP on their pages; DjVu a page being scanned (viewfinder corners, a scan beam, the lines above it already white). Lines are 6 px high, white at 70% or less where they sit behind the main shape.

### Plugin icons

The plugin updater's status icons and the plugin buttons, in `images/plugins/`: a puzzle piece, with a badge for some states. Working examples: `src/plugins/`.

- **The shapes are the theme's own** puzzle piece, badge circle and signs, scaled to 256 px; drawn like Yaru's colorful icons (above): the piece in a gradient between two neighboring shades, darker at the top, two soft shadows, white and black rims; badges flat with two soft shadows and a white sign.
- **One meaning per color and sign**, agreed with the user so the status column reads at a glance. Pieces: Orange 03 → 04 not installed, Green 02 → 03 installed (as Yaru's add-on piece; up to date is the plain green piece), Graphite → Ash disabled, Red 02 → 03 deprecated (it should be uninstalled). Badges: the download arrow on Blue 02 for "you can install or update it" (the plugin updater's own sign), "!" on Ubuntu red #c7162b for "it can't be installed", "!" on Orange 02 for "updates are waiting". No check marks: a check reads as "done", the opposite of an available update.
- **MobileRead** is the MobileRead mascot, as in calibre's icon: a reading device (Blue 02 → 03, a pale screen with a face, a Slate antenna with an orange ball) on an Ash spring on the orange "o" of the wordmark (Orange 03 → 04), each part with its own shadows and rims. No wordmark.

### Image file types

BMP, GIF, JPEG and PNG, in `images/mimetypes/`, share one icon (a source for each in `src/mimetypes/`, all the same).

- **Yaru's white document page** (`x-office-document`: Yaru's outline for white icons, the fold at the top right, the half-tone bands over everything) holding a photo, calibre's idea: a hot air balloon in the sky.
- **The photo** fills the page inside a 14 px white margin with 14 px corners, and is cut by the fold's edge, since the fold turns the photo's corner over. The sky is Blue 02 → 04 from top to bottom; a 2 px black edge at 15% runs round it.
- **The balloon**: an envelope round at the top that tapers convexly to the throat, its gores in the 02 shades of Aubergine, Red, Orange, Yellow, Green, Turquoise and Purple (no Blue, against the sky), narrowing toward its sides; light from the upper left, shade at the lower right. Slate ropes and rim, a Beige 01 basket. A small second balloon far away.

### E-reader devices

Device icons for e-readers, in `images/devices/`: Bambook, Boox, Italica, Kindle, Nook. Working examples: `src/devices/`. Devices Yaru has (phone for the iPad and tablet, multimedia player for iTunes) stay Yaru's PNGs.

- **Built from Yaru's `phone`**: its body outline (corners 25 px wide and 35 px tall, smaller for a squarer device), its two soft shadows (blur 2 at 20%, 2 px lower; blur 1 at 10%), its rim (a 4 px stroke inside the body, white at the top and black at the bottom, at 30%), its lighter right half (white at 5%) and its recessed screen (a dark lip along the top, a white lip under it). The body is 240 px tall (y 8..248) and 152..164 px wide, wider than the phone's 144.
- **Each device in its own color**: Yaru phone's graphite #4d4d4d for dark devices (Kindle, Italica), a light grey gradient #e9e9e9 → #f7f7f7 for white ones (Bambook, Boox, Nook).
- **E-ink screens**: a matte page, Beige #d9d6cc → #efede6 with no reflection, with two paragraphs of Slate text lines (6 px high, every 16 px, at 70%), each ending in a shorter line. The page sets e-readers apart from Yaru's glass phone screen.
- **Each device's own controls, no logos**: Kindle's keyboard and 5-way pad, Nook's black glass panel with the color touch strip (book covers in Yaru's colors) and side page buttons, Boox's round button, Bambook's round pad and number pad, Italica's lighter band with a round pad. Round pads are Yaru's `multimedia-player` click wheel, scaled; keys are rounded rectangles with a 1 px shadow, like the keys of Yaru's `input-keyboard`.

## Working in Illustrator

Simple icons (letters, lines, badges, basic shapes) are written as SVG code directly. Icons with detailed artwork are made together with the user in Adobe Illustrator 2025, which is installed and can be driven by scripts through its COM interface (`Illustrator.Application`):

1. Draw a first version as `src/<icon-name>.svg` from Yaru's sources and open it in Illustrator by script, so the user can refine it there. Only touch documents opened this way or that the user points to.
2. When the user is done, export the document by script as plain SVG 1.1: shapes as paths (text converted to outlines), styles as presentation attributes, no Illustrator editing data, no embedded images.
3. Clean the exported file: remove Illustrator's extra elements and metadata, keep the 256×256 `viewBox`, and check the drawing still follows this guide.
4. Render, check and preview as for any other icon (`tools\theme.cmd render`, `check`, `preview`).

What survives the round trip, learned on the books in a series, publisher, tags, identifiers and column icons:

- **Plain shapes only.** Illustrator drops SVG filters (it fills the shape solid black instead) and exports clipping paths as `<use>` references that calibre's SVG renderer can't draw. Draw Yaru's darker bottom edge and top highlight as real shapes (the shape intersected with a copy of itself moved up, or minus a copy moved down), not with clip paths.
- **Shadows as named groups.** Put each drop shadow in its own group `shadow-N` right under its shape. For Illustrator the group is plain black at 22% opacity; when cleaning the export, give these groups Yaru's blur back (`feGaussianBlur` 2.5, 2 px down, 22% black). Illustrator keeps group ids as their names, so the groups come back with the same ids.
- **Linear gradients, stop opacity, even-odd fills and fill opacity** survive as they are.
- **Turn off alerts.** Set `app.userInteractionLevel = UserInteractionLevel.DONTDISPLAYALERTS` while a script opens files; otherwise an import warning dialog blocks the script until someone clicks OK.

Export with `ExportOptionsSVG`: `DTD` SVG1_1, `cssProperties` PRESENTATIONATTRIBUTES, `fontType` OUTLINEFONT, `preserveEditability`, `embedRasterImages`, `includeFileInfo` and `optimizeForSVGViewer` off, `coordinatePrecision` 2, UTF-8.
