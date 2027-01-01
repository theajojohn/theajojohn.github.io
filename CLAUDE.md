# Ajo John's resume site

Guide for Claude when working in this repository. Live at https://theajojohn.github.io/

**Keep this file current.** Any change to how the site works, looks or is organised updates this file in the same commit. A wording-only edit to the resume needs no change here unless it makes something below untrue.

This repository is public, including its history, commit messages and this file. Never write anything here that Ajo would not want a stranger to read.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The resume. The only source for both the web page and the PDF. |
| `projects.html` | The Projects page. Two groups, "Finance work" and "Things I've built", filled from labelled GitHub repositories and any cards added by hand. |
| `style.css` | The look of both pages, and of the PDF (the `@media print` part). |
| `robots.txt`, `sitemap.xml` | Tell search engines they may read the site and which pages it has. |
| `fonts/` | Source Sans 3 in weights 400, 600 and 700, with its licence. |
| `files/` | Reports and models that project cards link to. Create it when first needed. |
| `.github/workflows/site.yml` | Makes the PDF and publishes the site. |

It is plain HTML and CSS, with one short script in `projects.html` and a block of search data in `index.html`. No framework, build tool or Markdown source. Keep it that way: Ajo edits `index.html` by hand on GitHub.

## How publishing works

Every push to `main` goes live. There is no staging step. The workflow:

1. Stops if `index.html` contains `class="todo"` (see "Unfinished notes").
2. Prints `index.html` to `resume.pdf` with headless Chrome.
3. Copies `index.html`, `projects.html`, `style.css`, `robots.txt`, `sitemap.xml`, `resume.pdf`, `fonts/` and `files/` into the published site. Nothing else is published, so a new page or folder must be added to the "Collect the site" step.
4. Deploys to GitHub Pages. The Pages source in the repository settings must stay "GitHub Actions".

GitHub emails Ajo when a run fails, and the Actions tab says why.

`resume.pdf` is made on each run and is not stored in the repository. Don't commit one. The "Download CV" button downloads it as `Ajo-John-CV.pdf`. It is the full CV and has no page limit.

## Editing the resume

- Each part of `index.html` starts with a labelled comment, such as `===== EXPERIENCE =====`. Keep those labels and the plain structure.
- A job is an `<h3>` (firm, city), a `<p class="when">` (title and dates), then `<h4>` groups with bullet lists.
- Sections run in this order: Summary, Core skills, Experience, Education, Certifications, Languages.
- There is no Achievements section. Each achievement sits where it was earned, in a `<ul class="wins">`, which gives it a small red marker. In a job, that list goes first, straight under the title and dates.
- Education and Certifications share one layout, newest first: a `<div class="entry">` with the date on the left (above, on a phone) and the details beside a thin line. `main` makes the line red and the heading larger, and is for the Chartered Accountant entry only. Education is ordered by finish date and shows only that date, never a start date or range. A degree still in progress shows "Expected" and the month, with "(pursuing)" after its name; drop both words when it is finished.
- Always show the school as "Kendriya Vidyalaya Sangathan". Ajo insists on it.
- Certifications: name, issuer, month and year. Where there is a public verification page, the name links to it. Show the platform in brackets, such as "(Coursera)", and don't print credential numbers. For Udemy, the instructor goes in the issuer's place, and a year in the course title is left out, because Udemy changes it every year.
- Write `&` as `&amp;`.
- The buttons at the top, in order: "Hire me" (solid red; email with the subject "Opportunity for Ajo John"), "Request resume" (email with the subject "Resume request" and a short form for role and company), "Download CV" (the PDF) and "Projects". On a phone they sit in two rows of two. If the email address changes, change it in both email buttons and in the contact line.
- Anything inside `class="web-only"` shows on the website and is left out of the PDF. `class="pdf-only"` is the reverse, used for the small line at the top of the PDF and the "Personal Website" link.
- In the contact line, links show as names, not addresses: "LinkedIn" on the page and in the PDF, and "Personal Website" (this site) in the PDF only. They are underlined in the PDF so they read as links.
- The PDF has no link to the Projects page. Add one only if Ajo asks.

**Unfinished notes:** wrap a point to settle in `<mark class="todo">...</mark>`. It shows in yellow and blocks publishing until removed. Pushed notes are still public in the repository, so use this for local drafts only.

## Adding a project

**From GitHub (no edit to the site):** when someone opens `projects.html`, its script asks GitHub's public API for theajojohn's public repositories and adds a card for each one that has one of two topics, most recently pushed first:

| Topic | Group on the page | When the group is empty |
| --- | --- | --- |
| `portfolio` | "Finance work" | Says "Coming soon." |
| `other-project` | "Things I've built" | Hidden, heading included |

A repository with neither topic doesn't show. One with both goes under "Finance work". To add a topic: open the repository, click the gear next to "About", type the topic under Topics, and save. The description in the same box is the text on the card. Removing the topic removes the card.

Each card has the name, the description, a "View code" button, and an "Try it" button when the repository has its own GitHub Pages site. The title is the repository name unless the `titles` list in the script gives another, as it does for `cat-drills` ("Aptitude Practice Drills") and `calculators` ("Calculators").

- Ajo chooses what to label. Never add or remove a topic without being asked.
- Private repositories never appear. Only the first 100 repositories are read.
- No key or login is used, and none may be added: the page is public. GitHub limits such requests to 60 an hour per visitor's network.
- If GitHub can't be reached or refuses, the page shows only the cards added by hand, and "Coming soon." under "Finance work" if it has none.
- Names and descriptions are inserted as text, never as HTML. Keep it so.

**By hand (a report or model not on GitHub):** copy the sample `<article class="card">` from the comment in `projects.html`, paste it just under `<div class="cards">` in the right group, and fill in the title, a two-line summary and the links. Put linked files in `files/`.

The "coming soon" line hides itself once "Finance work" has a card.

Only add projects Ajo asks to show.

## Being found on Google

The aim is for searches of Ajo's name to find the site. None of this shows on the pages:

- **Title and description:** each page has its own in its `<head>`, with "Ajo John, Chartered Accountant" in both titles. Ajo wants no city in the titles; it stays in the descriptions and the search data.
- **Canonical link:** each page names its own full address, so Google doesn't treat `/` and `/index.html` as two pages.
- **Search data:** the `application/ld+json` block in `index.html` (schema.org Person) gives name, job title, city, site address, and LinkedIn and GitHub profiles. Use only public facts that match the resume, and no email or phone. If the title, city or a profile link changes, change it here too.
- **`sitemap.xml`:** lists the pages. A new page needs its own title, description and canonical link, and a line here.
- **`robots.txt`:** allows everything and points to the sitemap.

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

## Checking a change

Match the check to the change, and check once:

- **Small text edits:** one quick check that the change is live. Nothing more.
- **Design or code changes:** before pushing, look at the changed pages at desktop and phone width, and at the PDF. After pushing, check that the "Update site and PDF" run passed and the change is live.

To make the PDF locally:

```sh
google-chrome --headless --no-pdf-header-footer --virtual-time-budget=5000 \
  --print-to-pdf=/tmp/resume.pdf "file://$PWD/index.html"
```

Browsers can hold on to the old `style.css` for a few minutes; a hard refresh (Ctrl+Shift+R) clears it.

## Working with Ajo

- Discuss new ideas first, and build only on a clear go.
- "DBJS" means "don't build, just say": answer without changing anything.
- "SBN" means "start building now".
