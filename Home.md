<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Mechanica — Repository Wiki</h1>
<p><strong>Mechanica</strong> is a community-maintained course-notes site for the Bachelor of Science in Mechanical Engineering programme, built and kept up by the <strong>University of San Carlos SOLIDWORKS® User Group (USC‑SWUG)</strong> — a chapter of the <a href="https://blogs.solidworks.com/solidworksblog/2024/08/the-solidworks-user-group-network-a-community-by-users-for-users.html">SOLIDWORKS User Group Network</a>.</p>
<p>It's a static documentation site (built with <a href="https://vitepress.dev/">VitePress</a>) whose real content — the course notes — actually lives in shared <strong>Google Docs</strong>, so students without any Git/GitHub experience can contribute by editing or commenting on a Doc, while the site pulls that content in automatically at build time.</p>
<hr>
<h2>1. What it does, in one paragraph</h2>
<p>Every course has a Google Doc where students collaboratively write notes. A GitHub Actions workflow, on every push to <code>main</code>, uses a Google service account to export each of those Docs, convert them to Markdown, and inject that Markdown into the matching page on the built site. The result is deployed to GitHub Pages. Anyone can also skip Google Docs entirely and edit the checked-in Markdown files directly via a normal fork → branch → PR flow.</p>
<hr>
<h2>2. Repository layout</h2>
<pre><code>mechanica/
├── documentId.yaml              # course code → Google Doc ID map (the "glue")
├── package.json                 # npm scripts + deps (vitepress, googleapis, mammoth, turndown...)
├── scripts/
│   └── fetchDocuments.js        # pulls each Google Doc, converts it, saves as Markdown
├── docs/
│   ├── index.md                 # VitePress home page (hero + feature cards)
│   ├── introduction/
│   │   ├── about.md             # what Mechanica / USC-SWUG is
│   │   ├── contributions.md     # how to contribute (Docs or Markdown)
│   │   └── resources.md         # table of Google Doc links + textbook recs
│   ├── courses/
│   │   ├── em1101.md            # Calculus I        (has real content)
│   │   ├── em1202.md            # Calculus II       (has real content)
│   │   ├── me2104.md            # Thermodynamics I  (has real content)
│   │   ├── me2207.md            # Thermodynamics II (has real content)
│   │   ├── me2208.md            # Fluid Mechanics   (placeholder/stub)
│   │   ├── mes2103.md           # Statics of Rigid Bodies      (placeholder/stub)
│   │   └── mes2204.md           # Statics of Deformable Bodies (placeholder/stub)
│   ├── public/                  # logo, screenshots used in docs
│   └── .vitepress/
│       ├── config.mts           # site config: nav, sidebar, edit-link logic, theme
│       ├── utils.ts             # getContent() — stitches fetched notes into pages
│       └── theme/               # thin custom theme (adds vitepress-carbon feature cards)
└── .github/
    ├── workflows/deploy.yml     # CI: fetch docs → build → deploy to GitHub Pages
    └── CODE_OF_CONDUCT.md
