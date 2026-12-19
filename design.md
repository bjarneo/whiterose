# White Rose Design System

The website is a dark dot-matrix page that you control with a rotary dial.

This document describes how the current website looks and works. The source of truth is the code in `site/`. Colors and type live as CSS custom properties in `site/styles.css`. The dial, the canvas, and all input live in `site/script.js`.

Documents and PDFs do not follow this file. They stay black and white. See `pdf.md`.

## Intent

White Rose should feel clear, technical, quiet, and deliberate.

The dial and the dot grid make the site look like a technical tool, not a marketing page. The page shows one idea at a time. The copy stays plain and factual.

## Core Rules

- Use a near-black or warm off-white background with a fixed dot grid
- Use one accent color, rose, for the active state only
- Show one section at a time
- Separate items with dotted rules, not cards or boxes
- Use pill-shaped buttons
- Give text a halo in the background color so that it reads over the dots
- Draw icons as SVG strokes from the sprite. Do not use Unicode arrows as icons.
- Do not put a label above a heading. The readout names the section.
- Do not use gradient fills or decorative images
- Do not add a second accent color
- Keep copy short and factual

## Implementation Model

The website is a static site in `site/`. There is no build step. A push to `main` runs `.github/workflows/pages.yml`, which deploys `site/` to GitHub Pages.

| File | Purpose |
| --- | --- |
| `site/index.html` | Metadata, the inline theme script, and all section content |
| `site/styles.css` | Color, type, and layout tokens, and all component styles |
| `site/script.js` | Canvas drawing, dial physics, input, theme, sound, and the contact sheet |
| `site/assets/` | Logos, favicons, the social image, and the wallpaper |

The page has 3 layers inside `[data-root]`:

1. The canvas draws the dot grid, the dial, the readout, the waves, and the ripple.
2. The UI layer holds the header, the content panel, the dial labels, and the hint.
3. The contact sheet covers the page when it is open.

## Color Tokens

The page has a dark and a light theme. `:root` holds the dark values. `:root[data-theme="light"]` holds the light values.

| Token | Dark | Light | Use |
| --- | --- | --- | --- |
| `--bg` | `#080808` | `#eeece6` | Page background, text halo, primary button text |
| `--fg` | `#edebe6` | `#131312` | Text, dots, primary button fill |
| `--accent` | `#f07383` | `#c8364c` | Active dial label, dial notch, item numbers, link hover, waves |
| `--surface` | `#e2e0db` | `#1e1e1d` | Contact sheet background, ripple fill |
| `--muted` | `#7b7a77` | `#6b6a67` | Counter, hint, file details, icons, secondary button border |
| `--soft` | `#bfbeba` | `#3f3e3c` | Paragraphs |
| `--line` | `#2d2c2c` | `#cbc9c4` | Pill and preview borders |
| `--dotline` | `#585756` | `#a1a09c` | Dotted rules between rows |
| `--halo` | 3 shadows in `--bg` | 3 shadows in `--bg` | Text shadow that separates text from dots |

Each derived token is `--fg` mixed toward `--bg` by a fixed amount:

| Token | Mix toward `--bg` |
| --- | --- |
| `--surface` | 5% |
| `--soft` | 20% |
| `--muted` | 50% in dark, 40% in light |
| `--dotline` | 65% |
| `--line` | 84% |

To change the palette, change `--bg`, `--fg`, and `--accent`, then compute the derived tokens again with these amounts.

The light `--muted` uses less mix, so that 12px metadata keeps a contrast of 4.5:1 on `--bg`.

`script.js` reads `--fg`, `--accent`, `--surface`, and `--bg` from the computed style when the theme changes. The canvas uses no hard-coded colors.

Color rules:

- Use `--accent` only for the active or selected state, and for numbers
- Use `--soft` for body copy and `--muted` for metadata
- Do not add new colors. Mix from the existing tokens.

## Typography

