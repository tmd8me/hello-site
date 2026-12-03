# hello-site

A small static site: one HTML page and one stylesheet, no build step and no dependencies.

Live at **https://tmd8me.github.io/hello-site/**

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The page itself |
| `style.css` | The entire stylesheet |
| `README.md` | This file |

## Deployment

The site is served by **GitHub Pages** from the `main` branch, root folder.
Every push to `main` triggers a new Pages build, usually live within a minute.

## Running locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```
