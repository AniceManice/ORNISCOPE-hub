# ORNISCOPE research hub

Scientific project website for ORNISCOPE, a Marie Skłodowska-Curie Postdoctoral Fellowship (2026–2028), hosted by the University of South Bohemia with a secondment at INRAE BIOGECO.

## Build locally

Install [Quarto](https://quarto.org/docs/get-started/), open a terminal in this directory and run:

```sh
quarto check
quarto preview
quarto render
```

The rendered website is in `_site/`. The website is static and requires no computation, credentials or access to the private research repository.

The eight `.qmd` files contain the website text. `styles.css` defines the visual layout, `assets/` contains the photographs and EU funding artwork, and `funding-footer.html` provides the funding acknowledgement and disclaimer on every page.

The English EU funding artwork was extracted unchanged from Article 17.2 of the ORNISCOPE Grant Agreement. Preserve its proportions, colours, clear space and prominence. The funding disclaimer follows Article 17.3. The original agreement is not distributed with this website.

This website describes the project and links to research outputs as they become available; it is not a repository for original research data.

## Publish with GitHub Pages

This source is intended for the separate public `AniceManice/ORNISCOPE-hub` repository. Do not copy files from the private ORNISCOPE research repository into it.

1. Create the public repository and commit the contents of this folder to its `main` branch (including `.github/workflows/publish.yml`).
2. In GitHub, open **Settings → Pages → Build and deployment → Source → GitHub Actions**.
3. Open **Actions → Build and publish ORNISCOPE → Run workflow**, select `main`, and run it. Subsequent pushes to `main` rebuild and deploy automatically.
4. Check the build and deploy jobs, then open the URL reported by the deployment. Inspect all eight pages, navigation, photographs and the funding footer on desktop and mobile.

The workflow installs Quarto, renders the site, checks all eight HTML pages, local image and link targets and the EU funding footer, and deploys the rendered `_site/` only if those checks pass. No local Quarto installation or private repository credentials are needed for this workflow. The intended URL is https://anicemanice.github.io/ORNISCOPE-hub/.
