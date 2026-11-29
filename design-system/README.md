# Coastline Safety Services

The design system of coastlinesafetyservices.co.uk: thermal imaging surveys and lightning conductor testing, from Southampton. A Hargreaves Utility Group company, alongside SES Utilities and Derbyshire Fire & Safety.

It is built from the live site's source (`src/styles.css` and the page templates), so every colour, size and component here matches what visitors see. Use it to extend this site, or as the starting template for another site in the group: swap the brand colours and logo, keep the structure.

## Brand in one line

Practical safety engineers you can trust on site: clean, calm, coastal. Charcoal and teal from the logo, plenty of white, real photos of real work.

## Voice and wording

- **Plain and practical.** Say what the service finds and why it matters: "Find electrical faults before they become failures."
- **Short sentences, British English** (organisation, prioritised, analyse).
- **Benefits as facts, not hype.** "Clear, prioritised reports you can act on", not "industry-leading excellence". No exclamation marks, no emoji.
- **Headings name the thing:** "Thermographic Inspection Services", "What our testing covers", "Get in Touch". Title Case for page and section titles and buttons; sentence case for body text.
- **Buttons start with a verb and are specific:** "Request a Survey", "Book a Thermal Survey", "Send Enquiry". A phone button shows the number: "Call 02382 448464".
- **Contact details are always written out:** 02382 448464, info@coastlinesafetyservices.co.uk, Enterprise House, Ocean Village, Southampton, SO14 3XB.
- **Standards are named exactly** (BS EN 62305); claim accreditations only where the company holds them.

## Colour

One light theme. The brand pair comes straight from the logo:

| Token | Value | Use |
| --- | --- | --- |
| `charcoal` | #494f58 | Headings, menu text, the Get in Touch band, the dark end of the hero gradient |
| `teal` | #01a1ab | Accents only: card top edges, the active-menu underline, ticks, the light end of the hero gradient |
| `teal-dark` | #087f88 | Anything teal that must be read: links, the main button on light grounds |
| `aqua` | #86d9dc | The main button and focus rings on dark grounds |

