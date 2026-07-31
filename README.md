# HVAC Control Logic Documentation

A beginner-friendly documentation site (built with **MkDocs Material**) that translates the
Caterpillar HVAC Simulink control library into engineer-friendly pages.

**You do not need to know how to code to use this.** Everything you edit is plain text
(Markdown). GitHub rebuilds and publishes the website for you automatically.

---

## 📁 What's in this folder

```
hvac-controls-docs/
├─ mkdocs.yml                     ← site settings + the left-hand menu (you edit this)
├─ requirements.txt               ← ingredients (leave alone)
├─ .github/workflows/ci.yml       ← the auto-publish robot (leave alone)
└─ docs/                          ← ALL your content lives here
   ├─ index.md                    ← the homepage
   ├─ how-to-read.md
   ├─ glossary.md
   ├─ logic/
   │  ├─ index.md
   │  ├─ condenser-fan-control.md ← the finished worked example
   │  └─ ...one .md file per control...
   └─ _templates/
      └─ logic-page-template.md   ← copy this to start a new page
```

## ✍️ To add or edit a page

1. Open the `.md` file in `docs/logic/` (or copy the template for a new one).
2. Edit the text. It's just words, tables, and headings.
3. Save. If working on GitHub.com, click **Commit changes**.
4. Wait ~1 minute — the site rebuilds and publishes itself.

To make a **new** control page:

1. Copy `docs/_templates/logic-page-template.md` into `docs/logic/`.
2. Rename it (e.g., `cab-blower-control.md`).
3. Add a matching line under `nav:` in `mkdocs.yml`.
4. Fill in the `<PLACEHOLDERS>` and commit.

## 🖥️ (Optional) Preview on your own computer

Only if you want a live local preview before publishing:

```bash
pip install -r requirements.txt
mkdocs serve
```

Then open <http://127.0.0.1:8000> in your browser. Edits show up instantly.

## 🚀 Publishing

Publishing is automatic. Every time a change is saved to the `main` branch, the robot in
`.github/workflows/ci.yml` rebuilds the site and pushes it to the `gh-pages` branch. Your live
site appears at `https://<your-org-or-username>.github.io/<repo-name>`.

See **TUTORIAL** (the Word document that came with this kit) for click-by-click setup with
zero prior GitHub experience.
