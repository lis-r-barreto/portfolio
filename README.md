# Portfolio (Hugo)

This portfolio was fully migrated from Docusaurus to [Hugo](https://gohugo.io/) to reduce framework friction and simplify maintenance.

## Stack

- Hugo (via `hugo-bin` npm package)
- Multilingual content (`en` and `pt-BR`)
- Static assets in `static/`

## Install

```bash
npm install
```

## Local development

```bash
npm run start
```

Open:

- English: `http://localhost:1313/portfolio/`
- Portugues: `http://localhost:1313/portfolio/pt-br/`

## Build

```bash
npm run build
```

Build output is generated in `build/`.

## Content structure

- `content/_index.md` and `content/_index.pt-br.md`: home pages
- `content/about*.md`: about pages
- `content/projects/`: project pages
- `content/blog/`: blog posts

## Layout and styles

- `layouts/`: Hugo templates
- `i18n/`: translation strings
- `static/css/main.css`: visual design (purple + off-white)