Around them: `surface` white and `surface-soft` (#f3f6f8) alternate section by section; `ink` (#1d2a33) for body text, `ink-muted` for leads; `footer` (#363b43) a step darker than charcoal.

Rules:
- **Teal is decoration, teal-dark is text.** Teal on white is 3.1:1, below the 4.5:1 needed for text.
- **Dark grounds swap the button colours:** aqua main button with charcoal text (5.1:1), white outline secondary.
- **One gradient only:** the home hero, charcoal to teal at 135°. Nowhere else.
- Known gaps kept from the site and flagged in each token's note: teal-dark on surface-soft (4.4:1), hero text over the teal end of the gradient (2.7:1), and form field borders (`line-input`, 1.5:1).

## Type

One family: the visitor's system sans (`system-ui`, Segoe UI, Roboto, Arial). No web fonts to load, so pages are fast. Hierarchy comes from size and weight:

- `hero-title` 38.4px bold, `page-title` 33.6px bold, `section-title` 28.8px bold, all charcoal (white on dark).
- `lead` 17.6px in ink-muted under every title; `body` 16px at 1.6 line height.
- Menu and labels at 600 weight; buttons 700.
- Footer `small` 14.7px; the copyright and the Hargreaves `group-line` 13.6px, the group line light italic.

## Layout and spacing

- Content sits in a 1080px `container`, centred, with 20px (`space-5`) side padding.
- Pages are stacks of full-width sections, 40px (`space-8`) top and bottom padding, 28px (`space-7`) on phones, alternating `surface` and `surface-soft` so each topic reads as a band.
- Order of a page: SiteHeader, then Hero (home) or PageHero (inner pages), the content sections, CtaBand (home), SiteFooter.
- Grids: cards fit as many 240px-plus columns as there is room for, with 22px gaps. Text-and-photo pairs use a two-column `.split` that stacks on phones.
- Breakpoints: 760px (menu becomes the hamburger, columns stack) and 640px (smaller hero title, tighter sections).
- Corners: `radius-sm` 6px on buttons and fields, `radius-lg` 10px on cards and photos. Shadows are soft and cool-tinted (`shadow-card`), never heavy.

## Imagery

- **Real photos of real work:** engineers testing conductors, thermal cameras on site, the company van. Coastal settings fit the name. Avoid stock imagery that does not show the company's own work.
- Photos sit in PhotoRow or `.split`, with `radius-lg` corners and descriptive alt text.
- Store photos at twice their display size and show them at natural size or a fixed row height, so they stay sharp.
- Thermal images are welcome: they show the service itself.

## Logos and icons

- **Coastline logo** (`assets/Logos`): the charcoal "C" with three teal waves and the COASTLINE / SAFETY SERVICES wordmark. Use the supplied file; never redraw it. 56px tall in the header (44px on phones), on `surface-header`.
- **Favicon**: the emblem on a white rounded tile, so it shows on dark browser tabs too.
- **Hargreaves Utility Group**: the fire, lightning and water emblem only, 44px with `radius-md` corners, beside "A Hargreaves Utility Group company" in the footer, linking to hargreavesutilitygroup.co.uk.
- **Accreditation logos** (`assets/Accreditations`) on white tiles in the footer.
- The site uses no icon set: a text tick (✓) in lists, a text arrow (→) on "Learn more" links, and a CSS hamburger.

## Accessibility

- Text meets 4.5:1 everywhere except the three flagged pairs above; fix those when you can.
- Keyboard focus: a 3px aqua outline on buttons and fields.
- Every image has alt text; decorative logos beside their own name use empty alt.
- The phone menu works without JavaScript (the links simply show) and closes on Escape.
- `http://` redirects to `https://`, and the site sends HSTS.

## Components

SiteHeader, Hero, PageHero, ServiceCard, CheckList, PhotoRow, CtaBand, ContactForm, Button and SiteFooter, each with a live preview and guidelines. `components/bundle.css` holds their styles with the same class names as the live site, written against these tokens: load `tokens.css`, then `bundle.css`, then use the markup from the previews. No JavaScript bundle: the site's only scripts are its phone menu and contact form, described in the SiteHeader and ContactForm guidelines.

## Files in this folder

| File | What it is |
| --- | --- |
| `README.md` | This brand book |
| `tokens.json` | The design tokens: colours, type styles, spacing, radii, shadows, each with a usage note |
| `tokens.css` | The tokens as CSS custom properties, generated from `tokens.json` |
| `components.css` | Component styles, same class names as the site, written with the tokens |
| `components/<Name>/README.md` | Guidelines for each component |
| `components/<Name>/preview.html` | A live preview of each component, using the site's own images |
| `index.html` | A gallery of every component: open it in a browser |
| `assets.md` | Where the logos, photos and accreditation logos live in the repo |

To view it, open `design-system/index.html` in a browser, or run `npm start` and use any static preview of this folder.

This folder is documentation and a starting template. It is not part of the published site: the build only uses `src/`, and changes here do not trigger a deploy.

### Keeping it in step with the site

The live site's styles are in `src/styles.css`; this folder describes them. When the site's look changes, update `tokens.json` (and `components.css` or a component's preview if needed) in the same pull request. The site's CSS uses older variable names; they map to the tokens like this:

| `src/styles.css` | Token |
| --- | --- |
| `--navy` | `charcoal` |
| `--blue` | `teal` |
| `--blue-dark` | `teal-dark` |
| `--accent` | `aqua` |
| `--bg` | `surface` |
| `--soft` | `surface-soft` |
| `--text` | `ink` |
| `--muted` | `ink-muted` |
| `--radius` (10px) | `radius-lg` |
| `--max` (1080px) | `container` |

An interactive copy of this design system is also published as a private Claude artifact (Design System), for browsing tokens and components online.