The site uses Geist for text and Geist Mono for data: numbers, counts, file details, keys, and domain names. Both load from Google Fonts in `site/index.html`.

| Token | Value |
| --- | --- |
| `--font-sans` | Geist, then system UI fonts |
| `--font-mono` | Geist Mono, then system monospace fonts |

| Element | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- |
| Intro `h1` | `clamp(38px, 4.8vw, 72px)` | 500 | 0.98 | -0.038em |
| Statement `h2`, in Position, About, and Contact | `clamp(32px, 3.8vw, 56px)` | 500 | 1.02 | -0.032em |
| List `h2`, in sections with `.wr-list` | `clamp(24px, 2.3vw, 34px)` | 500 | 1.1 | -0.022em |
| Contact sheet `h2` | `clamp(44px, 7vw, 96px)` | 500 | 0.96 | -0.04em |
| Principle word, `.wr-rows-big h3` | `clamp(36px, 4.4vw, 64px)` | 500 | 1 | -0.038em |
| Row `h3` | `clamp(19px, 1.55vw, 23px)` | 500 | 1.25 | -0.016em |
| Email link | `clamp(26px, 3vw, 44px)` | 400 | 1.15 | -0.028em |
| Lead paragraph, `.wr-lead` | `clamp(16px, 1.3vw, 19px)` | 400 | 1.6 | normal |
| Row paragraph | `15px` | 400 | 1.6 | normal |
| Numbers, pills, counter, hint, file details | `12px` mono | 400 | normal | normal |

Typography rules:

- Use sentence case for headings
- Do not use uppercase text
- Use `text-wrap: balance` on headings and `text-wrap: pretty` on paragraphs
- Keep lead paragraphs to `58ch` or less, and row paragraphs to `54ch` or less
- Keep text at 12px or larger

## Layout Tokens

`script.js` computes the layout from the viewport size. It sets these tokens on `[data-root]`. The values in `styles.css` are fallbacks for the first paint and for pages without JavaScript.

| Token | Use |
| --- | --- |
| `--rx` | Left edge of the header, the panel, and the hint |
| `--ht` | Top of the header |
| `--hr` | Right edge of the header |
| `--pt` | Top of the content panel, below the readout |
| `--pr` | Right edge of the content panel, left of the dial |
| `--pb` | Bottom of the content panel |
| `--dz-l`, `--dz-t` | Left and top edges of the dial drag zone |
| `--hint-d` | `display` value of the hint |
| `--cnt-d` | `display` value of the section counter |
| `--g` | Dot grid pitch |
| `--gx`, `--gy` | Position of the first grid dot. The contact sheet uses these to align its dots with the canvas. |

Layout modes:

| Mode | Condition | Dial | Dot pitch |
| --- | --- | --- | --- |
| Wide | Width 760px or more | Right edge, turns vertically, 60px (5 rows) between labels | 12px |
| Short | Wide, and height less than 520px | Same as wide. The top area is tighter and the hint is hidden. | 12px |
| Narrow | Width less than 760px | Bottom edge, turns horizontally, 100px (10 columns) between labels | 10px |

All dots snap to the grid. The readout, the dial, and the panel edges align to the same grid.

The panel is a size container. Rows switch to a stacked layout when the panel is 600px wide or less, so the switch follows the panel and not the viewport.

## Sections

The page has 9 sections. The order in the HTML is the order on the dial.

| Order | `id` | Dial label | Readout word |
| --- | --- | --- | --- |
| 01 | `intro` | Intro | `white rose` |
| 02 | `position` | Position | `position` |
| 03 | `work` | Work | `work` |
| 04 | `products` | Products | `products` |
| 05 | `principles` | Principles | `principles` |
| 06 | `proof` | Proof | `proof` |
| 07 | `about` | About | `about` |
| 08 | `media` | Media | `media` |
| 09 | `contact` | Contact | `contact` |

