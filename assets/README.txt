Deploy bundle (URLs like /assets/styles.css, /assets/logo.png):

- **styles.css** (and optional **email.js**) live here in git.
- **logo.png** and **resume.pdf** are **not** committed in this folder. Put the real files under **`content/`**; run **`.venv/bin/python scripts/render_site_from_yaml.py`** (see `docs/preview-and-render.md` for venv) and they appear here for local preview and for copying **`site/`** to the public repo.

**content/** holds the only committed copies of those binaries plus Markdown sources.
