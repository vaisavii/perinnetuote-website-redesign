# Perinnetuote.fi – Website Redesign 2026

In autumn 2026 I redesigned the website of Kuopion Perinnetuote Oy, a traditional Finnish fish products company from Kuopio. This repository explains what the site looked like before, what I changed and why.

**Website:** https://perinnetuote.fi
**Author:** [your name]
**Tools:** WordPress, Divi theme, custom CSS and JavaScript

> This repository does not contain the website's source code. It includes before/after screenshots and examples of code I wrote.

---

## Starting point

- The site was slow: images on the front page added up to about 26 MB.
- Styles and content were scattered across many places.
- Images were large, unoptimized PNG and JPG files, some several megabytes each.
- YouTube videos loaded on every page visit, even if nobody watched them.
- The site still had an outdated Google Analytics (UA) tag and a Facebook pixel that were no longer needed.
- Some expired Great Taste 2019 badges were still shown (a badge is valid for 3 years).
- Some pages were built as one large code block, which made them hard to edit.
- Custom CSS for all pages was mixed together in one place with no structure.

## Goals

- A clear, consistent look that suits a traditional fish products company.
- A simple, authentic look that reflects the company's own style and traditions.
- Faster loading, especially on mobile.
- Pages that are easy to maintain later.
- Easier navigation, with all content organized onto its own pages.

## What I did

### Visual identity
- Colors: ochre `#ba781b`, gold `#c39d63`, dark `#1f1f1f`.
- Fonts: Montserrat (body text) and Playfair Display (headings).
- Pages are built from separate Divi modules instead of one large code block, so they are easy to edit.

### Redesigned pages
| Page | What changed |
|---|---|
| Front page (Etusivu) | New banner, Great Taste 2026 winners as a carousel, highlight of award-winning fish pies |
| Our Story (Tarinamme) | Company history with a new structure |
| Fish Pies (Kalakukot) | Products, awards, how they are made, customer feedback and a reheating guide (also in Savonian dialect!) |
| Fish Products (Kalatuotteet) | Products and Great Taste badges |
| Contact (Yhteystiedot) | Contact details and points of sale in one clear place |
| Pop-up sales points | Schedules of travelling sellers |
| Footer | New footer for all pages |

### Performance
- Images resized and converted to WebP: total image size dropped by about 89%.
- Page caching enabled.
- YouTube videos load only when clicked (better speed and privacy).
- Unnecessary tracking scripts removed.

| | Before | After |
|---|---|---|
| Front page image size | 26 MB | 1.1 MB |
| PageSpeed (mobile) | [fill in] | [fill in] |

### Other
- Privacy policy updated to match the current site.
- Great Taste badges are used according to the award rules (a badge is valid for 3 years).
<!-- Add here only if finished and published: WooCommerce products, English version. -->

## Before and after

### Front page
| Before | After |
|---|---|
| ![Front page before](kuvat/ennen/etusivu.png) | ![Front page after](kuvat/jalkeen/etusivu.png) |

### Fish Pies
| Before | After |
|---|---|
| ![Fish Pies before](kuvat/ennen/kalakukot.png) | ![Fish Pies after](kuvat/jalkeen/kalakukot.png) |

<!-- Copy the same table for the other pages. -->

## Code examples

The [`koodi/`](koodi/) folder contains examples of solutions I built:
- `lammitysohje.html` – reheating guide cards with a "Translate to Savonian" button
- `youtube-fasadi.html` – video loads only when clicked
- `tyylit.css` – CSS for all redesigned pages in one file, organized by page

## What I learned

<!-- Write 3–5 points in your own words. -->
