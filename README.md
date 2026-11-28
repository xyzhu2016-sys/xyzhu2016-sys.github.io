# Xingyu Zhu’s academic homepage

[Visit the website](https://xyzhu2016-sys.github.io/).

## Edit a page on GitHub

1. Sign in and choose a page below. Each link opens the editor on GitHub.
2. Change the text. In the Home file, the entries between the two `---` lines control the name, position, institution, email, office, and photo. The biography starts below them.
3. Choose **Preview** to review the Markdown. Choose **Commit changes…**, enter a short description, and commit to `main`. GitHub Pages will rebuild the site automatically. You can check the deployment in the repository’s **Actions** tab.

| Page | Edit on GitHub |
| --- | --- |
| Home and contact details | [index.md](https://github.com/xyzhu2016-sys/xyzhu2016-sys.github.io/edit/main/index.md) |
| Publications and preprints | [research.md](https://github.com/xyzhu2016-sys/xyzhu2016-sys.github.io/edit/main/research.md) |
| Courses | [teaching.md](https://github.com/xyzhu2016-sys/xyzhu2016-sys.github.io/edit/main/teaching.md) |

To add a paper, copy a nearby bullet in `research.md`, then replace the title, authors, publication details, and links. Markdown links use `[visible text](https://example.org)`.

## Replace the CV or photo

Open the [assets folder](https://github.com/xyzhu2016-sys/xyzhu2016-sys.github.io/tree/main/assets), choose **Add file → Upload files**, and upload the replacement as `cv.pdf` or `cat.jpg`. Commit to `main`. The homepage will use the updated file at the same address.

The shared layout is in `_layouts/default.html` and the styling is in `assets/style.css`. GitHub Pages builds the site with Jekyll from the root of `main`.
