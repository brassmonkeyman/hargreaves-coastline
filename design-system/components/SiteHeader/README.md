# SiteHeader

The white sticky header on every page: the Coastline logo on the left and the four-item menu on the right.

- Background `surface-header` (the logo file's own near-white, so the logo shows no box), a `line` bottom border and `shadow-header`.
- Menu items are `nav` text in charcoal; the current page is teal-dark with a 2px teal underline.
- At 760px wide and below the menu collapses behind a hamburger button (`.nav-toggle`, three charcoal bars that turn into an X). The menu drops down as a full-width panel with `shadow-menu`; the current page is marked by a 3px teal bar on the left.
- The menu closes when a link is chosen, on a tap outside it, or on Escape. Without JavaScript the plain link list shows instead.
- The consumer provides the logo image (`assets/Logos`) and the page list; the site keeps the list in one data file.
