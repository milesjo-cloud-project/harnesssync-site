# HarnessSync website

The public home page for [HarnessSync](https://github.com/milesjo-cloud-project/HarnessSync),
the climbing log app. It is a plain static site served by GitHub Pages from the
root of `main`.

**Site:** <https://milesjo-cloud-project.github.io/harnesssync-site/>
**App (sign in):** <https://harnesssync.onrender.com/?from=site>

| Page | What it is |
|---|---|
| `index.html` | Home page |
| `demo.html` | No-sign-in demo with fictional data; works offline once loaded |
| `privacy.html` | Privacy policy (linked from the app) |
| `support.html` | Help and support (linked from the app) |
| `gym-flyer.html` | Print-ready gym pilot flyer with `gym-qr.svg` |
| `downloads/` | Single-file offline demo and a ZIP of the whole site |

## The app link

Every button that opens the app uses `https://harnesssync.onrender.com/?from=site`.
The app sends signed-out visitors who arrive without `?from=site` here first, so
keep that parameter on any new app link.

## Editing

After changing `index.html`, `demo.html`, the CSS, `demo.js` or the other public
files, rebuild the generated files and commit them:

```
python scripts/build_demo_downloads.py
```

CI runs `python scripts/build_demo_downloads.py --check`, the tests in `tests/`
and the browser test in `tests/demo_browser.cjs` on every pull request.

## History

Until December 2026 this site lived in the app repository's `docs/` folder at
`milesjo-cloud-project.github.io/HarnessSync/`. That address now only redirects
here, so printed flyers and old links keep working.
