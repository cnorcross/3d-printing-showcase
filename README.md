# Layer Lines: 3D printing project log

A blog-style showcase for the 3D models I design and print. Newest projects
appear at the top of the home page. Built with [Jekyll](https://jekyllrb.com/)
and deployed to GitHub Pages.

## Adding a new project

1. Copy `_drafts/new-project-template.md` to
   `_posts/YYYY-MM-DD-project-name.md`. The date in the filename sets the
   post's date and its position on the home page.
2. Put photos in `assets/images/project-name/` and point `cover:` (and
   optionally `gallery:`) at them.
3. Fill in the `specs:` block. Only filled-in fields appear in the sidebar
   spec sheet.
4. Optional: drop STL/3MF files in `assets/files/` or link to Printables /
   MakerWorld / Thingiverse under `files:`.
5. Commit and push to `main`. The site rebuilds automatically.

Build numbers ("No. 001", "No. 002", …) are assigned automatically by date.

## Running locally

```bash
bundle install
bundle exec jekyll serve --livereload
```

Then open <http://localhost:4000/3d-printing-showcase/>.

## Publishing on GitHub Pages

1. Merge to `main`.
2. In the repo on GitHub, go to **Settings → Pages** and set **Source** to
   **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` builds and deploys on every
   push to `main`. The site will be at
   `https://cnorcross.github.io/3d-printing-showcase/`.

## Customizing

- Site name, tagline, and description: `_config.yml`
- Home page headline and intro: `index.html`
- About page: `about.md`
- Colors and fonts: the `:root` variables at the top of `assets/css/main.css`
