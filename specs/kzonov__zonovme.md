# kzonov/zonovme — Reimplementation Specification

- **Rank**: 13
- **Repository**: `kzonov/zonovme`
- **URL**: https://github.com/kzonov/zonovme
- **Commit / Snapshot**: `b03996229a5942e3d36a50336f77bc47aee2211c` (`codeload_tarball`, branch `HEAD`)

## 1. Purpose and Scope

`zonovme` is the static personal blog and portfolio website for Kirill Zonov, published at `https://zonov.me` (`README.md`, `_config.yml`) with editorial focus on software engineering, entrepreneurship, and music. The site is built with Jekyll on top of the MIT-licensed `long-haul` minimal typography theme (`package.json`) and deployed continuously to GitHub Pages via GitHub Actions (`.github/workflows/jekyll.yml`).

Core capabilities include static HTML generation from Kramdown Markdown with Rouge syntax highlighting, compressed Sass stylesheet compilation, five-post paginated blog indexes via `jekyll-paginate`, XML sitemap generation via `jekyll-sitemap`, an RSS 2.0 syndication feed with Atom self-discovery (`feed.xml`), dual navigation bars (`navigation` and `extended_navigation`), social links, Google Analytics 4 telemetry (`G-MLP05BFKMB`), a custom HTTP 404 page (`404.html`), a standalone page (`taboo.html`), and 32 archived percent-encoded Cyrillic HTML attachment records (such as `_attachments/%d0%ba%d0%b0%d1%88%d0%b0.html`).

