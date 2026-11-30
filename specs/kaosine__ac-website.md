# kaosine/ac-website — Reimplementation Specification

- **Rank**: 75
- **Repository**: `kaosine/ac-website`
- **URL**: https://github.com/kaosine/ac-website
- **Commit / Snapshot**: `8b9342535ca532a3f75c5216cb2cc79c426b81a1` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

`kaosine/ac-website` is an archived static documentation hub and community portal built with Jekyll to rework and preserve the Atom editor website and Atom Flight Manual for Atom Community. It compiles Markdown documentation, blog updates, staff profiles, Liquid layouts, Sass stylesheets, and minimal client-side JavaScript into a static site deployable to GitHub Pages.

**Core capabilities**:
- Static site generation using Jekyll via the `github-pages` gem and Kramdown GitHub Flavored Markdown (GFM).
- Multi-chapter technical documentation (`docs` collection: 10 chapters, 87 section Markdown articles, 10 chapter indexes, plus docs root, search shell, and docs 404 page).
- Blog publishing (`_posts/2018-08-20-bananas.md`, `_posts/2022-06-16-welcome-to-jekyll.markdown`) with Atom syndication via `jekyll-feed` and SEO metadata via `jekyll-seo-tag`.
- Staff directory collection (`_staff/jill.md`, `_staff/ted.md`).
- Data-driven top navigation (`_data/nav.yml`) and structured documentation navigation metadata (`_data/docs_nav.yml`).
- Custom Liquid block tag plugins for callouts (`RenderNoteTag`, `RenderTipTag`, `RenderWarningTag`).
- Responsive Bulma-styled navigation bar toggled via jQuery (`assets/js/main.js`), plus auxiliary CSS theme variables and `<type-doc>` API documentation styles (`assets/_assets/variables.css`, `assets/_assets/api.css`, `assets/_assets/type-doc.css`).

**Explicit non-goals**:
- No dynamic backend server, database, authentication, or server-side API endpoints.
- No JavaScript bundler, package manager manifest, or client-side search index implementation.

## 2. Tech Stack, Runtime, and Dependencies

The project targets Ruby (Ruby 2.5 is documented in `README.md`) with Bundler executing Jekyll through the `github-pages` meta-gem. Stylesheets compile through Jekyll's built-in Sass pipeline, while frontend frameworks and browser polyfills load from external CDNs at runtime.

| Dependency | Version or Constraint | Scope and Platform | Source File | Responsibility |
| --- | --- | --- | --- | --- |
| Ruby | 2.5 (documented) | Build and dev runtime | `README.md` | Executes Bundler, Jekyll, and custom Ruby plugins |
| `github-pages` | Unpinned (`:jekyll_plugins`) | Build runtime | `Gemfile` | Provides Jekyll, Sass converter, `jekyll-seo-tag`, and Pages environment |
| `jekyll-feed` | `~> 0.6` (`:jekyll_plugins`) | Build plugin | `Gemfile`, `_config.yml` | Generates Atom XML feed for site posts |
| `kramdown-parser-gfm` | Unpinned | Markdown parser | `Gemfile`, `_config.yml` | Adds GFM parsing for Kramdown v2 |
| `tzinfo` | `~> 1.2` | Windows and JVM (`mingw`, `mswin`, `java`) | `Gemfile` | Timezone library on non-POSIX Ruby platforms |
| `tzinfo-data` | Unpinned | Windows and JVM (`mingw`, `mswin`, `java`) | `Gemfile` | Timezone database for Windows and JVM builds |
| `wdm` | `~> 0.1.0` | Windows (`Gem.win_platform?`) | `Gemfile` | Native file-watching adapter for live reload |
| Bulma CSS | `0.9.4` (jsDelivr CDN) | Browser CSS runtime | `assets/css/styles.scss`, `README.md` | CSS-only layout, navbar, section, and tile framework |
| jQuery Slim | `3.6.0` (jQuery CDN) | Browser JS runtime | `_layouts/default.html` | DOM ready hook and navbar class toggling |
| html5shiv | `3.7.3` (cdnjs) | IE `< 9` browser runtime | `_layouts/default.html` | HTML5 element shim for legacy Internet Explorer |
| Dependabot | v2 config | Repository automation | `.github/dependabot.yml` | Daily update checks for GitHub Actions ecosystem |
| Renovate | `config:base` | Repository automation | `renovate.json` | Automated dependency update presets |

Commented-out entries in `Gemfile` (`jekyll ~> 3.9.0`, `minima ~> 2.0`) and `_config.yml` (`theme: minima`) confirm the site transitioned from default standalone Jekyll with Minima to a custom-themed `github-pages` build.

## 3. Architecture, Directory Layout, and Module Structure

The architecture is a conventional Jekyll static compilation pipeline with four layers: configuration and data manifests, Ruby Liquid plugins, Liquid HTML templates and Sass assets, and Markdown content collections. The repository contains 137 tracked source, template, style, script, configuration, and content files.

