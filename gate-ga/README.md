# KnockHeart project website

This repository hosts the KnockHeart project directory and the public information pages for individual projects.

## Site structure

- `index.html` — root project directory; add one linked card per published project.
- `gate-ga/` — Gate-GA introduction, privacy policy, terms, and shared styles.
- `.github/workflows/deploy-gate-ga-pages.yml` — deploys the repository root to GitHub Pages.

## Enable GitHub Pages (one-time setup)

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Save the setting, then open **Actions → Deploy KnockHeart project website** and run the workflow with **Run workflow** (or push a website change).

The workflow uses the standard `GITHUB_TOKEN` deployment permissions. It does not attempt to enable Pages through an admin token; GitHub Pages must be enabled once in repository settings.

## Published URLs

After a successful deployment:

- Project directory: https://knockheart.github.io/terms-and-conditions-with-policy/
- Gate-GA: https://knockheart.github.io/terms-and-conditions-with-policy/gate-ga/
- Gate-GA privacy policy: https://knockheart.github.io/terms-and-conditions-with-policy/gate-ga/privacy-policy.html
- Gate-GA terms: https://knockheart.github.io/terms-and-conditions-with-policy/gate-ga/terms-and-conditions.html

## Adding another project

1. Create a folder at the repository root, such as `another-project/`.
2. Add that project's site files inside the folder.
3. Add a new `<a class="card" href="./another-project/">...</a>` card to the projects grid in the root `index.html`.
4. Commit to `main`; the Pages workflow will publish the root directory.

Keep each project's privacy and terms pages aligned with the actual shipped product and its data practices.