`<html data-section="...">` selects the visible section. A CSS rule in `styles.css` shows only the section with that `id`. The inline script in `<head>` sets the first value from the URL hash, so the right section shows before `script.js` runs.

Current products:

- ContextOwl, `contextowl.co`
- Finnfisk, `finnfisk.no`
- cliamp, `cliamp.stream`
- Flux, `bjarneo.github.io/flux`
- Detent, `github.com/bjarneo/detent`

## Components

### Header

- Brand on the left: `logo-small.svg` at 22px and the text White Rose
- Tools on the right: the section counter, the theme pill, and the sound pill
- The counter shows `01 / 09`. The current number uses `--fg` and the total uses `--muted`. It is hidden in narrow mode.
- The theme pill shows an icon before its label: a full disc for Dark, a ring for Light, and a half disc for System
- The sound pill shows a status light before the word Sound. The light is filled with `--accent` while sound is on. `aria-pressed` gives the state.
- In the light theme, CSS inverts the logo to black

Markup: `.wr-header`, `.wr-brand`, `.wr-tools`, `.wr-counter`, `.wr-pill`, `.wr-theme-ico`, `.wr-led`

### Readout

The readout shows the readout word of the active section in a dot-matrix font. It sits above the content panel.

- The font is a 5x9 grid. It has lowercase `a` to `z` and the space only.
- The readout uses 2x scale when it has 118 or more columns and the viewport is 760px or taller
- On very small screens, the dot pitch shrinks so that the longest word fits
- When the section changes, each dot fades to its new value from left to right

### Dot Grid

- The base dots are lit from a point above the content. They fade by about 40% toward the far corners.
- Dots inside the dial circle are darker. This dark area is the dial body.
- On devices with a mouse, a light follows the pointer and brightens the dots within 170px. Over the panel, the light is at 40% strength, so that text stays clear. Over the readout, the light shows the unlit matrix.
- When the active section is taller than the panel, a column of dots right of the panel acts as the scroll bar. The lit dots show the visible part.

### Dial

The dial is an arc of dots with a notch at its center. The labels sit inside the arc.

- The dial has 4 tracks, each 1 grid step apart. Each track takes the grid dot nearest to its circle in each row, or in each column where the arc is steep.
- The scale is the main arc. It shows a small mark halfway between sections.
- 2 tick tracks inside the scale are dark, except at a section. There they form a tick that points from the scale to the label.
- A rail outside the scale lights only near the notch, so the scale is thickest where it is read
- All tracks swell toward the notch and fade toward the ends of the arc
- The notch dot uses `--accent` and pulses when the dial passes a section
- The active label uses `--accent` and scales to 132%
- Labels are `<button>` elements in `<nav aria-label="Sections">`. The active label has `aria-current="true"`.

### Content Panel

The panel shows the active section and scrolls when the content is taller than the panel.

- The browser scrollbar is hidden. The dot column in the grid replaces it.
- A mask fades the top 14px and the bottom 40px
- The panel resets to the top when the section changes

Markup: `.wr-panel`, `.wr-section`, `.wr-prose` for statement sections, `.wr-list` for list sections

### Rows

Work, products, principles, and proof are lists of rows. They read as a spec sheet.

- Each row has a dotted rule above it. The list has a closing rule below the last row.
- The dotted rule has 2px dots with a 6px pitch, the same pitch as the readout
- A row has 3 columns: a mono number in `--accent`, the title, and the paragraph
- Principle rows have no number. The title is a large word.
- In a product row, the title link covers the full row. The link in the paragraph stays on top of it.
- On hover, a product row turns its rule, its title, and its arrow to `--accent`

Markup: `ol.wr-rows` or `ul.wr-rows` with `role="list"`, `.wr-row`, `.wr-row-link`, `.wr-rows-big`, `.wr-num`

### Icons

The icons are SVG symbols in a sprite at the top of `<body>`. They have a 16px view box, a 1.5px stroke, and round ends.

