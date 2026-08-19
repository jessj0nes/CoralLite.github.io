# CoralLite project website

Project page for **CoralLite: μCT Reconstruction of Coral Colonies from Individual Corallites** ([ICPR 2026 paper](https://icpr2026orgteam.github.io/WSpapers/pdfs/paper_0164.pdf), [arXiv:2605.15093](https://arxiv.org/abs/2605.15093)).

Styled after the [PanAf20K project page](https://obrookes.github.io/panaf.github.io/) using GitHub Pages and the Cayman Jekyll theme.

## Deploy on GitHub Pages

1. Create a repository named `CoralLite.github.io` under your GitHub account (`jessj0nes`).
2. Push this directory to the `main` branch.
3. Enable **Settings → Pages → Build and deployment → GitHub Actions** (or deploy from branch `main`, root).
4. The site will be available at:

   **https://jessj0nes.github.io/CoralLite.github.io/**

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

Then open http://127.0.0.1:4000

## Links configured in `_config.yml`

| Button | URL |
| --- | --- |
| Paper | https://icpr2026orgteam.github.io/WSpapers/pdfs/paper_0164.pdf |
| arXiv | https://arxiv.org/abs/2605.15093 |
| Code | https://github.com/jessj0nes/Individual-Corallite-Reconstruction |
| Dataset | https://doi.org/10.5281/zenodo.21935696 |

Edit `_config.yml` to change paper/code/dataset button URLs.
