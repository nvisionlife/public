# public

Public web pages, served free by GitHub Pages at `https://nvisionlife.github.io/public/`.

## Layout

- `index.html`: the home page listing every project. Add a card for each new project.
- `<project-name>/index.html`: one folder per project. Its address is `https://nvisionlife.github.io/public/<project-name>/`.
- `.nojekyll`: tells GitHub to serve files exactly as they are, with no Jekyll processing.

## Images and other files

Put them inside the project's folder, for example `<project-name>/images/chart.png`, and link to them by relative path: `<img src="images/chart.png" alt="...">`. Use PNG, JPG, WebP or SVG. Each file can be at most 100 MB, and GitHub recommends keeping the whole site under 1 GB.

Everything in this repository is public, so never put private data here.
