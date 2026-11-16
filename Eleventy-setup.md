# Publishing with Eleventy (macOS & Windows Edition)

A step-by-step guide to setting up a static blog using [Eleventy (11ty)](https://www.11ty.dev/), with Markdown support and BibLaTeX citation handling.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Project Setup](#project-setup)
3. [Directory Structure](#directory-structure)
4. [Serving the Site](#serving-the-site)
5. [Installing Plugins](#installing-plugins)
6. [Building the Blog](#building-the-blog)
   - [Layouts](#layouts)
   - [Eleventy Configuration](#eleventy-configuration)
   - [Ignoring Files](#ignoring-files)
   - [Directory Data Files (posts.json)](#directory-data-files-postsjson)
   - [Post Front Matter](#post-front-matter)
   - [The Home Page (index.html)](#the-home-page-indexhtml)
7. [Styling](#styling)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before you begin, make sure you have the following installed:

- **Node.js** (v18 or later recommended) — [Download](https://nodejs.org/)
- **npm** (comes bundled with Node.js)
- A code editor such as [VS Code](https://code.visualstudio.com/) or [VS Codium](https://vscodium.com/)
- A `.bib` file if you plan to use BibLaTeX citations

Verify your installation (works in every shell):

```bash
node --version
npm --version
```

> **Tip:** Most commands below work in both **macOS/Linux (bash/zsh)** and **Windows**. Where they differ, both variants are shown.

---

## Project Setup

### 1. Create the project directory

**macOS / Linux:**
```bash
mkdir publishing
cd publishing
```

**Command Prompt (cmd):**
```cmd
mkdir publishing
cd publishing
```

**PowerShell:**
```powershell
New-Item -ItemType Directory -Name publishing
Set-Location publishing
```

> `mkdir` and `cd` also work in PowerShell (they're aliases), so either form is fine.

### 2. Initialize the project

```bash
npm init -y
```

This creates a `package.json` file with default settings.

### 3. Install Eleventy

```bash
npm install @11ty/eleventy
```

---

## Directory Structure

Create the following folders inside your `publishing` directory:

**macOS / Linux:**
```bash
mkdir _includes posts
```

**Command Prompt (cmd):**
```cmd
mkdir _includes posts
```

**PowerShell:**
```powershell
New-Item -ItemType Directory -Name _includes, posts
```

Create the supporting files at the root:

**macOS / Linux:**
```bash
touch index.html
touch .eleventyignore
```

**Command Prompt (cmd):**
```cmd
type nul > index.html
type nul > .eleventyignore
```

**PowerShell:**
```powershell
New-Item -ItemType File -Name index.html
New-Item -ItemType File -Name .eleventyignore
```

Your project structure should now look like this:

```
publishing/
   ├─ _includes/
   │    ├─ layout-home.html
   │    └─ layout-post.html
   ├─ css/
   │    └─ style.css
   ├─ node_modules/
   ├─ posts/
   │    ├─ posts.json
   │    └─ (your .md posts)
   ├─ .eleventyignore
   ├─ eleventy.config.js
   ├─ index.html
   ├─ package-lock.json
   ├─ package.json
   └─ README.md
```

> **Note:** `node_modules/` and `package-lock.json` are generated automatically. You generally should **not** edit them by hand.

---

## Serving the Site

Start the Eleventy development server (same on every platform):

```bash
npx @11ty/eleventy --serve
```

This will:

- Build your site into a `_site/` directory
- Serve it locally (typically at `http://localhost:8080`)
- Watch for file changes and rebuild automatically

> **Tip:** You can add scripts to `package.json` to shorten the commands:
>
> ```json
> {
>   "scripts": {
>     "start": "eleventy --serve",
>     "build": "eleventy"
>   }
> }
> ```
>
> Then run `npm start` instead.

---

## Installing Plugins

### Markdown-it

[markdown-it](https://github.com/markdown-it/markdown-it) is a fast, extensible Markdown parser.

```bash
npm install markdown-it
```

### markdown-it-biblatex

[markdown-it-biblatex](https://github.com/arothuis/markdown-it-biblatex) enables BibLaTeX-style citations inside your Markdown files.

```bash
npm install @arothuis/markdown-it-biblatex
```

---

## Building the Blog

### Layouts

Eleventy uses **layouts** to wrap your content in consistent HTML. Layouts live in the `_includes/` directory. The layout filenames referenced in this guide are `layout-home.html` and `layout-post.html` (matching what the data files point to).

#### Base / home layout (`_includes/layout-home.html`)

Used for the home page:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My blog</title>
    <link rel="stylesheet" href="/css/style.css" />
  </head>
  <body>
    <header>
      <h1>{{ title | default: "my blog" }}</h1>
    </header>
    {{ content }}
  </body>
</html>
```

#### Post layout (`_includes/layout-post.html`)

Used for individual blog posts — adds a "go home" link:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{{ title | default: "My blog" }}</title>
    <link rel="stylesheet" href="/css/style.css" />
  </head>
  <body>
    <header>
      <h1>{{ title | default: "my blog" }}</h1>
      <h2><a href="/">go home</a></h2>
    </header>
    {{ content }}
  </body>
</html>
```

---

### Eleventy Configuration

Create an `eleventy.config.js` file in the root of your project. This file controls passthrough copies, watch targets, and Markdown plugin setup.

**macOS / Linux:**
```bash
touch eleventy.config.js
```

**Command Prompt (cmd):**
```cmd
type nul > eleventy.config.js
```

**PowerShell:**
```powershell
New-Item -ItemType File -Name eleventy.config.js
```

Then add the following:

```javascript
const markdownIt = require("markdown-it");
const mdBibLatex = require("@arothuis/markdown-it-biblatex");

module.exports = async function (eleventyConfig) {
    // Copy static assets directly into the output folder
    eleventyConfig.addPassthroughCopy("imgs");
    eleventyConfig.addPassthroughCopy("css");
    eleventyConfig.addPassthroughCopy("css/fonts");

    // Copy common image formats (case-sensitive extensions)
    eleventyConfig.addPassthroughCopy("**/*.jpg");
    eleventyConfig.addPassthroughCopy("**/*.JPG");
    eleventyConfig.addPassthroughCopy("**/*.jpeg");
    eleventyConfig.addPassthroughCopy("**/*.png");
    eleventyConfig.addPassthroughCopy("**/*.gif");

    // Watch CSS for live reloads
    eleventyConfig.addWatchTarget("css/");

    // Enable BibLaTeX citations in Markdown
    eleventyConfig.amendLibrary("md", (mdLib) => {
        mdLib.use(mdBibLatex, {
            // Replace this with the absolute path to your own .bib file
            // macOS/Linux: "/Users/YourName/Documents/zotero/zotero-library.bib"
            // Windows: "C:/Users/YourName/Documents/zotero/zotero-library.bib"
            bibPath: "/Users/YourName/Documents/zotero/zotero-library.bib",

            // Heading shown above the bibliography
            bibliographyTitle: '<h2 class="bibliography-title">Bibliography</h2>',

            // Wrap the bibliography in a container
            wrapBibliography: true,
            bibliographyContentsWrapper: "div",
            bibliographyEntryWrapper: "div class='bib-item'",
        });
    });
};
```

> **Important (path format):** `bibPath` must be an **absolute path** to your `.bib` file.
> - **macOS / Linux:** use forward slashes, e.g. `/Users/YourName/Documents/zotero/zotero-library.bib`.
> - **Windows:** a single backslash is an escape character in JavaScript strings, so use **forward slashes** (`C:/Users/...`) or **double backslashes** (`C:\\Users\\...`). Never use single backslashes like `"C:\Users\..."`.

---

### Ignoring Files

Eleventy reads `.eleventyignore` to know which files and folders it should **not** process. This is important when you keep notes (e.g., an Obsidian vault) or documentation inside the project — otherwise Eleventy will try to render them as pages.

Create `.eleventyignore` in the project root (see [Directory Structure](#directory-structure) for the platform-specific command) and add:

```
README.md
.obsidian
```

- `README.md` — keeps this guide out of the generated site.
- `.obsidian` — excludes the Obsidian configuration/workspace folder (and everything inside it).

> **Tip:** Each rule goes on its own line. Paths are relative to the project root, and folders are excluded recursively.

---

### Directory Data Files (posts.json)

To avoid repeating `layout` and `tags` in every post's front matter, Eleventy lets you put a **directory data file** inside a folder. Every file in that folder inherits the data.

Create `posts/posts.json`:

**macOS / Linux:**
```bash
touch posts/posts.json
```

**Command Prompt (cmd):**
```cmd
type nul > posts\posts.json
```

**PowerShell:**
```powershell
New-Item -ItemType File -Name posts\posts.json
```

Then add:

```json
{
	"layout": "layout-post.html",
	"tags": "post"
}
```

This automatically applies the `layout-post.html` layout and the `post` tag to **all** files inside `posts/`, so you don't need to set them per post.

> **Important:** The JSON filename **must match the folder name**. A folder named `posts/` requires `posts/posts.json`. If they don't match, Eleventy will ignore the data file and your posts won't get the layout or tag.

---

### Post Front Matter

Every `.md` file inside `posts/` must start with **front matter** — a YAML block fenced by `---` lines at the very top of the file. At minimum it needs a `title`, which is then used when rendering the post (and in the home page listing).

Example — `posts/third-post.md`:

```markdown
---
title: third post
---

Your post content starts here. You can use **Markdown**, and BibLaTeX citations
if you configured a `.bib` file.
```

> **Note:** The front matter **must be the very first thing** in the file — no blank lines or comments before the opening `---`. The `layout` and `tags` are supplied automatically by `posts/posts.json`, so you don't repeat them here.

---

### The Home Page (index.html)

The root `index.html` uses the home layout and loops over every post in the `post` collection (created automatically by the `tags: "post"` rule in `posts.json`). This produces a linked list of all available pages.

Edit `index.html`:

```html
---
layout: layout-home.html
---

welcome to my blog!

{% for post in collections.post %}
<h2><a href="{{ post.url }}">{{ post.data.title }}</a></h2>
<h3>{{ post.date | date: "%b %d, %Y" }}</h3>
{% endfor %}
```

What each part does:

- `layout: layout-home.html` — wraps the page in the home layout.
- `collections.post` — every file tagged `post` (i.e., everything in `posts/`).
- `post.url` — the generated URL of the post.
- `post.data.title` — the `title` from the post's front matter.
- `post.date | date: "%b %d, %Y"` — formats the post date (e.g., `Nov 16, 2026`).

---

## Styling

Create a `css/` directory at the root of your project and add your stylesheet(s):

**macOS / Linux:**
```bash
mkdir css
touch css/style.css
```

**Command Prompt (cmd):**
```cmd
mkdir css
type nul > css\style.css
```

**PowerShell:**
```powershell
New-Item -ItemType Directory -Name css
New-Item -ItemType File -Name css\style.css
```

The layouts above already link the stylesheet inside `<head>`:

```html
<link rel="stylesheet" href="/css/style.css" />
```

Eleventy will automatically copy everything in `css/` to the output directory thanks to the `addPassthroughCopy("css")` rule in your config.

---

## Troubleshooting

| Problem | Likely Cause / Fix |
| --- | --- |
| `Cannot find module '@arothuis/markdown-it-biblatex'` | Run `npm install @arothuis/markdown-it-biblatex` again from the project root. |
| Citations do not render | Verify `bibPath` is an absolute path and the `.bib` file exists. On Windows, use forward slashes or escaped backslashes. |
| Images not appearing | Check the file extension is in your passthrough-copy rules (e.g., `.webp` is not included by default — add it if needed). |
| Changes not reflected in browser | Ensure `--serve` is running and your browser is not caching aggressively (hard reload with `Ctrl+F5` on Windows, `Cmd+Shift+R` on macOS). |
| Posts missing layout or tags | Confirm the data file is named exactly like its folder (`posts/posts.json`) and sits inside that folder. |
| Post title shows as "undefined" or blank | Check the front matter block is the very first thing in the `.md` file and uses `title: ...`. |
| Home page lists no posts | Ensure posts have the `post` tag (via `posts.json`), front matter is valid, and `collections.post` matches the tag name exactly. |
| `README.md` / Obsidian notes appear on the site | Add them to `.eleventyignore` (`README.md`, `.obsidian`). |
| `'touch' is not recognized` (Windows) | `touch` doesn't exist on Windows. Use `type nul > file` (cmd) or `New-Item -ItemType File` (PowerShell). |
| `'mkdir' is not recognized as an internal command` (Windows) | Use the short alias `md` in cmd, or run the command in PowerShell. |
| `EACCES` / permission errors | On macOS/Linux, avoid using `sudo` with `npm`; fix directory permissions instead. On Windows, run the terminal as Administrator or install Node in a user-writable location. |
| `npx` "not recognized" or hangs | Confirm Node.js is on `PATH` (`where node` on Windows, `which node` on macOS/Linux), and reopen the terminal after installing Node. |
| Long path errors (`ENAMETOOLONG`) on Windows | Enable long paths: run `git config --system core.longpaths true` and enable the `LongPathsEnabled` registry setting. |
| `bibPath` file not found | macOS/Linux: verify with `ls "/Users/.../zotero-library.bib"`. Windows: `dir "C:\Users\...\zotero-library.bib"`. Use the correct path format for your OS. |

---

## Quick Cross-Platform Cheat Sheet

| Task | macOS / Linux | Windows (cmd) | Windows (PowerShell) |
| --- | --- | --- | --- |
| Make dir | `mkdir foo` | `mkdir foo` | `New-Item -ItemType Directory foo` |
| Make nested dir | `mkdir -p a/b` | `mkdir a\b` | `New-Item -ItemType Directory a\b` |
| Create empty file | `touch file` | `type nul > file` | `New-Item -ItemType File file` |
| Create dotfile | `touch .file` | `type nul > .file` | `New-Item -ItemType File .file` |
| List files | `ls` | `dir` | `Get-ChildItem` |
| Remove dir | `rm -rf foo` | `rmdir /s /q foo` | `Remove-Item -Recurse -Force foo` |
| Show current dir | `pwd` | `cd` | `Get-Location` |
| Check Node on PATH | `which node` | `where node` | `Get-Command node` |

All `npm` / `npx` commands, the layout HTML files, the data files, and `eleventy.config.js` are identical across platforms.

---

## Further Reading

- [Eleventy Documentation](https://www.11ty.dev/docs/)
- [Eleventy: Ignoring Files](https://www.11ty.dev/docs/ignores/)
- [Eleventy: Directory Data Files](https://www.11ty.dev/docs/data-template-dir/)
- [markdown-it](https://github.com/markdown-it/markdown-it)
- [markdown-it-biblatex](https://github.com/arothuis/markdown-it-biblatex)
- [BibLaTeX Documentation](https://ctan.org/pkg/biblatex)

---