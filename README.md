# She's Up and Away: editorial plugin

<p align="center">
  <img src="docs/screenshots/live-archive.gif" alt="The live Blog Archive page on shesupandaway.com switching between Polaroid cards and the boarding-pass list" width="720">
</p>

A custom WordPress plugin I designed for the relaunch of my travel blog, **[She's Up and Away](https://shesupandaway.com)**. It turns a standard blog theme into a scrapbook: Polaroid photos held on with washi tape, handwritten notes, boarding-pass tickets, and an airmail footer with postage stamps.

**See it live:** [shesupandaway.com](https://shesupandaway.com) · [Blog Archive page](https://shesupandaway.com/archive/)

> **This is a showcase, not a download.** The plugin is built around my own blog's brand, so its source code stays private. This repo shows what it does, how it works and what I learnt, with a few short excerpts.

---

## The brief

My blog ran on a ready-made theme (pipdig). It worked, but it looked like everyone else's. I wanted it to feel like a travel scrapbook, **without** switching theme or rebuilding the site, and in a way I could keep editing myself in the normal WordPress editor.

So the plan was one plugin that:

- adds scrapbook-style **block styles** I can pick in the editor (no code needed when writing a post)
- builds a **Blog Archive page** listing every post since 2017 from a single shortcode
- restyles the theme's **sidebar** and replaces its **footer**
- works on phones as well as desktop, and respects "reduce motion" settings

## My role

I designed it and directed the build: the look, the features, the wording, and every decision about how it should behave. I wrote the code with Claude (an AI assistant), tested each part on the live site, and sent fixes back until it was right.

## What it does

### Editorial blocks: Polaroids, washi tape and handwritten notes

<img src="docs/screenshots/polaroids-row.png" alt="Three Polaroid photos in a row, slightly tilted, with gingham washi tape and handwritten captions" width="720">

New styles that appear in the WordPress block editor's **Styles** panel:

| Style | What it does |
|---|---|
| **Polaroid** (image) | White border, soft shadow and a slight tilt |
| **Polaroids row** (group) | A row of Polaroids with one strip of washi tape across the middle one |
| **Polaroid wall** (gallery) | A whole gallery as a scattered wall of Polaroids |
| **Handwritten** (paragraph) | A note in a handwriting font, like a caption written on the page |
| **Eyebrow** (paragraph) | A small typewriter-style label above a heading |

The tape design rotates (gingham, daisies, hearts) so two rows next to each other never repeat.

### The Blog Archive page: `[sua_archive]`

<img src="docs/screenshots/live-archive-polaroids.jpg" alt="The live Blog Archive page: year tags, category key and the 2026 posts as taped Polaroid cards with real featured photos" width="720">

One shortcode builds the whole archive: every post grouped by year and month, with luggage-tag buttons to jump to a year, a colour key for each category, and a post count. Readers can switch between **Polaroids** and a **List** of boarding-pass tickets, and the colour of each ticket's stub matches its category.

| List view on the live site | On a phone |
|---|---|
| <img src="docs/screenshots/live-archive-list.jpg" alt="The live archive as boarding-pass tickets" width="460"> | <img src="docs/screenshots/live-archive-phone.jpg" alt="The live archive on a phone" width="200"> |

I also designed a third style, a travel-journal index. This preview shows all three side by side:

| Polaroid cards | Boarding-pass tickets | Travel-journal index |
|---|---|---|
| <img src="docs/screenshots/archive-polaroid-cards.png" alt="Posts as mini Polaroid cards" width="260"> | <img src="docs/screenshots/archive-tickets.png" alt="Posts as boarding-pass tickets with a coloured date stub" width="260"> | <img src="docs/screenshots/archive-journal-index.png" alt="Posts as a dotted-line journal index" width="260"> |

The page's stylesheet only loads on the archive page, so it doesn't slow down the rest of the site.

### New-look sidebar

<img src="docs/screenshots/sidebar.png" alt="The sidebar: handwritten search box, profile photo as a taped Polaroid, round stamp-style social buttons, an airmail newsletter card and a pinned-postcard map" width="260" align="right">

A site-wide restyle of the theme's existing widgets, so nothing had to be rebuilt:

- the search box becomes a handwritten line
- the profile photo becomes a taped Polaroid
- social icons become round buttons that tilt on hover
- the location map is framed like a pinned postcard
- widget titles become typewriter labels between two fine rules

<br clear="right">

### Airmail footer with postage stamps

<img src="docs/screenshots/footer-airmail-envelope.jpg" alt="The navy footer: logo, link columns, four postage-stamp social links and the airmail Postcards newsletter signup" width="720">

A full-width navy footer styled like a ticket on printed card stock:

- **postage-stamp social links**, drawn entirely in CSS with perforated edges, an engraved border and corner fans; they straighten when you hover
- the **"Postcards" newsletter signup** as an airmail envelope, with two looks to choose from in the settings (envelope or striped edge)
- "currently in…" under the logo, and a paper-plane "fly back to the top" button
- a settings page, so links, stamps and the signup look can be changed without touching code

| Airmail edge look | On a phone |
|---|---|
| <img src="docs/screenshots/footer-airmail-edge.jpg" alt="The alternative airmail-edge signup look" width="420"> | <img src="docs/screenshots/footer-phone.jpg" alt="The footer on a phone" width="180"> |

## How it works

```
WordPress block editor ──► block styles (Polaroid, tape, handwritten)
                              │
[sua_archive] shortcode ──► PHP query: every published post, grouped by year/month
                              │      ──► archive.css (loaded on that page only)
Theme widgets (pipdig) ──► sidebar.css restyles them site-wide
Footer slot ────────────► footer template + footer.css + settings page
```

- **PHP** registers the block styles, the shortcode, the footer and its settings page.
- **CSS** does almost all of the visual work: masks for the perforated stamps and ticket notches, SVG noise for paper grain, CSS variables for the brand palette, and `:has()` to style the theme's own markup without editing the theme.
- **No JavaScript framework**, no page builder, no extra plugins needed.

A short excerpt: each postage stamp's perforated edge is one CSS mask, a repeating circle cut out of the paper.

```css
/* Cream perforated paper (scalloped edge cut with a mask) */
.sua-stamp {
  --p: 3.1px; /* perforation radius */
  mask:
    radial-gradient(circle var(--p), #0000 95%, #000)
      round calc(-1.5 * var(--p)) calc(-1.5 * var(--p)) / calc(3 * var(--p)) calc(3 * var(--p)),
    linear-gradient(#000 0 0) no-repeat 50% / calc(100% - 3 * var(--p)) calc(100% - 3 * var(--p));
}
```

## Bugs fixed along the way

- **Empty gaps on the archive page.** WordPress wraps shortcodes in paragraph tags, which left blank spaces between years. Fixed by hiding the empty paragraphs it leaves behind.
- **A sideways scrollbar on every page.** The full-width footer was wider than the theme's content area, so the whole site scrolled sideways. Fixed by breaking the footer out to the screen width and clipping the overflow.
- **The theme kept winning.** pipdig forces its own italic font on widget headings with `!important`, so my footer headings came out wrong. Fixed with more specific selectors aimed only at the footer.
- **Repeating washi tape.** Rows of Polaroids on top of each other used the same tape, which looked copy-pasted. Fixed by rotating three tape designs so neighbours never match.

## What I learnt

- **Work with the theme, not against it.** Restyling the existing widgets and footer slot meant no migration and no broken pages.
- **Make it editable by the person who writes the posts.** Block styles mean I can make a Polaroid wall from the normal editor, without touching code.
- **Preview before going live.** Every part was built as a stand-alone preview first, using the plugin's real CSS, so I could check desktop and phone views before anything changed on the site.
- **Design for accessibility from the start:** visible keyboard focus, alt text, and no animation for people who turn motion off.

## Built with

WordPress (PHP, block styles, shortcodes, Settings API) · CSS (masks, `:has()`, custom properties, container-friendly layouts) · SVG · pipdig theme · EmailOctopus (newsletter)

---

© 2026 Charlotte Gray. All rights reserved. The design, artwork and code shown here are not licensed for reuse.

<sub>Designed &amp; built by [Charlotte Gray](https://github.com/charlottegray17)</sub>
