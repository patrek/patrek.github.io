# patrek.github.io

Bilingual (French/English) Hugo blog published on GitHub Pages at https://patrek.github.io.

## Local development

```bash
hugo server             # live reload on http://localhost:1313
hugo --gc --minify      # production build into ./public
```

New posts:

```bash
hugo new content/fr/posts/mon-article.adoc   # French
hugo new content/en/posts/my-post.adoc       # English
```

Every push to `main` builds and deploys the site through `.github/workflows/hugo.yaml`.

## Publishing pages not managed by Hugo

The workflow deploys the whole `./public` folder, so any file that ends up there is published.

### 1. Hand-written files: `static/`

Hugo copies `static/` into `public/` unchanged (`--minify` does not touch these files):

```
static/demo/index.html      → https://patrek.github.io/demo/
static/slides/talk.html     → https://patrek.github.io/slides/talk.html
static/tools/app.js         → https://patrek.github.io/tools/app.js
```

- These pages don't appear in the site's menus or lists. Link to them from a post or add a menu entry in `hugo.toml`.
- Don't use `/fr/`, `/en/` or any other path Hugo generates. If two files have the same path, Hugo's output replaces the static file.

### 2. Pages built by another tool (Vite, Reveal.js, Antora…)

Add a step to `.github/workflows/hugo.yaml` after "Build with Hugo" that writes the output into a subfolder of `./public`:

```yaml
      - name: Build extra app
        run: |
          cd apps/myapp && npm ci && npm run build -- --outDir ../../public/myapp
```

Set the tool's base path to `/myapp/` so its asset URLs resolve.

### 3. A separate repository

Any other repository with GitHub Pages turned on (Settings → Pages) is served at `https://patrek.github.io/<repo-name>/`, independently of this repo and Hugo. Choose a repository name that doesn't match a folder of this site.

### Which one to use

- **`static/`**: a few hand-written pages.
- **CI build step**: pages with their own build that should live with the blog.
- **Separate repository**: a project with its own history and lifecycle.
