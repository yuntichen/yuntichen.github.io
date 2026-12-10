# Yun-Ti Chen · AI × Health × Nonprofit

A Jekyll portfolio for `https://yuntichen.github.io/`.

## Preview

```sh
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000/`. Edit the homepage in `index.html` and the topic pages in `ai.md`, `health.md`, and `nonprofit.md`.

## Publish

Push the source files to `yuntichen/yuntichen.github.io`. In the repository’s **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`. GitHub Pages builds the site from that branch.

## CV PDF

The downloadable CV at `assets/Yun-Ti_Chen_CV.pdf` is printed from the `/cv/` page. After editing `cv.md`, run `bundle exec jekyll serve`, open `http://localhost:4000/cv/`, and use the browser's **Print → Save as PDF** (no headers and footers) to replace that file.
