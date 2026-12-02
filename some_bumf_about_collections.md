{% raw %}

To understand the difference between a **folder-based collection** and **metadata-tagged files**, it helps to first understand how Jekyll divides the world at build time.

Jekyll sorts every text file with YAML front matter (`---`) into one of three buckets:
1. **Pages** (`site.pages`) — Standalone files in normal folders (no leading underscore).
2. **Posts** (`site.posts`) — Files in `_posts/` with dates in their filenames (`YYYY-MM-DD-title.md`). *(Under the hood, `_posts` is actually Jekyll’s built-in special collection.)*
3. **Custom Collections** (`site.<collection_name>`) — User-defined groups of related documents that don't need dates in their filenames (e.g., `_my-paradata/`, `_projects/`, `_bios/`).

Here is explicitly how **Option A** (a true Jekyll collection) works under the hood, followed by how **Option B** (a metadata field on regular files) behaves differently.

---

### Option A: A True Jekyll Collection (`_my-paradata/` folder)

When a student creates a folder for a collection, Jekyll follows a strict 4-step contract:

#### 1. You must register it in `_config.yml`
Jekyll ignores any folder starting with an underscore (`_`) unless it is explicitly declared in `_config.yml`:
```yaml
collections:
  my-paradata:
    output: true                  # false = data/snippets only; true = builds HTML pages
    permalink: /paradata/:name/   # Optional URL pattern when output: true
    sort_by: order                # Optional front-matter key to sort documents by
```
*(Naming tip: `my-paradata` works in Liquid via `site.my-paradata`, though using an underscore like `my_paradata` avoids edge-case quirks in some Liquid expressions/plugins where hyphens look like minus signs. If you keep the hyphen, `site["my-paradata"]` is always safe.)*

#### 2. The folder must start with an underscore (`_my-paradata/`)
Put the files in `_my-paradata/ocr-decisions.md`, `_my-paradata/camera-rig.md`, etc. (at the root of the site, unless `collections_dir` is set).

#### 3. Every file needs YAML front matter to join the collection
This is the #1 beginner gotcha:
* If `_my-paradata/ocr-decisions.md` starts with `---` (even an empty front-matter block `---\n---`), Jekyll parses its Markdown/Liquid and adds it to `site.my-paradata`.
* If a file in `_my-paradata/` has **no** front matter, Jekyll treats it as a **static file** (like an image or PDF)—it is **not** added to `site.my-paradata`.

#### 4. `output: false` vs. `output: true`
This is the superpower unique to collections:
* **`output: false` (the default):** Jekyll does **not** create `/paradata/ocr-decisions.html`. Instead, the files exist only in memory during the build so you can loop over `site.my-paradata` and render all of them inside another page (for example, assembling 15 small methodological notes into a single "Paradata & Provenance" page).
* **`output: true`:** Jekyll builds an individual webpage for every document in `_my-paradata/` (at `/paradata/ocr-decisions/` in the example above) **and** still lets you loop over `site.my-paradata` to build an index page.

#### 5. Querying & Bonus Features
Because Jekyll recognizes `my-paradata` as a first-class type:
* **No filtering needed in Liquid:**
  ```liquid
  {% for item in site.my-paradata %}
    <h2><a href="{{ item.url | relative_url }}">{{ item.title }}</a></h2>
    {{ item.content }}
  {% endfor %}
  ```
* **Automatic `defaults:` in `_config.yml`:** You can assign layouts or metadata to all files in the collection without repeating them in each file:
  ```yaml
  defaults:
    - scope:
        path: ""
        type: "my-paradata"
      values:
        layout: "paradata-note"
  ```
* **Built-in `next` / `previous`:** Just like blog posts, collection documents automatically get `page.next` and `page.previous` variables for sequential navigation.

---

### Option B: Files Tagged with a Metadata Field (No Collection)

Now suppose instead of using `_my-paradata/` + `_config.yml`, the student puts a metadata field inside the YAML front matter of individual files:

```markdown
---
layout: default
title: "OCR Calibration Decisions"
doc_type: paradata      # <-- or `is_paradata: true`, or `category: paradata`
---
We chose a 300 DPI scan threshold because...
```

What happens depends on **where** those files live:

