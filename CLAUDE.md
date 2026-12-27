# Ajo John's resume site

Guide for Claude when working in this repository. Live at https://theajojohn.github.io/

**Keep this file current.** Any change to how the site works, looks or is organised updates this file in the same commit. A wording-only edit to the resume needs no change here unless it makes something below untrue.

This repository is public, including its history, commit messages and this file. Never write anything here that Ajo would not want a stranger to read.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The resume. The only source for both the web page and the PDF. |
| `projects.html` | The Projects page. Shows labelled GitHub repositories and any cards added by hand. Says "Projects coming soon." when there are none. |
| `style.css` | The look of both pages, and of the PDF (the `@media print` part). |
| `fonts/` | Source Sans 3 in weights 400, 600 and 700, with its licence. |
| `files/` | Reports and models that project cards link to. Create it when first needed. |
| `.github/workflows/site.yml` | Makes the PDF and publishes the site. |

It is plain HTML and CSS, with one short script in `projects.html`. No framework, build tool or Markdown source. Keep it that way: Ajo edits `index.html` by hand on GitHub.

## How publishing works

Every push to `main` goes live. There is no staging step. The workflow:

1. Stops if `index.html` contains `class="todo"` (see "Unfinished notes").
2. Prints `index.html` to `resume.pdf` with headless Chrome.
3. Copies `index.html`, `projects.html`, `style.css`, `resume.pdf`, `fonts/` and `files/` into the published site. Nothing else is published, so a new page or folder must be added to the "Collect the site" step.
4. Deploys to GitHub Pages. The Pages source in the repository settings must stay "GitHub Actions".
5. Fails the run if the PDF is over two pages. The site has already updated by then; the failure is the warning. GitHub emails Ajo when a run fails, and the Actions tab says what to fix.

`resume.pdf` is made on each run and is not stored in the repository. Don't commit one. No button on the site links to it, by Ajo's choice, but it stays live at `/resume.pdf` so links already shared keep working. Don't remove the build.

## Editing the resume

- Each part of `index.html` starts with a labelled comment, such as `===== EXPERIENCE =====`. Keep those labels and the plain structure.
- A job is an `<h3>` (firm, city), a `<p class="when">` (title and dates), then `<h4>` groups with bullet lists.
- Certifications sit directly below Education, newest first: name, issuer, month and year. Where there is a public verification page, the name links to it. Show the platform in brackets, such as "(Coursera)", and don't print credential numbers.
- Write `&` as `&amp;`.
- The buttons at the top are Projects and the main one, "Contact me", which opens an email to Ajo with the subject "Opportunity for Ajo John". If the email address changes, change it in the button and in the contact line.
- Anything inside `class="web-only"` shows on the website and is left out of the PDF.
- The PDF has no link to the Projects page while there are no projects. Raise it with Ajo when the first one is added.

**Unfinished notes:** wrap a point to settle in `<mark class="todo">...</mark>`. It shows in yellow and blocks publishing until removed. Pushed notes are still public in the repository, so use this for local drafts only.

## Adding a project

**From GitHub (no edit to the site):** when someone opens `projects.html`, its script asks GitHub's public API for theajojohn's public repositories and adds a card (name, description, link) for each one with the topic `portfolio`, most recently pushed first. To add the topic: open the repository, click the gear next to "About", type `portfolio` under Topics, and save. The description in the same box is the text on the card. Removing the topic removes the card.

- Ajo chooses what to label. Never add or remove the topic without being asked.
- Private repositories never appear. Only the first 100 repositories are read.
- No key or login is used, and none may be added: the page is public. GitHub limits such requests to 60 an hour per visitor's network.
- If GitHub can't be reached or refuses, the page shows only the cards added by hand, or "Projects coming soon."
- Names and descriptions are inserted as text, never as HTML. Keep it so.

**By hand (a report or model not on GitHub):** copy the sample `<article class="card">` from the comment in `projects.html`, paste it just under `<div class="cards">`, and fill in the title, a two-line summary and the links. Put linked files in `files/`.

The "coming soon" line hides itself once a card exists.

Only add projects Ajo asks to show.

## Theme

Red and black on white, chosen by Ajo. The colours are variables at the top of `style.css`:

- `--accent` `#a31621`: deep red for headings, links and buttons. `--accent-dark` `#7f0f18` is its hover shade.
- `--black` `#111`: the full-width header band behind the buttons and the name, on both pages.
- `--ink` `#111` for text, `--soft` `#555` for secondary text, `--line` `#d9d9d9` for rules.

The page body stays white, single column, 800px at most, and must read well on a phone. The PDF is A4, white with black text and red headings, without the black band or buttons. The site has one light theme; a dark-mode browser extension such as Dark Reader can make it look different.

Keep the static font files. A variable font makes Chrome store the PDF text as Type 3 fonts, which some job portals may read badly.

## Content rules

- Contact details are email and LinkedIn only. Never add a phone number or home address.
- Never name a client, or add details that would identify one.
- Never add salary or other personal details.
- Never invent or guess a fact, date or figure. Use only what Ajo has given, and ask if something is missing.
- Keep the PDF within two pages.

## Checking a change

Before pushing, look at both pages at desktop and phone width, then make the PDF from the repository folder and check it is two pages or fewer with selectable text:

```sh
google-chrome --headless --no-pdf-header-footer --virtual-time-budget=5000 \
  --print-to-pdf=/tmp/resume.pdf "file://$PWD/index.html"
```

After pushing, check that the "Update site and PDF" run passed and that the live pages and https://theajojohn.github.io/resume.pdf show the change. Browsers can hold on to the old `style.css` for a few minutes; a hard refresh (Ctrl+Shift+R) clears it.

## Working with Ajo

- Discuss new ideas first, and build only on a clear go.
- "DBJS" means "don't build, just say": answer without changing anything.
- "SBN" means "start building now".