| Layer | Repository Files | Responsibility |
| --- | --- | --- |
| Build and Repo Config | `Gemfile`, `_config.yml`, `renovate.json`, `.github/dependabot.yml`, `.replit`, `.gitignore`, `LICENSE`, `README.md` | Dependency declaration, Jekyll collections and defaults, automation, Replit environment, MIT license |
| Structured Data | `_data/nav.yml`, `_data/docs_nav.yml` | Top navigation menu entries and documentation sidebar link grouping |
| Custom Liquid Plugins | `_plugins/render_note.rb`, `_plugins/render_tip.rb`, `_plugins/render_warning.rb` | `Liquid::Block` subclasses rendering note, tip, and warning callout markup |
| Page Layouts | `_layouts/default.html`, `_layouts/home.html`, `_layouts/blog.html`, `_layouts/post.html`, `_layouts/doc.html`, `_layouts/docs.html` | Hierarchical HTML5 document shell and page-type wrappers |
| Template Partials | `_includes/header.html`, `_includes/nav.html`, `_includes/README.md` | Reusable page header, responsive Bulma navbar, and partial layout documentation |
| Active Sass Pipeline | `assets/css/styles.scss`, `_sass/colors.scss`, `_sass/main.scss` | Compiled site stylesheet importing Bulma CSS, color tokens, and modular partial hook |
| Auxiliary CSS System | `assets/_assets/variables.css`, `assets/_assets/api.css`, `assets/_assets/type-doc.css` | Unwired light and dark CSS custom properties, API header layout, and `<type-doc>` web component styles |
| Client Script | `assets/js/main.js` | Mobile navbar burger click toggle using jQuery |
| Root Pages | `index.md`, `about.md`, `blog.md`, `404.html` | Landing page, about page, blog listing source, and standalone 404 error page |
| Posts and Staff | `_posts/2018-08-20-bananas.md`, `_posts/2022-06-16-welcome-to-jekyll.markdown`, `_staff/jill.md`, `_staff/ted.md` | Blog articles (mixed `.md` and `.markdown` extensions) and rendered staff collection items |
| Docs Special Pages | `_docs/index.html`, `_docs/search.html`, `_docs/404.md` | Atom Flight Manual cover landing page, unbacked search UI shell, docs 404 Markdown page |

The `docs` collection organizes 97 additional Markdown files into 10 uniform chapters, each combining one chapter overview (`index.md`) with topic section articles:

| Documentation Chapter Index | Section Count | Representative Section Files |
| --- | --- | --- |
| `_docs/atom-server-side-apis/index.md` | 2 | `_docs/atom-server-side-apis/sections/atom-package-server-api.md`, `_docs/atom-server-side-apis/sections/atom-update-server-api.md` |
| `_docs/behind-atom/index.md` | 9 | `_docs/behind-atom/sections/configuration-api.md`, `_docs/behind-atom/sections/keymaps-in-depth.md`, `_docs/behind-atom/sections/summary.md` |
| `_docs/faq/index.md` | 29 | `_docs/faq/sections/atom-in-the-cloud.md`, `_docs/faq/sections/is-atom-open-source.md`, `_docs/faq/sections/what-platforms-does-atom-run-on.md` |
| `_docs/getting-started/index.md` | 4 | `_docs/getting-started/sections/why-atom.md`, `_docs/getting-started/sections/installing-atom.md`, `_docs/getting-started/sections/atom-basics.md`, `_docs/getting-started/sections/summary.md` |
| `_docs/hacking-atom/index.md` | 20 | `_docs/hacking-atom/sections/creating-a-grammar.md`, `_docs/hacking-atom/sections/package-word-count.md`, `_docs/hacking-atom/sections/writing-specs.md` |
| `_docs/resources/index.md` | 1 | `_docs/resources/sections/glossary.md` |
| `_docs/shadow-dom/index.md` | 1 | `_docs/shadow-dom/sections/removing-shadow-dom-styles.md` |
| `_docs/template-docs/index.md` | 2 | `_docs/template-docs/sections/docs.md`, `_docs/template-docs/sections/post.md` |
| `_docs/upgrading-to-1-0-apis/index.md` | 3 | `_docs/upgrading-to-1-0-apis/sections/upgrading-your-package.md`, `_docs/upgrading-to-1-0-apis/sections/upgrading-your-syntax-theme.md`, `_docs/upgrading-to-1-0-apis/sections/upgrading-your-ui-theme-or-package-selectors.md` |
| `_docs/using-atom/index.md` | 16 | `_docs/using-atom/sections/atom-packages.md`, `_docs/using-atom/sections/find-and-replace.md`, `_docs/using-atom/sections/version-control-in-atom.md` |

## 4. Entry Points and Execution Flow

