# Bhaavanaa Thumu — personal website

A one-page academic site in the style of [l-mathur.github.io](https://l-mathur.github.io/)
(both are built on [Jon Barron's template](https://github.com/jonbarron/jonbarron.github.io)).
Plain HTML and CSS, no build step, so GitHub Pages can serve it as-is. The text
was drafted from `../sop.md` (statement of purpose V9); re-read it before publishing.

```
website/
├── index.html        the whole page
├── stylesheet.css    styling (Lato font, link colours, mobile layout)
├── data/             photo, CV, logos (see data/README.md)
├── .nojekyll         tells GitHub Pages to serve the files exactly as written
└── README.md         this file
```

Everything in **bold red** on the page is a placeholder (`class="ph"` in the
HTML). Fill it in or delete it before publishing; the checklist is at the end.

---

## 1. Preview locally

Double-click `index.html` and it opens in your browser. For the exact behaviour
GitHub Pages will have (relative paths, fonts), serve the folder instead:

```bash
cd website
python3 -m http.server 8000 --bind 127.0.0.1
```

then open <http://127.0.0.1:8000> and press `Ctrl+C` in the terminal when done.

---

## 2. Host it on GitHub Pages (free, `https://<username>.github.io`)

GitHub gives every account one "user site" at `https://<username>.github.io`.
The repository **must** be named exactly `<username>.github.io`, so the GitHub
username becomes part of the web address: pick one you are happy to put on a CV
(for example `bhaavanaathumu` gives `https://bhaavanaathumu.github.io`).

### Option A: no command line (upload in the browser)

1. Sign in at <https://github.com> (create a free account if needed; note the username).
2. Click **+** (top right) → **New repository**.
   - Repository name: `<username>.github.io` (replace with your username, keep `.github.io`).
   - Visibility: **Public** (required for free Pages hosting).
   - Leave "Add a README" unchecked. Click **Create repository**.
3. On the empty-repository page click **uploading an existing file**.
4. Drag the *contents* of this `website` folder into the browser window:
   `index.html`, `stylesheet.css`, `.nojekyll` and the `data` folder.
   (Drag the files themselves, not the `website` folder, so `index.html` ends up
   at the top level of the repository.)
5. Commit message: `Initial site`. Click **Commit changes**.
6. Repository **Settings** → left sidebar **Pages**.
   Under **Build and deployment**: Source = **Deploy from a branch**,
   Branch = **main**, folder = **/ (root)**. Click **Save**.
7. Wait one to two minutes, refresh the Pages settings page, and the banner
   shows **Your site is live at https://<username>.github.io**. Open it.

To update later: open the file on GitHub, click the pencil icon, edit, **Commit
changes**. The live site updates within about a minute. Images: open the `data`
folder on GitHub → **Add file → Upload files**.

### Option B: command line (git)

```bash
# one-time setup
cd website
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<username>/<username>.github.io.git
git push -u origin main
```

Then do step 6 above once (Settings → Pages → Deploy from a branch → main / root).

```bash
# every later update
git add .
git commit -m "Update news and CV"
git push
```

GitHub will ask you to sign in on the first push; a browser window or a
personal access token both work.

### If the page shows a 404 or old content

- Check the repository name is exactly `<username>.github.io` with your real
  username, and that `index.html` is at the top level (not inside `website/`).
- Settings → Pages must say "Deploy from a branch", branch `main`, folder `/ (root)`.
- Give it two minutes after each push, then hard-refresh (`Ctrl+Shift+R`).
- The **Actions** tab shows the "pages build and deployment" run; a red ✕ there
  has the error message.

### Optional: a custom domain

If you later buy a domain such as `bhaavanaathumu.com`, add it under
Settings → Pages → Custom domain and follow GitHub's
[custom-domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
The `<username>.github.io` address keeps working as well.

---

## 3. Placeholder checklist

Search `index.html` for `class="ph"` (every placeholder carries it) or for the
word `PLACEHOLDER`. For each one, either write the real text and delete
`class="ph"` so it turns black, or delete the whole element.

Already filled in from the SOP (check the wording): Delta Air Lines role and
projects, the CMU master's and MultiComp Lab work, the three papers with links,
the attention-mechanism and discourse-analysis projects, the four undergraduate
internships (topics only).

Header
- [ ] CMU master's program name and graduation year
- [ ] Undergraduate university (with link)
- [ ] Google Scholar, GitHub, LinkedIn, Twitter URLs (currently `.../PLACEHOLDER`); delete any you do not use
- [ ] Email, written as `name_at_domain_dot_com` to slow down scrapers
- [ ] Photo: add `data/profile.jpg`, point the `<img>` at it, delete the red note
- [ ] CV: add `data/Bhaavanaa_Thumu_CV.pdf`

News
- [ ] Top item (EMNLP presentation or similar), or delete it
- [ ] Month/year you joined Delta; month/year and degree for the CMU graduation

Papers
- [ ] Social Caption: add Code / Website links if public, otherwise delete the red note
- [ ] One or two sentences each for the IJUFKS 2022 and IEEE TALE 2021 papers

Research Projects
- [ ] Attention mechanisms: course or lab, term, the six mechanisms, hardware, code link
- [ ] Bridging anaphora: course or lab, term, corpus, method, finding
- [ ] Internships: host institutions and years, one line per internship
- [ ] Optional extra project block: fill in or delete

Work Experience and Education
- [ ] Delta start month/year
- [ ] Role and dates at the MultiComp Lab
- [ ] Host institutions and dates for the research internships (three rows provided; split or merge as needed)
- [ ] CMU: years, degree, department; undergraduate: university, years, degree
- [ ] Logos in `data/` replacing `logo_placeholder.svg` (Delta, CMU, internship hosts, universities)

Teaching, Service, Honors, Talks, Miscellaneous
- [ ] Fill in or delete each section (delete the whole `<table>` heading block and the list that follows it)

Footer
- [ ] "last updated on" date; update it whenever you change the page

Two sentences worth a second look before publishing: "I am applying to PhD
programs for Fall 2027" in the first paragraph (delete it if you would rather not
say so publicly), and "independently developed" in the Delta paragraph, which
is taken from the SOP.

---

## 4. Editing tips

- Each section is a `<table>` with an `<h2 id="...">` heading followed by its
  content. To reorder sections, move those blocks; to drop one, delete the block
  and its link in the `<nav class="section-links">` at the top.
- A new paper is a copy of an `<article class="paper">` block; number them
  newest first like the reference site.
- A new job or degree is a copy of a `<div class="experience-item">` block.
- Links open in a new tab by default (`<base target="_blank">` in the head);
  the section links at the top use `target="_self"` to scroll instead.
- Keep images small (photo under 300 KB, logos under 50 KB) so the page loads fast.