</code></pre>
<p>Two directories are referenced in code but <strong>not committed</strong> — they're generated at build time and are gitignored: <code>docs/notes/*</code> (the Markdown converted from each Google Doc) and <code>docs/public/images/*</code> (images extracted from those Docs). A <code>credentials.json</code> file (the Google service-account key, when run locally) is also gitignored.</p>
<hr>
<h2>3. How the Google Docs → site pipeline works</h2>
<p>This is the most distinctive part of the project, spread across three files:</p>
<ol>
<li>
<p><strong><code>documentId.yaml</code></strong> — a flat map of course code → Google Doc file ID, e.g.:</p>
<pre><code class="language-yaml">me2207: 1nuNDjttOjDZIs_j2TJA9LlFQA7ktUZFtbGcfNKyh4nk
me2208: 14w9tLZZQFXTbWtlWZwht7FXWA8rJCIWLvbtH4ZJa1ss
</code></pre>
<p>Six of the seven course codes are registered here; <strong><code>mes2103</code> currently has no entry</strong>, which is why its course page stays a stub (see §5).</p>
</li>
<li>
<p><strong><code>scripts/fetchDocuments.js</code></strong> (run via <code>npm run docs:fetch</code>):</p>
<ul>
<li>Authenticates to the Google Drive API using a service account (credentials read from the <code>GCP_CREDENTIALS</code> env var in CI, or a local <code>credentials.json</code>), scoped to <code>drive.readonly</code>.</li>
<li>For every ID in <code>documentId.yaml</code>, exports the Doc as <code>.docx</code>.</li>
<li>Runs it through <strong>mammoth</strong> (docx → HTML, with a custom image handler that writes each embedded image to <code>docs/public/images/</code> and rewrites its <code>src</code>), then <strong>Turndown</strong> (HTML → Markdown).</li>
<li>Writes the result to <code>docs/notes/&lt;documentId&gt;.md</code>.</li>
</ul>
</li>
<li>
<p><strong><code>docs/.vitepress/utils.ts</code></strong> (<code>getContent()</code>), wired into <code>config.mts</code> as a Vite plugin:</p>
<ul>
<li>For any file under <code>docs/courses/</code>, it extracts the course code from the path, looks up its Doc ID in <code>documentId.yaml</code>, reads the matching <code>docs/notes/&lt;id&gt;.md</code>, and <strong>appends that Markdown to the page's source</strong> at build time.</li>
<li>If no Doc ID is registered, or the fetched file doesn't exist yet, it appends an <code>Under Construction</code> warning callout instead.</li>
</ul>
</li>
</ol>
<p>So each <code>docs/courses/&lt;code&gt;.md</code> file you see in the repo is really just the <strong>static half</strong> of a course page (title + a hand-maintained quick-reference formula table); the <strong>live half</strong> — the actual student notes — is fetched and merged in only during the build.</p>
<hr>
<h2>4. Site configuration highlights (<code>config.mts</code>)</h2>
<ul>
<li><strong>Base path</strong>: <code>/mechanica/</code> (GitHub Pages project-site convention).</li>
<li><strong>Sidebar</strong>: two sections, <em>Introduction</em> (About / Contributions / Resources) and <em>Courses</em> (all 7 courses, labelled with friendly names rather than course codes).</li>
<li><strong>Custom edit-link logic</strong>: the "Edit this page" link is dynamically generated per page —
<ul>
<li>if the current page is a course page <strong>and</strong> has a registered Doc ID → link straight to the <strong>Google Doc</strong>.</li>
<li>otherwise → fall back to the <strong>GitHub edit page</strong> for that Markdown file.</li>
</ul>
</li>
<li><strong>Theme</strong>: default VitePress theme extended with <code>vitepress-carbon</code>'s <code>VPFeatures</code> component, used for the icon/feature grid on the homepage (Google Documents / Core Subjects / Formula Sheets).</li>
<li><strong>Math support</strong>: <code>markdown: { math: true }</code> (via <code>markdown-it-mathjax3</code>) — course notes are full of LaTeX (<code>$...$</code>), as seen throughout <code>em1101.md</code>.</li>
<li><code>ignoreDeadLinks: true</code> — tolerant of unresolved links, presumably because several course pages are still stubs.</li>
</ul>
<hr>
<h2>5. Current content status</h2>

Course code | Course name | Google Doc registered? | Page content
-- | -- | -- | --
em1101 | Calculus I | ✅ | Full notes (180 lines)
em1202 | Calculus II | ✅ | Full notes (124 lines)
me2104 | Thermodynamics I | ✅ | Full notes (91 lines)
me2207 | Thermodynamics II | ✅ | Full notes (36 lines)
me2208 | Fluid Mechanics | ✅ | Stub only (title + empty sections)
mes2204 | Statics of Deformable Bodies | ✅ | Stub only
mes2103 | Statics of Rigid Bodies | ❌ (no entry in documentId.yaml) | Stub / will render "Under Construction"

</body></html><!--EndFragment-->
</body>
</html># Mechanica — Repository Wiki

