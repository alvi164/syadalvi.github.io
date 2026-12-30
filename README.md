# Syad Mehedi Hasan Alvi — Portfolio

Personal portfolio website for **Syad Mehedi Hasan Alvi**, a Computer
Science and Engineering student at United International University in
Dhaka, Bangladesh, building practical automation (including dead-lead
revival workflows for real estate agents), software, AI, Android, IoT,
and full-stack web projects.

- LinkedIn: https://www.linkedin.com/in/syad-mehedi-hasan-alvi-bb827a2b5/
- GitHub: https://github.com/alvi164
- YouTube: https://youtube.com/@edu.quantumcuriosity

## Overview

This is a dependency-free static site: a single `index.html` with
inline CSS and a small inline script for the mobile navigation menu
and footer year. There is no build step, no package manager, and no
framework.

| File | Purpose |
| --- | --- |
| `index.html` | The portfolio page (markup, styles, and script inline) |
| `profile.png` | Portrait photo used in the hero section |
| `404.html` | Custom not-found page for GitHub Pages |
| `robots.txt` | Crawler rules, pointing to the sitemap |
| `sitemap.xml` | Sitemap with the canonical homepage URL |
| `.gitignore` | Ignores OS/editor noise and local env files |
| `LICENSE` | MIT license |

## Preview locally

Open `index.html` directly in a browser, or serve the folder with any
static file server, for example:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000/.

## Publishing on GitHub Pages (manual steps)

> **Manual step required:** this repository is currently named
> `syadalvi.github.io`, which does **not** match the GitHub username
> `alvi164`. A user site is only served at the root domain
> `https://alvi164.github.io/` when the repository is named exactly
> `alvi164.github.io`. Until it is renamed, GitHub Pages would serve
> it as a project site under a subpath instead.

1. On GitHub, open this repository and go to **Settings → General**.
2. Under **Repository name**, rename it to `alvi164.github.io` and
   confirm. (GitHub redirects the old repository URL automatically.)
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to
   **Deploy from a branch**.
5. Choose branch **`main`** and folder **`/ (root)`**, then save.
6. Wait a minute or two, then open https://alvi164.github.io/ and
   confirm the page, portrait, and links load correctly.

The canonical URL, Open Graph tags, `robots.txt`, and `sitemap.xml`
in this repo already point at `https://alvi164.github.io/`, so no
code change is needed after the rename.

## Known optimisation: profile image

`profile.png` is about 1.6 MB, which is heavy for a hero image. It
was left untouched in this change because it is a binary file.
Before or soon after publishing, compress it manually (for example
with an image optimiser) or replace it with a resized WebP/JPEG
version, then update the `<img>` `src` in `index.html` if the file
name or format changes. Keep the `width="1087"` and `height="1446"`
attributes in sync with the final image dimensions to avoid layout
shift.

## License

MIT — see [LICENSE](LICENSE).
