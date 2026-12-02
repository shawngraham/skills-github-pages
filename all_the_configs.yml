# ==============================================================================
# JEKYLL _config.yml FOR GITHUB PAGES (TEACHING TEMPLATE)
# ==============================================================================
# Everything in this file is written in YAML. Indentation (2 spaces) matters!
# Any top-level key you define here becomes globally accessible in your Liquid
# templates via `site.<key_name>` (e.g., {{ site.title }}).

# ------------------------------------------------------------------------------
# 1. SITE IDENTITY & METADATA
# ------------------------------------------------------------------------------
title: "My Awesome Jekyll Site"
tagline: "Short subtitle used by some themes and SEO tags"
description: >- # `>-` folds multi-line text into a single line and strips trailing newlines
  A longer description of your site. Search engines, RSS feeds, and social
  media link previews (via jekyll-seo-tag) use this by default.

lang: en-US                # Sets HTML lang attribute and helps SEO plugins
timezone: America/Toronto  # Used for post dates/times (IANA tz database format)
encoding: utf-8            # Default encoding for reading files

# Author info can be a simple string OR a nested object (check your theme's docs)
author:
  name: "Jane Doe"
  email: "jane@example.com"
  twitter: "janedoe"       # Used by jekyll-seo-tag for Twitter/X cards

# ------------------------------------------------------------------------------
# 2. URL, BASEURL & REPOSITORY (CRITICAL FOR GITHUB PAGES!)
# ------------------------------------------------------------------------------
# `url` is the protocol + domain ONLY (no trailing slash, no subpath).
# `baseurl` is the subpath of your site, starting with `/` (no trailing slash).
#
# SCENARIO A: User/Org site (https://username.github.io) OR Custom Domain:
url: "https://username.github.io"
baseurl: ""

# SCENARIO B: Project site (https://username.github.io/my-project):
# url: "https://username.github.io"
# baseurl: "/my-project"
#
# TIP: In templates, always link assets using Jekyll filters so both scenarios work:
#   <link rel="stylesheet" href="{{ '/assets/css/style.css' | relative_url }}">

# Tells jekyll-github-metadata (and local builds) which GitHub repo this belongs to:
repository: "username/my-project"

# ------------------------------------------------------------------------------
# 3. THEMES
# ------------------------------------------------------------------------------
# Choose ONLY ONE method below (`theme` OR `remote_theme`). Leaving both active
# will cause conflicts. Comment out both if building a custom layout from scratch.

# Option A: Gem-based theme (must also be in your Gemfile unless it's one of
# GitHub Pages' natively supported themes like minima, cayman, slate, etc.)
theme: minima

# Option B: Any public GitHub-hosted theme via the `jekyll-remote-theme` plugin.
# Pinning a version tag (@4.26.2) prevents unexpected breaking updates.
# remote_theme: "mmistakes/minimal-mistakes@4.26.2"

# Theme-specific settings (for example, Minima v3 options):
minima:
  skin: auto               # Options in newer Minima: classic, dark, auto, solarized

# ------------------------------------------------------------------------------
# 4. PLUGINS
# ------------------------------------------------------------------------------
# List Ruby gem plugins to enable. (Note: `gems:` is the old, deprecated key.)
plugins:
  # --- Opt-in plugins natively supported by GitHub Pages' built-in build ---
  - jekyll-feed            # Generates an Atom feed at /feed.xml
  - jekyll-seo-tag         # Adds Open Graph, Twitter cards, JSON-LD, and <title> tags
  - jekyll-sitemap         # Generates /sitemap.xml for search engines
  - jekyll-redirect-from   # Lets pages/posts redirect old URLs via front matter
  - jekyll-remote-theme    # Allows using any GitHub repo as a theme (Option B above)
  - jekyll-paginate        # Classic pagination for `_posts` (requires `paginate` below)
  - jekyll-avatar          # Renders GitHub user avatars via {% avatar username %}
  - jekyll-mentions        # Turns @username into GitHub profile links
  - jemoji                 # Enables GitHub-style :emojis: in Markdown
  - jekyll-include-cache   # Speeds up builds by caching includes (used by many themes)

  # --- Plugins that require a GitHub Actions workflow (NOT built-in GH Pages) ---
  # - jekyll-paginate-v2   # Advanced pagination (supports collections, tags, categories)
  # - jekyll-archives      # Auto-generates archive pages by year/month/tag/category
  # - jekyll-scholar       # Academic citations & BibTeX bibliographies

# Note: In GitHub Pages' built-in build, the following plugins are ALWAYS enabled
# automatically and cannot be disabled:
#   jekyll-coffeescript, jekyll-default-layout, jekyll-gist,
#   jekyll-github-metadata, jekyll-optional-front-matter, jekyll-readme-index,
#   jekyll-relative-links, jekyll-titles-from-headings.

# ------------------------------------------------------------------------------
# 5. PLUGIN CONFIGURATIONS
# ------------------------------------------------------------------------------
# jekyll-paginate (only works on HTML files like index.html, NOT index.md)
paginate: 5
paginate_path: "/blog/page:num/"

# jekyll-feed
feed:
  path: feed.xml           # Output path for the Atom feed
  posts_limit: 20          # Max posts included in the feed

# jekyll-seo-tag
logo: /assets/images/logo.png
twitter:
  username: janedoe
  card: summary_large_image