**Mechanica** is a community-maintained course-notes site for the Bachelor of Science in Mechanical Engineering programme, built and kept up by the **University of San Carlos SOLIDWORKS® User Group (USC‑SWUG)** — a chapter of the [[SOLIDWORKS User Group Network](https://blogs.solidworks.com/solidworksblog/2024/08/the-solidworks-user-group-network-a-community-by-users-for-users.html)](https://blogs.solidworks.com/solidworksblog/2024/08/the-solidworks-user-group-network-a-community-by-users-for-users.html).

It's a static documentation site (built with [[VitePress](https://vitepress.dev/)](https://vitepress.dev)) whose real content — the course notes — actually lives in shared **Google Docs**, so students without any Git/GitHub experience can contribute by editing or commenting on a Doc, while the site pulls that content in automatically at build time.

---

## 1. What it does, in one paragraph

Every course has a Google Doc where students collaboratively write notes. A GitHub Actions workflow, on every push to `main`, uses a Google service account to export each of those Docs, convert them to Markdown, and inject that Markdown into the matching page on the built site. The result is deployed to GitHub Pages. Anyone can also skip Google Docs entirely and edit the checked-in Markdown files directly via a normal fork → branch → PR flow.

---

## 2. Repository layout

```
mechanica/
├── documentId.yaml              # course code → Google Doc ID map (the "glue")
├── package.json                 # npm scripts + deps (vitepress, googleapis, mammoth, turndown...)
├── scripts/
│   └── fetchDocuments.js        # pulls each Google Doc, converts it, saves as Markdown
├── docs/
│   ├── index.md                 # VitePress home page (hero + feature cards)
│   ├── introduction/
│   │   ├── about.md             # what Mechanica / USC-SWUG is
│   │   ├── contributions.md     # how to contribute (Docs or Markdown)
│   │   └── resources.md         # table of Google Doc links + textbook recs
│   ├── courses/
│   │   ├── em1101.md            # Calculus I        (has real content)
│   │   ├── em1202.md            # Calculus II       (has real content)
│   │   ├── me2104.md            # Thermodynamics I  (has real content)
│   │   ├── me2207.md            # Thermodynamics II (has real content)
│   │   ├── me2208.md            # Fluid Mechanics   (placeholder/stub)
│   │   ├── mes2103.md           # Statics of Rigid Bodies      (placeholder/stub)
│   │   └── mes2204.md           # Statics of Deformable Bodies (placeholder/stub)
│   ├── public/                  # logo, screenshots used in docs
│   └── .vitepress/
│       ├── config.mts           # site config: nav, sidebar, edit-link logic, theme
│       ├── utils.ts             # getContent() — stitches fetched notes into pages
│       └── theme/               # thin custom theme (adds vitepress-carbon feature cards)
└── .github/
    ├── workflows/deploy.yml     # CI: fetch docs → build → deploy to GitHub Pages
    └── CODE_OF_CONDUCT.md
```

Two directories are referenced in code but **not committed** — they're generated at build time and are gitignored: `docs/notes/*` (the Markdown converted from each Google Doc) and `docs/public/images/*` (images extracted from those Docs). A `credentials.json` file (the Google service-account key, when run locally) is also gitignored.

---

## 3. How the Google Docs → site pipeline works

This is the most distinctive part of the project, spread across three files:

1. **`documentId.yaml`** — a flat map of course code → Google Doc file ID, e.g.:
   ```yaml
   me2207: 1nuNDjttOjDZIs_j2TJA9LlFQA7ktUZFtbGcfNKyh4nk
   me2208: 14w9tLZZQFXTbWtlWZwht7FXWA8rJCIWLvbtH4ZJa1ss
   ```
   Six of the seven course codes are registered here; **`mes2103` currently has no entry**, which is why its course page stays a stub (see §5).

2. **`scripts/fetchDocuments.js`** (run via `npm run docs:fetch`):
   - Authenticates to the Google Drive API using a service account (credentials read from the `GCP_CREDENTIALS` env var in CI, or a local `credentials.json`), scoped to `drive.readonly`.
   - For every ID in `documentId.yaml`, exports the Doc as `.docx`.
   - Runs it through **mammoth** (docx → HTML, with a custom image handler that writes each embedded image to `docs/public/images/` and rewrites its `src`), then **Turndown** (HTML → Markdown).
   - Writes the result to `docs/notes/<documentId>.md`.

3. **`docs/.vitepress/utils.ts`** (`getContent()`), wired into `config.mts` as a Vite plugin:
   - For any file under `docs/courses/`, it extracts the course code from the path, looks up its Doc ID in `documentId.yaml`, reads the matching `docs/notes/<id>.md`, and **appends that Markdown to the page's source** at build time.
   - If no Doc ID is registered, or the fetched file doesn't exist yet, it appends an `Under Construction` warning callout instead.

So each `docs/courses/<code>.md` file you see in the repo is really just the **static half** of a course page (title + a hand-maintained quick-reference formula table); the **live half** — the actual student notes — is fetched and merged in only during the build.

---

## 4. Site configuration highlights (`config.mts`)

- **Base path**: `/mechanica/` (GitHub Pages project-site convention).
- **Sidebar**: two sections, *Introduction* (About / Contributions / Resources) and *Courses* (all 7 courses, labelled with friendly names rather than course codes).
- **Custom edit-link logic**: the "Edit this page" link is dynamically generated per page —
  - if the current page is a course page **and** has a registered Doc ID → link straight to the **Google Doc**.
  - otherwise → fall back to the **GitHub edit page** for that Markdown file.
- **Theme**: default VitePress theme extended with `vitepress-carbon`'s `VPFeatures` component, used for the icon/feature grid on the homepage (Google Documents / Core Subjects / Formula Sheets).
- **Math support**: `markdown: { math: true }` (via `markdown-it-mathjax3`) — course notes are full of LaTeX (`$...$`), as seen throughout `em1101.md`.
- `ignoreDeadLinks: true` — tolerant of unresolved links, presumably because several course pages are still stubs.

---

## 5. Current content status

| Course code | Course name | Google Doc registered? | Page content |
|---|---|---|---|
| `em1101` | Calculus I | ✅ | Full notes (180 lines) |
| `em1202` | Calculus II | ✅ | Full notes (124 lines) |
| `me2104` | Thermodynamics I | ✅ | Full notes (91 lines) |
| `me2207` | Thermodynamics II | ✅ | Full notes (36 lines) |
| `me2208` | Fluid Mechanics | ✅ | Stub only (title + empty sections) |
| `mes2204` | Statics of Deformable Bodies | ✅ | Stub only |
| `mes2103` | Statics of Rigid Bodies | ❌ *(no entry in `documentId.yaml`)* | Stub / will render "Under Construction" |

---

## 6. CI/CD (`.github/workflows/deploy.yml`)

Triggered on every push to `main` (plus manual `workflow_dispatch`):

1. Checkout repo.
2. Set up Node 20, install deps (`npm ci`).
3. **`npm run docs:fetch`** — pulls all Google Docs, using the `GCP_CREDENTIALS` repository secret for auth.
4. **`npm run docs:build`** — builds the VitePress site (this is the step where `getContent()` merges fetched notes into course pages).
5. Upload the built `docs/.vitepress/dist` as a Pages artifact and deploy to **GitHub Pages**.

---

## 7. Contributing

Two supported paths (from `docs/introduction/contributions.md`):

- **Notes via Google Docs** (no Git needed): open the course's Google Doc (linked from the Resources page, or via the page's "Edit this page" link), request **Editor** access (or use **Suggesting** mode / comments if you only have Commenter access), and edit directly. Changes show up on the site the next time the site is rebuilt/deployed.
- **Markdown via GitHub**: standard fork → branch → commit → PR workflow against `main`, for changes to the static Markdown files (course stubs, intro pages, config, etc.).

Contributors are asked to read the repo's Contributor Covenant–based `CODE_OF_CONDUCT.md` first.

---

## 8. Running it locally

```bash
npm install

# Optional — only needed to pull live Google Doc content;
# requires a Google service-account credentials.json with Drive read access
npm run docs:fetch

npm run docs:dev       # local dev server
npm run docs:build     # production build → docs/.vitepress/dist
npm run docs:preview   # preview the production build
```

Without a valid `credentials.json` / `GCP_CREDENTIALS`, `docs:fetch` will fail per-course (caught individually in `fetchDocuments.js`), and course pages will simply render their "Under Construction" fallback — so `docs:dev`/`docs:build` still work fine for editing the static parts of the site.

---

## 9. Quick reference: key files and what they're for

| File | Purpose |
|---|---|
| `documentId.yaml` | Source of truth mapping course codes to Google Doc IDs |
| `scripts/fetchDocuments.js` | Google Drive → docx → Markdown conversion pipeline |
| `docs/.vitepress/config.mts` | Site nav/sidebar, theme, dynamic edit-links, Vite plugin wiring |
| `docs/.vitepress/utils.ts` | Injects fetched course notes into course pages at build time |
| `docs/.vitepress/theme/index.js` | Adds Carbon-style feature cards to the homepage |
| `docs/courses/*.md` | Per-course static shell (title + formula table); notes merged in at build |
| `docs/introduction/*.md` | About, Contributing, Resources pages |
| `.github/workflows/deploy.yml` | CI: fetch docs, build, deploy to GitHub Pages |