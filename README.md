# Mohamad Haerizadeh — private homepage working copy

This repository contains the source for a personal academic homepage. It is intended to remain **private during development**. I have not enabled GitHub Pages.

## Contents

- `index.html` — complete responsive homepage (HTML and CSS are self-contained).
- `files/books/` — books and textbooks, where redistribution is authorised.
- `files/preprints/` — preprint PDFs.
- `files/notes/` — lecture notes and supplementary mathematical material.

## Privacy and hosting

The repository is private, so only people with repository access can view its source and stored files. This does **not** create a privately hosted website.

GitHub Pages can publish from private repositories on eligible paid plans, but a site is publicly available by default even when its source repository is private. GitHub's access-controlled private Pages publishing is limited to organisations using GitHub Enterprise Cloud. On GitHub Free personal accounts, Pages requires a public repository. For these reasons, keep Pages disabled during this private development stage.

Do not enable Pages or change this repository's visibility until you have decided how the homepage should be hosted. If a public Pages site is enabled later, the site and its hosted documents will be publicly accessible.

## Document library

The homepage currently links to the public arXiv PDFs for the listed preprints. Local files can be added to the folders above. For each local PDF, use separate reading and download links, for example:

```html
<a href="files/preprints/example.pdf" target="_blank" rel="noopener noreferrer">Read PDF</a>
<a href="files/preprints/example.pdf" download>Download PDF</a>
```

Before uploading a published book or article, check the relevant copyright agreement and self-archiving policy. Use an author-accepted manuscript or another version that you are authorised to distribute where necessary.

## Editing

Edit `index.html` to change the content and links. Commit changes to `main`. The repository can be reviewed by anyone who has been granted access.

## Future public launch

Before launch, review contact details, document versions, permissions, and every external link. Then select a hosting arrangement and decide explicitly whether the homepage and document library should be public.
