# jakubpawelczak.com

Personal academic website for Jakub M. Pawelczak, Assistant Professor of Economics at Universidad del Pacífico.

Static HTML + CSS, no build step. Hosted on Netlify, which serves this GitHub repo
(`qbapawelczak/website-v2`, branch `main`) as is.

## Layout

```
.
├── index.html          single-page site: bio + research
├── assets/
│   ├── css/style.css
│   └── figures/        photo + per-paper thumbnails
├── papers/             PDFs
├── cv/                 CV PDF
└── teaching/           teaching subpage + syllabi
```

## Publishing changes (how the live site gets updated)

Netlify redeploys automatically about a minute after a push to `main`.
Nothing on the live site changes until the files are committed **and** pushed.

From VS Code: open this folder, go to **Source Control** (Ctrl+Shift+G), click **+** next to
each file you want online (not "Stage All": drafts such as a new CV would go online too),
type a message, click **Commit**, then **Sync Changes** / **Push**. If VS Code says there are
no staged changes and offers to stage everything and commit, click **Cancel** and use **+** first.

From a terminal:

```
git status                                                 # what changed
git add index.html assets papers teaching netlify.toml     # the site itself
git commit -m "Describe the change"
git push
```

Add a new CV with `git add cv/NAME.pdf`, and README.md or .gitignore if you edited them.

Everything committed is public, including files nothing links to.
Files named `*_old.*` are ignored by git on purpose: keep backups that way and they never go online.

Old PDF addresses (for example the "most recent version" links printed inside older paper PDFs)
are redirected to their current location in `netlify.toml`.

## Local preview

```
cd website-v2
python -m http.server 8000
# open http://localhost:8000
```

## Adding a paper

1. Drop the PDF in `papers/`.
2. Drop a thumbnail (PNG, ideally ~1200px wide so it stays sharp on phones and Retina screens)
   in `assets/figures/papers/`. A crisp crop straight from the paper's PDF:
   `pdftoppm -r 180 -f PAGE -l PAGE -x X -y Y -W W -H H -png -singlefile paper.pdf out`.
3. Copy one of the `<article class="paper">` blocks in `index.html`, give it a new `id`, and edit
   the title, authors, thumbnail, links, and abstract. The **Abstract** button needs no extra
   setup: it opens the abstract of its own paper (a paper without an abstract simply shows no
   button). Papers appear in the order of the blocks.
