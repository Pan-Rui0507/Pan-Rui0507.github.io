# Rui Pan — Personal Homepage

Source code of my personal academic homepage: **[pan-rui0507.github.io](https://pan-rui0507.github.io)**

I am a Ph.D. student at Southeast University, Nanjing, China. My research focuses on wireless communication network security, particularly Radio Frequency Fingerprint Identification (RFFI) and physical layer authentication.

## Research Interests

- Radio Frequency Fingerprint Identification (RFFI)
- Physical Layer Security
- Deep Learning for Wireless Communications

## Contact

- **Email**: 230259649@seu.edu.cn
- **Google Scholar**: [My Profile](https://scholar.google.com/citations?user=ynCNM9AAAAAJ&hl=en)
- **GitHub**: [Pan-Rui0507](https://github.com/Pan-Rui0507)

## How This Site Is Built

The site is built with [Jekyll](https://jekyllrb.com/) and hosted for free on [GitHub Pages](https://pages.github.com/). It is based on the [Academic Pages](https://academicpages.github.io/) template, which is forked from the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme (© 2016 Michael Rose, MIT License).

### Run locally

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

Then open http://localhost:4000. Changes to Markdown and HTML files are picked up automatically; changes to `_config.yml` require a restart.

Alternatively, with Docker:

```bash
docker compose up
```

### Update content

- Site-wide settings (name, bio, social links): `_config.yml`
- Homepage (about me, research interests, education): `_pages/about.md`
- Publications: `_publications/` — each entry has `title`, `authors`, `venue`, `excerpt`, `paperurl` (where the title links to), `bibtexurl`, and optional `codeurl`, `slidesurl`. Add `thumbnail: /images/publication_thumbnails/<file>.png` to show a figure on the left of the entry.
- Files such as PDFs: `files/` (served at `/files/<name>`)

## License

The site content is mine unless otherwise noted. The underlying template is released under the MIT License (see [LICENSE](LICENSE)).