The repository has three execution entry points spanning build compilation, plugin invocation, and browser interaction.

1. **Build and Preview Entry Point (Jekyll CLI)**: Invoked via `bundle exec jekyll build` or `bundle exec jekyll serve` using `Gemfile` and `_config.yml`. Jekyll boots the `github-pages` environment, loads `jekyll-feed` and `kramdown-parser-gfm`, reads YAML data files (`_data/nav.yml`, `_data/docs_nav.yml`), evaluates custom Ruby plugins (when not in `--safe` mode), discovers collections (`docs`, `staff`, and built-in `posts`) plus root pages, converts Markdown and Sass, renders Liquid layouts, and writes static files.
2. **Ruby Plugin Entry Points**: `_plugins/render_note.rb` (`Jekyll.RenderNoteTag`), `_plugins/render_tip.rb` (`Jekyll.RenderTipTag`), and `_plugins/render_warning.rb` (`Jekyll.RenderWarningTag`) extend `Liquid::Block`. During Liquid template parsing and rendering, Jekyll delegates block execution to `render(context)`.
3. **Browser Runtime Entry Point**: Any generated HTML page inherits `_layouts/default.html`, which downloads compiled CSS (from `assets/css/styles.scss`), loads jQuery 3.6.0 slim, and executes `assets/js/main.js`. Once `$(document).ready` fires, `assets/js/main.js` attaches a click listener to `.navbar-burger`.

```text
[Build Time]
Gemfile + _config.yml
  -> Load plugins (jekyll-feed, jekyll-seo-tag, _plugins/render_*.rb)
  -> Ingest _data/nav.yml, _data/docs_nav.yml, pages, posts, docs, staff
  -> Apply _config.yml front-matter defaults (docs->doc, posts->post, *->default)
  -> Convert Markdown via kramdown-parser-gfm + render Liquid tags
  -> Wrap content: child layout -> _layouts/default.html -> _includes/header.html -> _includes/nav.html
  -> Compile assets/css/styles.scss (_sass/colors.scss, _sass/main.scss) + copy assets/js/main.js
  -> Emit static HTML, CSS, JS, and Atom XML feed

[Browser Runtime]
GET static HTML -> Load styles.css (imports Bulma 0.9.4 + custom rules)
  -> Render #page-header > nav.navbar
  -> Load jQuery 3.6.0 slim -> Execute assets/js/main.js
  -> Click .navbar-burger -> Toggle .is-active on .navbar-burger and .navbar-menu
```

## 5. Core Data Models, Schemas, and State

Because the site is statically generated, state consists of build-time configuration records, YAML navigation data, Markdown front-matter entities, CSS design tokens, and ephemeral client DOM classes.

### 5.1 Site Configuration and Front-Matter Defaults (`_config.yml`)

```yaml
# Core _config.yml schema
title: string                    # "Atom Community"
email: string                    # "your-email@example.com"
description: string              # Folded summary used by SEO and feed plugins
baseurl: string                  # "" (empty subpath)
url: string                      # "https://kaosine.github.io/ac-website"
twitter_username: string         # "atom-community"
github_username: string          # "atom-community"
markdown: "kramdown"
plugins: [ "jekyll-feed" ]
collections:
  docs:  { output: true }
  staff: { output: true }
defaults:
  - { scope: { path: "", type: "docs"  }, values: { layout: "doc"     } }
  - { scope: { path: "", type: "posts" }, values: { layout: "post"    } }
  - { scope: { path: ""                }, values: { layout: "default" } }
```

**Scope invariant**: Jekyll evaluates `defaults` in specificity order so `docs` documents inherit `_layouts/doc.html` and `posts` inherit `_layouts/post.html`, while all other pages fall back to `_layouts/default.html` unless overridden in front matter (for example, `_docs/index.html` overrides `layout: docs`).

### 5.2 Navigation Data Schemas (`_data/nav.yml`, `_data/docs_nav.yml`)

```yaml
# _data/nav.yml — Array<NavItem>, consumed by _includes/nav.html (site.data.nav)
- name: string                   # Display label: Home | About | Updates | Documentation
  link: string                   # Root-relative URL matched against page.url

# _data/docs_nav.yml — Array<DocNavGroup>, prepared for docs sidebar (site.data.docs_nav)
- title: string                  # Chapter heading, e.g. "Getting Started"
  docs:
    - link: string               # Root-relative permalink for each ordered chapter page
```

### 5.3 Content Entities and Front-Matter Contracts

