# danieldoananh.github.io

Redirects the root GitHub Pages address to the portfolio at
https://danieldoananh.github.io/portfolio/ (served from the `portfolio` repo).

- `index.html` sends `https://danieldoananh.github.io/` to `/portfolio/`.
- `404.html` sends any path missing the `/portfolio/` prefix
  (e.g. `/web-design/`) to the same path under `/portfolio/`.
