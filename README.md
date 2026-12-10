# esmcelroy.github.io

Eric McElroy’s personal homepage at [esmcelroy.ca](https://esmcelroy.ca): projects, selected writing, and a link to [all my links](https://links.esmcelroy.ca).

## Editing

The site is plain HTML and CSS. There are no dependencies or build steps.

- `index.html` owns the introduction, project spotlights, selected writing, and public subdomain shortcuts. Duplicate a `.project` or `.article` to add an entry, then update its title, description, URL, and date. The lists are curated manually, not synced from HEY World or Bluesky. Member services are deliberately excluded.
- `theme/css/home.css` owns the After hours homepage design and responsive layouts. The homepage needs no JavaScript. Project icons are decorative inline SVGs, not app screenshots.
- `theme/css/site.css` styles the retained post and about page from the earlier refresh.
- `hello-world.html` preserves the original 2022 post; `pages/about-me.html` preserves the about-page URL. A future local article can follow the post’s layout and link from the homepage’s writing list.
- The other archive, author, category, tag, and feed files are retained from the original Pelican export for old links and subscribers. They use the original theme; this repository does not contain the Pelican sources. The archive feed does not include HEY World posts; HEY World provides its own feed.

## Preview

Run `python3 -m http.server 8000` from the repository root and open port 8000 in a browser. Serving from the root is important because asset links are root-relative.

GitHub Pages serves the repository root from `main`. Pushing to `main` publishes the site automatically; this repository uses GitHub Pages’ branch-publishing model rather than tagged releases. `.nojekyll` disables Jekyll processing, and `CNAME` retains the custom domain. HTTPS is enforced for `esmcelroy.ca`, with `www.esmcelroy.ca` redirecting to it.
