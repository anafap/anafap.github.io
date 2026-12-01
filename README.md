# Anafa Perinkadakkat · Portfolio

A responsive, static developer portfolio based on `portfolio.md`. Plain HTML, CSS and JavaScript; no build step. The project visuals are labeled interface concepts, not screenshots of the applications.

## Preview

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. Google Fonts is optional: the layout falls back to system sans-serif fonts if unavailable.

## Explore and verify

Expand **Under the hood** in each project to explore the engineering details. Navigation, contact links, project summaries and native disclosures work without JavaScript.

Check JavaScript syntax with:

```sh
node --check script.js
```

For visual QA, check 360px, 768px and 1440px browser widths. Confirm there is no horizontal scrolling, keyboard focus remains visible, and the page stays readable with JavaScript disabled or reduced motion enabled.

## Publish on GitHub Pages

1. Create a public GitHub repository under `anafap`. Use `anafap.github.io` for a root portfolio URL, or any other name for a project URL.
2. Push this repository's `main` branch to it.
3. In the repository, select **Settings → Pages → Build and deployment → Source → GitHub Actions**.
4. Run the **Deploy portfolio to GitHub Pages** workflow, or push a new commit to `main`.
5. Open the URL in the workflow's deployment environment. With an `anafap.github.io` repository it is `https://anafap.github.io/`; with this repository named `Portfolio1` it is `https://anafap.github.io/Portfolio1/`.

The workflow uploads only the website files; the résumé, instructions and other repository files are excluded from the deployment artifact. A public repository still makes its source files publicly readable.

Official GitHub guide: https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages

## Optional free `is-a.dev` subdomain

The free developer subdomain service is **is-a.dev**, for example `your-chosen-name.is-a.dev`. GitHub Pages provides the hosting; is-a.dev provides DNS. This project does not reserve a domain, and availability has not been checked.

1. First publish the portfolio on GitHub Pages and confirm it works.
2. Follow the current instructions at https://github.com/is-a-dev/register and https://docs.is-a.dev/guides/github-pages/ to choose an available name and submit your registration. The register repository asks users to prepare their own requests rather than generate them with AI.
3. For GitHub Pages, the DNS CNAME target is `anafap.github.io`, without `https://` or a repository path. The owner must be your actual GitHub username. Follow the official guide for the full registration requirements.
4. **After the registration pull request is merged**, enter the approved domain in the portfolio repository's **Settings → Pages → Custom domain**. Enable **Enforce HTTPS** when available.
5. Add a root `CNAME` file containing the approved domain, so subsequent workflow deployments preserve the setting. This workflow includes it when present. Do not add an unapproved or placeholder domain.
6. Follow the verification section of the official is-a.dev guide to verify domain ownership with GitHub Pages using its supplied TXT record.

## Customize

Edit `index.html` for content and `styles.css` for appearance. Replace the conceptual project illustrations with real screenshots when available. The GitHub links currently point to the verified username in the supplied résumé; individual project repository URLs were not supplied.