| Symbol | Use |
| --- | --- |
| `i-arrow-r` | A link to another section |
| `i-arrow-ur` | A link that leaves the page, or opens an email |
| `i-arrow-u`, `i-arrow-d` | Keys in the hint |
| `i-download` | Download links |
| `i-copy`, `i-check` | The copy button, before and after the copy |

Use an icon with `<svg class="wr-i" aria-hidden="true"><use href="#i-..."/></svg>`. Add `.wr-i-go` to a right arrow and `.wr-i-out` to an up-right arrow. Each class moves its arrow in that direction on hover.

### Buttons

| Class | Style | Hover |
| --- | --- | --- |
| `.wr-btn-primary` | `--fg` fill, `--bg` text, 46px tall | `--accent` fill |
| `.wr-btn-secondary` | `--bg` fill, 1px `--muted` border, 46px tall | `--fg` border |
| `.wr-pill` | Small mono pill with a 1px `--line` border, 30px tall | `--muted` border |

- All buttons have a 999px radius
- Buttons and pills scale to 97% while pressed
- The copy button shows a check mark and the word Copied for 1.6 seconds
- Hover styles apply only on devices that can hover

### Keys

Keys use `<kbd>`: a small mono cap with a 1px `--line` border and a 2px bottom border. The hint shows the up and down arrow keys. The close button of the contact sheet shows `Esc`.

### Hint

The hint sits at the bottom left. It fades out after the first turn of the dial, because the visitor then knows how the dial works.

### Media Cards

- A 16:10 preview with an 8px radius and a 1px `--line` border
- The white logo sits on `#000000`. The black logo sits on `#f3f2ef`.
- The wallpaper preview fills the card
- The title row shows the file type and size in mono, for example `PNG · 3840 × 2160`
- A mono download link with a download icon under the text
- On hover, the preview border turns `--muted` and the image grows to 104%

Markup: `.wr-media`, `.wr-preview`, `.wr-preview-light`, `.wr-media-head`, `.wr-meta`, `.wr-download`

### Contact Sheet

The contact sheet is the page turned inside out: a full-screen panel in `--surface` with `--bg` text, and the same dot grid in `--bg` at 13%.

- "Discuss a project" opens it. `Enter` on the Contact section also opens it.
- A ripple grows from the button that opened it, then the sheet fades in
- The brand sits at the top left and the close button at the top right, in the same places as the header
- The heading, the email, and the buttons rise into place one after the other
- The close button and `Esc` close it. The ripple then shrinks back.
- While the sheet is open, the UI layer is `inert` and the sheet has focus
- When the sheet closes, focus goes back to the button that opened it

Markup: `.wr-sheet`, `.wr-sheet-top`, `.wr-sheet-body`, `.wr-sheet-close`, `.wr-sheet-email`

## Input

| Input | Result |
| --- | --- |
| Mouse wheel or trackpad over the panel | Scrolls the panel. At the panel edge, a new wheel gesture turns the dial. |
| Mouse wheel elsewhere | Turns the dial |
| Drag on the dial | Turns the dial. A fast release continues with momentum. |
| Tap or click on the dial | Goes to the section at that angle |
| Tap or click on a label | Goes to that section |
| `ArrowDown`, `PageDown`, `j` | Scrolls the panel down. At the bottom of the panel, goes to the next section. |
| `ArrowUp`, `PageUp`, `k` | Scrolls the panel up. At the top of the panel, goes to the previous section. |
| `ArrowRight`, `ArrowLeft` | Next or previous section |
| `Home`, `End` | First or last section |
| `Enter` on the Contact section | Opens the contact sheet |
| `Esc` | Closes the contact sheet |
| Vertical swipe that starts at the panel edge | Next or previous section, on touch screens |
| Link to `#work` or another section id | Goes to that section |

Input rules:

