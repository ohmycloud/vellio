# EasyRead local patch

Source: crates.io `gpui-base` 1.0.0, Apache-2.0 (see `LICENSE-APACHE`).
The application selects this copy through `[patch.crates-io]`.

The upstream HTML renderer recognizes `<u>` but discards its decoration color.
The local change carries `text-decoration-color` into `TextMark`, through nested
mark merging and selected-source serialization, and into GPUI's `UnderlineStyle`.
It leaves glyph foreground and highlight background unchanged. EasyRead underlines
use 2px thickness. A generated `span[data-easyread-note]` retains a separate
annotation id through nested marks; the existing native inline hit-testing and
drag guard route clicks as `easyread-annotation:<id>` to the application handler.
Document links retain their own marks and URLs.

The inline painter also records each internal annotation's first painted line
relative to its TextView. `TextViewState::annotation_offset(id)` exposes that
position to the application for margin-note placement. Each paint rebuilds the
map and notifies observers only when geometry changes, including width reflow.
This does not alter document text, native selection, or ordinary link handling.
An actual-window test verifies distinct quote positions and width reflow.

Selection geometry uses downstream affinity for characters and range starts at
soft-wrap boundaries. GPUI 0.3.9's `position_for_index` places the shared caret
on the previous row; using it for a glyph omitted the next row's first character
from drag selection. The shared correction covers TextView and plain text-run
projection, highlight starts, touch-handle starts and annotation offsets. Range
ends keep upstream affinity so a selection ending at a wrap stays on its row.
A window-event regression checks first-character and whole-row copying in both
drag directions, at two widths, with English and Unicode text.

Reading indicators can opt into paragraph geometry with
`TextViewState::set_track_paragraphs`. The renderer reports each paragraph's
window bounds, excluding its trailing gap; `paragraph_at` and `paragraph_bounds`
identify a clicked paragraph within a single PDF-page TextView. Geometry refreshes
on reflow and retains render-order identity when annotation spans are added.
Nested HTML roots correctly apply the final-paragraph gap rule to their final
child rather than every child. A window test checks three paragraphs in one view,
paragraph gaps, width reflow and annotation decoration; selection tests run with
paragraph tracking enabled as well.

Semantic mark/annotation fills are distinguished from inline-code badge colors.
In mixed inline flow, annotation rectangles use each fragment's shared line-cell
top and height, not its font's compact cap-height badge or shifted glyph bounds.
Backgrounds are painted in badge → annotation → glyph order; annotation fills
have square corners and preserve per-range colors, while unannotated code keeps
its compact rounded badge. Nested styles and stream fades retain the fill role.
Colored annotation underlines are painted at the shared row's body-font underline
position instead of each bold/code fragment's own font metrics. Adjacent
same-color spans are joined before GPUI's independent device-pixel rounding,
and fully underlined inline-code fragments cover their horizontal padding, so
no seam remains at font boundaries. Their 2px stroke, color, text shaping and
hit-testing remain unchanged; native uncolored and wavy underlines retain
GPUI's normal paint path.
This is display-only: text bytes, native selections, link handlers, note IDs and
saved annotations are unchanged. Actual painted-quad tests cover mixed bold,
italic, code, superscript, links, adjacent colors, two widths and code scales;
the application adds an actual-reader width-reflow regression.

Atomic inline objects (including native Typst formulas) paint drag/select-all
backgrounds using the shared row selection cell rather than their tight element
bounds. This fills the leading around subscripts and fractions without changing
formula size, baseline, layout, hit-testing or TeX copying. The application tests
actual painted quads and mouse-release toolbar capture at multiple widths/font
sizes, with forward and reverse drags through repeated subscripts and a fraction.

Persisted marks inside a native math HTML span also survive conversion to its
atomic object: highlight colors, colored underlines and annotation identity are
retained instead of dropping the decorated children. InlineFlow carries the
semantic fill separately from glyph styling, paints it on the shared row cell,
and includes objects in the common underline spans. Tall fractions lower that
row's annotation underline below the denominator rather than striking through it.
Annotated objects route clicks to the existing annotation handler without
recoloring the formula and report their first row for margin-note placement.
Tests cover paragraph-wide and formula-only saved annotations, reload-style
initialization, overlapping fill/underline colors, width/font reflow, clicks,
live recoloring/removal and unchanged source/TeX selection.

Typography alignment uses upstream's level-aware `TextViewStyle::with_heading`
callback and retains the local `with_companion` extension. Heading refinement is
applied after the level-specific defaults; companion
refinement applies only to display-only HTML blockquotes marked
`data-easyread-companion="true"`. Ordinary HTML and Markdown blockquotes keep
their existing appearance. Both refinements participate in style equality so
selection/layout caches invalidate when typography changes. Parser and style
fingerprint tests cover the distinction. See `../../docs/typography.md`.

