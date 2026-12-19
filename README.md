# HTML Viewer


A minimal, dependency-free **HTML file viewer** — a single static page you can host for free on **GitHub Pages**.

Open local `.html` files via the file picker or drag & drop, browse bundled examples, switch between a sandboxed **Preview** and syntax-highlighted **Source**, then download or open any file in a new tab. Your files are read entirely in the browser and never uploaded anywhere.

## Features

- 📂 **Open local HTML files** — file picker + drag & drop anywhere on the page
- 📝 **Source view** — read-only with lightweight syntax highlighting
- 🧪 **Bundled examples** — auto-discovered from the `examples/` folder (GitHub API + `manifest.json` fallback)
- 🛡️ **Sandboxed preview** — rendered in an iframe with a restrictive `sandbox` attribute
- 💾 **Persists your files** — saved to `localStorage` so they're still there next visit
- ⬇️ **Download / open in new tab / reload**
- 📱 **Responsive** — sidebar collapses to a horizontal strip on small screens
- ⚡ **Zero dependencies** — one HTML file, plain CSS & JS, no build step

## Repository layout

```
├── .github/workflows/
│   ├── static.yml            # deploys the site to GitHub Pages
│   └── update-manifest.yml   # auto-syncs manifest.json when content folders change
├── index.html          # the viewer (everything is in here)
├── manifest.json       # list of bundled pages
├── examples/   # design-style demo pages
├── books/      # Bangla books as single-file HTML
├── pdf/        # study / reference pages (HTML); PDFs can be stored too
├── others/     # misc pages (welcome, CSS demo, essays)
└── README.md
```

## Run locally

Serve the folder over HTTP (needed so `manifest.json` and the examples can be fetched):

```bash
# Python
python3 -m http.server 8000

# or Node
npx serve .
```

Then open <http://localhost:8000>.

> Opening `index.html` directly via `file://` also works for local files, but the **Examples** list won't load because browsers block `fetch()` on `file://`.

## Deploy to GitHub Pages

1. **Create a repository** and push these files to it:

   ```bash
   git init
   git add .
   git commit -m "Add HTML viewer"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

2. On GitHub, open **Settings → Pages**.

3. Under **Build and deployment**, choose:
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` / `(root)` → **Save**

4. Wait ~30 seconds, then visit:
   `https://<your-username>.github.io/<your-repo>/`

That's it — the site is fully static, so any static host (Netlify, Cloudflare Pages, an S3 bucket, etc.) works the same way. All paths are **relative**, so it works both at a domain root and under a sub-path like `/<repo>/`.

## Passcode lock

The whole viewer sits behind a passcode gate, designed to work on static GitHub Pages (no server):

- Only a **SHA-256 hash** of the passcode ships in the page — the passcode itself never appears in the source
- **Keep me unlocked** (checked by default) remembers you for **30 days**; unchecking it unlocks only until the tab is closed
- The **Lock** button in the top bar locks the viewer immediately
- Wrong passcode → shake + error; after 5 failed attempts you're throttled for 10 seconds

### Change the passcode

1. Generate the hash of your new passcode:

   ```bash
   python3 -c "import hashlib; print(hashlib.sha256(b'YOUR-NEW-PASSCODE').hexdigest())"
   ```

2. Open `index.html`, find the `AUTH` block near the top of the script, and replace the `hash: '…'` value.

### Disable the lock

Set `enabled: false` in the same `AUTH` block.

> ⚠️ **This is a demo-level lock.** It's all client-side because GitHub Pages has no backend — anyone comfortable with page source can remove or bypass it. It keeps casual visitors out; it is **not** real security. For true authentication you'd need a backend (e.g. GitHub OAuth behind Cloudflare Workers).

## Content folders

The repository keeps `examples/`, `books/`, `pdf/`, and `others/` as sibling folders at the project root:

| Folder | Contents |
| --- | --- |
| `examples/` | The original design-style demo pages (Bauhaus, Neumorphism, Glassmorphism, etc.) |
| `books/` | Bangla books, each a single self-contained HTML file |
| `pdf/` | Study and reference pages (constitution, history, GRE words, etc.) as HTML. Actual PDFs can be stored here too, but the viewer does not list them |
| `others/` | Welcome page, CSS animation demo, and other standalone pages |

The viewer lists and renders **HTML/HTM files only**.

### Content guidelines

- **Keep each page self-contained.** Pages render inside a sandboxed iframe, so a link to a sibling file (e.g. `href="pracin.html"`) will not resolve. Use `#anchors` or inline everything into one file.
- **Avoid duplicates.** The same file in two folders is listed twice. Keep one copy.
- **Mind the file size.** Pages over ~2 MB (large books, big indexes) load slowly on phones.
- **Online dependencies.** Some pages load fonts or libraries from a CDN, so they need an internet connection to look right. Pages with no external resources work fully offline.

## Adding HTML pages

Drop `.html` or `.htm` files into `examples/`, `books/`, `pdf/`, or `others/` (or subfolders) and push — they show up in the viewer's **Examples** list automatically:

- **Auto-sync:** the GitHub Actions workflow (`.github/workflows/update-manifest.yml`) regenerates `manifest.json` when any content folder changes.
- **Instant discovery:** on `*.github.io`, the page scans `examples/`, `books/`, `pdf/`, and `others/` live through the GitHub API, including subfolders. (Falls back to `manifest.json` if the API is unavailable or rate-limited.)
- **Local development / custom domains:** `manifest.json` is always the fallback. To enable instant discovery on a custom domain, set your repo in the `SITE` block of `index.html`:

  ```js
  var SITE = { owner: 'your-username', repo: 'your-repo' };
  ```

You can still edit `manifest.json` by hand if you prefer:

```json
{
  "examples": [
    { "name": "welcome.html", "path": "examples/welcome.html" },
    { "name": "my-page.html", "path": "examples/my-page.html" }
  ]
}
```

## Troubleshooting: my uploaded file doesn't appear

1. **Hard-refresh the page** — GitHub Pages and browsers cache for ~10 minutes (`Ctrl/Cmd + Shift + R`).
2. **Check the file location** — it must be inside `examples/`, `books/`, `pdf/`, or `others/` (not the repo root) and end in `.html` or `.htm`.
3. **Click the ↻ button** next to “Examples” in the sidebar — it re-scans both sources and reports exactly what happened:
   - `Live GitHub scan: 1 new · 4 examples listed` → fixed.
   - `GitHub API rate-limited` → wait up to an hour; the Action/manifest path still works.
   - `GitHub repo/examples/ not found` → private repo, or you're not on `*.github.io` → set `var SITE = { owner: '…', repo: '…' }` in `index.html`.
   - `Not on *.github.io` → API discovery is off on this host; `manifest.json` is the source of truth.
4. **Check the Action** — repo **Actions** tab → *Update examples manifest* run must be green. If it's missing entirely:
   - the `.github/workflows/` folder didn't make it into the repo, or
   - Actions is disabled for the repo, or
   - your default branch isn’t `main`/`master`.
5. **If `manifest.json` was updated in the repo but the live site still shows the old list** → GitHub Pages didn't redeploy after the bot's commit (a known quirk: commits made with the built-in `GITHUB_TOKEN` don't always trigger a Pages build). Push any small change — or re-save **Settings → Pages** — to force a new deployment.

## Browser support

Modern evergreen browsers (Chrome, Edge, Firefox, Safari). Uses `URL.createObjectURL`, `localStorage`, and `fetch`.