| Entity | Backing Collection or Files | Required or Consumed Fields | Layout Template | Structural Invariants |
| --- | --- | --- | --- | --- |
| `Page` | `index.md`, `about.md`, `blog.md`, `404.html` | `title`, `layout`, optional `permalink` | `_layouts/default.html`, `_layouts/home.html`, `_layouts/blog.html` | `page.title` combines with `site.title` in `<title>` |
| `Post` | `_posts/2018-08-20-bananas.md`, `_posts/2022-06-16-welcome-to-jekyll.markdown` | `title`, `date`, `author`, `excerpt`, `url` | `_layouts/post.html` | Filename follows `YEAR-MONTH-DAY-title` convention; rendered in `_layouts/blog.html` via `site.posts` |
| `DocsIndex` | `_docs/index.html` | `title` (`Atom`), `layout` (`docs`), `permalink` | `_layouts/docs.html` | Serves as docs collection landing page |
| `DocPage` | 97 chapter Markdown files + `_docs/404.md` | `title`, optional `layout`, optional `permalink` | `_layouts/doc.html` (default) | Chapters contain one `index.md` and one or more section `.md` files |
| `StaticDocShell` | `_docs/search.html` | None (lacks YAML front matter) | None (copied verbatim) | Exposes `.search-container`, `.search-spinner`, `.search-header`, `.search-results`, `.search-more-button` |
| `StaffMember` | `_staff/jill.md`, `_staff/ted.md` | Collection document fields | `_layouts/default.html` (default) | Published as standalone pages because `collections.staff.output` is `true` |

### 5.4 Theme Tokens, `<type-doc>` Markup Model, and Client DOM State

