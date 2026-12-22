<h1 align="center">🤮 Slop Pages</h1>

<p align="center">
My personal collection of AI-generated html pages.
</p>

<p align="center">
  <a href="https://bnjmzzn.github.io/slop-pages/">
    <img src="https://img.shields.io/badge/Visit_The_List-6366f1?style=for-the-badge" alt="Visit The List" height="45">
  </a>
</p>

## 💡 Why

Sometimes I need a tool, but finding a good one is hard. The tools I find often lack the extra features I need, are cluttered with ads, or require an account or free trial. So why not vibecode them instead? It costs me nothing and it tends to be faster and more efficient.

## ⚙️ How It Works

This site is hosted on GitHub Pages, which uses Jekyll. The root `index.html` has Liquid syntax that finds every `pages/*/index.html` at build time and puts the folder names into an array. JavaScript renders them as cards.

```
.
├── index.html <- generates array from /pages
└── pages
    └── ProjectName
        ├── index.html
        └── other files (js, css, etc)
```

To add a page, create a folder in `pages/` with an `index.html`.

## 👨‍🍳 Development

Serve the repo with Python:

```bash
python3 -m http.server
```

Alternatively, use Jekyll serve to render the root index.html:

```bash
jekyll serve
```

> [Jekyll installation guide here](https://jekyllrb.com/docs/installation/)