social:
  name: Jane Doe
  links:
    - https://github.com/username
    - https://www.linkedin.com/in/username
# google_site_verification: "your-verification-code"

# ------------------------------------------------------------------------------
# 6. CONTENT, PERMALINKS & MARKDOWN PROCESSING
# ------------------------------------------------------------------------------
# How blog post URLs are formatted. Built-in presets include:
#   date    -> /:categories/:year/:month/:day/:title:output_ext
#   pretty  -> /:categories/:year/:month/:day/:title/
#   ordinal -> /:categories/:year/:y_day/:title:output_ext
#   none    -> /:categories/:title:output_ext
permalink: /:year/:month/:day/:title/

# Controls what splits the post preview (`post.excerpt`) from the full post
excerpt_separator: "<!--more-->"

# Publishing visibility controls
future: false              # Hide posts with a date in the future
unpublished: false         # Hide posts with `published: false` in front matter
show_drafts: false         # Hide files in `_drafts/` (override locally with --drafts)

# Markdown parser settings
markdown: kramdown
kramdown:
  input: GFM               # GitHub Flavored Markdown (tables, strikethrough, fenced code)
  hard_wrap: false         # Single line breaks do NOT create <br> tags
  toc_levels: 2..3         # Headings included when using {:toc}
  syntax_highlighter: rouge
  syntax_highlighter_opts:
    block:
      line_numbers: false  # Set true to add line numbers to fenced code blocks

# Syntax highlighter
highlighter: rouge

# Sass/SCSS compilation (used for files in `_sass/`)
sass:
  sass_dir: _sass
  style: compressed        # Options: nested, expanded, compact, compressed

# ------------------------------------------------------------------------------
# 7. COLLECTIONS (BEYOND BLOG POSTS)
# ------------------------------------------------------------------------------
# Collections let you group non-chronological content like docs, portfolios,
# recipes, or team profiles (stored in folders like `_projects/` or `_docs/`).
collections_dir: .         # Optional: move all collections (even _posts) into a subfolder

collections:
  projects:
    output: true           # Generates an HTML page for every file in `_projects/`
    permalink: /:collection/:name/
    sort_by: order         # Sort by a custom front-matter key (`order: 1`, etc.)
  team:
    output: false          # Data-only collection: loop over `site.team` without individual pages

# ------------------------------------------------------------------------------
# 8. FRONT MATTER DEFAULTS
# ------------------------------------------------------------------------------
# Automatically apply front matter variables to matching paths/types so you
# don't have to repeat `layout: post` in every single Markdown file.
defaults:
  # Apply to ALL files everywhere
  - scope:
      path: ""
    values:
      layout: "default"

  # Override layout and enable comments for all blog posts (`_posts/`)
  - scope:
      path: ""
      type: "posts"
    values:
      layout: "post"
      comments: true
      author: "Jane Doe"

  # Apply layout to the custom `projects` collection defined above
  - scope:
      path: ""
      type: "projects"
    values:
      layout: "project"
      share: false

  # Automatically apply a custom variable to all assets in a specific folder
  - scope:
      path: "assets/images"
    values:
      image: true

# ------------------------------------------------------------------------------
# 9. FILE INCLUSION & EXCLUSION
# ------------------------------------------------------------------------------
# Jekyll ignores dotfiles (`.well-known`, `.htaccess`) by default. List them here
# to copy them into the built `_site/` output.
include:
  - _pages                 # Handy if you keep standalone pages organized in `_pages/`
  - .well-known
  - .htaccess

# Files/folders in your repo that should NOT be copied to the live website
exclude:
  - .sass-cache/
  - .jekyll-cache/
  - gemfiles/
  - Gemfile
  - Gemfile.lock
  - node_modules/
  - vendor/
  - README.md
  - LICENSE
  - package.json
  - package-lock.json

# Files inside `_site/` that Jekyll will NOT delete during rebuilds
keep_files:
  - .git

# ------------------------------------------------------------------------------
# 10. CUSTOM GLOBAL VARIABLES (YOUR OWN DATA)
# ------------------------------------------------------------------------------
# You can invent any settings you want here and read them in Liquid templates!
# For example: `{% if site.analytics.plausible_domain %}...{% endif %}`
analytics:
  google_measurement_id: "" # e.g., "G-XXXXXXXXXX"
  plausible_domain: ""      # e.g., "example.com"

comments:
  provider: "giscus"        # e.g., giscus (GitHub Discussions), utterances, disqus
  giscus:
    repo: "username/my-project"
    theme: "preferred_color_scheme"

footer:
  copyright: "© 2026 Jane Doe"
  show_powered_by: true

# ------------------------------------------------------------------------------
# 11. SETTINGS LOCKED BY GITHUB PAGES' BUILT-IN BUILD
# ------------------------------------------------------------------------------
# If you deploy via GitHub Pages' default Jekyll build (without custom GitHub
# Actions), GitHub forces these values regardless of what you write in this file:
#
#   lsi: false                        (Latent Semantic Indexing for related_posts is disabled)
#   safe: true                        (Custom `.rb` files in `_plugins/` are ignored)
#   source: <repo root or /docs>      (Configured in GitHub repo Settings -> Pages)
#   incremental: false
#   highlighter: rouge
#   gist: { noscript: false }
#   kramdown:
#     math_engine: mathjax
#     syntax_highlighter: rouge