- Past the first and last section, the dial resists and springs back
- After the panel reaches its edge, the wheel must pause for 320 ms before it turns the dial
- An arrow key scrolls the panel by 120px. A page key scrolls it by 85% of its height.
- A swipe must be at least 60px, shorter than 700 ms, and mostly vertical
- A swipe changes the section only when it starts at the panel edge. A scroll that reaches the edge does not change the section.
- Keys with `Alt`, `Ctrl`, or `Meta` go to the browser
- When the dial settles, `history.replaceState` writes the section id to the URL hash

## Mobile

Narrow mode is the phone layout.

- The dial sits 124px above the bottom edge and turns horizontally
- The labels sit under the notch, so a thumb can reach them
- The drag zone covers the full width from 56px above the notch to the bottom
- `overscroll-behavior` stops pull-to-refresh, so swipes do not reload the page
- On touch screens, pills and the close button are at least 36px tall
- On touch screens, the hint and the `Esc` key label are hidden
- Below 360px wide, the header uses smaller gaps so that it fits on one line
- On Android, the phone vibrates for each section while you drag the dial, if sound is on

Check every change at 320px, 360px, and 390px wide, and on a phone in landscape.

## Theme

| Choice | Result |
| --- | --- |
| Dark | Default |
| Light | Light tokens |
| System | Follows `prefers-color-scheme` |

The theme pill cycles from Dark to Light to System. The choice is stored in `localStorage` under `white-rose-theme`. The inline script in `<head>` applies the stored theme before the first paint. `script.js` also updates `<meta name="theme-color">` to the current `--bg`.

## Sound

- A short tick plays each time the dial passes a section
- A stronger tick plays when the contact sheet opens or closes
- Sound is on by default. The choice is stored in `localStorage` under `white-rose-sound`.
- The audio context starts on the first click, tap, or key press. Browsers block audio before that.

## Motion

| Motion | Duration | Trigger |
| --- | --- | --- |
| Section parts rise 14px, fade in, and lose a 6px blur, one after the other | 720 ms, 60 ms apart | Section change |
| Dotted rules draw from left to right | 900 ms | Section change |
| Readout dots fade from left to right | About 600 ms | Section change |
| Wave of accent dots from the notch | Up to 900 ms | Page load and dial settle |
| Pointer light follows the mouse | About 150 ms lag | Mouse move |
| Ripple across the dot grid | 640 ms | Contact sheet opens or closes |
| Contact sheet fade, then its parts rise | 260 ms, then 760 ms | Contact sheet opens |
| UI layer fade | 220 ms | Contact sheet opens or closes |
| Hint fades out | 700 ms | First turn of the dial |

The ease for entrances is `--ease-out`, `cubic-bezier(0.16, 1, 0.3, 1)`. The stagger is `--stagger`, 60 ms.

The canvas draws only while something moves. It stops when the dial, the readout, the waves, the ripple, the pointer light, and the scroll bar are all at rest.

With `prefers-reduced-motion: reduce`, the page skips the section animations, the waves, the ripple, and the fades. The pointer light follows the mouse without lag. The dial still moves, because it follows direct input.

## Without JavaScript

The inline script in `<head>` adds the `js` class to `<html>`. Without it:

- All sections show in one scrolling column in the panel
- Elements with `data-js-only` are hidden. These are the tools, the dial labels, the hint, and the copy button.
- Links and email links still work

## Accessibility

- The canvas has `aria-hidden="true"`. All content is real HTML.
- Each section has an `id` and a heading that labels it
- Lists of rows are `<ol>` or `<ul>` with `role="list"`. The visible numbers are `aria-hidden`.
- The keyboard reaches all content: the vertical keys scroll the panel before they turn the dial
- Focus shows a 2px `--accent` outline
- Text selection uses `--accent` with `--bg` text. In the contact sheet, it uses `--bg` with `--surface` text.
- The contact sheet has `role="dialog"` and `aria-modal="true"`
- The sound pill has `aria-pressed`
- The copy button label is a polite live region, so screen readers announce Copied
- Icons are `aria-hidden`. Keys in the hint have visually hidden names.