Scope boundaries and non-goals: the site is purely static with no server-side database, authentication, comment storage, or dynamic API runtime. Although this snapshot commits vendored Ruby 2.6.0 and 3.3.0 gem trees (comprising most of the repository's 7,057 files and ~24.2 MB across Ruby, C, and C++), a clean reimplementation resolves gems declaratively from `Gemfile` rather than checking in platform-specific compiled extensions.

## 2. Tech Stack, Runtime, and Dependencies

The production build pipeline executes on `ubuntu-latest` with Ruby `3.3` and Bundler gem caching (`.github/workflows/jekyll.yml`). The repository snapshot also preserves two vendored gem trees: Ruby `2.6.0` (built on macOS `x86_64-darwin18` against Ruby `2.6.3`, `clang`, `clang++`, and OpenSSL `3.2.1` per `_vendor/ruby/2.6.0/gems/eventmachine-1.2.7/ext/Makefile`) and Ruby `3.3.0` (`_vendor/ruby/3.3.0/gems/bundler-2.3.7/lib/bundler/spec_set.rb`). Optional theme asset tooling uses Node.js dev dependencies (`package.json`). License is MIT.

| Package | Ecosystem | Constraint or Vendored Version | Role and Defining Manifest |
| --- | --- | --- | --- |
| `jekyll` | RubyGems | Unpinned | Core static site generator (`Gemfile`) |
| `jekyll-paginate` | RubyGems | Unpinned (`1.1.0` vendored) | Blog index pagination plugin (`Gemfile`, `_config.yml`) |
| `jekyll-sitemap` | RubyGems | Unpinned | XML sitemap plugin (`Gemfile`, `_config.yml`) |
| `support-for` | RubyGems | Unpinned | Ruby version compatibility helper (`Gemfile`) |
| `http_parser` | RubyGems | Unpinned (`0.1.3` vendored) | HTTP parsing gem (`Gemfile`) |
| `webrick` | RubyGems | `~> 1.7` | Local HTTP server required on Ruby 3.x (`Gemfile`) |
| `addressable` | RubyGems (transitive) | `2.8.1` vendored | RFC 3986, RFC 3987, RFC 6570 URI, template, and IDNA engine |
| `colorator` | RubyGems (transitive) | `1.1.0` vendored | ANSI terminal color and cursor control helpers |
| `concurrent-ruby` | RubyGems (transitive) | `1.2.0` vendored | Thread-safe `Agent`, `Atom`, `Async`, and `Array` primitives |
| `kramdown`, `safe_yaml`, `mercenary`, `rb-inotify` | RubyGems (transitive) | `2.4.0`, `1.0.5`, `0.4.0`, `0.10.1` | Markdown parser, safe YAML loader, CLI parser, Linux file watcher |
| `eventmachine`, `em-websocket`, `http_parser.rb`, `bundler` | RubyGems (transitive) | `1.2.7`, `0.5.3`, `0.8.0`, `2.3.7` | Native C++ reactor, WebSocket live reload, HTTP parser, Bundler resolver |
| `gulp`, `gulp-sass`, `gulp-autoprefixer`, `gulp-cssnano`, `browser-sync` | npm (`devDependencies`) | `^4.0.2`, `^5.1.0`, `8.0.0`, `^2.1.2`, `^2.29.1` | Inherited `long-haul` theme SCSS build, CSS minification, and live reload (`package.json`) |

## 3. Architecture, Directory Layout, and Module Structure

The repository separates into two architectural planes: (1) the **Site Authoring and Configuration Plane** at the repository root and attachments archive, which defines site metadata, Liquid templates, static pages, and GitHub Pages deployment, and (2) the **Vendored Runtime Plane**, which snapshots the complete Ruby 2.6.0 and 3.3.0 Bundler dependency graphs used by Jekyll during local and CI builds.

| Inspected Path | Architectural Layer | Responsibility |
| --- | --- | --- |
| `README.md` | Documentation | Single-line Markdown hyperlink to `https://zonov.me/` |
| `_config.yml` | Site configuration | Canonical URL, pagination, permalinks, Kramdown, Rouge, compressed Sass, plugins, navigation, social links, GA4 ID |
| `Gemfile` | Ruby manifest | Declares `jekyll`, `jekyll-paginate`, `jekyll-sitemap`, `support-for`, `http_parser`, and `webrick` from `https://rubygems.org` |
| `package.json` | Frontend manifest | Inherited `long-haul` theme metadata, Gulp 4 SCSS pipeline dev dependencies, and placeholder failing test script |
| `index.html`, `404.html`, `taboo.html` | Root HTML pages | Paginated blog homepage, custom HTTP 404 document, and standalone static page |
| `feed.xml` | Syndication template | Liquid-rendered RSS 2.0 XML feed (`layout: null`) with Atom self-link |
| `.github/workflows/jekyll.yml` | CI and deployment | Two-job GitHub Actions workflow building with Ruby `3.3` and publishing to GitHub Pages |
| `_attachments/%d0%ba%d0%b0%d1%88%d0%b0.html` (and 31 peer HTML files, e.g. `_attachments/%d0%ba%d0%be%d1%82.html`, `_attachments/%d1%81%d0%bd%d0%b8%d0%bc%d0%be%d0%ba-%d1%8d%d0%ba%d1%80%d0%b0%d0%bd%d0%b0-2018-05-23-%d0%b2-13-11-42.html`) | Archived content | WordPress-exported percent-encoded UTF-8 Cyrillic attachment pages retained in source control outside active Jekyll collections |
| `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/uri.rb`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/template.rb`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/idna.rb`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/idna/native.rb`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/idna/pure.rb`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/version.rb` | Vendored URI subsystem | `Addressable.URI` parsing and normalization, RFC 6570 `Addressable.Template` expansion and extraction, native and pure-Ruby `Addressable.IDNA` Punycode conversion |
| `_vendor/ruby/2.6.0/gems/colorator-1.1.0/lib/colorator.rb`, `_vendor/ruby/2.6.0/gems/colorator-1.1.0/colorator.gemspec` | Vendored CLI utility | `Colorator` ANSI escape formatting, cursor jumping, line clearing, and ANSI stripping |
| `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent-ruby.rb`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent.rb`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent/agent.rb`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent/atom.rb`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent/async.rb`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent/array.rb` | Vendored concurrency subsystem | `Concurrent.Agent`, `Concurrent.Atom`, `Concurrent.Async`, and engine-specific `Concurrent.Array` primitives |
| `_vendor/ruby/2.6.0/gems/eventmachine-1.2.7/ext/Makefile`, `_vendor/ruby/2.6.0/gems/em-websocket-0.5.3/Gemfile`, `_vendor/ruby/3.3.0/gems/bundler-2.3.7/lib/bundler/spec_set.rb`, `_vendor/ruby/3.3.0/gems/bundler-2.3.7/lib/bundler/resolver/spec_group.rb` | Vendored build and networking | Native C++ EventMachine Makefile, WebSocket gem manifest, and Ruby 3.3.0 Bundler dependency spec resolution |

## 4. Entry Points and Execution Flow

The repository contains no custom Ruby executable scripts; instead, execution enters through declarative tooling manifests (`Gemfile`, `package.json`, `_config.yml`) and the GitHub Actions pipeline (`.github/workflows/jekyll.yml`).

1. **Production CI Pipeline (`.github/workflows/jekyll.yml`)**:
   - Triggered automatically on Git `push` to branch `master` or manually via `workflow_dispatch`.
   - Enforces single-flight deployment under concurrency group `pages` with `cancel-in-progress: false`.
   - `build` job (`ubuntu-latest`): runs GitHub Actions checkout (v4), Ruby `setup-ruby` (v1) with `ruby-version: '3.3'`, `bundler-cache: true`, and `cache-version: 0`, runs `configure-pages` (v4) to compute `base_path`, executes `bundle exec jekyll build --baseurl "${{ steps.pages.outputs.base_path }}"` with `JEKYLL_ENV=production`, and uploads Jekyll's generated static site output via `upload-pages-artifact` (v3).
   - `deploy` job (`needs: build`): publishes the uploaded artifact to the `github-pages` environment via `deploy-pages` (v4) and exposes `steps.deployment.outputs.page_url`.
2. **Jekyll Static Site Build Flow (`Gemfile`, `_config.yml`)**:
   - Bundler loads dependencies from `Gemfile`; Jekyll reads `_config.yml` through `safe_yaml` and activates `jekyll-paginate` and `jekyll-sitemap`.
   - Jekyll renders Markdown posts with Kramdown and Rouge, compresses Sass stylesheets, slices posts into 5-post pages, evaluates Liquid in `index.html`, `404.html`, `taboo.html`, and `feed.xml`, and writes static output alongside the generated sitemap.
3. **Local Development and Theme Asset Flow (`Gemfile`, `package.json`)**:
   - `bundle exec jekyll serve` runs the build loop and serves static output locally via `webrick` (`~> 1.7`) on `http://localhost:4000`, watching filesystem changes (`rb-inotify` on Linux) and supporting WebSocket live reload (`eventmachine`, `em-websocket`).
   - Inherited `long-haul` theme tooling (`package.json`) compiles SCSS via Gulp 4 (`gulp-sass`, `gulp-autoprefixer`, `gulp-cssnano`) and synchronizes browsers via `browser-sync`.
4. **Vendored Library Bootstrap**:
   - `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/idna.rb` loads the native `IDN` wrapper (`native.rb`) or pure-Ruby fallback (`pure.rb`); `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent-ruby.rb` delegates to `concurrent.rb` to initialize configuration, atomics, and executors.

```text
Git push (master) or workflow_dispatch [.github/workflows/jekyll.yml]
  -> build job: checkout -> setup-ruby 3.3 + bundle install -> configure-pages
  -> JEKYLL_ENV=production bundle exec jekyll build --baseurl <base_path>
       -> load _config.yml -> activate jekyll-paginate + jekyll-sitemap
       -> Kramdown + Rouge + compressed Sass + Liquid (index.html, 404.html, taboo.html, feed.xml)
  -> upload-pages-artifact -> deploy job (github-pages environment) -> https://zonov.me
```

## 5. Core Data Models, Schemas, and State

### Site Configuration Schema (`_config.yml`)

```yaml
# Typed contract grounded in _config.yml
title: "Kirill Zonov"                                  # String (required)
description: "Software engineering, Entrepreneurship, Music" # String
url: "https://zonov.me"                                # Absolute origin URL
baseurl: null                                          # Optional subpath prefix
paginate: 5                                            # Positive integer posts per page
paginate_path: String  # relative path -> https://zonov.me/blog/page:num/
permalink: String      # relative path -> https://zonov.me/blog/:title/
sass: { style: "compressed" }                          # CSS compression mode
markdown: "kramdown"                                   # Markdown engine
highlighter: "rouge"                                   # Syntax highlighter
plugins: ["jekyll-paginate", "jekyll-sitemap"]         # Enabled Jekyll plugins
navigation: [{ title: String, url: String }]           # 4 top-level nav items
extended_navigation: [{ title: String, url: String }]  # 5 nav items (adds Speaking engagements)
social: { github: "kzonov", email: "zonov@duck.com", linkedin: "kzonov" }
google_analytics: "G-MLP05BFKMB"                       # GA4 measurement ID
```

**Configuration Invariants**:
- `extended_navigation` is an ordered superset of `navigation` inserting `{ title: "Speaking engagements" }` (pointing to `https://zonov.me/speaking/`) at index 3 between `Projects` and `Contact`.
- The `Home` navigation entry targets `https://zonov.me/index` without a trailing slash, whereas `About`, `Projects`, `Speaking engagements`, and `Contact` include trailing slashes.
- The `header: large` option is commented out and inactive by default.

### Blog Post and RSS 2.0 Feed Schema (`feed.xml`)

Jekyll post objects consumed by `feed.xml` expose `title: String`, `content: String` (rendered HTML), `excerpt: String | nil`, `date: Time` (serialized via `date_to_rfc822`), `url: String` (joined onto `site.url`), `link: String | nil` (external link-post indicator), `tags: String[]`, and `categories: String[]`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom">
  <channel>
    <title>{{ site.title | xml_escape }}</title>
    <description>{{ site.description | xml_escape }}</description>
    <link>https://zonov.me/</link>
    <!-- atom:link rel="self" href="https://zonov.me/feed.xml" (RSS XML media type) -->
    <pubDate>{{ site.time | date_to_rfc822 }}</pubDate>
    <lastBuildDate>{{ site.time | date_to_rfc822 }}</lastBuildDate>
    <generator>Jekyll v{{ jekyll.version }}</generator>
    <!-- Up to 10 most recent posts from site.posts, skipping items where post.link is truthy -->
    <item>
      <title>{{ post.title | xml_escape }}</title>
      <description>{{ post.content | xml_escape }}</description>
      <description>{{ post.excerpt or post.content | xml_escape }}</description>
      <pubDate>{{ post.date | date_to_rfc822 }}</pubDate>
      <link>{{ site.url }}{{ post.url }}</link>
      <guid isPermaLink="true">{{ site.url }}{{ post.url }}</guid>
      <category>{{ tag_or_category | xml_escape }}</category>
    </item>
  </channel>
</rss>
```

### Archived Attachment Records and Vendored Runtime State Models

- **Archived Attachments**: 32 HTML files under percent-encoded lowercase UTF-8 Cyrillic slugs (4 topical files such as `_attachments/%d0%ba%d0%b0%d1%88%d0%b0.html`, `_attachments/%d0%ba%d0%b0%d1%88%d0%b01.html`, `_attachments/%d0%ba%d0%be%d1%82.html`, `_attachments/%d0%bb%d0%b0%d0%b9%d0%bc.html`, and 28 timestamped screenshot archives from 2014–2018 such as `_attachments/%d1%81%d0%bd%d0%b8%d0%bc%d0%be%d0%ba-%d1%8d%d0%ba%d1%80%d0%b0%d0%bd%d0%b0-2016-04-04-%d0%b2-21-44-17.html` and `_attachments/%d1%81%d0%bd%d0%b8%d0%bc%d0%be%d0%ba_%d0%b2%d1%81%d0%b5%d0%b3%d0%be_%d1%8d%d0%ba%d1%80%d0%b0%d0%bd%d0%b0_03_08_14__13_00.html`). Because `_config.yml` declares no `collections` entry for attachments, Jekyll excludes them from public site output while retaining them in source control.
- **Vendored Library State Objects**:

| Symbol | Defining File | Core State and Invariants |
| --- | --- | --- |
| `Addressable.URI` | `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/uri.rb` | Stores `scheme`, `user`, `password`, `host`, `port`, `path`, `query`, `fragment`, `@validation_deferred`, and memoized `@normalized_query`; supports `freeze`. |
| `Addressable.Template` and `Addressable.Template.MatchData` | `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/template.rb` | Holds immutable RFC 6570 `pattern`, compiled `to_regexp`, `named_captures`, and matched `(uri, template, mapping)` triples. |
| `Concurrent.Agent` | `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent/agent.rb` | Lockable object storing `@current` and `@error` in `AtomicReference`, `@validator`, `@error_handler`, and `@error_mode` (`:continue` or `:fail`). |
| `Concurrent.Atom` | `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent/atom.rb` | Synchronous atomic reference with optional validation proc and observer notifications. |
| `Concurrent.Async.AsyncDelegator` | `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent/async.rb` | Synchronized FIFO `@queue` of `(ivar, method, args, block)` calls dispatched sequentially to `@delegate`. |

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

### Public HTTP Routes and Static Endpoints

| Method and Full URL | Source or Plugin | Format | Behavior and HTTP Status |
| --- | --- | --- | --- |
| `GET https://zonov.me/` and `GET https://zonov.me/index` | `index.html`, `_config.yml` | HTML | Page 1 of paginated blog index (up to 5 newest posts); `200 OK` |
| `GET https://zonov.me/blog/page:num/` | `jekyll-paginate` (`paginate: 5`) | HTML | Subsequent blog pagination pages (`num >= 2`); `200 OK` |
| `GET https://zonov.me/blog/:title/` | Jekyll permalink (`_config.yml`) | HTML | Rendered Kramdown post with Rouge syntax highlighting; `200 OK` |
| `GET https://zonov.me/about/`, `GET https://zonov.me/projects/`, `GET https://zonov.me/speaking/`, `GET https://zonov.me/contact/` | `_config.yml` (`navigation`, `extended_navigation`) | HTML | Static biography, projects, speaking engagements, and contact pages; `200 OK` |
| `GET https://zonov.me/taboo.html` | `taboo.html` | HTML | Standalone static HTML document; `200 OK` |
| `GET https://zonov.me/feed.xml` | `feed.xml` | RSS 2.0 XML | Syndication feed of up to 10 recent non-link posts; `200 OK` |
| `GET https://zonov.me/sitemap.xml` | `jekyll-sitemap` (`_config.yml`) | Sitemap XML | Search-engine URL manifest; `200 OK` |
| `GET https://zonov.me/404.html` (and unmatched routes) | `404.html` | HTML | Custom Not Found page; `404 Not Found` |

### CLI Commands and Exit Codes

| Command | Source | Behavior | Exit Codes |
| --- | --- | --- | --- |
| `bundle install` | `Gemfile`, `.github/workflows/jekyll.yml` | Resolves and installs Ruby gem dependencies | `0` on success; non-zero on gem resolution or native compilation failure |
| `JEKYLL_ENV=production bundle exec jekyll build --baseurl "<base_path>"` | `.github/workflows/jekyll.yml`, `_config.yml` | Builds production static site into Jekyll's default output folder | `0` on success; non-zero on YAML, Liquid, or Sass error |
| `bundle exec jekyll serve` | `Gemfile` (`webrick ~> 1.7`) | Builds and serves site locally at `http://localhost:4000` | `0` on clean interrupt; non-zero on port bind or build error |
| `npm test` | `package.json` | Prints `Error: no test specified` | Always exits `1` |

### External Protocols and Key Vendored Ruby APIs

- **External Integrations**: Google Analytics 4 (`G-MLP05BFKMB`), outbound profile links (`https://github.com/kzonov`, LinkedIn handle `kzonov`, `mailto:zonov@duck.com`), and GitHub Pages OIDC deployment (`permissions`: `contents: read`, `pages: write`, `id-token: write` in `.github/workflows/jekyll.yml`).
- **Key Vendored Ruby Signatures** (for runtime compatibility when reimplementing or auditing vendored libraries):

| Qualified Symbol | Exact Signature | Contract Summary |
| --- | --- | --- |
| `Addressable.URI.parse` | `def self.parse(uri)` | Returns `nil` for `nil`, duplicates `Addressable.URI`, or parses stringified input per RFC 3986 and RFC 3987 |
| `Addressable.URI.encode_component` | `def self.encode_component(component, character_class=..., upcase_encoded='')` | Percent-encodes URI component outside allowed character class |
| `Addressable.Template.expand` | `def expand(mapping, processor=nil, normalize_values=true)` | Expands RFC 6570 expressions against `mapping` with optional processor and NFKC normalization |
| `Addressable.Template.partial_expand` | `def partial_expand(mapping, processor=nil, normalize_values=true)` | Partially expands supplied variables while preserving unbound template expressions |
| `Addressable.Template.match` | `def match(uri, processor=nil)` | Matches `uri` against compiled template regex, returning `Addressable.Template.MatchData` or `nil` |
| `Addressable.IDNA.to_ascii` | `def self.to_ascii(input)` | Converts internationalized domain labels to ASCII ACE (`xn--` Punycode) |
| `Addressable.IDNA.to_unicode` | `def self.to_unicode(input)` | Decodes ACE labels to UTF-8, never raising on malformed Punycode |
| `Colorator.colorize` | `def colorize(str = "", color)` | Wraps string in `\x1b[#{color}m...\x1b[0m` ANSI sequence |
| `Concurrent.Agent.initialize` | `def initialize(initial, opts = {})` | Creates asynchronous lockable state container with validator and error mode |
| `Concurrent.Atom.swap` | `def swap(*args)` | Synchronously updates value via block and atomic compare-and-set retry loop |
| `Concurrent.Async.AsyncDelegator.perform` | `def perform` | Sequentially executes queued async method invocations and settles ivars |

## 7. Core Behaviors, Algorithms, and Control Flow

### Static Generation and Pagination Rules (`_config.yml`, `Gemfile`)

1. Load `_config.yml` through `safe_yaml` and resolve `url`, `baseurl`, `permalink`, `paginate`, `paginate_path`, `navigation`, `extended_navigation`, `social`, and `google_analytics`.
2. Register plugins `jekyll-paginate` and `jekyll-sitemap`; retain underscore-prefixed unconfigured directories (including the 32 archived `_attachments/%d0%ba%d0%b0%d1%88%d0%b0.html` peers) outside generated output.
3. Convert post Markdown via Kramdown (`2.4.0`), highlight fenced blocks via Rouge, compile Sass with `style: compressed`, and partition reverse-chronological posts into slices of 5 (`paginate: 5`), routing page 1 to `https://zonov.me/` and subsequent pages to `https://zonov.me/blog/page:num/`.

### RSS 2.0 Feed Generation and Parity Quirk (`feed.xml`)

```ruby
# Deterministic pseudocode matching feed.xml Liquid logic
emit_xml_header(version: "1.0", encoding: "UTF-8")
open_rss_channel(
  title: xml_escape(site.title),
  description: xml_escape(site.description),
  link: "#{site.url}/",
  self_href: "#{site.url} + feed.xml", # atom:link rel="self", RSS XML media type
  pub_date: date_to_rfc822(site.time),
  last_build_date: date_to_rfc822(site.time),
  generator: "Jekyll v#{jekyll.version}"
)
site.posts.first(10).each do |post|
  next if post.link  # Link-posts consume slots in first(10) before filtering
  emit_item(
    title: xml_escape(post.title),
    description_1: xml_escape(post.content),                           # Unconditional
    description_2: xml_escape(post.excerpt ? post.excerpt : post.content), # Duplicate tag quirk
    pub_date: date_to_rfc822(post.date),
    link_and_guid: "#{site.url}#{post.url}",
    categories: (post.tags + post.categories).map { |c| xml_escape(c) }
  )
end
```

**Critical Parity Behavior**: `feed.xml` unconditionally emits `<description>{{ post.content | xml_escape }}</description>` and then immediately evaluates `if post.excerpt` to emit a **second** `<description>` element (falling back to `post.content` again when `post.excerpt` is nil). Additionally, `limit: 10` slices `site.posts` prior to the `unless post.link` check, so any link post among the 10 newest reduces the total `<item>` count below 10. A strict-parity reimplementation reproduces both behaviors; a standards-hardened reimplementation collapses `<description>` to a single conditional element.

### Vendored URI, RFC 6570 Template, and IDNA Algorithms

- **URI Validation and Query Normalization (`_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/uri.rb`)**: `validate` returns immediately when `@validation_deferred` is true; otherwise it raises `Addressable.URI.InvalidURIError` if an IP-based scheme lacks both `host` and `path`, or if `port`, `user`, or `password` is present without `host`. `normalized_query(*flags)` memoizes `@normalized_query`, strips literal `&` and `;` from the unescaped query character class, splits the raw query using `split("&", -1)`, and deletes empty or duplicate pairs only when `:compacted` is passed.
- **IDNA Native vs. Pure Pipeline (`native.rb`, `pure.rb`)**: `Addressable.IDNA.to_ascii` in `native.rb` splits hostnames on `.` with `-1`, converts labels of length `1..63` via `IDN::Idna.toASCII` (`ALLOW_UNASSIGNED`), preserves labels `>= 64` verbatim, and maps empty segments to `""`. In `pure.rb`, multibyte UTF-8 labels are downcased (`unicode_downcase`), NFKC-normalized (`unicode_decompose` including Hangul `unicode_decompose_hangul` and recursive `lookup_unicode_compatibility`, canonical sorting via `unicode_sort_canonical`, and Hangul or table composition via `unicode_compose` and `unicode_compose_pair`), and Punycode-encoded (`punycode_encode`, `punycode_adapt`) with `ACE_PREFIX`. `Addressable.IDNA.to_unicode` rescues `Addressable.IDNA.PunycodeBadInput` and returns the raw label unmodified per IDNA never-fails semantics.
- **RFC 6570 Template Expansion (`template.rb`)**: `transform_capture` matches `EXPRESSION` and `VARSPEC`, coerces `Numeric`, `Symbol`, and booleans via `to_s`, applies `:\d+` prefix truncation, permits reserved characters only for `+` and `#` operators, and NFKC-normalizes strings, arrays, and hash entries in `normalize_value`. For `?` form-style query expressions during `partial_expand`, `transform_partial_capture` finds the first variable present and non-nil in `mapping` and rotates it to index 0 so partial query expansion always emits a syntactically valid leading `?key=val` segment.

### Vendored Concurrency and Terminal Styling Primitives

- **Agent State Machine (`agent.rb`)**: `Concurrent.Agent` validates `:error_mode` against `ERROR_MODES`, defaulting to `:continue` when an `:error_handler` is supplied and `:fail` otherwise; `@current` and `@error` reside in lock-free `AtomicReference` cells guarded by optional `@validator`.
- **Atom CAS Loop (`atom.rb`)**: `Concurrent.Atom.swap` requires a block (`ArgumentError` if omitted), repeatedly reads `old_value`, computes `new_value = yield(old_value, *args)`, aborts returning `old_value` when `valid?(new_value)` is false, and commits via `compare_and_set`.
- **Actor Dispatch Loop (`async.rb`)**: `Concurrent.Async.AsyncDelegator.perform` drains synchronized FIFO `@queue` entries `(ivar, method, args, block)` one at a time, setting `ivar.set(result)` on success or `ivar.fail(error)` on exception until the queue empties.
- **ANSI Control (`colorator.rb`)**: `Colorator` provides stateless escape-sequence wrappers (`colorize`, `reset_ansi`, `clear_line`, `clear_screen`, `ansi_jump`) and regex detection or stripping (`has_ansi?`, `strip_ansi`).

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration and Environment Reference

| Parameter or Variable | Location | Configured Value or Default | Runtime Effect |
| --- | --- | --- | --- |
| `JEKYLL_ENV` | `.github/workflows/jekyll.yml` | `production` (CI); unset locally | Enables production-only layout behavior (such as GA4 analytics) |
| `url` | `_config.yml` | `https://zonov.me` | Origin prepended to `feed.xml` links and sitemap URLs |
| `baseurl` | `_config.yml`, `.github/workflows/jekyll.yml` | Empty; CI passes `--baseurl` from `configure-pages` | Optional subpath prefix for GitHub Pages project hosting |
| `paginate`, `paginate_path` | `_config.yml` | `5`, relative path under `https://zonov.me/blog/page:num/` | Controls blog pagination size and archive route structure |
| `google_analytics` | `_config.yml` | `G-MLP05BFKMB` | GA4 measurement identifier |
| `cache-version` | `.github/workflows/jekyll.yml` | `0` | Manual cache-busting integer for Ruby `setup-ruby` Bundler cache |
| `IDNA_MODE`, `COVERAGE`, `NO_PATH`, `CI` | Vendored upstream Gemfiles (`addressable-2.8.1`, `concurrent-ruby-1.2.0`, `colorator-1.1.0`) | Unset | Upstream gem test toggles (`IDNA_MODE=pure` skips native `idn-ruby`) |

### Error Taxonomy and Edge Cases

- **Dependency Pinning Drift**: `Gemfile` leaves `jekyll`, `jekyll-paginate`, `jekyll-sitemap`, `support-for`, and `http_parser` unpinned (only `webrick` is constrained to `~> 1.7`). Re-resolving gems without a lockfile may introduce breaking major upgrades; `webrick` is mandatory on Ruby 3.x because WEBrick was extracted from Ruby's standard library.
- **Cross-Platform Vendored ABI Mismatch**: `_vendor/ruby/2.6.0/gems/eventmachine-1.2.7/ext/Makefile` targets macOS `x86_64-darwin18` with local `asdf` Ruby `2.6.3` and OpenSSL `3.2.1` paths, whereas CI builds on Linux `ubuntu-latest` with Ruby `3.3`. Never reuse macOS compiled `.bundle` artifacts on Linux; always run fresh `bundle install` on the target OS.
- **Feed and Encoding Edge Cases**: `feed.xml` emits duplicate `<description>` elements and lets skipped `post.link` entries consume `limit: 10` capacity. The 32 percent-encoded Cyrillic attachment filenames (e.g., `_attachments/%d0%ba%d0%b0%d1%88%d0%b0.html`) rely on exact lowercase hex sequences on case-sensitive Linux filesystems.
- **Runtime Library Exceptions**: `Addressable.URI.InvalidURIError`, `Addressable.Template.InvalidTemplateValueError`, `Addressable.Template.InvalidTemplateOperatorError`, `Addressable.Template.TemplateOperatorAbortedError`, `Addressable.IDNA.PunycodeBadInput` (caught inside `to_unicode`), `Addressable.IDNA.PunycodeBigOutput`, `Addressable.IDNA.PunycodeOverflow`, `Concurrent.Agent.Error`, and `Concurrent.Agent.ValidationError`.
- **Missing Test Harness**: `npm test` in `package.json` unconditionally fails with exit status `1`.

### Deployment Architecture

Production hosting uses GitHub Pages static CDN backed by `.github/workflows/jekyll.yml`. Concurrency group `pages` with `cancel-in-progress: false` ensures in-flight production publishes finish atomically while coalescing queued builds on `master`. No runtime containers, databases, or secrets beyond `GITHUB_TOKEN` (`contents: read`, `pages: write`, `id-token: write`) are required.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Run, and Verification Commands

```bash
# 1. Install Ruby 3.3 dependencies defined in Gemfile
bundle install

# 2. Build and serve locally at http://localhost:4000 via webrick
bundle exec jekyll serve

# 3. Execute production build matching .github/workflows/jekyll.yml
JEKYLL_ENV=production bundle exec jekyll build --baseurl ""

# 4. Optional theme asset toolchain from package.json
npm install
```

Verification checks after building:
1. Confirm generated HTML outputs exist for `https://zonov.me/`, `https://zonov.me/404.html`, `https://zonov.me/taboo.html`, and paginated archives at `https://zonov.me/blog/page:num/` when more than 5 posts exist.
2. Parse generated `feed.xml` with an XML validator, checking UTF-8 encoding, `https://zonov.me` absolute URLs, RFC 822 dates, `<category>` projection from `post.tags` and `post.categories`, and exclusion of `post.link` items.
3. Verify `https://zonov.me/sitemap.xml` is emitted by `jekyll-sitemap` and that compressed CSS is generated cleanly.

### Ordered Reimplementation Steps

1. Initialize a Ruby `3.3` project with `Gemfile` declaring `jekyll`, `jekyll-paginate`, `jekyll-sitemap`, `support-for`, `http_parser`, and `webrick` (`~> 1.7`); exclude platform-specific vendored gem trees from source control.
2. Author `_config.yml` with exact identity (`Kirill Zonov`, `https://zonov.me`), Kramdown, Rouge, compressed Sass, `paginate: 5`, permalink and pagination paths, `navigation` (4 items), `extended_navigation` (5 items), `social` handles, and `google_analytics: "G-MLP05BFKMB"`.
3. Create `README.md`, `index.html`, `404.html`, `taboo.html`, and the `long-haul`-derived layouts and SCSS stylesheets (optionally wiring Gulp 4 and BrowserSync from `package.json` for local stylesheet iteration).
4. Implement `feed.xml` with `layout: null`, RSS 2.0 channel headers, Atom self-link, `limit: 10` loop, and `unless post.link` filter; explicitly choose strict byte parity (dual `<description>` tags) or strict RSS 2.0 compliance (single `<description>` tag).
5. Preserve the 32 archived percent-encoded Cyrillic attachment HTML files (such as `_attachments/%d0%ba%d0%b0%d1%88%d0%b0.html`) outside configured Jekyll collections if maintaining historical archive parity.
6. Add `.github/workflows/jekyll.yml` targeting `master` and `workflow_dispatch` with Ruby `3.3`, `JEKYLL_ENV=production`, concurrency group `pages` (`cancel-in-progress: false`), and GitHub Pages artifact deployment.

### Grounded Source Provenance

- **Root Site, Configuration, and CI Paths**: `README.md`, `Gemfile`, `package.json`, `_config.yml`, `feed.xml`, `index.html`, `404.html`, `taboo.html`, `.github/workflows/jekyll.yml`.
- **Archived Attachment Paths**: `_attachments/%d0%ba%d0%b0%d1%88%d0%b0.html`, `_attachments/%d0%ba%d0%b0%d1%88%d0%b01.html`, `_attachments/%d0%ba%d0%be%d1%82.html`, `_attachments/%d0%bb%d0%b0%d0%b9%d0%bc.html`, `_attachments/%d1%81%d0%bd%d0%b8%d0%bc%d0%be%d0%ba-%d1%8d%d0%ba%d1%80%d0%b0%d0%bd%d0%b0-2016-04-04-%d0%b2-21-44-17.html`, `_attachments/%d1%81%d0%bd%d0%b8%d0%bc%d0%be%d0%ba-%d1%8d%d0%ba%d1%80%d0%b0%d0%bd%d0%b0-2018-05-23-%d0%b2-13-11-42.html`, `_attachments/%d1%81%d0%bd%d0%b8%d0%bc%d0%be%d0%ba_%d0%b2%d1%81%d0%b5%d0%b3%d0%be_%d1%8d%d0%ba%d1%80%d0%b0%d0%bd%d0%b0_03_08_14__12_08.html`, `_attachments/%d1%81%d0%bd%d0%b8%d0%bc%d0%be%d0%ba_%d0%b2%d1%81%d0%b5%d0%b3%d0%be_%d1%8d%d0%ba%d1%80%d0%b0%d0%bd%d0%b0_03_08_14__13_00.html` (plus 24 timestamped peer screenshot HTML files).
- **Vendored Ruby 2.6.0 and 3.3.0 Paths**: `_vendor/ruby/2.6.0/gems/addressable-2.8.1/Gemfile`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/idna.rb`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/idna/native.rb`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/idna/pure.rb`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/template.rb`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/uri.rb`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/lib/addressable/version.rb`, `_vendor/ruby/2.6.0/gems/addressable-2.8.1/spec/spec_helper.rb`, `_vendor/ruby/2.6.0/gems/colorator-1.1.0/Gemfile`, `_vendor/ruby/2.6.0/gems/colorator-1.1.0/colorator.gemspec`, `_vendor/ruby/2.6.0/gems/colorator-1.1.0/lib/colorator.rb`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/Gemfile`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent-ruby.rb`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent.rb`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent/agent.rb`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent/array.rb`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent/async.rb`, `_vendor/ruby/2.6.0/gems/concurrent-ruby-1.2.0/lib/concurrent-ruby/concurrent/atom.rb`, `_vendor/ruby/2.6.0/gems/em-websocket-0.5.3/Gemfile`, `_vendor/ruby/2.6.0/gems/eventmachine-1.2.7/ext/Makefile`, `_vendor/ruby/2.6.0/gems/http_parser-0.1.3/spec/spec.opts`, `_vendor/ruby/2.6.0/gems/jekyll-paginate-1.1.0/spec/spec_helper.rb`, `_vendor/ruby/2.6.0/gems/kramdown-2.4.0/test/testcases/block/08_list/special_cases.html`, `_vendor/ruby/2.6.0/gems/mercenary-0.4.0/spec/spec_helper.rb`, `_vendor/ruby/2.6.0/gems/rb-inotify-0.10.1/spec/spec_helper.rb`, `_vendor/ruby/2.6.0/gems/safe_yaml-1.0.5/spec/spec_helper.rb`, `_vendor/ruby/3.3.0/gems/bundler-2.3.7/lib/bundler/spec_set.rb`, `_vendor/ruby/3.3.0/gems/bundler-2.3.7/lib/bundler/resolver/spec_group.rb`, `_vendor/ruby/3.3.0/gems/jekyll-paginate-1.1.0/spec/spec_helper.rb`.
- **Inspected Symbols**: `Addressable`, `Addressable.VERSION`, `Addressable.URI`, `Addressable.URI.InvalidURIError`, `Addressable.URI.parse`, `Addressable.URI.encode_component`, `Addressable.Template`, `Addressable.Template.MatchData`, `Addressable.Template.expand`, `Addressable.Template.partial_expand`, `Addressable.Template.match`, `Addressable.Template.transform_capture`, `Addressable.Template.transform_partial_capture`, `Addressable.Template.normalize_value`, `Addressable.Template.InvalidTemplateValueError`, `Addressable.Template.InvalidTemplateOperatorError`, `Addressable.Template.TemplateOperatorAbortedError`, `Addressable.IDNA`, `Addressable.IDNA.to_ascii`, `Addressable.IDNA.to_unicode`, `Addressable.IDNA.unicode_normalize_kc`, `Addressable.IDNA.unicode_downcase`, `Addressable.IDNA.unicode_decompose`, `Addressable.IDNA.unicode_decompose_hangul`, `Addressable.IDNA.unicode_sort_canonical`, `Addressable.IDNA.unicode_compose`, `Addressable.IDNA.unicode_compose_pair`, `Addressable.IDNA.punycode_encode`, `Addressable.IDNA.punycode_decode`, `Addressable.IDNA.punycode_adapt`, `Addressable.IDNA.PunycodeBadInput`, `Addressable.IDNA.PunycodeBigOutput`, `Addressable.IDNA.PunycodeOverflow`, `Colorator`, `Colorator.has_ansi?`, `Colorator.ansi_jump`, `Colorator.reset_ansi`, `Colorator.clear_line`, `Colorator.strip_ansi`, `Colorator.clear_screen`, `Colorator.colorize`, `Concurrent`, `Concurrent.Agent`, `Concurrent.Agent.Error`, `Concurrent.Agent.ValidationError`, `Concurrent.Agent.initialize`, `Concurrent.Array`, `Concurrent.JRubyArray`, `Concurrent.TruffleRubyArray`, `Concurrent.Async`, `Concurrent.Async.AsyncDelegator`, `Concurrent.Async.AsyncDelegator.perform`, `Concurrent.Async.AwaitDelegator`, `Concurrent.Atom`, `Concurrent.Atom.swap`, `Concurrent.Atom.compare_and_set`, `Concurrent.Atom.valid?`.