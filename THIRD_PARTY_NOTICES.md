# Third-party notices

Kinderform's own code is under the [MIT licence](LICENSE), and its writing and data under [CC BY 4.0](LICENSE-CONTENT.md). The site also uses other people's work. This page lists it, with the licence each comes under.

The npm packages the site installs (in `site/package.json`) carry their own licence files in `node_modules`. The main ones are listed here.

## Design systems used by the example forms

Each example form uses a public-sector design system from its country, without government branding. Kinderform is not a government service.

| Form | Design system | How it is used | Licence |
|---|---|---|---|
| United Kingdom | GOV.UK Frontend 6.6 (`govuk-frontend`) | Sass from the npm package (`site/src/styles/govuk.scss`) | MIT, © Crown copyright |
| United States | U.S. Web Design System 3.14 (`@uswds/uswds`) | Sass from the npm package (`site/src/styles/uswds.scss`) | Public domain (CC0), with fonts and icons under their own licences (below) |
| Canada | GC Design System tokens 2.14 (`@cdssnc/gcds-tokens`) | Tokens from the npm package; component styles ported to `site/src/styles/gcds.scss` | MIT |
| Australia | Australian Government Design System (`@ag.ds-next/react` 1.36.0) | Styles ported to `site/src/styles/agds.scss` | MIT |

Each form also comes in a neutral design, in the site's own shadcn/ui look (MIT). Each design of each form can be downloaded as one HTML file from its country's page (`/downloads/forms/`). A file bundles the form's stylesheet and the npm packages it needs, such as React, JSON Forms and lodash. It keeps the notice at the top of the stylesheet and the licence text of every bundled package. It has no web fonts: it uses the device's own fonts.

## Fonts

All fonts are served from this site.

| Font | Where | Licence |
|---|---|---|
| Geist (`@fontsource-variable/geist`) | The main site | SIL Open Font License 1.1 |
| Source Sans Pro, Merriweather, Public Sans (from USWDS) | US form | SIL Open Font License 1.1 |
| Noto Sans and Lato (`@fontsource/noto-sans`, `@fontsource/lato`) | Canadian form | SIL Open Font License 1.1 |

## Icons

| Icons | Where | Licence |
|---|---|---|
| Lucide (`lucide-react`) | The main site | ISC |
| Material Icons (modified by GSA, from USWDS) | US form | Apache License 2.0 |
| AGDS and GCDS icons (inline SVG paths) | Australian and Canadian forms | The licence of each design system, above |

## Flags

The round flags on `/build`, including the greyed flags of the countries we have researched but not built, come from [flag-icons](https://github.com/lipis/flag-icons) 7.6.0, under the MIT licence, © Panayiotis Lipiridis. They are in `site/public/flags/`, with `LICENCE.md` beside them. Spain's is its civil flag, without the coat of arms.

## Map

The world map on `/example-form` is drawn from [Natural Earth](https://www.naturalearthdata.com/) 1:110m country boundaries, which are in the public domain, through the `world-atlas` package (ISC). `tools/world_map.mjs` builds it.

## Frameworks

The site is built with Astro, React, Tailwind CSS, shadcn/ui, Radix and JSON Forms. They are under the MIT licence.

## Not open: illustrations

The line drawings on kinderform.org come from Notioly, a paid illustration pack. Kinderform has a licence to use them on its websites. They are **not** covered by this repository's licences, and they are not in this repository. Do not copy, reuse or redistribute them.
