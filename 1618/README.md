# 1618 Fonts 2.4.0 and 0618 Legacy

Four new families: **1618 Rounded**, **1618 Rounded Narrow**, **1618 Mono**, **1618 Mono Narrow**.
The previous two families are retained, with unchanged outlines and advances, under the names **0618 Rounded** and **0618 Mono**.

Each family has eight weights (Thin 100, Light 300, Regular 400, Roman 450, Medium 500, Semibold 600, Bold 700, Extrabold 800), upright and 12° oblique: 96 desktop faces in all. Every face retains 8,790 Unicode mappings. The four new families additionally include ten oldstyle digit alternates through OpenType `onum`; `lnum` restores lining figures.

The new Regular uses a nominal 66-unit engraving tool stroke, round terminals and exposed corners, and sharp inside corners. Dense symbols retain documented optical adjustments where a full-width stroke would close a counter. Filled symbols retain their filled meaning and native proportions. Symbols are fitted at the centreline before stroking, rather than by compressing finished outlines.

1618 Mono uses a 620-unit fixed advance, Mono Narrow 520 units. Combining marks have zero advance. These faces have no pair kerning that would disturb their grids. The proportional families retain their pair spacing.

## Files

Each new-family ZIP contains all 16 OTF desktop faces, equivalent complete WOFF2 files, the licence and a readme. `0618-Legacy-1.1.1.zip` contains the renamed previous families. `MANIFEST.json` records each shipped file and SHA-256 digest. Web specimens use smaller same-origin subsets; the downloads contain complete fonts.

For a side-by-side Mac installation, remove the earlier 1618-named legacy faces before installing the new families, and install the renamed 0618 faces to retain the older designs. Keep an original backup. Applications with cached font lists may need to be reopened.

## Editable sources

The OTFs contain editable cubic CFF outlines, not raster graphics. These compiled outline masters are supplied in the family archives. The sources archive provides geometry/verification scripts, a dependency lockfile and an editing example. To export a font to editable XML: `fonttools ttx font.otf`; to rebuild: `fonttools ttx font.ttx`. Historical study scripts are provided for provenance; they reference local study inputs and are not a one-command clean rebuild of every hand-reviewed design decision.

## Credits and licence

Designer: Charles Nix / Matthias A. Peterseim. Manufacturer: 1618 Instruments.
SIL Open Font License 1.1. Retain all copyright and licence notices supplied in `OFL.txt`.