#### Variant B1: Ordinary Pages (in normal folders like `docs/`, `project-1/`, or `my-paradata/` *without* an underscore)
If a folder does **not** start with `_` and isn't in `collections:`, Jekyll treats every Markdown/HTML file inside it as a regular **Page** (`site.pages`).
* **Every file always becomes a standalone HTML page.** There is no `output: false` equivalent—if it's a Page, Jekyll outputs it.
* **Jekyll does NOT automatically group them.** There is no `site.paradata` variable. To find them in Liquid, you have to scan `site.pages` with the `where` filter:
  ```liquid
  {% assign paradata_docs = site.pages | where: "doc_type", "paradata" %}
  {% for item in paradata_docs %}
    <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a></li>
  {% endfor %}
  ```
* **`defaults:` cannot target front matter.** In `_config.yml`, `defaults:` can scope by folder `path:` (e.g., `path: "project-1"`), **not** by `doc_type: paradata`. Each tagged page has to declare its own `layout:` (unless covered by a folder/site default).
* **No `next` / `previous` navigation** out of the box.

*(Note: A common hybrid confusion is putting files in a folder named `my-paradata/` **without** a leading underscore and **without** registering it in `_config.yml`. That works—Jekyll renders them as ordinary `site.pages` at `/my-paradata/filename.html`—but they are **Pages**, not a Jekyll Collection, so you still have to filter `site.pages` by `path` or front matter to list them.)*

#### Variant B2: Blog Posts (in `_posts/` with `categories: [paradata]` or `tags: [paradata]`)
If the student puts those files inside `_posts/` and adds `category: paradata` in front matter:
* Jekyll **does** build an automatic list for them at `site.categories.paradata` (so no `where` filter is needed).
* **Trade-off:** Every filename is forced to begin with a date (`2026-12-02-ocr-decisions.md`), and Jekyll treats them as blog posts (they show up in `site.posts` and RSS feeds alongside normal posts unless filtered out).

---

### Side-by-Side Comparison

| Feature | Option A: Collection (`_my-paradata/`) | Option B1: Metadata Field on Pages | Option B2: Category on `_posts/` |
| :--- | :--- | :--- | :--- |
| **Where files live** | Centralized in `_my-paradata/` | **Anywhere** (can sit next to datasets) | Centralized in `_posts/` |
| **Filename rules** | Any name (`ocr-notes.md`) | Any name (`paradata.md`) | Must start with `YYYY-MM-DD-` |
| **Requires `_config.yml`?** | Yes (`collections:`) | No | No |
| **Can suppress individual HTML pages (`output: false`)?** | **Yes** | No (always builds HTML) | No (always builds HTML) |
| **How you list them in Liquid** | `site.my-paradata` (direct) | `site.pages \| where: "doc_type", "paradata"` | `site.categories.paradata` (direct) |
| **Can `_config.yml` `defaults:` auto-assign layouts to them?** | Yes (`type: my-paradata`) | Only by folder `path:`, not by field | Yes (`type: posts`, not by category) |
| **Built-in `next` / `previous`?** | Yes | No | Yes |

---

### Which Should the Student Choose for Paradata?

* **Choose Option A (Folder-based Collection `_my-paradata/`)** if paradata is a **centralized corpus of documentation** (e.g., 10–50 methodological notes, process logs, or equipment profiles). It gives them clean URLs without dates, automatic `defaults:` layouts, and the option to use `output: false` if they want all paradata combined onto one master page.
* **Choose Option B1 (Metadata field on Pages)** if paradata should stay **co-located with the artifacts it describes**—for example, `models/temple/paradata.md` and `models/pottery/paradata.md` living inside separate model folders. A collection can't be scattered across unrelated project folders, whereas Pages with `doc_type: paradata` can live right next to their respective datasets and still be gathered into a site-wide "All Paradata" index via `where`.
* **Choose Option B2 (`_posts/` + `category: paradata`)** only if the paradata is literally a **chronological research diary/lab log** where publication dates and RSS feeds make sense.

# Making a main page for a collection

The student creates one ordinary Markdown page (for example `main_paradata_doc.md` at the root of the repo) and uses a **Liquid `for` loop** to pull in every file from `_my-paradata/`.

The nice part is that they **don’t have to write the whole page in HTML**:
* They can do it with **pure Markdown + Liquid** (zero HTML required).
* Or they can sprinkle in **a few simple HTML tags** (like `<article>`, `<section>`, or `<details>`) if they want richer layout, jump links, or collapsible notes.