## Logo Assets

Logo assets live in `site/assets/`.

| Asset | Use |
| --- | --- |
| `logo.svg` | White mark on transparent background, media download |
| `logo-black.svg` | Black mark on transparent background, media download |
| `logo-small.svg` | Simplified white mark for the header and other small sizes |
| `logo.png` | 1024px square tile, white mark on black |
| `logo-512.png` | Large tile, schema.org logo and PDF covers |
| `logo-256.png` | Medium tile |
| `logo-192.png` | Small tile, PDF page headers |
| `apple-touch-icon.png` | Apple touch icon |
| `favicon.svg` | Scalable favicon |
| `favicon-32.png` | 32px favicon |
| `favicon-16.png` | 16px favicon |
| `favicon.ico` | Browser fallback favicon |
| `og-image.png` | Social preview image |
| `white-rose-wallpaper.png` | 3840x2160 desktop wallpaper |

To render a PNG tile from the SVG mark, run:

```sh
rsvg-convert -w 512 -h 512 -b '#000000' site/assets/logo.svg -o site/assets/logo-512.png
```

Logo rules:

- Use the SVG marks on the website
- Use the PNG tiles in documents and on white backgrounds
- Keep the logo square
- Preserve equal padding on all sides
- Use the logo only in black and white. Do not use the accent color on the logo.
- Do not stretch, skew, rotate, recolor, or crop tighter
- Do not place the logo on color backgrounds

See `pdf.md` for document and PDF logo usage.

## Metadata

Metadata is in the `<head>` of `site/index.html`.

Required metadata:

- `<title>`
- `meta[name="description"]`
- `meta[name="theme-color"]`
- The canonical link
- The JSON-LD schema for the business, the website, and the founder
- Open Graph title, description, URL, image, image size, and image alt
- Twitter card title, description, image, and image alt
- Favicons and the Apple touch icon
- The Google tag

Metadata rules:

- Keep `https://whiterose.no` in metadata
- Keep the social image at 1200x630
- Update `<lastmod>` in `site/sitemap.xml` when the content changes

## Content Voice

White Rose is a software engineering consultancy that also does hands-on development and DevSecOps.

Use:

- Plain technical language
- Short sentences
- Specific service names
- Clear descriptions of work
- Words like consultancy, development, DevSecOps, architecture, review, delivery

Avoid:

- Generic agency language
- Startup hype
- Luxury claims
- Big promises
- Floral or romantic brand copy
- Bragging about seniority unless context requires it

## Extension Rules

To add a section:

1. Add a `<section class="wr-section" id="..." data-section data-word="...">` to `<main>` in `site/index.html`.
2. Add a label `<button type="button" data-i="...">` to the `[data-labels]` nav at the same position.
3. Update the `data-i` values of the labels after it, so that they count from 0 in order.
4. Add the id to the list of `.js[data-section="..."]` selectors in `site/styles.css`.
5. Update the `09` fallback text in `[data-counter-total]`. `script.js` writes the count on load.

Use only lowercase `a` to `z` and spaces in `data-word`. The readout font has no other glyphs. Keep the word to 10 characters or less. A longer word makes the readout shrink on small screens.

To add a product, add a `.wr-row.wr-row-link` to the products list and number it in order. Put the up-right arrow icon after the title.

When you change the site:

- Reuse the color and type tokens before you add values
- Keep one accent color
- Use dotted rules and spacing to separate items
- Use mono only for data, such as numbers, file details, keys, and domains
- Keep copy short

Before shipping:

- Check the page at 320px, 360px, and 390px wide, on a phone in landscape, and on desktop
- Check the dial with touch, mouse, wheel, and keyboard
- Check both themes
- Check the page with JavaScript turned off
- Check the browser console for errors
- Push to `main` and check that the Pages workflow succeeds