Mixed inline-flow wrapping also measures highlighted font weight/style using
exactly the same runs as glyph painting. Previously bold prose next to an atomic
formula could be wrapped in the regular body font and painted past the right
clipping edge. Emphasis retains word boundaries; oversized words split only at
grapheme boundaries, while existing inline-code sizing is preserved. A regression
at three column widths checks shaped fragment bounds and exact UTF-8 coverage.
See `../../docs/ask-ai-margin-layout.md`.

Responsive block images with an explicit aspect ratio reserve their geometry
in a separate relative wrapper; the decoded image fills it absolutely. GPUI's
intrinsic image height otherwise undercounts the document while its paragraph
paints at the responsive height, clipping later prose at a virtual row boundary.
A decoder/resize regression checks that the following paragraph remains inside
the full TextView bounds. A read-only Attention-book acceptance checks every
paragraph and the next-page boundary at multiple reading widths and font sizes.

## 1.0.0 rebase

Rebased onto crates.io `gpui-base` 1.0.0 (matching `gpui-kit` 1.0.0 / official `gpui` 0.3.0),
adopting upstream's row-based `project_selection_lines` drag projection and overlapping-mark
interval splitting in `MarkdownSource::push_text`, plus upstream HTML image `height` /
`vertical_align` support while retaining all EasyRead local patches.

## 0.13.0 rebase

Rebased onto crates.io `gpui-base` 0.13.0 (matching `gpui-kit` 0.13.0 / `gpui-pre` 0.3.16),
retaining upstream's `FlowRender` caching, `inline/selection_paint.rs`, `TextScript`
superscript/subscript handling, `inline_code_style`, `hit_testable`, and HTML `element_id`
fallback while keeping EasyRead's colored underlines, `data-easyread-note` anchors/offsets,
paragraph geometry tracking, companion blockquotes, headerless HTML tables, `<pre>`
code-block marks/images, `data-easyread-indent`, responsive image aspect ratios, Latin
typography fallbacks, and centered-paragraph `InlineFlow` geometry (including trimming
trailing wrap spaces from `selection_bounds` so centered selection quads match the
optically centered `line_width`).

## 0.8.0 rebase

The rebase retains upstream's paragraph/inline layout caches, immutable painted
copy projections, source-aware selection, range highlights, streaming revision
coordination, Base Root and quiet-frame state paths. Local extensions are layered
on those implementations, rather than restoring the 0.6 renderer.

HTML paragraphs lack Markdown source-span keys. Their image/inline-flow element
IDs therefore use retained paragraph state identity as a fallback: different
paragraphs must not share a cached layout or a one-shot native formula element.
Copies retaining that state retain the same ID. Application window tests cover
multiple formulas, captions, annotations and inline editing together.

Layout revision acknowledgement reads the live selection snapshot, not the
subscription-delayed `is_selecting` flag. Otherwise a completed old gesture can
defer a language-mode layout revision until the next drag ends, clearing that
new drag. The application regression switches Original/Translation/Bilingual and
checks an actual partial drag and its annotation quote.

Copy's immutable painted layouts retain the local downstream soft-wrap affinity.
The linear row-bounds walk reserves extra width for hard newlines only, not soft
wraps, matching the corrected glyph-by-glyph oracle.

HTML `<br>` retains 0.8's inline and trailing-break semantics. `<pre>` remains a
local native `CodeBlock`, retaining language, whitespace, annotations, source
colors and embedded inline images; the minifier preserves decoded text without
inserting an extra newline after nested `<code>`.

```sh
CARGO_TARGET_DIR="$PWD/target" CARGO_PROFILE_DEV_DEBUG=0 RUST_MIN_STACK=16777216 \
  cargo test --manifest-path vendor/gpui-base/Cargo.toml \
  --features test-support --lib -- --test-threads=1
```

Modified source files: `src/text/style.rs`, `src/text/format/markdown.rs`,
`src/text/format/html.rs`, `src/text/node.rs`,
`src/text/state.rs`, `src/text/inline.rs`, `src/text/inline_flow.rs`, `src/text/text_view.rs`,
`src/text_selection.rs`, `src/text/inline_object.rs`,
`src/text/selection_adapter.rs`, `src/text/format/html5minify/mod.rs`.
Remove this patch when an upstream version supports colored underlines and has
passed EasyRead's annotation and native-window checks.
