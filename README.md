# Sunflower 26 for Hugo

A port of the [Sunflower 26](https://sunflower-theme.de) WordPress theme
(BÜNDNIS 90/DIE GRÜNEN, by verdigado eG) to the static site generator
[Hugo](https://gohugo.io). Only the **static look** is ported – anything that needs a server
(contact form, search, comments, design switcher, ICS export, event map) is left out.

This repository is a Hugo *site* that contains the theme in `themes/sunflower/` and a small
German demo site (`content/`, `hugo.toml`, `assets/images/`).

## Requirements

Only two executables are needed, both written in Go and both single static files:

| Tool | Why | Where to get it |
|------|-----|-----------------|
| Hugo ≥ 0.158 | site generator | `sudo zypper install hugo` (openSUSE Tumbleweed) |
| `sass` | Hugo compiles the theme's SCSS with it (`css.Sass`) | [go-sass](https://github.com/bancek/go-sass), a Go port of Dart Sass, installed under the name `sass` |

No Node.js, npm or Dart is required. Bootstrap's and Font Awesome's SCSS sources are vendored in
`themes/sunflower/assets/scss/vendor/` (see the README there).

### Installing `sass` (go-sass, one time)

Hugo only runs an executable called `sass`, so the go-sass binary is installed under that name:

```sh
mkdir -p ~/.local/bin && cd "$(mktemp -d)"
V=1.108.2
curl -LO https://github.com/bancek/go-sass/releases/download/v$V/go-sass-$V-linux-x64.tar.gz
curl -LO https://github.com/bancek/go-sass/releases/download/v$V/go-sass-$V-checksums.txt
sha256sum -c --ignore-missing go-sass-$V-checksums.txt        # must say: OK
tar xzf go-sass-$V-linux-x64.tar.gz
install -m 755 go-sass ~/.local/bin/sass
sass --version                                               # 1.108.2 (make sure ~/.local/bin is in $PATH)
```

Prefer to build it yourself? With Go and gcc installed:
`git clone https://github.com/bancek/go-sass && cd go-sass && go build -tags cgomath -trimpath -o ~/.local/bin/sass ./cmd/go-sass`
(the `cgomath` tag is what the release binaries use for exact Dart Sass math).

On other systems pick the matching archive from the
[release page](https://github.com/bancek/go-sass/releases).

**Verified:** with go-sass 1.108.2 and with the reference Dart Sass 1.108.2, the theme's stylesheet
(expanded and compressed, including source maps and warnings) and the complete `public/` tree of this
demo site are byte-for-byte identical.
Dart Sass (`sass` from the [Dart Sass releases](https://github.com/sass/dart-sass/releases)) still works as a
drop-in replacement if you prefer it. Note that `hugo env` does not list go-sass among the transpilers; that is
cosmetic, builds work.

## Build and preview

```sh
hugo server          # http://localhost:1313/ with live reload
hugo --minify        # production build into public/
```

## Configuration

Everything lives in `hugo.toml` (see the comments in `themes/sunflower/hugo.toml` for all defaults).

```toml
[params]
  description = "Tagline shown under the site title in the header"
  colorScheme = "light"        # light | green (dark) | auto (follows the visitor's OS setting)
  formStyle = "rounded"        # rounded | sharp
  footerLayout = "sand"        # sand | green
  postImageFormat = "modern"   # modern | flexible
  showRelatedPosts = false
  hidePrevNext = false
  showAuthor = false
  headerSocialMedia = true
  logo = ""                    # custom header logo (file in assets/images/)
  showSunflowerLogo = true     # sunflower logo in the header
  mediaCreator = "optional"    # disabled | optional | required | strict
  eventsSection = "events"

  [[params.socialProfiles]]    # footer / header icons
    icon = "fab fa-mastodon"
    title = "Mastodon"
    url = "https://gruene.social/@verdigado"

  [params.sharers]             # share links below posts
    facebook = true
    mail = true
```

Menus (`main`, `top`, `footer1`, `footer2`) are normal Hugo menus. An entry may carry
`params.target = "_blank"` and `params.icon = "fas fa-download"`. Menu entries with children
become dropdowns.

## Content

* `content/_index.md` – start page. `styled_layout: true` gives the full width layout.
* `content/posts/*.md` – news posts (cards in archives, previous/next links, categories, tags).
* `content/<page>.md` – ordinary pages.
* `content/events/*.md` – events, see below.

Front matter understood by the theme:

| Key | Meaning |
|-----|---------|
| `image` | featured image: file name in `assets/images/` or a page-bundle resource |
| `image_caption`, `image_creator`, `image_alt` | caption line below the image |
| `roofline` | small line next to the date (posts) |
| `styled_layout` | full width page without title header (for cover/hero content) |
| `hide_feature_image` | do not show the featured image on the page itself |
| `excerpt` | text used on cards; defaults to `description`, else the first words |

### Events

```yaml
---
title: Sommerfest
image: Wald.jpg
event_from: 2026-07-04T15:00:00
event_until: 2026-07-04T20:00:00     # optional, may span days
event_whole_day: false
event_location_name: Bürgerhaus
event_location_street: Hauptstraße 1
event_location_city: Musterstadt
event_webinar: https://example.org/video
event_organizer: Ortsverband
event_organizer_url: https://example.org
event_tags: [Fest]
---
```

`/events/` lists upcoming events, `/events/archive/` past ones. "Upcoming" is decided when the site is
built, so rebuild regularly (e.g. nightly cron/CI) to move events into the archive.

### Shortcodes (WordPress block equivalents)

The SCSS is written for the HTML that WordPress blocks produce. These shortcodes emit the same markup:

```
{{% cover image="Kuppel.jpg" hero=true %}} … {{% /cover %}}      (also bg="sand" align="full")
{{% media-text image="Biene.jpg" position="right" %}} … {{% /media-text %}}
{{% columns %}}{{% column %}} … {{% /column %}}{{% column %}} … {{% /column %}}{{% /columns %}}
{{% group bg="gruener-sand" align="full" %}} … {{% /group %}}
{{% buttons justify="center" %}}{{% button href="/x/" style="outline" icon="fa-solid fa-heart" %}}Text{{% /button %}}{{% /buttons %}}
{{< mark bg="klee" color="white" >}}Highlighted headline text{{< /mark >}}
{{% accordion title="Question" %}} answer {{% /accordion %}}
{{% details summary="Question" %}} answer {{% /details %}}
{{< separator >}}   {{< spacer height="60px" >}}
{{< latest-posts count="4" category="aktuelles" layout="grid|slider" title="Aktuelles" >}}
{{< next-events count="3" title="Nächste Termine" >}}
```

Palette slugs: `black tanne klee grashalm sonne sand gruener-sand gray kalk white himmel`.
Raw HTML with the WordPress classes (`has-tanne-color`, `has-large-font-size`, …) works too.

## What was ported, what was not

Ported: header with sticky top bar and concave corners, main menu with dropdowns and hamburger menu,
top menu, footer (menus, social icons, logo), colour schemes light/dark/auto, rounded/sharp, post and
page templates, archive/category cards, pagination, related posts, previous/next, share links,
events (list, archive, tag pages, single page with meta box, JSON‑LD), Open Graph and WebSite
schema.org metadata, 404 page, German and English UI texts (`i18n/`), the Bootstrap/Font Awesome/
ForkAwesome icon fonts and the theme's block styles (cover, media-text, buttons, columns, group,
accordion, quote, table, gallery, …).

Not ported (needs a server or WordPress): contact form and contact widget, search, comments, design
switcher panel, Leaflet map and JS filter on the events page, ICS download, calendar / RSS /
page-list blocks, lightbox, Mastodon share dialog, e-mail scrambler, admin/editor features.

## Layout of the theme

```
themes/sunflower/
  assets/scss/        SCSS of the WordPress theme; vendor/ holds Bootstrap 5.3 and Font Awesome 6 SCSS
  assets/css/         WordPress block-library CSS + replacement for the theme.json global styles
  assets/js/          frontend scripts without jQuery (menu, sticky header, fade-in, sliders, accordion)
  assets/img/         SVGs that are inlined into the page
  static/assets/      fonts, images and Bootstrap's JS bundle referenced by the CSS
  layouts/            templates, partials and shortcodes
  i18n/               de, en
  archetypes/         posts, events
```

## Licence and fonts

GPL‑2.0‑or‑later, like the original. The font *GrueneType Neue* and the party logos are licensed
to BÜNDNIS 90/DIE GRÜNEN; other users must not use them (replace the font in
`assets/scss/_fonts.scss` and the logos in `layouts/partials/footer.html`).
Images in `assets/images/` are Unsplash photos, see `themes/sunflower/static/assets/img/REFERENCES.txt`.
