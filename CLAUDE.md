# edefense.github.io

Official static marketing website for eDefense Systems, served by GitHub Pages at https://edefense.github.io (custom domain via `CNAME`). Plain HTML / CSS / JS — no build step, no framework.

## Layout

`index.html`, `css/`, `js/`, `images/`, `dns/`, `sitemap.xml`, `robots.txt`, `CNAME`. Setup notes: `SETUP.md`, `DNS_SETUP.md`, `EMAIL_SETUP.md`. History: `CHANGELOG.md`.

## Preview

Open `index.html` or serve the folder, e.g. `python -m http.server 8000`.

## Rules

- Pushes to `main` deploy the live site (GitHub Pages builds `main` itself; there is no deploy workflow). Never commit to `main` directly — use a feature branch and PR.
- **Do not edit or delete `CNAME`** — it would break the custom domain.
- When pages or products are added, update `sitemap.xml` and `CHANGELOG.md`.
- Keep the site static and dependency-light; no secrets, tracking keys or personal data in the repo.
- Keep product claims consistent with `Documentation/` (the product docs are the source of truth).
- Preserve accessibility: alt text, heading order, colour contrast, keyboard focus.

<!-- edefense-standard-rules:v2 -->
## Engineering rules (eDefense standard)

These apply to every change in this repo. The canonical text is [guides/claude-md-standard.md](https://github.com/eDefense/Documentation/blob/main/guides/claude-md-standard.md).

- **No deprecated components.** Never use a deprecated API, class, method, property, dependency, plugin, tool or language feature, and never suppress or silence a deprecation warning to get around one. Replace it with its documented successor. When bumping a dependency, read its release notes and remove any new deprecations in the same change; if there is no successor, raise it rather than working around it. Do not use deprecated HTML, CSS or JavaScript features; fix every deprecation the browser console reports.
- **Always follow the guides.** Follow the eDefense guides in the [Documentation repo](https://github.com/eDefense/Documentation/tree/main/guides) whenever they apply; if you must deviate, say so and why in the PR. Documentation is the spec: if code and docs disagree, resolve it deliberately (fix the doc first when the doc is the intended contract). The guides that apply here:
  - [ui-look-and-feel](https://github.com/eDefense/Documentation/blob/main/guides/ui-look-and-feel.md): the **required** look and feel for every UI.
  - [the guides index](https://github.com/eDefense/Documentation/tree/main/guides): check it for anything else that applies.
- **Guides stay up to date.** This project has an Installation Guide, a User Guide with screenshots and samples, and a Configuration Guide, in its product's folder of the [Documentation repo](https://github.com/eDefense/Documentation). Create and maintain them as the [product-guides](https://github.com/eDefense/Documentation/blob/main/guides/product-guides.md) guide says. If one is missing, create it with the next change that it would describe. Every change to installation, behaviour or settings updates the guides, in a Documentation pull request linked from this one. Every change to the UI also retakes the screenshots with a script, as [screenshot-capture](https://github.com/eDefense/Documentation/blob/main/guides/screenshot-capture.md) describes. A change is not finished until the guides and screenshots match it.
- **Versioning.** Use [Semantic Versioning](https://semver.org/) `MAJOR.MINOR.PATCH`: **MAJOR** for breaking changes, **MINOR** for backwards-compatible features, **PATCH** for backwards-compatible fixes (see the [Core / Core-UI / App guide](https://github.com/eDefense/Documentation/blob/main/guides/core-core-ui-app-pattern.md)). Bump the version once per release cycle, after a tagged release, never per PR. A Core library and its Core-UI always share the exact same `MAJOR.MINOR.PATCH`.
- **Workflow.** Never commit directly to `main` or `master`: use a feature branch, push after every commit, and open a pull request. Update `CHANGELOG.md` in every PR. Use LF line endings. Never commit secrets, credentials or customer data.
