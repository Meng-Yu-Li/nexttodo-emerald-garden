# Emerald Garden

> An opulent botanical-garden theme plugin for NextTodo · v1.1.0

Bring NextTodo into a gilded emerald palace garden: ivory rose arches draped with champagne-gold vines and baroque scrollwork, butterflies drifting through layered blossoms and sunlight pouring from the glass dome. This edition embraces maximalist richness — complex, flourishing and ornate — like a gilded botanical oil painting on every screen.

## Highlights

- **Two modes**:
  - Light "Emerald Morning": ivory-paper surfaces with deep emerald text and champagne-gold accents; a gold-scroll floral frame and white roses crown the header, while lush roses, hydrangeas, vines and butterflies frame the sides and bottom.
  - Dark "Emerald Night": a moonlit court garden in ink emerald, warm luminous white roses and butterflies, gold-edged foliage, deep green cards with gold checkboxes and golden tags.
- **Two palettes** (Appearance → Theme options → Floral palette):
  - **Emerald & Gold**: emerald green, ivory and champagne gold — the classic palace garden.
  - **Wisteria & Gold**: cool wisteria purple with pale gold for a twilight pergola mood (the artwork stays the same garden; UI accents shift to wisteria).
- **23 Art Nouveau icons**: rounded linear SVGs — curling leaves for Today, vine calendar, leafy folder, eight-petal flower knot for Plugins, star-gear settings, curled check, bell reminder, diamond-punched tag and more. The plugin icon is a deep emerald tile with a double gold ring and an ivory six-petal flower.
- **Gilded bouquet empty state**: a rounded gold-rimmed badge — an ivory rose bouquet in light mode, glowing white blossoms in a golden vine wreath in dark mode.
- **Courtly finish**: card radius 18 / control 12 / dialog 24; inset champagne shadows; glassy springy controls at 108%; titles at weight 600 with 5px tracking; task completion triggers a `burst` effect with a deep-green, gold-lettered Undo toast.
- **Harp & bell chimes**: three originally synthesized WAV sounds for done, unlock and clear — harp arpeggios, golden bells, water drops, birdsong and a breeze.
- **14 jewel-toned folder colors**: rose red, amber, antique gold, emerald, peacock teal, wisteria purple, peony pink, walnut brown and more.

## Screenshots

| Phone light | Phone dark | Phone detail |
| --- | --- | --- |
| `screenshots/phone-light.png` | `screenshots/phone-dark.png` | `screenshots/phone-detail.png` |

| Desktop light | Appearance & palette |
| --- | --- |
| `screenshots/desktop-light.png` | `screenshots/appearance.png` |

## Install

1. Download `NextTodo-翡翠花园主题-1.1.0.zip` (or grab it from GitHub Releases).
2. In NextTodo open **Me → Plugins → Add plugin → Install from file** and pick the zip.
3. Go to **Me → Appearance** and select **Emerald Garden**.
4. Under **Theme options → Floral palette** choose **Emerald & Gold** or **Wisteria & Gold**; under **Mode** choose System / Light / Dark.

On desktop, plugins and appearance live under **Account & settings**.

## Development

```bash
npm install
npm run build        # produces dist/plugin.zip
npm run check -- --strict
```

This is a manifest-only plugin (`plugin.json` plus images, fonts, icons and sounds) with no page scripts:

- `plugin.json` — manifest, colors, style tokens and asset references
- `images/` — garden backgrounds, header banner and empty-state bouquet (WebP)
- `fonts/` — ZCOOL XiaoWei WOFF2 and OFL license text
- `icons/` — 23 themed SVG icons plus the plugin icon `icon.svg`
- `sounds/` — `done.wav`, `unlock.wav`, `clear.wav`
- `screenshots/` — verified captures (390×844 phone, 1280×860 desktop)
- `.github/workflows/release.yml` — pushing a `v*` tag builds and publishes a GitHub Release

Tag the repository with the same version as `plugin.json` (e.g. `v1.1.0`); the tag notes become the changelog.

## Artwork & font licensing

- **Illustrations**: the garden backgrounds, rose-arch header and bouquet empty-state art were generated with AI and processed locally (proportional scaling, gradient fades, rounded transparency masks); they may be used and redistributed with this plugin.
- **Icons & sounds**: all SVGs and WAVs are original to this project (sounds synthesized in Python).
- **Font**: both titles and body text use **ZCOOL XiaoWei**, licensed under the SIL Open Font License 1.1 — free for personal and commercial use, including embedding in this theme and redistribution with the plugin; the font itself may not be sold. The official TTF was converted to WOFF2 for loading without glyph modification.

  Copyright 2018 The ZCOOL XiaoWei Project Authors (https://github.com/googlefonts/zcool-xiaowei)

  The full license text lives in `fonts/OFL-ZCOOLXiaoWei.txt` and is reproduced below:

```text
Copyright 2018 The ZCOOL XiaoWei Project Authors (https://github.com/googlefonts/zcool-xiaowei/)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

## License

The manifest, icons and sound code are MIT-licensed (see `LICENSE`); the font follows SIL OFL 1.1 above.
