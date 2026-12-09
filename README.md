# Personal site + project portfolio

A GitHub Pages site where each project is **one markdown file plus (optionally) one PDF**.
Drop them in and a clickable box appears on the homepage automatically.

---

## 1. Name the repository

Name it exactly:

```
your-username.github.io
```

Use your real GitHub username, all lowercase. That exact name is what makes it the
free per-account site, and it will be served at `https://your-username.github.io`.

(The repo must be **public** for free GitHub Pages.)

## 2. Set it up (once)

1. Create the repo with that name, then upload these files to it.
2. Go to **Settings -> Pages**. Under "Build and deployment", set Source to
   **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
3. Open `_config.yml` and change the top four lines (name, tagline, email, username).
4. Wait about a minute, then visit `https://your-username.github.io`.

There is no build step to run and nothing to install. GitHub compiles the site
itself every time you push.

## 3. Add a project

Two steps:

1. Put your PDF in the **`files/`** folder.
2. Create a new markdown file in the **`_projects/`** folder.

Name the markdown file after the project, e.g. `_projects/my-project.md` — that
name becomes the web address (`/projects/my-project/`), so keep it lowercase with
hyphens instead of spaces. Paste this in and edit it:

```markdown
---
title: "My project title"
date: 2026-12-08
tags: [python, data]
summary: "One sentence that shows on the homepage box."
pdf: /files/my-document.pdf
pdf_title: "Full report"
---

Your written description goes here. Plain markdown — headings, lists,
images, tables, code blocks all work.
```

Commit it, and the box shows up on the homepage within a minute.

### Front matter reference

| Field | Required | What it does |
|---|---|---|
| `title` | yes | Heading on the box and the page |
| `date` | yes | Sorts the boxes, newest first. Format: `2026-12-08` |
| `summary` | no | The grey line of text on the box |
| `tags` | no | Little pills on the box and page |
| `pdf` | no | Path to the PDF. Omit it for a text-only write-up |
| `pdf_title` | no | Label above the embedded PDF |

No `pdf` line = no PDF section, and no "PDF" badge on the box. Nothing breaks.

## 4. Doing it without git

You don't need git or a terminal for any of this. On the repo page on github.com:

- **`Add file -> Upload files`** to drag in a PDF.
- **`Add file -> Create new file`**, type `_projects/my-project.md` as the name,
  paste the template above, and hit Commit.

Or press `.` on the repo page to get a full editor in your browser.

## What's in here

```
_config.yml      site title, tagline, email  <- edit this
index.html       homepage: intro + the project grid
about.md         your resume / bio           <- edit this
_projects/       one markdown file per project  <- you add here
files/           your PDFs                      <- you add here
_layouts/        page templates (rarely touched)
assets/style.css all the styling
```

Delete the two example files in `_projects/` and `files/example-report.pdf`
once you've added something of your own.

## Running it locally (optional)

Only if you want to preview before pushing:

```bash
gem install bundler
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.
