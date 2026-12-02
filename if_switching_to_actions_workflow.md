{% raw %}
When you switch to a GitHub Actions workflow in order to use custom plugins (or Jekyll 4+), you leave GitHub Pages' managed environment behind—meaning **none of GitHub Pages' built-in or pre-installed plugins are loaded automatically anymore.

However, there is an important distinction in how GitHub Actions sets this up:

### 1. Watch Out for the Two Different GitHub Actions Workflows
If you go to **Settings → Pages → Build and deployment → GitHub Actions**, GitHub offers two starter templates:
* **`GitHub Pages Jekyll` (`actions/jekyll-build-pages`)**: This runs GitHub's restricted `github-pages` build environment inside an Action. It keeps all the built-in plugins automatically, **but it still blocks custom/non-whitelisted plugins** (so it won't solve your problem).
* **`Jekyll` (`ruby/setup-ruby` + `bundle exec jekyll build`)**: This is the standard workflow you need for custom plugins and Jekyll 4+. Because it runs plain Jekyll from your own `Gemfile`, **only the gems you explicitly declare are installed and loaded.**

---

### 2. What You Have to Add Back Manually

When moving from `gem "github-pages"` to standard `gem "jekyll"`, there are two categories of plugins to account for:

#### A. The opt-in plugins you already listed in `_config.yml`
Previously, GitHub Pages pre-installed `jekyll-feed`, `jekyll-seo-tag`, `jekyll-sitemap`, `jekyll-remote-theme`, etc., so you only had to list them in `_config.yml`. Now you must **also** declare them in your **`Gemfile`** so Bundler installs them on the GitHub Actions runner.

#### B. The "always-on" GitHub Pages plugins (the easy ones to forget!)
Plain Jekyll does **not** include the quality-of-life plugins that GitHub Pages silently turns on by default. If your site relies on any of these behaviors, you'll need to add them back explicitly:
* `jekyll-relative-links` — if you write Markdown links to `.md` files like `[About](about.md)` instead of `/about/`
* `jekyll-optional-front-matter` — if you have `.md` files without `---` front matter at the top that you still want rendered
* `jekyll-readme-index` — if you rely on `README.md` becoming `index.html`
* `jekyll-default-layout` — if you have pages without a `layout:` specified
* `jekyll-titles-from-headings` — if you omit `title:` in front matter and rely on `# Heading`
* `jekyll-github-metadata` — if your theme or templates read `site.github.*`
* `jekyll-gist` / `jekyll-paginate` — if you use `{% gist %}` tags or classic pagination

---

### 3. Example Setup (`Gemfile` + `_config.yml` + Workflow Gotcha)

Here is what the transition looks like in practice if you want to keep a few GitHub Pages conveniences alongside a custom plugin like `jekyll-archives`:

**`Gemfile`** (replace `gem "github-pages"` with `gem "jekyll"` and list your plugins):
```ruby
source "https://rubygems.org"

gem "jekyll", "~> 4.4"

# Any gem inside `:jekyll_plugins` is auto-required by Jekyll when running
# via `bundle exec`, though listing them in `_config.yml` too is good practice.
group :jekyll_plugins do
  # Previously provided by GitHub Pages:
  gem "jekyll-feed"
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
  gem "jekyll-relative-links"      # Only add the "always-on" ones you actually use!
  gem "jekyll-github-metadata"     # Needed by many themes (e.g., minima, cayman)

  # Your new custom/non-whitelisted plugin(s):
  gem "jekyll-archives"
end
```

**`_config.yml`**:
```yaml
plugins:
  - jekyll-feed
  - jekyll-seo-tag
  - jekyll-sitemap
  - jekyll-relative-links
  - jekyll-github-metadata
  - jekyll-archives
```

#### One Extra Gotcha for `jekyll-github-metadata` in Actions
If you keep `jekyll-github-metadata` (or use a theme that depends on it), GitHub Actions runners do not automatically pass the repository context or API token the way GitHub's native Pages builder does. In your `.github/workflows/jekyll.yml` build step, make sure these two environment variables are set:

```yaml
- name: Build with Jekyll
  run: bundle exec jekyll build --baseurl "${{ steps.pages.outputs.base_path }}"
  env:
    JEKYLL_ENV: production
    PAGES_REPO_NWO: ${{ github.repository }}
    JEKYLL_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```
*(Without `JEKYLL_GITHUB_TOKEN`, shared GitHub Actions runners can hit GitHub API rate limits and fail the build.)*

### Summary Rule of Thumb
Switching to a custom `bundle exec jekyll build` workflow gives you complete control—which means **nothing is magic anymore**. You don't have to reload *all* of GitHub Pages' built-in plugins, only the specific ones your site or theme actually uses, by adding them to your `Gemfile` (and `_config.yml`).

{% endraw %}