Here is what the complete setup looks like end-to-end.

---

### 1. The Setup: `_config.yml` and an Individual Note

**`_config.yml`**:
```yaml
collections:
  my-paradata:
    output: false     # Combines everything onto the master page; no separate URLs created
    sort_by: order    # Optional: sort notes by an `order:` number in front matter
```

**`_my-paradata/scanning-protocol.md`** (the student just writes normal Markdown):
```markdown
---
title: "3D Scanning & Lighting Setup"
author: "Alex Chen"
date: 2026-11-15
order: 1
---

We photographed the artifact under diffuse LED panels at 45-degree angles.

### Equipment Used
* Camera: Sony A7R IV
* Turntable increment: 15 degrees
```
*(Teaching tip: Have students start subheadings inside individual notes at `###`, because the master page will likely render each note’s title as `##`.)*

---

### 2. Main Page Option 1: Pure Markdown + Liquid (Simplest)

If the student just wants one clean, readable long-form document, **`main_paradata_doc.md`** requires **no HTML at all**:

```markdown
---
layout: default
title: "Project Paradata"
permalink: /paradata/    # Gives a clean URL instead of /main_paradata_doc.html
---

This document compiles all methodological and provenance notes for the project.

{% for note in site["my-paradata"] %}

---

## {{ note.title }}

*Recorded by {{ note.author | default: "Project Team" }} — {{ note.date | date: "%B %-d, %Y" }}*

{{ note.content | markdownify }}

{% endfor %}
```

#### Why `| markdownify` is important here:
When a collection has `output: false`, Jekyll doesn’t always pre-convert each note’s Markdown into HTML before the master page reads `note.content`. Adding `| markdownify` guarantees that bold text, lists, and `###` headings inside each note render properly instead of appearing as raw `#` and `*` symbols.

---

### 3. Main Page Option 2: Adding a Little HTML (TOC + Collapsible Sections)

Because Jekyll lets you freely mix Markdown, Liquid, and HTML inside a `.md` file, the student can add a **Table of Contents** at the top with jump links, plus `<article>` or `<details>` tags for structure:

```markdown
---
layout: default
title: "Project Paradata"
permalink: /paradata/
---

This document compiles all methodological and provenance notes for the project.

## Contents
{% for note in site["my-paradata"] %}
* [{{ note.title }}](#{{ note.title | slugify }})
{% endfor %}

<hr>

{% for note in site["my-paradata"] %}
<article id="{{ note.title | slugify }}" class="paradata-entry">
  <h2>{{ note.title }}</h2>
  <p class="paradata-meta">
    <strong>Author:</strong> {{ note.author | default: "Project Team" }}
    {% if note.date %} | <strong>Date:</strong> {{ note.date | date: "%Y-%m-%d" }}{% endif %}
  </p>

  <details open>
    <summary>Read methodological note</summary>
    {{ note.content | markdownify }}
  </details>
</article>
{% endfor %}
```

*(Note: If the student ever moves to a dedicated layout in `_layouts/paradata-master.html`, they can put this exact Liquid/HTML loop in the layout instead so `main_paradata_doc.md` stays just prose!)*

---

### Three Common Gotchas to Watch Out For

1. **Do NOT indent HTML by 4+ spaces inside a `.md` file:**
   Kramdown (Jekyll’s Markdown parser) treats any line indented by 4 spaces or a tab as a **code block**. In the Option 2 example above, notice `<article>` starts at column 0 and `<h2>` is only indented by 2 spaces—if a student indents nested HTML by 4+ spaces inside `.md`, it will print raw HTML tags on the webpage.
2. **Don’t link to `{{ note.url }}` when `output: false`:**
   Because `output: false` tells Jekyll *not* to generate individual HTML files for the items in `_my-paradata/`, `note.url` won’t lead to a real page. Use `#{{ note.title | slugify }}` anchor links on the master page instead (or switch to `output: true` if they want both the master page and individual standalone note URLs).
3. **Hyphen vs. underscore in the collection name:**
   In Liquid, `site["my-paradata"]` is safer than `site.my-paradata` because some Liquid filters/parsers can misread `-` as subtraction. If the student hasn’t named the folder yet, naming it `_paradata` or `_my_paradata` lets them write the cleaner `site.paradata` or `site.my_paradata` everywhere.


{% endraw %}
