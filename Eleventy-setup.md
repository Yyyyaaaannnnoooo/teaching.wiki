# Publishing with Eleventy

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
7. [Styling](#styling)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before you begin, make sure you have the following installed:

- **Node.js** (v18 or later recommended) — [Download](https://nodejs.org/)
- **npm** (comes bundled with Node.js)
- A code editor such as [VS Code](https://code.visualstudio.com/) or [VS Codium](https://vscodium.com/)
- A `.bib` file if you plan to use BibLaTeX citations

Verify your installation:

```bash
node --version
npm --version
```

---

## Project Setup

### 1. Create the project directory

```bash
mkdir publishing
cd publishing
```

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

```bash
mkdir _includes posts
```

Create an `index.html` file at the root:

```bash
touch index.html
```

Your project structure should now look like this:

```
publishing/
   ├─ _includes/
   ├─ node_modules/
   ├─ posts/
   ├─ index.html
   ├─ package-lock.json
   ├─ package.json
   └─ README.md
```

> **Note:** `node_modules/` and `package-lock.json` are generated automatically. You generally should **not** edit them by hand.

---

## Serving the Site

Start the Eleventy development server:

```bash
npx @11ty/eleventy --serve
```

This will:

- Build your site into a `_site/` directory
- Serve it locally (typically at `http://localhost:8080`)
- Watch for file changes and rebuild automatically

> **Tip:** You can add a script to `package.json` to shorten the command:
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

Eleventy uses **layouts** to wrap your content in consistent HTML. Layouts live in the `_includes/` directory.

#### Base layout (`_includes/layout.html`)

Used for the home page:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My blog</title>
  </head>
  <body>
    <header>
      <h1>{{ title | default: "my blog" }}</h1>
    </header>
    {{ content }}
  </body>
</html>
```

#### Post layout (`_includes/post.html`)

Used for individual blog posts — adds a "go home" link:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My blog</title>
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
            bibPath: "/Users/admin/Documents/zotero/zotero-library.bib",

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

> **Important:** `bibPath` must be an **absolute path** to your `.bib` file. Update the placeholder path above before running the build.

---

## Styling

Create a `css/` directory at the root of your project and add your stylesheet(s):

```bash
mkdir css
touch css/style.css
```

Then link the stylesheet in your layout files, inside the `<head>`:

```html
<link rel="stylesheet" href="/css/style.css" />
```

Eleventy will automatically copy everything in `css/` to the output directory thanks to the `addPassthroughCopy("css")` rule in your config.

---

## Troubleshooting

| Problem | Likely Cause / Fix |
| --- | --- |
| `Cannot find module '@arothuis/markdown-it-biblatex'` | Run `npm install @arothuis/markdown-it-biblatex` again from the project root. |
| Citations do not render | Verify `bibPath` is an absolute path and the `.bib` file exists. |
| Images not appearing | Check the file extension is in your passthrough-copy rules (e.g., `.webp` is not included by default — add it if needed). |
| Changes not reflected in browser | Ensure `--serve` is running and your browser is not caching aggressively (hard reload). |
| `EACCES` errors on macOS/Linux | Avoid using `sudo` with `npm`; fix directory permissions instead. |

---

## Further Reading

- [Eleventy Documentation](https://www.11ty.dev/docs/)
- [markdown-it](https://github.com/markdown-it/markdown-it)
- [markdown-it-biblatex](https://github.com/arothuis/markdown-it-biblatex)
- [BibLaTeX Documentation](https://ctan.org/pkg/biblatex)

---