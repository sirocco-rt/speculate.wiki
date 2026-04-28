# Editing Documentation

How to edit and maintain the Speculate wiki.

> ← Back to [[Developer Notes]]

---

## Overview

The Speculate wiki is a **separate Git repository** from the main codebase. It is not versioned alongside the code — you clone, edit, commit, and push it independently.

| | Speculate Code | Speculate Wiki |
|---|---|---|
| **Repo URL** | `github.com/sirocco-rt/speculate.git` | `github.com/sirocco-rt/speculate.wiki.git` |
| **Local path** | `/srv/agww1g17/speculate/` | `/srv/agww1g17/speculate.wiki/` |
| **Default branch** | `main` | `master` |
| **Versioned together?** | No | No |

## Cloning the Wiki

If you haven't already:

```bash
git clone https://github.com/sirocco-rt/speculate.wiki.git
```

## Editing Pages

Each wiki page is a Markdown file (`.md`). The filename becomes the page title:

| Filename | Wiki Page Title |
|----------|----------------|
| `Home.md` | Home |
| `Installation.md` | Installation |
| `Developer-Notes.md` | Developer Notes |
| `Developer-Notes-—-Commit-Conventions.md` | Developer Notes — Commit Conventions |

Edit files with any text editor or VS Code, then push:

```bash
cd speculate.wiki
git add -A
git commit -m "docs: update training tool page"
git push origin master
```

> **Note:** The wiki uses the `master` branch (not `main`).

## Source-Grounded Workflow

Before rewriting prose, verify against code:

- Read the owning notebook or backend file first.
- Check defaults, options, equations, and hosted/local behaviour against
  code.
- Keep an internal claim ledger while auditing pages so old wording is
  not copied forward after implementation changes.
- If code does not justify a recommendation, ask the project owner or
  keep the wording neutral.

The repository's documentation agent file
(`.github/agents/Documentation.agent.md`) records the canonical voice,
page structure, and forbidden patterns enforced across this wiki.

## Creating New Pages

1. Create a new `.md` file. Use hyphens for spaces in the filename:
   ```
   My-New-Page.md
   ```
2. Add a link in `_Sidebar.md` for navigation:
   ```markdown
   - [[My New Page]]
   ```
3. Commit and push.

## Nesting Pages

GitHub Wiki doesn't have true folder hierarchy. We simulate it with **naming conventions** and **sidebar indentation**:

- Parent page: `Developer-Notes.md`
- Child page: `Developer-Notes-—-Commit-Conventions.md`

In the sidebar, indent children with spaces:

```markdown
- [[Developer Notes]]
  - [[Developer Notes — Commit Conventions]]
  - [[Developer Notes — Editing Documentation]]
```

The parent page should link to its children:

```markdown
### Sub-pages
- **[[Developer Notes — Commit Conventions]]** — Description here
- **[[Developer Notes — Editing Documentation]]** — Description here
```

## Special Files

| File | Purpose |
|------|---------|
| `Home.md` | Landing page of the wiki |
| `_Sidebar.md` | Navigation panel shown on every page |
| `_Footer.md` | Footer shown on every page (optional — not yet created) |

## Editing Online

You can also edit pages directly on GitHub at:
`https://github.com/sirocco-rt/speculate/wiki`

Changes made online will need to be pulled locally:

```bash
cd speculate.wiki
git pull origin master
```

## Tips

- Use `[[Page Name]]` syntax to link between wiki pages
- Use standard Markdown for formatting, code blocks, tables, images
- Keep page names concise — they appear in the browser URL
- Preview your Markdown in VS Code before pushing (Ctrl+Shift+V)