- **Active Sass tokens (`_sass/colors.scss`)**: `$pg-background: #584b4f`, `$link-color: #efeae1`, `$active-color: #81c08b`, and `$note-bg: rgb(255, 203, 17)`.
- **Auxiliary light and dark CSS custom properties (`assets/_assets/variables.css`)**: Root `html` defines light palette tokens (`--primary-color: #725750`, `--page-background: white`, `--text-color: black`, `--markdown-link-color: #fb7881`, `--markdown-blockquote-color: #c9e3ff`, among 15 custom properties); `html.dark` overrides primary hues (`#e63946`), `--page-background: #333`, `--footer-background: #4f4f4f`, `--text-color: white`, `--markdown-octicon-link: white`, and `--markdown-syntax-background-color: #a0a0a0`.
- **API web component contract (`assets/_assets/type-doc.css`, `assets/_assets/api.css`)**: `<type-doc>` elements carry a `kind` attribute (`property`, `function`, `method`, `return`, or suffix `parameter`), optional `data-inherited-from` attribute, and slotted children (`slot="name"`, `slot="attribute"`, `slot="type"`). `body[layout='layout-api'] #sidebar` toggles sidebar display to `block`.
- **Client UI state (`assets/js/main.js`)**: A single synchronized boolean state represented by presence of `.is-active` on both `.navbar-burger` and `.navbar-menu`. Initial state is inactive (`aria-expanded="false"` in `_includes/nav.html`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### 6.1 CLI Commands

| Command | Input Files | Output Behavior | Exit Codes |
| --- | --- | --- | --- |
| `bundle install` | `Gemfile` | Resolves and installs `github-pages`, `jekyll-feed`, `kramdown-parser-gfm`, and OS-conditional gems from RubyGems | `0` on success; non-zero on gem resolution or network failure |
| `bundle update github-pages` | `Gemfile` | Upgrades `github-pages` and pinned transitive Jekyll stack | `0` on success; non-zero on conflict |
| `bundle exec jekyll build` | `_config.yml`, layouts, includes, plugins, assets, collections | Compiles static site files, CSS, and Atom feed | `0` on success; non-zero on YAML, Liquid, Sass, or Ruby plugin exception |
| `bundle exec jekyll serve` | Same as `build` | Builds site, starts local HTTP preview server (`http://localhost:4000`), watches non-config files for rebuild | `0` on clean SIGINT shutdown; non-zero on port bind or build error |

### 6.2 Generated Static HTTP Routes

All routes serve static `GET` responses (`200 OK` for matched artifacts, `404 Not Found` via `404.html`). Below, production example URLs use `url` from `_config.yml` (`https://kaosine.github.io/ac-website`), while local preview runs at `http://localhost:4000`.

| Method and Example URL | Backing Source File | Layout or Format | Notes |
| --- | --- | --- | --- |
| `GET https://kaosine.github.io/ac-website/` | `index.md` | `_layouts/home.html` or `default` | Linked as `Home` in `_data/nav.yml` |
| `GET https://kaosine.github.io/ac-website/about/` | `about.md` | `_layouts/default.html` | Linked as `About` in `_data/nav.yml` |
| `GET https://kaosine.github.io/ac-website/updates/` | `blog.md` | `_layouts/blog.html` | Linked as `Updates` in `_data/nav.yml`; requires `blog.md` permalink alignment |
| `GET https://kaosine.github.io/ac-website/docs/` | `_docs/index.html` | `_layouts/docs.html` | Explicit `permalink` in front matter; linked in `_data/nav.yml` and `_data/docs_nav.yml` |
| `GET https://kaosine.github.io/ac-website/docs/getting-started/` | `_docs/getting-started/index.md` | `_layouts/doc.html` | Listed in `_data/docs_nav.yml` along with `why-atom`, `installing-atom`, `atom-basics`, and `summary` URLs |
| `GET https://kaosine.github.io/ac-website/docs/getting-started/why-atom/` | `_docs/getting-started/sections/why-atom.md` | `_layouts/doc.html` | Representative section route across all 10 chapters (87 section files total) |
| `GET https://kaosine.github.io/ac-website/docs/search.html` | `_docs/search.html` | Raw HTML fragment | Copied directly without layout because front matter is absent |
| `GET https://kaosine.github.io/ac-website/feed.xml` | `jekyll-feed` plugin | Atom XML (`application/atom+xml`) | Auto-generated from `site.posts` |
| `GET https://kaosine.github.io/ac-website/assets/css/styles.css` | `assets/css/styles.scss` | Compiled CSS | Referenced via Jekyll `absolute_url` filter in `_layouts/default.html` |
| `GET http://localhost:4000/assets/js/main.js` | `assets/js/main.js` | JavaScript | Referenced via root-relative `<script>` tag in `_layouts/default.html` |
| `GET https://kaosine.github.io/ac-website/404.html` | `404.html` | `_layouts/default.html` | Fallback error document (`HTTP 404`) |

Additional collection routes emit one static HTML page per post (`_posts/2018-08-20-bananas.md`, `_posts/2022-06-16-welcome-to-jekyll.markdown`), staff profile (`_staff/jill.md`, `_staff/ted.md`), docs 404 (`_docs/404.md`), and all remaining chapter index and section files listed in Section 3.

### 6.3 Liquid Plugin and External CDN Contracts

- **Custom Liquid Block Classes**: `Jekyll.RenderNoteTag` (`_plugins/render_note.rb`), `Jekyll.RenderTipTag` (`_plugins/render_tip.rb`), and `Jekyll.RenderWarningTag` (`_plugins/render_warning.rb`) accept Liquid block contents via `render(context)` and emit `<p class="note">...</p>`, `<p class="tip">...</p>`, and `<p class="warning">...</p>`.
- **SEO Tag Contract**: `_layouts/default.html` invokes `{% seo %}` inside `<head>`, delegating Open Graph, canonical URL, title, and description meta tags to `jekyll-seo-tag` provided by `github-pages`.
- **External Browser Requests**: Clients fetch Bulma CSS 0.9.4 from jsDelivr CDN (via CSS `@import` in `assets/css/styles.scss`), `https://code.jquery.com/jquery-3.6.0.slim.js`, and on IE `< 9` `https://cdnjs.cloudflare.com/ajax/libs/html5shiv/3.7.3/html5shiv.min.js`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Layout Inheritance and Rendering Pipeline

Every content page with YAML front matter resolves its layout via `_config.yml` defaults (unless explicitly overridden) and recursively renders up to `_layouts/default.html`:

```text
function render_document(doc, site):
  layout_name = doc.front_matter.layout ?? match_default_scope(doc, site.config.defaults)
  html = convert_markdown_if_md(render_liquid(doc.body, site, doc))
  while layout_name != null:
    layout = load_layout(layout_name)
    html = render_liquid(layout.body, site, doc, content=html)
    layout_name = layout.front_matter.layout
  return html
```

Concrete wrapper behaviors:
- `_layouts/home.html` wraps `{{ content }}` inside Bulma's `<div class="section"><div class="tile is-ancestor"><div class="tile is-4">...</div></div></div>`.
- `_layouts/blog.html` overrides page title to `Blog`, renders `<h1>Latest Posts</h1>`, and iterates `site.posts` in reverse chronological order, outputting `<h2><a href="{{ post.url }}">{{ post.title }}</a></h2>` plus `{{ post.excerpt }}`.
- `_layouts/post.html` wraps content in `<div class="section">` preceded by `<h1>{{ page.title }}</h1>` and `<p>{{ page.date | date_to_string }} - {{ page.author }}</p>`.
- `_layouts/doc.html` and `_layouts/docs.html` each wrap content in `<div class="section">{{ content }}</div>`, keeping the docs root layout independently extensible from article pages.
- `_layouts/default.html` renders the HTML5 boilerplate, `<title>{{ page.title }} | {{ site.title }}</title>`, IE `< 9` html5shiv comment, `{% seo %}`, stylesheet `<link>`, `{% include header.html %}`, `{{ content }}`, jQuery 3.6.0 slim, and `assets/js/main.js`.

### 7.2 Data-Driven Navigation and Active Route Matching

`_includes/header.html` emits `<header id="page-header">` and includes `_includes/nav.html`. Inside `<nav class="navbar">`:
1. `.navbar-brand` displays `<h1><a href="#" class="navbar-item">{{ site.title }} </a></h1>` and a 3-span `<a role="button" class="navbar-burger" aria-label="menu" aria-expanded="false" data-target="navbarBasicExample">`.
2. `.navbar-menu > .navbar-end` iterates every entry `item` in `site.data.nav` (`_data/nav.yml`) and emits a `.navbar-item` anchor whose `href` is `item.link` and text is `item.name`.
3. Active-state detection performs exact string equality: if `page.url == item.link`, the anchor receives `class="current"`; otherwise `class=""`.

### 7.3 Client-Side Navbar Toggle Control Flow (`assets/js/main.js`)

On DOM ready, `assets/js/main.js` binds a click event listener to `.navbar-burger`:

```javascript
$(document).ready(function() {
  $(".navbar-burger").click(function() {
    $(".navbar-burger").toggleClass("is-active");
    $(".navbar-menu").toggleClass("is-active");
  });
});
```

When toggled active on narrow viewports, Bulma expands `.navbar-menu.is-active`, and `_sass/colors.scss` applies `background: #584b4f` to both `header#page-header nav.navbar` and `header#page-header nav .navbar-menu.is-active`, keeping all header descendant anchor elements styled with `#efeae1`.

### 7.4 Custom Liquid Callout Block Tags

`_plugins/render_note.rb`, `_plugins/render_tip.rb`, and `_plugins/render_warning.rb` implement identical `Liquid::Block` patterns for CSS classes `note`, `tip`, and `warning`:

```ruby
module Jekyll
  class RenderNoteTag < Liquid::Block   # Same pattern for RenderTipTag, RenderWarningTag
    def render(context)
      text = super
      "<p class=\"note\">{text}</p>"    # Observed literal bug; intended Ruby interpolation is "#{text}"
    end
  end
end
```

**Behavioral contract and observed defect**: Each `render(context)` method evaluates `text = super` to capture the block's rendered inner Liquid content, but omits the `#` prefix before `{text}` inside the double-quoted Ruby string literal. Consequently, the literal repository code returns `<p class="note">{text}</p>` (and likewise `tip` and `warning`) rather than interpolating `text`. Reimplementations targeting production correctness must replace `{text}` with `#{text}` and ensure `Liquid::Template.register_tag` binds each class (`Jekyll::RenderNoteTag`, `Jekyll::RenderTipTag`, `Jekyll::RenderWarningTag`) to its Liquid tag name.

### 7.5 Stylesheet Cascade and Auxiliary API Documentation Rules

1. **Compiled cascade (`assets/css/styles.scss`)**: Imports Bulma 0.9.4 first, then `_sass/colors.scss` (overriding navbar background, header link color, and `.note` background `rgb(255, 203, 17)`), then `_sass/main.scss` (currently comment-only, reserved for forwarding component partial stylesheets).
2. **Auxiliary API and theme styling (`assets/_assets/api.css`, `assets/_assets/type-doc.css`, `assets/_assets/variables.css`)**:
   - `#content-top` uses flexbox (`align-items: center`), pushes non-title items right via `.title { margin-inline-end: auto }`, and sizes non-anchor SVG links using `width: var(--header-link-size, 36px)`.
   - `<type-doc>` components place all direct children across two grid columns (`grid-column: span 2`), while `name` and `attribute` slots on `property`, `function`, and `method` kinds occupy column 1 and row 1 using the `Recursive, monospace` variable font (`MONO`, `CASL`, `wght`, `slnt`, `CRSV` variation axes).
   - Non-inherited `<type-doc>` elements inject italic `11px` `'type: '` prefixes via `[slot="type"]::before`, and attributes inject `'attr: '` via `[slot="attribute"]::before`. Table headers inside `method`, `*parameter`, and `return` kinds are visually hidden while preserved for assistive tech via `position: absolute; clip: rect(1px, 1px, 1px, 1px)`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### 8.1 Configuration Matrix

| File | Setting or Rule | Observed Value | Operational Effect |
| --- | --- | --- | --- |
| `_config.yml` | `url`, `baseurl` | `https://kaosine.github.io/ac-website`, `""` | Controls `absolute_url` and feed links; requires server restart on change |
| `_config.yml` | `markdown` | `kramdown` | Uses `kramdown-parser-gfm` for Markdown compilation |
| `_config.yml` | `collections` | `docs`, `staff` (`output: true`) | Emits individual HTML pages for both collections |
| `_config.yml` | `plugins` | `jekyll-feed` | Activates Atom XML feed generation alongside `github-pages` defaults |
| `Gemfile` | `install_if` platform blocks | `mingw`, `mswin`, `java`, `Gem.win_platform?` | Conditionally installs `tzinfo`, `tzinfo-data`, and `wdm` |
| `.github/dependabot.yml` | `package-ecosystem`, `schedule` | `github-actions`, `daily` | Automates daily GitHub Actions manifest updates |
| `renovate.json` | `extends` | `config:base` | Enables default Renovate dependency PR configuration |
| `.replit` | Workspace config | Tracked in repo root | Supports hosted Replit development runs |

### 8.2 Error Handling, Known Defects, and Edge Cases

- **404 Error Handling**: `404.html` renders a centered `600px` inline-styled `404` page inside `_layouts/default.html`. `_docs/404.md` provides a separate docs-scoped Markdown 404 document.
- **Callout Plugin Interpolation Defect**: `Jekyll.RenderNoteTag.render`, `Jekyll.RenderTipTag.render`, and `Jekyll.RenderWarningTag.render` omit `#` in `"{text}"`, dropping inner block text unless fixed to `"#{text}"`.
- **GitHub Pages Safe Mode Restriction**: Native GitHub Pages builds execute Jekyll in `--safe` mode, disabling custom Ruby files (`_plugins/render_note.rb`, `_plugins/render_tip.rb`, `_plugins/render_warning.rb`). Supporting custom plugins on GitHub Pages requires either building in a custom CI pipeline and deploying static artifacts or converting the three callouts into Liquid include partials.
- **Subpath URL Resolution Mismatch**: Because `_config.yml` appends the repository subpath to `url` (`https://kaosine.github.io/ac-website`) while leaving `baseurl: ""`, `absolute_url` in `_layouts/default.html` targets `https://kaosine.github.io/ac-website/assets/css/styles.css`, whereas root-relative references in `_data/nav.yml`, `_data/docs_nav.yml`, `_docs/index.html`, and `_layouts/default.html` (`assets/js/main.js`) resolve against the bare origin (`https://kaosine.github.io`) unless `baseurl` is set to the subpath and templates use `relative_url`.
- **Navigation and Partial Drift**:
  - `_data/nav.yml` links `Updates` to the `updates` path, which requires `blog.md` to configure a matching `permalink` (or updating `_data/nav.yml`).
  - `_data/docs_nav.yml` currently defines only the `Getting Started` chapter and has no active sidebar include consuming `site.data.docs_nav`.
  - `_includes/README.md` describes planned reusable partials (head, footer, sidebar), whereas only `_includes/header.html` and `_includes/nav.html` exist.
  - `_docs/index.html` and `_docs/search.html` retain commented-out Nanoc ERB helper calls from the upstream Atom Flight Manual migration; `_docs/search.html` lacks YAML front matter and has no client-side search script or index backing `.search-results`.
- **CSS and Accessibility Edge Cases**:
  - `assets/_assets/type-doc.css` declares `@media (max-width: 1200)` without a `px` unit, causing compliant browsers to ignore the responsive overflow rule; it should be `@media (max-width: 1200px)`.
  - `_sass/colors.scss` defines `$active-color: #81c08b` without a `.current` selector rule, and omits `.tip` and `.warning` styles matching `RenderTipTag` and `RenderWarningTag`.
  - `assets/js/main.js` toggles `.is-active` without synchronizing `aria-expanded` on `.navbar-burger`, and `_includes/nav.html` points the brand anchor to `#` rather than the site root.
  - `assets/_assets/api.css`, `assets/_assets/type-doc.css`, and `assets/_assets/variables.css` are not yet linked in `_layouts/default.html` or imported by `assets/css/styles.scss`.
- **Config Reload Caveat**: `_config.yml` is read once at startup; edits require restarting `bundle exec jekyll serve`.

### 8.3 Deployment

Standard deployment targets GitHub Pages (`https://kaosine.github.io/ac-website`) using `github-pages` from `Gemfile`. For production parity with custom callout tags, build statically with `bundle exec jekyll build` inside CI (bypassing GitHub Pages safe-mode plugin restrictions) and publish the compiled static HTML, CSS, JS, and XML output.

## 9. Build, Run, Test, and Reimplementation Guide

### 9.1 Build, Run, and Verification Commands

No automated unit or integration test suite is included in the repository; verification relies on clean Jekyll builds and manual HTTP and DOM checks.

```bash
# Install Ruby dependencies (Ruby 2.5+ and Bundler)
bundle install

# Build static site for production verification
bundle exec jekyll build

# Serve locally with live reload (restart after editing _config.yml)
bundle exec jekyll serve
```

Manual verification checklist against `http://localhost:4000`:
1. Confirm `200 OK` for home, about, updates (or blog), docs landing, sample chapter articles (`getting-started`, `using-atom`, `hacking-atom`, `behind-atom`, `faq`), staff pages, compiled CSS, `assets/js/main.js`, and Atom feed XML.
2. Confirm `404.html` renders inside `_layouts/default.html` with centered `404` heading.
3. Resize viewport to mobile width, click `.navbar-burger`, and verify `.is-active` toggles on both `.navbar-burger` and `.navbar-menu` with `#584b4f` background.
4. Verify custom callout blocks render expected `<p class="note">`, `<p class="tip">`, and `<p class="warning">` elements after correcting Ruby string interpolation.

### 9.2 Ordered Reimplementation Steps

1. **Initialize Ruby and Jekyll manifest**: Create `Gemfile` (`github-pages`, `jekyll-feed ~> 0.6`, `kramdown-parser-gfm`, Windows and JVM `tzinfo`, `tzinfo-data`, `wdm`) and `_config.yml` (metadata, `kramdown`, `jekyll-feed`, `docs` and `staff` output collections, and scoped layout defaults).
2. **Create navigation data files**: Author `_data/nav.yml` (4 top-level links) and `_data/docs_nav.yml` (expandable chapter link groups starting with `Getting Started`).
3. **Implement layout hierarchy and includes**: Build `_layouts/default.html` (HTML5 head, `{% seo %}`, stylesheet link, header include, jQuery 3.6.0 slim, `assets/js/main.js`), child layouts (`_layouts/home.html`, `_layouts/blog.html`, `_layouts/post.html`, `_layouts/doc.html`, `_layouts/docs.html`), and partials (`_includes/header.html`, `_includes/nav.html`).
4. **Implement styling and browser interaction**: Create `assets/css/styles.scss` importing Bulma 0.9.4, `_sass/colors.scss`, and `_sass/main.scss`; create `assets/js/main.js` for navbar toggling; add `assets/_assets/variables.css`, `assets/_assets/api.css`, and `assets/_assets/type-doc.css` (fixing `@media (max-width: 1200px)` if wiring API docs).
5. **Implement callout plugins**: Create `_plugins/render_note.rb`, `_plugins/render_tip.rb`, and `_plugins/render_warning.rb` defining `Jekyll.RenderNoteTag`, `Jekyll.RenderTipTag`, and `Jekyll.RenderWarningTag` (deciding whether to preserve literal `{text}` parity or fix to `#{text}` with tag registration, and adding `.tip` and `.warning` styles).
6. **Populate root pages and collections**: Add `index.md`, `about.md`, `blog.md`, `404.html`, blog posts, staff profiles, `_docs/index.html`, `_docs/search.html`, `_docs/404.md`, and the 10 documentation chapters (97 Markdown files).
7. **Configure repository automation and verify**: Add `.github/dependabot.yml`, `renovate.json`, `.replit`, `.gitignore`, and `LICENSE`; run `bundle exec jekyll build` and verify all routes, feeds, and responsive behaviors.

### Grounded Source Provenance

- **Inspected configuration, manifest, and repository files**: `Gemfile`, `_config.yml`, `_data/nav.yml`, `_data/docs_nav.yml`, `renovate.json`, `.github/dependabot.yml`, `.replit`, `.gitignore`, `LICENSE`, `README.md`, `_includes/README.md`.
- **Inspected Ruby plugins and extracted symbols**: `_plugins/render_note.rb` (`Jekyll`, `RenderNoteTag`, `Jekyll.RenderNoteTag`, `render`, `Jekyll.RenderNoteTag.render`), `_plugins/render_tip.rb` (`Jekyll`, `RenderTipTag`, `Jekyll.RenderTipTag`, `render`, `Jekyll.RenderTipTag.render`), `_plugins/render_warning.rb` (`Jekyll`, `RenderWarningTag`, `Jekyll.RenderWarningTag`, `render`, `Jekyll.RenderWarningTag.render`).
- **Inspected templates, styles, and scripts**: `_layouts/default.html`, `_layouts/home.html`, `_layouts/blog.html`, `_layouts/post.html`, `_layouts/doc.html`, `_layouts/docs.html`, `_includes/header.html`, `_includes/nav.html`, `404.html`, `_docs/index.html`, `_docs/search.html`, `assets/css/styles.scss`, `_sass/colors.scss`, `_sass/main.scss`, `assets/_assets/api.css`, `assets/_assets/type-doc.css`, `assets/_assets/variables.css`, `assets/js/main.js`.
- **Indexed content paths**: Root pages (`index.md`, `about.md`, `blog.md`), posts (`_posts/2018-08-20-bananas.md`, `_posts/2022-06-16-welcome-to-jekyll.markdown`), staff (`_staff/jill.md`, `_staff/ted.md`), docs error page (`_docs/404.md`), and all 10 documentation chapter indexes plus 87 section Markdown files across `_docs/atom-server-side-apis/index.md`, `_docs/behind-atom/index.md`, `_docs/faq/index.md`, `_docs/getting-started/index.md`, `_docs/hacking-atom/index.md`, `_docs/resources/index.md`, `_docs/shadow-dom/index.md`, `_docs/template-docs/index.md`, `_docs/upgrading-to-1-0-apis/index.md`, and `_docs/using-atom/index.md`.