<p align="center">
  <img src="docs/images/banner.svg" alt="lorandtudose.ro - personal landing page" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-4f46e5.svg"></a>
  <a href="https://lorandtudose.ro"><img alt="Live: lorandtudose.ro" src="https://img.shields.io/badge/live-lorandtudose.ro-4f46e5.svg"></a>
  <img alt="GitHub Pages" src="https://img.shields.io/badge/deploy-GitHub%20Pages-222.svg?logo=github&logoColor=white">
  <img alt="HTML / CSS / JS" src="https://img.shields.io/badge/stack-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-e34f26.svg?logo=html5&logoColor=white">
</p>

**lorandtudose.ro** is my personal landing page — a small static site served by GitHub
Pages on a custom domain. For now it is a bilingual (Romanian / English) "under
construction" page with my name and studies and an hourglass animation; it will grow into
a proper portfolio.

> 🇷🇴 **Notă:** pagina este bilingvă (română și engleză); acest README este în engleză.

---

## Contents

- [Live site](#live-site)
- [Repository layout](#repository-layout)
- [Local preview](#local-preview)
- [Deployment](#deployment)
- [License](#license)

## Live site

[**lorandtudose.ro**](https://lorandtudose.ro)

## Repository layout

| Path | Contents |
|---|---|
| [`index.html`](index.html) | The page: bilingual (RO/EN) content and a language toggle |
| [`index.css`](index.css) | Styles, including the hourglass animation |
| [`script.js`](script.js) | The language switch and page behaviour (jQuery) |
| [`lnga.svg`](lnga.svg) | Site graphic |
| [`CNAME`](CNAME) | Custom domain for GitHub Pages (`lorandtudose.ro`) |

## Local preview

It is a static site, so any static server works:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deployment

GitHub Pages serves the site from the default branch. The `CNAME` file points it at
`lorandtudose.ro`; a push to the default branch publishes the change.

## License

[MIT](LICENSE) © 2026 Lorand Tudose.
