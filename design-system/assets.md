# Logos, photos and accreditation logos

The design system uses the site's own image files; nothing is duplicated here.

## Logos

- `src/images/logo.webp`: the full Coastline Safety Services logo, 2000 × 500: the charcoal (#494f58) "C" with three teal waves, and the COASTLINE / SAFETY SERVICES wordmark. Near-white background (#fefefe): place it on `surface-header` or white. 56px tall in the header, 44px on phones.
- `src/icon-512.png (also favicon.ico, icon-192.png, apple-touch-icon.png)`: the favicon artwork, 512 × 512: the emblem alone on a white rounded tile, so it reads on light and dark browser tabs. The site also ships it as favicon.ico (16/32/48), a 192px icon and a 180px Apple touch icon.
- `src/images/hargreaves-utility-group.webp`: the parent group's fire, lightning and water emblem, 128 × 128 on black. Shown at 44px with 8px corners beside "A Hargreaves Utility Group company". The group's full logo (with wordmark and company badges) lives on hargreavesutilitygroup.co.uk and is too detailed for small sizes.

Never redraw, recolour or stretch a logo.

## Accreditations

Scheme logos shown in the footer on white tiles, 52px tall (40px on phones, all on one row): CSCS, EUSR, IHEEM and SafeContractor. They are small source files (about 100px wide), so they look slightly soft; sharper copies come from each scheme's member area.

Show a scheme's logo only where Coastline Safety Services itself holds that accreditation.

## Photos

Real work photos used on the site, stored at about twice their display size.

- `src/images/van.jpg`: the blue Coastline van on a beach. Home page hero.
- `src/images/thermal-camera-lighthouse.jpg`: a handheld thermal camera showing a lighthouse's heat image, on a coastal cliff. Thermal Imaging page.
- `src/images/lightning-site-1.jpg`, `src/images/lightning-site-2.jpg`: engineers testing down conductors on stone walls with clamp meters, a lighthouse behind. Lightning Conductor Testing page, shown 250px tall in a PhotoRow.

Every photo needs alt text that says what it shows.

Accreditation logos are in `src/images/accreditations/`.
