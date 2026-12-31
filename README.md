# Strata

<img src="./thumbnail.png" style="width:100%; height:auto" />

The Strata template for DevDojo.

An elegant luxury real-estate site: a full-bleed dusk hero, serif-display property pages with stat cards, a curated portfolio grid, and warm editorial storytelling.

Four pages: Home, Properties, About and Contact.

It is written in the HTML syntax of
[DevDojo Framework](https://github.com/thedevdojo/framework).

## What is in it

```
public/              served as it is: images, js, favicon.svg, robots.txt
src/
  pages/             one file for each page
    properties/[properties.slug].html  one page for each entry of properties
  components/
    layouts/main.html              the page frame: head, nav, footer
    sections/                      the sections pages are made of
    footer.html, nav.html          parts every page shares
  data/
    site.json                      the site's name, navigation and settings
    collections/*.json             agents, properties, stats, steps, testimonials, values
  css/site.css       the theme: colours, type and motion
  css/theme.css      the colours and fonts the theme sets
template.json        how DevDojo lists the template
thumbnail.png        the picture DevDojo shows for it
```

A section is a file in `src/components/sections/`. It names what it takes in
`<Props />`, and the `.yml` beside it says how DevDojo's editor shows those
fields.

## Running it

With the `devdojo` command from DevDojo Framework:

```bash
devdojo serve
```

serves the site at `http://localhost:8000` and reloads the page as you edit.

```bash
devdojo lint .
```

checks every page and prints anything that does not compile.
